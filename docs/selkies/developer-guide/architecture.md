# Platform Architecture

This page is the technical deep dive into how a Selkies container actually works, from compositor to canvas. It assumes you have read the high level overview on the [home page](../index.md).

## Process topology (Wayland mode)

Everything runs in one container under s6-overlay supervision, and almost all of it under one Selkies process:

```mermaid
graph TD
    S6[s6-overlay] --> SELKIES[selkies session as abc: HTTP :3000, HTTPS :3001]
    SELKIES -->|in process| PF[pixelflux: Smithay compositor + encoders, socket wayland-0]
    SELKIES -->|in process| WM[Selkies window manager]
    SELKIES --> XW[Xwayland :0]
    SELKIES --> PLUMB[session D-Bus, PulseAudio, CUPS]
    SELKIES --> DE[startwm_wayland.sh]
    WM --> APP[application from autostart]
    SELKIES --> PCM[pcmflux, Opus from the Pulse monitor]
```

The subtle point people miss: **pixelflux is the display server.** When Selkies starts in Wayland mode it brings up a headless Smithay based compositor inside its own process. There is no separate compositor daemon and no DRM or seat management, the "monitor" is a buffer that pixelflux owns, on GPU or in CPU memory.

In a single application container the **Selkies window manager** is the policy that compositor runs: it places, frames, focuses, and stacks every client itself, so applications connect to the compositor directly on `wayland-0`, and it starts Xwayland on `:0` for X11 applications. The stock session script (`startwm_wayland.sh`) is a placeholder, and the window manager runs the image's autostart file and supervises it. With `SELKIES_DESKTOP` on, Selkies also runs the `selkies-desktop` shell as a client of the same compositor.

Full desktops swap the window manager for a nested compositor of their own: the compositor listens on `wayland-1`, and the image's `startwm_wayland.sh` starts KWin, labwc, or Sway as a client of it, which serves `wayland-0` and Xwayland to the desktop's applications. Webtop KDE runs `kwin_wayland` nested this way with plasmashell on top.

In X11 mode the shape is more traditional: the bundle's XLibre Xvfb provides `:1`, with its screen pixmap on the GPU through glamor when one is mounted, the Selkies window manager claims the window manager selection for single apps (or the desktop's own window manager runs), and pixelflux captures the screen with a DRI3 blit into DMA-BUFs the encoder imports in place. Without a GPU the Xvfb shares its framebuffer with the capture, which reads the drawn tiles in place.

`selkies session` also gives the session everything a desktop expects around it: its own session and system D-Bus, PulseAudio (or the PipeWire an image ships) with ALSA applications bridged to it, and the CUPS queue, all from the Selkies bundle, and it restarts a desktop that exits.

## The video pipeline

### Capture and damage

- Wayland: the compositor knows exactly which rectangles changed each frame, damage tracking is free and exact. A window that covers the whole output is encoded straight from its own buffer, with no composite.
- X11: on the shared framebuffer the X server reports which 16x16 tiles were drawn, and the capture copies only those, converting them straight into the encoder's planes. On the DRI3 path the Damage extension reports whether anything changed since the last frame.
- Every frame carries where it changed, and a block ledger tracks which blocks are still, so encoders refine still areas beside motion.
- Idle screens cost close to zero CPU.

### Encoding

Six codecs behind one policy layer, each resolved to a GPU engine or a software encoder at runtime:

| Path | Codecs | Shape |
| --- | --- | --- |
| CPU striped | JPEG | One stripe per core, parallel encode, only changed stripes sent |
| CPU full frame | H.264 (x264, or OpenH264 in a GPL free build), H.265 (x265), VP8 and VP9 (libvpx), AV1 (SVT-AV1) | Whole frame per encode, threaded within the frame, coding only what changed |
| GPU | NVENC: H.264, H.265, AV1. VA-API: all five | Full frame, zero copy from DMA-BUF when render and encode share a device |

Quality logic is shared: infinite GOP with on demand IDR frames and reference invalidation so a lost frame costs no keyframe, CRF or CBR rate control with live retuning on one quality scale mapped onto each codec's quantizer, congestion control that steers each display's rate to what its page's link carries (and caps a CRF stream's peak), 4:4:4 and 10-bit where the codec and encoder carry them, and the **paint over** system: once the screen holds still it is resent at high quality (better JPEG quality, a refresh at lower CRF, or under CBR a refinement through the rate control), cancelled instantly by motion. Selkies probes the encoding device at startup and only offers the codecs the host can serve.

