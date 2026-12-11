# FlareVM

## Overview
**FlareVM** is a Windows-based virtual machine that comes with a large set of tools for **forensics, incident response and malware investigation**. It works like one box full of tools for different jobs, so you can pick the right one for the task.

---

## Tools by Category

### Reverse Engineering & Debugging
**Reverse engineering** means taking a finished product apart to understand how it works. **Debugging** means finding errors, working out why they happen, and fixing them.

| Tool | Description |
|---|---|
| **Ghidra** | Open-source reverse engineering suite developed by the NSA |
| **x64dbg** | Open-source debugger for x64 and x32 binaries |
| **OllyDbg** | Assembly-level debugger for reverse engineering |
| **Radare2** | Advanced open-source reverse engineering platform |
| **Binary Ninja** | Disassembler and decompiler |
| **PEiD** | Detects packers, cryptors and compilers |

### Disassemblers & Decompilers
These turn malware into a more readable form so you can follow its behaviour, logic and control flow.

| Tool | Description |
|---|---|
| **CFF Explorer** | PE editor for analysing and editing Portable Executable files |
| **Hopper Disassembler** | Debugger, disassembler and decompiler |
| **RetDec** | Open-source decompiler for machine code |

### Static & Dynamic Analysis
- **Static analysis** examines code **without running it**.
- **Dynamic analysis** watches the code's **behaviour while it runs**.

| Tool | Description |
|---|---|
| **Process Hacker** | Advanced process monitor and memory editor |
| **PEview** | Viewer for PE files |
| **Dependency Walker** | Shows an executable's DLL dependencies |
| **DIE (Detect It Easy)** | Detects packers, compilers and cryptors |

### Forensics & Incident Response
- **Digital forensics** means collecting, analysing and preserving digital evidence.
- **Incident response** means detecting, containing, removing and recovering from attacks.

| Tool | Description |
|---|---|
| **Volatility** | Framework for analysing RAM dumps (memory forensics) |
| **Rekall** | Memory forensics framework for incident response |
| **FTK Imager** | Creates and analyses forensic disk images |

### Network Analysis
Studying networks to find patterns, improve performance and understand how they behave.

| Tool | Description |
|---|---|
| **Wireshark** | Protocol analyser for capturing and examining traffic |
| **Nmap** | Network mapping and vulnerability detection |
| **Netcat** | Reads and writes data across network connections |

### File Analysis
Examining files for threats and checking that their permissions are correct.

| Tool | Description |
|---|---|
| **FileInsight** | Views and edits binary files |
| **Hex Fiend** | Lightweight, fast hex editor |
| **HxD** | Hex editor for viewing and editing binary files |

### Scripting & Automation
Using scripts (PowerShell, Python) to automate repetitive tasks and reduce human error.

| Tool | Description |
|---|---|
| **Python** | Python modules and tools for automation |
| **PowerShell Empire** | PowerShell post-exploitation framework |

### Sysinternals Suite
Advanced Windows utilities for managing, troubleshooting and diagnosing systems.

| Tool | Description |
|---|---|
| **Autoruns** | Shows which executables are set to run at boot |
| **Process Explorer** | Detailed information about running processes |
| **Process Monitor** | Monitors and logs process and thread activity in real time |

## Commonly Used Tools for Investigation

### Overview
| Tool | Investigative Value |
|---|---|
| **Procmon** | Tracks system activity for malware research, troubleshooting and forensics |
| **Process Explorer** | Shows parent-child process relationships, loaded DLLs and process paths |
| **HxD** | Examines or changes malicious files through hex editing |
| **Wireshark** | Watches network traffic for unusual activity |
| **CFF Explorer** | Generates file hashes, verifies where system files come from, and checks they're genuine |
| **PEStudio** | Static analysis of executable properties without running the file |
| **FLOSS** | Extracts and de-obfuscates strings from malware |

---

### Process Monitor (Procmon)
A Sysinternals tool that shows, records and tracks **file system, registry and process/thread activity** in real time.

**Example: filtering for `lsass.exe`**
- LSASS (Local Security Authority Subsystem Service) handles **authentication** and regularly works with files such as `lsasrv.dll`.
- It is a normal system process, but it is a common target for **credential dumping**, e.g. with **Mimikatz**.
- Watch for odd access patterns or other processes reading from or writing to `lsass.exe`.

---

### Process Explorer (Procexp)
Gives a detailed view of running processes and the user accounts linked to them.

- Shows **parent-child process relationships**, PIDs, loaded DLLs and paths.
- Can tell you **which program is accessing a particular file or folder**.
- Useful for spotting processes spawned from **Word documents, LNK files or ISO files**, which attackers often abuse.

---

### HxD
A fast, flexible hex editor for files, memory and drives of any size.

- Uses: forensics, data recovery, debugging, precise editing of binary data.
- Features: view, edit, search and compare hex data.
- **Layout:** hex values on the left, ASCII on the right.
- **Data Inspector:** shows the selected bytes as different data types (integer, float, etc.).

**Example:** `possible_medusa.txt` starts with **`4D 5A` ("MZ")**, the signature of a Windows executable. So the `.txt` extension is fake and the file is really an executable.

---

### CFF Explorer
Shows detailed information about PE files.

- Generates **file hashes** (MD5, SHA-1) to check integrity.
- Confirms system files are genuine and finds **unusual changes**, which matters because malicious code can hide in modified system files.

**Example:** `cryptominer.bin` is a **64-bit PE file** created on 23 Sept 2024, and its hashes can be checked.

---

### Wireshark
Network traffic analysis: find suspicious connections, examine protocols, and spot attacks or **data exfiltration**.

