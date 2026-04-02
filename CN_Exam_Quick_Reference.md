# Computer Networks - Exam Quick Reference
## Behrouz Forouzan - Complete Study Guide

---

# MODULE 3: DATA LINK LAYER

## Flow Control Formulas

| Protocol | Efficiency | Condition |
|----------|-----------|-----------|
| **Stop-and-Wait** | 1/(1+2a) | a = tₚ/tₜ |
| **Sliding Window** | W/(1+2a) | If W < 1+2a |
| **Sliding Window** | 100% | If W ≥ 1+2a |

**Key Variables:**
- tₚ = Propagation time = Distance/Speed
- tₜ = Transmission time = Frame Size/Bandwidth
- a = Propagation time / Transmission time

## Sliding Window Protocols

### Go-Back-N ARQ
- **Sender Window:** Wₛ ≤ 2ⁿ - 1
- **Receiver Window:** 1
- **On Error:** Retransmit N frames
- **ACK Type:** Cumulative

### Selective Repeat ARQ
- **Sender Window:** Wₛ ≤ 2ⁿ⁻¹
- **Receiver Window:** Wₛ
- **On Error:** Retransmit 1 frame only
- **ACK Type:** Individual

### Why 2ⁿ⁻¹ for Selective Repeat?
Prevents overlapping sequence numbers causing duplicate acceptance errors.

## Multiple Access Protocols

| Protocol | Throughput Formula | Max Efficiency |
|----------|-------------------|----------------|
| **Pure ALOHA** | S = G × e^(-2G) | 18.4% at G=0.5 |
| **Slotted ALOHA** | S = G × e^(-G) | 36.8% at G=1.0 |

### CSMA/CD
- **Minimum Frame:** Frame transmission time ≥ 2 × Propagation delay
- **Ethernet Min Frame:** 64 bytes (512 bits at 10 Mbps)
- **Backoff:** After i-th collision, wait K slots, K ∈ [0, 2ⁱ - 1]

