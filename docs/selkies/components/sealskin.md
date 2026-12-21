# SealSkin

**Docs:** [docs.sealskin.app](https://docs.sealskin.app) · **Site:** [sealskin.app](https://sealskin.app) · **Repository:** [selkies-project/sealskin](https://github.com/selkies-project/sealskin) · **Server image:** [linuxserver/docker-sealskin](https://github.com/linuxserver/docker-sealskin)

SealSkin is the orchestration layer of the platform: a self hosted server that launches the Selkies containers documented here on demand, for many users and many applications. It is two things at once:

1. **A turnkey VDI platform.** Install the server, open it in a browser or install the extension or mobile app, and you have multi user, on demand, GPU aware application streaming with sign in, file management, and collaboration built in.
2. **A reference implementation.** If you want to build your own VDI product, kiosk fleet, or internal tool on the Selkies images, SealSkin's source shows how to launch, configure, proxy, secure, and reap these containers correctly.

The philosophy: **the browser is your operating system.** Click a link, download a file, or open an app and the action lands in an isolated container on your server. Suspicious files never touch your device, heavyweight apps run on server hardware, and sessions are ephemeral by default.

## What it offers

- **Clients**: a web app served by the server, a browser extension for Chrome and Firefox that opens links, files, and downloads in an isolated session, and iOS and Android apps.
- **Users and sign in**: an identity provider (OpenID Connect, SAML, or a forward auth proxy), groups that set what each user may launch and use, and per device application keys for the companion apps.
- **Sessions on demand**: one isolated container per session on Docker, Podman, or Kubernetes, never published on a host port, proxied only to its owner, with GPUs assigned at launch and persistent or throwaway home directories.
- **An application catalog**: app stores built from the [SealSkin Apps Registry](sealskin-apps.md), plus ways for administrators to build customized applications on top of the stock images without writing a Dockerfile.
- **Collaboration**: rooms where others join a running session with full control, view only, or a gamepad slot.
- **Scale**: several servers sharing users, applications, and settings as one cluster.

Installation, configuration, and the full feature set are covered in the [SealSkin documentation](https://docs.sealskin.app).

## How it hooks into the LinuxServer.io images

Nothing in a Selkies container knows about SealSkin. It drives the stock `lscr.io/linuxserver/*` images through the same environment variables and volumes documented in these pages, which is the contract set out in [Where the orchestration layer plugs in](../developer-guide/architecture.md#where-the-orchestration-layer-plugs-in):

- **Path routing and auth**: each session gets `SUBFOLDER=/<session id>/` and a fresh `CUSTOM_USER` and `PASSWORD`, which its proxy supplies so users never see them.
- **Identity and placement**: `PUID` and `PGID` for the launched containers, `LC_ALL` for the user's language, `PIXELFLUX_WAYLAND` for the stack, and `DRINODE` with `DRI_NODE` when a GPU is assigned.
- **App templates**: administrator defined bundles of the [Selkies settings](../user-guide/configuration.md) and [hardening variables](../user-guide/security.md#hardening-variables) (UI lockdown, encoders, start policies, watermarks, and so on), applied per application, so one image serves both open and locked down deployments.
- **Autostart**: before boot SealSkin writes the application's autostart script into the mounted home (`.config/labwc/autostart` for Wayland, `.config/openbox/autostart` for X11), where the Selkies window manager runs it. The scripts come from the [apps registry](sealskin-apps.md) and read `SEALSKIN_URL` or `SEALSKIN_FILE`, which is how "open this link" and "open this file" land in the right application.
- **Collaboration rooms** are Selkies' [secure mode](../user-guide/security.md#sharing-links): SealSkin sets `SELKIES_MASTER_TOKEN`, provisions the token table through `/api/tokens`, and opens each participant's page with its token in the URL fragment.
- **PRoot Apps catalogs** are mounted into sessions read only and named through `PA_REPO_FOLDER`, so the sidebar's apps section installs from the catalog an administrator chose, see [Installing Applications](../user-guide/installing-apps.md).
- **The web client**: SealSkin can serve the Selkies web client itself, taken from `/usr/share/selkies/web` in each image, with the container answering only the session's API.

Your own images built with the [Developer Guide](../developer-guide/building-images.md) plug in the same way: add them to an app store with an autostart script and any SealSkin deployment can launch them.
