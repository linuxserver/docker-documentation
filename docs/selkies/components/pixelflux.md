# Pixelflux and Pcmflux

**Source:** [`crates/pixelflux`](https://github.com/selkies-project/selkies/tree/main/crates/pixelflux) and [`crates/pcmflux`](https://github.com/selkies-project/selkies/tree/main/crates/pcmflux) in the Selkies repository · **PyPI:** `pip install pixelflux pcmflux` · **License:** MPL-2.0 · **Upstream docs:** [pixelflux](https://docs.selkies.io/components/pixelflux) and [pcmflux](https://docs.selkies.io/components/pcmflux)

Pixelflux is the rendering and capture pipeline at the core of the entire platform. It captures a Linux framebuffer, decides what changed, and encodes it as H.264, H.265, VP8, VP9, AV1, or JPEG. Pcmflux is its audio sibling: it captures PulseAudio (or PipeWire's Pulse server) output, encodes Opus frames for delivery to the browser, and plays the microphone uplink back into the session.

Both are Rust libraries developed and released in the Selkies repository at the Selkies version, and the `selkies` server links them directly as crates, with nothing between them and the server. Each also has an optional Python bridge, published as wheels on PyPI, so the capture and encode pipeline can be embedded in a project of your own without any of the container tooling.

## What it actually is

pixelflux is a **Rust** library. One crate contains:

- An **X11 backend**: on an Xvfb that shares its framebuffer (the patched XLibre Xvfb in the Selkies bundle, which the containers run), the capture reads the screen in place and copies only the 16x16 tiles drawn since the last frame, converting them straight into the encoder's picture. On a GPU resident screen it captures through a DRI3 blit into DMA-BUFs the encoder imports in place, and on any other X server through XShm.
- A **Wayland backend**: a full headless Wayland compositor built on [Smithay](https://github.com/Smithay/smithay), running in process. This is the key architectural point of the Wayland stack: **pixelflux does not capture a Wayland compositor, it is the compositor.** It synthesizes the output, seat, and clipboard itself, runs Xwayland for X11 clients, and hands window placement, focus, and frames to whatever window policy drives it, which in the containers is the [Selkies window manager](selkies-desktop.md#the-window-manager). That is why the framebuffer can live directly on a GPU and why input is injected through its API rather than tools like xdotool. A desktop that brings its own compositor (KWin, labwc under XFCE or LXQt, Sway) nests inside it as a client.
- Six codecs across software and hardware encoders, and the damage tracking, paint over, and rate control logic shared between them. Beyond NVENC and VA-API the hardware side also drives a Jetson's Tegra encoder through the vendor's V4L2 libraries and stateful V4L2 memory to memory encoders on other boards.

## Encoders

Every codec is selected by name and pixelflux resolves the encoder behind it: the GPU engine when the encoding device has one, the software encoder the build carries otherwise. Selkies asks pixelflux once at startup which codecs the render node's NVENC or VA-API serves and which software encoders the build carries, and offers clients only what one of the two serves.

| Codec | Software | NVENC (Nvidia) | VA-API (Intel and AMD) | Shape | 4:4:4 |
| --- | --- | --- | --- | --- | --- |
| JPEG | libjpeg-turbo | No | No | Striped | Always, JFIF is full color |
| H.264 | x264, or OpenH264 in a GPL free build | Yes | Yes | Full frame | x264 and NVENC. VA-API has no 4:4:4 H.264 profile and hands the request to x264. OpenH264 is 4:2:0 only |
| H.265 | x265, or kvazaar in a GPL free build | Yes | Yes | Full frame | x265 and NVENC, VA-API negotiates a 4:4:4 surface per device |
| VP8 | libvpx | No | Where the GPU has an engine | Full frame | No, and VP8 declares BT.601 because its bitstream can name nothing else |
| VP9 | libvpx | No | Yes | Full frame | Profile 1 on libvpx and VA-API |
| AV1 | SVT-AV1 | Ada and newer | Where the GPU has an engine | Full frame | No |

Hardware encoders are loaded at runtime: NVENC through the driver's `libnvidia-encode` and `libcuda` with no CUDA toolkit, VA-API through the host's `libva` with the session writing the codec headers itself. The software encoders are linked directly, so nothing links or loads FFmpeg. In the Selkies bundle x264, x265, libvpx, and SVT-AV1 are built from pinned releases with patches that skip or copy only what changed, and are bit for bit identical in what they code. The default builds are GPL builds with x264 and x265; a GPL free build swaps in OpenH264 and kvazaar and keeps everything else. Every encoder also reports which formats it codes (`420-8`, `444-8`, `420-10`, `444-10`), which is how Selkies knows where FullColor and 10-bit reach the stream.

### Damage detection and the block ledger

- **X11:** on the shared framebuffer the X server itself reports which 16x16 tiles were drawn, so nothing is hashed and exactly as many frames are sent as were painted. On the DRI3 path the Damage extension gates capture; on XShm the changed regions are found per frame.
- **Wayland:** no hashing needed, the compositor knows exactly which rectangles clients damaged. Where one opaque window covers the whole output, its own buffer is the frame, with no composite at all.
- A fully idle screen costs close to nothing.

Each frame carries where it changed, and a **block ledger** tracks which 16x16 blocks are still. Every encoder that can take per block quality (x264, NVENC on H.264, H.265, and AV1, Intel's H.264, x265, kvazaar, and VP8) refines the still blocks beside a moving area instead of holding the whole screen at motion quality, so text stays sharp next to a playing video.

### Paint over

The signature quality feature. Once the picture stops changing, or keeps changing only in small places, it is refreshed at high quality: a higher quality JPEG, or for the video codecs a refresh at a lower CRF. Motion cancels an in flight cleanup. Under CBR the frames keep coming after the screen stops, each coded by the rate control, until the picture is clean, and then stop until it moves again. The result is video efficiency during motion and pixel perfect text the moment you stop scrolling.

### Rate control

- **CRF/CQP mode**, the containers' default: constant quality on one quality index mapped onto each codec's quantizer, bits go wherever needed. With congestion control on, x264, libvpx, NVENC, and SVT-AV1 are capped at what the path carries while the CRF still picks the picture.
- **CBR mode**, upstream's default: a bitrate target that Selkies' congestion control steers to what the link carries. A still screen is still refined to the paint over quality, through the rate control.
- A stream opens below its ceiling (at the rate its page remembered, otherwise 4 Mbit/s) and climbs. The GOP is infinite by default: keyframes are only sent on demand (client join, recovery, or an optional periodic interval), and a frame a client lost is predicted past rather than answered with a keyframe on every encoder that lets the session name its references. Bitrate, framerate, and quality are all adjustable live without restarting the capture.

## Zero copy

**Wayland.** When the compositor renders on a GPU and the encoder is on the same GPU, frames flow as DMA-BUF handles from the render buffer straight into NVENC or VA-API. The pixels never touch system RAM and the CPU never sees them. If the render and encode devices differ, or a software encoder is selected, pixelflux falls back to a readback path automatically and logs which decision it made. Zero copy is a property of the capture path, not the codec: any codec the GPU carries takes it.

**X11.** On an X server whose screen lives on the GPU (the containers' Xvfb started with glamor on a render node), pixelflux allocates a small pool of DMA-BUFs through GBM on the render node the server draws with, hands each to the server as a pixmap through DRI3, and captures every frame as one GPU blit of the root window into the next buffer. The encoder imports that buffer in place through the same path the Wayland capture uses, so no frame crosses to the CPU, and the server composites the cursor and any watermark. Nvidia, Intel, and AMD all take this path. It is declined, with one log line saying why, for software encoding, a codec the GPU has no engine for, or a server drawing on a different device than the encoder. Without a GPU the shared framebuffer path reads the CPU resident screen in place instead, so a software session also skips the copy XShm would make.

GPU selection is automatic: it walks `/sys/class/drm`, identifies cards by driver (`nvidia` goes to NVENC, `i915`, `xe`, and `amdgpu` to VA-API), and can be pinned by device path, index, or an `auto_gpu` token matching a driver or vendor ID.

## Python API sketch

The Python bridge keeps the API it has always had:

```python
from pixelflux import CaptureSettings, ScreenCapture

settings = CaptureSettings()
settings.capture_width = 1920
settings.capture_height = 1080
settings.target_fps = 60.0
settings.codec = "h264"           # "jpeg", "h264", "h265", "vp8", "vp9", or "av1"
settings.video_crf = 25
settings.use_paint_over_quality = True

def on_frame(frame):
    # frame is a StripeFrame: zero copy buffer protocol object
    # frame.data_type: 0 = JPEG, 1 = H.264, 2 = VP8, 3 = VP9, 4 = AV1, 5 = H.265
    # bytes(frame) or memoryview(frame) for the payload
    ws.send(bytes(frame))

capture = ScreenCapture()
capture.start_capture(on_frame, settings)
```

Each encoded frame arrives with a compact binary header (6 bytes for JPEG stripes, 12 for the video codecs carrying frame kind and codec id, frame number, offset, dimensions, and the id of the frame it predicts from) that the web client parses to place it on the canvas. Headers can be omitted for embedding in your own protocol. `example/screen_to_browser.py` in the crate is a complete working WebSocket streaming server in one file, with a matching browser client in `example/index.html`. The wheels are CPython 3.11 stable ABI builds for x86_64 and aarch64 on glibc and musl.

The full Rust API (recording, the compositor and its window policy, the GPU and encoder probes, Computer Use, screenshots, and the virtual camera) is documented in the upstream [developer reference](https://docs.selkies.io/).

## Extras worth knowing about

- **Computer Use API**: JSON actions (`screenshot`, `left_click`, `type`, `key`, `scroll`, `zoom`, and friends) that drive the desktop. Selkies serves it on its own port at `/api/computer-use` once `SELKIES_COMPUTER_USE_TOKEN` is set, and every request has to carry that bearer token. `SELKIES_COMPUTER_USE_BIND` (or the legacy `PIXELFLUX_CU`) moves it to a plain HTTP listener of its own, a bare port binding loopback only. This is the raw input and vision layer that [Pelorus](pelorus.md) acts through.
- **Recording sink**: point `SELKIES_RECORDING_SOCKET` (or `PIXELFLUX_RECORDING_SOCKET`) at a Unix socket path and pixelflux serves the raw elementary stream to any connected client, forcing a keyframe when someone connects: Annex B for H.264 and H.265, an OBU stream for AV1, IVF for VP8 and VP9. JPEG is not served.
- **MP4 recorder**: a crash safe fragmented MP4 recorder of its own, with the session's audio muxed in from pcmflux, which the Selkies operator API starts and stops. On Wayland every streaming display records into a file of its own.
- **Virtual camera**: decodes a browser's webcam uplink into the V4L2 device the [web client](../user-guide/web-client.md#webcam) feature rides on.
- **Watermarking**: composite a PNG over the stream at any corner, centered, or animated (it bounces). On the GPU path the watermark is composited before encode with no readback penalty.
- **Fractional scaling**, HiDPI support, and cursor theme control on the Wayland backend.

## Selkies environment variable mapping

The library itself is configured through its settings structure. The familiar container variables (`DRINODE`, `DRI_NODE`, `AUTO_GPU`, `PIXELFLUX_WAYLAND`, `SELKIES_*`) are read by Selkies and the baseimage init scripts, which translate them into settings fields. Keep that separation in mind when embedding pixelflux directly.

## Building from source

Both crates build as part of the Selkies workspace with `cargo`, and the server always uses the local path dependency, so a change to either is built and tested together with its callers. Upstream's [Development](https://docs.selkies.io/development) page lists the toolchain and native dependencies; most users should take the release bundle or the prebuilt wheels.
