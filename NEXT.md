# NEXT — Etsy Store

> **Generated 2026-08-12 by `mpgink-program-manager/scripts/write-work-orders.mjs`.**
> This is a **work order**, not a source of truth. It is derived from the PM
> dashboard's queue (`src/attentionData.js`) plus facts computed from this repo's
> own git history. **Editing it by hand achieves nothing** — the next generation
> overwrites it. To close an item, fix the thing, then update the dashboard and
> regenerate. Thirteen repos each keeping their own copy of the queue would be
> thirteen forks waiting to drift, which is the failure this format exists to avoid.

1 open item for this repo.

---

## 1. Records are 72 days and 9 commits behind the code

**Owner:** mattymattemodgepodge-etsy-optimization session  
**Source:** computed from this repo

The newest record in this repo is `State/etsy-state.md` (2026-05-31). 9 commits have landed since. A session that reads these records cold — which is how every session is supposed to start — will be told a version of this repo that stopped being true 72 days ago.

**How to approach it.** Do NOT hand-write a day-by-day catch-up. The honest-catch-up rule (kit-wrap-protocol) is ONE reconciliation entry derived from git log, covering the whole gap, grouped by arc, honest about being a catch-up — because git log is already a better granular record than anything written from memory.

```bash
git log --oneline 2026-05-31..HEAD
```

---

## Before you close anything

An item is closed when the **thing** is fixed and the **record** says so, with
evidence. Both, or it comes back next sweep looking exactly like it did today.

1. Fix it. Run this repo's build check (`KIT_BUILD_CHECK_CMD` in
   `.claude/kit/kit.config.sh`) — it must exit clean.
2. Write the session log and regenerate the State/ snapshot (kit-wrap-protocol).
3. Tell the PM session, or edit `src/attentionData.js` in
   `mpgink-program-manager` directly: move the item to `resolved` **with a receipt**
   saying what proves it. "Absence of a record is absence of a record" — a session
   that finds no trace of an item must not infer it was done.

