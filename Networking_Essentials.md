# Networking Essentials

- [Room information](#room-information)
- [Solution](#solution)

## Room information

```text
Type: Walkthrough
Description:
Explore networking protocols from automatic configuration to routing packets to the destination.
```

## Solution

### Task 1: Introduction

When you turn on your computer or join a new network, how does it get the right settings automatically? How many devices and countries do your packets pass through before they arrive? And if your Internet service provider (ISP) gives you just one IP address, how does every device at home get online?

We'll follow what happens on the network to answer these questions and a few others.

This is the second of four rooms on computer networking:

- Networking Concepts
- Networking Essentials (this room)
- Networking Core Protocols
- Networking Secure Protocols

#### Learning Prerequisites

To benefit from this room, we recommend that you know the following:

- ISO OSI model and layers
- TCP/IP model and layers
- Ethernet, IP, and TCP protocols

Put another way, starting this room after Networking Concepts is the recommended approach.

#### Learning Objectives

The objective of this room is to teach you about different standard protocols and technologies that glue things together:

- Dynamic Host Configuration Protocol (DHCP)
- Address Resolution Protocol (ARP)
- Network Address Translation (NAT)
- Internet Control Message Protocol (ICMP)
  - Ping
  - Traceroute

### Task 2: DHCP: Give Me My Network Settings

Imagine you're at your favourite coffee shop. You pick up your drink, open your laptop and connect to the shop's WiFi. Within seconds, you're ready to start another TryHackMe room. You didn't type in an IP address or change any network settings. How did the laptop know what to use?

To connect to a typical network, a device needs a few basic settings:

- An IP address and subnet mask
- Router (or gateway)
- DNS server

Every time we connect a device to a new network, we need to update its network settings to match that network. We can configure these settings manually, which is common for servers. Servers usually stay on the same network, unlike laptops or phones that we carry around. For example, we wouldn't normally take a domain controller to a coffee shop and connect it to their WiFi. Other devices also need to know where to find the server, which is why servers often use a fixed IP address.

Automatic setup saves us from entering the settings by hand each time we move between networks. That's especially useful for phones and laptops. It also helps prevent IP address conflicts. A conflict happens when two devices use the same IP address, which can stop them from reaching local resources or the Internet. Dynamic Host Configuration Protocol (DHCP) handles this setup. It's an application-layer protocol that uses UDP. The server listens on UDP port 67 and the client sends from UDP port 68. Most phones and laptops use DHCP by default.

The four steps in DHCP are easy to remember as DORA. The letters stand for Discover, Offer, Request and Acknowledge.

1. **DHCP Discover**. The client broadcasts a DHCPDISCOVER message to find out if there's a DHCP server on the local network.
2. **DHCP Offer**. A server replies with a DHCPOFFER message that offers the client an available IP address.
3. **DHCP Request**. The client sends a DHCPREQUEST message to say which offer it wants to accept.
4. **DHCP Acknowledge**. The server sends a DHCPACK message to confirm that it has assigned the address to this client.

We can see all four messages in the packet capture below. In this example, the client receives the IP address 192.168.66.133.

```bash
user@TryHackMe$ tshark -r DHCP-G5000.pcap -n
    1   0.000000      0.0.0.0 → 255.255.255.255 DHCP 342 DHCP Discover - Transaction ID 0xfb92d53f
    2   0.013904 192.168.66.1 → 192.168.66.133 DHCP 376 DHCP Offer    - Transaction ID 0xfb92d53f
    3   4.115318      0.0.0.0 → 255.255.255.255 DHCP 342 DHCP Request  - Transaction ID 0xfb92d53f
    4   4.228117 192.168.66.1 → 192.168.66.133 DHCP 376 DHCP ACK      - Transaction ID 0xfb92d53f
```

Two details stand out when we look at the packets:

- The client starts with a MAC address and no IPv4 settings. Look at packets 1 and 3, DHCP Discover and DHCP Request. At both points, the client has yet to start using the address the server offers. That's why both packets use `0.0.0.0` as the source and the broadcast address `255.255.255.255` as the destination.
- At the link layer, packets 1 and 3 go to the broadcast MAC address `ff:ff:ff:ff:ff:ff`. The output above doesn't show this address. The DHCP Offer includes an available IP address and the network settings. In this example, the server sends the offer to the client's MAC address and uses the proposed IP address as the destination IP.

At the end of the DHCP process, our device would have received all the configuration needed to access the network or even the Internet. In particular, we expect that the DHCP server has provided us with the following:

- The leased IP address to access network resources
- The gateway to route our packets outside the local network
- A DNS server to resolve domain names (more on this later)

#### How many steps does DHCP use to provide network configuration?

Answer: 4

#### What is the destination IP address that a client uses when it sends a DHCP Discover packet?

Answer: 255.255.255.255

#### What is the source IP address a client uses when trying to get IP network configuration over DHCP?

Answer: 0.0.0.0

### Task 3: ARP: Bridging Layer 3 Addressing to Layer 2 Addressing

In Networking Concepts, we saw how an IP packet travels inside a frame at the data link layer (layer 2). Two common examples are Ethernet (IEEE 802.3) and WiFi (IEEE 802.11). When two devices on the same local network communicate, the sender needs to put the IP packet inside a frame. Even if it already knows the other device's IP address, it still needs the destination MAC address to fill in the frame header.

As you would remember, a MAC address is a 48-bit number usually represented in hexadecimal notation; for example, `7C:DF:A1:D3:8C:5C` and `44:DF:65:D8:FE:6C` are two MAC addresses on my network.

Devices on the same Ethernet network only need each other's MAC addresses when they exchange frames. Think about what happens when you join a network. DHCP gives your device the IP addresses of the DNS server and the default gateway (router). The device now knows where to send requests to look up domain names and where to send packets headed for the Internet. Those settings give it IP addresses. To send a frame on the local network, it still needs the MAC address of the next device.

Address Resolution Protocol (ARP) helps a device find the MAC address that goes with a local IPv4 address. In the first packet below, `192.168.66.89` wants to reach `192.168.66.1`. It sends an ARP Request asking which device owns `192.168.66.1`. The request uses the sender's own MAC address as the source and the broadcast MAC address `ff:ff:ff:ff:ff:ff` as the destination. A moment later, `192.168.66.1` sends an ARP Reply with its MAC address. The two devices can now exchange frames directly.

```bash
user@TryHackMe$ tshark -r arp.pcapng -Nn
    1 0.000000000 cc:5e:f8:02:21:a7 → ff:ff:ff:ff:ff:ff ARP 42 Who has 192.168.66.1? Tell 192.168.66.89
    2 0.003566632 44:df:65:d8:fe:6c → cc:5e:f8:02:21:a7 ARP 42 192.168.66.1 is at 44:df:65:d8:fe:6c
```

If we use tcpdump, the packets will be displayed differently. It uses the terms ARP Request and ARP Reply. For your information, the output is shown in the terminal below.

```bash
user@TryHackMe$ tcpdump -r arp.pcapng -n -v
17:23:44.506615 ARP, Ethernet (len 6), IPv4 (len 4), Request who-has 192.168.66.1 tell 192.168.66.89, length 28
17:23:44.510182 ARP, Ethernet (len 6), IPv4 (len 4), Reply 192.168.66.1 is-at 44:df:65:d8:fe:6c, length 28
```

An ARP Request or ARP Reply isn't encapsulated within a UDP or even IP packet; it is encapsulated directly within an Ethernet frame.

ARP is considered layer 2 because it deals with MAC addresses. Others would argue that it is part of layer 3 because it supports IP operations. What is essential to know is that ARP allows the translation from layer 3 addressing to layer 2 addressing.

#### What is the destination MAC address used in an ARP Request?

Answer: ff:ff:ff:ff:ff:ff

#### In the example above, what is the MAC address of 192.168.66.1?

Answer: 44:df:65:d8:fe:6c

### Task 4: ICMP: Troubleshooting Networks

Internet Control Message Protocol (ICMP) is mainly used for network diagnostics and error reporting. Two popular commands rely on ICMP, and they are instrumental in network troubleshooting and network security. The commands are:

- `ping`: This command uses ICMP to test connectivity to a target system and measures the round-trip time (RTT). Put another way, it can be used to learn that the target is alive and that its reply can reach our system.
- `traceroute`: This command is called `traceroute` on Linux and UNIX-like systems and `tracert` on MS Windows systems. It uses ICMP to discover the route from your host to the target.

#### Ping

You may have never played ping-pong (table tennis) before; however, thanks to ICMP, you can now play it with the computer! The `ping` command sends an ICMP Echo Request (ICMP Type `8`).

The computer on the receiving end responds with an ICMP Echo Reply (ICMP Type `0`).

Many things might prevent us from getting a reply. Along with the possibility of the target system being offline or shut down, a firewall along the path might block the necessary packets for `ping` to work. In the example below, we used `-c 4` to tell the `ping` command to stop after sending four packets.

```bash
user@TryHackMe$ ping 192.168.11.1 -c 4
PING 192.168.11.1 (192.168.11.1) 56(84) bytes of data.
64 bytes from 192.168.11.1: icmp_seq=1 ttl=63 time=11.2 ms
64 bytes from 192.168.11.1: icmp_seq=2 ttl=63 time=3.81 ms
64 bytes from 192.168.11.1: icmp_seq=3 ttl=63 time=3.99 ms
64 bytes from 192.168.11.1: icmp_seq=4 ttl=63 time=23.4 ms

--- 192.168.11.1 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 3.805/10.596/23.366/7.956 ms
```

The output shows no packet loss; also, it calculates the minimum, average, maximum, and standard deviation (mdev) of the round-trip time (RTT).

#### Traceroute

How can we make every router between our system and a target system reveal itself?

The Internet protocol has a field called Time-to-Live (TTL) that indicates the maximum number of routers a packet can travel through before it is dropped. The router decrements the packet’s TTL by one before it sends it across. When the TTL reaches zero, the router drops the packet and sends an ICMP Time Exceeded message (ICMP Type `11`). (In this context, “time” is measured in the number of routers, not seconds.)

#### Using the example images above, how many bytes were sent in the echo (ping) request?

Hint: The Data field is often used to indicate the size of the request.

Answer: 40

#### Which IP header field does the traceroute command require to become zero?

Answer: TTL

### Task 5: Routing

The routing algorithms are beyond the scope of this room; however, we'll briefly describe a few routing protocols so that you become familiar with their names:

- **OSPF (Open Shortest Path First)**: OSPF is a routing protocol that allows routers to share information about the network topology and calculate the most efficient paths for data transmission. It does this by having routers exchange updates about the state of their connected links and networks. This way, each router has a complete map of the network and can determine the best routes to reach any destination.
- **EIGRP (Enhanced Interior Gateway Routing Protocol)**: EIGRP is a Cisco proprietary routing protocol that combines aspects of different routing algorithms. It allows routers to share information about the networks they can reach and the cost (like bandwidth or delay) associated with those routes. Routers then use this information to choose the most efficient paths for data transmission.
- **BGP (Border Gateway Protocol)**: BGP is the primary routing protocol used on the Internet. It allows different networks (like those of Internet Service Providers) to exchange routing information and establish paths for data to travel between these networks. BGP helps ensure data can be routed efficiently across the Internet, even when traversing multiple networks.
- **RIP (Routing Information Protocol)**: RIP is a simple routing protocol often used in small networks. Routers running RIP share information about the networks they can reach and the number of hops (routers) required to get there. As a result, each router builds a routing table based on this information, choosing the routes with the fewest hops to reach each destination.

#### Which routing protocol discussed in this task is a Cisco proprietary protocol?

Answer: EIGRP

### Task 6: NAT

In Networking Concepts, we worked out that IPv4 has roughly four billion possible addresses. That sounds like a lot until we count everything connected to the Internet, from computers and phones to security cameras and washing machines. As that number grew, it became clear we'd soon run short of IPv4 addresses. Network Address Translation (NAT) is one way to make those addresses go further.

NAT lets many devices with private addresses share one public IP address. For example, a company with twenty computers can give all twenty Internet access through one public address. There's a difference between the addresses a company uses and the block it reserves. Blocks come in powers of two. In the room's example, reserving a block of two addresses rather than a block of thirty-two saves thirty public addresses.

Routing decides where to send a packet. A router using NAT also needs to keep track of active connections so it can send replies to the right device. It stores the links between internal and external addresses in a translation table. The internal addresses are usually private and the external address is usually public.

In the diagram below, multiple devices access the Internet via a router that supports NAT. The router maintains a table that maps the internal IP address and port number with its external IP address and port number. For example, the laptop might establish a connection with some web server. From the laptop perspective, the connection is initiated from its IP address `192.168.0.129` from TCP source port number `15401`; however, the web server will see this same connection as being established from `212.3.4.5` and TCP port number `19273`, as shown in the translation table. The router does this address translation seamlessly.

![Network Address Translation](Network_Address_Translation.svg)

#### In the network diagram above, what is the public IP that the phone will appear to use when accessing the Internet?

Answer: 212.3.4.5

#### Assuming that the router has infinite processing power, approximately speaking, how many thousand simultaneous TCP connections can it maintain?

Hint: We are limited by the number of TCP port numbers.

Answer: 65

### Task 7: Closing Notes

This room introduced different protocols that we constantly use directly or indirectly. We've covered ICMP, DHCP, ARP, NAT, and routing. Although we use the Internet daily without coming across most of this room’s acronyms, these protocols are the foundation for a functional network.

#### Please follow the instructions on the site to obtain the flag

Answer: `THM{<REDACTED>}`

