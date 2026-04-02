
### **Topic 1: Switching and Circuit Switching**

**1. Switched Communications Networks** Long-distance transmission is typically done over a network of switched nodes. A collection of nodes and connections makes up a communications network. In these networks, data is routed by being switched from node to node.

- **Nodes:** These are devices within the network that connect to other nodes or stations (end devices like computers or phones). They are not concerned with the content of the data.
- **Switches:** These are devices capable of creating temporary connections between two or more devices linked to the switch.

**2. Circuit Switching** Circuit switching is a method where a dedicated communication path is established between two stations for the duration of a conversation. In this method, the whole message is sent from the source to the destination without being divided into packets.

**3. Three Phases of Circuit Switching** Communication via circuit switching involves three distinct phases:

1. **Circuit Establishment (Setup):** Before any signals can be transmitted, an end-to-end (station-to-station) circuit must be established. The system must allocate resources (such as bandwidth and buffer space) for the connection,.
2. **Data Transfer:** Once the circuit is established, data can be transmitted. The connection is generally full-duplex, and the path remains dedicated to the users for the entire duration. No addressing is involved during this phase because the path is already set.
3. **Circuit Disconnect (Teardown):** After the data transfer is complete, the connection is terminated. Signals are sent to each switch to release the dedicated resources,.

**4. Characteristics and Performance**

- **Efficiency:** Circuit switching is generally inefficient because channel capacity is dedicated for the duration of the connection. If no data is being sent (e.g., silence in a phone call), the capacity is wasted,.
- **Delay:** There is a delay during the setup phase to establish the connection. However, once connected, the transfer is transparent, and there is minimal delay (propagation and transmission delay only) because no routing decisions are made at intermediate nodes during transfer,.
- **Application:** It was originally developed for voice traffic (analog telephone networks) where calls are of short duration and require a constant data rate,.

**5. Example** A classic example of a circuit-switched network is the early public telephone network. When a caller dialed a number, a physical path was established. The voice message flowed through this path, and the circuit remained active until one party hung up.

---

### **Topic 2: Packet Switching**

**1. Definition** In packet switching, data is not transmitted as a continuous stream (as in circuit switching). Instead, the message is divided into manageable units called **packets** (or datagrams) at the source before being transmitted. These packets are transmitted individually across the network and then reassembled at the destination to recreate the original message.

**2. Packet Switching Principles**

- **Line Efficiency:** A single link can be shared by packets from many different sources over time. Packets are queued and transmitted as fast as possible, unlike circuit switching where a link is dedicated to one connection even if idle.
- **Data Rate Conversion:** Devices connecting at different speeds can communicate because the network nodes buffer the data.
- **No Blocking:** Packets are accepted even when the network is busy (though delivery may slow down due to queuing), whereas circuit switching might block a call if no path is free.

**3. Approaches to Packet Switching** There are two main approaches to handling packets: the Datagram approach and the Virtual Circuit approach.

- **A. Datagram Approach (Connectionless)**
    ![[Pasted image 20260125204805.png]]
    - **Independent Handling:** Each packet is treated independently, with no relationship established between packets belonging to the same message.
    - **Routing:** Forwarding decisions are based on the **destination address** contained in the packet header. Switches (routers) use a routing table to determine the output interface.
    - **Flexibility:** Packets from the same message may take different paths (routes) to reach the destination to avoid congestion. Consequently, packets may arrive out of order or go missing.
    - **No Setup:** There is no call setup or teardown phase.


- **B. Virtual Circuit Approach (Connection-Oriented)**
    ![[Pasted image 20260125204752.png]]
    - **Preplanned Route:** A virtual connection (logical path) is established before any packets are sent. All packets belonging to a specific message follow this same path.
    - **Three Phases:** Communication involves three phases: Connection Setup, Data Transfer, and Teardown.
    - **Addressing:** Packets contain a **flow label** or **virtual circuit identifier (VCI)** instead of a full destination address. Forwarding decisions are based on this label.
    - **Sequencing:** Because all packets follow the same path, they generally arrive in order.

**4. Comparison**

- **Reliability:** In a datagram network, if a node fails, packets can be routed around it. In a virtual circuit network, if a node fails, all virtual circuits passing through that node are lost.
- **Delay:** Datagram networks have no setup delay but may experience higher processing delay per packet (routing decisions). Virtual circuit networks require a setup delay, but packet forwarding is faster once the circuit is established.

---

### **Topic 3: Performance Metrics in Switched Networks**

This topic covers how we measure the efficiency and speed of data movement in circuit and packet-switched networks. The primary metrics are **Delay (Latency)** and **Throughput**.

**1. Components of Delay (Latency)** The total time it takes for data to travel from the source to the destination is called latency. It is the sum of four specific types of delays:

- **Transmission Delay:** The time required to push all of the packet's bits onto the link.
    - Formula: $L / R$ (where $L$ is the packet size in bits and $R$ is the transmission rate/bandwidth in bits per second).
- **Propagation Delay:** The time it takes for a bit to travel physically from one end of the link to the other.
    - Formula: $D / S$ (where $D$ is the distance and $S$ is the speed of light in the medium).
- **Queuing Delay:** The time a packet spends waiting in a buffer (queue) at a router before it can be transmitted. This depends heavily on network congestion.
- **Processing Delay:** The time required for a router to examine the packet header, check for bit errors, and determine the output link.

