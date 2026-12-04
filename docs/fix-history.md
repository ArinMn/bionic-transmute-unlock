# Fix history

How this repo got here — what was found, what changed, and why it looks the way it does.

## 2026-11-08 — the original post

Arin found the Transmute dialog missing from Bionic 1.2.0 build 2: not in the session, not in the chat box, not under the agent's settings. Only "Custom instructions for Auto Review" was shown, and it could not hold the rules, baselines, and instructions an agent should follow all the time.

He wrote the strict execution policy — 10 mandatory rules, a 9-step execution procedure, and the EXECUTED / SUCCESS / VERIFIED / FAILED / NOT EXECUTED / UNVERIFIED reporting statuses — to paste into the Auto Review box as a stopgap.

He then traced Transmute in the renderer code: Webpack module 0x89c5, exported through property 0x4572, called by `transmuteChatEntryWorkingDirectory` while cloning chat-entry history. He documented the two-stage remap, what gets rewritten, the five weaknesses, and the three stages where a failure could occur.

He found the gate — `bionic.showInternalUI` and `bionic.devTranscriptView.devModeEnabled`, both required — and published the targeted renderer patch that removes only the Transmute gate, with a count check and a backup. He verified it live: the button appeared, the dialog opened, Advanced → Base system prompt was reachable, and the original prompt plus the execution policy worked together.

The repo was created the same day with the post as the README and a near-duplicate file called "rules Box".

## 2026-12-04 — the professional rewrite

The repo was rebuilt to the pre-flight template standard:

- New title and benefit-first slogan, a badge row, and a Works with table that says honestly where Transmute works (Bionic 1.2.0 build 2, tested) and where it does not (LM Studio, never completed).
- The findings reorganized into a proper page with the remap algorithm as a Mermaid flowchart and the rewrite table.
- The unlock written as a full procedure with restore steps and a failure table.
- The rules given their own copy-paste file at `rules/strict-execution-policy.md`, so the policy is easy to copy without pulling in the rest of the repo. The poorly-named duplicate "rules Box" file was retired.
- Eight docs pages, Discussions with a starter post in every category, a Wiki Home, a Projects board for follow-ups, issue templates, Dependabot, branch protection on main, CodeQL and AI Scan, a social preview, and the Apache 2.0 license.
- Nothing in the original post was removed — it was rewritten and reorganized. Every fact, number, and screenshot was preserved.

## Open items

- Verify the unlock on newer Bionic versions — the gate string may have moved.
- Answer whether the two internal settings can be enabled on an installed build, or whether they are restricted to an internal developer build.
- Identify which of the three stages is responsible when a Transmute clone fails.

---

← [Back to the README](../README.md)
