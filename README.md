# AegisNet

**Network security monitoring for schools and organisations**

AegisNet watches the traffic on a local network, spots suspicious behaviour as it happens and shows everything on a live web dashboard. It was built for schools, hospitals, offices and other organisations that need to know what is happening on their network but can't afford, or don't have the staff to run, enterprise tools.

It started as a group project at the Management Training and Advisory Centre (MTAC), Kampala, as part of the Diploma in Computing and Information Systems.

> The source code for this project is private. This page describes what the system does and how it works. Code walkthroughs are available on request.

---

## The problem

Many organisations have no idea what is connected to their network or what that traffic is doing. A student running a port scanner, someone repeatedly guessing the password to a server, or an unknown device sitting on the Wi-Fi can all go unnoticed for weeks. Commercial intrusion detection tools exist, but they are expensive and complicated to set up and read.

AegisNet aims to give an administrator the same basic visibility through a simple dashboard they can open in a browser.

## How it works

**1. Listening to the network**
AegisNet runs on a machine connected to the network and captures the packets passing through it. For each packet it records where it came from, where it was going, the protocol and its size, and saves this to a database.

**2. Checking for threats**
Every packet is passed through a detection engine that looks for patterns of attack rather than single events. It watches for three kinds:

- **Port scanning.** If one address tries to reach many different ports on the network within a few seconds, that usually means someone is probing for weaknesses. AegisNet flags it as a high-severity alert.
- **Brute force attempts.** If one address keeps connecting to a login service, such as remote desktop, SSH or a database, many times in a short window, it is likely guessing passwords. This is flagged as critical.
- **Traffic floods.** If one address suddenly sends an unusually large number of packets in a few seconds, it could be trying to overwhelm the network, the pattern behind denial-of-service attacks.

The limits for each (how many attempts or packets, over how many seconds) can be adjusted from the settings page, so an administrator can make the system stricter or more relaxed to suit their network.

**3. Finding devices**
The system scans the network to discover every connected device, recording its IP address, MAC address and when it was first and last seen. Devices can be given friendly names, such as "Library PC 3", so the list makes sense to a non-technical user.

**4. Alerting**
When a threat is detected, it appears on the dashboard immediately and an email alert is sent to the administrator with the type of attack, the address it came from and how serious it is.

**5. Responding**
From the dashboard, an administrator can block a suspicious address with one click. AegisNet can apply the block on the computer's own firewall and, where configured, directly on the router. It supports MikroTik, TP-Link, Huawei and Cisco devices.

## Main features

- Live dashboard with real-time packet feed, charts, alerts and device list
- Intrusion detection for port scans, brute force attempts and traffic floods
- Automatic device discovery
- Interactive network map showing how devices connect to the gateway
- One-click IP blocking, with router integration
- Email alerts when threats are detected
- System health panel showing CPU, memory, disk and network usage
- Multiple admin accounts with roles
- Downloadable PDF security reports
- CSV export of packets, devices, alerts and blocked addresses
- Works on phones and tablets as well as computers

## Built with

| Area | Tools |
|---|---|
| Backend | Python, Flask, Flask-SocketIO |
| Packet capture | Scapy, Npcap |
| Device scanning | Nmap (python-nmap) |
| Database | MySQL |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Charts | Chart.js |
| Reports | ReportLab |
| System monitoring | psutil |

## Screenshots

The screenshots below were taken with sample data, so the devices, addresses and alerts shown are examples rather than a real network.

**Landing page**

![AegisNet landing page](screenshots/landing.png)

**Dashboard.** Packet, device and alert totals, plus a live view of the server's health.

![AegisNet dashboard](screenshots/dashboard.png)

**Live packet feed, security alerts and connected devices**

![Packet feed, alerts and devices](screenshots/dashboard-tables.png)

**Network map.** Every device linked to the gateway, with blocked devices shown in red.

![AegisNet network map](screenshots/network-map.png)

**Settings.** Detection limits for each type of threat can be tuned here.

![AegisNet settings](screenshots/settings.png)

## What I learned

Working on AegisNet taught me how network traffic actually behaves at packet level, how to turn a security idea such as "too many attempts in too short a time" into working detection rules, and how to present technical information so that someone without a networking background can act on it.

---

**Mubiru Hamza Ryan** · Kampala, Uganda · hamzaryan85@gmail.com
