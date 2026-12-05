# Components

The platform is built from focused subprojects, each independently useful, each documented here with what it is, how it works, and where it sits in the stack.

## The map

```mermaid
graph TD
    subgraph Clients
        BR[Web browser client]
        EXT[SealSkin extension and mobile apps]
        AI[LLM agents]
    end
    subgraph Orchestration
        SS[SealSkin server]
        REG[SealSkin apps registry]
    end
    subgraph "App containers (one per session)"
        SEL[Selkies server]
        PF[Pixelflux video]
        PCM[Pcmflux audio]
        PEL[Pelorus]
        WM[Selkies window manager, or KDE Plasma and other desktops]
        SD[Selkies Desktop shell]
        APP[Application]
    end
    BI[docker-baseimage-selkies] -.packages everything above the line.-> SEL
    EXT --> SS
    SS --> REG
    SS -->|launches| SEL
    BR --> SEL
    AI --> PEL
    PEL --> SEL
    SEL --> PF
    SEL --> PCM
    PF --> WM
    WM --> APP
    SD -.optional shell.-> WM
```

## The projects

| Component | One line | Layer |
| --- | --- | --- |
| [Selkies](selkies.md) | The streaming server, session launcher, and web client in one Rust executable: protocol, HTTP, input, audio, clipboard, files, sharing | Session server |
| [Pixelflux and Pcmflux](pixelflux.md) | Capture and encoding engines for video (including the in process Wayland compositor) and audio, Rust crates of the Selkies repository | Media pipeline |
| [Selkies Baseimages](baseimages.md) | The OCI baseimages that package the Selkies bundle with s6, GPU detection, hardening, and LSIO conventions | Packaging |
| [Selkies Desktop and Window Manager](selkies-desktop.md) | The built in window manager for single app containers, and the panel, start menu, and desktop shell over it | Window management and shell |
| [SealSkin](sealskin.md) | Self hosted orchestration: users, auth, on demand container launching, extensions, and mobile apps | Orchestration |
| [SealSkin Apps Registry](sealskin-apps.md) | The YAML app manifests and autostart scripts that define the launchable catalog | Orchestration data |
| [Pelorus](pelorus.md) | Agentic interface built into Selkies: the desktop as text, actions on it, and a model that drives it | Agent layer |

## How a frame reaches your eyeball

To make the layering concrete, here is the life of one frame in a Wayland mode container:

1. The application renders into a buffer that is a client surface of the headless Smithay compositor **pixelflux** hosts inside the Selkies process, placed and framed by the **Selkies window manager** (or into a nested KWin on KDE, itself a client of that compositor). On X11 the application instead draws into the bundle's XLibre Xvfb, whose screen pixmap lives on the GPU when one is mounted, and pixelflux blits it out through DRI3, or reads the shared framebuffer in place without one.
2. Pixelflux composites the output, or takes a window that covers the whole output as the frame directly. If a GPU holds the framebuffer and the encoder lives on the same GPU, the frame is passed as a DMA-BUF straight into NVENC or VA-API, zero copy, for any codec the card carries. Otherwise it is read back and encoded on CPU.
3. Only what changed gets encoded at all; a static screen costs almost nothing, still areas beside motion are refined, and after motion stops a high quality paint over pass restores perfect detail.
4. The encoded frame, with a small binary header, is broadcast by **Selkies** over the WebSocket to every connected viewer with backpressure control per client.
5. Selkies serves that WebSocket alongside the web client, file downloads, basic auth, and the optional Pelorus API, all on one HTTPS port.
6. In your browser, the **web client** decodes with WebCodecs and paints to a canvas, while sending your input, clipboard, mic, and gamepad state back up the same socket.

Everything above ships in one container image built on **docker-baseimage-selkies**, and **SealSkin** launches, secures, and reaps such containers on demand.
