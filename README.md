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

## Exercise 3: DNS Traffic Analysis

### Objective
To understand how the Domain Name System (DNS) translates domain names into IP addresses and to identify DNS queries and responses using Wireshark.

### Tools Used
- Kali Linux
- Wireshark 4.6.6
- `nslookup` command

### Practical Steps
1. Started a packet capture on the `eth1` network interface.
2. Opened the Kali Linux terminal.
3. Ran the command `nslookup example.com` to generate a DNS lookup.
4. Applied the Wireshark display filter `dns` to show DNS packets.
5. Selected a DNS query packet and identified the requested domain name.
6. Selected the corresponding DNS response and examined its answer records.

### Findings and Observations

| Item | Observation |
|---|---|
| Domain queried | `example.com` |
| DNS server | `10.246.95.219` |
| DNS port | `53` |
| DNS query | Standard query |
| DNS response | Standard query response |
| Answer records | 1 |
| IPv4 address returned | `172.66.147.243` |

The `nslookup` command also returned IPv6 addresses for `example.com`.

### What I Learned
- DNS stands for Domain Name System.
- DNS translates human-readable domain names into IP addresses.
- Port 53 is the standard DNS port.
- A DNS query is a request for domain information.
- A DNS response contains the information returned by the DNS server.
- Wireshark can capture and display DNS traffic for network analysis.

### Screenshot Evidence

![DNS Traffic Analysis](screenshots/wireshark-dns-traffic-analysis.png)

### Exercise Status
Completed — DNS query and response successfully captured and analysed using Wireshark.

## Exercise 4: TCP Traffic Analysis

### Objective
To understand how Transmission Control Protocol (TCP) works, identify TCP ports, and observe how computers establish network connections.

### Tools Used
- Kali Linux
- Wireshark 4.6.6
- `curl` command
- `example.com`

### Practical Steps
1. Started a fresh packet capture on the `eth1` network interface.
2. Generated HTTPS traffic using the command `curl https://example.com`.
3. Applied the Wireshark display filter `tcp` to display TCP packets.
4. Selected a TCP packet and expanded the Transmission Control Protocol section.
5. Examined the source port and destination port.
6. Used TCP flag filters to identify the three-way handshake stages.

### Findings and Observations

| Item | Observation |
|---|---|
| Source port | 443 |
| Destination port | 57506 |
| Source port purpose | HTTPS server communication |
| Destination port purpose | Temporary client port |
| First handshake stage | SYN |
| Second handshake stage | SYN-ACK |
| Third handshake stage | ACK |

The selected packet showed source port 443 and destination port 57506, indicating traffic travelling from the HTTPS server towards the Kali machine.

### Understanding the TCP Three-Way Handshake

TCP establishes a connection using three stages:

1. **SYN:** The client requests a connection.
2. **SYN-ACK:** The server acknowledges the request and responds.
3. **ACK:** The client acknowledges the server's response.

After these stages, the TCP connection is established.

### What I Learned
- TCP stands for Transmission Control Protocol.
- TCP helps computers communicate reliably.
- Port 443 is commonly used for HTTPS traffic.
- Temporary client ports help identify individual network connections.
- TCP flags help Wireshark users understand connection establishment.
- The SYN, SYN-ACK and ACK packets form the TCP three-way handshake.

### Screenshot Evidence

![TCP Three-Way Handshake](screenshots/wireshark-tcp-three-way-handshake.png)

### Exercise Status
Completed — TCP traffic captured and analysed, including identification of TCP ports and the three-way handshake.

## Exercise 5: HTTP and HTTPS Traffic Analysis

### Objective
To understand the difference between HTTP and HTTPS, observe encrypted web traffic, and examine the TLS handshake using Wireshark.

### Tools Used
- Kali Linux
- Wireshark 4.6.6
- `curl` command
- `example.com`

### Practical Steps
1. Started a fresh packet capture on the `eth1` network interface.
2. Generated HTTPS traffic using `curl https://example.com`.
3. Applied the Wireshark display filter `tls` to identify TLS packets.
4. Examined TLS 1.3 traffic.
5. Identified the Client Hello and Server Hello handshake messages.
6. Inspected the Server Name Indication (SNI) in the Client Hello message.

### Findings and Observations

| Item | Observation |
|---|---|
| Website contacted | `example.com` |
| Website protocol | HTTPS |
| Security protocol | TLS |
| TLS version observed | TLS 1.3 |
| Client handshake message | Client Hello |
| Server handshake message | Server Hello |
| Server Name Indication | `example.com` |

