# The Streaming Protocol

The wire protocol between the Selkies server and the web client, for anyone implementing a client, embedding the engine, or debugging with a network inspector. Everything rides **one WebSocket** (served at `<base>/api/websockets`), carrying a mix of binary frames and terse text messages. In the opt in [WebRTC mode](../user-guide/webrtc.md) the same text messages travel over a data channel and media over RTP, with signaling at `<base>/api/webrtc/signaling`. There is no negotiation dance: connect, receive settings, start receiving media.

## Connection and roles

The client connects to `wss://host/<subfolder>api/websockets`. Role assignment happens one of two ways:

- **Fragment mode** (default): the URL fragment the page was opened with decides the role, `#shared` (view only), `#player2` through `#player4` (gamepad slot only), `#display2-right` and friends (second monitor surface). No fragment means a controller: the first page owns the display's size, and later pages on the plain address join beside it with full control.
- **Token mode** (when the server was started with `SELKIES_MASTER_TOKEN`): the page is opened with `#token=<token>` in the fragment (after a role or display fragment: `#display2-right&token=<token>`), where no request line or proxy log sees it, or `?token=<token>` in the query, and the client offers the token to the WebSocket as the `selkies.token.<base64url>` subprotocol or as `?token=`. Tokens and their roles are registered by the orchestrator via `POST /api/tokens` on the normal port with the master token as a bearer credential (`Authorization`, or `Selkies-Authorization` beside a Basic login), or read from `SELKIES_TOKENS_FILE`. Close codes: `4000` server shutting down, `4001` invalid token, `4002` revoked, `4029` reconnecting too fast.

On success the server sends `MODE websockets`, an auth confirmation with the assigned role, and a `server_settings` JSON message containing every tunable setting with its value, allowed range or enum, and locked flag, this single message is what renders the sidebar UI, which is why locking a setting server side removes the control everywhere.

## Binary messages, server to client

The first byte of every binary frame is a type tag:

| Tag | Payload | Header layout (big endian) |
| --- | --- | --- |
| `0x01` | Opus audio packet | A short header, then the Opus packet, with the RED redundancy layout when audio redundancy is on |
| `0x03` | JPEG stripe | `[1]` reserved, `[2:4]` uint16 frame id, `[4:6]` stripe Y offset, then the JPEG |
| `0x04` | Video frame | `[1]` low nibble frame kind (1 key, 2 intra, 0 delta, with `0x08` ORed in on a delta the encoder keeps as a long term anchor), high nibble codec id (1 H.264, 2 VP8, 3 VP9, 4 AV1, 5 H.265), `[2:4]` frame id, `[4:6]` Y offset (0), `[6:8]` width, `[8:10]` height, `[10:12]` id of the frame it predicts from (its own id where it names none), then the codec's own bitstream units |
| `0x05` | Gzip wrapped control text | Sent once the client advertised `_gz,1`, for large text messages |
| `0x07` | Padding | Sent once the client advertised `_pad,1`, while the server probes a cut stream's path. Dropped unread |

