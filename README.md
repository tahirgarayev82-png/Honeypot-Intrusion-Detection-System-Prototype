# Honeypot-Intrusion-Detection-System-Prototype

# Advanced Honeypot / Intrusion Detection Prototype

Features:

- TCP Honeypot: multiple ports (SSH 2222, FTP 2121)
- HTTP Honeypot: simple page + POST logging
- Logs all connections (IP, port, payload, service) in JSON
- Analytics CSV: top IPs and number of attempts
- Safe demo mode (--demo) for localhost only

## Usage

```bash
python3 honeypot.py --demo

---

## Connect via TCP: telnet 127.0.0.1 2222

Visit HTTP: http://127.0.0.1:8080

Check logs: logs/connections.json and logs/analytics.csv

Configuration

Change TCP_PORTS and HTTP_PORT in honeypot.py

Add more services or monitoring integrations for portfolio

Logs automatically update JSON + CSV for analytics