### Understanding HTTP and HTTPS

- **HTTP:** Transfers website information without providing transport encryption by itself.
- **HTTPS:** Uses TLS to encrypt communication between a browser or client and a website.
- **TLS:** Transport Layer Security, a protocol that helps protect information exchanged over a network.
- **Client Hello:** The client begins the TLS handshake and proposes security settings.
- **Server Hello:** The server responds and selects security settings.
- **SNI:** Server Name Indication, an extension that can reveal the hostname the client is trying to contact.

### What I Learned
- HTTPS protects website communication using encryption.
- TLS 1.3 is a modern version of the TLS security protocol.
- Wireshark can identify TLS handshake messages.
- Some connection metadata, such as a hostname in SNI, may remain visible even when website content is encrypted.
- Seeing TLS packets does not mean the encrypted website content can be read.

### Screenshot Evidence

![HTTPS TLS Analysis](screenshots/wireshark-https-tls-analysis.png)

### Exercise Status
Completed — HTTPS traffic captured and analysed, including TLS 1.3, Client Hello, Server Hello and SNI.

## Exercise 6: ICMP Traffic Analysis

### Objective
To understand how ICMP is used for network connectivity testing and identify Echo Request and Echo Reply messages using Wireshark.

### Tools Used
- Kali Linux
- Wireshark 4.6.6
- `ping` command
- Metasploitable 2 virtual machine

### Practical Steps
1. Started a packet capture in Wireshark.
2. Ran `ping -c 4 192.168.56.104` from Kali Linux.
3. Applied the display filter `icmp`.
4. Identified Echo (ping) request and Echo (ping) reply packets.
5. Examined the ICMP Type and Code fields.

### Findings and Observations

| Item | Observation |
|---|---|
| Destination | `192.168.56.104` (Metasploitable 2) |
| Packets transmitted | 4 |
| Packets received | 3 |
| Packet loss | 25% |
| Observed reply TTL | 64 |
| Echo Request Type | 8 |
| Echo Request Code | 0 |
| Echo Reply Type | 0 |
| Echo Reply Code | 0 |

The successful Echo Replies showed that Kali Linux could communicate with Metasploitable 2. One of the four ping requests did not receive a reply during this test.

### What I Learned
- ICMP stands for Internet Control Message Protocol.
- The `ping` command uses ICMP Echo Requests to test network connectivity.
- Echo Replies indicate that a device responded to a request.
- ICMP Type 8 Code 0 represents an Echo Request.
- ICMP Type 0 Code 0 represents an Echo Reply.
- Wireshark can capture and inspect ICMP messages.

### Screenshot Evidence

![ICMP Echo Request and Reply](screenshots/wireshark-icmp-echo-request-reply.png)

### Exercise Status
Completed — ICMP Echo Requests and Echo Replies captured and analysed using Wireshark.

## Exercise 7: ARP Traffic Analysis

### Objective
To understand how devices use the Address Resolution Protocol (ARP) to discover the MAC address associated with an IP address on a local network.

### Tools Used
- Kali Linux
- Wireshark 4.6.6
- Metasploitable 2 virtual machine
- `ping` command

### Practical Steps
1. Started a packet capture on Kali Linux's `eth0` interface.
2. Confirmed that Kali's IP address was `192.168.56.105`.
3. Confirmed that Metasploitable 2's IP address was `192.168.56.104`.
4. Applied the Wireshark display filter `arp`.
5. Cleared the neighbour-cache entry for Metasploitable 2.
6. Sent a ping request to generate fresh ARP traffic.
7. Captured and examined the ARP Request and ARP Reply packets.

### Findings and Observations

| Field | ARP Request | ARP Reply |
|---|---|---|
| Opcode | 1 (Request) | 2 (Reply) |
| Sender IP | 192.168.56.105 | 192.168.56.104 |
| Sender MAC | 08:00:27:23:9b:b2 | 08:00:27:67:80:04 |

The ARP Request showed that Kali was asking for the MAC address associated with `192.168.56.104`.

Metasploitable 2 responded with its MAC address: `08:00:27:67:80:04`.

### What I Learned
- ARP stands for Address Resolution Protocol.
- ARP helps devices discover the MAC addresses associated with IPv4 addresses on a local network.
- Opcode 1 represents an ARP Request.
- Opcode 2 represents an ARP Reply.
- An ARP Request asks which device owns a particular IP address.
- An ARP Reply provides the requested MAC address.
- Wireshark can capture and analyse ARP communication.

