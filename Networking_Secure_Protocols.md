# Networking Secure Protocols

- [Room information](#room-information)
- [Solution](#solution)

## Room information

```text
Type: Walkthrough
Description:
Learn how TLS, SSH, and VPN can secure your network traffic.
```

## Solution

### Task 1: Introduction

In Networking Core Protocols, we looked at web browsing, email and other services. The basic protocols leave three problems. First, **confidentiality** means keeping data private. Anyone who can read unencrypted HTTP traffic may see your password or card details. The same risk applies to private documents sent over unencrypted email. Second, **integrity** means the data arrives unchanged. Imagine approving a payment of £100 and someone changing it to £800 on the way. Third, **authenticity** means knowing you're talking to the right server. An online payment needs all three protections.

Transport Layer Security (TLS) adds these protections to existing protocols. The secure versions of HTTP, POP3, SMTP and IMAP are called HTTPS, POP3S, SMTPS and IMAPS. The extra “S” stands for Secure. We'll look at what changes when each protocol uses TLS.

TELNET sends remote sessions in plain text. Secure Shell (SSH) was designed to give us a secure way to connect to a remote system. SSH can also carry other protocols and protect their traffic.

#### Room Prerequisites

This room is the last in a group of four rooms about computer networking:

- Networking Concepts
- Networking Essentials
- Networking Core Protocols
- Networking Secure Protocols (this room)

We recommend finishing all the previous three rooms before starting this one.

#### Learning Objectives

Upon finishing this room, you'll learn about:

- SSL/TLS
- How to secure existing plaintext protocols:
  - HTTP
  - SMTP
  - POP3
  - IMAP
- How SSH replaced the plaintext TELNET
- How VPN creates a secure network over an insecure one

### Task 2: TLS

At one point, you would only need a packet-capturing tool to read all the chats, emails, and passwords of the users on your network. It was not uncommon for an attacker to set their network card in promiscuous mode, i.e., to capture all packets, including those not destined to it. They would later go through all the packet captures and obtain the login credentials of unsuspecting victims. There was nothing a user could do to prevent their login password from being sent in cleartext. Nowadays, it has become uncommon to come across a service that sends login credentials in cleartext.

In the early 1990s, Netscape Communications recognised the need for secure communication on the World Wide Web. They eventually developed SSL (Secure Sockets Layer) and released SSL 2.0 in 1995 as the first public version. In 1999, the Internet Engineering Task Force (IETF) developed TLS (Transport Layer Security). Although very similar, TLS 1.0 was an upgrade to SSL 3.0 and offered different improved security measures. In 2018, TLS had a significant overhaul of its protocol and TLS 1.3 was released. The purpose isn't to remember the exact dates but to realise the amount of work and time put into developing the current version of TLS, i.e., TLS 1.3. Over more than two decades, there have been many things to learn from and improve with every version.

Like SSL, its predecessor, TLS is a cryptographic protocol operating at the OSI model’s transport layer. It allows secure communication between a client and a server over an insecure network. By secure, we refer to confidentiality and integrity; TLS ensures that no one can read or modify the exchanged data. Please take a minute to think about what it would be like to do online shopping, online banking, or even online messaging and email without being able to guarantee the confidentiality and integrity of the network packets. Without TLS, we would be unable to use the Internet for many applications that are now part of our daily routine.

Nowadays, tens of protocols have received security upgrades with the simple addition of TLS. Examples include HTTP, DNS, MQTT, and SIP, which have become HTTPS, DoT (DNS over TLS), MQTTS, and SIPS, where the appended “S” stands for Secure due to the use of SSL/TLS. In the following tasks, we'll visit HTTPS, SMTPS, POP3S, and IMAPS.

#### Technical Background

We'll not discuss the TLS handshake; however, if you are curious, you can check the Network Security Protocols room. We'll give a general overview of how TLS is set up and used.

The first step for every server (or client) that needs to identify itself is to get a signed TLS certificate. Generally, the server administrator creates a Certificate Signing Request (CSR) and submits it to a Certificate Authority (CA); the CA verifies the CSR and issues a digital certificate. Once the (signed) certificate is received, it can be used to identify the server (or the client) to others, who can confirm the validity of the signature. For a host to confirm the validity of a signed certificate, the certificates of the signing authorities need to be installed on the host. In the non-digital world, this is similar to recognising the stamps of different authorities.

Generally speaking, getting a certificate signed requires paying an annual fee. However, Let’s Encrypt lets you get your certificate signed for free.

Finally, we should mention that some users opt to create a self-signed certificate. A self-signed certificate can't prove the server’s authenticity as no third party has confirmed it.

#### What is the protocol name that TLS upgraded and built upon?

Answer: SSL

#### Which type of certificates should not be used to confirm the authenticity of a server?

Answer: self-signed certificate

### Task 3: HTTPS

#### HTTP

As we studied in the Networking Core Protocols room, HTTP relies on TCP and uses port 80 by default. We also saw how all HTTP traffic was sent in cleartext for anyone to intercept and monitor.

Let’s take a minute to review the most common steps before a web browser can request a page over HTTP. After resolving the domain name to an IP address, the client will carry out the following two steps:

1. Establish a TCP three-way handshake with the target server
2. Communicate using the HTTP protocol; for example, issue HTTP requests, such as `GET / HTTP/1.1`

![HTTP Example](HTTP_Example.png)

#### HTTP Over TLS

HTTPS stands for Hypertext Transfer Protocol Secure. It is basically HTTP over TLS. As a result, requesting a page over HTTPS will require the following three steps (after resolving the domain name):

1. Establish a TCP three-way handshake with the target server
2. Establish a TLS session
3. Communicate using the HTTP protocol; for example, issue HTTP requests, such as `GET / HTTP/1.1`

The screenshot below shows that a TCP session is established in the first three packets, marked with `1`. Then, several packets are exchanged to negotiate the TLS protocol, marked with `2`. `1` and `2` are where the TLS negotiation and establishment take place.

Finally, HTTP application data is exchanged, marked with `3`. Looking at the Wireshark screenshot, we see that it says “Application Data” because there is no way to know if it is indeed HTTP or some other protocol sent over port 443.

![HTTPS Example](HTTPS_Example.png)

#### Getting the Encryption Key

Adding TLS to HTTP leads to all the packets being encrypted. We can no longer see the contents of the exchanged packets unless we get access to the private key. Although it is improbable that we'll have access to the keys used for encryption in a TLS session, we repeated the above screenshots after providing the decryption key to Wireshark. The TCP and TLS handshakes don’t change; the main difference starts with the HTTP protocol marked `3`. For example, we can see when the client issues a `GET`.

![HTTPS Decoded Example](HTTPS_Decoded_Example.png)

The key takeaway is that TLS offered security for HTTP without requiring any changes in the lower or higher layer protocols. Put another way, TCP and IP were not modified, while HTTP was sent over TLS the way it would be sent over TCP.

#### How many packets did the TLS negotiation and establishment take in the Wireshark HTTPS screenshots above?

Hint: You need to count the packets to establish a TCP connection and the packets to negotiate the TLS session.

Answer: 8

#### What is the number of the packet that contain the GET /login when accessing the website over HTTPS?

Hint: Check the decrypted HTTPS screenshot. The packet number is displayed in the leftmost column.

Answer: 10

### Task 4: SMTPS, POP3S, and IMAPS

Adding TLS to SMTP, POP3, and IMAP is no different than adding TLS to HTTP. Similar to how HTTP gets an appended S for Secure and becomes HTTPS, SMTP, POP3, and IMAP become SMTPS, POP3S, and IMAPS, respectively. Using these protocols over TLS is no different than using HTTP over TLS; therefore, almost all the points from the HTTPS discussion apply to these protocols.

The insecure versions use the default TCP port numbers shown in the table below:

|Protocol|Default Port Number|
|----|----|
|HTTP|80|
|SMTP|25|
|POP3|110|
|IMAP|143|

The secure versions, i.e., over TLS, use the following TCP port numbers by default:

|Protocol|Default Port Number|
|----|----|
|HTTPS|443|
|SMTPS|465 and 587|
|POP3S|995|
|IMAPS|993|

TLS can be added to many other protocols; the reasoning and advantages would be similar.

#### If you capture network traffic, in which of the following protocols can you extract login credentials: SMTPS, POP3S, or IMAP?

Answer: IMAP

### Task 5: SSH

We have used the TELNET protocol in the Networking Concepts room. Although it is very convenient to log in and administer remote systems, it is risky when all the traffic is sent in cleartext. It is easy for anyone monitoring the network traffic to get hold of your login credentials once you use telnet. This problem necessitated a solution. Tatu Ylönen developed the Secure Shell (SSH) protocol and released SSH-1 in 1995 as freeware. (Interestingly, it was the same year that Netscape Communications released the SSL 2.0 protocol.) A more secure version, SSH-2, was defined in 1996. In 1999, the OpenBSD developers released OpenSSH, an open-source implementation of SSH. Nowadays, when you use an SSH client, it is most likely based on OpenSSH libraries and source code.

OpenSSH offers several benefits. We'll list a few key points:

- **Secure authentication**: Besides password-based authentication, SSH supports public key and two-factor authentication.
- **Confidentiality**: OpenSSH provides end-to-end encryption, protecting against eavesdropping. Furthermore, it notifies you of new server keys to protect against man-in-the-middle attacks.
- **Integrity**: Along with protecting the confidentiality of the exchanged data, cryptography also protects the integrity of the traffic.
- **Tunneling**: SSH can create a secure “tunnel” to route other protocols through SSH. This setup leads to a VPN-like connection.
- **X11 Forwarding**: If you connect to a Unix-like system with a graphical user interface, SSH lets you use the graphical application over the network.

You would issue the command ssh username@hostname to connect to an SSH server. If the username is the same as your logged-in username, you only need ssh hostname. Then, you'll be asked for a password; however, if public-key authentication is used, you'll be logged in immediately.

While the TELNET server listens on port 23, the SSH server listens on port 22.

#### What is the name of the open-source implementation of the SSH protocol?

Answer: OpenSSH

### Task 6: SFTP and FTPS

SFTP stands for SSH File Transfer Protocol. It transfers files securely over SSH and normally uses the same port, 22. If the OpenSSH server has SFTP enabled, you can connect with `sftp username@hostname`. After signing in, use `get filename` to download a file and `put filename` to upload one. Many SFTP commands look like Unix commands and may differ from the ones you know from FTP.

FTPS stands for File Transfer Protocol Secure. Despite the similar name, FTPS uses TLS, just like HTTPS. Standard FTP uses port 21. Implicit FTPS normally uses port 990, while explicit FTPS can start on port 21. FTPS needs a certificate. It also uses separate connections for commands and data, which can make it harder to set up behind a strict firewall.

Setting up an SFTP server is as easy as enabling an option within the OpenSSH server. Like HTTPS, SMTPS, POP3S, IMAPS, and other protocols that rely on TLS for security, FTPS requires a proper TLS certificate to run securely.

#### Please follow the instructions on the site to obtain the flag

Answer: `THM{<REDACTED>}`

### Task 7: VPN

Consider a company with offices in different geographical locations. Can this company connect all its offices and sites to the main branch so that any device can access the shared resources as if physically located in the main branch? The answer is yes; also, the most economical solution would be setting up a virtual private network (VPN) using the Internet infrastructure. The focus here is on the V for Virtual in VPN.

When the Internet was designed, the TCP/IP protocol suite focused on delivering packets. For example, if a router gets out of service, the routing protocols can adapt and pick a different route to send their packets. If a packet was not acknowledged, TCP has built-in mechanisms to detect this situation and resend. However, no mechanisms are in place to ensure that **all data** leaving or entering a computer is protected from disclosure and alteration. A popular solution was the setup of a VPN connection. The focus here is on the P for Private in VPN.

Almost all companies require “private” information exchange in their virtual network. So, a VPN provides a very convenient and relatively inexpensive solution. The main requirements are Internet connectivity and a VPN server and client.

Once a VPN tunnel is established, all our Internet traffic will usually be routed over the VPN connection, i.e. via the VPN tunnel. As a result, when we try to access an Internet service or web application, they won't see our public IP address but the VPN server’s. This is why some Internet users connect over VPN to circumvent geographical restrictions. Also, the local ISP will only see encrypted traffic, which limits its ability to censor Internet access.

Put another way, if a user connects to a VPN server in Japan, they will appear to the servers they access as if located in Japan. These servers will customise their experience accordingly, such as redirecting them to the Japanese version of the service.

Finally, although in many scenarios, one would establish a VPN connection to route all the traffic over the VPN tunnel, some VPN connections don’t do this. The VPN server may be configured to give you access to a private network but not to route your traffic. Also, some VPN servers leak your actual IP address, although they are expected to route all your traffic over the VPN. Depending on why you are using a VPN connection, you might need to run a few more tests, such as a DNS leak test.

Finally, some countries consider using VPNs illegal and even punishable. Please check the local laws and regulations before using VPNs, especially while travelling.

#### What would you use to connect the various company sites so that users at a remote office can access resources located within the main branch?

Answer: VPN

### Task 8: Closing Notes

In this room, we covered three main approaches to secure network traffic.

The first approach is to use TLS, which provides a convenient way to secure many protocols, such as HTTP, SMTP, and POP3. Protocols secured with TLS usually get an S, for Secure, added to their names, such as HTTPS, SMTPS, and POP3S.

The second approach to secure network traffic is to use SSH. Although SSH is mainly used for remote access, it can also transfer files securely and establish secure tunnels. Creating an SSH tunnel is a solid choice if you want to pass the traffic of a plaintext protocol, such as VNC.

The last approach we covered to secure network traffic is using VPN connections. A VPN connection is usually the perfect option for connecting two company branches.

We'll finish this room with a hands-on challenge.

We have set the browser to log the session’s TLS keys so we can look more closely at the traffic using Wireshark. This logging was achieved by adding an extra option to the browser shortcut. Executing `chromium --ssl-key-log-file=~/ssl-key.log` dumps the TLS keys to the `ssl-key.log` file.

The packet capture file is called `randy-chromium.pcapng` and is saved in the `Documents` folder. When you open the packet capture file in Wireshark, you can configure Wireshark to use the `ssl-key.log` file so that all the TLS traffic gets decrypted. You can see the five steps to achieve this in the two screenshots below.

![Access TLS Preferences](Access_TLS_Preferences.png)

First, after right-clicking anywhere, choose “Protocol Preferences.” From the submenu, select “Transport Layer Security.” Thirdly, click on “Open Transport Layer Security preferences.”

![Set TLS Preferences](Set_TLS_Preferences.png)

#### One of the packets contains login credentials. What password did the user submit?

Hint: Check packet number 366.

Answer: `THM{<REDACTED>}`

