# CN — Module 3
## Data Link Layer

---

# Section 1 — Flow Control & ARQ (Pages 1–7)

---

## Stop-and-Wait Protocol → Pages 1–2

Sender sends ONE frame, stops, waits for ACK, then sends next. Prevents fast sender overwhelming slow receiver. Both frames and ACKs numbered alternately 0 and 1.

**Sender variable S** = seq no. of last sent frame
**Receiver variable R** = seq no. of next expected frame

**Lost ACK:** Timer expires → retransmit → receiver discards duplicate (R already moved on)
**Delayed ACK:** Same as lost — sender retransmits, receiver discards duplicate, sender discards second ACK
**Piggybacking:** Combine data + ACK into one frame → saves bandwidth

**What to write if asked:**
Stop-and-Wait is the simplest flow control protocol. The sender transmits one frame and waits for an ACK before sending the next. Both data and ACK frames are numbered 0 and 1 alternately. If the ACK is lost, the sender's timer expires and it retransmits. The receiver discards duplicates because its variable R has already moved forward. Piggybacking combines a data frame with an ACK to save bandwidth.

**Efficiency formula:**
```
U = 1/(1+2a)    where a = tp/tt
tp = propagation delay (distance/speed)
tt = frame size / bandwidth
```

If a is large (long distance OR fast link) → efficiency terrible → need sliding window.

**Numerical template:**
```
Given: BW, tp, efficiency requirement
Step 1: From efficiency ≥ X% → solve for tt
        e.g. ≥50% → tt/(tt+2tp) ≥ 0.5 → tt ≥ 2×tp
Step 2: Frame size = tt × BW

Example: tp=20ms, BW=4Kbps, efficiency≥50%
tt ≥ 2×20ms = 40ms
Frame size ≥ 40×10⁻³ × 4000 = 160 bits ✓
```

---

## Sliding Window Protocol → Pages 3–4

Instead of one frame at a time, sender keeps a window of W frames it can send without waiting. As ACKs come back, window slides forward. Keeps link busy during propagation delays.

**Sender window variables:**
- **SF** = oldest unACKed frame (Send First)
- **SL** = last frame allowed to send (Send Last)
- **S** = most recently sent frame
- **Receiver R** = next expected frame number

**Window size limits:**

| Protocol | Max Window Size |
| -------- | --------------- |
| Go-Back-N | Ws ≤ 2ⁿ - 1 |
| Selective Repeat | Ws ≤ 2ⁿ⁻¹ |

**Efficiency:**
```
If W ≥ 1+2a → Efficiency = 100% (link never idle)
If W < 1+2a → Efficiency = W/(1+2a)
```

**What to write if asked:**
The sliding window protocol allows the sender to transmit multiple frames before waiting for an ACK. The sender maintains SF (oldest unACKed) and SL (last allowed to send). The window slides when ACKs arrive. Go-Back-N uses window ≤ 2ⁿ-1 with receiver window of 1. Selective Repeat uses window ≤ 2ⁿ⁻¹ with same size receiver window.

---

## Go-Back-N ARQ → Pages 3–4

Sender window = up to 2ⁿ-1. Receiver window = ALWAYS 1 (accepts only in-order frames).

If frame N is lost → receiver discards N and ALL subsequent → sends duplicate ACKs → sender timeout → retransmits N and everything after it.

ACKs are CUMULATIVE — ACK 5 means frames 0,1,2,3,4 all received OK.

**What to write if asked:**
In Go-Back-N, the sender window is up to 2ⁿ-1 but the receiver window is always 1. The receiver only accepts frames in strict order — any out-of-order frame is discarded. ACKs are cumulative, so ACK N confirms all frames before N were received. When frame N is lost, the receiver discards all subsequent frames and sends duplicate ACKs. When the sender's timer expires it retransmits frame N and all frames after it. This wastes bandwidth but is simple to implement.

