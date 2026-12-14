# peepshow MCP server

`peepshow-mcp` is an MCP server that fronts the peepshow CLI. The slash skill plus the CLI remains the integration path — it works in every agent that can run a command and needs nothing kept running — and nothing else in peepshow depends on this server.

It **is** declared by default, in `.mcp.json` (Claude Code) and `opencode.json` (`mcp.peepshow`), because the token saving below only materialises if the server is actually connected. OpenCode's `enabled` field is a real per-server opt-out; Claude Code has no per-server switch, so deleting `.mcp.json` is the backout there.

It exists for one reason: **context**.

> **Naming note.** "MCP server" here means the stdio JSON-RPC server described below. It is unrelated to `peepshow serve`, which is a local HTTP UI for browsing run history — see [`docs/SERVE.md`](./SERVE.md).

---

## The problem it solves

The normal path is: the skill runs the CLI, and the **entire JSON emit** lands in the model's context — every frame entry, the video block, the extraction stats, the transcript. The model usually needs five of those numbers and the sheet path.

The MCP server does the same work and returns a compact **handle** instead. The payload is not discarded — it is parked server-side and fetched one section at a time, only if the model actually asks. Detail stays retrievable; it just stops being pushed.

A thin wrapper that returned the same payload would save nothing and would not be worth shipping. Every tool result here is small by construction, and the test suite asserts the byte size of a `peepshow_watch` result so that property cannot quietly regress.

## Token economics

Measured on a real 12-second clip:

| | Bytes | Tokens | When paid |
| :--- | ----: | -----: | :--- |
| Full JSON emit in context (skill path) | 3,652 | 913 | per run |
| MCP handle in context (server path) | 174 | 43 | per run |
| **Saving** | | **870** | **per run (21× on the text side)** |
| Tool schema (`tools/list`) | 2,193 | 548 | once per session |

**Breakeven is after a single run.** One video pays the schema back with 291 tokens to spare, and every run after that is 870 tokens cheaper.

**The honest tradeoff:** that 548-token schema is paid by *every* session in which the server is connected, including the ones that never touch a video. The skill, by contrast, costs nothing until it is invoked — and 1,737 tokens when it is. So:

- If a session will handle **one or more videos**, the server is cheaper.
- If a session will handle **no video at all**, the server costs 548 tokens for nothing and the skill costs zero.

Pick accordingly. If most of your sessions are not about video, keep the skill. If you have an agent whose whole job is video, wire the server.

Note the saving is on the **text** side only. The contact sheet image itself is unchanged by this — both paths read the same image, and on a typical run the image dominates the total. The server reduces the text overhead around it, not the vision cost.

## Running it

The server ships as a bin in the npm package:

```bash
npm i -g peepshow
peepshow-mcp
```

It speaks **JSON-RPC 2.0 over stdio**, newline-delimited, protocol revision `2024-11-05`. There is nothing to configure and no port — your MCP client spawns it and talks to it over the pipe.

**stdout is the protocol channel.** All diagnostics go to stderr. On startup it writes one line there:

```
peepshow-mcp 0.9.4 ready (cli: sibling)
```

Implemented directly, with no `@modelcontextprotocol/sdk` dependency — peepshow takes no runtime deps beyond ffmpeg, and the protocol surface used here is small enough that the SDK would cost more than it saves.

## Client configuration

### Claude Code

```bash
claude mcp add peepshow -- peepshow-mcp
```

Or by hand in `.mcp.json` / your user settings:

```json
{
  "mcpServers": {
    "peepshow": {
      "command": "peepshow-mcp",
      "args": []
    }
  }
}
```

> Installing the Claude Code **plugin** already gives you `/peepshow:slides` via the skill. Adding the MCP server as well means both surfaces are in context and you pay for both. Pick one.

### Cursor, Windsurf, Cline, Zed and other `mcpServers` clients

Same block, in whichever file the client reads (`.cursor/mcp.json`, `~/.codeium/windsurf/mcp_config.json`, the Cline MCP settings, and so on):

```json
{
  "mcpServers": {
    "peepshow": {
      "command": "peepshow-mcp",
      "args": []
    }
  }
}
```

### Codex CLI

`~/.codex/config.toml`:

```toml
[mcp_servers.peepshow]
command = "peepshow-mcp"
args = []
```

