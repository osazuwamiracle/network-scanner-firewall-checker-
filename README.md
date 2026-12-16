# Network Scanner & Firewall Checker (2025)

**Python Tool for Network Scanning and Firewall Checking**

**Author:** Nicholas Okunwe | **GitHub:** github.com/osazuwamiracle

## Overview
A Python tool that scans a network to discover live hosts, open ports, and services, and checks firewall configuration for common vulnerabilities.

## Features
- Discover live hosts on local network
- Port scanning: TCP connect scan
- Service detection: HTTP, FTP, SSH, Telnet
- Firewall check: open risky ports (21, 23, 445, 3389)
- Vulnerability hint: outdated / insecure services
- Export scan results to CSV

## How To Run
pip install -r requirements.txt
python network_scanner.py --target 192.168.1.0/24

## Tech Stack
Python, Nmap, Socket, Scapy

## Status
Completed 2025. Published on GitHub.

## Related Projects
See also: Phishing URL Detector, Windows Security Log Analyzer, AI Intrusion Detection.