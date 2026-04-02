# CN — Module 4
## Network Layer

---

# Section 4 — Network Layer: IPv4 & Subnetting (Pages 18–24)

---

## IPv4 Classes (A, B, C, D, E) → Pages 18–19

**What to write if asked:**
IPv4 uses 32-bit addresses written in dotted decimal. The classful system assigned fixed network/host bit splits based on first octet.

| Class | First Octet | Binary Start | Net Bits | Host Bits | Mask | Networks | Hosts/Net |
| ----- | ----------- | ------------ | -------- | --------- | ---- | -------- | --------- |
| A | 0-127 | 0xxxxxxx | 8 | 24 | /8 | 126 | 16,777,214 |
| B | 128-191 | 10xxxxxx | 16 | 16 | /16 | 16,384 | 65,534 |
| C | 192-223 | 110xxxxx | 24 | 8 | /24 | 2,097,152 | 254 |
| D | 224-239 | 1110xxxx | Multicast | — | — | — | — |
| E | 240-255 | 1111xxxx | Reserved | — | — | — | — |

Special: 0.x.x.x = this network | 127.x.x.x = loopback

**Identifying class from binary leading bits:**
- 0... → Class A | 10... → Class B | 110... → Class C | 1110... → D | 1111... → E

**Problem with Classful:** Org needing 300 hosts gets Class B (65,534 addresses) → wastes 65,234 → led to IPv4 exhaustion

**Finding errors in IPv4 addresses:**
- No leading zeros: 045.12.3.1 → INVALID
- Exactly 4 octets: 12.34.56.78.90 → INVALID
- Each octet 0–255: 192.168.300.1 → INVALID
- No mixed notation: 11101011.5.15.8 → INVALID


---

## CIDR & Subnetting Basics → Page 20

**What to write if asked:**
CIDR (Classless Inter-Domain Routing) replaced classful. Any prefix /0 to /32 is valid. First n bits = network, rest = host.

**Format:** x.y.z.w/n

- Network address = AND with mask (host bits → 0)
- Broadcast = host bits all 1
- First usable = Network + 1 | Last usable = Broadcast - 1
- Total addresses = 2^(32-n)
- **Usable hosts = 2^(32-n) - 2**  ← subtract 2 because Network address and Broadcast address cannot be assigned to any device

| CIDR | Subnet Mask | Total | Usable |
| ---- | ----------- | ----- | ------ |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /30 | 255.255.255.252 | 4 | 2 |

**CIDR Aggregation (Supernetting):**
Find longest common binary prefix → combine into one routing entry → reduces routing table size

---

## VLSM → Page 22

**What to write if asked:**
VLSM allows subnets of different sizes. Always allocate largest first, carve next from remaining space.

**Method:**
1. Sort requirements largest to smallest
2. Find smallest power of 2 ≥ (hosts needed + 2) → block size
3. prefix = 32 - log₂(block size)
4. Assign sequentially, each starts where previous ended

---

## IPv6 Addressing → Page 24

**What to write if asked:**
IPv6 = 128-bit = 2¹²⁸ addresses. Written as 8 groups of 4 hex digits.

**Shortening rules:**
1. Drop leading zeros in each group: 0db8 → db8
2. Replace longest run of consecutive zero groups with :: (ONCE only)

No broadcast in IPv6 — replaced by multicast.

| Type | Prefix | Purpose |
| ---- | ------ | ------- |
| Global Unicast | 2000::/3 | Routable (like public IPv4) |
| Link-Local | FE80::/10 | Auto-configured, non-routable |
| Unique Local | FC00::/7 | Private (like RFC 1918) |
| Multicast | FF00::/8 | One-to-many |
| Anycast | Same as unicast | One-to-nearest |
| Loopback | ::1 | Like 127.0.0.1 |
| Unspecified | :: | Not yet assigned |


---

# Section 5 — Network Protocols: NAT, ARP, ICMP (Pages 26–30)

---

## IPv6 Shortening + IPv4 vs IPv6 Header → Page 26

```
Full:    2001:0db8:0000:0000:0000:ff00:0042:8329
Step 1:  2001:db8:0:0:0:ff00:42:8329   (drop leading zeros)
Step 2:  2001:db8::ff00:42:8329        (:: replaces longest zero run)
:: can only appear ONCE per address
```

| Feature | IPv4 | IPv6 |
| ------- | ---- | ---- |
| Address size | 32 bits | 128 bits |
| Header size | 20-60B variable | 40B fixed |
| Checksum | Yes — every hop | No |
| Fragmentation | Routers can | Source only |
| Broadcast | Yes | No — multicast |
| Security | IPsec optional | IPsec built-in |
| NAT required | Yes | No |

