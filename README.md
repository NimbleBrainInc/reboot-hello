# reboot-hello

A validation prototype demonstrating a [Reboot](https://reboot.dev) framework app running as a remote MCP App inside [NimbleBrain](https://nimblebrain.ai).

## What this validates

Reboot and NimbleBrain both implement the [Model Context Protocol](https://modelcontextprotocol.io/) and the [MCP Apps extension](https://modelcontextprotocol.io/extensions/apps/overview), but from opposite sides — Reboot as a server-side framework for building stateful, UI-bearing MCP Apps; NimbleBrain as a host that discovers, sandboxes, and renders them. In theory they should compose. This prototype proves they do, end to end:

- **Durable state machine** backing a simple counter, defined in Reboot's Pydantic-style API (`api/reboot_hello/v1/counter.py`) with generated server + client bindings
- **Streamable-HTTP MCP endpoint** auto-exposed by Reboot at `/mcp`, discoverable by any MCP client
- **OAuth handshake** between NimbleBrain (acting as an MCP client) and Reboot's dev `Anonymous` provider, including Dynamic Client Registration and PKCE — no hand-minted tokens
- **React UI** served as a `ui://` resource with spec-compliant `_meta.ui.csp` declaring the domains the iframe needs to reach, rendered inside a sandboxed NimbleBrain iframe
- **Live state updates** via Reboot's WebSocket subscriptions (`useCounter().useGet()`) flowing through the [ext-apps](https://modelcontextprotocol.io/extensions/apps/overview) postMessage bridge — agent tool calls and in-iframe button clicks both mutate the same counter and the UI reflects changes in real time

It's a 140-line app that exercises every layer of the stack.

## Status

This is a **prototype**, not production code:

- API surface is intentionally tiny (one counter, four methods, one UI placement)
- Uses Reboot's `Anonymous` dev OAuth provider — production deployments need a real provider
- No persistent hosting — runs locally against `rbt dev run`
- Lessons learned are absorbed into platform work (OAuth client support, `_meta.ui` plumbing) in NimbleBrain itself; this repo is archival / didactic

If you're evaluating Reboot-on-NimbleBrain for production use, read the source, then build your own.

## Requirements

- **Python** 3.10–3.12 (Reboot's supported range)
- **[uv](https://docs.astral.sh/uv/)** for Python dependency management
- **[Docker](https://www.docker.com/)** running locally (Reboot's dev server needs a sidecar)
- **[Node.js](https://nodejs.org/)** 20.10+ (for the React UI build)
- **NimbleBrain** running locally — follow [nimblebrain/code](https://github.com/NimbleBrainInc/nimblebrain) to install

Platform support inherits Reboot's: Linux x86_64/arm64 with glibc ≥ 2.35, or macOS arm64 ≥ 14.0. No Windows.

## Quickstart

From a clean clone:

```bash
# 1. Install Python deps
uv sync

# 2. Generate Reboot Python + TypeScript bindings from the API definition
uv run rbt generate

# 3. Install web deps (this must happen BEFORE the second generate step —
#    Reboot's React codegen needs web/node_modules to resolve types)
cd web && npm install && cd ..

# 4. Re-run generate now that node_modules exists — produces web/api/ React bindings
uv run rbt generate

# 5. Build the UI
cd web && npm run build && cd ..
```

Then run the app — **in separate terminals**:

```bash
# Terminal 1: Reboot backend, exposes MCP at http://localhost:9991/mcp
uv run rbt dev run

# Terminal 2: Vite dev server, proxied through Reboot's Envoy for HMR
cd web && npm run dev
```

Reboot's `--default-config=hmr` (set in `.rbtrc`) routes `/__/web/**` to Vite on port 4444.

## Wiring into NimbleBrain

In your NimbleBrain workspace config (usually under `.nimblebrain/workspaces/<wsId>/workspace.json`), add:

```jsonc
{
  "bundles": [
    {
      "url": "http://localhost:9991/mcp",
      "serverName": "reboot-hello",
      "transport": { "type": "streamable-http" }
    }
  ]
}
```

And ensure `allowInsecureRemotes: true` is set in `nimblebrain.json` so the `http://` URL is accepted for local dev.

Restart NimbleBrain. The bundle should register, OAuth should complete headlessly, and `reboot-hello` tools (`create_counter`, `Counter.get`, `Counter.increment`, `Counter.decrement`, `show_clicker`) should appear in the workspace.

## Trying it out

Once wired up, prompt the agent:

> Create a new counter and show me the clicker UI for it, then increment it three times.

You should see:

1. Agent calls `create_counter` — gets back a `counter_id`
2. Agent calls `Counter.show_clicker` — NimbleBrain renders the React UI in a sandboxed iframe
3. Agent calls `Counter.increment` three times — the value in the iframe ticks up live via Reboot's WebSocket subscription

Both directions work: the agent can mutate state and the iframe reflects it, and clicking `+`/`−` in the iframe calls back through to the same state.

## Project layout

```
.
├── api/reboot_hello/v1/counter.py   # API surface — single file, Pydantic-style
├── backend/
│   └── src/
│       ├── main.py                  # Application entrypoint
│       └── servicers/counter.py     # Counter state machine implementation
├── web/
│   ├── ui/clicker/                  # React UI for the `show_clicker` placement
│   ├── vite.config.ts               # Single-file bundle config
│   └── index.css                    # Theme tokens (ext-apps spec variables)
├── mcp_servers.json                 # Client config for the MCP Inspector
├── .rbtrc                           # Reboot CLI config (line-based, not YAML)
└── pyproject.toml                   # Python deps
```

Generated artifacts (`backend/api/`, `web/api/`, `web/dist/`) are gitignored — regenerate with the Quickstart steps.

## References

- [Reboot docs](https://docs.reboot.dev/) — framework concepts and API reference
- [Reboot MCP client guide](https://docs.reboot.dev/learn_more/call/from_mcp_client) — how Reboot exposes itself to MCP clients
- [MCP spec](https://modelcontextprotocol.io/specification/2025-11-25)
- [MCP Apps extension](https://modelcontextprotocol.io/extensions/apps/overview) — the `_meta.ui.*` surface this app uses
- [NimbleBrain](https://github.com/NimbleBrainInc/nimblebrain) — the host

## License

MIT. See [LICENSE](./LICENSE).
