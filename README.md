# 🔓 Unlock Transmute in Bionic

**Bionic hides its Transmute button behind two internal settings, so all you get is a Custom Instructions box for Auto Review — no way to set the Base System Prompt or give your agent rules it follows all the time. This repo finds the hidden Transmute handler, explains exactly how it works, and shows how to unlock it — so you can set the Base System Prompt, add a strict execution policy, and make your agent run real tools instead of simulating them.**

[![Bionic 1.2.0](https://img.shields.io/badge/Bionic-1.2.0_build_2-blue?style=flat-square)]()
[![Bionic 1.2.4](https://img.shields.io/badge/Bionic-1.2.4_build_8-blue?style=flat-square)]()
[![Bionic 1.2.5](https://img.shields.io/badge/Bionic-1.2.5_build_3_latest-brightgreen?style=flat-square)]()
[![Windows](https://img.shields.io/badge/Windows-11-0078D6?style=flat-square)]()
[![Transmute](https://img.shields.io/badge/Transmute-Unlocked-brightgreen?style=flat-square)]()
[![Patch](https://img.shields.io/badge/Patch-Targeted_renderer_only-orange?style=flat-square)]()
[![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)](LICENSE)

> **Latest tested version: Bionic 1.2.5 build 3 — verified 2026-12-05, Transmute button back.** The unlock is also verified on Bionic 1.2.4 build 8 and Bionic 1.2.0 build 2. Each version uses a different gate string — see [docs/unlock.md](docs/unlock.md) for the version that matches your Bionic.

---

> **Note — Bionic 1.2.5 (build 3): Command Auto Review**
>
> Bionic 1.2.5 (build 3) adds a built-in **Command Auto Review** section under the agent settings, with a **Custom instructions for Auto Review** field. This is a different slot from the Transmute Base system prompt: Auto Review instructions apply when Bionic automatically reviews shell commands, while the Base system prompt (set via Transmute) applies to the agent generally. Putting the strict execution policy in Auto Review is a good use of the new built-in feature, but it does not replace the Transmute setup — the two settings serve different purposes.

## Works with

This is about **Bionic only**. Transmute is Bionic's own feature for cloning a chat session into a new working directory, and the button that opens it is gated behind internal settings. The findings here come from Bionic 1.2.0 build 2, Bionic 1.2.4 build 8, and Bionic 1.2.5 build 3.

| App | Status |
|---|---|
| **Bionic 1.2.5 build 3** | ✅ Tested — **latest** — Transmute unlocked and working (verified 2026-12-05) |
| **Bionic 1.2.4 build 8** | ✅ Tested — Transmute unlocked and working (verified 2026-12-04) |
| **Bionic 1.2.0 build 2** | ✅ Tested — Transmute unlocked and working |
| **LM Studio** | ❌ LM Studio doesn't have Transmute — this is a Bionic-only feature |

Bionic is the only app this applies to. LM Studio doesn't have Transmute — this is a Bionic-only feature — and nothing in this repo makes it work there.

## What it does

Transmute is the dialog box that lets you move a chat session into a new working directory — Bionic clones the chat history, rewrites the paths, and starts a new session from the clone. Its button should sit at the bottom of your chat box session. In Bionic 1.2.0 build 2 it is missing: not in the session, not in the chat box, not under your agent's settings. All you get is **Custom instructions for Auto Review** — a single box that cannot hold the rules, baselines, and instructions your agent should follow all the time.

<img width="1002" height="430" alt="Only Custom instructions for Auto Review is shown — no Transmute, no Base System Prompt" src="https://github.com/user-attachments/assets/f0d26b59-bb66-4fea-b22f-1f5e1c5a14cf" />

This repo gives you three things:

1. **The findings** — exactly where Transmute lives in Bionic, how it clones and remaps a session, and why the button is hidden.
2. **The unlock** — a targeted renderer patch that removes only the Transmute gate, with a backup and a count check, so nothing else changes.
3. **The rules** — a strict execution policy to paste into the Base System Prompt once Transmute is open, so your agent runs real tools and verifies real results instead of simulating them.

> **One thing to know:** this unlocks Transmute only. It does not turn on every internal developer feature — the patch removes one gate, and one gate only.

**Find it, unlock it, set your rules.**

---

## How Transmute works

When you click Transmute, Bionic does not just copy your chat. It clones the whole chat-entry history into a new working directory, rewrites every path inside it, and starts a new session from the cloned head entry.

![Unlock Transmute in Bionic – 5 Steps](https://raw.githubusercontent.com/ArinMn/bionic-transmute-unlock/main/docs/images/how-it-works.svg)

1. **You** — click Transmute.
2. **Clone** — chat history via `transmuteChatEntryWorkingDirectory`.
3. **Remap paths** — Webpack module 0x89c5.
4. **Write** — cloned entries into the chat source.
5. **New session** — from the cloned head entry.

The remap step is the heart of it. The helper is **Webpack module 0x89c5**, exported through property **0x4572**, and it is called by `transmuteChatEntryWorkingDirectory` while cloning the chat-entry history. Full detail: [docs/findings.md](docs/findings.md).

---

## The remap algorithm

The helper works in two distinct stages. It is literal string replacement, not a path-aware parser or regular expression.

![Unlock Transmute in Bionic – 5 Steps](https://raw.githubusercontent.com/ArinMn/bionic-transmute-unlock/main/docs/images/remap-algorithm.svg)

1. **Old → new** — working directory mapping.
2. **Stage A: Build** — path mappings (resolved, no trailing slash, forward slash, backslash, Windows drive to POSIX).
3. **Sort mappings** — longest source path first.
4. **Stage B: Apply** — replacements via `split(from).join(to)` for each mapping.
5. **Warning** — no path-boundary check, case-sensitive, no semantic validation; unsupported entry types can abort.

Stage A builds a mapping for every representation of the path: the original resolved through `path.resolve()`, the same path with trailing slashes removed, the forward-slash form, the backslash form, and Windows drive paths converted to POSIX style, such as `C:\Folder` to `/c/Folder`. Mappings are sorted by descending source-path length — longer paths are replaced before shorter ones, so overlapping paths do not get partially replaced by the wrong entry.

Stage B applies them with a plain function:

```javascript
function replacePaths(value, mappings) {
    let result = value;
    for (const mapping of mappings) {
        result = result.split(mapping.from).join(mapping.to);
    }
    return result;
}
```

### What gets rewritten — and what does not

| Content | Rewritten |
|---|---|
| Message text parts | Yes |
| Raw message content | Yes, recursively |
| Tool names and parameters | Selected fields |
| Tool parameter objects | Recursively, including strings |
| Tool results | Selected text and image filename fields |
| File attachments | File names |
| Path references | Path field |
| File-change entries | File paths and change descriptions |
| Elicitation requests | Titles, descriptions, questions, choices and related text |
| Slash command display | Supported display content |
| File-change preview content | Supported preview fields |
| State changes and redirect entries | **Not rewritten** |

It handles nested structures — message parts, tool results, file-change previews, localized messages — but it does **not** recursively rewrite every string in every chat entry. It uses explicit entry-type and message-part handlers, and unsupported types can throw an error.

### Five weaknesses, established by the code

These are real implementation limitations, not hypothetical guesses:

1. **Literal replacement has no path-boundary checking.** A source path can match as a substring inside a longer, unrelated path or ordinary text.
2. **Case sensitivity.** JavaScript `split()` is case-sensitive, but Windows paths can differ in capitalization while referring to the same location.
3. **No semantic path validation.** It replaces matching text regardless of whether that text represents an actual filesystem path.
4. **Replacement is representation-dependent.** The helper generates several slash variants, but it does not establish every possible path representation.
5. **Unsupported entry types can abort the operation.** Several switches throw errors for unhandled message or entry types.

### What this establishes about the workflow

The backend creates a cloned chat history, transforms supported content, and writes the cloned entries into the chat source. The new session is then created using the cloned head entry and remapped references. A failure during deep replacement could occur in at least three distinct stages: while transforming an entry, while writing the cloned history, or while creating the new session from the cloned history. Which stage, if any, is responsible for a given failure has not yet been identified.

---

## Why the button is hidden

Transmute's button is gated by **two internal settings**, and both must be true:

1. `bionic.showInternalUI`
2. `bionic.devTranscriptView.devModeEnabled`

The remaining question is whether an installed Bionic build allows those settings to be enabled, or whether they are restricted to an internal developer build. That is still open — see [docs/troubleshooting.md](docs/troubleshooting.md). The unlock below does not answer it by turning on the settings; it removes only the gate in the renderer, so Transmute appears without exposing every internal developer feature.

Bionic also has a built-in **prompt-profile system**, not just a plain system-prompt field. The renderer contains these profiles, each carrying its own `baseSystemPrompt` and module configurations:

- Blank
- Coder v0
- Bionic Coder
- Bionic Researcher
- Bionic Omni
- Bionic Omni Headless
- Chat with Search

That matters because a prompt profile can combine instructions with the tools and modules available to the agent — which is exactly what the Base System Prompt inside Transmute's dialog lets you control.

---

## Unlock Transmute

A targeted renderer patch. It removes only the Transmute gate — it does not enable every internal developer setting. The script checks that the gate appears exactly once, backs up the file before touching it, and changes nothing if the count is wrong.

> **Check your Bionic version first.** The patch below is for **Bionic 1.2.0 build 2**. On **Bionic 1.2.4 build 8** the gate moved to `St.lJ` — the 1.2.0 gate string returns count 0 there. For 1.2.4 build 8, use the procedure in [docs/unlock.md](docs/unlock.md).

<img width="939" height="353" alt="Bionic 1.2.0 build 2 — the version this was verified on" src="https://github.com/user-attachments/assets/c7ad0b33-a87f-49e0-b1fe-4a774bc84942" />

**1. Completely exit Bionic.**

**2. Open PowerShell as Administrator.**

**3. Run this patch:**

```powershell
$Js = "$env:LOCALAPPDATA\Programs\Bionic\resources\app\.webpack-bionic\renderer\main_window.js"

$Old = 'return!1===(0,f.useBionicInternalDevModeEnabled)()?null:(0,r.jsx)(le,{sessionId:e})'
$New = 'return(0,r.jsx)(le,{sessionId:e})'

$Content = [IO.File]::ReadAllText($Js)
$Count = ([regex]::Matches($Content, [regex]::Escape($Old))).Count

if ($Count -ne 1) {
    throw "Expected exactly one Transmute gate; found $Count. No changes made."
}

$Backup = "$Js.backup-transmute"
Copy-Item $Js $Backup -Force

$Content = $Content.Replace($Old, $New)
[IO.File]::WriteAllText($Js, $Content, [Text.UTF8Encoding]::new($false))

Write-Host "Transmute unlocked. Backup: $Backup" -ForegroundColor Green
```

What the script does, step by step: it reads `main_window.js`, counts how many times the exact gate string appears, and throws — changing nothing — unless the count is exactly 1. It then copies the file to `main_window.js.backup-transmute` and writes the patched version back with UTF-8, no BOM.

**4. Restart Bionic and open a session.**

The Transmute button should now appear at the bottom of your chat box session. Its dialog contains **Advanced → Base system prompt**, where you can enter your rules.

<img width="1099" height="278" alt="Transmute unlocked — the button appears in the session" src="https://github.com/user-attachments/assets/0e67f522-e1c8-4d77-8a53-49fa6ea67283" />

**If it fails, restore the backup rather than making further edits.** Copy `main_window.js.backup-transmute` back over `main_window.js`. Full unlock, restore, and failure detail: [docs/unlock.md](docs/unlock.md).

---

## After the unlock — set your rules

Once Transmute is open, its dialog gives you **Advanced → Base system prompt**. That is where the rules go. There are two prompts to keep, and they serve different purposes — do not remove the original.

### Keep both Base System Prompts

- **Original prompt:** defines Bionic's agent identity, coding behavior, Git safety, collaboration, and communication.
- **Your new prompt:** enforces real tool execution, prevents fabricated results, and requires verification.

Removing the original would discard useful instructions that your execution policy does not replace. The recommended arrangement:

1. Keep the entire original Base System Prompt.
2. Append the **STRICT EXECUTION POLICY — NO SIMULATIONS** immediately after it.
3. Add this short precedence rule at the beginning of the execution policy:

> These execution requirements apply to all practical tasks, including coding, automation, research, file operations, and connected-app workflows. They supplement the existing agent, coding, Git, and communication instructions. They do not override explicit user instructions or task-specific safety requirements.

One refinement: apply the EXECUTED / SUCCESS / VERIFIED statuses to practical operations, not ordinary conversation or informational answers.

**Original prompt + execution policy.** You get Bionic's existing capabilities and behavior while adding the execution discipline you want.

### The strict execution policy

The full policy is a separate file so it is easy to copy: [rules/strict-execution-policy.md](rules/strict-execution-policy.md). In short, it is an execution-first policy for the agent:

- **Never simulate tool execution.** Never invent API responses, listing IDs, URLs, database records, file contents, or execution results. Never create mock responses to make a task appear successful.
- **Never claim a tool was executed** unless the execution engine confirms it was actually called, and never claim an operation succeeded without inspecting its actual response.
- **Use registered tools and their actual parameter schemas.** Never invent tool names or arguments. If a required tool is unavailable, report that. If a tool call fails, report the actual error.
- **Use real returned data** for subsequent operations, and verify important changes against the original system or data source.
- **Report with exact statuses:** EXECUTED, SUCCESS, VERIFIED, FAILED, NOT EXECUTED, UNVERIFIED — never confuse them. If a task cannot be executed, explain the precise limitation and provide the actual next step.

Full text, with the 10 mandatory rules, the 9-step execution procedure, and the reporting requirements: [rules/strict-execution-policy.md](rules/strict-execution-policy.md) and [docs/rules.md](docs/rules.md).

<img width="1359" height="1333" alt="Transmute dialog — Advanced, Base system prompt" src="https://github.com/user-attachments/assets/53f640fd-f7dc-45b3-bba9-85f4c461e9f1" />
<img width="1340" height="1342" alt="Base system prompt with the execution policy appended" src="https://github.com/user-attachments/assets/a15d179e-47a6-45dd-b9e0-7c3c1e46c0be" />

## 📋 After you unlock it, do this

Transmute is not an MCP tool — there is no tool call to invoke. The "ask" is what you do once the button is open:

1. Click the Transmute button (now at the bottom of your chat box session).
2. In the dialog, open **Advanced → Base system prompt**.
3. Keep the entire original Base System Prompt, then append the **STRICT EXECUTION POLICY — NO SIMULATIONS** from [rules/strict-execution-policy.md](rules/strict-execution-policy.md) immediately after it.
4. Start a new session and give the agent a real task. Copy-paste this message to the agent:

```text
Find every Python file under <folder> that imports the json module. Open each one and tell me which ones actually call json.load. Use your registered tools for every step — do not simulate any tool call. Report each step with its exact status (EXECUTED / SUCCESS / VERIFIED). If a tool is unavailable or a call fails, report the actual error instead of inventing a result.
```

Replace `<folder>` with a real folder on your machine. The agent should call real tools and report real results, not simulate them. That is the execution policy working.

---
---

## Verified results

Live result on the reference machines — Bionic 1.2.0 build 2, Windows 11, 2026-11-08, Bionic 1.2.4 build 8, Windows 11, 2026-12-04 (Transmute button back after the re-applied patch), and Bionic 1.2.5 build 3, Windows 11, 2026-12-05 (Transmute button back via the 1.2.5 procedure in docs/unlock.md).

| Check | Result |
|---|---|
| Transmute button appears after the patch | ✅ Yes — at the bottom of the chat box session |
| Dialog opens | ✅ Yes — Advanced → Base system prompt is reachable |
| Original Base System Prompt kept | ✅ Yes — execution policy appended after it |
| Agent follows the execution policy | ✅ Yes — real tool calls, real results, exact statuses |
| Transmute button back on Bionic 1.2.4 build 8 | ✅ Yes — gate re-found (`St.lJ`), patch re-applied with count 1, verified 2026-12-04 |
| Transmute button back on Bionic 1.2.5 build 3 | ✅ Yes — via the 1.2.5 procedure in docs/unlock.md, verified 2026-12-05 |
| LM Studio Transmute | ❌ LM Studio doesn't have Transmute — this is a Bionic-only feature |

More detail: [docs/verified-results.md](docs/verified-results.md).

---

## Docs

| Page | What's in it |
|---|---|
| [🔓 Unlock](docs/unlock.md) | Full unlock procedure, the patch step by step, restore, what to do when the count is wrong |
| [🔍 Findings](docs/findings.md) | The Transmute implementation: module 0x89c5, the two-stage remap, what gets rewritten, the five weaknesses |
| [📜 Rules](docs/rules.md) | The strict execution policy explained, plus the copy-paste file |
| [🖼️ Example](docs/example.md) | What you see after the unlock — the button, the dialog, the Base System Prompt |
| [✅ Verified results](docs/verified-results.md) | What was actually tested on Bionic 1.2.0 build 2, 1.2.4 build 8, and 1.2.5 build 3, and what was not |
| [🛠️ Troubleshooting](docs/troubleshooting.md) | Every common failure and its exact fix |
| [🕘 Fix history](docs/fix-history.md) | How this repo got here — what was found, what changed, why it looks the way it does |
| [🚀 Posting](docs/posting.md) | Repo layout and pre-push checklist |

---

*Built 2026-11-08 from a Bionic 1.2.0 build 2 workstation, after finding the Transmute button missing everywhere it should have been. Updated 2026-12-04: the unlock is now also verified on Bionic 1.2.4 build 8. Updated 2026-12-05: the unlock is now also verified on Bionic 1.2.5 build 3. Find it, unlock it, set your rules.*

*Arin is still experimenting with the Developer / Administrative options — be careful, and post your new findings in the comments.*
