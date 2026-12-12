# Inter-VLAN Routing Using SVI and Router-on-a-Stick

A hands-on networking lab demonstrating inter-VLAN communication using two Layer 3 routing approaches: Switch Virtual Interface (SVI) and Router-on-a-Stick.

## Project Overview

This project explores how devices belonging to different VLANs and IP networks communicate through Layer 3 routing.

The topology illustrates two approaches:

- **Switch Virtual Interface (SVI):** Inter-VLAN routing using a Layer 3 switch.
- **Router-on-a-Stick:** Inter-VLAN routing using a router connected to a Layer 2 switch.

Connectivity was tested using VPCS commands and ICMP ping verification.

**Project Type:** Hands-on Networking Simulation Lab  
**Domain:** Computer Networking / CCNA Practice  
**Focus:** VLAN, Inter-VLAN Routing, IPv4 and Connectivity Testing

## Objectives

- Understand VLAN-based network segmentation.
- Understand the purpose of inter-VLAN routing.
- Explore SVI-based routing.
- Explore Router-on-a-Stick architecture.
- Understand IPv4 addressing and default gateways.
- Verify communication between different IP networks.
- Perform basic connectivity troubleshooting and testing.

## Network Topology

The topology contains two illustrated routing sections.

### 1. Switch Virtual Interface (SVI)

Components shown:

- CORE device
- L3-SW1
- PC1 – VLAN 10
- PC2 – VLAN 20

Networks displayed:

- VLAN 10 – 10.0.0.0
- VLAN 20 – 20.0.0.0

The topology also displays the CORE-to-router link addresses 1.0.0.1 and 1.0.0.2.

### 2. Router-on-a-Stick

Components shown:

- Router
- L2-SW2
- PC3 – VLAN 10
- PC4 – VLAN 20

Networks displayed:

- VLAN 10 – 30.0.0.0
- VLAN 20 – 40.0.0.0

## Network Topology Image

![Inter-VLAN Routing Topology](topology/network-topology.png)

## IP Addressing

The following client settings are directly visible in the supplied screenshots.

| Device | VLAN | IP Address | Default Gateway |
|---|---:|---|---|
| PC1 | 10 | 10.0.0.10/8 | 10.0.0.1 |
| PC4 | 20 | 40.0.0.10/8 | 40.0.0.1 |

Other network addresses displayed in the topology:

| Network | VLAN |
|---|---:|
| 10.0.0.0 | 10 |
| 20.0.0.0 | 20 |
| 30.0.0.0 | 10 |
| 40.0.0.0 | 20 |

The individual IP addresses and subnet masks of PC2 and PC3 are not available in the supplied screenshots.

## Technologies and Concepts

- VLAN (Virtual Local Area Network)
- Inter-VLAN Routing
- Switch Virtual Interface (SVI)
- Router-on-a-Stick
- Layer 2 and Layer 3 Networking
- IPv4 Addressing
- Default Gateway
- ICMP
- Ping Connectivity Testing
- VPCS

## Configuration and Implementation Summary

The topology illustrates two different inter-VLAN routing approaches.

### SVI

SVI provides a Layer 3 virtual interface associated with a VLAN on a Layer 3 switch.

It can act as the default gateway for devices in the corresponding VLAN.

### Router-on-a-Stick

Router-on-a-Stick uses a router connected to a Layer 2 switch to provide routing between VLANs.

The topology illustrates the router-based approach, but the actual router subinterface and switch trunk configurations are not included in the supplied evidence.

## Verification and Testing

VPCS commands visible in the screenshots:

### PC1

```bash
show ip
ping 30.0.0.10
```

Result: Five successful ICMP replies are visible in the screenshot.

### PC4

```bash
show ip
ping 10.0.0.10
```

Result: Five successful ICMP replies are visible in the screenshot.

These tests demonstrate successful communication between the tested IP networks.

## Screenshots

### Network Topology

![Network Topology](topology/network-topology.png)

### PC1 – IP Configuration and Ping Test

![PC1 Verification](screenshots/pc1-ip-and-ping-pc3.png)

### PC4 – IP Configuration and Ping Test

![PC4 Verification](screenshots/pc4-ip-and-ping-pc1.png)

## Learning Outcomes

Through this lab, I developed an understanding of:

1. VLAN-based network segmentation.
2. The purpose of inter-VLAN routing.
3. Differences between SVI and Router-on-a-Stick.
4. IPv4 addressing and default gateway configuration.
5. Basic VPCS commands.
6. ICMP-based connectivity verification.
7. Communication between different IP networks.

## Project Evidence and Limitations

This repository is based on the supplied two-page PDF.

The topology and client verification screenshots are included as project evidence.

Detailed router configurations, switch configurations, VLAN database outputs, trunk verification and device models were not included in the supplied document.

No production deployment is claimed.

## Suggested Future Improvements

- Include switch VLAN configuration evidence.
- Include SVI interface configuration.
- Include router subinterface configuration.
- Include trunk verification output.
- Include routing table screenshots.
- Test communication between all four PCs.
- Document the complete subnet masks and gateway addresses.

## Author

Shaik Mohamed Faizal

**Focus Areas:** Desktop Support | IT Support | Networking | CCNA | System Administration

**GitHub:** [https://github.com/shaikmohamedfaizalm]

**LinkedIn:** [https://www.linkedin.com/in/shaik-mohamed-faizal-m-3a6199294?utm_source=share_via&utm_content=profile&utm_medium=member_android]
