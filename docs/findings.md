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
