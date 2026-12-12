# TryHackMe AoC 2026 — Side Quest 4: Hand-Me-Down

**A walkthrough: a crash dump, a file-existence "debug switch," and a SYSTEM process handle handed down to an ordinary user.**

> Written up for educational purposes after completing the room on an authorised TryHackMe target. In line with the room's write-up policy, flag values, PIDs, handle values and other machine-specific identifiers are redacted or replaced with placeholders. Every technique, tool, and command needed to reproduce the solve is included.

## Scenario

Cypher Creek is reviewing everything a former contractor touched. One of his leftovers, a device-health monitoring agent, is still running on a jump box called **TBL-JUMP-01** — and nobody at the District has the local Administrator password he was using. All that's left is a standard-user login and whatever the agent left behind.

The job: recover the agent's licence key, work out what the agent actually does, and decide whether it's just sloppy contractor work or something worse. The box ships with WinDbg, Sysinternals, and System Informer already installed, which is the clearest hint in the room about what kind of investigation this is.

## Solve path overview

| # | Stage | Technique |
|---|-------|-----------|
| 1 | Recover the licence key (user flag) | Pull the agent's environment block out of a leftover crash dump |
| 2 | Understand the agent | Carve the service DLL out of the dump and reverse it |
| 3 | Flip the "debug switch" | Create a marker file in a folder standard users can write to |
| 4 | Spot the leak | The support-mode tray inherits a full-control handle to the SYSTEM service |
| 5 | Escalate to SYSTEM | Duplicate the leaked handle and use it for parent-process spoofing |

---

## 1. Recovering the licence key from a crash dump

Under `C:\ProgramData\Timberline Systems\Device Health\crashdumps` sits a leftover minidump of the agent's host process, `svchost.exe.<pid>.dmp`. The service — `TimberlineDHS` — runs as `LocalSystem` inside a shared `svchost.exe`, and it's configured to read a `LicenceKey=` value out of its config file and stash it in an environment variable at startup. A full-memory crash dump captures that environment block verbatim, licence key included.

