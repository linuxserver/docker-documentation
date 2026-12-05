# Security and Hardening

Read this page before exposing any Selkies container beyond your local machine.

## The threat model in one paragraph

!!! warning "This container provides privileged access to the host system"
    The web interface includes a terminal with **passwordless sudo**. Any user who can reach the GUI can gain root inside the container, install arbitrary software, and probe your local network. Do not expose it to the internet unless you have secured it properly.

Treat a Selkies session like an SSH login to a machine on your network, because functionally that is what it is.

## HTTPS is required

Modern browser features the client depends on, WebCodecs for video and audio in particular, only work in a secure context. That is why:

- Port `3001` serves HTTPS with a self signed certificate and is the port you browse to directly.
- Port `3000` serves plain HTTP and exists **only** to sit behind a reverse proxy that terminates TLS.

## Authentication layers

**By default there is no authentication.** Your options, from weakest to strongest:

1. **HTTP basic auth**: set `CUSTOM_USER` and `PASSWORD`, and Selkies itself asks for the login on both ports. Adequate for a trusted home LAN, nothing more. To keep the password out of the environment, `SELKIES_BASIC_AUTH_PASSWORD_FILE` reads it from a file such as a Docker secret, see the [Configuration Reference](configuration.md#server-and-diagnostics).
2. **Reverse proxy with real auth**: for anything internet facing, put the container behind a reverse proxy such as [SWAG](https://github.com/linuxserver/docker-swag) with a robust authentication mechanism (Authelia, Authentik, OAuth2 proxy, client certificates). See [Reverse Proxy](reverse-proxy.md).
3. **SealSkin**: if you are serving multiple users or apps, [SealSkin](../components/sealskin.md) handles sign in and only proxies sessions to their owners.

## Container isolation options

- Avoid `--privileged` unless you specifically want the Docker in Docker feature. It dramatically widens the blast radius.
- Mounting `/var/run/docker.sock` hands the container control of the host Docker daemon, which is root on the host in practical terms. Only do this deliberately.
- A privileged container downloads Docker from `download.docker.com` and GitHub on its first start unless `START_DOCKER=false`. Pin a release with `DOCKER_VERSION` if you want to know exactly what runs.
- `--security-opt seccomp=unconfined` disables a key Docker security layer. Use it only when a legacy host kernel or old libseccomp genuinely requires it, and treat it as a temporary workaround.

## Embedding and origins

Two settings decide which web pages may reach a session at all. `SELKIES_ALLOWED_ORIGINS` is the cross site WebSocket hijacking guard on the streaming socket; the containers relax it to `*`, so tighten it to your own origin when the container is reachable from the open internet without a proxy. `SELKIES_FRAME_ANCESTORS` is the Content-Security-Policy `frame-ancestors` directive, `'self'` by default, so another site cannot lay the session under clicks meant for itself. A portal that embeds the desktop in a frame from another origin lists that origin there. Both are in the [Configuration Reference](configuration.md#server-and-diagnostics).

## Hardening variables

For kiosk deployments, single app terminals, classrooms, or any situation where the person at the keyboard is not the administrator, the baseimage ships lockdown variables.

Note that the window manager level switches (`HARDEN_OPENBOX`, `NO_DECOR`, `NO_FULL`, `DISABLE_CLOSE_BUTTON`, `DISABLE_WINDOW_BUTTONS`, `DISABLE_MOUSE_BUTTONS`, `HARDEN_KEYBINDS`, `RESTART_APP`) apply to images that run the built in **Selkies window manager**: every single application container and Webtop's `latest` desktop. Each one maps onto a `SELKIES_WM_*` setting the window manager reads. Full desktop Webtops (KDE, XFCE, MATE, i3, LXQt) manage their own windows, so only the desktop wide switches (`HARDEN_DESKTOP` and the `SELKIES_*` locks) matter there. The mechanics are documented in depth in [the developer guide](../developer-guide/building-images.md#the-window-manager-layer).

### Umbrella switches

| Variable | Description |
| --- | --- |
| `HARDEN_DESKTOP` | Enables `DISABLE_OPEN_TOOLS`, `DISABLE_SUDO`, and `DISABLE_TERMINALS`. Also sets the related client settings (`SELKIES_FILE_TRANSFERS`, `SELKIES_COMMAND_ENABLED`, `SELKIES_PRINTING_ENABLED`, `SELKIES_UI_SIDEBAR_SHOW_FILES`, `SELKIES_UI_SIDEBAR_SHOW_APPS`) unless you set them explicitly yourself, and hides the window manager's Desktop mode switch (`SELKIES_SESSION_SWITCH=false`) |
| `HARDEN_OPENBOX` | Window manager lockdown for single app containers. Enables `DISABLE_CLOSE_BUTTON`, `DISABLE_MOUSE_BUTTONS`, and `HARDEN_KEYBINDS`, hides the Desktop mode switch, and flags `RESTART_APP` unless you set it, so the primary application restarts automatically if closed |

### Individual switches

| Variable | Description |
| --- | --- |
| `DISABLE_OPEN_TOOLS` | Disables the `xdg-open` and `exo-open` binaries by removing their execute permissions, so apps cannot spawn arbitrary helpers |
| `DISABLE_SUDO` | Disables `sudo` by removing execute permissions and invalidating the passwordless sudo configuration |
| `DISABLE_TERMINALS` | Disables common terminal emulators and hides them from the image's right click menu entries |
| `DISABLE_CLOSE_BUTTON` | Removes the close button from window title bars (`SELKIES_WM_BUTTONS=minimize,maximize`) |
| `DISABLE_WINDOW_BUTTONS` | Removes the minimize, maximize and close buttons from window title bars (`SELKIES_WM_BUTTONS=none`) |
| `DISABLE_MOUSE_BUTTONS` | Disables the root menu, window list, and window menu the mouse opens (`SELKIES_WM_MENUS=false`), and stops the window manager reading the user's own `rc.xml`, `menu.xml`, and key bind overrides |
| `HARDEN_KEYBINDS` | Disables window manager keybinds that could bypass the other options, such as `alt+f4` to close windows or `alt+escape` for the root menu (`SELKIES_WM_KEYBINDS=false`), and likewise ignores the user's own configuration |
| `RESTART_APP` | Restarts the main application once it and everything it started have exited (`SELKIES_APP_RESTART=true`). The user's autostart script is made read only and root owned to prevent tampering |
| `EXIT_ON_APP_CLOSE` | Stops the whole container once the main application and everything it started have exited, for one shot sessions an orchestrator recreates. Wins over `RESTART_APP` |

### Locking client settings

Any boolean `SELKIES_*` setting can be pinned so the user cannot change it in the sidebar by appending `|locked`:

```bash
-e SELKIES_ENABLE_CLIPBOARD="false|locked"
-e SELKIES_FILE_TRANSFERS="none"
-e SELKIES_UI_SHOW_SIDEBAR="false|locked"
```

See the [Configuration Reference](configuration.md) for the full list and value syntax.

### Example: locked down kiosk browser

```yaml
---
services:
  kiosk:
    image: lscr.io/linuxserver/chromium:latest
    shm_size: 1gb
    environment:
      - HARDEN_DESKTOP=true
      - HARDEN_OPENBOX=true
      - "SELKIES_ENABLE_CLIPBOARD=false|locked"
      - SELKIES_FILE_TRANSFERS=none
      - "SELKIES_UI_SHOW_SIDEBAR=false|locked"
      - NO_DECOR=true
      - "SELKIES_WM_MAXIMIZE=true|locked"
      - "CHROME_CLI=--kiosk https://youtube.com"
    ports:
      - 3001:3001
    restart: unless-stopped
```

Locking the window manager's maximize on (`SELKIES_WM_MAXIMIZE=true|locked`) keeps the app filling the screen with no way to move, minimize, or tile it, and locking the sidebar off entirely (`SELKIES_UI_SHOW_SIDEBAR=false|locked`) is the finishing touch for a true kiosk, the visitor sees nothing but the app.

## Sharing links

The sharing feature generates links that grant access to the running session: view only, or gamepad only for players 2 through 4. A second page opened on the session's plain address joins as a full controller beside the first. The built in links are a **demo of the multi user protocol**, they carry no authentication of their own beyond whatever guards the page, so anyone with the address has the same power as the primary user, including that passwordless sudo terminal. Disable what you do not need:

```bash
-e SELKIES_ENABLE_SHARING=false        # one page holds the session, a second takes it over
-e SELKIES_ENABLE_SHARED=false         # or drop individual links
```

Proper shared sessions need **secure mode**: set `SELKIES_MASTER_TOKEN` and the server ignores the fragments and admits only pages presenting a provisioned token that carries its own role and gamepad slot. The token table is posted to `/api/tokens` with the master token, or read from a file named by `SELKIES_TOKENS_FILE`. [SealSkin](../components/sealskin.md) is the reference orchestrator for it; the upstream [Secure Mode](https://docs.selkies.io/secure-mode) page has the wire details.

## Pelorus and the computer use API

Enabling `PELORUS=true` serves an agent page and API that drive the desktop with the session user's full authority, and forces the accessibility bridge on for all applications, which means any process in the session can read the full UI text of every app. The Pelorus API sits behind the same login as the stream: set `PASSWORD`, or run in secure mode, where it takes a controller's token and refuses viewers. Without either, anyone who reaches the port can drive the desktop through it, exactly as they could through the stream. Details on the [Pelorus](../components/pelorus.md#security) page.

The Computer Use API underneath has its own credential. It requires a bearer token (`SELKIES_COMPUTER_USE_TOKEN`, or the legacy `PIXELFLUX_CU_TOKEN`) and is off without one; with it, it answers at `/api/computer-use` on the container's own ports. `SELKIES_COMPUTER_USE_BIND` moves it to a listener of its own, and a bare port there binds loopback only, which every account inside the container can still reach.
