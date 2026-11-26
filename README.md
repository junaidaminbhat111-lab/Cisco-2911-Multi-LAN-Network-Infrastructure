# Cisco-2911-Multi-LAN-Network-Infrastructure
This project demonstrates the design and implementation of a multi-LAN network infrastructure using Cisco Packet Tracer and a Cisco 2911 router.

<h1 align="center">🌐 Cisco 2911 Multi-LAN Network Infrastructure</h1>

<p align="center">
  <b>SOHO Network Design | Multi-LAN Connectivity | Centralized Switching</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-blue?style=for-the-badge" alt="Cisco Packet Tracer">
  <img src="https://img.shields.io/badge/Router-Cisco%202911-green?style=for-the-badge" alt="Cisco 2911">
  <img src="https://img.shields.io/badge/Project-Completed-success?style=for-the-badge" alt="Completed">
</p>

<hr>

<h2>📌 Project Overview</h2>

<p>
This project demonstrates the design and implementation of a
<b>Multi-LAN Network Infrastructure</b> using Cisco Packet Tracer
and a Cisco 2911 router.
</p>

<p>
The network is designed with three access switches connected to a
central distribution switch. It includes six client PCs and two
dedicated servers connected across three separate IP networks.
The Cisco 2911 router provides connectivity between the network
segments.
</p>

<p>
The project demonstrates practical networking concepts such as
IPv4 addressing, switching, routing, network segmentation,
server connectivity and network troubleshooting.
</p>

<hr>

<h2>🖥️ Network Topology</h2>

<p align="center">
  <img src="topology/Multi-LAN-Network-Topology.png"
       alt="Cisco 2911 Multi-LAN Network Topology"
       width="100%">
</p>

<p align="center">
  <i>Multi-LAN network topology created using Cisco Packet Tracer.</i>
</p>

<hr>

<h2>🏗️ Network Architecture</h2>

<table>
  <tr>
    <th>Network Component</th>
    <th>Quantity</th>
  </tr>
  <tr>
    <td>Cisco 2911 Router</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Distribution Switch</td>
    <td>1</td>
  </tr>
  <tr>
    <td>Access Switches</td>
    <td>3</td>
  </tr>
  <tr>
    <td>Client PCs</td>
    <td>6</td>
  </tr>
  <tr>
    <td>Servers</td>
    <td>2</td>
  </tr>
  <tr>
    <td>Separate IP Networks</td>
    <td>3</td>
  </tr>
</table>

<h3>Network Design</h3>

<ul>
  <li><b>Access Layer:</b> Three access switches connect six client PCs.</li>
  <li><b>Distribution Layer:</b> A central distribution switch interconnects the access switches.</li>
  <li><b>Routing Layer:</b> A Cisco 2911 router connects the separate IP networks.</li>
  <li><b>Server Networks:</b> Two dedicated servers are connected to separate networks.</li>
</ul>

<hr>

<h2>📡 IP Addressing Scheme</h2>

<h3>LAN 1 – Client Network</h3>

<p><b>Network:</b> 192.168.1.0/24</p>

<table>
  <tr>
    <th>Device</th>
    <th>IP Address</th>
  </tr>
  <tr>
    <td>Router Gateway</td>
    <td>192.168.1.1</td>
  </tr>
  <tr>
    <td>PC1</td>
    <td>192.168.1.10</td>
  </tr>
  <tr>
    <td>PC0</td>
    <td>192.168.1.11</td>
  </tr>
  <tr>
    <td>PC3</td>
    <td>192.168.1.12</td>
  </tr>
  <tr>
    <td>PC2</td>
    <td>192.168.1.13</td>
  </tr>
  <tr>
    <td>PC5</td>
    <td>192.168.1.14</td>
  </tr>
  <tr>
    <td>PC4</td>
    <td>192.168.1.15</td>
  </tr>
</table>

<h3>LAN 2 – Server Network</h3>

<p><b>Network:</b> 192.168.2.0/24</p>

<table>
  <tr>
    <th>Device</th>
    <th>IP Address</th>
  </tr>
  <tr>
    <td>Router Gateway</td>
    <td>192.168.2.2</td>
  </tr>
  <tr>
    <td>Server1</td>
    <td>192.168.2.1</td>
  </tr>
</table>

<h3>LAN 3 – Server Network</h3>

<p><b>Network:</b> 10.0.0.0/24</p>

<table>
  <tr>
    <th>Device</th>
    <th>IP Address</th>
  </tr>
  <tr>
    <td>Router Gateway</td>
    <td>10.0.0.2</td>
  </tr>
  <tr>
    <td>Server0</td>
    <td>10.0.0.1</td>
  </tr>
</table>

<hr>

<h2>⚙️ Technologies and Tools</h2>

<ul>
  <li>Cisco Packet Tracer</li>
  <li>Cisco 2911 Router</li>
  <li>Ethernet Switches</li>
  <li>IPv4 Addressing</li>
  <li>LAN Networking</li>
  <li>Network Routing</li>
  <li>Network Troubleshooting</li>
  <li>ICMP / Ping</li>
</ul>

<hr>

<h2>🎯 Project Objectives</h2>

<ul>
  <li>Design and implement a multi-LAN network topology.</li>
  <li>Configure a Cisco 2911 router.</li>
  <li>Connect multiple access switches through a distribution switch.</li>
  <li>Configure separate IPv4 networks.</li>
  <li>Connect client computers and dedicated servers.</li>
  <li>Understand routing between separate networks.</li>
  <li>Perform connectivity testing and network troubleshooting.</li>
</ul>

<hr>

<h2>🧪 Network Connectivity Testing</h2>

<p>
Network connectivity can be tested using the
<b>ping</b> command.
</p>

<h3>Example Commands</h3>

<pre>
ping 192.168.1.1
ping 192.168.2.1
ping 10.0.0.1
</pre>

<p>
These tests help verify connectivity to the router and the servers.
Actual test results should be documented based on the simulation.
</p>

<hr>

<h2>📂 Repository Structure</h2>

<pre>
Cisco-2911-Multi-LAN-Network/
│
├── README.md
│
├── topology/
│   └── Multi-LAN-Network-Topology.png
│
├── packet-tracer/
│   └── Cisco-2911-Multi-LAN.pkt
│
└── documentation/
    └── Cisco_2911_Multi_LAN_Network_Project.pdf
</pre>

<hr>

<h2>📈 Skills Demonstrated</h2>

<ul>
  <li>Network Topology Design</li>
  <li>Cisco Router Configuration</li>
  <li>IPv4 Addressing and Subnetting</li>
  <li>Access and Distribution Switching</li>
  <li>Multi-LAN Architecture</li>
  <li>Server Connectivity</li>
  <li>Basic Network Troubleshooting</li>
  <li>Cisco Packet Tracer Simulation</li>
</ul>

<hr>

<h2>🚀 Project Status</h2>

<p>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge">
</p>

<p>
The network topology has been designed and implemented
in Cisco Packet Tracer.
</p>

<hr>

<h2>👨‍💻 Author</h2>

<h3>Junaid Amin Bhat</h3>

<p>
IT Support | Networking | System Troubleshooting
</p>

<hr>

<h2>📚 Disclaimer</h2>

<p>
This project is developed for educational purposes and
practical networking experience using Cisco Packet Tracer.
</p>

<p align="center">
  <b>⭐ If you find this project useful, consider starring the repository.</b>
</p>

