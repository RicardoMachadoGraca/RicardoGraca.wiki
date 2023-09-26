# **Readings: Network scanning with NMAP**

Below you will find reading material and additional resources that support today’s topic and the upcoming lecture.

Review the Submission Instructions for guidance on completing and submitting this assignment.


[**What is a Port Scanner and How Does it Work?**](https://www.varonis.com/blog/port-scanning-techniques/)
- A port scanner is a computer program that checks network ports for one of three possible statuses – open, closed, or filtered.

**What is a port? Describe it with an analogy that would help a family member understand.**
- A port is like a labeled door in your computer (house) that helps data packets (visitors) find the right program or service (room) they need to interact with. It's a way for your computer to manage and organize the different activities and services it offers, just like rooms in a house are used for various purposes.

**What does a port scanner send to a port to check the current status?**
-  A port scanner sends a network packet to a specific port on a target system to check the current status of that port. The type of packet sent and the response received can provide information about whether the port is open, closed, or filtered by a firewall. 

**When a port scanner sends a request to connect, what are the three possible responses? Describe them.**
- Open: If the port is open, the target system responds with a "SYN-ACK" packet
  Closed: If the port is closed, the target system responds with a "RST" (Reset) packet. 
  Filtered: If the port is filtered, the target system may not respond at all, or it may respond with no clear indication of whether the port is open or closed.

**What is the difference between TCP and UDP?**
- The main difference between TCP (transmission control protocol) and UDP (user datagram protocol) is that TCP is a connection-based protocol and UDP is connectionless. While TCP is more reliable, it transfers data more slowly. UDP is less reliable but works more quickly

[**Common Ports**](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

**List and describe the ports used for the following:**

- Telnet (Port 23): Telnet is an unencrypted remote login protocol.
It allows users to log into remote computers and execute commands as if they were directly connected to that computer.


- SSH (Port 22) - (Secure Shell) is a secure remote login and file transfer protocol.
It provides encrypted communication, making it a more secure alternative to Telnet for remote access.

- DNS (Port 53) - (Domain Name System) is responsible for translating domain names into IP addresses.
It is essential for internet navigation, as it helps resolve human-readable domain names to numerical IP addresses.

- SMTP (Port 25) - (Simple Mail Transfer Protocol) is used for sending email messages.
It handles the transmission of email from the sender to the recipient's email server.

- HTTP (Port 80) - (Hypertext Transfer Protocol) is used for serving web pages and other resources over the internet.
It allows web browsers to communicate with web servers.

- HTTPS (Port 443) - (Hypertext Transfer Protocol Secure) is a secure version of HTTP that encrypts web traffic.
It ensures secure and encrypted communication between web browsers and web servers.

- RDP (Port 3389) - (Remote Desktop Protocol) is a proprietary protocol developed by Microsoft for remote desktop access.
It enables users to remotely control a Windows computer over the network.

- Ping (ICMP Echo Request/Reply) - Ping is not associated with a specific port because it operates at the ICMP (Internet Control Message Protocol) layer.
It is used for network testing and troubleshooting.
Ping sends ICMP Echo Request packets to a target host and receives ICMP Echo Reply packets in response to check network connectivity and measure round-trip times.

## Things I want to know more about