### Screenshot Evidence

![ARP Request and Reply Analysis](screenshots/wireshark-arp-request-reply.png)

### Exercise Status
Completed — ARP Request and ARP Reply packets successfully captured and analysed using Wireshark.

## Exercise 8: DHCP Traffic Analysis

### Objective
To understand how the Dynamic Host Configuration Protocol (DHCP) automatically assigns IP addresses and network configuration to devices.

### Tools Used
- Kali Linux
- Wireshark 4.6.6
- NetworkManager (`nmcli`)
- VirtualBox host-only network

### Practical Steps
1. Started a fresh packet capture on Kali Linux's `eth0` interface.
2. Confirmed that DHCP automatic configuration was enabled.
3. Disconnected and reconnected the `eth0` network connection to generate DHCP traffic.
4. Applied the Wireshark display filter `dhcp` (or `bootp`).
5. Identified the DHCP Request and DHCP ACK packets.
6. Examined the DHCP message types and network configuration options.

### Findings and Observations

| Item | Observation |
|---|---|
| DHCP Request | Request (3) |
| DHCP Acknowledgement | ACK (5) |
| Assigned IP address | `192.168.56.105` |
| DHCP Server Identifier | `192.168.56.100` |
| Subnet Mask | `255.255.255.0` |
| IP Address Lease Time | 600 seconds (10 minutes) |

The DHCP Request showed that Kali requested network configuration from the DHCP server.

The DHCP ACK showed that the server acknowledged the request and confirmed the assigned IP address.

The lease time of 600 seconds represents the duration of the IP address lease provided in the captured DHCP ACK.

### What I Learned
- DHCP stands for Dynamic Host Configuration Protocol.
- DHCP automatically provides network settings to devices.
- DHCP Request (3) is sent by a client requesting an IP address.
- DHCP ACK (5) is the server's acknowledgement of the request.
- The DHCP server identifier helps identify the server providing network configuration.
- A subnet mask helps define the network portion of an IP address.
- A DHCP lease specifies how long an IP address assignment is valid.

### Screenshot Evidence

![DHCP Request and ACK Analysis](screenshots/wireshark-dhcp-request-ack-analysis.png)

### Exercise Status
Completed — DHCP Request and ACK packets successfully captured and analysed using Wireshark.

## Exercise 9: Advanced TCP Traffic Analysis and Security Observations

### Objective
To analyse TCP connection attempts and identify TCP connection resets using Wireshark during a controlled Nmap scan against the Metasploitable 2 lab machine.

### Lab Environment
- Kali Linux
- Wireshark 4.6.6
- Nmap 7.99
- Metasploitable 2
- Target IP: `192.168.56.104`
- Capture interface: `eth0`

### Practical Activities

**1. TCP Port Scanning**

I used the following command to scan three ports on the authorised lab target:

`nmap -sT -p 21,22,80 192.168.56.104`

Results:
- Port 21 (FTP): Open
- Port 22 (SSH): Open
- Port 80 (HTTP): Open

**2. TCP Three-Way Handshake Analysis**

I applied the following Wireshark display filter:

`tcp.flags.syn == 1`

I observed SYN and SYN-ACK packets.

I also used:

`tcp.flags.ack == 1 && tcp.flags.syn == 0 && tcp.flags.reset == 0`

This helped me examine TCP acknowledgement packets.

The three stages of a TCP handshake are:
- SYN: The client requests a connection.
- SYN-ACK: The server responds to the request.
- ACK: The client acknowledges the response.

**3. TCP Reset (RST) Analysis**

I applied this display filter:

`tcp.flags.reset == 1`

I selected a TCP packet and expanded the Transmission Control Protocol section. The Reset flag was set to 1.

A TCP Reset packet is used to immediately reset a TCP connection. It can occur when a connection is refused or unexpectedly terminated.

### Security Observations

- TCP handshakes help analysts understand how devices establish network connections.
- Repeated or unexpected connection resets may deserve further investigation.
- Open ports reveal network services that may require security monitoring.
- A TCP Reset does not automatically indicate an attack; analysts must examine the surrounding traffic and context.

![Advanced TCP Traffic Analysis](./screenshots/wireshark-advanced-tcp-traffic-analysis.png)

### Learning Outcomes

Through this exercise, I learned how to:
- Generate TCP traffic using Nmap.


