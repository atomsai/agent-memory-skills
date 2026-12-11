---
name: cross-client-mcp-memory
description: Share one portable persistent memory store across Claude Code, Cursor, Grok Build, Codex, ChatGPT, VS Code, and OpenClaw using OAuth 2.1 Streamable HTTP MCP at https://api.contextdb.ai/mcp or a local Apache-2.0 pycontextdb server. Use when configuring MCP memory connectors across multiple AI clients without copying long-lived API keys into desktop configs.
---

# Cross-Client MCP Memory Continuity

Connect multiple coding and assistant clients to one scoped persistent memory partition so preferences, project decisions, and working notes carry seamlessly across tools without pasting static project keys into client configuration files.

## 1. Choose hosted OAuth MCP vs. local-only server

- **Hosted OAuth 2.1 Streamable HTTP MCP (recommended for cross-device / multi-client sync):**
  - Endpoint: `https://api.contextdb.ai/mcp`
  - Auth: OAuth 2.1 Authorization Code + S256 PKCE with Dynamic Client Registration (RFC 7591), 1-hour access tokens, rotating 30-day refresh tokens, and immediate revocation at [ContextDB Console Settings](https://app.contextdb.ai/settings).
  - Scope safety: Each OAuth grant binds one account, one project, and one server-derived opaque partition. Never pass `user_id` on OAuth MCP calls, and never store server API keys in client config files.
  - Status: Hosted Alpha (stateless JSON-RPC 2.0 `tools/*` only; no SSE streaming, resumable sessions, or uptime SLA).
- **Local-only / offline MCP (`pycontextdb`, Apache-2.0):**
  - If your environment forbids cloud requests, run the single-node local server on SQLite instead:
    ```bash
    pip install "pycontextdb[serve]"
    contextdb serve --http --host 127.0.0.1 --port 8080 --token "$CONTEXTDB_SERVE_TOKEN"
    ```

## 2. Configure each client

### Claude Code
```bash
claude mcp add --transport http contextdb https://api.contextdb.ai/mcp
```
Then run `/mcp` inside Claude Code (or `claude mcp login contextdb`) to complete browser OAuth sign-in and pick your project.

### Cursor
Add to `~/.cursor/mcp.json` (user-wide) or `.cursor/mcp.json` (project-scoped):
```json
{
  "mcpServers": {
    "contextdb": {
      "url": "https://api.contextdb.ai/mcp"
    }
  }
}
```
Cursor discovers OAuth 2.1 metadata automatically on first connection.

### Grok Build
```bash
grok mcp add --transport http contextdb https://api.contextdb.ai/mcp
```
Or add to `.grok/config.toml`:
```toml
[mcp_servers.contextdb]
url = "https://api.contextdb.ai/mcp"
```

### OpenAI Codex CLI
```bash
codex mcp add contextdb --url https://api.contextdb.ai/mcp
```
Or add to `~/.codex/config.toml`:
```toml
[mcp_servers.contextdb]
url = "https://api.contextdb.ai/mcp"
```

### VS Code / GitHub Copilot
Add to `.vscode/mcp.json` (`"type": "http"` selects Streamable HTTP):
```json
{
  "servers": {
    "contextdb": {
      "type": "http",
      "url": "https://api.contextdb.ai/mcp"
    }
  }
}
```

### ChatGPT, Claude Desktop, and Web Assistants
Add `https://api.contextdb.ai/mcp` as a remote Streamable HTTP MCP connector and complete the OAuth browser consent flow, choosing the same ContextDB project used by your IDE clients.

### OpenClaw
Configure the Streamable HTTP MCP endpoint `https://api.contextdb.ai/mcp` in your OpenClaw MCP configuration (or point to your local `pycontextdb[serve]` instance for air-gapped hosts) and authorize against the same project.

## 3. Shared cross-client session convention

To keep continuity clean when switching from one client to another (for example, researching in ChatGPT or Claude, then implementing in Cursor or Claude Code):

1. **Start every session with `get_context`:**
   ```json
   {
     "tool": "get_context",
     "arguments": {
       "query": "current project architecture decisions and preferences",
       "session_id": "proj-checkout-v2",
       "max_context_tokens": 2000
     }
   }
   ```
2. **Use a consistent `session_id` per active workstream** (for example, `proj-checkout-v2` or ticket ID) so `session_note` pinned working blocks are visible from whichever client picks up the task next.
3. **Promote durable facts with `remember`** using `entity` + `attribute` slots (for example, `entity="workspace"`, `attribute="test_command"`) so they outlive the active session across every connected client.
4. **Gate any side effects with `recall_for_action`** passing `entity`, `attribute`, and `require_slot: true`.

## 4. Troubleshooting and revocation

- **Wrong project connected:** Revoke the client grant in [ContextDB Console Settings](https://app.contextdb.ai/settings) and reconnect, selecting the intended project during OAuth consent.
- **`memory:write scope is required`:** Re-authorize the client with write scope enabled.
- **Do not share one project across unrelated end users:** For multi-user backend apps, call the server-side HTTP API (`https://api.contextdb.ai`) with `CONTEXTDB_API_KEY` stored in server secrets and pass each authenticated end user's own `user_id`.

## 5. References

- [ContextDB MCP documentation](https://contextdb.ai/mcp)
- [ContextDB Console](https://app.contextdb.ai)
- [ContextDB MCP Plugin repository](https://github.com/atomsai/contextdb-mcp-plugin)
