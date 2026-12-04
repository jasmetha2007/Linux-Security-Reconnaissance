# Controlled Reconnaissance Lab

## 1. Objective

To build a controlled lab environment and understand basic network information gathering, network analysis and security tools.

## 2. Lab Environment

- Operating System: Windows 11
- Linux Environment: Linux terminal
- Network Analyzer: Wireshark
- Network Scanner: Nmap
- Target: Localhost (127.0.0.1)

## 3. Practical Activities

### Activity 1: Identify Linux User

Command:

```bash
whoami
```

Purpose: Identifies the current Linux user.

### Activity 2: Identify Network Interfaces

Command:

```bash
ip addr
```

Purpose: Displays network interfaces and IP addresses.

### Activity 3: View Network Connections

Command:

```bash
ss -tuln
```

Purpose: Displays listening TCP and UDP sockets.

### Activity 4: Local Network Scan

Command:

```bash
nmap 127.0.0.1
```

Purpose: Examines the local computer for available ports.

### Activity 5: Network Traffic Analysis

1. Open Wireshark.
2. Select your active network interface.
3. Start packet capture.
4. Generate your own DNS traffic.
5. Apply the DNS display filter.
6. Observe packet details.

## 4. Observations

Record the actual results of each activity and attach screenshots.

## 5. Security Precautions

- Use only authorized systems.
- Perform active testing in a controlled environment.
- Protect private network information.
- Do not collect other users' traffic.

## 6. Conclusion

This lab provides practical exposure to Linux networking commands, local network discovery and packet analysis.
## 7. Practical Observations

### Activity 1 – Linux User Identification
Command: `whoami`

Result: The current Linux username was identified as `jasme`.

### Activity 2 – Network Interface Identification
Command: `ip addr`

Result: The system displayed loopback and eth0 network interfaces. The eth0 interface was active.

### Activity 3 – Listening Network Sockets
Command: `ss -tuln`

Result: TCP and UDP socket information was displayed, including DNS-related entries.

### Activity 4 – Nmap
Status: Pending practical execution.

### Activity 5 – Wireshark
Status: Pending practical execution.
### Activity 5 – Wireshark DNS Packet Analysis

**Tool:** Wireshark

**Display Filter:** `dns`

**Observations:**

1. Captured DNS packets from the Wi-Fi interface.
2. Identified DNS query and response packets.
3. Observed A and AAAA DNS record queries.
4. Examined packet source, destination, protocol and length.
5. Understood how DNS requests and responses work.

**Result:**

Successfully captured and analysed DNS traffic using Wireshark.

**Evidence:** Wireshark DNS capture screenshot.
