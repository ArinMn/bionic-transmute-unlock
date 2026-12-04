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
| LM Studio Transmute | ❌ Never completed — this unlock does not apply there |
| Newer Bionic versions | Untested — the gate may have moved; verify before patching |
| Whether the two internal settings can be enabled on an installed build | Open — the unlock removes the gate instead of answering it |

## What "verified" means here

"✅ Yes" means Arin did it on the reference machine and saw the result. "Untested" means nobody has tried it on that version yet. "Open" means the question is still unanswered. Nothing in this repo is claimed for a version or an app that was not actually run.

---

← [Back to the README](../README.md)
