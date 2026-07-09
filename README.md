<div align="center">

# 🌐 Domain Name System (DNS)

### *The Internet's Phonebook*

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Networking-red?style=for-the-badge)
![DNS](https://img.shields.io/badge/DNS-Network-blue?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner-green?style=for-the-badge)

**Professional DNS Notes for Cybersecurity & Networking**

</div>

---

# 📑 Table of Contents

- What is DNS?
- Why DNS is Important?
- How DNS Works
- DNS Record Types
- DNS Query Types
- DNS Ports
- DNS Attacks
- DNS Tools
- Common Commands
- Quick Revision

---

# 📖 What is DNS?

**DNS (Domain Name System)** is a system that converts a **domain name** into an **IP address**.

Example:

```
google.com
        ↓
142.250.xx.xx
```

Without DNS, users would need to remember IP addresses instead of website names.

---

# 🌍 How DNS Works

```mermaid
flowchart LR

A[User]
-->B[Browser]
-->C[DNS Resolver]
-->D[Root Server]
-->E[TLD Server]
-->F[Authoritative DNS]
-->G[IP Address]
-->H[Website]
```

---

# 📌 Common DNS Records

| Record | Purpose |
|---------|----------|
| A | Maps Domain → IPv4 |
| AAAA | Maps Domain → IPv6 |
| CNAME | Alias Record |
| MX | Mail Server |
| NS | Name Server |
| TXT | Verification |
| PTR | Reverse DNS |
| SOA | Start of Authority |

---

# 🚪 DNS Port

| Protocol | Port |
|----------|------|
| UDP | 53 |
| TCP | 53 |

---

# 🛠️ Common Commands

```bash
nslookup google.com
```

```bash
dig google.com
```

```bash
host google.com
```

---

# 🔐 DNS Attacks

- DNS Spoofing
- DNS Cache Poisoning
- DNS Amplification
- DNS Tunneling

---

# 🛠️ Tools

- dig
- nslookup
- host
- dnsenum
- fierce
- dnsrecon

---

# 📝 Quick Revision

- DNS = Domain Name System
- Port = 53
- A Record = IPv4
- AAAA Record = IPv6
- MX = Mail Server
- CNAME = Alias
- NS = Name Server

---

<div align="center">

⭐ If these notes helped you, consider giving this repository a star!

Made with ❤️ by **Ujjwal Kumar**

</div>
