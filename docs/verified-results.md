# Verified results

What was actually tested, on what, and what was not. Only the rows marked ✅ were confirmed live.

## The reference machine

- **App:** Bionic 1.2.0 build 2
- **OS:** Windows 11
- **Date:** 2026-11-08

## Results

| Check | Result |
|---|---|
| Transmute button appears after the patch | ✅ Yes — at the bottom of the chat box session |
| Dialog opens | ✅ Yes — Advanced → Base system prompt is reachable |
| Original Base System Prompt kept | ✅ Yes — execution policy appended after it |
| Agent follows the execution policy | ✅ Yes — real tool calls, real results, exact statuses |
| Patch count check works | ✅ Yes — the script throws and changes nothing unless the gate appears exactly once |
| Backup created | ✅ Yes — `main_window.js.backup-transmute` in the same folder |
| LM Studio Transmute | ❌ LM Studio doesn't have Transmute — this is a Bionic-only feature |
| Bionic 1.2.4 build 8 | ✅ Verified 2026-12-04 — the gate moved to `St.lJ`, the patch was re-applied with count 1, and the Transmute button is back |
| Bionic 1.2.5 build 3 | ✅ Verified 2026-12-05 — the Transmute button is back via the 1.2.5 procedure in docs/unlock.md |
| Whether the two internal settings can be enabled on an installed build | Open — the unlock removes the gate instead of answering it |

## Bionic 1.2.4 build 8

- **App:** Bionic 1.2.4 build 8 (stable)
- **OS:** Windows 11
- **Date:** 2026-12-04

| Check | Result |
|---|---|
| Transmute button gone after the update | ✅ Yes — the update from 1.2.0 build 2 replaced `main_window.js` and wiped the unlock |
| Old gate string `useBionicInternalDevModeEnabled` | ✅ Count 0 — the gate moved in 1.2.4 |
| New gate `St.lJ` / `ya` | ✅ Found — count 1, exactly once |
| Patch count check works | ✅ Yes — the command refuses to change anything unless the count is exactly 1 |
| Backup created | ✅ Yes — `main_window.js.backup-transmute` in the same folder |
| Transmute button appears after the patch | ✅ Yes — back in Bionic 1.2.4 build 8, confirmed live |

## Bionic 1.2.5 build 3

- **App:** Bionic 1.2.5 build 3 (stable)
- **OS:** Windows 11
- **Date:** 2026-12-05

> **Note — Bionic 1.2.5 (build 3): Command Auto Review**
>
> Bionic 1.2.5 (build 3) adds a built-in **Command Auto Review** section under the agent settings, with a **Custom instructions for Auto Review** field. This is a different slot from the Transmute Base system prompt: Auto Review instructions apply when Bionic automatically reviews shell commands, while the Base system prompt (set via Transmute) applies to the agent generally. Putting the strict execution policy in Auto Review is a good use of the new built-in feature, but it does not replace the Transmute setup — the two settings serve different purposes.

✅ **Transmute button is BACK** — unlocked via the 1.2.5 procedure in [docs/unlock.md](unlock.md), confirmed by Arin on 2026-12-05. The update had wiped the unlock again and the gate had moved; the 1.2.5 procedure in docs/unlock.md (added in PR #21) brought the button back.

## What "verified" means here

"✅ Yes" means Arin did it on the reference machine and saw the result. "Untested" means nobody has tried it on that version yet. "Open" means the question is still unanswered. Nothing in this repo is claimed for a version or an app that was not actually run.

---

← [Back to the README](../README.md)
