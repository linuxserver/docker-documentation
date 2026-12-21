# Baseimage Internals

What actually happens inside a Selkies container, boot order, services, and the files involved. Reference material for image builders and anyone debugging a container from the inside.

## Build composition

The baseimage Dockerfile is a single stage that installs, onto a LinuxServer.io distro base (Debian, Ubuntu, Alpine, Fedora, Arch, or Kali):

- **The Selkies release bundle** for the release pinned in `SELKIES_RELEASE`, the glibc build (musl on Alpine) for the image's architecture, unpacked at `/opt/selkies` with `selkies` and `selkies-desktop` linked onto `/usr/bin`. The bundle is the whole session runtime: the server with its web client compiled in, the window manager, the desktop shell, Pelorus, a patched XLibre Xvfb (screen pixmap on the GPU, spare outputs for second displays, explicit DRI3 sync, a fake vblank at the capture rate, a GPU semaphore after the capture blit, and a framebuffer shared with the capture), Xwayland, PulseAudio, `dbus-daemon`, and CUPS. Nothing is compiled in the image.
- **The interposers** copied out of the bundle: the input interposer (`/usr/lib/selkies_input_interposer.so`, with `selkies_joystick_interposer.so` linked to it), the V4L2 webcam interposer (`/usr/lib/selkies_v4l2_interposer.so`), and fake udev (`/opt/lib/libudev.so.1.0.0-fake`), each with a `_32` build beside it.
- **The stock web client on disk** at `/usr/share/selkies/web`, extracted from the release's source archive, which the init brands with the image's icon and title for hosts that serve the client themselves. Selkies serves its own embedded copy.
- Mesa, VA-API drivers, Vulkan loaders, the Nvidia EGL Wayland and GBM glue, GTK and Qt theming (Breeze icons and cursors, client side decoration buttons set to minimize, maximize, close), fonts including a regular weight Noto CJK, two terminals (`xfce4-terminal` and `foot`), X11 utilities, the `/lsiopy` Python virtualenv, proot-apps, the Steam installer shim, the Docker in Docker user mapping and `dind` helper (but not Docker itself), and passwordless sudo for `abc`.

Baked ENV defaults worth knowing: `HOME=/config`, `DISPLAY=:1`, `TITLE=Selkies`, `SELKIES_ENCODER="h264enc,h265enc,vp8enc,vp9enc,av1enc,jpeg"`, `SELKIES_RATE_CONTROL_MODE="crf,cbr"`, `SELKIES_ENABLE_BASIC_AUTH=false`, `SELKIES_VIDEO_STREAMING_MODE=false`, `SELKIES_ALLOWED_ORIGINS="*"`, `SELKIES_APP_LOGS=false`, `SELKIES_QUARANTINE_XDG=off`, `START_DOCKER=true`, `DISABLE_DRI3=false`, `NVIDIA_DRIVER_CAPABILITIES=all`, `QT_QPA_PLATFORMTHEME=gtk3`, `__GL_SYNC_TO_VBLANK=0`, and the interposer paths in `SELKIES_INTERPOSER`, `SELKIES_WEBCAM_INTERPOSER`, and `FAKE_UDEV_LIB`.

## Boot: the init chain

The Selkies oneshots hook into the standard LSIO s6 chain right after `init-os-end` (so PUID and PGID remapping, Docker mods, and custom files all run in their usual order around them):

```
init-os-end
 └─ init-selkies (marker)
     └─ init-selkies-config
         └─ init-video
             └─ init-selkies-end → init-config → ... → init-services
```

**`init-selkies-config`** is the big one. It mostly translates container variables into Selkies settings, writing them into the s6 container environment so `svc-selkies` and every session process sees them:

- **Mode**: `PIXELFLUX_WAYLAND=true` (or `SELKIES_WAYLAND`) selects the labwc style paths (`$HOME/.config/labwc`, `/defaults/autostart_wayland`) the window manager reads on Wayland, otherwise the Openbox style paths (`$HOME/.config/openbox`, `/defaults/autostart`). In Wayland mode it sets `WAYLAND_DISPLAY=wayland-0` and `DISPLAY=:0` for the session.
- **First run copies**: the autostart file is copied into that directory only if it does not exist yet (persistent, user editable). The image's `/defaults/menu.xml` and `/defaults/menu_wayland.xml` are copied to `/etc/xdg/openbox/menu.xml` and `/etc/xdg/labwc/menu.xml` on every boot, where the window manager reads them beneath any `menu.xml` the user keeps.
- **Runtime directory**: points `XDG_RUNTIME_DIR` at `$HOME/.XDG` and `XAUTHORITY` inside it, which is where the session bus, the interposer sockets, and the print queue's socket live, points `CUPS_SERVER` at that queue unless you set it or turned printing off, and mounts a tmpfs on `/tmp` for a privileged container about to run Docker.
- **The window manager**: sets `SELKIES_WM=true` when the image's session script is the stock one (it carries the `# selkies-session` marker), and then on Wayland `SELKIES_WAYLAND_SOCKET_INDEX=0` so applications reach the compositor on `wayland-0`.
- **Hardening**: applies every hardening variable, permission stripping of `sudo`, terminals, and the open tools, sudoers corruption, removing terminals from the image's menus, and locking the autostart read only when `RESTART_APP` is on, and maps the window manager switches (`NO_DECOR`, `NO_FULL`, `DISABLE_*_BUTTON*`, `DISABLE_MOUSE_BUTTONS`, `HARDEN_KEYBINDS`, `RESTART_APP`) onto `SELKIES_WM_*`, `SELKIES_APP_RESTART`, and `SELKIES_SESSION_SWITCH`. The details are in the [Security guide](../user-guide/security.md).
- **Identity and branding**: `SELKIES_BASIC_AUTH_USER` from `CUSTOM_USER` when `PASSWORD` is set, `SELKIES_UI_TITLE` from `TITLE`, `SELKIES_UI_ICON` from the image's icon, the on disk client's `manifest.json`, and `XCURSOR_THEME=breeze_cursors`.
- **Pelorus**: with `PELORUS=true`, `SELKIES_PELORUS=true` and the accessibility switches for GTK and Qt, plus the translation of the legacy `PELORUS_*` provider variables.
- **GPU env**: with exactly one render node and nothing set, points `DRI_NODE` (and on Wayland `DRINODE`) at it.
- **Input and webcam devices**: creates the gamepad device nodes (`/dev/input/js0-3` and event nodes) and sets the global `LD_PRELOAD` for the interposer and fake udev unless `NO_GAMEPAD` is set (which instead locks the gamepad settings off), and creates `/dev/video0` with the V4L2 interposer preloaded and the webcam settings on unless `NO_WEBCAM` is set.
- **WebRTC**: switches `SELKIES_MODE` to `webrtc` and the dual mode switch on when any WebRTC variable is set, and keeps the switch off otherwise.
- **Legacy names**: copies the legacy `SELKIES_H264_*`, clipboard, and dashboard variables onto their current names and rewrites `x264enc` in the encoder list.
- **Housekeeping**: syncs proot-apps into the user home (with `bwrap` linked to its proot), generates the `LC_ALL` locale if the image lacks it, migrates emulator configs from an older gamepad id, removes unmodified copies of the old default menus and labwc `rc.xml` from the home, and links the Steam shim (`/usr/local/bin/steam`, marked `#SELKIESSHIM`) to `/usr/bin/steam` when nothing is there, so `steam` runs the installer in `/steam.sh` until a real launcher exists. `NO_STEAM=true` removes both.

