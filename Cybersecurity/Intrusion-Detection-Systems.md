

1. What is an Intrusion Detection System (IDS)?

An Intrusion Detection System (IDS) is a security solution that monitors network traffic or system activity to identify suspicious behaviour, potential attacks and security threats.

An IDS detects potentially malicious activity and generates alerts so security analysts can investigate.

Why do we need an IDS?

A firewall protects a network by checking incoming and outgoing traffic against predefined rules.

However, an attacker might bypass the firewall by using a legitimate-looking connection.

An IDS provides another layer of security by monitoring activity after a connection has been established.

Example:

Firewall: Acts as a gatekeeper, checking who enters and leaves a building.

IDS: Acts like surveillance cameras, monitoring activity inside the building and identifying suspicious behaviour.

2. Types of IDS

There are two main types of IDS based on deployment:

Network-based IDS (NIDS)

A Network Intrusion Detection System monitors network traffic to identify suspicious or malicious activity.

Monitors traffic across multiple hosts.

Provides a centralised view of network activity.

Detects suspicious communication and potential network attacks.

Host-based IDS (HIDS)

A Host Intrusion Detection System is installed individually on computers or servers.

Monitors activity on a particular host.

Provides detailed visibility of system activity.

Can detect suspicious file modifications and processes.

Can be resource-intensive and difficult to manage across large networks.

3. IDS Deployment Modes

IDS solutions can be categorised by where they are deployed.

Type

Description

Main focus

HIDS

Installed individually on hosts.

Individual computer or server

NIDS

Monitors traffic across a network.

Entire network

4. IDS Detection Modes

Signature-Based IDS

A signature-based IDS detects threats by comparing activity against known attack patterns (signatures) stored in its database.

How it works:

An attack occurs and its pattern is identified.

The attack signature is stored in a database.

The IDS monitors activity.

If traffic matches a known signature, an alert is generated.

Advantages:

Effective at detecting known threats.

Can detect recognised attacks quickly.

Detection is based on known attack patterns.

Disadvantages:

Cannot reliably detect zero-day attacks without an existing signature.

Depends on an up-to-date signature database.

May miss previously unseen threats.

Example: Snort is a popular signature-based IDS.

Anomaly-Based IDS

An anomaly-based IDS learns the normal behaviour of a network or system, known as a baseline.

It generates alerts when activity deviates from the established baseline.

How it works:

The IDS learns normal network or system behaviour.

It establishes a baseline.

It continuously monitors activity.

Unusual behaviour is detected and an alert is generated.

Advantages:

Can identify previously unseen threats.

Can detect potential zero-day attacks.

Does not rely entirely on known attack signatures.

Disadvantages:

Can generate false positives.

Legitimate activity may sometimes appear suspicious.

Requires fine-tuning to improve detection accuracy.

Key term:

False Positive – When legitimate activity is incorrectly identified as malicious.

Hybrid IDS

A hybrid IDS combines signature-based and anomaly-based detection methods.

It uses both known attack signatures and abnormal behaviour detection.

How it works:

Known threats are detected using signatures.

New or unknown threats can be identified through unusual behaviour.

Combines the strengths of both detection approaches.

Advantages:

Can detect known and potentially unknown threats.

Provides multiple detection methods.

Offers broader threat detection capabilities.

Disadvantages:

Can require more processing resources.

May be more complex to configure and manage.

5. Comparing IDS Detection Modes

Detection mode

Detection method

Zero-day detection

Signature-based

Known attack signatures

Limited

Anomaly-based

Deviations from normal behaviour

Yes, potentially

Hybrid

Combines signatures and anomalies

Yes, potentially

6. Important Cybersecurity Terms

Term

Meaning

Signature

A recognisable pattern associated with a known attack.

Zero-day attack

An attack exploiting a vulnerability before a fix or effective detection signature is available.

Baseline

The normal behaviour of a network or system.

Anomaly

Activity that deviates from normal behaviour.

False positive

Legitimate activity incorrectly flagged as malicious.

False negative

Malicious activity that is incorrectly identified as legitimate.

7. Key Takeaways

IDS can be categorised by deployment mode and detection mode.

HIDS monitors individual hosts.

NIDS monitors network traffic across multiple hosts.

Signature-based IDS detects known threats using stored signatures.

Anomaly-based IDS identifies unusual activity by comparing it against a baseline.

Signature-based detection has limitations when dealing with zero-day attacks.

Anomaly-based detection can generate false positives.

Hybrid IDS combines signature-based and anomaly-based detection.

# Intrusion Detection Systems (IDS) – TryHackMe

## 8. Introduction to Snort

Snort is a widely used open-source Intrusion Detection System (IDS), originally developed in 1998.

It monitors network traffic and identifies potentially malicious activity using rules.

### How Snort works

- Snort uses rule files to identify suspicious network traffic.
- Built-in rule files contain signatures of known attacks.
- Custom rules can be created to detect specific types of network traffic.
- Built-in rules can be disabled if they are unnecessary or unsuitable for a particular network.

### Built-in Rules vs Custom Rules

