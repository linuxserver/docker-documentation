# Building Custom Images

Packaging your own application or desktop on the Selkies baseimage is deliberately boring. This page goes from the minimal case to the two production patterns, a single app (Chromium) and a full desktop (Webtop KDE).

## The minimal single app image

```dockerfile
FROM ghcr.io/linuxserver/baseimage-selkies:debiantrixie

ENV TITLE="My App"
ENV PIXELFLUX_WAYLAND=true

RUN apt-get update && \
    apt-get install -y --no-install-recommends my-app && \
    apt-get autoclean && \
    rm -rf /var/lib/apt/lists/* /var/tmp/* /tmp/*

COPY /root /

EXPOSE 3001
VOLUME /config
```

with a repository layout of:

```
root/
└── defaults/
    ├── autostart_wayland    # what to run in Wayland mode
    └── autostart            # what to run in X11 mode
```

and `root/defaults/autostart_wayland` containing, in the simplest case, one line:

```bash
#!/bin/bash
my-app
```

Build it, run it with `--shm-size=1gb -p 3001:3001`, and your app is streaming, maximized, under the built in Selkies window manager. Everything else on this page is refinement.

## The downstream contract

The baseimage looks for these files. All are optional, sane defaults exist for each:

| File | Role |
| --- | --- |
| `/defaults/autostart_wayland` | Command the window manager launches and supervises in Wayland mode. Runs as the `abc` user. Copied to `/config/.config/labwc/autostart` on first run only, so users can edit it and their edits persist |
| `/defaults/autostart` | Same for X11 mode, copied to `/config/.config/openbox/autostart` |
| `/defaults/menu_wayland.xml`, `/defaults/menu.xml` | Entries for the right click root menu (Openbox menu XML schema), added above the window manager's built in entries. Copied to `/etc/xdg/labwc/` and `/etc/xdg/openbox/` on every boot |
| `/defaults/startwm_wayland.sh`, `/defaults/startwm.sh` | Replace the *entire* session startup. This is the full desktop hook, override these and you own the session, and the Selkies window manager stays off |
| `/usr/share/selkies/www/icon.png` | App icon: favicon, installed web app icon, and the dashboard's icon |

Also set `ENV TITLE` (browser tab title and installed web app name) and keep `VOLUME /config`.

!!! tip "First run copy semantics"
    Autostart files are copied into `/config` only if they do not already exist there. That makes them user editable and persistent, but it also means testing changes to them requires a fresh `/config` volume, a classic gotcha. Menus are copied into `/etc/xdg` on every boot, so an image update reaches them.

## Case study: docker-chromium (single app)

