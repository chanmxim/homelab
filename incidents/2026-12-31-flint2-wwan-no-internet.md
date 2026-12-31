# Incident Report: Flint 2 (OpenWrt) Upstream Wi-Fi (`wwan`) Traffic Drop

* **Date:** December 31, 2026
* **Affected Device:** GL.iNet Flint 2 (OpenWrt 25.12.6 / LuCI)
* **Topology:** `Laptop (Ethernet)` $\rightarrow$ `Flint 2 (LAN: 192.168.8.1/24)` $\rightarrow$ `House Router "Wicked Warrior" (Wi-Fi 5GHz / wwan: 192.168.39.200/24)` $\rightarrow$ `Internet`
* **Status:** Resolved

---

## 1. Problem Statement

A laptop connected via Ethernet to the Flint 2 lost internet connectivity and could not ping `1.1.1.1`. The local link to the Flint 2 was healthy, and the Flint 2's 5 GHz Wi-Fi client (`radio1` / `phy1-sta0`) remained associated with the upstream house router (**Wicked Warrior**) with a strong signal (`-60 dBm`) and a valid DHCP lease (`192.168.39.200/24`). However, all outbound internet traffic from both the laptop and OpenWrt itself was silently dropped.

---

## 2. Diagnostic Summary

Troubleshooting was performed hop-by-hop from the inside out:

| Layer | Test Performed | Result | What It Ruled Out |
| :--- | :--- | :--- | :--- |
| **1. Laptop $\rightarrow$ Flint 2** | `ping 192.168.8.1` | **Pass** | Ethernet cable, laptop NIC, Flint 2 LAN port |
| **2. Flint 2 $\rightarrow$ Internet** | LuCI Diagnostics ping `1.1.1.1` | **Fail** | Laptop firewall/DNS (isolated issue to upstream of LAN) |
| **3. Wireless Link** | LuCI **Network $\rightarrow$ Wireless** | **Pass** (`-60 dBm`, `radio1`) | Weak signal, auth failure, or channel mismatch |
| **4. IP & Routing** | **Network $\rightarrow$ Interfaces** & **Status $\rightarrow$ Routing** | **Pass** (`192.168.39.200/24`, default route via `192.168.39.1`) | Missing DHCP lease or LAN/WAN subnet overlap |
| **5. Flint 2 $\rightarrow$ House Router** | LuCI Diagnostics ping `192.168.39.1` | **Pass** | Broken L2/L3 link between routers |
| **6. Outbound Path** | LuCI Traceroute to `1.1.1.1` | **Fail** (`*` for 20 hops) | Silent packet drop leaving local network |
| **7. Upstream Internet** | Phone connected directly to **Wicked Warrior** | **Pass** | ISP outage or total house router failure |
| **8. Deep Isolation** | Switched `wwan` to phone hotspot (`radio0`, 2.4 GHz) | **Pass** (`1.1.1.1` replied) | Corrupted OpenWrt firewall/routing rules |

---

## 3. Root Cause & Resolution

### Root Cause

A stale NAT/ARP session on the upstream house router (**Wicked Warrior**) or a stuck `netifd`/`fw4` state in OpenWrt was silently dropping outbound packets from the Flint 2. Quick `wwan` restarts, MAC spoofing, and router reboots reconnected too quickly to expire the cached session on the house router.

### Resolution

1. Temporarily disabled the **Wicked Warrior** client on `radio1`.
2. Connected `wwan` to a mobile hotspot on `radio0` (2.4 GHz), which forced OpenWrt (`netifd` and `fw4`) to tear down and rebuild its `wwan` routing and NAT tables on a new subnet.
3. Re-enabled **Wicked Warrior** on `radio1` after the house router had time to expire the stale session. Internet access was immediately restored.

---

## 4. Reusable Troubleshooting Playbook

When internet drops in a double-NAT / wireless-repeater setup, isolate hop-by-hop:

1. **Check the local hop:** Ping the Flint 2 (`192.168.8.1`).
2. **Test from the router:** Run `ping 1.1.1.1` in **Network $\rightarrow$ Diagnostics**. If the router succeeds but the laptop fails, check OpenWrt's firewall (`lan => wan`), DHCP, or VPN kill switch.
3. **Check the upstream gateway:** Ping the house router (`192.168.39.1`). If it fails, inspect **Network $\rightarrow$ Wireless** and **Network $\rightarrow$ Interfaces**.
4. **Perform a known-good swap:** Connect `wwan` to a phone hotspot (typically 2.4 GHz / `radio0`). This immediately separates OpenWrt configuration bugs from upstream router blocks or stale sessions.
