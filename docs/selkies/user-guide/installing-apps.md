# Installing Applications

The containers are immutable by design: anything installed with the system package manager lives in the container layer and disappears when the container is recreated (which happens on every image update). Only `/config`, the user's home directory, persists.

There are two supported ways to add software, one persistent, one baked in at start.

## PRoot Apps (persistent, recommended)

[proot-apps](https://github.com/linuxserver/proot-apps) installs portable applications into the persistent `$HOME` directory, so they survive container upgrades and recreation.

Inside the container (via the web terminal or `docker exec`):

```bash
proot-apps install filezilla
```

The app appears in the session's menus and can be launched like any other application. Update and remove work the same way:

```bash
proot-apps update filezilla
proot-apps remove filezilla
```

The list of supported applications is maintained in the [proot-apps README](https://github.com/linuxserver/proot-apps?tab=readme-ov-file#supported-apps).

Three things to know:

- Applications are mostly ingested from the Alpine repositories for maintainability, so what you get is the Alpine build of an app regardless of the flavor of the container you run it in.
- **Nvidia GPUs are not supported inside proot-apps.** If an app needs Nvidia acceleration, run it as its own dedicated image or bake it into a custom one.
- proot-apps runs on [proot-next](https://github.com/selkies-project/proot-next), which needs neither `ptrace` nor any extra capability, so it works in an unprivileged container. On a host whose kernel sets Yama `ptrace_scope` to 2 it runs in a restricted mode.

For a fleet without internet access, or one that should only offer a curated set, point the session at a local repository: fill a folder with `proot-apps localrepo`, mount it read only, and set `PA_REPO_FOLDER` on the container. The sidebar's apps section then lists that folder's catalog instead of the remote one and installs from it, and `proot-apps` in a terminal reads the same folder. The [proot-apps administrator guide](https://github.com/linuxserver/proot-apps#for-administrators) covers building the folder.

## Native packages via Docker mods (non persistent)

For system packages, use the [universal-package-install](https://github.com/linuxserver/docker-mods/tree/universal-package-install) mod. Packages are installed by the init system every time the container starts:

```yaml
  environment:
    - DOCKER_MODS=linuxserver/mods:universal-package-install
    - INSTALL_PACKAGES=libfuse2|git|gdb
```

Trade offs:

- Increases container start time on every boot.
- Not persistent in the image, but reinstalled automatically, so effectively stable as long as the variable stays set.
- Best for libraries and CLI tools an app needs, less ideal for large GUI applications.

## Steam (built in, reinstalls itself)

Every glibc based image carries a Steam installer. Nothing is installed until you ask for it, and this specialized installer can run steam in any docker environment without any additional container permissions (seccomp/apparmor):

```bash
steam
```

The first run opens a terminal that installs the Steam launcher and its 32 bit dependencies with the distro package manager, then wraps the launcher so gamepads work through the [input interposer](web-client.md#gamepads), including inside Proton. Steam then appears in the menus, and later runs of `steam` start it normally. `/steam.sh remove` takes the launcher out again and leaves your game data in place.

The sidebar Apps section offers a different build, proot-apps' own Steam, which installs into `$HOME` and runs in its own Steam Runtime container, so it survives recreation without reinstalling. Use one or the other.

The install lives in the container layer, so a recreation or upgrade drops it. Your game data in `$HOME/.steam` and `$HOME/.local/share/Steam` persists. Running `steam` again, or double clicking a Steam desktop icon you kept in `~/Desktop`, triggers the minimal installer again. After the reinstall your library is where you left it.

Limits:

- x86_64 only, and it needs passwordless sudo, so `HARDEN_DESKTOP` and `DISABLE_SUDO` block it.
- Alpine images ship a `steam` stub that reports it is unsupported.
- `NO_STEAM=true` removes the installer at startup, so `steam` is not a command in the container.

## Building your own image (permanent)

If you always need the same software, the clean solution is a small downstream Dockerfile:

```dockerfile
FROM lscr.io/linuxserver/webtop:ubuntu-kde

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      git \
      build-essential && \
    apt-get autoclean && \
    rm -rf /var/lib/apt/lists/* /var/tmp/* /tmp/*
```

This is the beginning of the whole [Building Custom Images](../developer-guide/building-images.md) story in the Developer Guide.

## A note on SealSkin

If you are running [SealSkin](../components/sealskin.md), it has its own ways to build customized applications from these images, see the [SealSkin documentation](https://docs.sealskin.app).