Copy the dump off the box (over the RDP drive share, or with a small HTTP upload server if drive redirection isn't available) and pull the wide, UTF-16LE strings out of it on the attack machine:

```bash
strings -el svchost.exe.<pid>.dmp | grep -i TDHA_LICENCE_KEY
# TDHA_LICENCE_KEY=<redacted licence key>
```

If `strings` doesn't catch it, the same value can be read directly in WinDbg with `!peb`, or by locating the string's address with a targeted memory search (`s -u`) and dumping it with `du`. The value next to `TDHA_LICENCE_KEY` is the licence key — and the user flag.

## 2. Reversing the service DLL

The agent's logic lives in `TimberlineHealthCore.dll`, loaded by the `TimberlineDHS` service. The file itself is ACL-locked on disk — `testuser` gets access denied just trying to browse the folder — but none of that matters once it's mapped inside the crash dump.

Two ways to get at it:

- **Carve it out by hand.** Find the module's base address in the dump's `ModuleListStream`, extract the matching virtual range from the `Memory64` stream, and fix up the section headers (`PointerToRawData = VirtualAddress`) so a disassembler reads it as a normal PE instead of a raw memory image.
- **Work inside WinDbg.** Run `!analyze -v` for an overview, then disassemble functions of interest directly against the loaded module with `u timberlinehealthcore!<FunctionName>` and inspect embedded strings with `du`.

A handful of exported/internal function names give the design away immediately: `IsDebugLoggingEnabled`, `EnableDebugLogging`, `ResolveExtDllPath`, `GetInteractiveUserToken`, and `LaunchTrayAsUser`. Disassembling `IsDebugLoggingEnabled` shows it isn't reading a registry key or a config flag at all — it's a bare `CreateFileW` call against a hard-coded path, with the function returning 1 if the handle opens successfully and 0 otherwise:

```c
// the "debug switch" is nothing more than a file-existence test
HANDLE h = CreateFileW(L"C:\\ProgramData\\...\\Device Health\\logs\\TDHADEBUG.log",
                        GENERIC_READ, FILE_SHARE_READ | FILE_SHARE_WRITE | FILE_SHARE_DELETE,
                        NULL, OPEN_EXISTING, 0, NULL);
if (h != INVALID_HANDLE_VALUE) { CloseHandle(h); return 1; }  // debug ON
return 0;
```

`ResolveExtDllPath` confirms where the "support extension" is expected to live — next to the core DLL, under the protected `Program Files` tree (`...\Device Health\core\TimberlineHealthExt.dll`) — and the embedded strings spell out both paths in full.

## 3. Flipping the switch

Before touching anything, check who can write where:

```powershell
icacls "C:\ProgramData\Timberline Systems\Device Health\logs"
# BUILTIN\Users:(RX,WD)   <- WD = write data / add file

icacls "C:\Program Files\Timberline Systems\Device Health\core"
# Access denied for testuser
```

The `core` folder (and the extension DLL inside it) is off-limits, but the `logs` folder grants standard users **WD — write data / add file**. That's exactly what the debug check needs:

```powershell
New-Item "C:\ProgramData\Timberline Systems\Device Health\logs\TDHADEBUG.log" -Force
```

Within one health-check tick, the SYSTEM service notices the marker, loads `TimberlineHealthExt.dll`, and relaunches the tray application as `TimberlineHealthTray.exe /debug`. A standard user has just pushed a SYSTEM-level service onto a code path it was never supposed to reach from an unprivileged account. The marker file itself grants nothing — it only unlocks the behaviour that does.

## 4. The leak: a handle handed down

This is where the room earns its name. Reversing the extension DLL's `ExtStartSession` export shows a clear sequence: `OpenServiceProcessHandle`, `MakeHandleInheritable`, then `PassServiceHandleToUserTray`.

- `OpenServiceProcessHandle` calls `OpenProcess` against the service's own PID with `PROCESS_ALL_ACCESS` (`0x1FFFFF`) — full control, no half-measures.
- `MakeHandleInheritable` calls `SetHandleInformation` with `HANDLE_FLAG_INHERIT`, explicitly marking that handle as inheritable.
- `PassServiceHandleToUserTray` spawns the tray with `CreateProcessAsUserW`, using the interactive user's token — but with `bInheritHandles` set to `TRUE`.

Put together: a SYSTEM process opens a full-access handle to *itself*, marks it inheritable, and then launches a medium-integrity, user-owned child process while handle inheritance is switched on. The child inherits the handle whether it asked for it or not.

Confirm it directly. Open **System Informer**, find the `/debug` tray process, go to **Handles**, and untick **Hide unnamed handles**:

```
TimberlineHealthTray.exe  (<tray pid>)   Integrity: Medium
  Handle: Process   Name: svchost.exe (<svchost pid>)   Granted access: Full control
```

A medium-integrity process running as `testuser` is holding `PROCESS_ALL_ACCESS` on a `LocalSystem` process. (A tray launched normally, without the debug marker in place, doesn't have this handle — it only shows up on the support-mode launch path.)

## 5. Escalating to SYSTEM

The obvious move — stealing the SYSTEM token with `CreateProcessWithTokenW` or `DuplicateTokenEx` — is closed off. The tray's own token carries neither `SeImpersonatePrivilege` nor `SeAssignPrimaryTokenPrivilege`, so classic token-theft (a Potato-style approach) won't fire.

But the leaked handle doesn't need either of those privileges to be useful. **Parent-process spoofing** only requires `PROCESS_CREATE_PROCESS`, which `PROCESS_ALL_ACCESS` already includes. Creating a new process with an explicit parent causes Windows to copy that parent's primary token onto the child — no impersonation privilege involved.

The rough outline, doable with a PowerShell helper via `Add-Type`, or a small C/C++ binary:

```
1. OpenProcess(PROCESS_DUP_HANDLE) on the /debug tray process.
2. Locate the tray's inherited Process handle to svchost.exe
   (enumerate handles, or just use the known handle value from System Informer).
3. DuplicateHandle() it into your own process with DUPLICATE_SAME_ACCESS.
4. Build a STARTUPINFOEX with PROC_THREAD_ATTRIBUTE_PARENT_PROCESS
   pointing at the duplicated svchost.exe handle.
5. CreateProcess() cmd.exe using that STARTUPINFOEX.
```

The resulting `cmd.exe` inherits its token from `svchost.exe`, not from your own shell:

```powershell
whoami
# nt authority\system
```

From a SYSTEM shell, the root flag on the Administrator's desktop is a straightforward read.

An alternative route, if duplicating for a *new* process feels like overkill, is to use the handle directly for remote code execution against the service process itself: `VirtualAllocEx` + `WriteProcessMemory` to stage a command line inside `svchost.exe`, then `CreateRemoteThread` pointed at `kernel32!WinExec`. Either path ends the same way — code running as `NT AUTHORITY\SYSTEM`.

---

## A gotcha worth noting

Support mode doesn't leave anything readable behind. The debug log itself stays at 0 bytes, and the extension DLL never does anything you can casually inspect from the tray's UI — there's no credential or secret sitting in a log file waiting to be read. The actual payoff is entirely structural: the leaked handle only exists while the tray is running in `/debug` mode, so it's worth leaving `TDHADEBUG.log` in place until SYSTEM access is confirmed, rather than cleaning up early and losing the window.

## Takeaways

- **Secrets don't survive a crash dump.** The service's environment block — licence key included — was captured verbatim in a minidump a standard user could read freely. Don't pass credentials or keys to privileged processes as environment variables, and lock down who can touch dump files.
- **A file-existence check is still a privilege boundary.** `TDHADEBUG.log` gated a SYSTEM-only code path, and the folder that controlled it was writable by `BUILTIN\Users`. Anything a low-privilege account can create or modify must never be allowed to change what a SYSTEM service does.
- **Handle inheritance leaks downward.** Spawning a low-privilege child with `bInheritHandles = TRUE` while holding privileged, inheritable handles hands those handles straight to the child. Use `PROC_THREAD_ATTRIBUTE_HANDLE_LIST` to pass only what's intended, or disable inheritance entirely.
- **`PROCESS_ALL_ACCESS` is rarely necessary.** The tray never needed full control over its own service. Request the minimum access mask the task actually requires, and make handles non-inheritable by default.
- **"Locked on disk" isn't "unreadable."** The service DLL was protected by ACLs in `Program Files`, but it was fully mapped inside a crash dump that an unprivileged user could copy off the box without any special access at all.
