# Computer Networks CAT-1 Theory Questions - Quick Hints

## Q1: Network Functionalities & OSI Mapping

**What to remember:**

- **Reliability** → Transport & Data Link layers (flow control, error detection, ACKs)
- **Data Segmentation** → Transport layer (breaks large data, reassembles at receiver)
- **Data Delivery** → Network (node-to-node), Data Link (host-to-host), Transport (process-to-process via ports)

---

## Q2: Layer Traversal (India to Silicon Valley)

**Key points:**

- **Physical & Data Link** → visited at EVERY hop (source, 3 routers, destination = 5 times each)
- **Network layer** → visited at all 5 devices
- **Transport layer** → ONLY at source and destination (2 times)
- Draw: Host A → R1 → R2 → R3 → Host B

---

## Q12: Communications Model Components

**Remember the 5 components:**

1. **Source** (generates data)
2. **Transmitter** (converts to signals)
3. **Transmission System** (carries data)
4. **Receiver** (converts signals back)
5. **Destination** (receives data)

- Draw block diagram with these in sequence

---

## Q14: Virtual-Circuit Switching

**When to use:** When out-of-order delivery is NOT acceptable **Three phases:**

1. **Setup** → establish path, assign VCI numbers
2. **Data Transfer** → all packets follow same path
3. **Teardown** → release resources

- Draw: Show VCI tables at switches

---

## Q15: Bandwidth vs Throughput

**Definitions:**

- **Bandwidth** → Maximum data rate (theoretical capacity)
- **Throughput** → Actual data rate achieved (real performance)
- Throughput = frames per second × bits per frame

---

## Q19: OSI Layer Responsibilities

**Quick mapping:**

- **(i) Bit stream** → Physical Layer
- **(ii) Defining frames** → Data Link Layer
- **(iii) Error correction/retransmission** → Data Link Layer
- **(iv) Process-to-process** → Transport Layer
- **(v) Route selection** → Network Layer
- **(vi) Email/File transfer** → Application Layer

---

## Q20: Star vs Mesh Topology

**Star:**

- Pros: Easy to add nodes, failure isolation, centralized management
- Cons: Central hub = single point of failure
- Example: Home Wi-Fi network

**Mesh:**

- Pros: High reliability, multiple paths, no single point of failure
- Cons: Expensive, complex cabling, hard to maintain
- Example: Internet backbone, military networks

---

## Q23: Delay-Intolerant Application

**Example:** VoIP, Video conferencing, Online gaming **Suitable switching:** Circuit Switching (dedicated path, constant delay, no queuing)

---

## Q24: Datagram vs Circuit Switching

**Circuit Switching:**

- Merits: Guaranteed bandwidth, constant delay, ordered delivery
- Demerits: Setup delay, wasted bandwidth if idle, blocked calls

**Datagram (Packet Switching):**

- Merits: Efficient bandwidth use, no setup, flexible routing
- Demerits: Variable delay, out-of-order delivery, congestion possible

---

## Q27: LAN to LAN Processing via Router

**What to write:**

- **At Computer A:** All 7 layers (Application → Physical) - encapsulation
- **At Router R1:** Only Physical → Network → Physical (routing decision)
- **At Computer B:** All 7 layers (Physical → Application) - decapsulation
- Draw: Layer-by-layer headers being added/removed

---

## Q28: Topology Design

**(i) CEO, President, VP:** Use **Mesh topology** (full connectivity, security) **(ii) Every machine connected:** **Mesh topology** sketch with all interconnections

---

## Q29: Devices from VIT to Stanford

**List the devices:**

1. **NIC** (Network Interface Card) - at your computer
2. **Switch** - within VIT LAN
3. **Router** - connects VIT to ISP
4. **Multiple routers** - across internet backbone
5. **Mail server** - at Stanford
6. **Switch** - at Stanford LAN
7. **Firewall** (optional to mention)

---

## Q31: Circuit vs Datagram Switching (6 differences)

**Remember these pairs:**

1. Connection-oriented vs Connectionless
2. Dedicated path vs Dynamic routing
3. Setup required vs No setup
4. Ordered delivery vs Possible reordering
5. Fixed bandwidth vs Shared bandwidth
6. Wastes idle resources vs Efficient utilization
7. Constant delay vs Variable delay
8. Used in telephony vs Used in Internet

---

## Q34: Protocol Elements

**Key elements:**

1. **Syntax** → Data format, encoding, signal levels
2. **Semantics** → Meaning of bits, control info, error handling
3. **Timing** → Speed matching, sequencing, synchronization

**Network protocols example:** HTTP, FTP, TCP, IP, Ethernet

---

## Q35: Computer Networks Pros & Cons

**3 Pros:**

1. Resource sharing (printers, files, internet)
2. Communication (email, chat, video calls)
3. Cost reduction (shared hardware)

**3 Cons:**

