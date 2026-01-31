# Week 05 Tutorial Activities

## Task 1: Knowledge Test  
**Status:** Completed  

---

## Task 2: View Routing Table  

### Routing Table Screenshot  
![Routing Table](images/week5-task2-routing-table.png)

### Description of Routing Table Rows  

The routing table displays how my computer routes network traffic to different destinations. Each row represents a specific routing rule:

**Row 1 - Default Gateway (0.0.0.0/0):**  
This is the default route used when no specific route matches the destination. All traffic to unknown destinations is sent to the default gateway router. The gateway forwards packets to external networks and the internet.

**Row 2 - Loopback Network (127.0.0.0/8):**  
This represents the loopback interface used for local testing and inter-process communication on the same machine. Any packet sent to 127.x.x.x stays within the computer and doesn't go to the network.

**Row 3 - Local Network (192.168.x.0/24 or similar):**  
This is the directly connected local network. Packets destined for devices on the same LAN are delivered directly without going through a router. The interface is the local network adapter.

**Row 4 - Broadcast Address:**  
This route handles broadcast packets sent to all devices on the local network. Broadcast addresses typically end in .255 for a /24 network.

**Row 5 - Multicast Range (224.0.0.0/4):**  
This handles multicast traffic used for one-to-many communication. Multicast allows efficient distribution of data to multiple recipients simultaneously.

---

## Task 3: IP Network Design  

### Team Members  
**Working individually for this task**

### A. IP Address Assignment Table  

Based on Student ID **12318537**, the network addresses are derived as follows:
- **LAN 1:** 18.53.0.0/24  
- **LAN 2:** 85.37.0.0/24  
- **WAN:** 10.0.0.0/24  

| Device | Interface | IP Address | Network | Subnet Mask | Default Gateway |
|--------|-----------|------------|---------|-------------|-----------------|
| **Router 1** | eth0 | 18.53.0.1 | 18.53.0.0/24 | 255.255.255.0 | - |
| **Router 1** | eth1 | 10.0.0.1 | 10.0.0.0/24 | 255.255.255.0 | - |
| **Switch 1** | - | No IP (Layer 2) | - | - | - |
| **PC1** | eth0 | 18.53.0.10 | 18.53.0.0/24 | 255.255.255.0 | 18.53.0.1 |
| **PC2** | eth0 | 18.53.0.11 | 18.53.0.0/24 | 255.255.255.0 | 18.53.0.1 |
| **PC3** | eth0 | 18.53.0.12 | 18.53.0.0/24 | 255.255.255.0 | 18.53.0.1 |
| **Router 2** | eth0 | 85.37.0.1 | 85.37.0.0/24 | 255.255.255.0 | - |
| **Router 2** | eth1 | 10.0.0.2 | 10.0.0.0/24 | 255.255.255.0 | - |
| **Switch 2** | - | No IP (Layer 2) | - | - | - |
| **PC4** | eth0 | 85.37.0.10 | 85.37.0.0/24 | 255.255.255.0 | 85.37.0.1 |
| **PC5** | eth0 | 85.37.0.11 | 85.37.0.0/24 | 255.255.255.0 | 85.37.0.1 |

---

### B. Network Diagram  
![Network Topology](images/week5-task3-network-diagram.png)

The network consists of two LANs connected via a WAN link:
- **LAN 1 (18.53.0.0/24):** Contains 3 PCs connected through Switch 1 to Router 1
- **WAN (10.0.0.0/24):** 1 Gb/s Ethernet point-to-point link connecting Router 1 and Router 2
- **LAN 2 (85.37.0.0/24):** Contains 2 PCs connected through Switch 2 to Router 2

---

### C. Routing Tables  

#### Router 1 Routing Table  
| Destination Network | Subnet Mask | Next Hop | Interface | Metric |
|---------------------|-------------|----------|-----------|--------|
| 18.53.0.0 | 255.255.255.0 | - | eth0 | 0 |
| 10.0.0.0 | 255.255.255.0 | - | eth1 | 0 |
| 85.37.0.0 | 255.255.255.0 | 10.0.0.2 | eth1 | 1 |

**Explanation:** Router 1 has direct connections to LAN 1 and the WAN. To reach LAN 2, it forwards packets to Router 2 at 10.0.0.2.

---

#### Router 2 Routing Table  
| Destination Network | Subnet Mask | Next Hop | Interface | Metric |
|---------------------|-------------|----------|-----------|--------|
| 85.37.0.0 | 255.255.255.0 | - | eth0 | 0 |
| 10.0.0.0 | 255.255.255.0 | - | eth1 | 0 |
| 18.53.0.0 | 255.255.255.0 | 10.0.0.1 | eth1 | 1 |

**Explanation:** Router 2 has direct connections to LAN 2 and the WAN. To reach LAN 1, it forwards packets to Router 1 at 10.0.0.1.

---

#### PC1 Routing Table (18.53.0.10)  
| Destination Network | Subnet Mask | Next Hop | Interface | Metric |
|---------------------|-------------|----------|-----------|--------|
| 18.53.0.0 | 255.255.255.0 | - | eth0 | 0 |
| 0.0.0.0 | 0.0.0.0 | 18.53.0.1 | eth0 | 1 |

