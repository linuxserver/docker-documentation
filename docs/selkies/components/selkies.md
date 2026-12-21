# Selkies

**Repository:** [selkies-project/selkies](https://github.com/selkies-project/selkies) · **License:** MPL-2.0 · **Website:** [selkies.io](https://selkies.io/) · **Upstream docs:** [docs.selkies.io](https://docs.selkies.io/)

Selkies is the heart of the platform: a ground up, web native remote desktop protocol and the server, session launcher, window manager, desktop shell, and web client that implement it. It began in the Selkies project founded by Dan Isla (ex Google, ex NASA) with Seungmin Kim, targeting cloud gaming class remote desktops for Linux, and it is developed today in partnership between the Selkies organization and LinuxServer.io.

## One executable, one bundle

`selkies` is a single Rust executable with no Python interpreter behind it. The HTTP control plane, the WebSockets data plane, an in tree WebRTC stack, display management, input, clipboard, gamepads, the virtual camera, audio control, and the file, printing, apps, recording, and screenshot routes all live in it, with [pixelflux and pcmflux](pixelflux.md) linked in as Rust crates and the web client compiled into the binary.

Each release ships a self contained **bundle** per architecture and C library: the server, the `selkies-desktop` shell, a patched XLibre Xvfb, Xwayland, PulseAudio, `dbus-daemon`, CUPS, and the gamepad and webcam interposers. The baseimages install the glibc bundle (musl on Alpine) at `/opt/selkies`, with `selkies` and `selkies-desktop` linked onto `/usr/bin`, so the display server, sound server, session bus, and print scheduler a session uses all come from Selkies itself.

## What the server does

`selkies session` owns the whole session inside a container:

- **The display**: starts the Xvfb on X11, or on Wayland hosts its own headless compositor in process, and manages outputs, resizing, scaling, and second displays.
- **The session plumbing**: runs the session's D-Bus buses, its PulseAudio (or the PipeWire an image ships), and its CUPS queue, then the desktop script the image provides, restarting a desktop that exits with a growing backoff.
- **Windows**: with `SELKIES_WM` on, the built in [window manager](selkies-desktop.md#the-window-manager) places, frames, and focuses every window on either backend and runs the image's autostart; with `SELKIES_DESKTOP` on, the [Selkies Desktop](selkies-desktop.md) shell runs over it.
- **Video**: drives [pixelflux](pixelflux.md) capture and encoding, and broadcasts encoded frames to every connected client with per client backpressure, so one slow viewer does not degrade the rest. An opt in [WebRTC transport](../user-guide/webrtc.md) carries the same video and Opus streams over UDP with a priority pacer, FlexFEC, and congestion control; clients can switch transports at runtime.
- **Audio out**: pcmflux captures the PulseAudio `output.monitor` source and Opus encodes at up to 510kbps, with Opus RED redundancy against packet loss. ALSA applications are bridged to the session's PulseAudio.
- **Microphone in**: receives audio from the browser and plays it into a virtual source that session apps consume as a normal mic.
- **Input**: injects keyboard, mouse, touch, and scroll. On Wayland, injection goes through the compositor's seat with an xkbcommon keymap; on X11, through XTEST with a spare keycode overlay for unicode and IME text. Gamepads are handled by per slot Unix socket servers feeding the input interposer (below), or by kernel uinput devices where `/dev/uinput` is writable.
- **Clipboard**: bidirectional, event driven sync, XFixes selection events on X11 and the compositor's data control on Wayland, with formatted text, optional binary (image) support, and chunked transfer for large payloads. A Wayland copy also reaches X11 applications through Xwayland.
- **HTTP and auth**: serves the web client, the API, plain HTTP, and HTTPS on the container's ports itself, with basic auth, the `SUBFOLDER` prefix, certificate reload, and security headers. There is no web server in front of it.
- **Files**: receives uploads into the session and serves the file browser, downloads, and folder archives under `/api/files/`, paced against the video stream.
- **Printing**: runs a CUPS queue as the session user and hands each printed document to the browser as a PDF.
- **Apps**: runs proot-apps installs, removals, and updates as server jobs with a live console, for the dashboard's apps panel.
- **Operator API**: lists and closes connected pages, starts and stops a fragmented MP4 recording with audio, takes screenshots, and switches the session between the desktop and the application alone, under `/api`, with an audit webhook that reports every transfer, print, connection, and recording.
- **Pelorus and Computer Use**: serves the [Pelorus](pelorus.md) agent page and API when `SELKIES_PELORUS` is on, and the Computer Use API on the same port when a Computer Use token is set.
- **Settings and stats**: pushes the sanitized settings schema to the client (this is what builds the dashboard, including which controls are locked), and streams CPU, GPU, memory, and network stats.
- **Sharing and roles**: manages controller, view only, and player 2 to 4 roles, either via URL fragments (`#shared`, `#player2`, with a second page on the plain address joining as a controller) or, in secure deployments, via a token table posted to `/api/tokens` with `SELKIES_MASTER_TOKEN` or read from `SELKIES_TOKENS_FILE`, which is what [SealSkin](sealskin.md) uses for its collaboration rooms. A page holds its token in the URL fragment, where no proxy log sees it. Every route and every input message is held to the role its credential carries.

Configuration is uniform: every setting is simultaneously a CLI flag (`--framerate`) and an environment variable (`SELKIES_FRAMERATE`), with the value syntax (ranges, enums, `|locked`) described in the [Configuration Reference](../user-guide/configuration.md). The protocol itself is documented in [The Streaming Protocol](../developer-guide/protocol.md).

## The web client

The client lives in the same repository under `web/` and is compiled into the executable:

- **selkies-web-core**: the engine, in TypeScript. Connects the WebSocket, demultiplexes binary frames, decodes H.264, H.265, VP8, VP9, or AV1 with WebCodecs `VideoDecoder`, JPEG stripes with `createImageBitmap`, and Opus in a worker, renders to canvas, plays audio through an AudioWorklet, and captures all input including trackpad gestures and pointer lock. It exposes a documented `postMessage` API so any UI can be built on top of it.
- **selkies-dashboard**: the one dashboard, in React and TypeScript, described in [Using the Web Client](../user-guide/web-client.md) and fully internationalized. It draws three layouts of the same panels: the sidebar (`default`), the floating toolbar (`wish`), and a docked round button (`edge`), chosen with `SELKIES_UI_LAYOUT` and switchable from the page. Browsers without WebCodecs audio get Opus decoded by a WebAssembly build of libopus, so Safari and older Firefox still carry sound, the microphone, and the webcam over WebSockets.
- **universal-touch-gamepad**: an on screen touch gamepad that injects itself into the browser's Gamepad API with configurable layouts.

A deployment that serves its own client points `SELKIES_WEB_ROOT` at a directory holding its `index.html`. The baseimages also keep a copy of the stock client on disk at `/usr/share/selkies/web`, which hosts such as SealSkin serve themselves.

## The gamepad trick

Two small C addons, shipped in the bundle, make plug and play gamepads work in unprivileged containers with no kernel devices:

- **input-interposer**: an `LD_PRELOAD` library that intercepts `open()` calls to `/dev/input/js*` and `/dev/input/event*` and transparently redirects them to Unix sockets served by Selkies, faithfully emulating the Linux joystick and evdev APIs (ioctls included). Apps think they opened a real Xbox 360 pad. It works in the other direction too: a preloaded application that opens `/dev/uinput` to create its own virtual device (Steam Input, a remapper) gets a socket backed device that sibling applications discover through fake udev, and with `SELKIES_PUBLISH_INPUT_DEVICES` the same pool carries a copy of the session keyboard and pointer for applications that enumerate evdev directly.
- **fake-udev**: a stub `libudev` that makes device enumeration APIs report the synthetic pads with a plausible sysfs hierarchy, for apps and engines (SDL, browsers) that discover devices through udev rather than by opening device nodes.

The baseimages install them at `/usr/lib/selkies_input_interposer.so` and `/opt/lib/libudev.so.1.0.0-fake`, with 32 bit builds beside them (`_32`), and preload them for session applications automatically; `NO_GAMEPAD=true` turns the whole mechanism off. Where `/dev/uinput` is writable Selkies registers real kernel devices instead, which need no preload, and a game's force feedback on either path is played back on the controller in the browser. A third preload, the V4L2 interposer at `/usr/lib/selkies_v4l2_interposer.so`, backs the virtual webcam the same way.

## Ports (inside a container)

| Port | What |
| --- | --- |
| 3000 | Plain HTTP, for a reverse proxy that terminates TLS (`CUSTOM_PORT`) |
| 3001 | HTTPS on the certificate in `/config/ssl/`, a self signed one minted there on first start (`CUSTOM_HTTPS_PORT`) |

Both are served by Selkies itself: the web client, the data WebSocket at `/api/websockets`, WebRTC signaling at `/api/webrtc/signaling`, the file browser at `/api/files/`, printed documents, the operator API, the token control plane at `/api/tokens` (which only the master token unlocks), and Pelorus and Computer Use when they are on. Nothing else listens.

## Relationship to the rest of the stack

Selkies does not do process supervision, GPU device permissions, user and PUID mapping, hardening of the image's binaries, or app packaging. All of that belongs to the [baseimage](baseimages.md), which translates its container variables into Selkies settings and starts `selkies session` under s6. Capture and encoding live in the [pixelflux and pcmflux](pixelflux.md) crates of the same repository, which remain usable on their own.