**Lost frame scenario:**
```
Sender:   [0][1][2(LOST)][3][4][5]
Receiver: [0]✓ [1]✓  [3]✗(discard) [4]✗(discard)
          → sends ACK1, ACK1, ACK1...
Sender:   timeout → retransmits [2][3][4][5]
```

**Damaged/Lost ACK:**
- If ACK1,2,3 lost but ACK4 arrives before timer → no retransmit (cumulative covers all)
- If timer expires → retransmit everything from SF

**Efficiency worked example:**
```
Frame=1000b, BW=1Mbps, tp=25ms, Ws=7
tt = 1000/10⁶ = 1ms
a = 25/1 = 25
1+2a = 51
Ws=7 < 51 → Efficiency = 7/51 = 13.7%
For 100% efficiency: need Ws ≥ 51
```

---

## Selective Repeat ARQ → Pages 5–6

Sender window = up to 2ⁿ⁻¹. Receiver window = SAME size. Receiver BUFFERS out-of-order frames. Only the lost frame is retransmitted. Uses NAK (Negative ACK) for specific lost frame.

**What to write if asked:**
In Selective Repeat, both sender and receiver have window size 2ⁿ⁻¹. The receiver buffers out-of-order frames instead of discarding them. When a frame is lost, the receiver sends a NAK for that specific frame. The sender retransmits only that one frame. Once it arrives, the receiver delivers the whole buffered sequence in order. More efficient than Go-Back-N but requires more memory at both sender and receiver.

**Lost frame scenario:**
```
Sender:   [0][1][2(LOST)][3][4]
Receiver: [0]✓ [1]✓  [3]buffered [4]buffered
          → sends NAK2
Sender:   retransmits [2] only
Receiver: receives 2 → delivers 2,3,4 in order ✓
```

---

## Duplicate Acceptance Error — Why Window Size Matters → Page 7

**What to write if asked:**
With n=2 bits, sequence numbers are 0,1,2,3. If window = 3 (which exceeds 2ⁿ⁻¹=2):
- Sender sends 0,1,2. All ACKs lost. Sender retransmits 0,1,2.
- Receiver moved on and expects 3,0,1. It sees frame 0 arriving and thinks it is a NEW frame — not a retransmission. It accepts a duplicate thinking it is new. This is the Duplicate Acceptance Error.

With window ≤ 2ⁿ⁻¹=2, old and new sequence numbers never overlap so receiver always knows if a frame is a retransmission or new.

---

## ARQ Comparison Table → Page 7

| Feature | Go-Back-N | Selective Repeat |
| ------- | --------- | ---------------- |
| Window Size | Ws ≤ 2ⁿ-1 | Ws ≤ 2ⁿ⁻¹ |
| Receiver Window | Always 1 | Same as sender |
| Buffer | Sender only | Both sides |
| ACK type | Cumulative | Individual per frame |
| On Error | Retransmits ALL from lost frame | Retransmits ONLY lost frame |
| Bandwidth | Wasteful | Efficient |
| Complexity | Simple | Complex |

**Efficiency ratio (10 good frames, every 5th lost, window=3):**
- Go-Back-N: 10/18 = 55.5%
- Selective Repeat: 10/12 = 83.3%

---

# Section 2 — MAC Protocols & Ethernet (Pages 7–14)

---

## Pure ALOHA → Page 7

Transmit whenever data is ready. No sensing. Collision if any two frames overlap even 1 bit → both destroyed → wait random time → retransmit.

Vulnerable time = **2×Tfr**

**What to write if asked:**
Pure ALOHA is a random access protocol where stations transmit whenever they have data without sensing the channel. The vulnerable time is 2×Tfr because a frame can collide with any frame that started up to one full frame time before or after it. Maximum throughput is only 18.4% at load G=0.5.

