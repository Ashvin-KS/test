# Module 6 — Transport Layer

## 6.1 Why the Transport Layer exists

The transport layer provides **end-to-end, process-to-process communication** between applications running on different hosts. The network layer gets packets from one host to another host, but the transport layer makes sure the data reaches the **correct application** on that host.

Its main jobs are:

- **Service-point addressing** using port numbers.
    
- **Segmentation and reassembly** of application data.
    
- **Multiplexing and demultiplexing** so many applications can share the network.
    
- **Connection control** for connection-oriented services.
    
- **Flow control** to match sender speed to receiver capacity.
    
- **Error control** and reliability, when needed.
    
- **Congestion control** to avoid overloading the network.
    

## 6.2 TCP and UDP at a glance

|Feature|TCP|UDP|
|---|---|---|
|Type|Connection-oriented|Connectionless|
|Reliability|Reliable|Best effort|
|Ordering|In-order delivery|No ordering guarantee|
|Flow control|Yes|No|
|Congestion control|Yes|No built-in control|
|Header size|20–60 bytes|8 bytes|
|Use cases|Web, email, file transfer, remote login|DNS, streaming, VoIP, gaming, simple queries|

### TCP in one line

TCP is used when the application needs **reliability, ordering, and congestion control**.

### UDP in one line

UDP is used when the application needs **low overhead and speed**, and can tolerate some loss.

## 6.3 UDP

UDP is a simple transport protocol that provides only **multiplexing/demultiplexing** and **checksum-based error detection**.

### UDP header

Fields:

- Source port
    
- Destination port
    
- Length
    
- Checksum
    

### Key properties

- No connection setup.
    
- No acknowledgments.
    
- No retransmission.
    
- No flow control.
    
- No congestion control.
    

### Why UDP is useful

UDP is preferred when delay must be small and the application can handle loss itself, such as:

- DNS queries
    
- Live voice/video
    
- Online gaming
    
- Simple request-response protocols
    

### UDP checksum

The checksum detects corruption in the segment and also covers a pseudo-header from IP, which helps detect misdelivery.

## 6.4 TCP

TCP provides a reliable, byte-stream service.

### TCP services

- Reliable delivery
    
- Ordered delivery
    
- Flow control
    
- Congestion control
    
- Full-duplex communication
    
- Connection establishment and termination
    

### TCP header fields

- Source port
    
- Destination port
    
- Sequence number
    
- Acknowledgment number
    
- Data offset
    
- Control flags: URG, ACK, PSH, RST, SYN, FIN
    
- Window size
    
- Checksum
    
- Urgent pointer
    
- Options
    

### Important TCP ideas

#### Sequence number

Identifies the byte position of the first data byte in a segment.

#### Acknowledgment number

Indicates the next byte expected by the receiver.

#### Window size

Used for flow control. It tells how many bytes the sender may transmit before waiting for more acknowledgment.

#### Flags

- **SYN**: synchronize sequence numbers
    
- **ACK**: acknowledgment field valid
    
- **FIN**: finish connection
    
- **RST**: reset connection
    
- **PSH**: push data to application immediately
    
- **URG**: urgent pointer valid
    

## 6.5 Multiplexing and demultiplexing

### Multiplexing

Multiple application processes send data to the transport layer. The transport layer adds port numbers and combines the data streams.

### Demultiplexing

The receiver uses the destination port number to deliver the data to the correct application.

### Port number ranges

- Well-known ports: 0–1023
    
- Registered ports: 1024–49151
    
- Dynamic/private ports: 49152–65535
    

### Common port numbers

- HTTP: 80
    
- HTTPS: 443
    
- FTP: 20/21
    
- SMTP: 25
    
- DNS: 53
    
- SNMP: 161/162
    
- Telnet: 23
    
- SSH: 22
    

## 6.6 TCP connection management

### Three-way handshake

TCP uses a three-way handshake to establish a connection.

1. Client sends **SYN**.
    
2. Server replies with **SYN + ACK**.
    
3. Client sends **ACK**.
    

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: SYN, seq = x
    S->>C: SYN + ACK, seq = y, ack = x+1
    C->>S: ACK, ack = y+1
```

### Why the handshake is needed

- Confirms both sides are ready.
    
- Synchronizes sequence numbers.
    
- Prevents old duplicate segments from being mistaken as new ones.
    

### Connection termination

A TCP connection is closed using FIN and ACK exchanges. Usually it is a four-step process.

```mermaid
sequenceDiagram
    participant A as Host A
    participant B as Host B
    A->>B: FIN
    B->>A: ACK
    B->>A: FIN
    A->>B: ACK
