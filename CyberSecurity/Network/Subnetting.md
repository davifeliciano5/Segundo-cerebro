Subnetting is the process of dividing a large IP network into smaller logical networks called subnets. Each subnet allows devices to communicate efficiently, improving network performance, security, and manageability
- Each department is assigned a separate subnet
- Devices within a department communicate using their own subnet
- Inter-department traffic is routed through a router
- Broadcast traffic is limited to each subnet
- Network performance, security, and management are improved

## Need for Subnetting

Subnetting enables a single IP network to be divided into smaller, logical networks, allowing for efficient IP address usage, improved performance, and enhanced security control. Let's consider a company that follows classful addressing. It has a Class C network (192.168.1.0/24) with 256 IP addresses.

### Without subnetting:

- All departments share the same network
- Only 80 IP addresses are used, leaving 176 unused
- Broadcast traffic floods the entire network
- Devices from different departments can access each other freely

### With subnetting:

- The network is divided into three smaller subnets
- Each department receives only the IPs it needs
- Traffic remains within each subnet, improving performance
- Departments are logically isolated, improving security
- IP addresses are used efficiently, with room for future growth

## Key Concept

****IP Addressing:**** An [IP address](https://www.geeksforgeeks.org/computer-science-fundamentals/what-is-an-ip-address/) uniquely identifies a device on a network and is divided into logical parts to support routing and communication. An IPv4 address is a 32-bit value written as four octets separated by dots (for example, 192.168.1.1).

- ****Network portion:**** Identifies the network to which the device belongs
- ****Host portion:**** Identifies the specific device within that network

In classful IPv4 addressing, IP addresses are divided into classes based on how many bits are used for the network ID and host ID.

### Subnet Mask

A [****subnet mask****](https://www.geeksforgeeks.org/computer-networks/role-of-subnet-mask/) is a 32-bit number used in IP addressing to separate the network portion of an [IP address](https://www.geeksforgeeks.org/computer-science-fundamentals/what-is-an-ip-address/) from the host portion.

- It helps computers and devices determine which part of an IP address refers to the network they are present,
- And which part refers to their specific location or address within that network.

### ****CIDR Notation: A Simplified Approach to Subnetting****

Instead of using a long subnet mask (e.g., 255.255.255.0), CIDR uses a simple format like /24. The number after the slash (/n) represents the number of bits used for the network portion of the IP address.

## Working

The working of subnets starts in such a way that firstly it divides the subnets into smaller subnets. For communicating between subnets, routers are used. Each subnet allows its linked devices to communicate with each other. Subnetting for a network should be done in such a way that it does not affect the network bits.

In class C the first 3 octets are network bits so it remains as it is. 

- ****For Subnet-1:**** The first bit which is chosen from the host id part is zero and the range will be from (193.1.2.00000000 till you get all 1's in the host ID part i.e, 193.1.2.01111111) except for the first bit which is chosen zero for subnet id part.

## Advantages

- ****Improved Security:**** Subnets isolate departments, preventing unauthorized access (e.g., HR data hidden from Sales).
- ****Traffic Prioritization:**** Critical subnets (e.g., Sales hosting video conferences) can get higher priority.
- ****Easier Maintenance:**** Smaller, segmented networks are simpler to manage.

## Disadvantages

- ****Extra Overhead:**** Each subnet wastes 2 IP addresses (network ID and broadcast address).
- ****Higher Cost:**** Subnetting often requires additional devices like routers and switches, increasing expenses.
- ****More Complexity:**** Compared to a single flat network, subnetting adds extra steps in communication and requires careful planning.