**Formula + numerical template:**
```
S = G × e^(-2G)     Max S = 18.4% at G = 0.5

Step 1: Tfr = frame size / bandwidth
Step 2: G = frames_per_second × Tfr
Step 3: S = G × e^(-2G)
Step 4: Throughput = fps × S

Example: 200b frames, 200kbps, 1000fps
Tfr = 200/200,000 = 1ms
G = 1000 × 0.001 = 1
S = 1 × e^(-2) = 0.135
Throughput = 1000 × 0.135 = 135 frames/sec
```

---

## Slotted ALOHA → Pages 9–10

Time divided into slots = Tfr. Stations ONLY transmit at slot boundary. Partial overlaps impossible. Vulnerable time halved = **Tfr**.

**What to write if asked:**
Slotted ALOHA divides time into discrete slots equal to one frame transmission time. Stations can only begin transmitting at a slot boundary, eliminating partial collisions. This halves the vulnerable time to Tfr and doubles maximum throughput to 36.8% at G=1.

**Formula + numerical template:**
```
S = G × e^(-G)      Max S = 36.8% at G = 1

Same 4 steps — just use this formula instead

Example: 800b frames, 400kbps, 1000fps
Tfr = 800/400,000 = 2ms
G = 1000 × 0.002 = 2
S = 2 × e^(-2) = 0.271
Throughput = 1000 × 0.271 = 271 frames/sec
```

| | Pure ALOHA | Slotted ALOHA |
|---|---|---|
| Vulnerable time | 2×Tfr | Tfr |
| Max throughput | 18.4% | 36.8% |
| Best G | 0.5 | 1.0 |
| Sync needed | No | Yes |

**Probability formula (exactly one station transmits = success):**
```
P = n × p × (1-p)^(n-1)
n = number of stations
p = probability each transmits
Best p = 1/n
```

---

## CSMA → Pages 9–10

"Listen Before Transmit" — sense channel before sending.

**What to write if asked:**

**1-Persistent:** Sense channel. If idle → transmit immediately (prob 1). If busy → keep listening until idle then transmit immediately. HIGH collision risk — all waiting stations transmit at once when channel frees.

**Non-Persistent:** Sense channel. If idle → transmit. If busy → wait RANDOM time then sense again. Lower collisions but wastes idle time.

**p-Persistent (slotted):** Sense channel. If idle → transmit with prob p or defer one slot with prob (1-p). If busy → wait next slot. Balances both extremes.

---

## CSMA/CD (Wired Ethernet) → Pages 11–12

"Listen While Transmitting" — IEEE 802.3. If received signal ≠ transmitted signal → collision detected → abort → send JAM signal (32-48 bits) → Binary Exponential Backoff → retry.

**What to write if asked:**
CSMA/CD is used in wired Ethernet. The station senses the channel, transmits, and keeps monitoring. If it detects a collision, it immediately stops, sends a JAM signal to alert all stations, then waits a random backoff time before retrying. After the i-th collision it picks K randomly from {0 to 2ⁱ-1} and waits K×51.2μs. The range freezes after 10 collisions. After 16 collisions the station gives up entirely.

**Why CSMA/CA is used in wireless (not CSMA/CD):**
1. Hidden Terminal — A cannot hear C, both transmit to B → collision A can't detect
2. Own signal is so loud it drowns out any incoming signal → cannot detect collision while transmitting

---

## Min Frame Size Math → Pages 11–12

Sender must still be transmitting when collision returns — otherwise it finishes before detecting the collision and thinks it succeeded.

**What to write if asked:**
The minimum frame size exists so the sender is still transmitting when the worst-case collision signal returns. Frame transmission time must be ≥ 2 × propagation delay. For 10Mbps Ethernet with 2500m cable, round-trip = 51.2μs. Min frame = 10Mbps × 51.2μs = 512 bits = 64 bytes. Frames shorter than 64 bytes are padded.

