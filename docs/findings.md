# Findings — how Transmute works inside Bionic

Everything in this page was established by reading Bionic 1.2.0 build 2's renderer code, not by guessing. It explains what Transmute does, how it rewrites a session, and where its weaknesses are.

## The handler

Transmute's path-remapping helper is **Webpack module 0x89c5**, exported through property **0x4572**. It is called by `transmuteChatEntryWorkingDirectory` while cloning the chat-entry history.

Its job: take a chat session that lived in one working directory and make it live in another, by rewriting every path inside it.

## Two stages

### Stage A — build path replacement mappings

The helper builds mappings from the old working directory to the new one, in several representations of the same path:

- Original paths resolved through `path.resolve()`.
- Paths with trailing slashes removed.
- Forward-slash representations.
- Backslash representations.
- Windows drive paths converted to POSIX-style paths, such as `C:\Folder` to `/c/Folder`.

It sorts the mappings by **descending source-path length**. This matters: longer paths are replaced before shorter paths, which reduces incorrect partial replacements when paths overlap.

### Stage B — apply replacements

The actual replacement function is literal string replacement — `split` and `join` — not a path-aware parser or regular expression:

```javascript
function replacePaths(value, mappings) {
    let result = value;
    for (const mapping of mappings) {
        result = result.split(mapping.from).join(mapping.to);
    }
    return result;
}
```

## Exactly what gets rewritten

The helper does considerably more than replace paths in ordinary chat messages.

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

It also handles nested structures such as message parts, tool results, file-change previews, and localized messages. Important distinction: it does **not** recursively rewrite every string in every chat entry. It uses explicit entry-type and message-part handlers. Unsupported types can throw an error.

## Five weaknesses, established by the code

These are real implementation limitations, not hypothetical guesses:

1. **Literal replacement has no path-boundary checking.** A source path can match as a substring inside a longer, unrelated path or ordinary text.
2. **Case sensitivity.** JavaScript `split()` is case-sensitive. Windows paths can differ in capitalization while referring to the same location.
3. **No semantic path validation.** It replaces matching text regardless of whether that text represents an actual filesystem path.
4. **Replacement is representation-dependent.** The helper generates several slash variants, but it does not establish every possible path representation.
5. **Unsupported entry types can abort the operation.** Several switches throw errors for unhandled message or entry types.

## What this establishes about the Transmute workflow

The backend creates a cloned chat history, transforms supported content, and writes the cloned entries into the chat source. The new session is then created using the cloned head entry and remapped references.

That means a failure during deep replacement could occur in at least three distinct stages:

- While transforming an entry.
- While writing the cloned history.
- While creating the new session from the cloned history.

Which stage, if any, is responsible for a given failure has not yet been identified.

## Bionic 1.2.4 build 8 — the gate moved

Bionic 1.2.4 build 8 renamed the internal dev-mode hook. The Transmute feature and both gate settings are still present, but the old gate string is gone:

| Marker in `main_window.js` | Count in 1.2.4 build 8 |
|---|---|
| `Transmute` | 5 |
| `showInternalUI` | 5 |
| `InternalDevMode` | 0 |
| `devTranscriptView` | 27 |

The old hook `useBionicInternalDevModeEnabled` returns count 0 on 1.2.4 — the 1.2.0 procedure does not work there. The new gate is in component `ba`:

```javascript
return!1===(0,St.lJ)()?null:(0,e.jsx)(ya,{sessionId:t})
```

When `St.lJ()` is false, `ba` returns `null` and the button never renders. When it is true, `ba` renders `ya`, the Transmute button. Same conditional-null structure as 1.2.0 — only the function and component names changed.

The gate is now built from renamed hooks:

- `Ke()` reads `bionic.showInternalUI`.
- `$e()` is `a.$I() && Ke()`.
- `Xe()` is `$e() && Je()`, where `Je()` reads `bionic.devTranscriptView.devModeEnabled`.
- The combined `devModeEnabled` is `a.$I() && showInternalUI===true && devModeEnabled===true`.

`showInternalUI` is defined as a boolean with default `true`, and the default value is `true`. The new element in 1.2.4 is the `a.$I()` condition, which is part of the gate alongside the two settings. The unlock for 1.2.4 replaces the `ba` gate with a direct render — see [unlock.md](unlock.md). The remap helper (Webpack module 0x89c5) and the two-stage rewrite described above are unchanged.

## Why the button is hidden

Transmute's button is gated by two internal settings, and both must be true:

1. `bionic.showInternalUI`
2. `bionic.devTranscriptView.devModeEnabled`

Whether an installed Bionic build allows those settings to be enabled, or whether they are restricted to an internal developer build, is still open. The unlock in [unlock.md](unlock.md) does not answer it by turning on the settings — it removes only the gate in the renderer.

## Prompt profiles

Bionic has a built-in prompt-profile system, not just a plain system-prompt field. The renderer contains these profiles, each carrying its own `baseSystemPrompt` and module configurations:

- Blank
- Coder v0
- Bionic Coder
- Bionic Researcher
- Bionic Omni
- Bionic Omni Headless
- Chat with Search

That is relevant because a prompt profile can combine instructions with the tools and modules available to the agent — which is exactly what the Base System Prompt inside Transmute's dialog lets you control. See [rules.md](rules.md).

---

← [Back to the README](../README.md)
