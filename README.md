# wireshark-network-traffic-analysis
A hands-on network traffic analysis lab using Wireshark and Kali Linux.


## Project Overview

This project demonstrates practical network traffic analysis using Wireshark on Kali Linux.

The goal is to understand how devices communicate over a network by capturing and examining network packets.

## Lab Environment

- Operating System: Kali Linux
- Wireshark Version: 4.6.6
- Virtualisation: Oracle VirtualBox
- Capture Interface: eth1

## Exercise 1: Wireshark Installation and Interface Familiarisation

### Objective
To verify that Wireshark is installed and understand its graphical interface and available network interfaces.

### Practical Work
- Verified Wireshark installation using `wireshark --version`.
- Confirmed Wireshark version 4.6.6.
- Opened the Wireshark graphical interface.
- Identified the available interfaces: eth0, eth1 and any.

### Learning Outcome
Understood that network interfaces allow Wireshark to capture traffic travelling through different network connections.

## Exercise 2: Capturing and Analysing Network Traffic

### Objective
To capture live network packets and examine basic network communication.

### Practical Work
- Started a live packet capture using eth1.
- Identified UDP, SSDP and mDNS traffic.
- Examined UDP source and destination ports.
- Inspected source and destination IP addresses.
- Examined the IPv4 Time to Live (TTL) field.

### Observations

**1. UDP Traffic**

Observed a UDP packet with:
- Source Port: 57621
- Destination Port: 57621

**2. SSDP Traffic**

Observed:
- Source IP: 192.168.56.1
- Destination IP: 192.168.56.255
- TTL: 1

The destination address is the broadcast address for the 192.168.56.0/24 network.

**3. mDNS Traffic**

Observed destination IP:
- 224.0.0.251

This is the multicast address used by Multicast DNS.

### Key Lessons Learned

- Packets are units of data transmitted across networks.
- UDP is a connectionless transport protocol.
- SSDP helps devices discover network services.
- mDNS helps devices discover services on a local network.
- Broadcast communication sends traffic to all devices on a local subnet.
- Multicast communication sends traffic to a specific group.
- TTL limits how many router hops an IP packet can make.

## Screenshots

### SSDP Packet Analysis

This screenshot shows the captured SSDP packet, including its network addresses and TTL value.

![SSDP Packet Analysis](screenshots/wireshark-ssdp-packet-analysis.png)

## Project Status

Exercises 1 and 2 completed. Further practical exercises and findings will be added as the project progresses.

