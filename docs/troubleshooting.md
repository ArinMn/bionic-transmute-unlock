# Troubleshooting

Every common failure and its exact fix.

## The patch

### `Expected exactly one Transmute gate; found 0`

The gate string is not in `main_window.js`. Bionic's build changed it. **Do not force it.** Nothing was changed — the script stopped before touching the file. Post the Bionic version and the error in the discussions so the gate can be re-found for that build.

### The 1.2.0 gate string returns count 0 on Bionic 1.2.4 build 8

That is expected — Bionic renamed the gate in 1.2.4. The old hook `useBionicInternalDevModeEnabled` is gone (count 0); the new gate is `St.lJ` in component `ba` (count 1). Do not force the old string. Use the 1.2.4 gate in [unlock.md](unlock.md), verify the count is exactly 1, and re-apply. If a future Bionic version returns count 0 for the 1.2.4 gate as well, the gate has moved again — post the version in the discussions so it can be re-found.

### `Expected exactly one Transmute gate; found 2` (or more)

The gate string appears more than once. The script stopped on purpose — replacing all of them would change more than Transmute. Do not patch by hand. Post the Bionic version in the discussions.

### File access denied

PowerShell was not run as Administrator, or Bionic is still running. Exit Bionic completely — close the window and check no Bionic process remains — reopen PowerShell as Administrator, and run the patch again.

### The button is still missing after a restart

- Bionic was not fully exited before patching, so the file was rewritten on the next launch. Exit Bionic completely and re-run the patch.
- Or the wrong file was patched. Check that `main_window.js.backup-transmute` exists in the same folder, and that the patched `main_window.js` contains the replacement string `return(0,r.jsx)(le,{sessionId:e})`.
- Or the Bionic version is not 1.2.0 build 2. Check the version in Bionic's settings — the gate string may differ in other builds.

### Bionic will not start after the patch

The file was written with the wrong encoding or damaged. Restore the backup and restart Bionic:

```powershell
$Js = "$env:LOCALAPPDATA\Programs\Bionic\resources\app\.webpack-bionic\renderer\main_window.js"
Copy-Item "$Js.backup-transmute" $Js -Force
```

Then report what happened in the discussions, with the Bionic version.

### The patch is gone after a Bionic update

Expected. An update replaces Bionic's install folder, and the gate comes back. Re-run the patch after the update — and check the count first, because the gate string may have changed in the new build.

### The Transmute button is gone after a Bionic update

Expected. An update replaces Bionic's install folder, which wipes the unlock — the button and the dialog both disappear. First check the Bionic version, then re-verify the gate for that version before patching again. The 1.2.0 gate string does not work on 1.2.4 build 8 (it returns count 0) because the gate was renamed to `St.lJ`. See the 1.2.4 section in [unlock.md](unlock.md) for the gate that applies to that build. Do not force the old gate string.

## The dialog

### The dialog opens but Advanced → Base system prompt is empty

The profile in use may be one without a base prompt, or the prompt did not load. Switch to a profile that carries one (for example Bionic Coder) and reopen the dialog. Do not paste the execution policy into an empty field and assume the original is gone — check the profile first.

### The agent ignores the execution policy

- Make sure the policy was appended **after** the original prompt, not replacing it.
- Make sure the precedence rule is at the start of the policy.
- Remember the statuses apply to practical operations, not ordinary conversation. An agent answering a question is not supposed to report EXECUTED.

### Transmute fails while cloning a session

A failure during deep replacement can happen at three stages: while transforming an entry, while writing the cloned history, or while creating the new session from the cloned history. Which stage is responsible has not been identified. The known causes are the five weaknesses in [findings.md](findings.md) — literal replacement with no path-boundary check, case sensitivity, no semantic validation, representation dependence, and unsupported entry types aborting the operation. Post the exact error and what the session contained in the discussions.

## The settings question

### Can I just enable `bionic.showInternalUI` and `bionic.devTranscriptView.devModeEnabled` instead?

That is still open. It is not known whether an installed Bionic build allows those settings to be enabled, or whether they are restricted to an internal developer build. The unlock in this repo removes only the renderer gate instead of answering that question. If you find a way to enable those settings on an installed build, post it in the discussions — it would be a cleaner fix than patching the renderer.

---

← [Back to the README](../README.md)