### CSMA/CA (WiFi)
- Uses DIFS, SIFS timing
- RTS/CTS for hidden terminal problem
- No collision detection (can't transmit and receive simultaneously)

## Ethernet (IEEE 802.3)

### Frame Format
```
[Preamble 7B][SFD 1B][Dest MAC 6B][Src MAC 6B][Type/Len 2B][Data 46-1500B][FCS 4B]
Min: 64 bytes | Max: 1518 bytes
```

### MAC Address
- 48 bits (6 bytes)
- First 3 bytes: OUI (manufacturer)
- Bit 0: 0=Unicast, 1=Multicast
- Bit 1: 0=Global, 1=Local

### Ethernet Variants
| Standard | Speed | Medium |
|----------|-------|--------|
| 10Base-T | 10 Mbps | UTP Cat 3 |
| 100Base-TX | 100 Mbps | UTP Cat 5 |
| 1000Base-T | 1 Gbps | UTP Cat 5e |
| 10GBase-T | 10 Gbps | UTP Cat 6a |

## WiFi (IEEE 802.11)

### Frequency & Rates
| Standard | Frequency | Max Rate |
|----------|-----------|----------|
| 802.11b | 2.4 GHz | 11 Mbps |
| 802.11a | 5 GHz | 54 Mbps |
| 802.11g | 2.4 GHz | 54 Mbps |
| 802.11n | 2.4/5 GHz | 600 Mbps |
| 802.11ac | 5 GHz | 3.47 Gbps |

### WiFi Frame Addresses
| To/From AP | Addr1 | Addr2 | Addr3 |
|------------|-------|-------|-------|
| To AP | AP | Source | Dest |
| From AP | Dest | AP | Source |

---

# MODULE 4: NETWORK LAYER

## IPv4 Addressing

### Classful Addressing

| Class | Range | Network Bits | Host Bits | Default Mask |
|-------|-------|--------------|-----------|--------------|
| A | 1-126 | 8 | 24 | /8 |
| B | 128-191 | 16 | 16 | /16 |
| C | 192-223 | 24 | 8 | /24 |
| D | 224-239 | Multicast | - | - |
| E | 240-255 | Reserved | - | - |

### Special Addresses
| Address | Purpose |
|---------|---------|
| 127.0.0.0/8 | Loopback |
| 10.0.0.0/8 | Private Class A |
| 172.16.0.0/12 | Private Class B |
| 192.168.0.0/16 | Private Class C |
| 169.254.0.0/16 | Link-local (APIPA) |

### Subnetting Formulas
```
Hosts per subnet = 2ʰ - 2
Number of subnets = 2ˢ
Block size = 256 - mask octet
```

### CIDR Aggregation
Find common prefix among networks to summarize.

## IPv4 Header (20-60 bytes)

| Field | Size | Key Value |
|-------|------|-----------|
| Version | 4 bits | 4 |
| IHL | 4 bits | Min 5 (20 bytes) |
| Total Length | 16 bits | Max 65535 |
| TTL | 8 bits | Decremented each hop |
| Protocol | 8 bits | TCP=6, UDP=17, ICMP=1 |
| Source IP | 32 bits | Sender |
| Dest IP | 32 bits | Receiver |

### Flags
- DF (Don't Fragment): 1 = Don't fragment
- MF (More Fragments): 1 = More fragments coming

### Fragmentation
```
Offset = (Start byte position) / 8
Max payload per fragment = MTU - 20 (header)
Must be multiple of 8
```

## IPv6 Addressing

### Format
- 128 bits = 8 groups of 16 bits (4 hex digits)
- Example: 2001:0db8:85a3::8a2e:0370:7334

### Address Types
| Type | Prefix | Purpose |
|------|--------|---------|
| Global Unicast | 2000::/3 | Routable |
| Link-Local | FE80::/10 | Auto-configured |
| Unique Local | FC00::/7 | Private |
| Loopback | ::1 | Localhost |
| Multicast | FF00::/8 | One-to-many |

**No broadcast in IPv6!**

### IPv6 Header (40 bytes - Fixed)
| Field | Size |
|-------|------|
| Version | 4 bits (6) |
| Traffic Class | 8 bits |
| Flow Label | 20 bits |
| Payload Length | 16 bits |
| Next Header | 8 bits |
| Hop Limit | 8 bits |
| Source | 128 bits |
| Destination | 128 bits |

## NAT (Network Address Translation)

### Types
| Type | Mapping | Use Case |
|------|---------|----------|
| Static | 1:1 | Servers |
| Dynamic | Many:Many (pool) | General use |
| PAT/Overload | Many:1 (port-based) | Most common |

### PAT Port Range
- Approximately 64,000 connections per public IP
- Ports 1024-65535 for dynamic allocation

---

# MODULE 5: ROUTING PROTOCOLS

## Distance Vector vs Link State

| Feature | Distance Vector (RIP) | Link State (OSPF) |
|---------|----------------------|-------------------|
| Algorithm | Bellman-Ford | Dijkstra |
| Knowledge | Neighbors only | Entire topology |
| Updates | Periodic (30s) | Triggered |
| Convergence | Slow | Fast |
| Metric | Hop count (max 15) | Cost (unlimited) |
| Scalability | Poor | Excellent |
| Loops | Possible | Loop-free |

## RIP (Routing Information Protocol)

| Parameter | Value |
|-----------|-------|
| Max hop count | 15 (16 = infinity) |
| Update interval | 30 seconds |
| Hold-down timer | 180 seconds |
| Transport | UDP 520 |
| Multicast | 224.0.0.9 |

### Loop Prevention
1. **Split Horizon:** Don't advertise route back to source
2. **Poison Reverse:** Advertise as infinity (16)
3. **Hold-Down Timer:** Ignore updates for failed routes

### RIPv1 vs RIPv2
- RIPv2 supports VLSM, authentication, multicast

## OSPF (Open Shortest Path First)

| Parameter | Value |
|-----------|-------|
| Algorithm | Dijkstra (Shortest Path First) |
| Metric | Cost = 10⁸/Bandwidth |
| Transport | IP Protocol 89 |
| Multicast | 224.0.0.5, 224.0.0.6 |

### OSPF Packet Types
| Type | Name | Purpose |
|------|------|---------|
| 1 | Hello | Discover neighbors (10s) |
| 2 | DBD | Database description |
| 3 | LSR | Link State Request |
| 4 | LSU | Link State Update |
| 5 | LSAck | Link State Ack |

### OSPF Areas
| Type | Description |
|------|-------------|
| Area 0 | Backbone (required) |
| Standard | Normal area |
| Stub | No external routes |
| Totally Stubby | Only default route |
| NSSA | Stub + limited external |

### Router Types
- **IR:** Internal Router (one area)
- **ABR:** Area Border Router (connects to backbone)
- **ASBR:** AS Boundary Router (connects external)

### DR/BDR Election
- DR = Designated Router
- BDR = Backup DR
- Reduces adjacencies from O(n²) to O(n)
- Election: Priority (highest wins, 0 = never), then Router ID

## Administrative Distance

| Route Source | AD |
|-------------|-----|
| Connected | 0 |
| Static | 1 |
| eBGP | 20 |
| EIGRP (internal) | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| EIGRP (external) | 170 |
| iBGP | 200 |

**Lower = More Trusted**

---

# SOLVED PROBLEMS - QUICK REFERENCE

## Problem 1: Stop-and-Wait Efficiency
**Given:** Bandwidth = 4 kbps, tₚ = 20 ms, Find min frame size for 50% efficiency

**Solution:**
```
Efficiency ≥ 0.5
tₜ/(tₜ + 2tₚ) ≥ 0.5
tₜ ≥ 2tₚ = 40 ms
Frame size = 4000 × 0.040 = 160 bits
```

## Problem 2: Go-Back-N Efficiency
**Given:** Frame = 1000 bits, BW = 1 Mbps, tₚ = 25 ms, W = 7

**Solution:**
```
tₜ = 1000/10⁶ = 1 ms
a = 25/1 = 25
1 + 2a = 51
W = 7 < 51
Efficiency = 7/51 = 13.7%
```

## Problem 3: Pure ALOHA Throughput
**Given:** 200-bit frames, 200 kbps, 1000 frames/sec

**Solution:**
```
Tfr = 200/200000 = 1 ms
G = 1000 × 0.001 = 1
S = G × e^(-2G) = 1 × e^(-2) = 0.135 = 13.5%
```

## Problem 4: CSMA/CD Minimum Frame
**Given:** BW = 10 Mbps, tₚ = 25.6 μs

**Solution:**
```
Min frame time = 2 × tₚ = 51.2 μs
Min frame size = 10×10⁶ × 51.2×10⁻⁶ = 512 bits = 64 bytes
```

## Problem 5: Subnetting
**Given:** 192.168.20.125/26

**Solution:**
```
Mask: 255.255.255.192
Network: 192.168.20.64
Broadcast: 192.168.20.127
First usable: 192.168.20.65
Last usable: 192.168.20.126
Hosts: 2⁶ - 2 = 62
```

## Problem 6: VLSM Subnetting
**Network:** 192.168.1.0/24
- Subnet A: 60 hosts → /26 (62 hosts)
- Subnet B: 30 hosts → /27 (30 hosts)
- Subnet C: 12 hosts → /28 (14 hosts)
- Subnet D: 2 hosts → /30 (2 hosts)

---

# KEY DIAGRAMS TO REMEMBER

## 1. Sliding Window Concept
```
Sender Window: [Sent & ACKed][Sent, not ACKed][Can Send][Cannot Send]
               <---------- Wₛ --------->
```

## 2. Go-Back-N Error Recovery
```
Sender sends: [0][1][2][3][4][5]
              ↓
            [2] LOST
              ↓
Receiver:   ACK1, ACK1, discard 3,4,5
              ↓
Sender:     Timeout → resend [2][3][4][5]
```

## 3. CSMA/CD Process
```
1. Sense channel
2. If idle → transmit + listen simultaneously
3. If collision detected → stop, send jam signal
4. Binary exponential backoff
5. Retry
```

## 4. NAT Translation
```
Private          Public
192.168.1.10:50001 → 203.0.113.5:50001
192.168.1.11:50002 → 203.0.113.5:50002
```

## 5. OSPF Area Hierarchy
```
    [Area 0 - Backbone]
       /       \
   [Area 1]   [Area 2]
```

---

# EXAM TIPS

1. **Frame Size Problems:** Remember 2×propagation delay rule
2. **Efficiency:** Calculate a = tₚ/tₜ first
3. **ALOHA:** Pure = 2×Tfr vulnerable, Slotted = Tfr vulnerable
4. **Subnetting:** Find block size first (256 - mask octet)
5. **OSPF Cost:** Cost = Reference BW / Interface BW
6. **RIP:** Max 15 hops, count-to-infinity problem
7. **NAT:** PAT uses port numbers to distinguish connections
8. **IPv6:** No broadcast, use multicast instead

---

# ABBREVIATIONS

| Abbreviation | Full Form |
|-------------|-----------|
| ARQ | Automatic Repeat reQuest |
| ACK | Acknowledgment |
| NAK | Negative Acknowledgment |
| CSMA | Carrier Sense Multiple Access |
| CSMA/CD | CSMA with Collision Detection |
| CSMA/CA | CSMA with Collision Avoidance |
| ALOHA | Additive Links On-line Hawaii Area |
| MAC | Medium Access Control |
| MTU | Maximum Transmission Unit |
| TTL | Time To Live |
| NAT | Network Address Translation |
| PAT | Port Address Translation |
| CIDR | Classless Inter-Domain Routing |
| VLSM | Variable Length Subnet Mask |
| LSA | Link State Advertisement |
| DR | Designated Router |
| BDR | Backup Designated Router |
| ABR | Area Border Router |
| ASBR | AS Boundary Router |
| RIP | Routing Information Protocol |
| OSPF | Open Shortest Path First |
| BGP | Border Gateway Protocol |
| IGP | Interior Gateway Protocol |
| EGP | Exterior Gateway Protocol |
