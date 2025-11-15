# Packet Sniffer Project

A simple network packet sniffer built with Python and Scapy.  
This project is designed for learning and understanding how network packets travel through your local network. It captures basic information from TCP, UDP, and IP packets.

---

## Features

- Captures live packets on your local machine
- Displays source IP, destination IP, protocol, and ports
- Supports TCP, UDP, and IP packets
- Lightweight and easy to extend

---

## Prerequisites

- Python 3.8+  
- [Scapy](https://scapy.net/) Python library  
- Ubuntu/Linux (tested on Ubuntu 22.04)  

Install Scapy in a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install scapy
