# Wireshark Display Filter Cheat Sheet

## 1. What is Wireshark?
Wireshark is a network protocol analyser used to capture and investigate network traffic across a network interface or from saved packet capture files.

## 2. What is a PCAP?
A PCAP (Packet Capture) file is a digital recording of network packets—including timestamps, source/destination addresses, protocols, and payloads—that can be opened and analysed later using tools like Wireshark and NetworkMiner.

## 3. Basic Display Filters

| Filter | Purpose |
|---|---|
| `dns` | Displays DNS (Domain Name System) traffic |
| `http` | Displays HTTP web traffic |
| `http.request` | Displays outgoing HTTP requests (such as `GET` or `POST`) |
| `tcp` | Displays TCP transport packets |
| `udp` | Displays UDP transport packets |
| `ip.addr == 145.254.160.237` | Displays packets involving a specific IP address (`145.254.160.237` from `http.cap`) |

## 4. What I Practised
- Installed Wireshark with Npcap support for packet capture and analysis.
- Downloaded and opened the `http.cap` sample PCAP file from the Wireshark SampleCaptures repository.
- Explored Wireshark's three main interface panes: Packet List (top), Packet Details (middle), and Packet Bytes (bottom).
- Practised applying and clearing six display filters (`dns`, `http`, `http.request`, `tcp`, `udp`, and `ip.addr == 145.254.160.237`).
- Opened the same `http.cap` file in NetworkMiner and inspected its Hosts, Sessions, Files, and DNS tabs.

## 5. What I Learned
1. **Packets tell the full story of a network conversation:** Every web visit breaks down into structured layers—Ethernet, IP, TCP, and application protocols like HTTP—that can be inspected individually in Wireshark.
2. **Display filters cut through traffic noise quickly:** Typing a filter like `http.request` isolates specific actions without deleting packets, and the green/red bar immediately shows whether filter syntax is valid.
3. **Different HTTP methods serve distinct purposes:** `GET` requests fetch webpages or files, `POST` requests submit data in the request body, and `HEAD` requests retrieve only response headers without the content body.
4. **Wireshark and NetworkMiner complement each other:** Wireshark excels at deep, packet-by-packet protocol inspection, whereas NetworkMiner automatically groups traffic into hosts, sessions, and carved files for fast triage.
5. **Sample PCAPs make safe lab practice possible:** Using pre-recorded captures like `http.cap` lets analysts practice traffic investigation and filter syntax cleanly before analyzing live network captures.

## 6. Problems Faced
- Learning to distinguish between Wireshark's display filter syntax (which uses `==`, such as `ip.addr == 145.254.160.237`) and NetworkMiner's tab-based keyword filtering, as well as understanding why `dns` and `udp` returned zero packets in a pure TCP/HTTP sample capture (`http.cap`).