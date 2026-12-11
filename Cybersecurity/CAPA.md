# CAPA

## What is CAPA?
CAPA is an open-source tool made by the **Mandiant FLARE** team. It looks at a file and works out what that file can do (its capabilities), all without running it. This makes it a **static analysis** tool.

It can analyse:
- Portable Executables (PE)
- ELF binaries
- .NET modules
- Shellcode
- Sandbox reports

## How It Works
CAPA checks the file against a set of **rules**. Each rule describes a common behaviour, for example:
- Network communication
- File manipulation
- Process injection

Each match is linked to **MITRE ATT&CK** techniques and **Malware Behavior Catalog (MBC)** behaviours.

## Why It's Useful
- Turns years of reverse engineering knowledge into an automated tool
- Usable by people who aren't reverse engineering experts
- Shows what a piece of malware does without reversing it by hand
- Used in malware analysis, threat hunting and incident response

## Static vs Dynamic Analysis
| Static | Dynamic |
|---|---|
| File is examined without running it | File is run to watch what it does |
| No risk to the host | Needs a sandbox or isolated environment |
| e.g. CAPA | e.g. sandboxes, debuggers |

## Command-Line Options
| Option | Purpose |
|---|---|
| `-h` | Show help and all available parameters |
| `-v` | Verbose: detailed capability information |
| `-vv` | Very verbose: shows why each rule matched |
| `-j` | JSON output |

```powershell
capa.exe -h
capa.exe -v sample.bin
capa.exe -vv sample.bin
```

## Reading Output in PowerShell
```powershell
Get-Content .\report.txt
```
## Reading CAPA Results

### 1. File Information Block
The first block of the output gives basic details about the file.

| Field | Meaning |
|---|---|
| `md5` / `sha1` / `sha256` | Hashes of the file |
| `analysis` | Whether CAPA analysed the file statically or dynamically |
| `os` | Operating system the identified capabilities apply to |
| `format` | File format, e.g. `pe` = Windows Portable Executable |
| `arch` | CPU architecture, e.g. `i386` = 32-bit x86 |
| `path` | Where the analysed file was located |

---

### 2. MITRE ATT&CK Block
**MITRE ATT&CK** is a global knowledge base of the tactics and techniques that attackers use at each stage of an attack, from initial access through persistence, privilege escalation, defence evasion and lateral movement.

**CAPA's ATT&CK formats:**

| Format | Example |
|---|---|
| `Tactic::Technique [ID]` | `Defense Evasion::Obfuscated Files or Information [T1027]` |
| `Tactic::Technique::Sub-Technique [ID.SubID]` | `Defense Evasion::Obfuscated Files or Information::Indicator Removal from Tools [T1027.005]` |

- Every entry has a technique ID, and some also have a sub-technique ID (e.g. `.005`).
- In the output, the **tactic** is in the first column. The **technique, sub-technique and ID** are in the second column.

**Example tactics and techniques from cryptbot.bin:**

| Tactic | Technique |
|---|---|
| Defense Evasion | Obfuscated Files or Information [T1027] |
| | Indicator Removal from Tools [T1027.005] |
| | Virtualization/Sandbox Evasion::System Checks [T1497.001] |
| Discovery | File and Directory Discovery [T1083] |
| Execution | Command and Scripting Interpreter::PowerShell [T1059.001] |
| | Shared Modules [T1129] |
| Impact | Resource Hijacking [T1496] |
| Persistence | Scheduled Task/Job::At [T1053.002] |
| | Scheduled Task/Job::Scheduled Task [T1053.005] |

**Why it matters:** mapping capabilities to ATT&CK links the file's behaviour to known attacker methods, which narrows the scope of an investigation.

---

### 3. MAEC Block
**MAEC (Malware Attribute Enumeration and Characterization)** is a structured language for describing and sharing information about malware, such as its behaviours, artifacts and links to other samples. It gives analysts a standard way to record malware details.

CAPA's rules use two `malware-category` values:

| Value | Triggered when | Meaning |
|---|---|---|
| **Launcher** | The *write and execute a file* rule matches | The same function writes a file to disk and then creates a process to run it |
| **Downloader** | The *download and write a file* rule matches | The file receives data and writes it to disk. Usually used to fetch and run other, often more complex, malware |

**Launcher behaviour is often part of:**
- Dropping additional payloads
- Setting up persistence
- Connecting to C2 servers
- Executing specific functions

