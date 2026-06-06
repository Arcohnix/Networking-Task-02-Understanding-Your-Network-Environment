# Network Task 02 — Network Devices & IP Addressing

**Author:** Sanket
**Objective:** Understand common network devices, IP addressing concepts, and how data travels within a network.

---

## Part A: Network Devices Research

### Router
- **Purpose:** Connects different networks together and decides where data should go — most commonly joining your home/office LAN to the internet.
- **How it works:** Operates at Layer 3 (Network). It reads the destination IP address of each packet and uses a routing table to forward it along the best path. Home routers also perform NAT (sharing one public IP among many devices) and DHCP (handing out private IPs).
- **Real-world usage:** The home Wi-Fi router that connects all your devices to your ISP; enterprise routers linking branch offices over WAN links.

### Switch
- **Purpose:** Connects multiple devices *within the same local network* and delivers data only to the intended recipient.
- **How it works:** Operates at Layer 2 (Data Link). It learns the MAC address of each connected device, builds a MAC address table, and forwards each frame only to the correct port — avoiding the wasted traffic a hub creates.
- **Real-world usage:** Office LANs connecting PCs, printers, and servers via Ethernet; the backbone of any wired network.

### Hub
- **Purpose:** A basic, "dumb" device used to connect several devices in a LAN.
- **How it works:** Operates at Layer 1 (Physical). It simply repeats any incoming signal out to *every* port, regardless of the intended destination. This causes collisions and wastes bandwidth, and it works in half-duplex.
- **Real-world usage:** Largely obsolete — replaced by switches. Found mainly in old/legacy networks or as a teaching example.

### Access Point (AP)
- **Purpose:** Provides wireless (Wi-Fi) access, letting wireless devices join a wired network.
- **How it works:** Bridges Wi-Fi clients to the wired LAN, converting between radio signals and Ethernet frames (Layer 2). Multiple APs can share one SSID to extend coverage.
- **Real-world usage:** Office and campus Wi-Fi; a home router has a built-in AP, and large buildings add standalone APs for full coverage.

### Firewall
- **Purpose:** A security device or software that monitors and controls traffic entering or leaving a network, blocking anything that violates its rules.
- **How it works:** Inspects packets against a rule set (allow/deny by IP, port, or protocol). Types range from simple stateless packet filters to stateful firewalls (which track connections) and next-gen firewalls (which inspect packet contents).
- **Real-world usage:** Perimeter firewalls protecting corporate networks; host-based firewalls on individual machines (macOS Firewall, Windows Defender Firewall).

### Modem
- **Purpose:** Connects your home network to the ISP by converting signals between your network and the ISP's transmission medium (cable, DSL, or fiber).
- **How it works:** **Mo**dulates and **dem**odulates — it converts the digital data from your network into a form that can travel over the ISP's line, and converts incoming signals back to digital.
- **Real-world usage:** The cable/DSL/fiber modem supplied by your ISP. Often combined with a router into a single "gateway" box (like a home Wi-Fi router-modem combo).

---

## Part B: IP Address Classification

| IP Address | Category | Why |
|---|---|---|
| `192.168.1.10` | **Private** | Falls in `192.168.0.0/16`, a reserved private range. Not routable on the public internet. |
| `10.0.0.5` | **Private** | Falls in `10.0.0.0/8`, the largest reserved private range (used by many corporate/cloud networks). |
| `172.16.5.20` | **Private** | Falls in `172.16.0.0/12` (covers `172.16.x.x`–`172.31.x.x`), a reserved private range. |
| `8.8.8.8` | **Public** | Google Public DNS. Globally unique and routable on the internet. |
| `1.1.1.1` | **Public** | Cloudflare Public DNS. Globally unique and routable on the internet. |
| `192.168.100.1` | **Private** | Falls in `192.168.0.0/16`, a reserved private range (common router gateway address). |

**The three private ranges (RFC 1918):** `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. Anything outside these (and other reserved blocks) is public. Private IPs can be reused inside any local network because they never appear directly on the internet — NAT translates them to a public IP at the router.

---

## Part C: Understanding Your Network

> From my own device (macOS). Screenshots in `/screenshots`.

| Item | Value |
|---|---|
| IPv4 Address | `192.168.1.8` |
| Default Gateway | `192.168.1.1` |
| DNS Server | `192.168.1.1` (router relay) + ISP IPv6 DNS `2401:4900:50:9::7ad`, `2401:4900:50:9::7b5` |

**Answers:**

1. **Which IP range does my device belong to?**
   The `192.168.0.0/16` private range — specifically the `192.168.1.0/24` subnet of my local network.

2. **Is it Public or Private?**
   **Private.** It's a local address assigned by my router; it isn't visible on the internet directly. My traffic reaches the internet through NAT on the router.

3. **What role does my router play in my network?**
   It's the central hub of my home network. It acts as the **default gateway** (the exit to the internet), performs **NAT** (mapping my private IP to the single public IP from Airtel), runs **DHCP** (assigning IPs like `192.168.1.8` to devices), and acts as a **DNS forwarder** (relaying name lookups to Airtel's DNS servers).

4. **What would happen if the DNS server stopped working?**
   I could no longer reach websites by name. Typing `google.com` would fail with a "server not found" error because the name can't be resolved to an IP. The connection itself would still be fine — I could still reach a site by typing its raw IP address directly — but everyday name-based browsing would break, since almost everything relies on DNS.

---

## Part D: Network Communication Flow

See `communication_flow.svg` (or `.png`). What happens when I open `www.google.com`:

```
Your Device → Router → DNS Server → Google Server → Response Back to Device
```

1. **Your Device** — The browser needs the IP behind "www.google.com"; the network routes by IP, not by name, so a lookup must happen first.
2. **Router** — The request leaves the device and reaches the router (default gateway), the exit point of the local network.
3. **DNS Server** — The DNS server looks up the name and returns Google's IP address (e.g. `142.250.134.113`).
4. **Google Server** — Now knowing the IP, the device sends the actual web request across the internet to Google's server.
5. **Response Back to Device** — Google's server replies with the page data, which travels back through the router and renders in the browser.

---

## Part E: Practical Command Exercise

> Commands run on my system (macOS). Output in `command_outputs.txt`, screenshots in `/screenshots`.

**macOS (mine):** `ifconfig` · `nslookup google.com` · `ping google.com`
**Windows:** `ipconfig /all` · `nslookup google.com` · `ping google.com`
**Linux:** `ip addr` · `nslookup google.com` · `ping google.com`

**Answers:**

1. **What IP address did DNS return for Google?**
   `FILL-IN from nslookup` — (when I pinged google.com it resolved to `142.250.134.113`; `nslookup` may return one or more of Google's edge IPs).

2. **Was the ping successful?**
   Yes — 4 packets sent, 4 received, **0% packet loss**, averaging **~28.9 ms** to `142.250.134.113`.

3. **Why is DNS important before communication begins?**
   Devices communicate using IP addresses, not human-readable names. Before any connection can be made, the name (`google.com`) must be translated into an IP. DNS performs that translation — without it, the device wouldn't know *where* to send the request, so communication couldn't even start.

---

## Folder Contents

```
Network_Task_02_Sanket/
├── README.md               <- this file
├── communication_flow.png  <- Part D diagram (or .svg)
├── command_outputs.txt     <- Part E command output
└── screenshots/
    ├── 01_ifconfig.png
    ├── 02_nslookup.png
    └── 03_ping.png
```

> Part of the internship repository — see also `Networking_Task_01_Sanket/`.
