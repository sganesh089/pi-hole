# pi-hole
Installation guide


Absolutely — here’s a **clean, professional GitHub README** you can directly copy-paste into your repo.
It documents **your full journey**, issues faced, and how you resolved them — perfect for future reference or showcasing your work.

---

# 🛠️ Home Lab Project – Ubuntu Server & Pi-hole Setup on Thin Client

## Overview

This project documents the end-to-end setup of a **lightweight Ubuntu Server on an HP Thin Client**, converting it into a **network-wide DNS filtering solution using Pi-hole**.
The goal was to build a **low-power home DNS server** suitable for ad-blocking, privacy control, and learning Linux networking fundamentals.

---

## 🔧 Hardware & Environment

* **Device:** HP Thin Client (T530)
* **Storage:** ~8GB internal flash
* **Network:** Ethernet (LAN)
* **OS:** Ubuntu Server (Minimal)
* **Use case:** DNS filtering, local network services, learning Linux networking

---

## 🧱 Initial Challenges Faced

### 1. No Network Connectivity After Install

* System booted successfully but had **no internet access**
* `ip a` showed interfaces but no IP assigned
* `dhclient` was not installed by default

**Fix:**

```bash
sudo apt update
sudo apt install isc-dhcp-client
sudo dhclient enp1s0
```

---

### 2. Network Interface Down

The Ethernet interface was detected but not active.

**Fix:**

```bash
sudo ip link set enp1s0 up
```

Then confirmed connectivity using:

```bash
ip a
ip route
```

---

### 3. DNS Resolution Errors

Errors such as:

```
Temporary failure resolving 'archive.ubuntu.com'
```

**Fix:**
Set DNS manually:

```bash
sudo nano /etc/resolv.conf
```

Add:

```
nameserver 8.8.8.8
nameserver 1.1.1.1
```

---

### 4. Installing Pi-hole Failed Initially

Errors:

```
Unable to install Pi-hole dependency package
```

Resolved after:

* Fixing DNS
* Installing missing packages
* Re-running installer

```bash
curl -sSL https://install.pi-hole.net | bash
```

---

## ✅ Pi-hole Status (Working)

```text
✔ FTL running
✔ DNS service active (UDP/TCP 53)
✔ Web interface accessible
✔ Blocking enabled
```

Verified with:

```bash
pihole status
```

---

## 🔐 Security & Network Notes

* Pi-hole running on **static IP**
* Admin interface accessible only from LAN
* Ideal setup for:

  * Home DNS filtering
  * Ad & tracker blocking
  * Testing DNS policies
  * Learning networking fundamentals

---

## 📌 Key Learnings

* Understanding Linux networking (interfaces, DHCP, DNS)
* Debugging connectivity issues on minimal OS installs
* Configuring Pi-hole from scratch
* Importance of static IPs for infrastructure services
* Real-world troubleshooting skills beyond tutorials

---

## 📚 Future Enhancements

* Add **Unbound** for recursive DNS
* Configure **VPN (WireGuard)** for remote DNS filtering
* Add **monitoring dashboard**
* Integrate with **AdGuard / DNS-over-HTTPS**
* Harden firewall rules (UFW)

---

## 📸 Screenshots

*(Add screenshots of terminal output, Pi-hole dashboard, and network setup here)*

---

## 🧠 Summary

This project provided hands-on experience in:

* Linux system administration
* Networking fundamentals
* DNS infrastructure
* Home lab design
* Troubleshooting real-world issues

It serves as a foundation for future work in **network security, DevOps, and infrastructure engineering**.

---


