Readings: Network Segmentation

Reading
# **[CIDR Block Notation Explained in 2 Minutes]**(https://medium.com/@acropoiesis/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

**What is CIDR notation? **
- It represents an IP address and a suffix that indicates network identifier bits in a specified format.

**a CIDR block?** 
- CIDR blocks represent groups of IP addresses that have the same network prefixes and number of bits. Combining CIDR blocks that share a network prefix into a larger routing network is called [supernetting](https://www.geeksforgeeks.org/supernetting-in-network-layer/), the single most important trait of CIDR.
IP addresses with an identical address prefix in their binary notation and the same number of bits are always a part of the same CIDR block.


How many octets are found in an IPv4 address?
- An IPv4 address is a 32-bit address that has four octets of 8 bits. 

**Setting binary aside and using the decimal system, what is the range of numbers found in an octet?**
- The range in a octer is 0-255

**What does the final digit after the “/” represent in an IPv4 address?**
- It means that the first 24 bits of the IP address are the "subnet". It means that the first 24 bits of items on your network are the same. As you add new computers, you only have 8 bits remaining (remember, an IP is a 32-bit number) for addressing new devices.

How many IP addresses are in the CIDR block 10.0.0.0/24?
- Because you have 8 bits worth of addressability, in this example, you may only add 255 devices





# [**What Is Network Segmentation and Why It Matters?**] (https://www.comptia.org/blog/security-awareness-training-network-segmentation)

**In your own words, describe network segmentation.**
- It's way to divide a network into multiple subnets, by doing that we create other smaller networks. We can prevent data breaches and improve performance and security if we do it correctly. It can be done both physically with hardware, or not-physically like online or with software. 

**Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?**
- A well-configured firewall is essential for network security, it should not be considered a replacement for network segmentation. Network security should follow the principle of defense in depth and a firewall is just one layer of defense. Network segmentation adds an additional layer by dividing the network into smaller, isolated segments, making it harder for an attacker to move laterally within the network if they breach one segment.

**What is a screened subnet?**
- A screened subnet, or triple-homed firewall, refers to a network architecture where a single firewall is used with three network interfaces. It provides additional protection from outside cyber attacks by adding a perimeter network to isolate or separate the internal network from the public-facing internet.

**Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?**
- Physical Control

## Things I want to know more about