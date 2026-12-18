# MailCrypt
Secure mail prototype 
# MailCrypt

**Team:** Team C Dominators  
**Interactive Prototype:** https://www.figma.com/proto/Murb30PI4jELNdjhedyeJH/Email-TLS-Forensics---UI-Design--25-screens-?node-id=153-122&p=f&t=90Xsh5HDdl6LgKdR-1&scaling=scale-down&content-scaling=fixed&page-id=113%3A2&starting-point-node-id=113%3A610&show-proto-sidebar=1

## Problem Statement
How might we help IT security teams catch weak email encryption when auditing bank, campus, or company mail? Today, packet tools only display raw traffic, forcing analysts to inspect SMTP, IMAP, and POP3 sessions by hand. One missed TLS flaw or expired certificate leaves private mail open to interception and downgrade attacks.

## Solution
MailCrypt is a passive tool that audits email encryption without reading private messages. It reads PCAP files to rebuild SMTP, IMAP, and POP3 streams, check STARTTLS upgrades, verify certificates, and test forward secrecy. An AI model flags unusual handshakes, ranks top risks, and explains each alert. Analysts see one grade, track NIST and PCI DSS gaps, and export PDF, HTML, or JSON reports. On an 18,432-session sample capture, it scored 62/100 (Grade C), finding 7 critical flaws, 3 of 47 certificates expired, and 21% without forward secrecy. It runs with zero server downtime; next, we plan to add ServiceNow, Slack alerts, and live capture.

## Tech Stack
- **Prototype / UI:** Figma
- **Planned / Target Architecture:** Python, Scapy / PyShark, OpenSSL / cryptography, scikit-learn, SHAP, FastAPI / Flask, React, Splunk / Elastic SIEM integrations, PDF/HTML/JSON report exports

## UN SDGs
- **SDG 9:** Industry, Innovation and Infrastructure
- **SDG 16:** Peace, Justice and Strong Institutions
