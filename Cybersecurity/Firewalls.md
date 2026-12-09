## Types of Firewalls

Firewalls can operate at different OSI layers and have different ways of inspecting network traffic.

| Firewall | OSI Layer | Main purpose |
|---|---|---|
| Stateless | Layer 3 and 4 | Filters each packet independently using predefined rules. |
| Stateful | Layer 3 and 4 | Tracks previous connections using a state table. |
| Proxy | Layer 7 | Acts as an intermediary and inspects traffic contents. |
| Next-Generation (NGFW) | Layers 3–7 | Provides advanced traffic inspection and threat protection. |

### 1. Stateless Firewall
- Checks each packet against predefined rules.
- Does not remember previous connections.
- Fast, but cannot make decisions based on connection history.

### 2. Stateful Firewall
- Tracks active connections using a state table.
- Makes decisions based on previous connection activity.
- Provides more context than a stateless firewall.

### 3. Proxy Firewall
- Acts as an intermediary between a private network and the Internet.
- Inspects packet contents.
- Can provide content filtering and application control.
- Can hide internal IP addresses from external servers.

### 4. Next-Generation Firewall (NGFW)
- Provides advanced traffic inspection.
- Uses Deep Packet Inspection (DPI).
- Can include an Intrusion Prevention System (IPS).
- Can identify suspicious activity using threat intelligence and heuristic analysis.
- May decrypt and inspect SSL/TLS traffic.

### Key Terms
- **State table:** Stores information about network connections.
- **Proxy:** An intermediary between a client and another server.
- **DPI (Deep Packet Inspection):** Examines packet contents, not just basic packet headers.
- **IPS (Intrusion Prevention System):** Detects and blocks potentially malicious network activity.

## Firewall Rules

Firewall rules are instructions that control which network traffic is allowed, blocked or redirected.

### Components of a Firewall Rule

| Component | Description |
|---|---|
| Source address | IP address sending the traffic. |
| Destination address | IP address receiving the traffic. |
| Port | Port used for communication. |
| Protocol | Protocol used, such as TCP or UDP. |
| Action | What happens to the traffic. |
| Direction | Whether the rule applies to inbound or outbound traffic. |

### Types of Actions

- **Allow:** Permits specified network traffic.
- **Deny:** Blocks specified network traffic.
- **Forward:** Redirects traffic to another destination or network segment.

Examples:
- Allow outbound HTTP traffic using TCP port 80.
- Deny inbound SSH traffic using TCP port 22.
- Forward incoming HTTP traffic to an internal web server.

### Direction of Firewall Rules

- **Inbound:** Controls incoming traffic to a device or network.
- **Outbound:** Controls outgoing traffic from a device or network.
- **Forward:** Redirects traffic to another destination.

### Key Terms
- **SSH:** Secure Shell, commonly uses TCP port 22.
- **HTTP:** Hypertext Transfer Protocol, commonly uses TCP port 80.
- **SMTP:** Simple Mail Transfer Protocol, commonly uses TCP port 25.

## Windows Defender Firewall

Windows Defender Firewall is a built-in Windows security feature that controls incoming and outgoing network traffic.

### Network Profiles

- **Private:** Used for trusted networks, such as home networks.
- **Public:** Used for untrusted networks, such as cafés and public Wi-Fi.

Windows Firewall can have different settings for each profile.

### Custom Firewall Rules

Custom rules allow administrators to control specific network traffic.

Example: Blocking incoming HTTP traffic.

| Setting | Configuration |
|---|---|
| Rule type | Custom |
| Program | All programs |
| Protocol | TCP |
| Local port | 80 |
| Remote port | All Ports |
| Action | Block the connection |
| Direction | Inbound |
| Profile | All profiles |
| Rule name | Block Inbound HTTP |

### Testing the Rule

- Before enabling the rule, the website is accessible from the AttackBox.
- After enabling the rule, the AttackBox connection times out.
- The website can still load inside the Windows VM because the request stays within the machine.
- Disabling the rule restores access from the AttackBox.

