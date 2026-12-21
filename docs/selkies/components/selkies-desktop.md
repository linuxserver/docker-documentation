# Selkies Desktop and Window Manager

**Source:** [`crates/selkies-wm`](https://github.com/selkies-project/selkies/tree/main/crates/selkies-wm) and [`crates/selkies-desktop`](https://github.com/selkies-project/selkies/tree/main/crates/selkies-desktop) in the Selkies repository · **License:** MPL-2.0 · **Enable with:** on by default in single application images, `-e SELKIES_DESKTOP=true` for the shell

Selkies carries a window manager and a desktop shell of its own, both shipped in the Selkies bundle every baseimage installs. Together they give single application containers window management and an optional desktop, on both the Wayland and X11 backends, with no labwc, Openbox, or separate panel installed:

- **The window manager** (`selkies-wm`) places, frames, focuses, and stacks every window. It runs inside the Selkies process: on Wayland the capture compositor manages its own clients and runs Xwayland for X11 ones, so nothing nests inside it; on X11 Selkies claims the window manager selection of the Xvfb, so no Openbox runs.
- **The desktop shell** (`selkies-desktop`) is a panel with a start menu, taskbar, pager, tray, notifications, volume, and clock, plus a wallpaper, desktop icons, a file manager, and a Settings window, drawn natively on both backends.

A session switches between **the application alone** (the window manager only, what single application containers start in) and **the desktop** (the shell over the window manager) at runtime, while the application keeps running.

## How the baseimage turns them on

- `SELKIES_WM` is set to `true` at init whenever the image runs the stock session script, `/defaults/startwm.sh` or `/defaults/startwm_wayland.sh` carrying the `# selkies-session` marker the baseimage ships. That covers every single application image. An image that replaces the session script with a full desktop environment (the KDE, XFCE, MATE, i3, and LXQt Webtops) leaves it off, because that desktop manages its own windows.
- `SELKIES_DESKTOP=true` starts the session on the shell instead of the application alone, and implies the window manager. Webtop's `latest` tag bakes it in as a full desktop of its own; on any single application image it adds the panel and start menu when you want light multi window capability without a full desktop environment.

```bash
docker run --rm -it \
  --shm-size=1gb \
  -p 3001:3001 \
  -e SELKIES_DESKTOP=true \
  lscr.io/linuxserver/firefox:latest bash
```

Both work on Wayland and X11 alike.

## The window manager

One policy engine answers every decision on both backends:

- **Openbox semantics**: focus with Openbox's rules, stacking in its layers, smart and cascade placement, move and resize with edge resistance and size hints, maximize, fullscreen, shade, minimize, the window menu, root menu, window list, and Alt+Tab with an on screen display.
- **Openbox format configuration**: it reads the `rc.xml` and `menu.xml` an image already ships, pipe menus and labwc's dialect included, from `~/.config/labwc/` on Wayland and `~/.config/openbox/` on X11 (each backend reads the other's directory second), then `/etc/xdg/`.
- **A built in root menu**: right click the desktop for New Folder, Desktop Settings, Change Wallpaper, Keyboard Shortcuts, Show Desktop, the installed applications by category, the open windows, and the **Desktop mode** switch. An image's or user's `menu.xml` adds its entries above the built in ones and replaces only the submenus it redefines. Middle click the desktop for the window list.
- **Quick tiling**: drag a window to an edge or corner to see a ghost of the half, quarter, or maximize zone it would take; Super with the arrow keys walks the same zones.
- **Virtual desktops** (Ctrl+Super+Left and Right), with placement memory: a window opens where its application's last window stood.
- **Key binding overrides** in `~/.config/selkies-wm/keybinds` (rebind, disable, or add a command), re-read within a second. The defaults are Openbox's: Alt+F4 closes, Alt+Escape and Alt+Space open menus, Alt+Tab cycles.
- **The autostart is supervised**: the window manager runs the image's autostart file and counts it as running until everything it started has exited. `SELKIES_APP_RESTART` (what `RESTART_APP=true` maps to) runs it again with a backoff, and the root menu offers **Relaunch** once it has exited.
- **Light and dark**: the desktop, window frames, GTK and Qt settings, and the Settings portal follow the browser's color scheme live until the user picks one, or the one `SELKIES_COLOR_SCHEME` locks.

What an image or operator can take away, each a `SELKIES_WM_*` setting the [hardening variables](../user-guide/security.md#hardening-variables) map onto:

| Setting | Effect |
| --- | --- |
| `SELKIES_WM_MAXIMIZE` | On by default: the application's windows open maximized while the session is the application alone. `true|locked` keeps them maximized on every desktop and refuses every way out (unmaximize, minimize, move, snap, shade, show desktop), the kiosk setting |
| `SELKIES_WM_DECORATIONS` | `false` frames no window. Windows that draw their own title bar keep it |
| `SELKIES_WM_BUTTONS` | The title bar buttons shown, a list of `minimize`, `maximize`, and `close`, or `none` |
| `SELKIES_WM_MENUS` | `false` drops the bindings that open the root menu, window list, and window menu, and reads only the system's `rc.xml` and `menu.xml` |
| `SELKIES_WM_KEYBINDS` | `false` drops the binds that close windows, open menus, or start programs, and reads only the system's configuration |
| `SELKIES_SESSION_SWITCH` | `false` hides the Desktop mode switch from the menus |

## The desktop shell

- **Panel**: a start menu with search, favorites, and categories, a taskbar listing the windows of its display, a pager, a tray that takes both XEmbed icons and D-Bus `StatusNotifierItem`s (Qt, Chromium, Electron, and libappindicator applications), a notification bell, volume, and clock. A tap of Super opens a quick launcher that searches recent applications and runs commands.
- **Notifications** are served by the shell itself, with popups, actions, history, and Do not disturb, so no notification daemon is needed.
- **Desktop icons** behave like a folder over `~/Desktop`: selection, open with, cut, copy, paste, rename, delete, properties, and drag and drop to and from applications.
- **A file manager** and a **Settings window** (theme, colors, windows, wallpaper, panel, desktops, shortcuts, files, language) with a shortcut editor.
- **Theming**: Dark, Light, Ember, Mint, and Graphite schemes, exported to GTK, XSETTINGS, GSettings, and a built in Settings portal so GTK 4, libadwaita, Qt 6, Chromium, and Electron follow the scheme and accent live.

Application entries come from the standard `.desktop` files, watched with inotify so an install or removal shows up in the menu by itself; touching `~/.config/panel-reload` still forces a rescan.

## Configuring the shell

The shell reads a `key = value` file, the user's at `~/.config/selkies-desktop/config` layered over the image's at `/etc/xdg/selkies-desktop/config`, and every key can also be set from the environment as `SELKIES_DESKTOP_<KEY>`. An image uses the system file to set its defaults, for example:

```text
wallpaper = /usr/share/wallpapers/Next
terminals = false
run_command = false
settings = false
desktop_launchers = google-chrome.desktop
```

`terminals = false` hides terminal emulators, `run_command = false` drops the launcher's command row, `settings = false` hides the Settings window, and `desktop_launchers` places named launchers on the desktop once.

## When to use what

If you need a real desktop environment, use a [Webtop](../user-guide/apps.md) flavor. The Selkies desktop fills the gap between "one maximized app" and "full KDE Plasma" at the cost of nothing extra in the image, since it ships in the bundle every container already carries.
