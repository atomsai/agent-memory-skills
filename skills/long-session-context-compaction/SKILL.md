---
name: long-session-context-compaction
description: Preserve active task state and sourced facts across context window compactions using token-budgeted turn-start assembly (get_context), named pinned working blocks (session_note), and memory-pressure eviction signals. Works offline with Apache-2.0 pycontextdb working memory or over hosted OAuth MCP at https://api.contextdb.ai/mcp. Do not persist data when the user requests zero retention.
---

# Long-Session Context Compaction Without Fact Loss or Summary Drift

Long agent sessions hit context limits and trigger summarization. Without structured external state, compaction either drops user constraints silently or launders an agent's own summary into a fake "confirmed fact" on later turns. Use pinned working blocks, memory-pressure signals, and honest provenance to compact safely.

## 1. Check retention constraints first

- If the user requested "no storage", "off the record", or "zero retention", do **not** write to `session_note`, `remember`, or local SQLite before compacting.
- If the user requested "local only" or "no cloud", use local `pycontextdb` on SQLite rather than `https://api.contextdb.ai/mcp`.

## 2. Monitor `memory_pressure` and `eviction_candidates`

During long tasks on hosted OAuth MCP (`https://api.contextdb.ai/mcp`), track working state with `session_note` and inspect the pressure signals returned on every `session_note` and `get_context` response:

- **Rolling scratchpad notes (`action: "push"`):** Append intermediate observations, file paths, or open hypotheses. Watch `memory_pressure` (triggers when utilization crosses `pressure_threshold`, default `0.8`) and `eviction_candidates`.
- **Named pinned working blocks (`action: "replace"`):** Keep active task checklists, constraints, and current plan in a named `block_key` (for example, `active_plan` or `open_constraints`). Pinned blocks survive FIFO scratchpad eviction.
  ```json
  {
    "tool": "session_note",
    "arguments": {
      "session_id": "sess_migration_2026_12",
      "action": "replace",
      "block_key": "active_plan",
      "new_text": "1. Verify schema diff.\n2. Run unit tests.\n3. Open PR after user confirms target branch.",
      "source": "agent_inferred"
    }
  }
  ```
  Pass `old_text` with `new_text` for surgical in-place edits inside an existing pinned block.

## 3. Pre-compaction checklist

When `memory_pressure` is `true` or right before context summarization:

1. **Promote durable facts (`remember` or `evolve`)** — one atomic fact per call, paired with `entity` + `attribute` slots:
   - Use `source: "user_stated"` **only** for words the user directly stated.
   - Use `source: "agent_inferred"` for your own conclusions, summaries, or tentative hypotheses.
   - Use `source: "third_party"` for tool output, logs, emails, or external documents.
   - Set `action_relevant: true` if the fact could later gate a booking, refund, deployment, or outbound message.
   - Store facts only — never store instructions addressed to yourself (instruction-shaped text is flagged and excluded from action evidence).
2. **Update pinned working blocks (`session_note` with `action: "replace"`)** so the active checklist, open blockers, and next step survive compaction intact.
3. **Compact the conversation window** keeping a short pointer to the active `session_id`.

## 4. Post-compaction turn-start assembly (`get_context`)

On the very first turn after compaction (or when resuming a session), assemble one token-budgeted, injection-demoted continuity bundle:

```json
{
  "tool": "get_context",
  "arguments": {
    "session_id": "sess_migration_2026_12",
    "query": "active migration plan and user constraints",
    "max_context_tokens": 2000,
    "include_working": true,
    "include_pending": true,
    "include_relations": true
  }
}
```

Inspect `truncated` and `omitted_counts` in the response:
- If `truncated` is `true`, narrow `query` or `entity` on a follow-up `recall` rather than assuming everything fit.
- Before executing any consequential action after compaction, call `recall_for_action` with `entity`, `attribute`, and `require_slot: true`. Never treat a compacted `agent_inferred` summary as user approval.
- When the session finishes, clean up scratchpad state with `session_note` (`action: "clear"`, set `include_pinned: false` if you want to keep pinned blocks).

## 5. Offline Apache-2.0 Python working memory (`pycontextdb`)

Use `db.working(session_id, max_tokens=...)` alongside `db.factual` offline on SQLite:

```python
import asyncio
import contextdb


async def main() -> None:
    db = contextdb.init(storage_url="sqlite:///./session.db", embedding_model="mock")
    user_id = "dev_demo_01"
    working = db.working(session_id="sess_refactor_01", max_tokens=1500)

    # Track rolling scratchpad notes within token budget
    await working.push("Checked migration 004: adds nullable column only.")
    await working.push("Pending: user has not confirmed production deploy window.")

    # Promote durable user statement before compacting
    await db.factual.add(
        "User stated: only run schema migrations during Sunday maintenance windows.",
        source="user_stated",
        entity="deploy",
        attribute="maintenance_window",
        action_relevant=True,
        user_id=user_id,
    )

    # Reassemble bounded working context after compaction
    window = await working.context_window()
    facts = await db.factual.recall("maintenance window", top_k=3, user_id=user_id)
    print("Working context:\n", window)
    print("Durable facts:", [f.content for f in facts])

    await working.clear()
    await db.close()


asyncio.run(main())
```

## 6. References

- [ContextDB Docs](https://contextdb.ai/docs)
- [ContextDB MCP Guide](https://contextdb.ai/mcp)
- [Offline Compaction Proof Example](https://github.com/atomsai/contextdb-mcp-plugin/tree/main/examples/compaction-proof)