```

## 6.7 Flow control

Flow control prevents a fast sender from overwhelming a slow receiver.

### Sliding window

TCP uses sliding window flow control.

- The sender can transmit multiple bytes before needing an acknowledgment.
    
- The receiver advertises its available buffer space as the window size.
    
- As acknowledgments arrive, the window slides forward.
    

### Idea in one sentence

Flow control protects the receiver; congestion control protects the network.

## 6.8 Congestion: meaning and causes

Congestion happens when the network carries more traffic than it can handle efficiently.

### Causes of congestion

- Too many packets arriving at routers
    
- Limited bandwidth on links
    
- Limited router buffer space
    
- Slow processors at routers
    
- Bursty traffic
    
- Heavy retransmissions after losses
    

### Effects of congestion

- Queue buildup
    
- Packet delay increases
    
- Jitter increases
    
- Buffer overflow and packet loss
    
- Retransmissions increase traffic further
    
- Throughput may drop even when load increases
    

### Congestion collapse

In extreme cases, the network spends more time retransmitting and dropping packets than delivering useful data. Throughput falls sharply.

## 6.9 Traffic management

Traffic management is the set of techniques used to regulate how traffic enters and moves through the network so congestion can be reduced.

### Main goals

- Smooth bursty traffic
    
- Prevent overload
    
- Match traffic to network capacity
    
- Support fairness between users
    
- Provide acceptable QoS
    

### Common techniques

- Traffic shaping
    
- Traffic policing
    
- Admission control
    
- Scheduling
    
- Queue management
    

## 6.10 Traffic shaping

Traffic shaping controls the rate of packet transmission.

### 6.10.1 Leaky bucket

The leaky bucket model allows packets to enter a bucket and drains them at a constant rate.

#### Characteristics

- Smooths bursty traffic.
    
- Output rate is nearly constant.
    
- Excess burst traffic may be delayed or dropped.
    

#### Intuition

Think of a bucket with a small hole. Water enters in bursts, but leaves at a steady rate.

```mermaid
flowchart LR
    A[Burst traffic] --> B[Leaky bucket queue]
    B --> C[Constant-rate output]
    B --> D[Overflow drop/delay]
```

### 6.10.2 Token bucket

The token bucket allows bursts but still limits the long-term average rate.

#### How it works

- Tokens are generated at a fixed rate.
    
- Each packet needs tokens to transmit.
    
- If enough tokens exist, a burst can be sent immediately.
    
- If no tokens exist, the packet must wait.
    

#### Characteristics

- Better supports bursts than leaky bucket.
    
- Controls average rate while allowing short bursts.
    
- Widely used in modern networks.
    

#### Leaky bucket vs token bucket

- Leaky bucket: fixed output, burst smoothing.
    
- Token bucket: permits bursts, average control.
    

## 6.11 TCP congestion control

TCP congestion control tries to keep the sender from injecting too much traffic into the network.

### Important variables

- **cwnd**: congestion window
    
- **ssthresh**: slow-start threshold
    
- **rwnd**: receiver window
    

The usable sending window is generally limited by the smaller of cwnd and rwnd.

## 6.12 Slow start

TCP begins cautiously.

### Rule

- Start with a small cwnd.
    
- cwnd increases rapidly as acknowledgments arrive.
    
- Roughly, cwnd doubles every RTT during slow start.
    

### Why it is called slow start

It starts with small traffic and quickly probes available capacity.

### Behavior

If cwnd begins at 1 MSS:

- After 1 RTT: 2 MSS
    
- After 2 RTTs: 4 MSS
    
- After 3 RTTs: 8 MSS
    

## 6.13 Congestion avoidance

When cwnd reaches ssthresh, TCP switches to congestion avoidance.

### Rule

- cwnd increases more slowly.
    
- Growth becomes approximately linear, not exponential.
    
- This is the additive increase part of AIMD.
    

### AIMD

**Additive Increase, Multiplicative Decrease**

- Increase slowly when network looks healthy.
    
- Reduce sharply when congestion is detected.
    

## 6.14 Fast retransmit

When a sender receives **three duplicate ACKs**, it assumes a segment was lost and retransmits it before the timeout expires.

### Why it helps

It detects loss faster than waiting for timeout.

## 6.15 Fast recovery

After fast retransmit, TCP does not return all the way to very small cwnd in some variants.  
It reduces cwnd, but not as severely as in timeout-based loss handling.

### Simplified idea

- On loss detected by duplicate ACKs: reduce cwnd, retransmit lost segment, continue cautiously.
    
- On timeout: treat congestion as more severe and restart more conservatively.
    

## 6.16 TCP congestion-control summary

### Three common phases

1. **Slow start**: exponential growth.
    
2. **Congestion avoidance**: linear growth.
    
3. **Loss response**: multiplicative decrease.
    

```mermaid
flowchart TD
    A[Start] --> B[Slow Start]
    B -->|cwnd reaches ssthresh| C[Congestion Avoidance]
    C -->|3 duplicate ACKs| D[Fast Retransmit / Fast Recovery]
    C -->|timeout| E[Reset cwnd, lower ssthresh]
    D --> C
    E --> B