**Numerical template:**
```
Min frame size = BW × 2×tp

Example: BW=10Mbps, tp=25.6μs
Tfr_min = 2 × 25.6μs = 51.2μs
Min frame = 10×10⁶ × 51.2×10⁻⁶ = 512 bits = 64 bytes ✓
```

---

## CSMA/CA (WiFi) → Pages 11–12

**What to write if asked:**
CSMA/CA is used in IEEE 802.11 wireless. It avoids collisions instead of detecting them. A station waits for the channel to be idle for a DIFS period, then starts a random backoff countdown. The countdown pauses when the channel is busy and resumes when idle. When counter = 0 the station transmits. If no ACK received, it doubles the contention window and retries.

RTS/CTS solves hidden terminal: A sends RTS to AP → AP sends CTS → all stations that hear CTS defer for the upcoming transmission, even those that couldn't hear A's RTS.

**IFS priority (shorter wait = higher priority):**
```
SIFS (10μs) < PIFS (30μs) < DIFS (50μs) < EIFS
SIFS = ACK, CTS (urgent)
DIFS = normal data frames
```

---

## Ethernet Frame Format (802.3) → Pages 13–14

**What to write if asked:**

| Field | Size | Purpose |
| ----- | ---- | ------- |
| Preamble | 7B | 10101010 — syncs receiver clock |
| SFD | 1B | 10101011 — marks exact frame start |
| Destination MAC | 6B | Where frame is going |
| Source MAC | 6B | Who sent it |
| Type/Length | 2B | ≤1536=length field; >1536=protocol (IP=0x0800) |
| Data | 46-1500B | Payload (padded if <46B) |
| FCS/CRC | 4B | Error detection checksum |

Min frame = 64B | Max frame = 1518B

**MAC Address format:** 00:1A:2B:3C:4D:5E
- Bit 0 of byte 1: 0=Unicast, 1=Multicast
- Bit 1 of byte 1: 0=Global (OUI assigned), 1=Local
- Bytes 1-3: OUI = manufacturer ID
- Bytes 4-6: Device specific (assigned by manufacturer)

---

## Ethernet Cables / Speeds → Pages 13–14

**Naming convention:** Speed + Base + Medium
e.g. 100Base-TX = 100Mbps, baseband, twisted pair Cat5

| Standard | Speed | Cable | Max Distance |
| -------- | ----- | ----- | ------------ |
| 10Base5 | 10 Mbps | Thick coax | 500m |
| 10Base2 | 10 Mbps | Thin coax | 185m |
| 10Base-T | 10 Mbps | UTP Cat3 | 100m |
| 100Base-TX | 100 Mbps | UTP Cat5 | 100m |
| 1000Base-T | 1 Gbps | UTP Cat5e | 100m |
| 10GBase-T | 10 Gbps | UTP Cat6a | 100m |

---

# Section 3 — Wireless Standards (Pages 15–17)

---

## WiFi (802.11) Architecture → Page 15

**What to write if asked:**
A BSS (Basic Service Set) is the smallest WiFi unit — a group of devices sharing the same wireless medium. In infrastructure BSS, there is an Access Point (AP) that bridges wireless to the wired network. In ad-hoc (IBSS) mode, devices communicate directly with no AP.

An ESS (Extended Service Set) is two or more BSS units connected through a Distribution System (usually wired Ethernet). The entire ESS looks like one single logical LAN to devices. This allows roaming — you can move between APs in the same building and stay connected because they are all in the same ESS.

**Frame Address Usage:**

| Frame Type | Addr 1 | Addr 2 | Addr 3 |
| ---------- | ------ | ------ | ------ |
| To AP | AP MAC | Source | Destination |
| From AP | Destination | AP MAC | Source |
| Ad-hoc | Destination | Source | BSSID |

---

## WiFi Standards Table → Page 15

