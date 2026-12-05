# Unlock Transmute

How to unlock the Transmute button in Bionic 1.2.0 build 2, 1.2.4 build 8, and 1.2.5 (build 3), step by step, and how to undo it.

> This page is about **Bionic only**. LM Studio doesn't have Transmute — this is a Bionic-only feature — and this unlock does not apply there.

> **Version note:** the procedure below is for Bionic 1.2.0 build 2. It does **not** work on Bionic 1.2.4 build 8 — the gate moved. For 1.2.4 build 8, see [Bionic 1.2.4 build 8 — the gate moved](#bionic-124-build-8--the-gate-moved). For 1.2.5 (build 3), see [Bionic 1.2.5 (build 3) — the gate moved again](#bionic-125-build-3--the-gate-moved-again).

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

Yes, almost certainly. The patch edits a built file inside Bionic's install folder. When Bionic updates, it replaces that folder, and the gate comes back. Re-run the patch after an update — and check the count first, because the gate string may have changed in the new build. That is the open item tracked in the Projects board: verify the unlock on newer Bionic versions. **Bionic 1.2.4 build 8 is now verified** — see the section below. **Bionic 1.2.5 (build 3) is now documented** — see the section below. Versions newer than 1.2.5 (build 3) still need verification.

## Bionic 1.2.4 build 8 — the gate moved

> **The 1.2.0 procedure above does NOT work on Bionic 1.2.4 build 8.** The update replaced `main_window.js` and wiped the 1.2.0 unlock — the Transmute button and dialog were both gone. The old gate string `useBionicInternalDevModeEnabled` returns count 0 on 1.2.4. Do not force it. Use the 1.2.4 gate below instead.

### What changed

Bionic 1.2.4 build 8 renamed the internal dev-mode hook. The Transmute feature and both gate settings are still present — marker counts in 1.2.4 build 8 `main_window.js`: Transmute 5, `showInternalUI` 5, `InternalDevMode` 0, `devTranscriptView` 27. The gate functions are now `Ke()` (reads `showInternalUI`), `$e()` (`a.$I() && Ke()`), and `Xe()` (`$e() && Je()`, where `Je()` reads `devModeEnabled`). The combined `devModeEnabled` is `a.$I() && showInternalUI===true && devModeEnabled===true`. `showInternalUI` is defined as a boolean with default `true`.

### The new gate

The gate is in component `ba`:

```javascript
return!1===(0,St.lJ)()?null:(0,e.jsx)(ya,{sessionId:t})
```

When `St.lJ()` is false, `ba` returns `null` and the button never renders. When it is true, `ba` renders `ya`, the Transmute button. Same conditional-null structure as 1.2.0 — only the function and component names changed (`St.lJ` / `ya` instead of `useBionicInternalDevModeEnabled` / `le`).

### The patch for 1.2.4 build 8

Completely exit Bionic first — close the window and make sure no Bionic process is still running. Then run this command. It verifies the gate appears exactly once, backs up the file, and replaces the gate with a direct render. It refuses to change anything unless the count is exactly 1:

```powershell
python -c "import os, shutil; p=os.path.expandvars('%LOCALAPPDATA%/Programs/Bionic/resources/app/.webpack-bionic/renderer/main_window.js'); t=open(p, encoding='utf-8', errors='ignore').read(); old='return!1===(0,St.lJ)()?null:(0,e.jsx)(ya,{sessionId:t})'; new='return(0,e.jsx)(ya,{sessionId:t})'; c=t.count(old); print('count:', c); assert c==1, 'gate count is not 1, aborting'; shutil.copy(p, p+'.backup-transmute'); open(p, 'w', encoding='utf-8', newline='').write(t.replace(old, new)); print('Transmute unlocked for Bionic 1.2.4 build 8. Backup saved.')"
```

Expected output: `count: 1` followed by `Transmute unlocked for Bionic 1.2.4 build 8. Backup saved.` The backup is `main_window.js.backup-transmute` in the same folder. The file is written back as UTF-8 with no BOM, which is what the renderer expects.

Restart Bionic and open a session. The Transmute button should now appear at the bottom of your chat box session. **Verified 2026-12-04: the Transmute button is back in Bionic 1.2.4 build 8 after this patch.**

Restore works the same way as 1.2.0: copy `main_window.js.backup-transmute` back over `main_window.js` and restart Bionic.

## Bionic 1.2.5 (build 3) — the gate moved again

> **The 1.2.4 procedure above does NOT work on Bionic 1.2.5 (build 3).** The update replaced `main_window.js` and wiped the 1.2.4 unlock — the Transmute button was gone again. The old 1.2.4 gate string (`St.lJ` wrapping `ya`) returns count 0 on 1.2.5. Do not force it. Use the 1.2.5 gate below instead.

### What changed

Bionic 1.2.5 (build 3) renamed the wrapper and button components. The gate function `St.lJ` is unchanged. The Transmute feature and both gate settings are still present — marker counts in 1.2.5 build 3 `main_window.js`: Transmute 5, `showInternalUI` 5, `devTranscriptView` 29 (up from 27 in 1.2.4). The gate chain is the same as 1.2.4: `Ke()` reads `showInternalUI`, `Ze()` reads `devModeEnabled`, `$e()` is `a.$I() && Ke()`, `Xe()` is `$e() && Je()`. Module 53679 defines `$I` as `return!1` — it always returns `false`, hardcoded — so the gate is always false in the production build and no setting can enable it. That is why the patch is the only way.

### The new gate

The gate is in component `Aa`:

```javascript
return!1===(0,St.lJ)()?null:(0,e.jsx)(va,{sessionId:t})
```

When `St.lJ()` is false, `Aa` returns `null` and the button never renders. When it is true, `Aa` renders `va`, the Transmute button. Same conditional-null structure as 1.2.0 and 1.2.4 — only the component names changed (`Aa` / `va` instead of `ba` / `ya`).

### The patch for 1.2.5 (build 3)

Completely exit Bionic first — close the window and make sure no Bionic process is still running. Then run this command. It verifies the gate appears exactly once, backs up the file, and replaces the gate with a direct render. It refuses to change anything unless the count is exactly 1:

```powershell
python -c "import os, shutil; p=os.path.expandvars('%LOCALAPPDATA%/Programs/Bionic/resources/app/.webpack-bionic/renderer/main_window.js'); t=open(p, encoding='utf-8', errors='ignore').read(); old='return!1===(0,St.lJ)()?null:(0,e.jsx)(va,{sessionId:t})'; new='return(0,e.jsx)(va,{sessionId:t})'; c=t.count(old); print('count:', c); assert c==1, 'gate count is not 1, aborting'; shutil.copy(p, p+'.backup-transmute'); open(p, 'w', encoding='utf-8', newline='').write(t.replace(old, new)); print('Transmute unlocked for Bionic 1.2.5 build 3. Backup saved.')"
```

Expected output: `count: 1` followed by `Transmute unlocked for Bionic 1.2.5 build 3. Backup saved.` The backup is `main_window.js.backup-transmute` in the same folder. The file is written back as UTF-8 with no BOM, which is what the renderer expects.

Restart Bionic and open a session. The Transmute button should now appear at the bottom of your chat box session.

Restore works the same way as 1.2.0 and 1.2.4: copy `main_window.js.backup-transmute` back over `main_window.js` and restart Bionic.

### Gotcha: do not use the old replacement

If you use the old 1.2.0 replacement (`r.jsx` / `le`) on 1.2.5, Bionic will not start — it crashes on launch with `TypeError: (0, r.jsx) is not a function`, because `r.jsx` does not exist in 1.2.5. The JSX function is `e.jsx` and the button is `va`. If that happens, close Bionic, restore `main_window.js.backup-transmute` over `main_window.js`, and redo the patch with `e.jsx` / `va`.


---

← [Back to the README](../README.md)
