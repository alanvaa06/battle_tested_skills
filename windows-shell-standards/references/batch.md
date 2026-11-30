# Batch files (.bat / .cmd)

Read this before writing, editing or running a `.bat` or `.cmd` file. cmd has its own parser, its own code page and its own idea of an exit code, and none of them behave like PowerShell or bash. The rules in `SKILL.md` still apply; these are the ones specific to cmd.

## File format: ASCII and CRLF
- Write the whole file in ASCII, `rem` comments included, with CRLF line endings.
- Write it with a tool that controls the bytes, for example `[System.IO.File]::WriteAllText($abs, $text, [System.Text.ASCIIEncoding]::new())` after normalizing the text to `\r\n`.
- Pin the line endings in `.gitattributes`: `*.bat text eol=crlf`, or `*.bat -text` with real CRLF committed when the file is also served or downloaded as-is, so no conversion step sits between the repo and the machine that runs it.
- **Why**: cmd reads the file in a legacy code page. An em dash or a backtick saved as UTF-8 reached cmd as quote-like junk characters that unbalanced its parser, and cmd then executed text from the `rem` lines as commands.
- **Verification**: `LC_ALL=C grep -c '[^[:print:][:space:]]' x.bat` prints 0, and `grep -U -c $'\r$' x.bat` equals `wc -l < x.bat` (both from Git Bash).

## Exit codes
- `if errorlevel N` is true when the exit code is N or greater. `if errorlevel 1` therefore means "failed", and `if errorlevel 0` is true for every non-negative code.
- It looks at the last command that set a code. `echo` and `set` do not reset it, so a check placed after them inherits an older failure. Check immediately, or tie the check to one command:
  ```bat
  set "OK="
  some-tool.exe arg && set "OK=1"
  if not defined OK goto :fail
  ```
  `some-tool.exe arg || goto :fail` is the shorter form.
- Inside a parenthesized block, `%errorlevel%` is expanded when the block is parsed, so it shows the value from before the block. Use `if errorlevel N` there, or `setlocal enabledelayedexpansion` and `!errorlevel!`.
- End every failure path with `exit /b 1` (or the real code) so the caller sees it.
- Print a success message only after checking the result: `if exist "%DEST%\file.txt" (echo [ok] copied) else (echo [x] copy failed & exit /b 1)`.
- **Why**: a script reported an error that belonged to an earlier command, and another announced success for a copy that never arrived.
- **Verification**: run the whole file with a step forced to fail, then read the code: `cmd /c x.bat` followed by `$LASTEXITCODE` (PowerShell) or `echo %errorlevel%` (cmd). It is non-zero.

## Quoting and nesting
- In `for /f ... in ('command') do`, the characters `|`, `&`, `>` and `<` outside double quotes need a caret (`^|`). Inside double quotes they need none, and a caret written there is passed through literally:
  ```bat
  for /f "delims=" %%a in ('powershell -NoProfile -Command "1,2,3 | Measure-Object | Select-Object -ExpandProperty Count"') do echo %%a
  ```
- A PowerShell one-liner embedded in a batch file is parsed by cmd first. Test the exact line through cmd, not the PowerShell part on its own.
- Never end a quoted path with a backslash. `"%DIR%\"` makes a program that parses its own command line read `\"` as a literal quote and merge the following arguments into the path. Write `"%DIR%"`.
- **Why**: a caret inside quotes reached PowerShell as a literal `^` and broke its pipeline; the PowerShell snippet had passed when tested alone, because the defect lived in the cmd layer.
- **Verification**: the line was run through `cmd /c` exactly as it appears in the file, and its output was read.

## Locations and privileges
- Do not build known-folder paths from `%USERPROFILE%`. Cloud sync redirects Desktop and Documents. Ask Windows:
  ```bat
  for /f "usebackq delims=" %%d in (`powershell -NoProfile -Command "[Environment]::GetFolderPath('Desktop')"`) do set "DESK=%%d"
  ```
- Use `%~dp0` for files that sit next to the script. The current directory is whatever the caller had.
- On locked-down machines (kiosk and OEM images) the per-user policy keys can be read-only. An installer that must write policy elevates itself and writes machine-wide (`HKLM`, the common Startup folder, the public desktop) instead of failing halfway in the user hive.
- **Why**: a script that assumed `%USERPROFILE%\Desktop` pointed at a folder that sync had moved elsewhere, and a field installer stopped with "Access is denied" on a per-user policy key.
- **Verification**: the resolved folder is echoed and checked with `if exist` before anything is written into it.

## Running and testing
- Run the file the way its user will: `cmd /c "C:\path\x.bat"` from PowerShell or cmd. From Git Bash write `cmd //c`, because a single-slash `/c` is rewritten as a path and opens an interactive cmd that never returns.
- Run the complete file, not an excerpt, and read its output. The failures above were all found by running the script, never by reading it.
- If the people who will run it are not at a console (a double-click, a startup entry), the script must report its own failure somewhere they or you will see it. A fix that depends on someone typing a command is not a fix.
