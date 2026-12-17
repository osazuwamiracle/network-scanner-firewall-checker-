# Network Scanner & Firewall Checker (2025)

**Python Tool for Network Scanning and Firewall Checking**

**Author:** Nicholas Okunwe | **GitHub:** github.com/osazuwamiracle

## Overview

Network Scanner & *Firewall Checker* is a Python security tool designed to help network administrators and cybersecurity students quickly audit the security of a local network. Many attacks succeed not because of advanced hacking, but because of simple mistakes: an open Telnet port, an exposed SMB share, or a firewall rule that was left open. This tool finds those mistakes before an attacker does.

The scanner first discovers all live hosts on a given network range, such as 192.168.1.0/24. It then scans each host for open TCP ports and identifies the service running on each port. It checks for high-risk services that should never be exposed, including FTP (21), Telnet (23), SMB (445) and RDP (3389). If any of these are found open, the tool marks the host as HIGH RISK and explains why.

Features include live host discovery, fast multi-threaded port scanning, service detection, firewall risk assessment, and CSV export for reports. The tool is built with Python, Socket, Scapy and Nmap, and runs on Windows, Linux and macOS. It is ideal for lab practice, university projects, and small business audits.

This project demonstrates practical skills in network scanning, firewall checking, vulnerability assessment and Python automation — skills directly relevant to SOC Analyst, Penetration Testing and Network Security roles. Future improvements include AI-based anomaly detection, a web dashboard, and automatic firewall rule suggestions.

A Python tool that scans a network to discover live hosts, open ports, and services, and checks firewall configuration for common vulnerabilities.

## Features
- Discover live hosts on local network
- Port scanning: TCP connect scan
- Service detection: HTTP, FTP, SSH, Telnet
- Firewall check: open risky ports (21, 23, 445, 3389)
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
updated: 16th,December, 2026.