# Customizing Containers

You can go remarkably far customizing a stock container at runtime before a custom image is warranted. These are the layers, from lightest to heaviest.

## 1. Environment variables

The first stop, and often the last. The [Configuration Reference](../user-guide/configuration.md) covers stream tuning, UI visibility, feature gating, and the `|locked` syntax; the [Security page](../user-guide/security.md) covers the hardening family. Between `TITLE`, the dashboard layout, watermarks, UI toggles, window manager switches, and locks, most "white label kiosk" requirements are pure configuration.

## 2. The persistent config volume

Because `/config` is the user home, a lot of behavior is just files you can manage there:

- **`/config/.config/labwc/autostart`** (or `.../openbox/autostart` in X11 mode): the application launch script the window manager runs. The image default is copied here on first run and never overwritten, so you can edit what starts, add companion processes, or export app specific environment. Note that with `RESTART_APP=true` this file is locked read only by design.
- **Window manager configuration** lives alongside it: a `menu.xml` of your own adds root menu entries above the image's and the built in ones, and an `rc.xml` sets window rules, mouse bindings, and keybinds in the Openbox schema. `~/.config/selkies-wm/keybinds` rebinds or disables keys on its own, re-read within a second. The details are in [the window manager layer](building-images.md#the-window-manager-layer).
- **The desktop shell** keeps its settings in `~/.config/selkies-desktop/config` when the session runs the Selkies desktop, and the Settings window writes the same file.
- Application dotfiles, browser policies, desktop settings: seed them into the volume before first boot and the session starts preconfigured.

## 3. Custom scripts and services (LSIO hooks)

Inherited from the LinuxServer base and fully supported here:

- **`/custom-cont-init.d/`**: mount a directory of scripts to run once at container init, as root, before services start. Ideal for installing a package, dropping a config file, or patching something in the image layer.

```yaml
    volumes:
      - ./my-init:/custom-cont-init.d:ro
```

- **`/custom-services.d/`**: mount scripts to run as supervised long running services alongside the stack, a sidecar daemon inside the session container.

## 4. Docker mods

Reusable, shareable customization layers applied at startup via the `DOCKER_MODS` variable, multiple mods separated by `|`. The most useful with these images:

```yaml
    environment:
      - DOCKER_MODS=linuxserver/mods:universal-package-install
      - INSTALL_PACKAGES=fonts-noto-cjk|mpv
```

The [mod catalog](https://mods.linuxserver.io/) has many more, and writing your own mod is a tiny Dockerfile that layers files into the container at start, effectively a runtime `COPY /root /`.

## 5. proot-apps

Persistent, per user application installs into `/config` that survive image updates, covered in [Installing Applications](../user-guide/installing-apps.md). Relevant to developers because it is scriptable: a custom init script can `proot-apps install` a set of tools on first boot to build a standard environment without owning an image.

## 6. Custom dashboards and frontends

The web client separates the streaming engine (`selkies-web-core`) from the UI (the dashboard) with a documented `postMessage` API: the engine handles the socket, decode, render, and input, and emits status events; the dashboard sends control messages (`settings`, `pipelineControl`, `setManualResolution`, clipboard updates, and so on). The stock dashboard is compiled into Selkies; ship your own by mounting or baking its build into the container and pointing `SELKIES_WEB_ROOT` at the directory holding its `index.html`, which Selkies then serves in place of its own. The stock client is also on disk at `/usr/share/selkies/web` as a starting point. See the selkies-web-core README in the [Selkies repository](https://github.com/selkies-project/selkies) for the full message catalog.

## When to graduate to a custom image

Rules of thumb:

- Packages needed at boot every time, and start time matters → custom image
- The same customization on more than a couple of deployments → custom image
- Anything touching the session scripts (`startwm*`) → custom image
- One off tweak, user level config, or an experiment → stay with the runtime layers above

The jump is small by design, take your working `custom-cont-init.d` script and it usually translates line for line into a Dockerfile `RUN`, plus a `COPY /root /` for your files. Continue at [Building Custom Images](building-images.md).
