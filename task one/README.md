# Task 1: Local Network Port Scan using Nmap

## 🎯 Objective
To discover open ports on devices in the local network using Nmap and understand the potential security risks from exposed services.

---

## 🛠 Tools Used
- Nmap (Port scanning)
- Windows Command Prompt (ipconfig for IP info)

---

## 🔍 IP Range Scanned
- My IP Address: 192.168.42.165
- Default Gateway: 192.168.42.109
- IP Range: 192.168.42.0/24

---

## 🧪 Scan Commands Used

```bash
nmap -sS 192.168.42.165
nmap -sS 192.168.42.165/24 -oN scan_results.txt
```

---

## 📊 Scan Results

### ✅ Host: 192.168.42.165
| Port | State | Service        |
|------|-------|----------------|
| 135  | open  | msrpc          |
| 139  | open  | netbios-ssn    |
| 445  | open  | microsoft-ds   |
| 8090 | open  | opsmessaging   |

### ✅ Host: 192.168.42.109
| Port | State | Service |
|------|-------|---------|
| 53   | open  | domain  |

---

## ⚠ Security Risk Summary

| IP Address      | Port | Service       | Risk Level | Recommendation                              |
|----------------|------|----------------|------------|----------------------------------------------|
| 192.168.42.165 | 135  | msrpc          | Medium     | Disable DCOM/RPC if not needed               |
| 192.168.42.165 | 139  | netbios-ssn    | High       | Disable file sharing or block on firewall    |
| 192.168.42.165 | 445  | microsoft-ds   | High       | Frequently exploited — block if unused       |
| 192.168.42.165 | 8090 | opsmessaging   | Medium     | Check if used by a service, close if idle    |
| 192.168.42.109 | 53   | domain         | Low        | Likely DNS server — verify if legitimate     |

---

## 📚 Learnings
- Understood how to use Nmap to discover open ports.
- Learned what common services like SMB, DNS, NetBIOS do.
- Identified potential risks in leaving unused ports open.