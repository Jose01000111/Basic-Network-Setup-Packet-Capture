# 🛠️ Day 1 – Basic Network Setup & Packet Capture (Network+ Lab)

## 🧰 Tools Used
- 🖥️ Windows 11 Pro
- 🕸️ TP-Link TL-SG105 (Unmanaged Switch)
- 🌐 TP-Link ER707-M2 (Router)
- 📡 Ethernet cable
- 🧪 Wireshark
- 🧮 PowerShell

---

## 🖥️ PC Setup
I checked my IP settings using PowerShell and confirmed my Ethernet adapter was active. I assigned a static IP to stay consistent during my labs. Once that was done, I tested my connection to the router via ping.

<img width="825" height="651" alt="UDsyWfC" src="https://github.com/user-attachments/assets/7b9a3e51-ac35-45e7-8921-84b5e37a80ef" />

---

<img width="760" height="313" alt="Euvwpl2" src="https://github.com/user-attachments/assets/72eaa309-de59-48fb-8208-522feccae1dd" />

---

<img width="1076" height="481" alt="ZwJhESb" src="https://github.com/user-attachments/assets/fa2e9aca-0a8e-4733-82f0-fd9be6867902" />

## 🔌 Hardware Setup
I physically connected my PC and router into the unmanaged switch. The switch powered on with no config needed. Everything was wired and confirmed for link lights.

<img width="849" height="330" alt="gs5THv6" src="https://github.com/user-attachments/assets/7ffad51b-d8e8-4dca-8909-a69fc61720ef" />

---

## 📡 Connectivity Test
I pinged the router at `192.168.0.1` to test basic Layer 3 connectivity. I received replies, confirming the route between PC and router was working.

<img width="651" height="249" alt="FeNNQjv" src="https://github.com/user-attachments/assets/0e8158ea-2592-4031-a9c4-bb935e3fbc75" />

---

## 🧪 Packet Capture (Wireshark)
I launched Wireshark and captured traffic using the filter: `arp || icmp`. While the capture was running, I ran the ping again to see ARP resolution and ICMP traffic. Saved the capture as `Day1-arp-icmp.pcapng`.

<img width="666" height="457" alt="9uidrX7" src="https://github.com/user-attachments/assets/c23a7c83-4065-4353-b2d8-cec14d2cd1a3" />

---

## 🧠 Network+ Notes – What I Learned

- 🧱 Learned how unmanaged switches allow basic Layer 2 communication.
- 🌍 Identified default gateway using PowerShell (`IPv4DefaultGateway`).
- 🎯 Saw ARP broadcast and ICMP reply traffic in real-time.
- 🛠️ Practiced assigning a static IP and verifying network connectivity.
- 🧪 Understood how Wireshark can document basic traffic patterns like ARP and ping.
- 🧩 Reinforced understanding of IP configuration, subnet mask, and gateways.