### Generic / anything else

Any client that can spawn a command and speak newline-delimited JSON-RPC over its stdio will work. The only requirement is that `peepshow-mcp` is on `PATH` — or give an absolute path to the installed bin.

No credentials, no tokens, no network. The server runs ffmpeg locally through the peepshow CLI and nothing leaves the machine.

## Tools

Four tools, few parameters each. The CLI has dozens of flags; exposing them all would put more in the context window than the handles save — so the surface is deliberately narrow and the descriptions are terse, because `tools/list` is itself context paid for on every session.

### `peepshow_watch`

Extract frames from a video and render a contact sheet. Returns a handle, not the data.

| Argument | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `input` | string | yes | Video path, `http(s)`/`rtsp` URL, or data URI |
| `options.maxFrames` | integer | no | Frame ceiling |
| `options.tokenBudget` | integer | no | Vision-token budget for the sheet |
| `options.sheetStyle` | string | no | `photo` \| `mono` \| `sketch` |
| `options.start` | string or number | no | Clip start — seconds, or `0:07` / `1:02:03` |
| `options.duration` | number | no | Clip length in seconds |

Returns five scalars and nothing else:

```json
{
  "runId": "run-mbk2x9f-1",
  "sheetPath": "/tmp/peepshow-abc123/sheet_001.jpg",
  "frameCount": 6,
  "durationSeconds": 12.5,
  "strategy": "scene"
}
```

`sheetPath` is `null` when no sheet was produced. The intended flow is: read the image at `sheetPath`, and reach for `peepshow_detail` only if the sheet leaves a question unanswered.

### `peepshow_detail`

Fetch one section of a stored run's data on demand.

| Argument | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `runId` | string | yes | From a previous `peepshow_watch` |
| `field` | string | yes | `frames` \| `transcript` \| `video` \| `extraction` \| `audio` \| `ocr` |

Returns that section of the CLI's JSON emit verbatim. `transcript` is the odd one out — the CLI nests it under `audio.transcript` rather than emitting it top-level, and it is also the single largest thing a run produces, which makes it the section most worth fetching on demand rather than pushing.

When the run genuinely has no such section — OCR was not requested, there is no audio track — the result is not an error but a miss:

```json
{ "runId": "run-mbk2x9f-1", "field": "ocr", "present": false }
```

"This run has no transcript" is an answer, not a failure.

### `peepshow_crop`

Cut a full-resolution region out of the frame nearest a timestamp. For when a sheet tile is too small to read.

| Argument | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `runId` | string | yes | From a previous `peepshow_watch` |
| `timestamp` | string or number | yes | Seconds (`12.5`) or a clock time (`0:07`, `1:02:03`) |
| `box` | number[4] | yes | `[x, y, w, h]` as fractions of the frame, `0..1` |

Every `box` value must be between 0 and 1, and `w`/`h` must be greater than 0 — a zero-area crop is rejected up front rather than handed to ffmpeg, because an ffmpeg exit code is not something the model can act on.

Returns the file path:

```json
{ "path": "/tmp/peepshow-abc123/frame_0003.crop_480_270_960x540.jpg" }
```

### `peepshow_burst`

Grab every frame in a short window around one instant, for moments ordinary sampling steps over.

| Argument | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `runId` | string | yes | From a previous `peepshow_watch` |
| `timestamp` | string or number | yes | Seconds or a clock time |
| `count` | integer | no | Frames to grab, `1..240` |

Returns the frame paths:

```json
{ "paths": ["/tmp/peepshow-xyz/burst_0001_t0007.400.jpg", "/tmp/peepshow-xyz/burst_0002_t0007.433.jpg"] }
```

`burst` re-reads the **source video**, not the run directory, which is why the handle store keeps the original input alongside the output path.

## Handles and lifecycle

A handle is a `runId` of the form `run-<clock>-<counter>`, minted when `peepshow_watch` succeeds.

- **Handles are in-memory and per-process.** They live for the lifetime of that `peepshow-mcp` process only. Restart the client, restart the server, and every previous `runId` is gone.
- **Handles are bounded.** The store keeps the 32 most recent runs; past that the oldest is evicted, so a long-lived session cannot grow without bound.
- **Handles are not the frames.** The extracted frames, sheets and run directory are ordinary files written by the CLI and they outlive the handle. Losing a `runId` means losing the ability to call `peepshow_detail` / `peepshow_crop` / `peepshow_burst` against that run, not losing the output.

