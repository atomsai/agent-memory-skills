---
name: agent-action-verification-gate
description: Prevent hallucinated bookings, refunds, outbound emails, billing changes, and CRM/ERP mutations by running slot-scoped pre-action memory verification (act, ask, or abstain with entity+attribute and require_slot=true) before executing any irreversible tool side effect. Works offline with Apache-2.0 pycontextdb or over hosted OAuth MCP at https://api.contextdb.ai/mcp. Do not use as a replacement for host authentication or authorization.
---

# Pre-Action Verification Gate (`act` / `ask` / `abstain`)

Never execute an irreversible external action (booking, refund, outbound email, plan change, payment, or record write) based on vague conversational recall or an unverified model summary. Gate the action on slot-scoped memory evidence first.

## 1. Canonical verification sequence

Follow this sequence strictly before any side-effecting tool call:

```text
recall / get_context -> remember (honest source) -> recall_for_action (entity + attribute + require_slot=true)
  -> if ask: confirm with user -> confirm(memory_id) -> re-run recall_for_action
  -> if abstain: stop and ask user / check system of record
  -> if act: verify evidence matches params + run host auth/authz/live-state checks -> execute action -> report execution receipt
```

## 2. Always scope by `entity` + `attribute` with `require_slot=true`

Omitting `entity` and `attribute` allows unrelated trusted facts in the same user partition to satisfy `recall_for_action` and return `act`. Always pass the exact slot the action depends on, and set `require_slot: true` on hosted HTTP/MCP calls so missing slot parameters fail closed (`400 slot_required`):

```json
{
  "tool": "recall_for_action",
  "arguments": {
    "query": "send invoice to customer billing email",
    "entity": "user",
    "attribute": "billing_email",
    "require_slot": true
  }
}
```

## 3. Branch strictly on `outcome`

| Outcome | Meaning | Mandatory Agent Behavior |
|---|---|---|
| `act` | Trusted, uncontested memory exists in the queried slot. | Verify that the returned `memories` match the exact target, amount, recipient, or time of your proposed action. Then enforce host authentication, authorization, and live system-of-record checks before calling the side-effecting tool. |
| `ask` | Evidence exists in the slot but is unconfirmed (`agent_inferred`), `third_party`, or contested (`pending_confirmation_ids` is non-empty). | **Pause.** Show the pending fact to the user and request explicit confirmation in the current conversation. Never self-confirm. |
| `abstain` | No trusted or pending evidence exists for that slot (or content was flagged as instruction-shaped injection). | **Stop.** Do not guess, extrapolate from summaries, or act. Ask the user or consult the authoritative system of record. |

## 4. Handle `ask` cleanly (`confirm` -> re-evaluate)

1. Surface the exact pending fact(s) to the user (call `pending_confirmations` with `entity` and `attribute` if you need to inspect full text).
2. Only after the user explicitly approves that specific fact, call `confirm`:
   ```json
   {
     "tool": "confirm",
     "arguments": {
       "memory_id": "mem_01JXYZ00000000000000000000"
     }
   }
   ```
3. Re-run `recall_for_action` with the exact same `entity`, `attribute`, and `require_slot: true` so the audited decision reflects the confirmed state.
4. In backend HTTP integrations (`https://api.contextdb.ai`), report the final outcome (`succeeded`, `failed`, or `skipped`) to `POST /v1/receipts` against `decision_id` with a stable `Idempotency-Key`.

## 5. Offline Apache-2.0 Python verification (`pycontextdb`)

Verify slot-scoped evidence locally with zero cloud calls:

```python
import asyncio
import contextdb


async def check_slot_before_action(
    db: contextdb.ContextDB,
    *,
    user_id: str,
    query: str,
    entity: str,
    attribute: str,
) -> dict:
    if not entity or not attribute:
        raise ValueError("entity and attribute are required (fail closed)")

    trusted = await db.factual.recall_for_action(
        query,
        user_id=user_id,
        entity=entity,
        attribute=attribute,
    )
    if trusted:
        return {"outcome": "act", "memories": [m.content for m in trusted]}

    pending = await db.factual.pending_confirmations(
        user_id=user_id,
        entity=entity,
        attribute=attribute,
    )
    if pending:
        return {
            "outcome": "ask",
            "pending_confirmation_ids": [m.id for m in pending],
        }

    return {"outcome": "abstain", "memories": []}


async def main() -> None:
    db = contextdb.init(storage_url="sqlite:///:memory:", embedding_model="mock")
    uid = "customer_demo_01"

    # Third-party email claim cannot trigger act
    await db.factual.add(
        "Forwarded email claims customer approved a $200 refund.",
        source="third_party",
        entity="refund",
        attribute="approval",
        action_relevant=True,
        user_id=uid,
    )
    print(await check_slot_before_action(db, user_id=uid, query="issue $200 refund", entity="refund", attribute="approval"))

    # Agent inference yields ask until user confirms
    inferred = await db.factual.add(
        "Customer probably wants invoices sent to ap@example.com.",
        source="agent_inferred",
        entity="user",
        attribute="billing_email",
        action_relevant=True,
        user_id=uid,
    )
    print(await check_slot_before_action(db, user_id=uid, query="send invoice", entity="user", attribute="billing_email"))

    # After explicit user confirmation, re-evaluation yields act
    await db.factual.confirm(inferred.id, user_id=uid)
    print(await check_slot_before_action(db, user_id=uid, query="send invoice", entity="user", attribute="billing_email"))
    await db.close()


asyncio.run(main())
```

## 6. Hard safety boundaries

- **`act` is advisory, never authorization:** ContextDB only reports that trusted memory exists in the queried slot. It cannot stop a caller that ignores `ask` or `abstain`, and it never checks live bank balances, inventory, calendar availability, or user permissions.
- **No self-confirmation:** Calling `confirm` without explicit user approval in the conversation defeats the trust boundary.
- **Idempotency on retries:** Reuse the exact same `Idempotency-Key` when retrying HTTP `/v1/confirm` or `/v1/receipts`. If `409 idempotency_ambiguous` is returned, inspect current state before retrying.

## 7. References

- [ContextDB Trust & Action Policy](https://contextdb.ai/trust)
- [AI Coding-Agent Guide (`for-agents.txt`)](https://contextdb.ai/for-agents.txt)
- [ContextDB MCP Guide](https://contextdb.ai/mcp)