| Rule type | Description |
|---|---|
| Built-in rules | Pre-installed rules that detect known attack patterns. |
| Custom rules | Rules created by administrators to detect specific traffic or threats. |

Custom rules allow administrators to configure Snort according to their network security requirements.

## 9. Modes of Snort

Snort has three main operating modes:

### 1. Packet Sniffer Mode

Packet sniffer mode captures and displays network packets without performing security analysis or intrusion detection.

**Purpose:**
- View network traffic.
- Monitor packet activity.
- Troubleshoot network problems.
- Display traffic on the console or save it to a file.

**Example:**

A network administrator notices performance issues and uses Snort's packet sniffer mode to inspect network traffic and troubleshoot the problem.

### 2. Packet Logging Mode

Packet logging mode captures and stores network traffic for later analysis.

Traffic can be saved in PCAP (Packet Capture) format.

**Purpose:**
- Record network traffic.
- Store packet captures for investigations.
- Analyse previous network activity.
- Support digital forensics and incident investigations.

**Example:**

A security team investigates a previous network attack. They use Snort's packet logging mode to capture traffic and help identify what happened.

### 3. Network Intrusion Detection System (NIDS) Mode

NIDS mode is Snort's primary IDS functionality.

It monitors network traffic in real time and applies its rule files to identify suspicious activity.

**How it works:**
1. Snort monitors network traffic.
2. It compares traffic against its configured rules.
3. If traffic matches a rule, Snort generates an alert.
4. Security analysts investigate the alert.

**Purpose:**
- Detect known attack patterns.
- Monitor network traffic in real time.
- Generate security alerts.
- Help security teams identify potential threats.

**Example:**

A SOC team uses Snort NIDS mode to monitor network traffic and identify suspicious connections or known attack patterns.

## 10. Comparing Snort Modes

| Mode | Main purpose | Example use |
|---|---|---|
| Packet sniffer | Capture and display packets | Network troubleshooting |
| Packet logging | Capture and save traffic | Forensic investigation |
| NIDS | Detect suspicious traffic and generate alerts | Security monitoring |

## 11. Important Terms

| Term | Meaning |
|---|---|
| Snort | Open-source network security tool used for traffic monitoring and intrusion detection. |
| PCAP | Standard file format used to store captured network packets. |
| Rule files | Files containing rules used by Snort to identify network traffic patterns. |
| Built-in rules | Pre-installed detection rules. |
| Custom rules | User-created detection rules. |
| Alert | Notification generated when traffic matches a detection rule. |

## 12. Key Takeaways

- Snort is an open-source IDS developed in 1998.
- Snort uses rules to identify potentially malicious network traffic.
- Built-in rules detect known attack patterns.
- Custom rules allow administrators to detect specific traffic.
- Packet sniffer mode displays network packets.
- Packet logging mode saves captured traffic in PCAP format.
- NIDS mode monitors traffic in real time and generates alerts.
- NIDS mode provides Snort's main intrusion detection functionality.

## 11. Snort Configuration and Network Interfaces

During Snort installation, you must configure the network interface and network range that Snort will monitor.

### Network Interface

A network interface is the connection through which a device sends and receives network traffic.

Snort can normally capture traffic intended for its host.

### Promiscuous Mode

Promiscuous mode allows a network interface to capture packets that are not necessarily addressed to that host.

It is useful when monitoring traffic across a network rather than only traffic intended for the local machine.

## 12. Snort Directory and Configuration Files

Snort configuration files and rule files are stored in a directory.

On the TryHackMe machine:

```bash
/etc/snort
```

To list its contents:

```bash
ls /etc/snort
```

### Important files and folders

| File/folder | Purpose |
|---|---|
| `snort.lua` | Main Snort 3 configuration file. |
| `rules/` | Contains Snort rule files. |
| `local.rules` | Used for custom detection rules in this lab. |
| `classification.config` | Contains rule classification information. |
| `reference.config` | Contains reference information used by rules. |
| `threshold.conf` | Contains alert threshold configurations. |

**Important:** Snort 3 configuration locations can vary depending on the installation. The `-c` option specifies the configuration file to load.

## 13. Snort Rule Format

Snort uses a specific format to create detection rules.

### Example rule

```text
alert icmp any any -> $HOME_NET any (msg:"Ping Detected"; sid:10001; rev:1;)
```

### Rule components

| Component | Meaning |
|---|---|
| Action | Specifies what happens when the rule matches. |
| Protocol | Network protocol being monitored. |
| Source IP | IP address from which traffic originates. |
| Source port | Port from which traffic originates. |
| Direction | Direction in which traffic travels. |
| Destination IP | IP address receiving the traffic. |
| Destination port | Port receiving the traffic. |
| Metadata | Additional information about the rule. |

### Understanding the example

- `alert` – Generate an alert when the rule matches.
- `icmp` – Monitor ICMP traffic, commonly used by ping.
- `any` – Any source IP address.
- `any` – Any source port.
- `->` – Traffic direction.
- `$HOME_NET` – Variable representing the network range configured in Snort.
- `any` – Any destination port.

### Rule Metadata

Metadata is written inside parentheses at the end of the rule.

