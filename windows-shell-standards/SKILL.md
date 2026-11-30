---
name: windows-shell-standards
description: Operating rules for shell work on a Windows machine, where the same line means different things in Windows PowerShell 5.1, PowerShell 7, Git Bash and cmd. Covers identifying the shell that will actually execute, ASCII-only console output, explicit UTF-8 reads and writes, BOMs, CRLF and LF line endings, stray carriage returns in values, exit codes, stopping processes by PID, MAX_PATH, replacing files without losing the old copy, and .ps1, .bat, .cmd and .sh scripts and hooks. Use whenever running a shell command on Windows, or writing, editing or reviewing a script, hook, installer or one-liner that will run there, or doing anything that reads, writes, appends, pipes or prints text on Windows, even if the user doesn't mention encodings, code pages, line endings, paths or which shell is in use.
---

# Windows Shell Standards

Operating rules for commands and scripts on Windows. Each rule comes from a recorded failure or from vendor documentation. Most of those failures were silent (a wrong byte, a command that never ran, a neighbour's process killed), so a section ends with a **Verification** wherever the rule can be checked mechanically.

Rules for `.bat` / `.cmd` files live in [references/batch.md](references/batch.md). Read it before writing, editing or running one.

## Identify the shell first

Most rules branch on which shell parses the line. Decide before writing it.

- The tool decides, not the language tag on a code block. A Bash tool on Windows is Git Bash (MSYS): not PowerShell, not Linux. `powershell` is Windows PowerShell 5.1; only `pwsh` is PowerShell 7. A hook or scheduled task registered with `powershell -File` runs on 5.1 even when the interactive terminal is 7.
- When unsure, probe: `$PSVersionTable.PSVersion` (Major 5 or 7); `echo $MSYSTEM` (`MINGW64` in Git Bash); `echo %OS%` (prints `Windows_NT` only in cmd).
- A block the user will paste, or run from a desktop app's Run button, most likely lands in Windows PowerShell 5.1 whatever the fence says. Give one command per block and name the shell it is for.
- When writing PowerShell, prefer the form that is valid on both 5.1 and 7.
- Every nested shell re-parses quotes and escapes (cmd calling PowerShell, Git Bash calling cmd). Avoid nesting; when it is unavoidable, test the exact line through the outer shell.

| Task | Windows PowerShell 5.1 | PowerShell 7 | Git Bash |
|---|---|---|---|
| Run B only if A succeeded | `A; if ($?) { B }` | `A && B` | `A && B` |
| Multi-line text as an argument | write a file, pass its path | same | same |
| Read UTF-8 text | `Get-Content -Encoding UTF8 f` | same | `cat f` |
| Write UTF-8 without BOM | `[IO.File]::WriteAllText($abs, $s, [Text.UTF8Encoding]::new($false))` | same | `printf '%s\n' "$s" > f` |
| Call cmd.exe | `cmd /c "..."` | same | `cmd //c "..."` |
| Which executable will run | `(Get-Command x).Source` | same | `command -v x` |

- **Why**: `&&` is a parse error in 5.1, so the whole line is rejected and nothing runs. A PowerShell here-string (`@'...'@`) typed into Git Bash is not an error: it goes through as literal text, and a commit message arrived with `@` as its title. `cmd /c` typed into Git Bash has its `/c` rewritten as a path and opens an interactive cmd that hangs.
- **Verification**: every line written for the user names its shell; where the executing shell was in doubt, the probe output is in the session before the first command that depends on it.

## Console output is ASCII
- Everything written to stdout or stderr is ASCII: `Write-Host`, `echo`, `print`, help text, log lines, progress marks. Use `->`, `[ok]`, `[x]`, `...`. No arrows, check marks, emoji, em dashes or box-drawing characters.
- The rule covers child processes whose output is piped or captured, not only what the terminal shows.
- Data that is legitimately non-ASCII (accented names, foreign symbols) goes to a UTF-8 file and the console prints the path, or the value is filtered out of the console line.
- File content is not console output. Markdown, JSON and data files may hold any Unicode, written as the next section says.
- Python's own controls for this (`PYTHONIOENCODING`, `encoding="utf-8"`, `newline=""`) are covered in `python-standards`.
- **Why**: console streams use a legacy code page (commonly cp1252). One character outside it raises `UnicodeEncodeError` at the print and kills the run after the real work is done. Windows PowerShell 5.1 also encodes text piped to a native program as ASCII by default, so an accented letter arrives as `?`.
- **Verification**: `LC_ALL=C grep -n '[^[:print:][:space:]]' FILE` (Git Bash) or `Select-String -Path FILE -Pattern '[^\x00-\x7F]'` (PowerShell); no hit sits in a statement that prints.

## Text files: name the encoding every time
- Never rely on a default. In Windows PowerShell 5.1, `Get-Content` reads a BOM-less file as ANSI, `Set-Content` and `Add-Content` write ANSI, `Out-File`, `>` and `>>` write UTF-16LE, and `-Encoding UTF8` adds a BOM. PowerShell 7 defaults to UTF-8 without BOM. A profile can change these defaults, so what one terminal did proves nothing about the next.
- Read with `Get-Content -Encoding UTF8` (valid on both versions).
- Write and append with `[System.IO.File]::WriteAllText` / `AppendAllText` and `[System.Text.UTF8Encoding]::new($false)`; the bytes are then identical on 5.1 and 7. Pass these methods an absolute path (`Join-Path`): they resolve a relative one against the process directory, which is not always PowerShell's current location.
- Default to no BOM, since Unix-heritage tools and some loaders reject it. The exception is a `.ps1` with non-ASCII source (next section).
- Do not bulk-edit a file with non-ASCII content through `Get-Content | ... | Set-Content`. Use the file-edit tool, one occurrence at a time.
- Before appending, check the file ends with a newline (`tail -c1 FILE | od -An -c`). After appending, read the tail back.
- Text that crosses a channel which may re-encode or truncate it (a paste into a web terminal, a remote shell) travels as base64 ASCII in chunks, with a checksum compared on the far side before it is used.
- **Why**: accented log lines came back as `implementaci??n`. A UTF-8 file read with the 5.1 default and saved again was double-encoded. A variable appended to an env file with no newline before it fused with the previous line, and both values were dead.
- **Verification**: `Format-Hex FILE | Select-Object -First 1` or `head -c 3 FILE | od -An -tx1`: no `EF BB BF` and no `FF FE` at the start, and an accented letter shows as two bytes (`C3 A9` for e-acute).

## Script files
- `.ps1`: keep the source ASCII, comments included; then its encoding cannot matter. Build a character you need with `[char]0x00E9`. If a non-ASCII literal is unavoidable, save the file as UTF-8 with BOM, because 5.1 reads a BOM-less script as ANSI.
- `.bat` / `.cmd`: ASCII and CRLF. See [references/batch.md](references/batch.md).
- `.sh`: LF. Pin both in `.gitattributes` (`*.sh text eol=lf`, `*.bat text eol=crlf`) so a checkout cannot flip them.
- When editing an existing script, keep its line endings and BOM state, and check them before finishing: some writers normalize silently.
- Test a script through the launcher that will run it for real (`powershell -NoProfile -ExecutionPolicy Bypass -File x.ps1`, `cmd /c x.bat`, `bash x.sh`), not by pasting its body into another shell.
- Print a success message only after checking the artifact exists (`Test-Path`, `if exist`, `[ -f ... ]`).
- **Why**: a BOM-less `.ps1` with an em dash inside a double-quoted string does not parse under 5.1, although the same file runs under 7. A script that announced success had copied nothing.
- **Verification**: the non-ASCII check above returns nothing for the `.ps1`; `grep -U -c $'\r' x.sh` prints 0; the script exits non-zero when a step is forced to fail.

## Carriage returns in values
- A value read from a file, or from a Windows program's output, can carry `\r`: list items, tokens, generated secrets (`openssl rand -base64` emits CRLF under Git Bash).
- In Git Bash, strip it before use: `v=$(... | tr -d '\r')`. `tr -d '\n'` alone leaves the `\r`, `while read` keeps it on every line, and a multi-line `$(cat list)` keeps it on every line but the last.
- In PowerShell, `Get-Content -Raw` and `ReadAllText` keep `\r\n`: split on `\r?\n` and `.Trim()` each value.
- Code that parses a text stream or protocol splits on `\r?\n`, never on `\n` alone.
- Assert a generated credential against its expected character set before storing it, and derive dependent credentials from that one stored value.
- **Why**: an identifier read from a list file reached an API as `NAME\r` and every call returned HTTP 400. A generated password kept an invisible `\r` and surfaced much later as "authentication failed".
- **Verification**: `printf '%s' "$v" | od -c | tail -n 2` shows no `\r`.

## Git Bash on Windows
- It is bash with Windows programs underneath. PowerShell syntax (`@'...'@`, `$env:X`, backtick continuation) is not rejected there; it is passed along as literal text.
- Write source code with the file-writing tool, not a heredoc. An unquoted heredoc expands `$` and collapses `\\`. Quoting the delimiter (`<<'EOF'`) stops that inside a script file, but a heredoc sent through an agent's command tool still lost backslashes in testing.
- Arguments that start with `/` are rewritten as paths (`cmd /c`, `taskkill /PID`). Double the first slash (`cmd //c`), prefix `MSYS_NO_PATHCONV=1`, or run Windows-native commands from PowerShell.
- Do not `source` an env file whose values may hold `|`, `&`, `;` or spaces. Read one key: `grep -m1 '^KEY=' FILE | cut -d= -f2- | tr -d '\r'`.
- **Why**: regexes and Windows paths written through heredocs lost their backslashes and shipped as syntax errors. A token containing `|` made `source` leave its variable empty, and the API answered 401.
- **Verification**: read the written file back with `cat -A FILE`: backslashes intact, lines ending in `$` with no `^M`.

## Exit codes and errors in PowerShell
- `$ErrorActionPreference = 'Stop'` does not stop on a native program's non-zero exit in 5.1, nor in 7 unless `$PSNativeCommandUseErrorActionPreference` is `$true` (its default is `$false`). After each native command that matters: `if ($LASTEXITCODE -ne 0) { exit $LASTEXITCODE }`.
- Learn the tool's convention before treating non-zero as failure (`robocopy` reports failure only at 8 or above).
- `Start-Process -Wait -PassThru` followed by `exit $p.ExitCode` exits 0 when the start itself fails (elevation prompt cancelled, file missing), because `$p` is null. Write `try { $p = Start-Process ... -Wait -PassThru -ErrorAction Stop } catch { exit 1 }`.
- `Stop` halts a script. It does not undo what already ran (see *Replacing files and folders*).
- **Why**: a cancelled elevation prompt was reported as a successful install.
- **Verification**: run the script against a forced failure and read `$LASTEXITCODE`; it is non-zero.

## Processes and ports
- Stop only processes this session started, and stop them by PID. Never by image name (`taskkill /IM node.exe`, `Stop-Process -Name python`): that also kills other projects' dev servers and the user's background tools.
- Record the PID at start (`$p = Start-Process ... -PassThru`, then `$p.Id`). To find one later by port: `Get-NetTCPConnection -LocalPort 3000 -State Listen | Select-Object OwningProcess`, or `netstat -ano | findstr :3000`. By command line: `Get-CimInstance Win32_Process -Filter "Name='node.exe'" | Select-Object ProcessId, CommandLine`.
- Stop with `Stop-Process -Id PID`, or `taskkill /PID PID /T /F` to take its child processes too.
- After stopping, confirm the port is free before restarting. A server left running keeps serving the old build.
- Before debugging "it does not respond", confirm one listener owns the port, and probe both `localhost` and `127.0.0.1`: a dev server can bind IPv6 only.
- A background process outlives the tool call or session that started it. A lost task record is not proof it died; probe the port.
- Do not close or signal windows the user owns (their browser, their terminals). Use a separate instance with its own profile.
- **Why**: killing by image name took down unrelated servers on the same machine. A rebuilt app measured against a stale server produced a confident wrong diagnosis. An agent closed the user's browser tabs.
- **Verification**: the PID stopped is one this session recorded, or matched by port or command line; afterwards `Get-NetTCPConnection -LocalPort PORT -State Listen` returns nothing.

## Paths
- Windows APIs cap a path at 260 characters (`MAX_PATH`) unless both the system setting and the program's own manifest opt in, so enabling the setting does not fix every tool. `Copy-Item` in Windows PowerShell 5.1 failed on a 262-character path.
- Before copying or extracting a deep tree, compute the longest resulting path and keep it under 260. Prefer short roots. `robocopy` handles longer paths by default.
  ```powershell
  $max = (Get-ChildItem -LiteralPath $src -Recurse -File | ForEach-Object { $_.FullName.Length } | Measure-Object -Maximum).Maximum
  $max - $src.Length + $dest.Length   # longest path after the copy
  ```
- Ask Windows for known folders instead of building them: `[Environment]::GetFolderPath('Desktop')`. Cloud sync redirects Desktop and Documents away from `%USERPROFILE%`.
- Quote paths, and never end a quoted path with a backslash: in `"C:\some dir\"` a native program reads `\"` as a literal quote and swallows the next argument.
- **Why**: a folder copy into a deep destination aborted midway when one file passed the limit. A program handed a path ending in `\"` received two arguments fused into one.
- **Verification**: the length check printed a number under 260 before the copy ran.

## Replacing files and folders
- Never delete the old copy before the new one is complete. Copy to a temporary sibling, then swap:
  ```powershell
  $tmp = "$target.new"
  if (Test-Path -LiteralPath $tmp) { Remove-Item -LiteralPath $tmp -Recurse -Force }
  Copy-Item -LiteralPath $src -Destination $tmp -Recurse -ErrorAction Stop
  if (Test-Path -LiteralPath $target) { Remove-Item -LiteralPath $target -Recurse -Force }
  Rename-Item -LiteralPath $tmp -NewName (Split-Path $target -Leaf)
  ```
- The same holds for a single file a program needs at startup: write a temporary file, then rename it over the old one, and have the reader treat an unparseable file as a first run.
- A loop over several targets reports each one and exits non-zero if any failed.
- **Why**: an installer removed each old folder and then copied the new one. One copy hit a path over the limit, `Stop` halted the loop, and that target was left half-installed with no old copy to fall back to. Elsewhere a truncated config file kept a machine from starting.
- **Verification**: force the copy to fail (an over-long or unwritable destination) and confirm the old target still works.

## Hooks
- A hook runs on the executable its registration names, and `powershell` means 5.1. Write for 5.1 and test with that launcher.
- A hook that only observes never blocks the turn: `$ErrorActionPreference = 'SilentlyContinue'`, and every path ends in `exit 0`.
- Read the payload from stdin as UTF-8 bytes, because `[Console]::In` decodes with the console's code page: `$raw = (New-Object System.IO.StreamReader([Console]::OpenStandardInput(), [System.Text.UTF8Encoding]::new($false))).ReadToEnd()`.
- Resolve the project root from the variable the host provides, falling back to `$PSScriptRoot`. Never from the current directory.
- Before writing anything, prove the trigger is real from a field that only a real event fills, and exit when it is empty. Never substitute a default for missing identity.
- Write with `AppendAllText` and `UTF8Encoding($false)`. What a hook prints can be injected into the session, so keep it to one ASCII line, and print nothing when there is nothing to say.
- **Why**: a capture hook that defaulted a missing agent name wrote a line on every ordinary turn, and `Add-Content` turned the accents in those lines into `??`.
- **Verification**: pipe one payload that must not write and one that must (containing an accented word) through the real launcher, then compare the target file. Under 5.1 set `$OutputEncoding = [System.Text.UTF8Encoding]::new($false)` first, or the pipe itself turns the accent into `?`.

## Interpreters and tools on PATH
- Bare `python`, `python3`, `pip` or `pytest` run whatever PATH finds first: another install, or an app-execution alias under `...\Microsoft\WindowsApps` that opens the Store instead of running. Call the project's interpreter by path (`.venv\Scripts\python.exe -m pytest`, `... -m pip`).
- **Why**: a server launched with bare `python` came up on an interpreter that lacked the project's packages, and a test run was diagnosed as "the suite drifted" when a different `pytest` was executing.
- **Verification**: `(Get-Command python).Source` or `command -v python` is printed and points inside the project's environment before the result is trusted.
