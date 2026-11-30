# Week 02 – Day 01: Windows Fundamentals

## Evidence
Handwritten whiteboard notes (4 boards) + NotebookLM visual summaries, studied and self-tested.
Files: /week-02/images/

## 1. Core terms (3 groups)
**Execution**
- Process: running program with its own PID and private memory
- Thread: smallest execution unit inside a process; threads share the process memory
- Service: background program with no UI, usually starts at boot (services.msc / sc.exe); common attacker target because it often runs as SYSTEM
- Session: from logon to logoff. Session 0 = isolated services, Session 1+ = interactive users (each RDP login opens a new one)

**Security**
- Credential: username, password, hash, Kerberos ticket, certificate, fingerprint; held in lsass.exe memory and the SAM database; target of tools like Mimikatz
- Privilege: what an account may do (e.g. SeDebugPrivilege, SeBackupPrivilege); check with `whoami /priv`; Privilege Escalation = gaining higher privileges

**Configuration**
- Registry: database of OS/app settings (HKLM = machine, HKCU = current user); opened with regedit; malware abuses Run keys for persistence
- Policy: rules enforced on users (password complexity, account lockout, blocked apps); managed with gpedit.msc / secpol.msc, GPO at network level
- Domain: computers managed centrally by a Domain Controller (company.local), vs Workgroup where each machine manages itself
- Directory: Active Directory, a database of users, groups, devices, policies; authentication via LDAP and Kerberos

## 2. Architecture
- User Mode: System Support processes, Service processes, User applications, Environment subsystems; reach the kernel through Subsystem DLLs/APIs
- Kernel Mode: Executive (memory, I/O, security, process/thread mgmt, IPC, networking), Kernel (thread scheduling, interrupts, multiprocessor sync), Device Drivers, HAL (isolates the kernel from the hardware), Windowing & Graphics

## 3. Directory structure (C:\)
- Windows: OS files; System32 = DLLs/APIs, WinSxS = component store (updates/servicing)
- Program Files = 64-bit apps, Program Files (x86) = 32-bit apps
- Users: profiles, Default (template), Public (shared), AppData (hidden, app settings)
- ProgramData (hidden): shared app data
- PerfLogs: performance logs, usually empty

## 4. Core process tree
System (PID 4) → smss.exe (sessions, virtual memory) → csrss.exe (Win32 subsystem: windows, processes, threads), wininit.exe (starts services.exe and lsass.exe), winlogon.exe (SAS, logon screen) → userinit.exe → explorer.exe
- services.exe (SCM) → svchost.exe / taskhost.exe
- lsass.exe: authentication, security tokens, SAM

## 5. Processes vs Services
- Process = instance of a running program. Service = background program registered with the SCM.
- Killing a process does not remove the service: svchost.exe can host several services and the SCM can restart them (Recovery settings).

## 6. File systems
- FAT32: compatible everywhere, 4GB max file size, no built-in security/journaling
- NTFS: security/ACLs, journaling, large volumes
- NTFS permissions: Read, Write, Read & execute, List folder contents (folders only), Modify, Full control

## Self-test (answered without notes)
1. Why does stopping a process not stop its service? svchost hosts services; services.exe restarts them.
2. Why is lsass.exe a target? It handles authentication and holds credentials.
3. Session 0 vs 1+? Services vs interactive users/RDP.

## Still unclear / next
- Hands-on PowerShell practice (Day 02)