### Important Points

- **Inbound rules:** Control incoming traffic.
- **Outbound rules:** Control outgoing traffic.
- **TCP port 80:** Commonly used by HTTP.
- **TCP port 3389:** Commonly used by Remote Desktop Protocol (RDP).
- Blocking RDP can disconnect a remote desktop session.

# Linux Firewalls – TryHackMe

## 1. Netfilter

Netfilter is a framework built into the Linux operating system that provides core firewall functionality.

It handles:
- Packet filtering
- Network Address Translation (NAT)
- Connection tracking

### Common Netfilter utilities

| Utility | Description |
|---|---|
| iptables | Manages firewall rules to allow or block network traffic. |
| nftables | Modern successor to iptables, with enhanced filtering capabilities. |
| firewalld | Manages firewall rules using predefined network zones. |
| ufw | Uncomplicated Firewall; a beginner-friendly interface for managing firewall rules. |

## 2. UFW (Uncomplicated Firewall)

UFW simplifies firewall management on Linux by providing easy commands instead of requiring complex iptables syntax.

### Checking firewall status

```bash
sudo ufw status
```

Displays whether the firewall is active or inactive.

### Enabling the firewall

```bash
sudo ufw enable
```

Enables the firewall and configures it to start automatically.

### Disabling the firewall

```bash
sudo ufw disable
```

Turns off the firewall.

### Allowing outgoing traffic

```bash
sudo ufw default allow outgoing
```

Sets the default outgoing traffic policy to allow.

### Blocking incoming SSH traffic

```bash
sudo ufw deny 22/tcp
```

Blocks incoming TCP connections on port 22 (SSH).

Command breakdown:
- `sudo` – Runs the command with administrator privileges.
- `ufw` – Uses the Uncomplicated Firewall.
- `deny` – Blocks traffic.
- `22` – SSH port.
- `tcp` – Transport protocol.

## 3. Viewing Firewall Rules

```bash
sudo ufw status numbered
```

Displays active firewall rules in numbered order.

Example output:

```text
To                         Action      From
--                         ------      ----
[1] 22/tcp                  DENY IN     Anywhere
[2] 22/tcp (v6)             DENY IN     Anywhere (v6)
```

Explanation:
- `DENY IN` – Blocks incoming connections.
- `Anywhere` – Applies to connections from any IP address.
- `(v6)` – Applies to IPv6 traffic.

## 4. Deleting Firewall Rules

```bash
sudo ufw delete 2
```

Deletes firewall rule number 2.

UFW asks for confirmation:

```text
Proceed with operation (y|n)?
```

Enter `y` to confirm.

**Important:** Always check the numbered rules before deleting one, as deleting a rule changes the numbering.

## 5. Incoming vs Outgoing Traffic

| Traffic | Meaning | Example |
|---|---|---|
| Incoming | Traffic entering your machine. | Another computer connecting to your Linux machine through SSH. |
| Outgoing | Traffic leaving your machine. | Your Linux machine accessing a website. |

## 6. Important Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `sudo ufw status` | Check firewall status |
| `sudo ufw enable` | Enable firewall |
| `sudo ufw disable` | Disable firewall |
| `sudo ufw default allow outgoing` | Allow outgoing traffic by default |
| `sudo ufw deny 22/tcp` | Block incoming SSH traffic |
| `sudo ufw status numbered` | List numbered firewall rules |
| `sudo ufw delete 2` | Delete rule number 2 |

## Key Takeaways

- Netfilter is the underlying Linux packet-filtering framework.
- iptables and nftables are firewall management utilities.
- UFW stands for Uncomplicated Firewall.
- SSH uses TCP port 22.
- `allow` permits traffic, while `deny` blocks traffic.
- Incoming traffic enters your machine; outgoing traffic leaves it.
- UFW makes firewall management easier for beginners.