```

## 6.17 Congestion avoidance mechanisms

These are methods that try to prevent congestion before it becomes severe.

### 1. Backpressure

A congested node asks upstream nodes to slow down.

### 2. Choke packet

A router sends a control packet to the source telling it to reduce sending rate.

### 3. Implicit signaling

The sender infers congestion from loss, delay increase, or duplicate ACKs.

### 4. Explicit signaling

Routers directly notify sources about congestion.

- May be forward indication or backward indication.
    
- Can be binary or rate-based.
    

### 5. Active Queue Management (AQM)

Routers manage queues before they overflow.  
A well-known example is **RED**.

## 6.18 RED and queue early dropping

### RED: Random Early Detection

RED does not wait for the queue to become full.  
It starts dropping or marking packets probabilistically when average queue size grows.

### Benefit

- Avoids global synchronization
    
- Reduces bursty loss
    
- Encourages senders to slow down before queue overflow
    

### Idea

- Small average queue: accept packets.
    
- Medium average queue: start marking/dropping some packets.
    
- Large average queue: drop more aggressively.
    

## 6.19 Queuing mechanisms

Queues store packets when output links are busy.

### 1. FIFO (First In First Out)

- Simple and fair in arrival order.
    
- No differentiation between traffic types.
    

### 2. Priority queuing

- Higher priority packets served first.
    
- Useful for real-time traffic.
    
- Low-priority traffic may starve.
    

### 3. Fair queuing

- Attempts to divide service more evenly across flows.
    

### 4. Weighted fair queuing (WFQ)

- Like fair queuing, but different flows get different weights.
    
- Important for QoS support.
    

### Queueing delay

Delay occurs when packets wait in buffer before transmission.

### Trade-off

- Large buffers reduce loss but increase delay.
    
- Small buffers reduce delay but may increase drop.
    

## 6.20 QoS parameters

QoS = Quality of Service.  
These are the performance measures that matter to users and applications.

### Main QoS parameters

- **Bandwidth / throughput**: how much data per second is delivered.
    
- **Delay / latency**: time taken by a packet to travel.
    
- **Jitter**: variation in delay.
    
- **Packet loss**: fraction of packets dropped.
    
- **Reliability**: likelihood of successful delivery.
    
- **Availability**: percentage of time service is usable.
    

### Why they matter

- Voice/video need low delay and low jitter.
    
- File transfer needs high throughput and low loss.
    
- Interactive apps need low latency.
    

### Delay components

1. Processing delay
    
2. Queuing delay
    
3. Transmission delay
    
4. Propagation delay
    

### Simple relation

Total delay = processing + queuing + transmission + propagation

## 6.21 Numerical examples — Module 6

### Example 1: Minimum frame size idea

A network has bandwidth 10 Mbps and round-trip propagation time 51.2 µs. Find the minimum frame size so that a sender can detect collision while still transmitting.

**Solution**  
For collision detection, transmission time must be at least round-trip propagation time.

[ T_{tx} \ge 2T_p = 51.2,\mu s ]

Minimum frame size:

[ \text{Frame size} = 10 \times 10^6 \times 51.2 \times 10^{-6} = 512 \text{ bits} = 64 \text{ bytes} ]

**Answer:** 64 bytes.

### Example 2: TCP window growth in slow start

Suppose cwnd starts at 1 MSS and no loss occurs. What is cwnd after 4 RTTs?

**Solution**  
Slow start doubles cwnd each RTT:

- After 1 RTT: 2 MSS
    
- After 2 RTTs: 4 MSS
    
- After 3 RTTs: 8 MSS
    
- After 4 RTTs: 16 MSS
    

**Answer:** 16 MSS.

### Example 3: Leaky bucket rate

A leaky bucket outputs 200 packets/s. If burst traffic arrives at 500 packets/s for a short interval, what is the effect?

**Solution**  
The excess 300 packets/s cannot leave immediately. They are queued or dropped depending on bucket capacity.

**Answer:** Output remains limited to 200 packets/s; excess traffic is smoothed.

### Example 4: Throughput vs delay

Why can throughput fall when offered load keeps increasing?

**Solution**  
Because queues become long, delays increase, buffers overflow, packet loss rises, retransmissions increase, and the network wastes capacity on repeated transmissions rather than useful data.

**Answer:** Congestion causes inefficiency and can reduce effective throughput.

### Example 5: Delay components

A packet spends 2 ms in processing, 8 ms waiting in queue, 1 ms transmitting, and 9 ms propagating. Find total delay.

**Solution**  
[ D = 2 + 8 + 1 + 9 = 20 \text{ ms} ]

**Answer:** 20 ms.

## 6.22 Very short exam points for Module 6

- UDP = lightweight, no reliability.
    
- TCP = reliable, ordered, congestion-controlled.
    
- Flow control protects the receiver.
    
- Congestion control protects the network.
    
- Slow start = exponential increase.
    
- Congestion avoidance = linear increase.
    
- Fast retransmit uses duplicate ACKs.
    
- Token bucket allows bursts; leaky bucket smooths traffic.
    
- RED reduces queue overflow by early marking/dropping.
    
- QoS focuses on bandwidth, delay, jitter, and loss.
    