An unknown or evicted `runId` comes back as a tool error that says how many handles are currently held and tells the model to run `peepshow_watch` again. That is deliberate: a bad argument is the model's problem and belongs in a result it can read and correct, whereas a transport fault is the client's problem and belongs in a JSON-RPC error.

## Which CLI the server runs

`peepshow-mcp` is a front end — the actual work is a `peepshow` CLI subprocess. Which one it picks matters, and the order is:

1. **`PEEPSHOW_BIN`** — an explicit override. Set it to the executable you want.
2. **The sibling bundle** — the CLI shipped alongside the server in the same install. Run under the current Node, so it works from a source checkout and on Windows alike.
3. **`peepshow` on `PATH`** — last resort.

This is the **inverse** of how peepshow picks ffmpeg, where `PATH` wins because distro builds carry hardware acceleration the bundled binary lacks. ffmpeg is third-party; this CLI is peepshow's own code, so the only thing that matters is that it matches the server asking for it. The sibling is version-locked by construction; `PATH` is whatever was installed globally and forgotten.

The chosen source is printed on stderr at startup as `(cli: sibling)`, `(cli: system)` or `(cli: override)`.

## Troubleshooting

### `cannot find the peepshow CLI`

```
peepshow-mcp: cannot find the peepshow CLI. Install it with `npm i -g peepshow`,
or point PEEPSHOW_BIN at the executable.
```

Exit code 3. Install the package globally, or set `PEEPSHOW_BIN` to the absolute path of the `peepshow` bin.

### A stale global install silently degrading results

**This is the failure that drove the resolution order above.** A `0.9.2` global on `PATH`, driven by a `0.9.4` server, produced **no contact sheet at all** — and reported it only as `sheet none` on stderr. Not a crash, not an error: a wrong answer. The server had already promised the model a `sheetPath` and handed back `null`, and the model had no way to tell "this clip produced no sheet" from "your CLI is three versions behind".

The server now prefers its own version-locked sibling bundle over whatever is on `PATH`, which makes the mismatch impossible by default. If you are seeing it anyway:

1. Check the startup line on stderr. `(cli: system)` means it fell through to `PATH` — the sibling bundle was not found, which usually means an odd or partial install.
2. Check the versions agree: `peepshow --version` against the version in the `ready` line.
3. Force it: set `PEEPSHOW_BIN` to the matching executable.
4. Upgrade the global: `npm i -g peepshow` (npm's local metadata cache can lag the registry — add `--prefer-online` if it claims there is nothing newer).

### The client disconnects mid-handshake

Something wrote to stdout that was not a JSON-RPC frame. stdout is the protocol channel and nothing else may touch it; this is the single most common way stdio MCP servers break. If you are running a patched or wrapped build, check that every diagnostic goes to stderr.

### `unknown runId '…'`

The handle expired with the server process, or was evicted after 32 newer runs. Call `peepshow_watch` again. The frames on disk are unaffected.

### A tool returns an error instead of data

Tool-level failures come back as results with `isError` set and a one-line reason — usually the last line of the CLI's stderr, prefixed with which command failed and its exit code (`peepshow crop failed (exit N): …`). The peepshow exit-code table in [`README.md`](../README.md) explains what each code means.

### Nothing appears in the client's tool list

Confirm the binary runs on its own first:

```bash
printf '{"jsonrpc":"2.0","id":1,"method":"tools/list"}\n' | peepshow-mcp
```

You should get one line of JSON listing the four tools, plus the `ready` line on stderr. If that works and the client still shows nothing, the problem is the client's config file, not the server.

## See also

- [`README.md`](../README.md) — the CLI, its flags, and the exit-code table.
- [`docs/INTEGRATIONS.md`](./INTEGRATIONS.md) — the non-MCP wiring for each agent, which is the default path.
- [`docs/SERVE.md`](./SERVE.md) — `peepshow serve`, the local HTTP run browser. Different thing entirely.
- [`docs/PLUGINS.md`](./PLUGINS.md) — sink plugins, for fanning run data out to other systems.