The full encoder and settings detail lives on the [Pixelflux page](../components/pixelflux.md).

### Transport and presentation

Encoded frames reach the Selkies server inside the same process carrying a compact binary header (type, frame id, geometry), and Selkies broadcasts them raw over the WebSocket, the server never re muxes or re packetizes. In the browser, WebCodecs decodes the video codec named in each frame's header, `createImageBitmap` handles JPEG stripes, and everything composites onto a canvas. Because the client acknowledges frame ids, with its clock and the bytes it has received, the server maintains a per client backpressure window that holds video back once a path queues while audio always goes ahead: slow clients get frames dropped *before* encode (keeping the reference chain valid), fast clients are never held back. Wire formats are specified in [The Streaming Protocol](protocol.md).

## The audio pipeline

The session's PulseAudio gets a capture sink that is its default, so applications play into it. Pcmflux captures its `output.monitor` and Opus encodes 48kHz frames natively, which Selkies broadcasts as binary WebSocket messages, decoded in the browser by an AudioDecoder worker feeding an AudioWorklet. The reverse path takes the browser's microphone, plays it into a virtual source, and applications see a working microphone.

## Input

Browser events become terse text messages over the same socket (`kd,<keysym>`, `m,<x>,<y>,<mask>,<mag>`, and friends), each admitted through one table of verbs and the least role that may send it. Injection differs by stack:

- **Wayland**: injected through the compositor's seat, keyboard by scancode against a hot swappable xkb keymap, pointer absolute or relative, with unicode and IME text batched through an in process virtual keyboard client, and the focused field's caret read through text input so a page's input method opens its candidates beside it. The path forks no tools: the compositor is headless and synthetic, so the API is the only door. Under a nested KWin, relative motion for games goes through KWin's fake input device.
- **X11**: in process XTEST, with a dynamic spare keycode overlay for keysyms the layout lacks and an XKB group lock so shortcuts work across layouts.

Gamepads bypass the display server entirely: Selkies serves the Linux joystick and evdev protocols over Unix sockets, and the `LD_PRELOAD` interposer plus fake udev library make applications believe `/dev/input/js0` is a real Xbox 360 pad. Four slots exist, mappable to remote players.

## The web layer

There is no web server in the container besides Selkies. It serves the client compiled into its own binary (a React dashboard over the `selkies-web-core` engine) and the API under `/api` (the data WebSocket, WebRTC signaling, the file browser, printed documents, the operator API, the token control plane, and Pelorus and Computer Use when they are on), on plain HTTP for a reverse proxy and HTTPS for a browser, with basic auth and the `SUBFOLDER` prefix applied to every route. Every route is held to the access declared where it is registered: anonymous, a viewer, or a controller. The dashboard and the engine communicate over a documented `postMessage` API, which is the extension point for custom frontends.

## Sharing and multi user

One session, many sockets. Every connected client gets the same broadcast frames; roles (controller, view only, player N) gate which input messages are honored, and a page on a narrower link is sent fewer frames with the encoder predicting past the ones it skipped. In secure mode (used by SealSkin), access requires per user tokens registered through `POST /api/tokens` with the master token or read from a tokens file, and roles and gamepad slots can be re assigned live, this is what powers collaboration rooms with granular permissions.

## Where the orchestration layer plugs in

Nothing in the container knows about SealSkin. The orchestration contract is entirely environment variables and volumes at launch: `SUBFOLDER` for path routing, `CUSTOM_USER` and `PASSWORD` for per session auth injected by the proxy, `SELKIES_MASTER_TOKEN` (and optionally `SELKIES_TOKENS_FILE`) to switch on token mode, `DRINODE` and `DRI_NODE` for GPU placement, and a bind mounted home with an autostart script written before boot. Any scheduler that can do those five things can orchestrate the platform, that is the entire integration surface, and [SealSkin](../components/sealskin.md) is the reference implementation of it. A running session also writes its launch environment to `$XDG_RUNTIME_DIR/selkies-session-env.json`, so an orchestrator can start further applications into it.

## Performance characteristics

Design consequences worth knowing when you build on this:

- **Static cost is near zero.** Idle sessions consume almost no CPU or bandwidth, so dense multi session hosts work, the demonstrated benchmark is eight Firefox sessions streaming youtube on an N97 mini PC.
- **Zero copy changes the economics.** With render and encode on one GPU, the CPU cost of a session is input handling and websocket writes; system RAM bandwidth is untouched by pixels.
- **Latency is dominated by the network.** The pipeline adds a frame or two; backpressure trades throughput for freshness per client automatically.