**Downloader behaviour is often part of:**
- Fetching payloads or resources from the internet
- Pulling in updates
- Running secondary stages
- Retrieving configuration files

cryptbot.bin was tagged as a **launcher**.

## Malware Behavior Catalog (MBC)

### What is MBC?
MBC is a catalogue of malware **objectives** and **behaviours**. It is used for labelling malware, comparing samples for similarity, and writing reports in a standard way.

- It links to ATT&CK techniques where they apply, but it **does not repeat** ATT&CK content. It adds malware-specific detail on top of it.
- MBC behaviour names may differ from the names of the related ATT&CK techniques.

### MBC Output Formats
| Format | Example |
|---|---|
| `OBJECTIVE::Behavior::Method [ID]` | `ANTI-STATIC ANALYSIS::Executable Code Obfuscation::Argument Obfuscation [B0032.020]` |
| `OBJECTIVE::Behavior [ID]` | `COMMUNICATION::HTTP Communication [C0002]` |

The **Method** plays the same role as an ATT&CK sub-technique.

### Identifier Prefixes
| Letter | Meaning |
|---|---|
| **B** | MBC behaviour |
| **C** | Micro-behaviour |
| **E** | ATT&CK technique with added malware-specific detail |

---

### Objectives
Objectives are based on ATT&CK tactics, but MBC doesn't include every tactic. It also adds two objectives that ATT&CK doesn't have: **Anti-Behavioral Analysis** and **Anti-Static Analysis**.

| Objective | What the malware tries to do |
|---|---|
| Anti-Behavioral Analysis | Avoid dynamic analysis tools such as sandboxes and debuggers |
| Anti-Static Analysis | Make static analysis harder or more complex |
| Collection | Gather information from the target machine or network |
| Command and Control | Communicate with and control compromised systems (C2 servers, P2P, etc.) |
| Credential Access | Steal account credentials |
| Defense Evasion | Get past detection and security mechanisms |
| Discovery | Learn about the system or network setup (hardware, software, network) |
| Execution | Run commands or code on the target |
| Exfiltration | Steal and extract sensitive data |
| Impact | Manipulate, disrupt or damage systems and data |
| Lateral Movement | Spread through the network |
| Persistence | Stay on the system and keep running |
| Privilege Escalation | Gain higher permissions |

### Micro-Objectives
Micro-objectives go with **micro-behaviours**. These are low-level actions that aren't malicious on their own but are often abused by malware.

| Micro-Objective | Examples |
|---|---|
| PROCESS | Create or terminate a process, set thread context, check a mutex |
| MEMORY | Allocate memory, change memory protection, free memory |
| COMMUNICATION | DNS, FTP, HTTP, ICMP, SMTP traffic |
| DATA | Check strings, compress, encode or decode data |
| FILE SYSTEM | Create directories; read, write or delete files |

In CAPA output, objectives and micro-objectives both appear in the **MBC Objective** column.

---

### Behaviours (cryptbot.bin)
| Objective | Behaviour | ID | Description |
|---|---|---|---|
| Anti-Behavioral Analysis | Virtual Machine Detection | B0009 | Checks whether it is running in a VM |
| Anti-Static Analysis | Executable Code Obfuscation | B0032 | Code is deliberately obscured to block static analysis |
| Execution | Command and Scripting Interpreter | E1059 | Uses cmd.exe, PowerShell, Bash, Python and similar to run commands |
| Discovery | File and Directory Discovery | E1083 | Lists files and directories to find specific files |
| Anti-Static Analysis / Defense Evasion | Obfuscated Files or Information | E1027 | Encodes or encrypts files or information so they are hard to analyse |

### Micro-Behaviours (cryptbot.bin)
Low-level doesn't mean harmless, because these actions can still be part of a larger malicious process.

| Micro-Objective | Micro-Behaviour | ID | Description |
|---|---|---|---|
| MEMORY | Allocate Memory | C0007 | Often used to unpack itself and run |
| PROCESS | Create Process | C0017 | Creates a process, possibly suspended (e.g. via WMI or shellcode) |
| COMMUNICATION | HTTP Communication | C0002 | Starts HTTP communication |
| DATA | Check String | C0019 | Checks strings for things like ASCII content, card numbers or length |
| DATA | Encode Data | C0026 | Encodes data with Base64 or XOR |
| FILE SYSTEM | Create Directory | C0046 | Creates a directory |
| FILE SYSTEM | Delete File | C0047 | Deletes a file |
| FILE SYSTEM | Read File | C0051 | Reads a file |
| FILE SYSTEM | Writes File | C0052 | Writes to a file |