| Standard | Frequency | Max Speed | Key Technology |
| -------- | --------- | --------- | -------------- |
| 802.11b | 2.4 GHz | 11 Mbps | DSSS |
| 802.11a | 5 GHz | 54 Mbps | OFDM |
| 802.11g | 2.4 GHz | 54 Mbps | OFDM, backward compatible |
| 802.11n | 2.4/5 GHz | 600 Mbps | MIMO |
| 802.11ac | 5 GHz | 3.47 Gbps | 8×8 MIMO, 160MHz |
| 802.11ax (WiFi 6) | 2.4/5/6 GHz | 9.6 Gbps | OFDMA, MU-MIMO |

---

## RFID → Pages 16–17

**What to write if asked:**
RFID uses radio waves to automatically identify tagged objects without line of sight. A passive tag has no battery — it gets power from the reader's radio signal. Works only at very short range (<10cm), very cheap (~$0.10). An active tag has its own battery and transmitter, works over 100m but costs ~$10+. Semi-passive has a battery for the chip but still relies on the reader's field to communicate.

Unlike barcodes, RFID does not need line of sight, can read multiple tags at once, and works over longer distances.

| Type | Power | Range | Cost |
| ---- | ----- | ----- | ---- |
| Passive | Reader field | <10cm | ~$0.10 |
| Semi-passive | Battery (chip only) | ~100m | ~$1 |
| Active | Battery + transmitter | 100m+ | ~$10+ |

| Band | Frequency | Key property |
| ---- | --------- | ------------ |
| LF | 125-134 kHz | Penetrates water/metal |
| HF | 13.56 MHz | NFC compatible |
| UHF | 860-960 MHz | Most common, retail/logistics |
| Microwave | 2.45/5.8 GHz | Longest range, high data rate |

**RFID vs Barcode:** RFID = no line of sight, multiple tags at once, read/write, longer range, costly. Barcode = needs line of sight, one at a time, read only, cheap.

---

## Bluetooth (802.15.1) → Pages 16–17

**What to write if asked:**
Bluetooth is for short-range personal area networks. It uses 2.4 GHz and switches rapidly between 79 channels (FHSS — Frequency Hopping Spread Spectrum) to avoid interference from WiFi and microwaves. It uses a master-slave piconet topology — one master controls up to 7 active slaves. Multiple piconets linked = scatternet.

| Layer | Function |
| ----- | -------- |
| Radio | Physical, FHSS |
| Baseband | Piconet management |
| LMP | Link management |
| HCI | Host controller interface |
| L2CAP | Logical link control |
| RFCOMM | Serial port emulation |
| SDP | Service discovery |
| Profiles | Application behaviour |

---

# FORMULA CHEAT SHEET (All Math in One Place)

```
STOP-AND-WAIT:
  a = tp/tt
  Efficiency = 1/(1+2a)
  Min frame: tt ≥ 2×tp → Frame size = BW × 2×tp

SLIDING WINDOW:
  Efficiency = W/(1+2a)  if W < 1+2a
  Efficiency = 1          if W ≥ 1+2a

PURE ALOHA:
  S = G×e^(-2G)   Max=18.4% at G=0.5   Vuln=2×Tfr
  Steps: Tfr=size/BW → G=fps×Tfr → S=formula → Throughput=fps×S

SLOTTED ALOHA:
  S = G×e^(-G)    Max=36.8% at G=1     Vuln=Tfr
  Same steps as above

CSMA/CD MIN FRAME:
  Frame size ≥ 2 × tp × BW
  10Mbps Ethernet → 64 bytes = 512 bits

PROBABILITY (exactly one station):
  P = n × p × (1-p)^(n-1)   Best p = 1/n

BACKOFF:
  i-th collision → K from {0 to 2ⁱ-1} → wait K×51.2μs
  Freeze after 10 collisions | Give up after 16

WINDOW SIZE LIMITS:
  Go-Back-N:        Ws ≤ 2ⁿ - 1
  Selective Repeat: Ws ≤ 2ⁿ⁻¹
```
