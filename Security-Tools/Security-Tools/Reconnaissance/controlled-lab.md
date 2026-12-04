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
