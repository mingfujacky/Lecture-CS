---
marp: true
theme: default
class: default
size: 16:9
paginate: true
header: 國立陽明交通大學 電子與光子學士學位學程
headingDivider: 1
style: |
  section::after {
    content: attr(data-marpit-pagination) '/' attr(data-marpit-pagination-total);
  }
  
  .small-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .small-grid img {
    width: 50%;
  }
  .middle-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .middle-grid img {
    width: 75%;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .grid img {
    width: 100%;
  }
  .red-text {
    color: red;
  }
  
  .blue-text {
    color: blue;  
  }

  .small-text {
    font-size: 0.50rem;
  }
---

# Networking and the Internet
- Network Fundamentals
- The Internet
- The World Wide Web
- Internet Protocols
- Security

# Network Classifications by Scope
- Personal Area Network (PAN)
- Local Area Network (LAN)
- Metropolitan Area Network (MAN)
- Wide Area Network (WAN)
![bg right:50% w:70%](asset/image/ch05_network_by_scope.png)

# Network Classifications by Ownership
- Private Network (Closed): corporate intranet
- Public Network (Open): Internet, Public Wi-Fi networks
- Hybrid Network (Combination of Private and Public): Online banking systems
![bg right:50% w:70%](asset/image/ch05_network_by_ownership.png)

# Network Classifications by Internetwork
- Intranet: A private network accessible within an organization.
- Extranet: A controlled private network allowing access to external partners, vendors, or customers.
- Internet
![bg right:50% w:70%](asset/image/ch05_network_by_internetwork.webp)

# Network Classifications by Topology
  - Bus (Ethernet)
  - Star (Wireless networks with central Access Point)
  - Ring (Token Ring)
  - Mesh (Multiple interconnected nodes)
  - Hybrid (Combination of different topologies)

![bg right:50% w:70%](asset/image/ch05_network_by_topology.jpg)

# Protocols - Token Ring
- Popular in ring topology.
- Token and messages are passed in one direction.
- Only the machine that gets the token can transmit its own message.

[![token ring](https://i.ytimg.com/vi/p72R2uGglnU/mqdefault.jpg)](https://youtu.be/p72R2uGglnU)

# Protocols - CSMA/CD
CSMA/CD (carrier sense, multiple access with collision detection)
- Popular in bus topology (wired Ethernet).
- Broadcasting.
- When collision, both machines wait for a brief random time before trying again.

[![CSMA/CD](https://i.ytimg.com/vi/ltMPRvfzF-E/mqdefault.jpg)](https://www.youtube.com/shorts/ltMPRvfzF-E?feature=share)  

# Protocols - CSMA/CA
CSMA/CA (carrier sense, multiple access with collision avoidance)
- Popular in wireless Ethernet. (WiFi)
- Broadcasting.
- Detect if a channel is idle, if so, wait for a brief random time and then detect again. If the channel is still idle, start sending.

[![CSMA/CA](https://i.ytimg.com/vi/CkTPDfvu69U/mqdefault.jpg)](https://www.youtube.com/shorts/CkTPDfvu69U?t=14&feature=share)  

# WiFi
- Wi-Fi is a Wireless Local Area Network (WLAN) technology that allows devices such as computers and smartphones to connect to a network using radio waves, without the need for physical network cables.
- IEEE 802.11 (n, ac, ax, ...)

|Wi-Fi Name|IEEE standard|Max speed|Year|Note
|---|---|---|---|---|
|Wi-Fi 4|802.11n|0.6 Gbps|2008|廣泛使用的前代規格|
|Wi-Fi 5|802.11ac|6.9 Gbps|2014|廣泛使用的前代規格|
|Wi-Fi 6|802.11ax|9.6 Gbps|2019|目前主流|
|Wi-Fi 7|802.11be|約 46 Gbps|2024|新一代規格|

# Access Points
- An access point (AP) is a networking device that allows wireless devices to connect to a wired network.

![w:450](asset/image/ch05_access_points.png)

# Connecting Networks (1/2)
- Hub
  - Broadcasting messages to all connected devices.
- Repeater
  - Simply passing through messages.
  - Connecting two **compatible** networks to extend network.
- Bridge
  - Only passing those messages addressed to the other side.
  - Connecting two **compatible** networks more eﬃciently.

# Connecting Networks (2/2)
- Switch
  - A bridge with multiple connections
  - Connecting several **compatible** networks more eﬃciently.
- Router: Connects two **incompatible** networks resulting in a network of networks called an internet

# Hubs
A hub broadcasts messages to all connected devices.
![w:300](asset/image/ch05_hub.jpg)

# Repeaters
A repeater receives a signal and retransmits it to extend the network's range.
![w:600](asset/image/ch05_repeater.webp)

# Bridges
A bridge connects two compatible networks and forwards only messages addressed to the other side.

[![bridge](https://i.ytimg.com/vi/qu3iaqLqKXo/mqdefault.jpg)](
https://www.youtube.com/shorts/qu3iaqLqKXo?feature=share)

# Switches
A switch is a bridge with multiple connections.

![w:600](asset/image/ch05_switch.png)

# Routers
- A router connects two or more incompatible networks, creating an internet.
- Most come with firewall management.

![w:700](asset/image/ch05_router.png)
> Router connecting two different topology networks
> Routers connecting two WiFi networks and an Ethernet network to form an internet

# Inter-process Communication
- Client-server
  - One server, many clients
  - Server must execute continuously to serve clients.
  - Client initiates communication by sending requests.
- Peer-to-peer (P2P)
  - No dedicated server, two processes communicating as equals
  - Peers communicate directly with one another.
  - Peers can join and leave the network dynamically.

# Illustration of Client-Server and P2P
- Client-Server
  - Web server
  - Email server
  - File server
  - Database server
- Peer-to-Peer
  - File sharing  
  - Blockchain networks
  - VoIP calls

![bg right:50% w:90%](asset/image/ch05_client_server_p2p.png)

# The Internet
- The most notable example of an internet is the Internet.
- Original goal was to prevent disruptions caused by local disaster.
  - Deviated from the advanced research projects agency network (ARPANet) around 1960.
  - 4 nodes — UCLA, SRI, UCSB, UTAH,
- Now it‘s a commercial undertaking.

# Internet Architecture
- Domain: A portion of the Internet that is a network or internet controlled by a single authority
- Gateway: Connected to the rest of the Internet by a router called a gateway
- Internet Corporation for Assigned Names & Numbers (ICANN): Oversees the registration of domains

![bg right:50% w:90%](asset/image/ch05_connect_to_Internet.png)

# Internet Composition
Internet Service Provider (ISP) allows customers to connect their domain to the ISP‘s equipment or join the domain already established by the ISP.
- Tier-1 ISP: International connection, AT&T, NTT
- Tier-2 ISP: Regional connection - HiNet
- Access ISP: Provides connectivity to the Internet - HiNet, TFN
  
![bg right:50% w:90%](asset/image/ch05_ISPs.png)

# Connect to Access ISP
- Dial up by telephone
- Cable connections
- DSL, uses existing telephone lines to provide Internet access through an ISP. (ADSL)
- Wireless, 4G and 5G

# IP Addresses: IPv4 or IPv6 (1/2)

An IP address is a numerical address used to identify a network interface and deliver packets across networks.

## IPv4 (Internet Protocol Version 4)

| 140 | . | 112 | . | 18 | . | 33 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 8 bits | | 8 bits | | 8 bits | | 8 bits |

**4 groups × 8 bits = 32 bits**

- Decimal notation (0–255 per group)
- Groups separated by dots (`.`)
- Approximately 4.29 billion addresses

# IP Addresses: IPv4 or IPv6 (2/2)
## IPv6 (Internet Protocol Version 6)

| 2001 | : | 0db8 | : | 85a3 | : | 0000 | : | 0000 | : | 8a2e | : | 0370 | : | 7334 |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 16 bits | | 16 bits | | 16 bits | | 16 bits | | 16 bits | | 16 bits | | 16 bits | | 16 bits |

**8 groups × 16 bits = 128 bits**

- Hexadecimal notation (0000–FFFF per group)
- Groups separated by colons (`:`)
- Approximately 3.4 × 10³⁸ addresses
---
**Why IPv6?** To overcome the limited address space of IPv4.

# IP Address Allocation Hierarchy in Taiwan
- IP addresses are allocated in a hierarchical manner to ensure uniqueness and efficient routing.
![w:600](asset/image/ch05_IP_address_allocation_hierarchy.png)

# Internet Address: Host Name + Domain Name
- Domain name: assigned by a registrar
- Host name: assigned by domain owner
- Example: www.nycu.edu.tw

|Label|	Domain Level|	Managed by|
|---|---|---|
|tw| Top-Level Domain (TLD)|TWNIC|
|edu| Second-Level Domain (SLD)|	Ministry of Education|
|nycu| Third-Level Domain| NYCU |
|www| Host name| Server administrator |

- Translation between host name + domain names and IP addresses handled by domain name servers (DNS). www.nycu.edu.tw --> 104.18.31.227  


# Domain Name Registration Hierarchy in Taiwan
![w:600](asset/image/ch05_domain_name_registration_hierarchy_in_taiwan.png)
  
# Public and Private IP Address
|Identifier|	Example|	Assigned by|
|---|---|---|
|Public IP address|	203.0.113.10|	ISP or Internet registry|
|Private IP address|	10.x.x.x, 172.16-31.x.x, 192.168.x.x|	DHCP server or network administrator|
|Hostname|www|System administrator|
|Domain name|	nycu.edu.tw|	Registered through a domain registrar|

# Traditional Internet Applications
- WWW (World Wide Web)
- Email
- Social media
- Online meeting
- Streaming
- E-commerce
- Cloud computing
- Online gaming
- ......

# World Wide Web (WWW)
Web servers store **hypertext documents** and serve them to clients (browsers) upon request.
- Hypertext is a way to link documents together using **hyperlinks**.
- HTTP (Hypertext Transfer Protocol) is the protocol used for transferring hypertext documents on the Web.
- Documents uniquely identified by URLs

# URL (Uniform Resource Locator)
- URL is the address used to access resources on the Internet.
- Example: https://www.nycu.edu.tw/nycu/ch/index
  - https: indicates the protocol used to access the resource
  - www: host name
  - .nycu.edu.tw: domain name
  - /nycu/ch/index: the path to the specific resource on the server
![w:600](asset/image/ch05_url.png)

# Hypertext Document Format
- Encoded as text file
- Contains tags to communicate with browser
```text
Appearance
  <h1> to start a level one heading </h1>
  <p> to start a new paragraph </p>

Links to other documents and content
  <a href = . . . > </a>

Insert images
  <img src = . . . > </img>
```  
[HTML example](asset/html/index.html)

# Internet Communication Architecture
- Internet communication involves many devices with different hardware, operating systems, applications, and network technologies. 
- A standardized, layered communication architecture enables these heterogeneous systems to communicate reliably and efficiently.
- Instead of solving the entire communication problem at once, a **layered architecture** divides it into smaller, well-defined problems that can be solved independently.

![w:500](asset/image/ch05_internet_communication_architecture.png)

# Layer Architecture: TCP/IP Networking Model
- Application layer: constructs message with address
- Transport layer: chops message into packets
- Network layer: handles routing through the Internet
- Link layer: handles actual transmission of packets

# Data Transmission Under TCP/IP Networking Model

![w:700](asset/image/ch05_package_shipping.png)

# Encapsulation and Unencapsulation
![w:700](asset/image/ch05_package_shipping_2.png)

# Network Port Number
- It's a number that identifies a specific service or application on a server.
  - Web Server (HTTP): 80
  - Email (SMTP): 25
- Port numbers help the client and server know which service to communicate with.
  - For example, when a web browser wants to connect to a web server, it uses port 80 for HTTP or port 443 for HTTPS.
- Standard services typically use predefined port numbers, but these ports can be changed.

# IP Address vs. Network Port Number
- An IP address identifies a host (computer or server) on a network.
- A port number is a logical communication endpoint on a host.
- IP address identifies a big building; and a port number identifies a specific room within that building.

![w:700](asset/image/ch05_ip_address_and_port_number.png)

# Lab of Enabling Web Server in Local Environment
- Enable a local web server on port 8000
  - In terminal, type 'python3 -m http.server 8000' to start a local web server.
  - Open a web browser and go to 'http://127.0.0.1:8000' to access the web server.
- Enable another local web server on port 9000
  - Type'python3 -m http.server 9000' to start another local web server.
  - Open 'http://127.0.0.1:9000' to access another web server.
![w:300](asset/image/ch05_two_web_services.png)  

> A single IP address can provide multiple network services through different port numbers.

# Security
- Attacks
  - Malware (malicious software)
  - Denial of service (DoS)
  - Spam

- Protections
  - Antivirus
  - Firewall
  - Spam filter

# HTTPs: Encryption for Transmisison Protection
- HTTPS stands for Hypertext Transfer Protocol Secure.
- It is the secure version of HTTP.
- It uses TLS (Transport Layer Security) to protect communication between a client and a web server.
- The default port number is 443.

![w:500](asset/image/ch05_http_https.svg)

# HTTPS Provides 3 Essential Security Features
- Encryption: Protects data from being intercepted and read by unauthorized parties.
- Authentication: Ensures that the client is communicating with the intended server.
- Data integrity: Ensures that the data has not been modified during transmission.

# How does HTTPS Work?

![bg right:40% w:90%](asset/image/ch05_https_work.svg)

- The browser initiates a secure connection.
- The server presents its digital certificate.
- The browser verifies the server's identity, and both parties establish cryptographic keys.
- Encrypted communication begins.

# HTTP vs. HTTPs
| Feature | HTTP | HTTPS |
|---------|------|-------|
| Encryption | No | Yes |
| Integrity protection | No | Yes |
| Server authentication | No | Yes |
| Default port | 80 | 443 |
| Security protocol | None | TLS |
| URL scheme | http:// | https:// |

>HTTPs ensures secure communication, but it does not guarantee that a website is trustworthy.

# Q1: Which type of network typically connects computers within a school building or an office?

A. Personal Area Network (PAN)
B. Local Area Network (LAN)
C. Metropolitan Area Network (MAN)
D. Wide Area Network (WAN)

# Q2: What is the primary reason for introducing IPv6?

A. To improve wireless transmission speed.
B. To replace domain names.
C. To reduce the number of network devices.
D. To overcome the limited address space of IPv4.

# Q3:Consider the following URL:
https://www.nycu.edu.tw/nycu/ch/index

Which part specifies the path to the resource on the web server?
A. https
B. www
C. nycu.edu.tw
D. /nycu/ch/index

# Q4: A user visits a fraudulent shopping website that uses HTTPS and has a valid digital certificate. The browser establishes a secure connection without displaying any security warnings.

Which of the following conclusions is correct?

A. The communication is encrypted, but the website may still be fraudulent.
B. The valid digital certificate guarantees that the website is trustworthy.
C. HTTPS prevents the website from collecting the user's personal information.
D. The website cannot be fraudulent because HTTPS provides server authentication.

# Q5: A company has two compatible LANs. Most network traffic occurs within each LAN, but some devices need to communicate across the two LANs. 
Which device is most appropriate for connecting them while minimizing unnecessary traffic between the two LANs?

A. Hub
B. Repeater
C. Bridge
D. Access Point