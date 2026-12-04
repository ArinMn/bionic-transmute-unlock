# Unlock Transmute

How to unlock the Transmute button in Bionic 1.2.0 build 2, step by step, and how to undo it.

> This page is about **Bionic only**. LM Studio Transmute was never completed, and this unlock does not apply there.

## What you are changing

One line in one file: `main_window.js` inside Bionic's renderer bundle. The patch removes only the gate that hides the Transmute button. It does **not** enable every internal developer setting, and it does not change Bionic's source code — the renderer bundle is a built file, and the patch edits that built file in place.

The file:

```text
%LOCALAPPDATA%\Programs\Bionic\resources\app\.webpack-bionic\renderer\main_window.js
```

The gate, as it appears in the built file:

```javascript
return!1===(0,f.useBionicInternalDevModeEnabled)()?null:(0,r.jsx)(le,{sessionId:e})
```

The replacement:

```javascript
return(0,r.jsx)(le,{sessionId:e})
```

That is the entire change: instead of returning `null` when internal dev mode is off, the component always renders.

## Before you start

- **Completely exit Bionic.** The file must not be in use. Close the window and make sure no Bionic process is still running.
- **Run PowerShell as Administrator.** The patch writes into Bionic's own application files under `%LOCALAPPDATA%\Programs\Bionic`, and normal user permissions may not be enough.
- **Know where the backup goes.** The script copies the original to `main_window.js.backup-transmute` in the same folder before it changes anything. If anything goes wrong, that backup is your way back.

## The patch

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

What each part does:

1. `$Js` points at the renderer bundle.
2. `$Old` and `$New` are the exact gate string and its replacement.
3. `$Count` counts how many times the gate string appears. The script throws and changes **nothing** unless the count is exactly 1. That is the safety check: if Bionic's build changed and the gate string is different, or appears twice, the script refuses to guess.
4. `$Backup` copies the original to `main_window.js.backup-transmute`.
5. The replace writes the patched file back as UTF-8 with no BOM, which is what the renderer expects.

## After the patch

1. Restart Bionic and open a session.
2. The Transmute button should now appear at the bottom of your chat box session.
3. Open it. Its dialog contains **Advanced → Base system prompt** — that is where the rules go. See [rules.md](rules.md) for what to paste there.

## Undo it (restore)

If the patch fails, or if a Bionic update breaks something, restore the backup instead of making further edits:

```powershell
$Js = "$env:LOCALAPPDATA\Programs\Bionic\resources\app\.webpack-bionic\renderer\main_window.js"
Copy-Item "$Js.backup-transmute" $Js -Force
```

Then restart Bionic. That puts the original file back, byte for byte.

## What can go wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| `Expected exactly one Transmute gate; found 0` | Bionic's build changed the gate string | Do not force it. Post the Bionic version and the error in the discussions — the gate needs to be re-found for that build |
| `Expected exactly one Transmute gate; found 2` (or more) | The gate string appears more than once | Do not patch. The script stopped on purpose — replacing all of them would change more than Transmute |
| File access denied | PowerShell was not run as Administrator, or Bionic is still running | Exit Bionic completely, reopen PowerShell as Administrator, run again |
| Button still missing after restart | Bionic was not fully exited before patching, or the wrong file was patched | Check the backup exists, check the patched file contains the new string, restart Bionic fully |
| Bionic will not start after the patch | The file was written with the wrong encoding or damaged | Restore the backup, restart Bionic, and report what happened |

More failures: [troubleshooting.md](troubleshooting.md).

## Will a Bionic update remove it?

Yes, almost certainly. The patch edits a built file inside Bionic's install folder. When Bionic updates, it replaces that folder, and the gate comes back. Re-run the patch after an update — and check the count first, because the gate string may have changed in the new build. That is the open item tracked in the Projects board: verify the unlock on newer Bionic versions.

---

← [Back to the README](../README.md)
