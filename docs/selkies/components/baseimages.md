# Selkies Baseimages

**Repository:** [linuxserver/docker-baseimage-selkies](https://github.com/linuxserver/docker-baseimage-selkies) · **Registries:** `ghcr.io/linuxserver/baseimage-selkies`, `lsiobase/selkies`

`docker-baseimage-selkies` is the packaging layer of the platform, the image every Webtop and single application container is built FROM. It installs the Selkies release bundle onto a LinuxServer.io distro base and adds GPU detection, gamepad and webcam device setup, hardening, and the LinuxServer.io s6 service machinery, so that a downstream image only has to install an application and say how to start it.

This page is the component overview. The [Developer Guide](../developer-guide/index.md) covers building on it ([Building Custom Images](../developer-guide/building-images.md)) and its internals in depth ([Baseimage Internals](../developer-guide/baseimage-internals.md)).

## Available distros

One branch and tag per base distribution, all for x86_64 and aarch64:

| Distro | Tag |
| --- | --- |
| Alpine | `alpine324` |
| Arch | `arch` |
| Debian | `debiantrixie` |
| Fedora | `fedora44` |
| Kali | `kali` |
| Ubuntu | `ubunturesolute` |

There is deliberately **no `latest` tag** for base images. Downstream images pin a distro tag, for example `FROM ghcr.io/linuxserver/baseimage-selkies:debiantrixie`. A `dev` tag, based on the latest Ubuntu and the head of the Selkies codebase, exists for integration testing.

## What is inside

- **The LSIO foundation**: each tag builds on the corresponding LinuxServer.io distro baseimage, inheriting s6-overlay init, the `abc` user with PUID and PGID remapping, `TZ`, Docker mods, and the `/custom-cont-init.d` and `/custom-services.d` hooks.
- **The Selkies bundle** for the pinned release, unpacked at `/opt/selkies` (the glibc build, or musl on Alpine), with `selkies` and `selkies-desktop` on `/usr/bin`. It is one self contained install: the [Selkies](selkies.md) server with its web client compiled in, [pixelflux and pcmflux](pixelflux.md), the [Selkies window manager and desktop shell](selkies-desktop.md), [Pelorus](pelorus.md), a patched XLibre Xvfb, Xwayland, PulseAudio, `dbus-daemon`, and CUPS. Nothing is compiled in the image, and no labwc, Openbox, Nginx, or separate X server is installed.
- **The interposers**: the input interposer, the V4L2 webcam interposer, and fake udev, copied out of the bundle to `/usr/lib/selkies_input_interposer.so`, `/usr/lib/selkies_v4l2_interposer.so`, and `/opt/lib/libudev.so.1.0.0-fake`, with 32 bit builds beside each.
- **The web client on disk**: a copy of the stock client at `/usr/share/selkies/web`, branded with the image's icon and title, for hosts such as SealSkin that serve the client themselves. Selkies serves its own embedded copy.
- **GPU userspace**: Mesa, VA-API drivers (including Intel's media driver and the i965 shaders on x86_64), Vulkan loaders, and the Nvidia EGL glue for Wayland and GBM.
- **Quality of life**: passwordless sudo for the desktop user, a terminal (`xfce4-terminal` for X11, `foot` for Wayland), locale generation on demand for `LC_ALL`, `proot-apps` synced into the user home for persistent app installs, the built in [Steam installer](../user-guide/installing-apps.md#steam-built-in-reinstalls-itself), and Docker in Docker support for privileged containers with Docker itself fetched on first start.

## The runtime in one diagram

```mermaid
graph TD
    subgraph s6 services
        SELKIES[svc-selkies: selkies session as abc]
        DOCKER[svc-docker: dockerd when privileged]
        EXIT[svc-app-exit: EXIT_ON_APP_CLOSE]
    end
    SELKIES -->|HTTP 3000 / HTTPS 3001| WEB[web client and /api]
    SELKIES --> DISP[Wayland compositor in process, or Xvfb]
    SELKIES --> PLUMB[session D-Bus, PulseAudio, CUPS]
    SELKIES --> WM[Selkies window manager and optional desktop shell]
    SELKIES --> DE[startwm script: placeholder or a full desktop]
    WM --> APP[autostart application]
```

At startup a chain of one shot init scripts translates the container variables into Selkies settings: Wayland or X11 mode selection, first run copy of the autostart into `/config`, the image's `menu.xml` into `/etc/xdg`, whether the built in window manager runs, hardening (the `HARDEN_*` and `DISABLE_*` family and their window manager equivalents), GPU detection and permission fixes, and gamepad and webcam device setup. Then `svc-selkies` starts `selkies session`, which brings up everything else.

## The two session modes

- **Wayland**: Selkies hosts the virtual compositor in process. Single application images put their windows straight on it under the Selkies window manager, which also runs Xwayland for X11 applications; full desktop Webtops nest their own compositor (KWin, labwc, Sway) on it. `PIXELFLUX_WAYLAND=true` is baked into images whose application or desktop runs on Wayland.
- **X11**: the bundle's XLibre Xvfb on `:1`, with its screen on the GPU through glamor and DRI3 when one is mounted, managed by the Selkies window manager for single apps or the desktop's own window manager. Selected with `PIXELFLUX_WAYLAND=false`, and the stack for applications and desktops that run best on X11.

Both stacks encode with zero copy on a GPU and share the same CPU encoders without one.

## The downstream contract

A downstream image customizes the base by providing a handful of well known files:

| File | Purpose |
| --- | --- |
| `/defaults/autostart_wayland` and `/defaults/autostart` | The command that launches your app (Wayland and X11 variants), run and supervised by the window manager |
| `/defaults/menu_wayland.xml` and `/defaults/menu.xml` | Optional entries for the right click root menu, added above the built in ones |
| `/defaults/startwm_wayland.sh` and `/defaults/startwm.sh` | Replace the whole session for full desktop images |
| `/usr/share/selkies/www/icon.png` | The app icon used for the favicon, the installed web app, and the dashboard |

Plus `ENV TITLE`, and whatever packages the app needs. That is the entire interface, [Building Custom Images](../developer-guide/building-images.md) walks through real examples.

## Versioning and builds

Images rebuild on a weekly package check cadence and on baseimage changes, through the standard LinuxServer.io Jenkins pipeline. The Selkies release is pinned with the `SELKIES_RELEASE` build argument. Each downstream repository (chromium, webtop, and the rest of the fleet) is triggered from its own upstream signal, app version bumps or OS package updates, so the whole catalog stays current without manual intervention.
