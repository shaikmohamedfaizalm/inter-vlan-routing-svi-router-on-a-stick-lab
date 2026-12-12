# Project Analysis – Inter-VLAN Routing Using SVI and Router-on-a-Stick

## 1. Project identification

The supplied two-page PDF shows a networking lab topology illustrating two inter-VLAN routing approaches:

- Switch Virtual Interface (SVI), shown on the left side.
- Router-on-a-Stick, shown on the right side.

The PDF contains a topology diagram and two VPCS endpoint verification screenshots. It does not identify the exact simulator, device models, or provide router/switch CLI configuration exports.

## 2. Project objective

The topology illustrates how devices in different VLANs and IP networks can communicate using Layer 3 routing. The screenshots provide examples of successful communication between selected endpoints.

## 3. Topology and devices

### SVI side – left side of page 1

The diagram shows:
- CORE device
- L3-SW1
- PC1 in VLAN 10, network 10.0.0.0
- PC2 in VLAN 20, network 20.0.0.0

### Router-on-a-Stick side – right side of page 1

The diagram shows:
- Router
- L2-SW2
- PC3 in VLAN 10, network 30.0.0.0
- PC4 in VLAN 20, network 40.0.0.0

The link between CORE and the router is labelled 1.0.0.1 on the CORE side and 1.0.0.2 on the router side. The PDF does not show complete interface or subnet-mask details for this link.

## 4. Four networks shown

| Section | VLAN | Network shown in topology |
|---|---:|---|
| SVI | 10 | 10.0.0.0 |
| SVI | 20 | 20.0.0.0 |
| Router-on-a-Stick | 10 | 30.0.0.0 |
| Router-on-a-Stick | 20 | 40.0.0.0 |

The same VLAN number appears in both illustrated sections, but the network addresses shown are different.

## 5. Client addressing visible in the PDF

| PC | VLAN | IP address / mask | Default gateway |
|---|---:|---|---|
| PC1 | 10 | 10.0.0.10/8 | 10.0.0.1 |
| PC2 | 20 | Not visible | Not visible |
| PC3 | 10 | Not visible | Not visible |
| PC4 | 20 | 40.0.0.10/8 | 40.0.0.1 |

The /8 mask is explicitly visible in the PC1 and PC4 `show ip` outputs only. PC2 and PC3 host addresses and masks are not shown.

## 6. Technologies and concepts represented

- VLAN 10 and VLAN 20
- Inter-VLAN routing
- SVI concept
- Router-on-a-Stick concept
- IPv4 addressing
- Default gateway
- VPCS command-line output
- ICMP ping connectivity testing

The topology is consistent with a trunk connection for Router-on-a-Stick, but no trunk configuration or explicit 802.1Q command is shown. These are not documented as verified configurations.

## 7. Commands visible in screenshots

PC1, page 1:
```text
show ip
ping 30.0.0.10
```

PC4, page 2:
```text
show ip
ping 10.0.0.10
```

## 8. Devices

| Label in diagram | Description supported by the PDF |
|---|---|
| CORE | Core device shown on SVI side |
| L3-SW1 | Layer 3 switch label shown on SVI side |
| Router | Router shown on Router-on-a-Stick side |
| L2-SW2 | Layer 2 switch label shown on Router-on-a-Stick side |
| PC1–PC4 | Virtual PCs shown in topology and/or terminal screenshots |

Exact hardware models are not identified.

## 9. Learning outcomes

This lab provides evidence of practice with:
- VLAN segmentation concepts.
- The purpose of inter-VLAN routing.
- The difference between SVI and Router-on-a-Stick approaches at a conceptual level.
- Reading IPv4 address and default gateway details.
- Using VPCS `show ip` and `ping` commands.
- Recording successful endpoint connectivity tests.

## 10. Evidence limitations

The supplied PDF does not include:
- Router or switch running configurations.
- VLAN database output.
- SVI interface configuration.
- Router subinterface configuration.
- Trunk status output.
- Routing table output.
- Complete IP settings for PC2 and PC3.
- Exact simulator name or hardware models.

No missing configurations or values have been invented.