- Shows source and destination IPs, ports, protocols, and raw packet data in hex and ASCII.
- **TLSv1.2** means the traffic is encrypted. That can protect legitimate traffic, but it can also **hide malicious activity**.

---

### PEStudio
**Static analysis** of executables without running them, so there is no risk of infection.

**Example: `PsExec.exe`**
- A **dual-use** tool: legitimate for admins, but abused by attackers for **remote execution and lateral movement**.
- **Entropy 6.596** is moderately high. High entropy can point to **packing or encryption**.
- 32-bit console application, version 2.34, built with Visual C++ 8.
- If remote execution isn't expected on a system, finding PsExec there is a red flag.

---

### FLOSS (FLARE Obfuscated String Solver)
Formerly the *FireEye Labs Obfuscated String Solver*. It **extracts and de-obfuscates strings** from malware using advanced static analysis.

- Works like `strings.exe` but goes further.
- Comes with extra Python scripts to load results into **IDA Pro** or **Binary Ninja**.

```powershell
floss .\cobaltstrike.exe
```

**String types FLOSS extracts:**
| Type | Description |
|---|---|
| Static strings | Plain strings stored in the binary |
| Stack strings | Strings built on the stack at runtime |
| Tight strings | A type of stack string that is decoded in place |
| Decoded strings | Strings decoded by emulating the decoding functions |

**Example: `cobaltstrike.exe`**
- **189 static strings** (188 ASCII and 1 UTF-16LE)
- 0 stack, 0 tight and 0 decoded strings
- Interesting strings:
  - `%c%c%c%c%c%c%c%c%cMSSE-%d-server`, a **named pipe** pattern linked to Cobalt Strike
  - APIs: `CreateNamedPipeA`, `ConnectNamedPipe`, `VirtualAlloc`, `VirtualProtect`, `CreateThread`, `GetProcAddress`, `LoadLibraryW`

Static strings can include file paths, URLs (C2 servers), IPs, API calls, registry keys, encryption keys and config data.

With **no decoded strings**, FLOSS didn't find any dynamically generated or obfuscated strings to decode. Malware often obfuscates strings to hide what it does.

## Analysing Malicious Files

### Scenario
A user downloaded a suspicious `windows.exe` on **24/09/2024 at 3:43 AM**, and it was flagged as a possible threat. The sample is in `C:\Users\Administrator\Desktop\Sample`.

**Approach:** start with **static analysis** to gather information before running anything.

---

### Static Analysis: PEStudio (windows.exe)

**Hashes:**
| Hash | Value |
|---|---|
| MD5 | `9FDD4767DE5AEC8E577C1916ECC3E1D6` |
| SHA-1 | `A1BC55A7931BFCD24651357829C460FD3DC4828F` |

Check the hashes on [VirusTotal](https://www.virustotal.com/gui/). If there are **no known detections**, the file may belong to a new or unknown campaign.

**Red flags:**
| Finding | Why it's suspicious |
|---|---|
| Description says **REGEDIT** | Pretending to be the Registry Editor to trick users. The real `regedit` lives in `C:\Windows\System32`, not a downloads folder |
| **Russian text** in version info ("Редактор реестра", "Registry Editor") | Suspicious if the organisation doesn't work in Russian |
| **No rich header** | Suggests the file may be **packed or obfuscated** to avoid static analysis |
| Entropy **7.999** | Very high, which points to packing or encryption |
| **.NET** binary, 64-bit GUI | |

**Imported functions (IAT, the Import Address Table):**
Click the **blacklist** column in PEStudio to sort the flagged APIs to the top.

| API | Meaning |
|---|---|
| `set_UseShellExecute` | Uses the OS shell to launch other processes, often to spawn malicious child processes |
| `CryptoStream`, `RijndaelManaged`, `CipherMode`, `CreateDecryptor` | **Rijndael (AES) encryption**, which could be used to encrypt communications or files, or for ransomware |

---

### Static Analysis: FLOSS
```powershell
cd C:\Users\Administrator\Desktop\Sample
FLOSS.exe .\windows.exe > windows.txt
```
- FLOSS **can't deobfuscate strings in .NET binaries**, so it only extracts static strings.
- The bottom of `windows.txt` shows the same API names that PEStudio found.

---

### Dynamic Analysis: Process Explorer (cobaltstrike.exe)
**Goal:** find out whether the file connects to a possible **C2 server**.

1. Run `cobaltstrike.exe`.
2. Open **Process Explorer**.
3. Confirm the process tree: **`explorer.exe` (parent) → `cobaltstrike.exe` (child)**, as expected when a user double-clicks a file.
4. Right-click the process → **Properties** → **TCP/IP** tab to see the destination address and the connection state.

### Dynamic Analysis: Process Monitor (Procmon)
Always **confirm findings with a second tool**.

1. Stop the process and run it again.
2. Open **Procmon** and open the **Filter** (`Ctrl + L`).
3. Set the filter:
   - **Process Name**
   - **contains**
   - `cobalt`
   - **Include**
   - Click **Add** → **Apply**
4. Look through the filtered events for network activity.

**Result:** `cobaltstrike.exe` connects to the unknown IP **`47.120.46.210`**, a possible C2 server.

---

### IOCs
| Type | Value |
|---|---|
| File | `windows.exe` (fake REGEDIT) |
| MD5 | `9FDD4767DE5AEC8E577C1916ECC3E1D6` |
| SHA-1 | `A1BC55A7931BFCD24651357829C460FD3DC4828F` |
| File | `cobaltstrike.exe` |
| C2 IP | `47.120.46.210` |
