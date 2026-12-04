# Nmap – Network Mapper

## 1. Introduction

Nmap (Network Mapper) is an open-source tool used for network discovery and security auditing.

## 2. Uses of Nmap

- Network discovery
- Identifying open ports
- Detecting available services
- Understanding network exposure
- Security auditing in authorized environments

## 3. Important Nmap Commands

| Command | Purpose |
|---|---|
| `nmap --version` | Checks the installed Nmap version |
| `nmap -h` | Displays help information |
| `nmap 127.0.0.1` | Examines the local computer |
| `nmap -sV 127.0.0.1` | Identifies services on the local computer |

Only perform scans on your own computer or explicitly authorized lab systems.

## 4. Practical Exercise

Check whether Nmap is installed:

```bash
nmap --version
```

If installed, examine the local computer:

```bash
nmap 127.0.0.1
```

## 5. Learning Outcomes

- Understood the purpose of Nmap.
- Learned basic Nmap commands.
- Understood port and service discovery.
- Learned the importance of authorized scanning.

## 6. Practical Evidence

Add screenshots of the Nmap version and authorized local lab exercise after performing them.
