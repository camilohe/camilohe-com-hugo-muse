---
title: "Handling errors from external executables in Windows PowerShell 5.1"
date: 2026-12-28
description: "In Windows PowerShell 5.1, a failing .exe does not throw, even with $ErrorActionPreference = 'Stop'. Check $LASTEXITCODE right after the call, and watch what 2>&1 does to stderr."
tags: ["note", "powershell"]
draft: false
---

In Windows PowerShell 5.1, an external executable that fails does not raise a PowerShell error. `$ErrorActionPreference = 'Stop'` does not change that, so a `try`/`catch` around the call will not catch the failure. Check `$LASTEXITCODE` right after the call instead.

```powershell
& git.exe push
if ($LASTEXITCODE -ne 0) {
    throw "git push failed with exit code $LASTEXITCODE"
}
```

The one case where a `catch` does run is a command that writes to stderr while its stderr is redirected with `2>&1` and `$ErrorActionPreference` is `'Stop'`.

## What my 2024 tests showed

In August 2024 I ran the same failing command, `net share tmp33 /del`, four ways in Windows PowerShell. Each run deleted a share that did not exist, so `net.exe` wrote "This shared resource does not exist." to stderr.

| `$ErrorActionPreference` | `2>&1` | `catch` ran | `$LASTEXITCODE` | Captured in `$output` |
|---|---|---|---|---|
| `'Stop'` | yes | yes | `-1` | nothing |
| `'Stop'` | no | no | `2` | nothing |
| `'Continue'` | yes | no | `2` | the stderr text, mixed with `ErrorRecord` objects |
| `'Continue'` | no | no | `2` | nothing |

The first row is the one that caused the terminating error:

```powershell
$ErrorActionPreference = 'Stop'
try { $output = net share tmp33 /del 2>&1 } catch { Write-Warning "Exception: $_" }
"Exit code: $LASTEXITCODE"
```

It printed `WARNING: Exception: This shared resource does not exist.` and `Exit code: -1`. The same command without `2>&1` printed the error text to the console, skipped the `catch`, and left `$LASTEXITCODE` at `2`.

Two details in that table are easy to miss:

- With `'Stop'` and `2>&1`, the recorded exit code was `-1`, not the `2` that `net.exe` returned in the other three runs. The Microsoft docs checked for this note do not explain the `-1`, and the Windows PowerShell 5.1 cases were not rerun for this note. If you use that combination, do not trust the exit code you read inside the `catch`.
- In the third row, the captured output was not plain text. Redirecting stderr with `2>&1` turns each stderr line into an `ErrorRecord` object, and printing the captured array showed `System.Management.Automation.RemoteException` between the message lines.

## Checklist for scripts that call .exe files

- Save `$LASTEXITCODE` into your own variable on the line right after the call. Any later native command overwrites it.
- Treat a nonzero exit code as the failure signal. Some tools use nonzero codes for information, like `robocopy`, so check the tool's exit code list before you throw.
- Do not count on `try`/`catch` or `$ErrorActionPreference = 'Stop'` to catch a failing .exe in Windows PowerShell 5.1.
- Avoid `2>&1` on native commands in 5.1 unless you need stderr in the output. If you use it, expect `ErrorRecord` objects in the captured output.
- To keep only the text, filter the captured output:

```powershell
$all = & mytool.exe 2>&1
$text = $all | Where-Object { $_ -isnot [System.Management.Automation.ErrorRecord] }
$errors = $all | Where-Object { $_ -is [System.Management.Automation.ErrorRecord] }
```

- If the script must return the tool's exit code to its caller, end it with `exit $LASTEXITCODE`, using a value you saved earlier.

## Differences in PowerShell 7

PowerShell 7 changed this behavior in steps:

- PowerShell 7.1 stopped applying `$ErrorActionPreference` to stderr from native commands. `$?` is also no longer `$false` just because a native command wrote to stderr.
- PowerShell 7.2 stopped adding redirected native stderr, such as with `2>&1`, to the `$Error` variable.
- PowerShell 7.4 added `$PSNativeCommandUseErrorActionPreference`. It defaults to `$false`. When you set it to `$true`, a native command with a nonzero exit code raises an error according to `$ErrorActionPreference`.

For this note, a small test program was run on Linux with PowerShell 7.7.0. It writes one line to stdout, one line to stderr, and exits with a chosen code. With `$ErrorActionPreference = 'Stop'`, a run that exited with `2` did not throw, and `2>&1` captured the stderr line as an `ErrorRecord` without throwing. After setting `$PSNativeCommandUseErrorActionPreference = $true`, the same run threw `Program "probe.sh" ended with non-zero exit code: 2`, which a `try`/`catch` caught. The Windows PowerShell 5.1 cases were not rerun for this note. Those come from my 2024 notes and the Microsoft docs linked below.

If a script has to run on both Windows PowerShell 5.1 and PowerShell 7, checking `$LASTEXITCODE` works the same way in both.

Sources: [about_Automatic_Variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables?view=powershell-5.1), [about_Preference_Variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables?view=powershell-7.4), [Differences between Windows PowerShell 5.1 and PowerShell 7.x](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/differences-from-windows-powershell?view=powershell-7.4), [What's new in PowerShell 7.1](https://learn.microsoft.com/en-us/powershell/scripting/whats-new/what-s-new-in-powershell-71?view=powershell-7.4).
