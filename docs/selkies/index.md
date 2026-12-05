# Selkies Platform Documentation

Welcome to the documentation for the **Selkies platform** as maintained and shipped by [LinuxServer.io](https://www.linuxserver.io). Selkies is a web native remote desktop protocol and streaming stack that delivers full Linux desktops and single Linux applications to any modern web browser, with no client software to install.

This is the stack behind [Webtop](https://github.com/linuxserver/docker-webtop), the popular remote browser containers like [Chromium](https://github.com/linuxserver/docker-chromium) and [Firefox](https://github.com/linuxserver/docker-firefox), and more than one hundred single application containers. It is built from years of iteration on remote desktop delivery and is designed to be the go to standard for shipping a Linux desktop or Linux application to a web browser.

## Quick taste

```bash
docker run --rm -it \
  --shm-size=1gb \
  -p 3001:3001 \
  lscr.io/linuxserver/webtop:ubuntu-kde bash
```

Then open `https://localhost:3001` in your browser and accept the self signed certificate. That is the entire install, and `ctrl+d` in the terminal tears it all down again.

## Where to start

- **I want to run an app or desktop in my browser** — start with the [Quickstart](user-guide/quickstart.md). One docker command and you are streaming a desktop in under a minute.
- **I want to configure, secure, or GPU accelerate my container** — the [User Guide](user-guide/index.md) covers installation, GPU passthrough, the web client, hardening, and troubleshooting.
- **I want to build my own image or integrate the platform** — the [Developer Guide](developer-guide/index.md) explains the architecture, the baseimage internals, and how to package your own application or desktop.
- **I want to understand the pieces** — the [Components](components/index.md) section documents every subproject: Selkies, Pixelflux, the baseimages, SealSkin, the Selkies desktop and window manager, and Pelorus.

## The problem

Delivering a Linux desktop or GUI application to a remote user has historically meant choosing between bad options:

- **VNC** family protocols are universally compatible but struggle with motion, video playback, and modern latency expectations.
- **RDP and proprietary protocols** need dedicated client software and often licensing.
- **Plain WebRTC video streaming** treats the desktop like a video call. It handles motion well but wastes bandwidth and CPU on static screens, fights with congestion control that was tuned for cameras, and blurs text.

A desktop is not a movie. Most of the time nothing on screen is changing, and when it does change it is often a small region, a scrolling document, or a burst of full motion. The Selkies platform is built around that reality.

## The approach

Selkies is a ground up, web native remote desktop protocol designed to replace legacy VNC stacks. The core ideas:

1. **Hybrid protocol.** Damage tracking like VNC, video codecs like a streaming service. The display server reports exactly what was drawn, only what changed is captured and encoded, and a block ledger keeps still areas beside motion refined to full quality instead of holding the whole screen at motion quality.
2. **Paint over quality.** A video codec (H.264 by default, with H.265, VP8, VP9, and AV1 available) handles fluid motion, and once motion stops the server repaints the static screen at high quality so text stays crisp. With FullColor 4:4:4 H.264 the painted over result is visually indistinguishable from a lossless image. A JPEG encoder remains available for older browsers that cannot decode video frames at all.
3. **WebSockets by default, WebRTC when you need it.** Frames are delivered over a WebSocket connection and decoded in the browser with WebCodecs. This avoids WebRTC negotiation complexity, works cleanly through reverse proxies, and gives the server precise control over pacing and backpressure. Congestion control steers a constant bitrate stream to what the link carries on either transport, and for lossy or high latency links an opt in [WebRTC transport](user-guide/webrtc.md) carries the same stream over UDP with loss repair, with users able to switch between the two at runtime.
4. **Zero copy on both display stacks.** The frame stays on the GPU from render to encode. On Wayland the display server is a virtual compositor built on [Smithay](https://github.com/Smithay/smithay) whose framebuffer lives directly on the GPU. On X11 a patched XLibre Xvfb keeps the screen pixmap on the GPU and pixelflux pulls each frame out with a DRI3 blit. Either way the frame is passed as a DMA-BUF handle straight to the hardware encoder (VAAPI or NVENC) without a round trip through system RAM.
5. **Everything in one container, one executable at its heart.** Selkies is a single Rust program that serves the web client and the stream, hosts the compositor, manages the windows, and runs the session's audio, bus, and print queue from its own bundle. It runs with your application inside a single OCI container built on `docker-baseimage-selkies`, managed by the s6 init system.

## What the platform gives you

- **A desktop in the browser.** Full desktop environments (KDE Plasma, XFCE, MATE, i3, and more) or single applications streamed over WebSockets with H.264, H.265, VP8, VP9, or AV1 encoding, each on the GPU where the card carries it.
- **Zero copy GPU encoding.** On Wayland and X11 alike, frames are rendered and encoded on the GPU without ever touching system RAM, for Intel, AMD, and Nvidia hardware.
- **Runs anywhere.** The CPU encoding path is efficient enough to serve 1080p60 sessions from budget mini PCs and ARM boards. A GPU is optional, not required.
- **A complete client, not just video.** Audio in both directions, clipboard sync, file upload and download, gamepad passthrough for up to four players, touch and virtual trackpad support for mobile, IME input, and multi user session sharing.
- **Containers first.** Everything ships as OCI images built on the LinuxServer.io baseimage ecosystem, with the same PUID, PGID, and volume conventions used across all LinuxServer images.
- **An orchestration story.** [SealSkin](components/sealskin.md) provides a turnkey multi user VDI layer on top of these images, and serves as a reference implementation if you want to build your own.
- **An agentic story.** [Pelorus](components/pelorus.md) exposes desktops to LLM agents with text based desktop state and a computer use API.

## The layers

From the browser down to the application:

| Layer | Component | What it does |
| --- | --- | --- |
| Client | Selkies web client (dashboard) | Renders video with WebCodecs, plays Opus audio, captures input, provides the sidebar UI, file transfer, clipboard, gamepads, and sharing |
| Transport | WebSockets over HTTPS | Binary video, audio, and input messages, served by Selkies itself on the container's ports |
| Server | Selkies (Rust) | Session orchestration: serves HTTP and auth, launches the session, wires capture to the socket, injects input, manages clipboard, files, and settings |
| Video | Pixelflux (Rust crate linked into Selkies) | Captures the framebuffer, detects damage, encodes H.264, H.265, VP8, VP9, AV1, or JPEG, CPU or GPU. In Wayland mode pixelflux itself hosts the compositor, in X11 mode it captures the X server through DRI3 or its shared framebuffer |
| Audio | Pcmflux (Rust crate linked into Selkies) | Captures PulseAudio output and encodes Opus for the browser, plus microphone return |
| Display server | Smithay based Wayland compositor (inside pixelflux), or XLibre Xvfb on X11 | Virtual framebuffer in userspace, on GPU or CPU. The X11 server is a patched Xvfb from the Selkies bundle with glamor and DRI3 whose screen also lives on the GPU |
| Window management | The Selkies window manager and optional desktop shell (single apps and Webtop `latest`), KDE Plasma or another desktop environment (other Webtops) | Window placement, decoration, tiling, desktop shell |
| Packaging | docker-baseimage-selkies | s6 services, GPU detection, hardening, user management, all the LinuxServer.io container conventions |

## The stack at a glance

```mermaid
graph TD
    B[Web Browser] -->|HTTPS / WebSockets| S[Selkies server]
    S --> PF[Pixelflux video capture and encode]
    S --> PC[Pcmflux audio capture and encode]
    S --> I[Input injection]
    PF --> C[Smithay Wayland compositor or XLibre Xvfb, with the Selkies window manager or KDE]
    C --> A[Your application or desktop]
    subgraph Container based on docker-baseimage-selkies
        S
        PF
        PC
        I
        C
        A
    end
```

Every layer of that diagram has its own page in the [Components](components/index.md) section.

## Single application vs full desktop

The platform ships in two flavors that share the same machinery:

- **Single application containers** such as `linuxserver/chromium` or `linuxserver/firefox` run one app alone under the built in Selkies window manager, maximized so the app looks native in the browser tab. The [Selkies Desktop](components/selkies-desktop.md) shell, one menu entry or one variable away, adds a panel, start menu, taskbar, and file manager when you want multi window capability without a full desktop environment.
- **Webtop containers** run a complete desktop. `latest` is Selkies' own desktop on Ubuntu, and the flagship desktop environment experience is KDE Plasma running natively on Wayland (the `ubuntu-kde` tag), with additional flavors across Ubuntu, Debian, Fedora, Arch, and Alpine bases. See the [support matrix](user-guide/apps.md#webtop-full-desktops) for which flavors run Wayland today.

## Beyond a single container

- **[SealSkin](components/sealskin.md)** is the orchestration layer: a self hosted platform that launches these containers on demand for many users and applications. Use it as a turnkey VDI, or read its source as a reference for building your own platform on these images.
- **[Pelorus](components/pelorus.md)**, built into Selkies, turns a session into an agent operable environment. The desktop and its applications are represented as text so a chat LLM can drive them, with screenshots available when vision is needed. It reads windows from the Selkies window manager and is enabled with a single environment variable.
- **[Pixelflux](components/pixelflux.md)** and pcmflux are Rust crates with Python bindings published on PyPI, so the capture and encode pipeline can be embedded in your own projects without any of the container tooling.

## Design values

- **Minimal commands first.** Every container should work with `docker run --rm -it --shm-size=1gb -p 3001:3001 lscr.io/linuxserver/<app> bash`. GPU flags, volumes, and tuning are additive layers, not prerequisites. This is also the debugging philosophy: strip back to the minimal command, confirm it works, then add options one at a time.
- **CPU is a first class citizen.** The platform is tuned so that commodity hardware without any GPU can serve smooth sessions. Hardware encoding is an optimization, never a requirement.
- **Two display stacks, one pipeline.** Wayland and X11 sessions both render and encode on the GPU with zero copy, and without a GPU both use the same CPU encoders. Pick the stack by what the application or desktop runs best on, not by performance.
- **HTTPS always.** Modern browser APIs used by the client (WebCodecs in particular) require a secure context. Every container serves HTTPS with a self signed certificate on port 3001 out of the box.
- **Open source end to end.** Every layer, from the compositor to the mobile apps, is open source and developed in public.

## About this documentation

- The **User Guide** is for people running the prebuilt containers.
- The **Developer Guide** is for people building images on top of the baseimages or integrating the underlying libraries.
- The **Components** section is a map of the subprojects that make up the whole platform, with a page for each.
- The upstream project lives at [selkies.io](https://selkies.io/) and its own reference documentation at [docs.selkies.io](https://docs.selkies.io/). These pages describe the platform as LinuxServer.io packages and ships it.