---

## NAT Types → Page 26

**What to write if asked:**
NAT maps private IPs ↔ public IPs. Private addresses (10.x, 172.16-31.x, 192.168.x) are not routable on internet.

| Type | Mapping | Use Case |
| ---- | ------- | -------- |
| Static NAT | 1 private ↔ 1 public (fixed) | Servers needing consistent public IP |
| Dynamic NAT | Many → pool of public | Pool full = blocked |
| PAT / Overload | Many → 1 public via ports | Home routers; ~64K connections/IP |

---

## NAT Translation Table & Problems → Page 28

**Translation Table:**

| Private IP | Private Port | Public IP | Public Port |
| ---------- | ------------ | --------- | ----------- |
| 192.168.1.5 | 50001 | 203.0.113.5 | 50001 |
| 192.168.1.6 | 50002 | 203.0.113.5 | 50002 |

**Problems with NAT — what to write:**
1. Breaks end-to-end connectivity — FTP/SIP embed IPs in payload → NAT can't translate → needs ALG
2. Breaks IPsec AH — AH authenticates IP header, NAT modifies it → auth fails
3. Complicates P2P — both peers behind NAT, no reachable address → needs STUN/TURN
4. Violates layering — network layer device modifying transport layer ports


---

## ARP (Address Resolution Protocol) → Page 28

**What to write if asked:**
ARP resolves IP → MAC address (Layer 3 → Layer 2). Needed because Ethernet frames use MAC not IP.

**5 Steps:**
1. Check ARP cache — if found, use directly
2. Broadcast ARP Request to FF:FF:FF:FF:FF:FF (Target MAC = 00:00:00:00:00:00)
3. Every host receives — only target recognizes its IP → responds
4. Target sends unicast ARP Reply with its MAC
5. Cache the mapping (~20 min timeout)

- **Proxy ARP:** Router answers on behalf of hosts on other networks
- **Gratuitous ARP:** Host ARPs own IP → detects IP conflicts, updates other caches after MAC change

---

## ICMP → Page 30

**What to write if asked:**
ICMP = error reporting + diagnostics. Protocol=1. Encapsulated in IP. ICMP errors never generated for ICMP errors (prevents loops).

| Type | Code | Meaning |
| ---- | ---- | ------- |
| 0 | 0 | Echo Reply — ping response |
| 8 | 0 | Echo Request — the ping |
| 3 | 0 | Dest Unreachable – Network |
| 3 | 1 | Dest Unreachable – Host |
| 3 | 3 | Dest Unreachable – Port |
| 5 | 0 | Redirect |
| 11 | 0 | Time Exceeded – TTL=0 |
| 11 | 1 | Time Exceeded – reassembly timeout |
| 12 | 0 | Parameter Problem |

**Ping:** Echo Request (Type 8) → Echo Reply (Type 0)
**Traceroute:** TTL=1 → first router drops → ICMP Time Exceeded → TTL=2 → maps every hop

---

## IPv4 Header Format

```
| Version(4b) | IHL(4b) | TOS(8b)    | Total Length(16b)       |
| Identification(16b)   | Flags(3b)  | Fragment Offset(13b)    |
| TTL(8b)     | Protocol(8b)          | Header Checksum(16b)    |
| Source IP (32b)                                               |
| Destination IP (32b)                                          |
```

| Field | Size | Key Info |
| ----- | ---- | -------- |
| Version | 4b | Always 4 |
| IHL | 4b | Header length in 32b words — min 5 = 20B |
| Total Length | 16b | Header + data |
| Identification | 16b | Same in ALL fragments of same packet |
| Flags | 3b | DF=Don't Fragment, MF=More Fragments |
| Fragment Offset | 13b | Position ÷ 8 |
| TTL | 8b | Decremented each hop — 0 = dropped |
| Protocol | 8b | ICMP=1, TCP=6, UDP=17, OSPF=89 |
| Checksum | 16b | Header only — recomputed every hop |

**Flags scenarios:**

| Scenario | DF | MF |
| -------- | -- | -- |
| Fits in MTU — no frag | 1 | 0 |
| Middle fragment | 0 | 1 |
| Last fragment | 0 | 0 |

---

## Forwarding & Longest Prefix Matching

- Router ANDs destination with each mask → checks for match → forwards out matching interface
- Multiple matches → pick longest prefix (most specific)
- No match → use default route 0.0.0.0/0
- Routing table min 4 columns: mask | network address | next-hop | interface
- **Direct delivery:** same network — no router | **Indirect:** different network — through router


---
