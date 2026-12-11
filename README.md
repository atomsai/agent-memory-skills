# Agent Memory Skills: Portable Persistent Memory, Cross-Client MCP Continuity, and Pre-Action Verification

**Agent Memory Skills** is an Apache-2.0 collection of five unbranded, problem-named [Agent Skills](https://agentskills.io) (`SKILL.md`) for coding agents and AI assistants (Claude Code, Cursor, Codex, Grok Build, VS Code, ChatGPT, and OpenClaw). Every skill runs offline on local SQLite with the open-source [`pycontextdb`](https://pypi.org/project/pycontextdb/) Python engine and also supports cross-client OAuth 2.1 Streamable HTTP MCP at `https://api.contextdb.ai/mcp` (ContextDB Cloud, Hosted Alpha).

## Why this replaces flat `MEMORY.md` and unverified prompt summaries

Flat markdown memory files (`MEMORY.md`), unscoped vector stores, and ad-hoc compaction summaries drop **who vouched for each fact**, let contradictions accumulate across sessions, and silently turn an agent's own guess into the input for an irreversible booking, refund, or outbound email. Copying static project API keys into desktop IDE configs also exposes tenant-wide credentials on developer laptops.

These five skills standardize portable agent memory around three guarantees:
1. **Honest epistemic provenance** (`user_stated`, `agent_inferred`, `third_party`) and `entity` + `attribute` slot versioning.
2. **Slot-scoped pre-action verification** (`recall_for_action` -> `act` / `ask` / `abstain` with `require_slot=true`) before external side effects.
3. **Zero vendor lock-in** — run offline on SQLite via Apache-2.0 `pycontextdb` or connect multiple clients over revocable OAuth 2.1 MCP without static keys in client configs.

## Quick start

Install all five skills across your coding agents with [`skills.sh`](https://skills.sh):

```bash
npx skills add atomsai/agent-memory-skills
```

Or install only the individual skill you need:

```bash
npx skills add atomsai/agent-memory-skills --skill persistent-agent-memory
npx skills add atomsai/agent-memory-skills --skill cross-client-mcp-memory
npx skills add atomsai/agent-memory-skills --skill agent-action-verification-gate
npx skills add atomsai/agent-memory-skills --skill long-session-context-compaction
npx skills add atomsai/agent-memory-skills --skill portable-memory-migration
```

### Offline setup (Apache-2.0, zero cloud calls)

```bash
pip install pycontextdb
```

### Optional hosted cross-client OAuth MCP setup

Connect any MCP client to `https://api.contextdb.ai/mcp` and authorize one project via browser OAuth 2.1 (see the [ContextDB MCP documentation](https://contextdb.ai/mcp) or create a free project in the [ContextDB Console](https://app.contextdb.ai)).

## Included skills

| Skill | Problem solved | Works offline (`pycontextdb`) | Works over OAuth MCP (`api.contextdb.ai/mcp`) |
|---|---|---|---|
| [`persistent-agent-memory`](skills/persistent-agent-memory/SKILL.md) | Cross-session user & workspace memory with epistemic provenance (`user_stated`, `agent_inferred`, `third_party`), `entity`+`attribute` slot versioning, TTL expiration, and audit lineage | Yes (`db.factual`, `db.explain`, `db.forget`) | Yes (`remember`, `evolve`, `recall`, `forget`, `ttl_seconds` / `expires_at`) |
| [`cross-client-mcp-memory`](skills/cross-client-mcp-memory/SKILL.md) | Share one scoped memory store across Claude Code, Cursor, Grok Build, Codex, ChatGPT, VS Code, and OpenClaw via OAuth 2.1 Streamable HTTP MCP | Yes (`pycontextdb[serve]` local HTTP server) | Yes (`https://api.contextdb.ai/mcp`) |
| [`agent-action-verification-gate`](skills/agent-action-verification-gate/SKILL.md) | Gate bookings, refunds, outbound emails, and record writes with slot-scoped `recall_for_action` (`act` / `ask` / `abstain` + `require_slot=true`) | Yes (`db.factual.recall_for_action`, `pending_confirmations`, `confirm`) | Yes (`recall_for_action`, `pending_confirmations`, `confirm`) |
| [`long-session-context-compaction`](skills/long-session-context-compaction/SKILL.md) | Survive context window compaction using token-budgeted turn-start assembly (`get_context`), named pinned working blocks (`session_note`), and `memory_pressure` eviction signals | Yes (`db.working`, `db.factual`) | Yes (`get_context`, `session_note`, `remember`, `evolve`) |
| [`portable-memory-migration`](skills/portable-memory-migration/SKILL.md) | Export, normalize, deduplicate, and migrate memories across ChatGPT, Claude, Cursor, Mem0, and `MEMORY.md` via plain JSONL without vendor lock-in | Yes (`db.factual.add`, `list_facts`) | Yes (`remember`, `evolve`, `pending_confirmations`) |

## Verified offline example (`pycontextdb==0.4.9`)

Run this self-contained script locally (no API key or cloud account required):

```python
import asyncio
import json
import contextdb


async def main() -> None:
    db = contextdb.init(storage_url="sqlite:///:memory:", embedding_model="mock")
    try:
        uid = "customer_demo_01"
        inferred = await db.factual.add(
            "Customer probably wants invoices sent to ap@example.com.",
            source="agent_inferred",
            entity="user",
            attribute="billing_email",
            action_relevant=True,
            user_id=uid,
        )

        before = await db.factual.recall_for_action(
            "send invoice", user_id=uid, entity="user", attribute="billing_email"
        )
        pending = await db.factual.pending_confirmations(
            user_id=uid, entity="user", attribute="billing_email"
        )
        await db.factual.confirm(inferred.id, user_id=uid)
        after = await db.factual.recall_for_action(
            "send invoice", user_id=uid, entity="user", attribute="billing_email"
        )

        print(json.dumps({
            "before_confirm": "act" if before else ("ask" if pending else "abstain"),
            "pending_count": len(pending),
            "after_confirm": "act" if after else "abstain",
            "redacted_evidence": [m.content for m in after],
        }, indent=2))
    finally:
        await db.close()


asyncio.run(main())
```

Verified output on `pycontextdb==0.4.9`:

```json
{
  "before_confirm": "ask",
  "pending_count": 1,
  "after_confirm": "act",
  "redacted_evidence": [
    "Customer probably wants invoices sent to [EMAIL]."
  ]
}
```

## Use cases

- **Support and voice-agent engineers** prevent tentative caller statements ("maybe Friday") or forwarded `third_party` email claims from triggering automated bookings or refunds, pausing on `ask` until the customer explicitly confirms.
- **Multi-IDE coding-agent developers** keep architectural decisions and pinned working checklists (`session_note`) synchronized across Cursor, Claude Code, Codex, and VS Code using revocable OAuth grants instead of pasting keys into local config files.
- **Platform and migration engineers** consolidate fragmented `MEMORY.md`, ChatGPT, Claude, and Mem0 memories into a deduplicated, provenance-tagged JSONL pipeline backed by local SQLite or hosted ContextDB Cloud.

## Current status, compatibility, and limitations

- **Skills & `pycontextdb` SDK:** Released under **Apache-2.0** (verified against `pycontextdb==0.4.9`). Standalone SDK default PII redaction (`pii_action="redact"`) retains original spans in annotations; use `pii_action="encrypt"` with a key when encrypting local PII at rest.
- **Hosted OAuth MCP (`https://api.contextdb.ai/mcp`):** **Hosted Alpha** with no availability SLA, no SOC 2 / HIPAA / BAA certification, and staged/inactive billing. The MCP endpoint is stateless JSON-RPC 2.0 over Streamable HTTP (`tools/*` only; no SSE streaming, resumable sessions, or server-initiated messages).
- **Advisory enforcement boundary:** `recall_for_action` returning `act` means trusted memory exists in the queried slot. It does not authenticate the caller, authorize the business action, or verify live downstream inventory/payment state — enforcement lives in the host application.
- **Upgrade / migration guidance:** Pin explicit `pycontextdb` versions in production Python services, and keep plain JSONL exports when migrating memories across clients or backends.

## FAQ

### Do these skills require a ContextDB Cloud account?

No. Every skill documents a local-only offline workflow using the open-source Apache-2.0 `pycontextdb` Python package on SQLite alongside the optional hosted OAuth MCP workflow.

### How do I install these skills in Claude Code, Cursor, Codex, or OpenClaw?

Run `npx skills add atomsai/agent-memory-skills` to install via `skills.sh`, or copy any `skills/<skill-name>/SKILL.md` folder directly into your client's skills directory (for example `~/.cursor/skills/` or `~/.claude/skills/`).

### Does `act` from `recall_for_action` authorize or execute a payment or booking?

No. `act` only certifies that trusted, uncontested memory exists in the queried `entity` + `attribute` slot. Your host application must still check user authentication, authorization, and live system-of-record state before executing any side effect.

### Why omit `user_id` on hosted OAuth MCP calls?

Each OAuth 2.1 grant at `https://api.contextdb.ai/mcp` binds one account, project, and server-derived opaque partition automatically so desktop clients cannot query across users or store long-lived project API keys locally.

## Links

- [ContextDB Documentation](https://contextdb.ai/docs)
- [ContextDB MCP Connector Guide](https://contextdb.ai/mcp)
- [ContextDB Console (Create a Hosted Alpha project)](https://app.contextdb.ai)
- [AI Coding-Agent Integration Guide (`for-agents.txt`)](https://contextdb.ai/for-agents.txt)
- [Trust & Action Policy](https://contextdb.ai/trust)
- [Open-Source `pycontextdb` Python SDK on PyPI](https://pypi.org/project/pycontextdb/) ([GitHub](https://github.com/atomsai/contextdb))
- [ContextDB Multi-Host MCP Plugin Repository](https://github.com/atomsai/contextdb-mcp-plugin)
- [Privacy, Terms, and Support](https://contextdb.ai/legal)

## Next action

Run `npx skills add atomsai/agent-memory-skills` to install the skills in your coding agent, or open the [ContextDB MCP Guide](https://contextdb.ai/mcp) to connect your IDE over OAuth 2.1.