The [Chromium image](https://github.com/linuxserver/docker-chromium) is the canonical single app pattern. Its Dockerfile is four steps: replace the icon, `apt-get install chromium chromium-l10n`, clean up, `COPY /root /`. The interesting engineering is in the overlay:

**A wrapper script**, `/usr/bin/wrapped-chromium`, instead of launching the browser directly:

```bash
#!/bin/bash

BIN=/usr/bin/chromium

# Cleanup stale singleton locks so a recreated container does not
# hit the "profile in use" dialog
if ! pgrep chromium > /dev/null;then
  rm -f $HOME/.config/chromium/Singleton*
fi

# Native Wayland in Wayland mode
if [ "${PIXELFLUX_WAYLAND,,}" == "true" ]; then
  WAYLAND="--ozone-platform=wayland"
fi

# Accessibility for the Pelorus agent layer
if [ "${PELORUS,,}" == "true" ]; then
  ACCESSIBILITY="--force-renderer-accessibility"
fi

${BIN} \
  --no-sandbox \
  --password-store=basic \
  --start-maximized \
  --test-type \
  ${WAYLAND} \
  ${ACCESSIBILITY} \
  "$@" > /dev/null 2>&1
```

Notes on those flags: `--no-sandbox` is required because the container itself is the sandbox boundary and Chromium's own sandbox needs privileges the container deliberately lacks; `--password-store=basic` avoids keyring prompts; a symlink at `/usr/bin/chromium-browser` catches anything invoking the standard name.

**The autostart passes user flags through an env var:**

```bash
#!/bin/bash
wrapped-chromium ${CHROME_CLI}
```

That `${CHROME_CLI}` convention (each browser image has its equivalent, `FIREFOX_CLI`, `VIVALDI_CLI`, and so on) is how end users add flags or a start URL without rebuilding, document your own equivalent if your app takes arguments.

**A menu.xml** offering the app and a terminal (`foot` on Wayland, `xterm` on X11) on right click, above the window manager's own entries, so the session is recoverable if the app is closed:

```xml
<?xml version="1.0" encoding="utf-8"?>
<openbox_menu xmlns="http://openbox.org/3.4/menu">
<menu id="root-menu" label="MENU">
<item label="foot" icon="/usr/share/icons/hicolor/48x48/apps/foot.png"><action name="Execute"><command>/usr/bin/foot</command></action></item>
<item label="Chromium" icon="/usr/share/icons/hicolor/48x48/apps/chromium.png"><action name="Execute"><command>/usr/bin/wrapped-chromium</command></action></item>
</menu>
</openbox_menu>
```

The built in menu already lists every installed application by category and offers **Relaunch** once the autostart has exited, so a menu file is a convenience rather than a requirement.

## Case study: docker-webtop ubuntu-kde (full desktop)

The [Webtop KDE image](https://github.com/linuxserver/docker-webtop/tree/ubuntu-kde) shows the desktop pattern. Instead of autostart files (its `/defaults/autostart` is literally `exit 0`), it overrides the session scripts, which also leaves the Selkies window manager off so KWin manages the windows:

- **`/defaults/startwm_wayland.sh`** owns the whole session: it seeds KDE config on first run (disable compositing, disable the lock screen), exports the KDE session environment (`QT_QPA_PLATFORM=wayland`, `XDG_CURRENT_DESKTOP=KDE`), then inside a D-Bus session starts `kwin_wayland` **nested on the Selkies compositor's socket** (`WAYLAND_DISPLAY=wayland-1`) with Xwayland, starts PipeWire only if Selkies has not already, waits for the nested socket, and runs `plasmashell` on `wayland-0`. A small Python shim pre binds the X11 socket so Xwayland lands on a predictable display number.
- **`/defaults/startwm.sh`** runs the same desktop on X11 with `startplasma-x11`.
- Both scripts unset `XCURSOR_THEME`, since the desktop owns its cursor theme rather than the base's default.
- It bridges the platform's autostart convention into KDE by dropping a `.desktop` file in `~/.config/autostart` that executes the user's persistent autostart script, so features like SealSkin's autostart injection work identically on desktops.
- Build steps worth stealing: `setcap -r /usr/bin/kwin_wayland` (strip file capabilities so KWin runs unprivileged in a container), rewriting the Chromium `.desktop` Exec to the wrapper script, swapping in `wl-clipboard-rs` for clipboard tooling, and copying the patched KWin from [selkies-layers](https://github.com/linuxserver/selkies-layers) that lets Selkies grow a second screen on it.

The other Webtop flavors are lighter: Ubuntu XFCE's entire Wayland session script is essentially `WAYLAND_DISPLAY=wayland-1 startxfce4 --wayland`, and the i3 flavors run Sway the same way. Webtop's `latest` tag goes the other direction: it keeps the stock session scripts and sets `SELKIES_DESKTOP=true`, so Selkies' own window manager and desktop shell are the whole desktop, configured through `/etc/xdg/selkies-desktop/config`.

## The window manager layer

Single application images, and any image that keeps the stock session scripts, run the built in [Selkies window manager](../components/selkies-desktop.md#the-window-manager) on both backends. It speaks the same configuration as Openbox and labwc, so the menu and `rc.xml` files an image already ships keep working. Full desktop Webtops (KDE, XFCE, MATE, i3, LXQt) bring their own window management and ignore this layer entirely.

### The right click menu

The root menu users get by right clicking the desktop is built in: the installed applications by category, the open windows, New Folder, the desktop settings, and the Desktop mode switch. An image's `menu.xml` in the Openbox menu schema adds its entries above those and replaces only the submenus it redefines, and a user's own `~/.config/labwc/menu.xml` (or `.../openbox/menu.xml` on X11) layers on top again. Pipe menus work as they do in Openbox.

### Configuration files

The window manager reads `rc.xml`, `menu.xml`, and `autostart` from `~/.config/labwc/` on Wayland and `~/.config/openbox/` on X11, then `/etc/xdg/`. Its defaults are Openbox's own:

- **Windows open maximized** while the session is the application alone, unless an `rc.xml` application rule says otherwise, and windows that draw their own title bar (Chromium, Firefox, and other browsers with client side decorations) keep it.
- **Mouse bindings on the desktop**: right click shows the root menu, middle click shows the combined window list (how users restore minimized windows).
- **Keybinds**: `alt+f4` closes windows, `alt+escape` and `alt+space` open menus, `alt+tab` cycles, Super with the arrows tiles. `~/.config/selkies-wm/keybinds` rebinds, disables, or adds binds without touching `rc.xml`.

### How the hardening variables map onto it

At container init, `init-selkies-config` translates the hardening variables into window manager settings, which is exactly how the [hardening family](../user-guide/security.md#hardening-variables) works under the hood:

| Variable | Window manager setting |
| --- | --- |
| `NO_DECOR` | `SELKIES_WM_DECORATIONS=false`, no frames |
| `NO_FULL` | `SELKIES_WM_MAXIMIZE=false`, windows open at their own size |
| `DISABLE_CLOSE_BUTTON` | `SELKIES_WM_BUTTONS=minimize,maximize` |
| `DISABLE_WINDOW_BUTTONS` | `SELKIES_WM_BUTTONS=none` |
| `DISABLE_MOUSE_BUTTONS` | `SELKIES_WM_MENUS=false`, no root menu, window list, or window menu |
| `HARDEN_KEYBINDS` | `SELKIES_WM_KEYBINDS=false`, no binds that close windows, open menus, or start programs |
| `RESTART_APP` | `SELKIES_APP_RESTART=true`, the autostart runs again once it exits |
| `HARDEN_OPENBOX`, `HARDEN_DESKTOP` | `SELKIES_SESSION_SWITCH=false`, no Desktop mode switch |

When `SELKIES_WM_MENUS` or `SELKIES_WM_KEYBINDS` is off, the window manager also stops reading the user's own `rc.xml`, `menu.xml`, and key bind overrides, so the session user cannot undo the lockdown from inside. For a true kiosk, `SELKIES_WM_MAXIMIZE=true|locked` keeps the application maximized and refuses every way out.

**Scope**: because all of this is the Selkies window manager's, the window manager hardening only affects images that run it. On full desktop Webtops these settings have nothing to act on; the desktop environment's own policies apply there.

## Hardening and kiosk builds

You rarely need image changes for lockdown, the [hardening variables](../user-guide/security.md#hardening-variables) (`HARDEN_DESKTOP`, `HARDEN_OPENBOX`, `RESTART_APP`, and the `SELKIES_*|locked` syntax) do it at runtime through the window manager settings above plus binary permission changes, which keeps one image serving both open and kiosk deployments. Bake `ENV` defaults into your Dockerfile if you want them locked by default.

## Testing your image

```bash
docker build -t my-selkies-app .
docker run --rm -it --shm-size=1gb -p 3001:3001 -v /tmp/testconfig:/config my-selkies-app bash
```

Checklist:

- App launches maximized (or as intended) in the browser
- Audio plays, clipboard syncs both ways
- Kill the app inside the session: can you relaunch it from the right click menu? Does `RESTART_APP=true` bring it back?
- Recreate the container against the same `/config`: settings persist, no first run dialogs
- Try **Desktop mode** from the right click menu, and `PELORUS=true` if you intend to support it
- Run the X11 stack too (`-e PIXELFLUX_WAYLAND=false`) unless you are deliberately Wayland only, in which case ship an explanatory stub `startwm.sh`

## Multi arch and CI

LinuxServer images ship x86_64 and aarch64 from near identical Dockerfiles (`Dockerfile` and `Dockerfile.aarch64` differing only in the FROM tag). If you publish your own, the same pattern with `docker buildx` covers both. For distribution through SealSkin, add your image to a custom [apps registry](../components/sealskin-apps.md) with an autostart script and it becomes installable in any SealSkin deployment.