**Explanation:** PC1 is directly connected to LAN 1. All other traffic is sent to the default gateway (Router 1).

---

#### PC4 Routing Table (85.37.0.10)  
| Destination Network | Subnet Mask | Next Hop | Interface | Metric |
|---------------------|-------------|----------|-----------|--------|
| 85.37.0.0 | 255.255.255.0 | - | eth0 | 0 |
| 0.0.0.0 | 0.0.0.0 | 85.37.0.1 | eth0 | 1 |

**Explanation:** PC4 is directly connected to LAN 2. All other traffic is sent to the default gateway (Router 2).

*Note: PC2, PC3, and PC5 have identical routing table structures to PC1 and PC4 respectively.*

---

### D. ICMP Packet Diagram  

**Scenario:** PC1 (18.53.0.10) sends a ping to PC4 (85.37.0.10)

![ICMP Packet Structure](images/week5-task3-packet-diagram.png)

#### Packet Captured at Router 1 (eth1 - WAN interface)

**Ethernet Frame:**
- **Source MAC:** MAC address of Router 1's eth1 interface (10.0.0.1)
- **Destination MAC:** MAC address of Router 2's eth1 interface (10.0.0.2)
- **EtherType:** 0x0800 (IPv4)

**IP Packet:**
- **Source IP:** 18.53.0.10 (PC1)
- **Destination IP:** 85.37.0.10 (PC4)
- **Protocol:** 1 (ICMP)
- **TTL:** 63 (decremented from original 64)

**ICMP Message:**
- **Type:** 8 (Echo Request)
- **Code:** 0
- **Identifier:** 0x0001
- **Sequence Number:** 0x0001

---

### MAC Addresses in the Ethernet Frame

The MAC addresses change at each network segment as the packet travels from PC1 to PC4:

**Segment 1 (LAN 1):** 
- Source MAC: PC1's MAC address
- Destination MAC: Router 1 eth0's MAC address

**Segment 2 (WAN) - Captured Here:**
- Source MAC: Router 1 eth1's MAC address
- Destination MAC: Router 2 eth1's MAC address

**Segment 3 (LAN 2):**
- Source MAC: Router 2 eth0's MAC address
- Destination MAC: PC4's MAC address

**Key Concept:** While IP addresses remain constant throughout the journey (end-to-end), MAC addresses change at each hop (hop-by-hop) because they only have meaning within their local network segment.

---

## Task 4: Academic Integrity Outcomes  

### Selected Scenario: AI Assistant Misuse

**Scenario Description:**  
Emma is struggling with a programming assignment. She uses ChatGPT to generate the entire code solution, copies it directly with minor variable name changes, and submits it as her own work without declaring the AI assistance. The assignment guidelines stated "you may use AI tools for research and understanding concepts, but all submitted code must be your own work."

---

### Summary of Outcomes According to CQU Policy

**Breach Level:** Level 2 (Moderate) - Submitting AI-generated work as one's own without declaration

**Likely Outcomes:**
- Zero for the assessment
- Possible fail in the unit
- Academic misconduct notation on transcript
- Mandatory academic integrity training module
- Investigation into other submitted work for patterns

**Fairness Assessment:**  
The outcome is fair to Emma because the assignment guidelines clearly stated acceptable AI use boundaries. It is essential for honest students who spent time genuinely learning and coding themselves.

---

### Two Recommendations to Avoid Academic Integrity Problems

**Recommendation 1: Use AI as a Learning Tool, Not a Replacement**

Students should use AI tools like ChatGPT to understand concepts, explain algorithms, and debug errors, but never to generate final submissions. Always write your own code or content from scratch. If any AI assistance is used, declare it clearly in your submission. Remember that the goal of education is learning and skill development, not just completing assignments. Ask yourself: "Will I be able to explain and defend this work in an exam or interview?"

**Recommendation 2: Start Early and Seek Legitimate Help**

Begin assignments when they are released to allow adequate time for genuine learning and problem-solving. If struggling, attend tutorials, help sessions, and office hours. Use university support services such as writing centers, academic skills workshops, and peer tutoring. Form study groups for collaborative learning while respecting individual work boundaries. Communicate with instructors early if experiencing difficulties—they can provide guidance or extensions. Temporary time pressure is never worth the long-term consequences of academic misconduct.

---

## Task 5: IP Address Lookup  

### Test 1: Current Network Connection



![IP Address Lookup](images/week5-task5-ip-lookup.png)

**IPv4 Address Displayed:** 122.150.184.112  
**IPv6 Address Displayed:** 2403:4800:39a4:f800:8c0f:1d16:e648:9968  
**ISP Detected:** Vocus Pty Ltd  
**Location Identified:** Melbourne, Victoria, Australia  
**Accuracy:** The website identified the location as Melbourne, Victoria, which shows the city and state level accuracy. However, this represents the ISP's infrastructure location or VPN server location, not my actual physical address.

**What is Identified:**
- The IP address shown (122.150.184.112) is the public IP assigned by my ISP
- Both IPv4 and IPv6 addresses are displayed
- The location shown (Melbourne, Australia) is based on the ISP registration data
- The ISP name is accurately detected as Vocus Pty Ltd
- My computer's private IP on the local network is not visible due to NAT

---

