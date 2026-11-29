# Network Protocol & Packet Analysis (Cisco Packet Tracer)

A hands-on packet-level analysis of core Application, Transport, Network, and Data Link layer protocols using Cisco Packet Tracer Simulation Mode. This repository documents PDU inspection across ARP, DNS, HTTP, SMTP, POP3, and TCP connection lifecycle management.

---

## Repository Contents

| Task | Protocol Focus | Packet Tracer File | Lab Report |
| :--- | :--- | :--- | :--- |
| **Task 01** | DNS & ARP Resolution | [`Task_01_-_DNS__ARP.pkt`](./Task_01_-_DNS__ARP.pkt) | [`Task_01_-_DNS__ARP.pdf`](./Task_01_-_DNS__ARP.pdf) |
| **Task 02** | HTTP, SMTP & POP3 | [`Task_02_-_HTTP__SMTP.pkt`](./Task_02_-_HTTP__SMTP.pkt) | [`Task_02_-_HTTP__SMTP.pdf`](./Task_02_-_HTTP__SMTP.pdf) |
| **Task 03** | TCP Handshake, Flags & Teardown | [`Task_03_-_HTTP__TCP.pkt`](./Task_03_-_HTTP__TCP.pkt) | [`Task_03_-_HTTP__TCP.pdf`](./Task_03_-_HTTP__TCP.pdf) |

---

## Key Technical Findings

### 1. Address Resolution & Name Lookup (ARP & DNS)
* **ARP Broadcast (`FFFF.FFFF.FFFF`):** Resolved the Local DNS Server's IP (`192.168.10.2`) to its MAC address (`000A.4195.6BB4`) before encapsulating Layer 3 traffic.
* **DNS Query/Response:** Translated `www.test.com` into the destination web server IP (`200.20.20.1`) over UDP Port `53`.

### 2. Application Layer Exchanges (HTTP, SMTP & POP3)
* **HTTP (`GET` / `200 OK`):** Captured web requests to `www.bracu.ac.bd` with `Connection: close` headers and `text/html` payloads.
* **Email Delivery (SMTP & POP3):** Verified DNS resolution of `mail.bracu.ac.bd`, outbound email transmission via SMTP, and inbox retrieval via POP3.

### 3. TCP Header & Connection Lifecycle
* **Three-Way Handshake:** Verified `SYN` (`0b00000010`), `SYN + ACK` (`0b00010010`), and data transfer with `PSH + ACK` (`0b00011000`) to push HTTP payloads immediately to the application layer.
* **Sequence & Acknowledgment Tracking:** Validated byte-level tracking (`Seq = 105`, `Ack = 254`) across HTTP requests/responses and graceful teardown via `FIN + ACK` (`0b00010001`).

---

## Simulation Screenshots

### Capture 1
![Simulation Capture 1](./taks2a.png)

### Capture 2
![Simulation Capture 2](./taks2b.png)

### Capture 3
![Simulation Capture 3](./taks2c.png)

---

## How to Run
1. Download any `.pkt` file from this repository.
2. Open it in **Cisco Packet Tracer** and switch to **Simulation Mode** (`Shift + S`).
3. Filter by target protocols (`ARP`, `DNS`, `HTTP`, `SMTP`, `POP3`, `TCP`) and click **Auto Capture / Play** to inspect the PDU layers.