1. Security threats (viruses, hacking)
2. Dependency (network down = no work)
3. Setup/maintenance costs

---

## Q36: OSI vs TCP/IP Models

**Layers comparison:**

- OSI: 7 layers (Application, Presentation, Session, Transport, Network, Data Link, Physical)
- TCP/IP: 4 layers (Application, Transport, Internet, Network Access)

**Key differences:**

- OSI is theoretical, TCP/IP is practical
- OSI has separate Presentation & Session layers, TCP/IP combines into Application
- TCP/IP developed before OSI
- OSI is protocol-independent, TCP/IP is tied to specific protocols

---

## Q37: Virtual Circuit 3 Phases

**Setup Phase:**

- Request sent from source to destination
- Path established, VCI assigned at each switch
- Resources reserved

**Data Transfer Phase:**

- All packets follow same path
- Use VCI for forwarding
- Maintained order

**Teardown Phase:**

- Either end sends teardown request
- Resources released along path
- VCI numbers freed

Draw: Show sequence diagrams for each phase

---

## Q39: Latency Types

**Definition:** Total time for data to travel from source to destination

**4 Types:**

1. **Propagation delay** → distance / signal speed
2. **Transmission delay** → packet size / bandwidth
3. **Queuing delay** → waiting time in router buffers
4. **Processing delay** → time to examine packet headers

**Impact:** Higher latency = slower response, bad for real-time apps

---

## Q40: Bandwidth-Delay Product (BDP)

**Definition:** BDP = Bandwidth × Delay

**Significance:**

- Represents "pipe capacity" - how much data can be in transit
- Important for flow control window sizing
- Higher BDP = need larger buffers

**Calculation:**

- BDP = (bits per second) × (round-trip time in seconds)
- Unit: bits

---

## Q41: Defense Topology for Scientists

**Sketch:**

- **3 Scientists:** Connected in MESH (security, redundancy)
- **Each scientist + 5 engineers:** STAR topology (scientist as hub)

**Justification:**

- Mesh for scientists: confidential projects need secure, multiple paths
- Star for teams: centralized control, easy management

---

## Q42: Application & Transport Layer Protocols

**Application Layer:**

1. **HTTP** → Web browsing
2. **FTP** → File transfer
3. **SMTP** → Email sending
4. **DNS** → Domain name resolution

**Transport Layer:**

1. **TCP** → Reliable connection-oriented
2. **UDP** → Unreliable connectionless
3. **SCTP** → Stream control
4. **DCCP** → Datagram congestion control

---

## Q45: Need for Switching

**Why needed:**

- Can't directly connect every device (too many links)
- Cost-effective resource sharing
- Scalability

**Packet Switching Approaches:**

1. **Datagram:**
    
    - Each packet independent
    - Dynamic routing
    - No setup phase
    - Possible reordering
2. **Virtual Circuit:**
    
    - Path established first
    - All packets follow same route
    - Ordered delivery
    - Connection-oriented

Draw: Network diagram showing both approaches

---

## Q46: Checksum Weakness

**Undetectable error:** When bits are **rearranged** or errors **cancel out**

**Example:**

- Original: 1000 + 0100 = 1100
- Error: 0100 + 1000 = 1100 (same checksum!)
- Reordering of equal-magnitude errors goes undetected

---

## Q50(c): Why Reordering Not Essential for VC

**Reason:**

- In Virtual Circuits, ALL packets follow the SAME predetermined path
- Path is established during setup phase
- Since same path → same delays → packets arrive in order
- No need for reordering mechanism at receiver

---

## Q52: Error Control Proofs (Theory Parts)

**(a) VRC fails on even-bit errors:**

- VRC (Vertical Redundancy Check) = single parity bit
- If 2, 4, 6... bits flip, parity remains same
- Example: 1010 (even parity = 0) → flip bits 1,2 → 0110 (still even parity = 0)

**(b) LRC fails on specific 2-bit patterns:**

- LRC adds parity per row
- If 2 bits in SAME row flip → detected
- If 2 bits in SAME column flip → detected
- If 1 bit in row i, column j AND 1 bit in row k, column j flip → UNDETECTED
- Forms a rectangle pattern

**(d) Checksum fails on equal/opposite:**

- If errors are equal magnitude but opposite sign in 1's complement → cancel out
- Example: +5 error and -5 error → net = 0 → undetected

---

## General Exam Tips

**For "Explain with diagram" questions:**

- Always draw first, then explain
- Label all components clearly
- Use arrows to show data flow

**For "Compare and contrast":**

- Make a table with 2 columns
- At least 4-5 points of difference
- Include examples

**For "Justify" questions:**

- Give reason FIRST
- Then explain how it addresses the requirement
- Mention alternatives and why they're inferior

**Time management:**

- Theory questions: 5-7 minutes each
- Numerical questions: 10-15 minutes each
- Leave 10 minutes for review