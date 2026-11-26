# Cisco-2911-Multi-LAN-Network-Infrastructure
This project demonstrates the design and implementation of a multi-LAN network infrastructure using Cisco Packet Tracer and a Cisco 2911 router.
The network connects three separate IP networks through a central router. It includes multiple access switches, a distribution switch, six client computers and two dedicated servers.

The project demonstrates practical networking concepts including IP addressing, switching, routing, LAN segmentation, server connectivity and network troubleshooting.

# Network Architecture

Component

Quantity

Cisco 2911 Router  1

Distribution Switch  1

Access Switches  3

Client PCs  6

Servers  2

Separate IP Networks  3

# IP Addressing Scheme

# LAN 1 – Client Network

Network: 192.168.1.0/24

# Device                       # IP Address
 __________________________________________                         
 Router Gateway                192.168.1.1

 PC1                           192.168.1.10

 PC0                           192.168.1.11

 PC3                           192.168.1.12

 PC2                           192.168.1.13

 PC5                           192.168.1.14

 PC4                           192.168.1.15



LAN 2 – Server Network

Network: 192.168.2.0/24

Device

IP Address

Router Gateway

192.168.2.2

Server1

192.168.2.1

LAN 3 – Server Network

Network: 10.0.0.0/24

Device

IP Address

Router Gateway

10.0.0.2

Server0

10.0.0.1

Network Topology

The network follows a hierarchical switching design:

Client PCs connect to three access switches.

Access switches connect to a central distribution switch.

The distribution switch connects to the Cisco 2911 router.

The router connects to three separate IP networks.

Two dedicated servers are connected to their respective networks.

Router Configuration

The Cisco 2911 router provides Layer 3 connectivity between the three networks using separate router interfaces.

The router interfaces are configured with the following IP addresses:

192.168.1.1

192.168.2.2

10.0.0.2

Default Gateway Configuration

Network

Default Gateway

192.168.1.0/24

192.168.1.1

192.168.2.0/24

192.168.2.2

10.0.0.0/24

10.0.0.2

Connectivity Testing

Network connectivity is verified using the ICMP ping command.

Example commands:

ping 192.168.1.1
ping 192.168.2.1
ping 10.0.0.1

Successful ping responses confirm connectivity to the tested devices.

Technologies Used

Cisco Packet Tracer

Cisco 2911 Router

Ethernet Switching

IPv4 Addressing

Multi-LAN Architecture

Network Routing

Server Connectivity

ICMP / Ping Testing

Project Objectives

Design a multi-LAN network infrastructure.

Configure a Cisco 2911 router.

Connect multiple access switches through a distribution switch.

Configure separate IP networks.

Establish communication between network segments.

Connect dedicated servers to separate LANs.

Perform network connectivity testing and troubleshooting.

Project Status

Completed

Author

Junaid Amin Bhat

IT Support | Networking | System Troubleshooting

Tools

Cisco Packet Tracer

Disclaimer

This project is developed for educational purposes and practical networking experience.
