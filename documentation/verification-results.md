# Verification Results – Inter-VLAN Routing Lab

This document records only the endpoint commands and results visible in the supplied `original-intervlan.pdf`.

## Test 1 – PC1 to 30.0.0.10

**Evidence location:** Page 1

### PC1 details shown by `show ip`

```text
NAME       : VPC1[1]
IP/MASK    : 10.0.0.10/8
GATEWAY    : 10.0.0.1
DNS        :
MAC        : 00:50:79:66:68:73
LPORT      : 20000
RHOST:PORT : 127.0.0.1:30000
MTU        : 1500
```

### Commands visible

```text
show ip
ping 30.0.0.10
```

### Observed result

The screenshot shows five successful ICMP replies from `30.0.0.10`.

The visible output includes:
- `icmp_seq=1` through `icmp_seq=5`
- Reply size: 84 bytes
- TTL: 62
- Response times displayed for all five replies

**Conclusion:** The screenshot demonstrates successful ping reachability from PC1 to `30.0.0.10`.

## Test 2 – PC4 to 10.0.0.10

**Evidence location:** Page 2

### PC4 details shown by `show ip`

```text
NAME       : VPC4[1]
IP/MASK    : 40.0.0.10/8
GATEWAY    : 40.0.0.1
DNS        :
MAC        : 00:50:79:66:68:78
LPORT      : 20000
RHOST:PORT : 127.0.0.1:30000
MTU        : 1500
```

### Commands visible

```text
show ip
ping 10.0.0.10
```

### Observed result

The screenshot shows five successful ICMP replies from `10.0.0.10`.

The visible output includes:
- `icmp_seq=1` through `icmp_seq=5`
- Reply size: 84 bytes
- TTL: 62
- Response times displayed for all five replies

**Conclusion:** The screenshot demonstrates successful ping reachability from PC4 to `10.0.0.10`.

## Overall verification summary

| Source | Destination | Result visible in PDF |
|---|---|---|
| PC1 (`10.0.0.10`) | `30.0.0.10` | Five successful replies |
| PC4 (`40.0.0.10`) | `10.0.0.10` | Five successful replies |

These tests demonstrate successful communication for the two endpoint pairs shown. The PDF does not show tests for every possible PC pair, packet captures, or the complete routing path and device configurations.

## Suggested additional tests (not shown as completed)

If the original lab is available, consider capturing:
- PC1 to PC2
- PC1 to PC4
- PC2 to PC3
- PC3 to PC4
- VLAN and trunk verification
- SVI and router subinterface status
- Routing table output

These are recommendations for further evidence, not claims about tests already performed.