These headers are produced by pixelflux itself (see the [wire format details](../components/pixelflux.md#python-api-sketch)); Selkies broadcasts them untouched. The client configures a WebCodecs `VideoDecoder` per stream from the codec id and the key frame's own parameter sets, decodes JPEG stripes with an image decoder, and composites stripes onto the canvas at their Y offsets. The frame type nibble reflects what the encoder actually emitted, clients use it to recover decoder state after drops.

## Binary messages, client to server

| Tag | Meaning |
| --- | --- |
| `0x02` | Microphone audio, Opus encoded in the browser |
| `0x05` | Gzip wrapped large text, once the server echoed `_gz,1` |
| `0x06` | Webcam frames, in the codec the uplink negotiated |

File uploads do not ride the socket: they go to the HTTP file API under `<base>/api/files/`, paced by the server against the stream.

## Text messages, client to server

Compact comma separated commands. The important families:

| Command                              | Parameters                | Description                                                                 |
| ------------------------------------ | ------------------------- | --------------------------------------------------------------------------- |
| `kd,<keysym>`                        | `keysym`                  | Key down event                                                              |
| `ku,<keysym>`                        | `keysym`                  | Key up event                                                                |
| `kr`                                 | —                         | Reset keyboard modifiers                                                    |
| `m,<x>,<y>,<mask>,<mag>`             | `x`, `y`, `mask`, `mag`   | Absolute pointer event with button mask and scroll magnitude                |
| `m2,<dx>,<dy>,<mask>,<mag>`          | `dx`, `dy`, `mask`, `mag` | Relative pointer event (trackpad and pointer lock modes)                    |
| `r,<WxH>,<displayId>`                | `WxH`, `displayId`        | Resize request                                                              |
| `s,<dpi>`                            | `dpi`                     | Set display DPI                                                             |
| `js,c\|d\|b\|a,...`                  | Event-specific            | Gamepad connect (`c`), disconnect (`d`), button (`b`), or axis (`a`) events |
| `cw,<b64>`                           | `b64`                     | Clipboard write (text)                                                      |
| `cb,<mime>,<b64>`                    | `mime`, `b64`             | Binary clipboard write                                                      |
| `cws` / `cbs`                        | —                         | Chunked clipboard transfer start (text / binary)                            |
| `cwd` / `cbd`                        | Chunk data                | Chunked clipboard transfer data (text / binary)                             |
| `cwe` / `cbe`                        | —                         | Chunked clipboard transfer end (text / binary)                              |
| `co,end,<text>`                      | `text`                    | Commit composed text (IME)                                                  |
| `SETTINGS,<json>`                    | `json`                    | Change stream settings (validated and clamped server-side)                  |
| `CLIENT_FRAME_ACK <id> <heldMs> <sentMs> <receivedBytes>` | `id`, timings, byte count | Backpressure acknowledgement, with how long the way back held it, the client's clock, and the bytes received so far |
| `REQUEST_KEYFRAME`                   | —                         | Ask for a key frame                                                         |
| `LOST_FRAME <id>`                    | `id`                      | A frame the decoder dropped, which the encoder then predicts past           |
| `START_VIDEO`                        | —                         | Start video stream                                                          |
| `STOP_VIDEO`                         | —                         | Stop video stream                                                           |
| `START_AUDIO`                        | —                         | Start audio stream                                                          |
| `STOP_AUDIO`                         | —                         | Stop audio stream                                                           |
| `cmd,<shell>`                        | `shell`                   | Run a command in the session (gated by `SELKIES_COMMAND_ENABLED`)           |
| `_f,<fps>`                           | `fps`                     | Client FPS telemetry                                                        |
| `_l,<ms>`                            | `ms`                      | Client latency telemetry                                                    |

Every input bearing message is admitted through one table of verbs, each with the least role that may send it, and unknown verbs are refused: viewers get settings and video control only, players get their `js` slot, `mk_control` grants of mouse and keyboard can be toggled live in token mode.

## Text and JSON messages, server to client

- `cursor,{...}`: PNG cursor images with hotspots, delivered out of band so the canvas cursor is pixel perfect without burning it into the video.
- `clipboard,<b64>` and the chunked variants: server clipboard changes.
- `stream_stats`, `stream_info`, and `pipeline_status` JSON objects for the Stats UI, including the capture path and encoder the session runs on.
- `stream_resolution` and `DISPLAY_CONFIG_UPDATE,{...}` for resize and multi monitor layout changes.
- `ROLE_UPDATE,{...}` and `MK_ACCESS,<0|1>` when a page's role or input rights change.
- `VIDEO_STARTED`, `AUDIO_STOPPED`, `PIPELINE_RESETTING <display>`, `CAPTURE_DEMAND <subject> <0|1>` (an application asked for the camera or microphone under `demand`) lifecycle notices, `KILL <reason>`, and `system,{"action":"reload"}` when the client should reconnect fresh.

## Backpressure

The server stamps every video frame with a wrapping uint16 id; the client acknowledges the last id it received, with how long its way back held the ack, its own clock, and the bytes it has received, so the server knows what is still in flight even past a proxy that terminates TCP. Once a path runs past its least round trip, video for that client is held back *before* encode where possible, keeping reference chains valid, while audio always goes ahead and is dropped only once it is stale. A dropped frame is reported with `LOST_FRAME` and predicted past rather than answered with a key frame. A client stalled beyond a timeout is disconnected. The intended behavior: one person on hotel wifi does not blur the session for four people on a LAN.

## Settings flow

Client sends `SETTINGS,{"framerate":60,"video_crf":20,...}`; the server validates each key against its schema (range clamp, enum membership, locked flag) and applies what survives, live where pixelflux supports it (quality, framerate, paint over) or with a pipeline restart where it does not (encoder, color mode). The authoritative state then flows back in `server_settings` so all connected clients converge.

## Implementing a client: a minimal path

1. Open the WebSocket with `binaryType = 'arraybuffer'`, send `START_VIDEO` and `START_AUDIO` after receiving `server_settings`.
2. Demux on byte zero. Feed `0x04` frames (strip the header, respect the frame kind) into a WebCodecs decoder for the codec the header names, configured from the frame dimensions; paint `0x03` JPEGs at their offsets; queue `0x01` Opus into an audio decoder.
3. Send `CLIENT_FRAME_ACK` with the latest frame id a few times per second.
4. Map your input events to the `kd`, `ku`, `m` or `m2` grammar.

That is a functioning viewer; everything else (clipboard, files, gamepads, stats) is additive. Start from the example client in the [pixelflux crate](https://github.com/selkies-project/selkies/tree/main/crates/pixelflux/example): `example/screen_to_browser.py` plus `example/index.html` are a complete working server and client pair, with the frame parsing in about a page of code, and `selkies-ws-core.ts` in `web/selkies-web-core` documents every message the stock client speaks in its header comment.