| Component | Meaning |
|---|---|
| `msg` | Message displayed when the rule triggers. |
| `sid` | Signature ID; uniquely identifies the rule. |
| `rev` | Revision number of the rule. |

Example:

```text
(msg:"Ping Detected"; sid:10001; rev:1;)
```

- `msg` = Ping Detected.
- `sid` = 10001.
- `rev` = 1.

**Important:** Every rule should have a unique SID. Increase the revision number when modifying a rule.

## 14. Creating a Custom Snort Rule

In this TryHackMe lab, we create a custom rule to detect ICMP traffic sent to the loopback IP address.

### Step 1 – Open the custom rules file

```bash
sudo nano /etc/snort/rules/local.rules
```

### Step 2 – Add the custom rule

Add the following rule after the existing rules:

```text
alert icmp any any -> 127.0.0.1 any (msg:"Loopback Ping Detected"; sid:10003; rev:1;)
```

### Understanding the custom rule

| Component | Value | Meaning |
|---|---|---|
| Action | `alert` | Generate an alert. |
| Protocol | `icmp` | Monitor ICMP traffic. |
| Source IP | `any` | Any source IP. |
| Source port | `any` | Any source port. |
| Direction | `->` | Traffic going towards the destination. |
| Destination IP | `127.0.0.1` | Loopback address. |
| Destination port | `any` | Any destination port. |
| Message | `Loopback Ping Detected` | Alert message. |
| SID | `10003` | Unique rule identifier. |
| Revision | `1` | First revision. |

### Step 3 – Save the rule

In Nano:

1. Press `CTRL + X`.
2. Press `Y` to confirm saving.
3. Press `Enter` to confirm the filename.

**Important:** Do not delete the existing rules in `local.rules`. They are needed for later tasks.

## 15. Testing the Custom Snort Rule

### Step 1 – Run Snort

```bash
sudo snort -q -l /var/log/snort -i lo -A alert_fast -c /etc/snort/snort.lua
```

### Command breakdown

| Option | Meaning |
|---|---|
| `sudo` | Run with administrator privileges. |
| `snort` | Launch Snort. |
| `-q` | Quiet mode; reduces extra output. |
| `-l /var/log/snort` | Specifies the log directory. |
| `-i lo` | Monitors the loopback network interface. |
| `-A alert_fast` | Displays alerts in fast format. |
| `-c /etc/snort/snort.lua` | Specifies the Snort configuration file. |

**Note:** If your loopback interface is not called `lo`, replace it with the correct interface name.

### Step 2 – Generate ICMP traffic

Open another terminal and run:

```bash
ping 127.0.0.1
```

This sends ICMP packets to the machine's own loopback address.

### Step 3 – Observe the alerts

Snort should generate alerts similar to:

```text
"Loopback Ping Detected"
{ICMP} 127.0.0.1 -> 127.0.0.1
```

This confirms that the custom rule is detecting the ICMP traffic.

Press `CTRL + C` in the Snort terminal to stop monitoring.

## 16. Running Snort on PCAP Files

Snort can also analyse previously captured network traffic stored in PCAP files.

This is useful for digital forensics and investigating previous network attacks.

### Command

```bash
sudo snort -q -l /var/log/snort -r Task.pcap -A alert_fast -c /etc/snort/snort.lua
```

### Command breakdown

| Option | Meaning |
|---|---|
| `sudo` | Run with administrator privileges. |
| `snort` | Launch Snort. |
| `-q` | Quiet mode. |
| `-l /var/log/snort` | Specifies the log directory. |
| `-r Task.pcap` | Reads an existing PCAP file. |
| `-A alert_fast` | Displays alerts in fast format. |
| `-c /etc/snort/snort.lua` | Specifies the configuration file. |

Replace `Task.pcap` with the path to the PCAP file you want to analyse.

### Why analyse PCAP files?

- Investigate previous network attacks.
- Identify suspicious network traffic.
- Review historical packet captures.
- Support forensic investigations.
- Identify traffic matching Snort detection rules.

## 17. Important Snort Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `ls /etc/snort` | List Snort directory contents. |
| `sudo nano /etc/snort/rules/local.rules` | Edit custom rules. |
| `ping 127.0.0.1` | Generate ICMP traffic to loopback. |
| `sudo snort -q -l /var/log/snort -i lo -A alert_fast -c /etc/snort/snort.lua` | Run Snort on a live interface. |
| `sudo snort -q -l /var/log/snort -r Task.pcap -A alert_fast -c /etc/snort/snort.lua` | Analyse a PCAP file. |

## 18. Key Takeaways

- Snort requires a network interface and network range to monitor.
- Promiscuous mode allows an interface to capture traffic not specifically addressed to its host.
- `snort.lua` is the main Snort 3 configuration file.
- Custom detection rules can be added to `local.rules`.
- Snort rules contain an action, protocol, source, destination and metadata.
- `sid` identifies a rule, while `rev` tracks its revision.
- ICMP is commonly used by the ping command.
- `127.0.0.1` is the loopback IP address.
- Snort can monitor live network traffic and analyse historical PCAP files.
