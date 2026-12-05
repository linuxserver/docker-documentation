# Pelorus

**Source:** built into [Selkies](selkies.md) (`crates/pelorus` and the server's Pelorus routes) · **Enable with:** `-e PELORUS=true` · **UI at:** `https://<host>:3001/pelorus/` · **API at:** `https://<host>:3001/api/pelorus/`

Pelorus is the agentic interface for Selkies desktops: an AI navigator that lets a chat LLM, or a script of your own, drive a real Linux desktop. It is part of the Selkies server in every baseimage and is switched on with a single environment variable. A ready made [Pelorus image](https://github.com/linuxserver/docker-pelorus) pairs it with a desktop in a split pane page.

The key idea that separates Pelorus from screenshot driven "computer use" agents: **the desktop is represented as text.** The window manager says exactly where every window is, because it put it there, and each application describes its controls over the accessibility bus. Pelorus joins the two into an outline, one line per control with a reference to click it by, so a model never has to guess pixel coordinates from an image and even small local models can operate the desktop reliably. Selkies' own interface (the shell's bar, start menu, launcher, popups, settings, and file manager, and the window manager's menus) is described directly, without the accessibility bus. Screenshots exist as a fallback for content that has no accessibility representation (games, canvases, some Electron apps), for models that take images.

## Enabling it

```bash
docker run --rm -it \
  --shm-size=1gb \
  -p 3001:3001 \
  -e PELORUS=true \
  -e SELKIES_PELORUS_API_KEY=<your Anthropic API key> \
  lscr.io/linuxserver/chromium:latest bash
```

`PELORUS=true` sets `SELKIES_PELORUS=true` and turns the accessibility bridge on for GTK and Qt applications (`QT_ACCESSIBILITY`, `GTK_MODULES`) so their UI trees are readable; the stock Wayland session script starts the AT-SPI registry, and Chromium based images add `--force-renderer-accessibility`. Open `https://<host>:3001/pelorus/` for the built in chat page, with conversations in tabs, folded steps with a screenshot beside each action, and model and effort pickers. A Pelorus panel also sits first in the dashboard.

Pelorus reads window geometry from the [Selkies window manager](selkies-desktop.md), so it sees windows in single application images and on Webtop's `latest` desktop. On a desktop that manages its own windows (KDE, XFCE, and the other Webtop flavors) Pelorus cannot say where a window is, its answers say so, and a model is left with the screenshot alone.

## Choosing a model

Pelorus talks to Anthropic's Messages API by default, or to any provider with an OpenAI compatible endpoint: OpenAI, Gemini, OpenRouter, Groq, Mistral, DeepSeek, xAI, Together, Fireworks, Cerebras, a local ollama, LM Studio, or llama.cpp, or a custom server. Configure the server's model with environment variables, or add more from the page:

| Variable | Default | Description |
| --- | --- | --- |
| `SELKIES_PELORUS` | `false` | Serve Pelorus. `PELORUS=true` sets it. `true|locked` fixes the model to the variables below, so nothing is configured or shown in a browser |
| `SELKIES_PELORUS_PROVIDER` | `anthropic` | `anthropic`, `openai`, `gemini`, `openrouter`, `groq`, `mistral`, `deepseek`, `xai`, `together`, `fireworks`, `cerebras`, `ollama`, `lmstudio`, `llamacpp`, or `custom` |
| `SELKIES_PELORUS_ENDPOINT` | provider's own | Base URL of the model API, usually set for a local or custom provider, for example `http://host:11434/v1` for ollama |
| `SELKIES_PELORUS_MODEL` | provider's default | Model name. Only `anthropic` has a default, every other provider needs one named |
| `SELKIES_PELORUS_API_KEY` | empty | API key sent to the provider. Never sent to clients |
| `SELKIES_PELORUS_EFFORT` | `default` | Reasoning effort per step where the API takes one: `default`, `low`, `medium`, `high`, `xhigh`, or `max` |
| `SELKIES_PELORUS_VISION` | `false` | The model takes images, which gives it the screenshot tool |
| `SELKIES_PELORUS_MAX_STEPS` | `50` | Most model turns one run may take |

The older `PELORUS_PROVIDER`, `PELORUS_ENDPOINT`, `PELORUS_MODEL`, and `PELORUS_API_KEY` variables are still read: the container translates them into the settings above, adding the `/v1` (or Gemini's `/v1beta/openai`) suffix the OpenAI compatible endpoints expect.

Models added from the page are kept in a `pelorus.json` readable by the session user alone. An API key saved from a browser can be **sealed** with a non extractable key that browser keeps, so the server stores only ciphertext and the key is sent only with that browser's runs.

## How the agent loop works

1. **Observe:** the model asks for the desktop: the outputs, every window with its geometry, and the menus and shell surfaces Selkies draws itself.
2. **Look:** it reads a window's outline, where every control has a numbered reference. Looking at a window activates it first, so a listed control is one a click reaches.
3. **Act:** its tool calls are carried out one at a time through the Computer Use backend inside the Selkies process, the same injection a Computer Use client gets, and each answers with what its action changed among the windows.
4. Repeat until the model answers without calling a tool, or the step budget runs out.

The tools: look, click, type, key, scroll, drag, window (activate, close, minimize, restore, maximize), launch, wait, the apps catalog (the dashboard's proot-apps panel), screenshot where the model takes images, and a shell only where `SELKIES_COMMAND_ENABLED` is on, so the hardened images, which turn commands off, never offer one.

## Using Pelorus from your own code

You do not have to use the built in agent. The API exposes the desktop primitives directly, so an external agent or your own orchestration can be the brain:

| Endpoint | Purpose |
| --- | --- |
| `POST /api/pelorus/run` | Run the built in agent on a task (`{"prompt": "...", "stream": true}`), streaming each step |
| `GET /api/pelorus/desktop` | The outputs, every window, and Selkies' own menus and shell surfaces |
| `GET /api/pelorus/window/{id}/outline` | A window's controls as the text a model reads |
| `GET /api/pelorus/window/{id}/tree` | The same as a JSON tree |
| `POST /api/pelorus/window/{id}/{verb}` | `activate`, `close`, `minimize`, `restore`, `maximize`, or `unmaximize` a window |
| `GET /api/pelorus/tools`, `POST /api/pelorus/tool` | List the agent's tools and call one directly |
| `GET`, `POST`, `PUT`, `DELETE /api/pelorus/models` | Manage saved model configurations |

```bash
curl -k -s https://localhost:3001/api/pelorus/run \
  -u abc:password \
  -H 'Content-Type: application/json' \
  -d '{"prompt":"open the text editor please","stream":true}'
```

Under a `SUBFOLDER` every path takes the prefix. The lower level [Computer Use API](pixelflux.md#extras-worth-knowing-about) is available as well once a Computer Use token is set.

## Security

A caller of the Pelorus API holds what the session's user holds, so it takes a controller's credential:

- Every route requires the session's login: the container's basic auth when `PASSWORD` is set, or in secure mode a controller's session token or the master token. Viewer tokens are refused, and a write from another site's page is refused on any server. Without `PASSWORD` and without a master token, anyone who reaches the port can drive the desktop through it, exactly as they could through the stream itself.
- The shell tool exists only where command messages are enabled, so `HARDEN_DESKTOP` removes it.
- Enabling the accessibility bridge means every process in the session can read the full UI text of every application. That is inherent to how AT-SPI works and is the price of text based desktop state.

The [Security and Hardening](../user-guide/security.md) page covers the container level mitigations.

## How it fits the stack

Pelorus joins two lower layers documented elsewhere: the window manager's view of the desktop, which only the built in [Selkies window manager](selkies-desktop.md) provides, and the [Computer Use](pixelflux.md#extras-worth-knowing-about) actions for input and pixels. It adds the accessibility reading, the outline format, the model providers, and the agent loop on top. If you are building your own agentic system, that layering is the map: you can plug in at the agent, the Pelorus API, or Computer Use.