In CAPA output, behaviours and micro-behaviours both appear in the **MBC Behavior** column.

---

### Methods (cryptbot.bin)
| Behaviour | Method | ID | Description |
|---|---|---|---|
| Executable Code Obfuscation | Argument Obfuscation | B0032.020 | API call arguments are calculated at runtime |
| Executable Code Obfuscation | Stack Strings | B0032.017 | Strings are built and decrypted on the stack each time, then discarded |
| HTTP Communication | Read Header | C0002.014 | Reads HTTP headers |
| Encode Data | Base64 | C0026.001 | Encodes data with Base64 |
| Encode Data | XOR | C0026.002 | Encodes data with XOR |
| Obfuscated Files or Information | Encoding-Standard Algorithm | E1027.m02 | Uses a standard algorithm (e.g. Base64) to encode data |

---

### Worked Example
`DATA | Encode Data::Base64 [C0026.001]`

| Part | Value |
|---|---|
| Objective | DATA |
| Behaviour | Encode Data |
| Method | Base64 |
| Identifier | C0026.001 (C = micro-behaviour) |

**Meaning:** the file can encode data with Base64.

Full MBC list: [MBC Summary](https://github.com/MBCProject/mbc-markdown/blob/main/mbc_summary.md)

## Namespaces

### Capability vs Namespace
Each row in CAPA's capability table pairs a **capability** with a **namespace**:
- **Capability**: the name of the rule that matched
- **Namespace**: a path that groups rules with the same purpose. The first part is the **Top-Level Namespace (TLN)**, and the rest narrows it down.

**Example:** `reference anti-VM strings | anti-analysis/anti-vm/vm-detection`

| Part | Value |
|---|---|
| Capability | reference anti-VM strings |
| TLN | anti-analysis |
| Namespace | anti-vm/vm-detection |

### Structure
```
Top-Level Namespace
├── Namespace 1
│   ├── rule-1.yml
│   └── rule-2.yml
└── Namespace 2
    ├── rule-3.yml
    └── rule-4.yml
```
Each rule is its own **YAML file**.

---

### Top-Level Namespaces
| TLN | Contains rules for |
|---|---|
| `anti-analysis` | Evading analysis, e.g. obfuscation, packing, anti-debugging |
| `collection` | Data the malware lists and gathers, e.g. for exfiltration |
| `communication` | Network communication, e.g. HTTP, TCP, sending and receiving data, C2 |
| `compiler` | The build environment or compiler (MSVC, Delphi, AutoIt), which acts as a build signature |
| `data-manipulation` | Changing data, e.g. encryption, hashing, encoding |
| `executable` | Executable file attributes, e.g. PE sections, debug info |
| `host-interaction` | Accessing or changing host resources: files, directories, processes, Registry, services |
| `impact` | End goal and harm, e.g. deleting shadow copies, wiping the disk, crypto strings |
| `internal` | CAPA's own internal rules (not reported) |
| `lib` | Library rules used as building blocks for other rules (not shown in results) |
| `linking` | Linking to external code, e.g. OpenSSL or Zlib, or resolving functions at runtime |
| `load-code` | Loading or running code at runtime, e.g. embedded PE files, shellcode, .NET, PowerShell |
| `malware-family` | Signatures of known malware families |
| `nursery` | Staging area for rules that aren't finished yet |
| `persistence` | Keeping access to a compromised system |
| `runtime` | The language runtime or platform, e.g. .NET, Go |
| `targeting` | Special handling for specific systems, e.g. ATMs |

---

### Example: anti-analysis TLN
| Namespace | Example rule files | Purpose |
|---|---|---|
| `anti-vm/vm-detection` | `reference-anti-vm-strings-targeting-virtualbox.yml`, `reference-anti-vm-strings-targeting-virtualpc.yml` | Detects a VM through strings such as VMware driver names, VMware Tools registry keys or `vmtoolsd.exe` |
| `obfuscation` | `obfuscated-with-dotfuscator.yml`, `obfuscated-with-smartassembly.yml` | Detects known obfuscators (e.g. the .NET tools Dotfuscator and SmartAssembly). Strings built on the stack fall under `string/stackstring` |

Packing and anti-debugging have their own namespaces under anti-analysis: `packer` and `anti-debugging`.

---

### cryptbot.bin Capabilities and Namespaces
| Capability | Namespace |
|---|---|
| reference anti-VM strings (VMware / VirtualBox) | anti-analysis/anti-vm/vm-detection |
| contain obfuscated stackstrings | anti-analysis/obfuscation/string/stackstring |
| reference HTTP User-Agent string | communication/http |
| check HTTP status code | communication/http/client |
| reference Base64 string | data-manipulation/encoding/base64 |
| encode data using XOR | data-manipulation/encoding/xor |
| contain a .tls section | executable/pe/section/tls |
| get common file path | host-interaction/file-system |
| create directory / delete / read / write file | host-interaction/file-system/(create, delete, read, write) |
| get thread local storage value | host-interaction/process |
| create process on Windows | host-interaction/process/create |
| allocate or change RWX memory | host-interaction/process/inject |
| reference cryptocurrency strings | impact/cryptocurrency |
| link function at runtime on Windows | linking/runtime-linking |
| parse PE header / resolve function by parsing PE exports | load-code/pe |
| run PowerShell expression | load-code/powershell |
| schedule task via at / schtasks | persistence/scheduled-tasks |

Further reading: [capa-rules namespace organization](https://github.com/mandiant/capa-rules#namespace-organization)

## Capabilities

### What is a Capability?
A **Capability** is the name of the CAPA rule that matched. Each one has:
- A **Top-Level Namespace (TLN)**
- A **Namespace** inside that TLN
- A **rule YAML file**

### Naming Convention
The rule file name comes straight from the capability name:
- Change it to lowercase
- Replace spaces with dashes (`-`)
- Remove characters such as parentheses and dots
- Add `.yml` on the end

**Example:** `contain a thread local storage (.tls) section` becomes `contain-a-thread-local-storage-tls-section.yml`

### Exceptions: the Nursery
Some rules aren't stored in the folder their namespace points to. Instead they sit in the **`nursery`** TLN, which is the staging area for rules that aren't finished yet.

| Capability | Listed namespace | Actual location |
|---|---|---|
| reference cryptocurrency strings | impact/cryptocurrency | nursery |
| get thread local storage value | host-interaction/process | nursery |

---

### cryptbot.bin Capability Breakdown
| Capability | TLN | Namespace | Rule File |
|---|---|---|---|
| reference anti-VM strings | anti-analysis | anti-vm/vm-detection | `reference-anti-vm-strings.yml` |
| reference anti-VM strings targeting VMWare | anti-analysis | anti-vm/vm-detection | `reference-anti-vm-strings-targeting-vmware.yml` |
| reference anti-VM strings targeting VirtualBox | anti-analysis | anti-vm/vm-detection | `reference-anti-vm-strings-targeting-virtualbox.yml` |
| reference HTTP User-Agent string | communication | http | `reference-http-user-agent-string.yml` |
| check HTTP status code | communication | http/client | `check-http-status-code.yml` |
| reference Base64 string | data-manipulation | encoding/base64 | `reference-base64-string.yml` |
| encode data using XOR | data-manipulation | encoding/xor | `encode-data-using-xor.yml` |
| contain a thread local storage (.tls) section | executable | pe/section/tls | `contain-a-thread-local-storage-tls-section.yml` |
| get common file path | host-interaction | file-system | `get-common-file-path.yml` |
| create directory | host-interaction | file-system/create | `create-directory.yml` |
| delete file | host-interaction | file-system/delete | `delete-file.yml` |
| read file on Windows | host-interaction | file-system/read | `read-file-on-windows.yml` |
| write file on Windows | host-interaction | file-system/write | `write-file-on-windows.yml` |
| get thread local storage value | host-interaction | process | `get-thread-local-storage-value.yml` (in nursery) |
| allocate or change RWX memory | host-interaction | process/inject | `allocate-or-change-rwx-memory.yml` |
| create process on Windows | host-interaction | process/create | `create-process-on-windows.yml` |
| reference cryptocurrency strings | impact | cryptocurrency | `reference-cryptocurrency-strings.yml` (in nursery) |
| link function at runtime on Windows | linking | runtime-linking | `link-function-at-runtime-on-windows.yml` |
| parse PE header | load-code | pe | `parse-pe-header.yml` |
| resolve function by parsing PE exports | load-code | pe | `resolve-function-by-parsing-pe-exports.yml` |
| run PowerShell expression | load-code | powershell | `run-powershell-expression.yml` |
| schedule task via at | persistence | scheduled-tasks | `schedule-task-via-at.yml` |
| schedule task via schtasks | persistence | scheduled-tasks | `schedule-task-via-schtasks.yml` |

---

### Worked Examples

**1. reference anti-VM strings**
- TLN: `anti-analysis`, Namespace: `anti-vm/vm-detection`
- The file contains strings that malware uses to detect a VM or sandbox. These include registry paths that reveal the BIOS or disk vendor, hypervisor names (Hyper-V, KVM), and DLL names of known sandboxes and security tools.
- **Why it matters:** if the malware finds it is in a VM, it can stop or hide its real behaviour to avoid analysis.

**2. schedule task via schtasks**
- TLN: `persistence`, Namespace: `scheduled-tasks`
- The rule matches a function that creates a process and references `schtasks /create` or PowerShell's `Register-ScheduledTask`.
- **Why it matters:** the malware sets up a scheduled task so it keeps running (persistence).

**3. reference Base64 string**
| Label | Value |
|---|---|
| Capability | reference Base64 string |
| TLN | data-manipulation (transforming data: encryption, hashing, encoding) |
| Namespace | encoding/base64 (XOR has its own namespace, `encoding/xor`) |
| Rule file | `reference-base64-string.yml` |

**Meaning:** the file contains the Base64 alphabet string, so it can encode or decode data with Base64.

Rules repo: [mandiant/capa-rules](https://github.com/mandiant/capa-rules)

## Very Verbose Output and CAPA Explorer Web

### Verbose Options
| Option | Description | Example |
|---|---|---|
| `-v` / `--verbose` | Verbose result document | `capa.exe -v .\cryptbot.bin` |
| `-vv` / `--vverbose` | Very verbose result document, showing why each rule matched | `capa.exe -vv .\cryptbot.bin` |

- The `-vv` output can run to 3,000+ lines, which is hard to read in a terminal or text editor.
- Read it with:
```powershell
Get-Content .\cryptbot_vv.txt
```

### Exporting to JSON
```powershell
capa.exe -j -vv .\cryptbot.bin > cryptbot_vv.json
```
- `-j` produces JSON output.
- The JSON **always** includes the full match details, so `-v` and `-vv` make no difference when used with `-j`.

---

### CAPA Explorer Web
A browser-based viewer for CAPA's JSON output, which is much easier to explore than raw text.

- Online: [CAPA Explorer Web](https://mandiant.github.io/capa/explorer/#/)
- An offline version is also available.
- **How to use:** click **Upload from local** (bottom left), then select the `.json` file.
- For cryptbot.bin it shows **31 rules**, **22 namespaces** and **9522 functions**, plus the ATT&CK and MBC mappings.

**Features:**
- Expand a rule to see **exactly what matched** and where (address or offset)
- **Global Search** box and filters to find rules quickly

---

### Example 1: reference anti-VM strings targeting VMWare
- Rule: `reference-anti-vm-strings-targeting-vmware.yml`
- Namespace: `anti-analysis/anti-vm/vm-detection`
- Scope: `file`
- ATT&CK: `T1497.001`; MBC: `B0009`

```yaml
features:
  - or:
    - string: /VMWare/i
    - string: /VMTools/i
    - string: /vmtoolsd\.exe/i
    # ...many more VMware strings
```
- **Matched:** `string: /VMWare/i` (found `VMware` at `file+0x487292`)
- `/i` makes the regex **case-insensitive**.
- Under `or`, **one match is enough** to trigger the rule.

### Example 2: schedule task via schtasks
- Rule: `schedule-task-via-schtasks.yml`
- Namespace: `persistence/scheduled-tasks`
- Scope: `function` (static) / `thread` (dynamic)
- ATT&CK: `T1053.005`

```yaml
features:
  - and:
    - match: host-interaction/process/create
    - or:
      - and:
        - string: /schtasks/i
        - string: /\/create /i
      - string: /Register-ScheduledTask /i
```
- **Matched:** `schtasks` and `/create` in the same function (at `0x438E25`)
- Because of the top-level `and`, that function must **also** match the `host-interaction/process/create` rule.

### Rule Logic
| Keyword | Meaning |
|---|---|
| `or` | Any one condition is enough |
| `and` | All conditions must match |
| `match` | Requires another rule or namespace to match |
| `/.../i` | Case-insensitive regex |
| `scopes` | Where the rule applies: file, function, thread, etc. |