**2. Delay Comparison: Circuit vs. Packet Switching**

- **Circuit Switching Delay:**
    - **Setup:** Requires a significant initial delay to establish the dedicated circuit (call setup time).
    - **Transfer:** Once connected, data flows continuously with minimal delay. There is **no queuing or processing delay** at intermediate nodes during transfer because the path is reserved.
    - **Total Delay:** Setup Time + Total Propagation Delay + Transmission Time.
- **Packet Switching Delay:**
    - **Setup:** Connectionless packet switching (datagrams) has no setup delay.
    - **Transfer:** Each packet must be stored and forwarded at every router. This introduces **transmission delay at every hop** (store-and-forward delay), plus potential **queuing and processing delays** at every router.
    - **Total Delay:** Sum of (Transmission + Propagation + Queueing + Processing) for every hop the packet traverses.

**3. Application Sensitivity** Different applications have different tolerances for these metrics:

- **Loss-Intolerant Applications:** Applications that cannot function if data is missing (e.g., E-mail, File Transfer, Web browsing). Packet switching networks (like the Internet) are designed to support these well via protocols like TCP.
- **Delay-Intolerant Applications:** Applications that require timely delivery and cannot tolerate lags (e.g., Voice over IP, Video Conferencing). Circuit switching is traditionally better for these, whereas packet switching struggles to guarantee low latency without specific Quality of Service (QoS) mechanisms.

---
## 📡 Chapter 3: Physical Layer – Essentials

### 1. Signal Characteristics

Basic properties defining periodic analog signals.

|**Concept**|**Definition**|**Formula**|**Unit**|
|---|---|---|---|
|**Period (T)**|Time taken for one complete cycle.|$T = 1/f$|$s, ms, \mu s, ns$|
|**Frequency (f)**|Number of cycles per second.|$f = 1/T$|$Hz, kHz, MHz, GHz$|
|**Phase**|Signal position relative to time zero.|$rad = deg \times \frac{2\pi}{360}$|Degrees $(^\circ)$, Radians|
|**Wavelength ($\lambda$)**|Distance traveled in one period.|$\lambda = c/f$|$m, km$|
|**Bandwidth (B)**|Range of frequencies in a signal.|$B = f_{high} - f_{low}$|$Hz, kHz, MHz$|

---

### 2. Power & Signal Quality

Metrics for measuring signal strength and the impact of noise.

- **Decibel (dB):** A logarithmic ratio used to express gain or loss.
    
    - _Power:_ $dB = 10 \log_{10}(P_2/P_1)$
        
    - _Voltage:_ $dB = 20 \log_{10}(V_2/V_1)$
        
    - _Absolute Power (dBm):_ $10 \log_{10}(P_{mW})$
        
- **Signal-to-Noise Ratio (SNR):**
    
    - $SNR = \frac{\text{Signal Power}}{\text{Noise Power}}$
        
    - $SNR_{dB} = 10 \log_{10}(SNR)$
        

---

### 3. Data Rate & Channel Capacity

The theoretical and practical limits of data transmission.

|**Concept**|**Definition**|**Formula**|
|---|---|---|
|**Bit Rate**|Actual bits transmitted per second.|$BitRate = \frac{Bits}{Time}$|
|**Nyquist Rate**|Max bit rate for **noiseless** channels.|$BitRate = 2B \log_2(L)$|
|**Shannon Capacity**|Max bit rate for **noisy** channels.|$C = B \log_2(1 + SNR)$|
|**Throughput**|Actual speed of data transfer.|$Throughput \le Bandwidth$|
|**Bits per Level**|Number of bits per signal level ($L$).|$n = \log_2(L)$|

---

### 4. Transmission Timing & Delay

How long it takes for data to travel from A to B.

- **Propagation Time ($T_{prop}$):** Time for a bit to travel the physical distance.
    
    $$T_{prop} = \frac{\text{Distance}}{\text{Propagation Speed}}$$
    
- **Transmission Time ($T_{trans}$):** Time to push the entire message onto the link.
    
    $$T_{trans} = \frac{\text{Message Size}}{\text{Bandwidth}}$$
    
- **Total Latency:**
    
    $$\text{Latency} = T_{prop} + T_{trans} + T_{queue} + T_{process}$$
    
- **Bandwidth-Delay Product (BDP):** Defines the "filling capacity" of the link (max bits in flight).
    
    $$BDP = Bandwidth \times Delay$$
    

---

### 5. Cheat Sheet & Constants

#### **Unit Conversions**

- **Time:** $1s \rightarrow 10^3 ms \rightarrow 10^6 \mu s \rightarrow 10^9 ns$
    
- **Frequency:** $1 GHz \rightarrow 10^3 MHz \rightarrow 10^6 kHz \rightarrow 10^9 Hz$
    
- **Data Rate:** $1 Gbps \rightarrow 10^3 Mbps \rightarrow 10^6 Kbps \rightarrow 10^9 bps$
    

#### **Important Constants**

- **Light (Vacuum):** $3 \times 10^8 \text{ m/s}$
    
- **Light (Cable):** $\approx 2.4 \times 10^8 \text{ m/s}$
    
- **dB Quick Math:**
    
    - $+3 dB$ = Power doubles
        
    - $-3 dB$ = Power halves
        
    - $+10 dB$ = Power increases $10\times$
        