**`init-video`** fixes `/dev/dri` and `/dev/dvb` group permissions for `abc` (creating a matching group for the device GID when needed), auto enables `AUTO_GPU` on x86_64 when a render node exists and nothing was configured, probes whether older Intel hardware needs the `i965` VA-API driver, and turns `SELKIES_AUTO_GPU` off on X11 when `DISABLE_DRI3=true`. The Nvidia EGL, Vulkan, GBM, and GLX vendor setup is not done here: `selkies session` writes the loader files it needs into the runtime directory itself, without root.

## The services

| Service | Behavior |
| --- | --- |
| `svc-selkies` | Runs `selkies session` as `abc` with the runtime directory, the stock or image session scripts (`--session="bash /defaults/startwm.sh"`, `--wayland-session="bash /defaults/startwm_wayland.sh"`), the listeners (every interface, or `0.0.0.0` with `DISABLE_IPV6`, or your `SELKIES_ADDR`), `CUSTOM_PORT` and `CUSTOM_HTTPS_PORT`, the certificate pair in `/config/ssl/`, and basic auth when `PASSWORD` is set. Every other setting comes from the environment. It first drops the interposers from its own `LD_PRELOAD`, they are meant for session applications, not the server |
| `svc-docker` | Only with a privileged container, `START_DOCKER` not `false`, and no mounted Docker socket: fetches the static Docker release (or `DOCKER_VERSION`) with the buildx and compose plugins on first start if `dockerd` is missing, then runs the inner Docker daemon. A failed download leaves Docker off and the rest of the container running |
| `svc-app-exit` | Only with `EXIT_ON_APP_CLOSE=true`: waits for the autostart application to start, then halts the container once it and everything it started have exited, read from the lock the window manager holds for it |

`selkies session` then does what used to be half a dozen services: it starts Xvfb on `:1` (with `-glamor -dri <node>` when a render node is selected) or brings up the Wayland compositor and Xwayland, starts the session's D-Bus buses, PulseAudio (or PipeWire where the image ships it), and CUPS from the bundle, runs the window manager and the desktop shell when they are on, runs the session script, and restarts a desktop that exits with a growing backoff. The window manager runs the autostart file and restarts it under `SELKIES_APP_RESTART`.

## Internal port map

| Port | Owner | Exposure |
| --- | --- | --- |
| 3000 | Selkies, plain HTTP | Published, for a reverse proxy |
| 3001 | Selkies, HTTPS | Published, everything user facing |

The web client, the API, the token control plane, Pelorus, and Computer Use all answer on those two ports. Computer Use takes a listener of its own only when `SELKIES_COMPUTER_USE_BIND` (or `PIXELFLUX_CU`) names one.

## Session wiring

The stock `/defaults/startwm.sh` and `/defaults/startwm_wayland.sh` in the baseimage are placeholders: they carry the `# selkies-session` marker that turns the window manager on, and only sleep (the Wayland one also starts the AT-SPI registry under `PELORUS`), because the window manager runs the application. A single application image never needs to touch them.

Downstream desktops override these files wholesale. Without the marker the init leaves `SELKIES_WM` off, the compositor listens on `wayland-1`, and the image's script starts its own compositor as a client of it (for example `WAYLAND_DISPLAY=wayland-1 startxfce4 --wayland`, Sway, or `kwin_wayland` for KDE), which serves `wayland-0` to the desktop's applications, see [Building Custom Images](building-images.md#case-study-docker-webtop-ubuntu-kde-full-desktop). Selkies already runs PulseAudio, or PipeWire and WirePlumber where the image ships them, so a desktop script checks for the PipeWire socket before starting its own.

## Things inherited from the LSIO base

Not implemented here, but always available: `PUID`, `PGID`, `TZ`, `UMASK`, `DOCKER_MODS`, `/custom-cont-init.d`, and `/custom-services.d`. Those hooks are the subject of [Customizing Containers](customization.md).
