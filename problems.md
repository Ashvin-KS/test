# Chapter 3: Introduction to Physical Layer - Problems and Formulas

## Key Formulas

### Period and Frequency

```
f = 1/T
T = 1/f
```

Where:

- f = frequency (Hz)
- T = period (seconds)

### Phase

```
Phase in radians = (Phase in degrees) × (2π/360)
Phase in degrees = (Phase in radians) × (360/2π)
```

### Wavelength

```
Wavelength = (propagation speed) × period
λ = c/f
```

Where:

- λ = wavelength
- c = propagation speed
- f = frequency

### Decibel (dB)

```
dB = 10 log₁₀(P₂/P₁)
```

Where:

- P₁ = power at point 1
- P₂ = power at point 2

For voltage:

```
dB = 20 log₁₀(V₂/V₁)
```

For power in milliwatts:

```
dBm = 10 log₁₀(Pₘ)
```

Where Pₘ is power in milliwatts

### Signal-to-Noise Ratio (SNR)

```
SNR = (average signal power)/(average noise power)

SNRdB = 10 log₁₀(SNR)
```

### Nyquist Bit Rate (Noiseless Channel)

```
BitRate = 2 × bandwidth × log₂L
```

Where:

- bandwidth = channel bandwidth (Hz)
- L = number of signal levels

### Shannon Capacity (Noisy Channel)

```
Capacity = bandwidth × log₂(1 + SNR)
```

### Bit Length

```
Bit length = propagation speed × bit duration
```

### Propagation Time

```
Propagation time = Distance / Propagation Speed
```

### Transmission Time

```
Transmission time = Message size / Bandwidth
```

### Latency (Delay)

```
Latency = propagation time + transmission time + queuing time + processing delay
```

### Bandwidth-Delay Product

```
Bandwidth-delay product = bandwidth × delay
```

### Bits Per Level

```
Number of bits per level = log₂L
```

Where L = number of signal levels

---

## Examples from Text

### Example 3.1

**Problem:** The power in your house can be represented by a sine wave with a peak amplitude of 155 to 170 V. However, it is common knowledge that the voltage of the power in U.S. homes is 110 to 120 V. Explain this discrepancy.

**Solution:** These are root mean square (rms) values. The peak value is equal to 2^(1/2) × rms value.

### Example 3.2

**Problem:** What is the peak value of an AA battery?

**Solution:** The peak value of an AA battery is normally 1.5 V (constant).

### Example 3.3

**Problem:** The power we use at home has a frequency of 60 Hz (50 Hz in Europe). What is the period of this sine wave?

**Solution:**

```
T = 1/f = 1/60 = 0.0166 s = 16.6 ms
```

### Example 3.4

**Problem:** Express a period of 100 ms in microseconds.

**Solution:**

```
100 ms = 100 × 10⁻³ s = 100 × 10⁻³ × 10⁶ μs = 10⁵ μs
```

### Example 3.5

**Problem:** The period of a signal is 100 ms. What is its frequency in kilohertz?

**Solution:**

```
100 ms = 100 × 10⁻³ s = 10⁻¹ s
f = 1/T = 1/(10⁻¹) = 10 Hz = 10 × 10⁻³ kHz = 10⁻² kHz
```

### Example 3.6

**Problem:** A sine wave is offset 1/6 cycle with respect to time 0. What is its phase in degrees and radians?

**Solution:**

```
1/6 cycle = (1/6) × 360° = 60°
60° = 60 × (2π/360) rad = π/3 rad = 1.046 rad
```

### Example 3.10

**Problem:** If a periodic signal is decomposed into five sine waves with frequencies of 100, 300, 500, 700, and 900 Hz, what is its bandwidth? Draw the spectrum, assuming all components have a maximum amplitude of 10 V.

**Solution:**

```
B = fₕ - fₗ = 900 - 100 = 800 Hz
```

### Example 3.11

**Problem:** A periodic signal has a bandwidth of 20 Hz. The highest frequency is 60 Hz. What is the lowest frequency?

**Solution:**

```
B = fₕ - fₗ
20 = 60 - fₗ
fₗ = 60 - 20 = 40 Hz
```

### Example 3.12

**Problem:** A nonperiodic composite signal has a bandwidth of 200 kHz, with a middle frequency of 140 kHz and peak amplitude of 20 V. The two extreme frequencies have an amplitude of 0. What are the lowest and highest frequencies?

**Solution:**

```
Lowest frequency = 40 kHz
Highest frequency = 240 kHz
```

### Example 3.16

**Problem:** A digital signal has eight levels. How many bits are needed per level?

**Solution:**

```
Number of bits per level = log₂8 = 3 bits
```

### Example 3.17

**Problem:** A digital signal has nine levels. How many bits are needed per level?

**Solution:**

```
Number of bits per level = log₂9 = 3.17 bits
```

However, this is not realistic. The number of bits needs to be an integer and a power of 2. For this example, 4 bits can represent one level.

### Example 3.18

**Problem:** Assume we need to download text documents at the rate of 100 pages per second. What is the required bit rate of the channel?

**Solution:** A page averages 24 lines with 80 characters in each line. Assuming one character requires 8 bits:

```
Bit rate = 100 × 24 × 80 × 8 = 1,536,000 bps = 1.536 Mbps
```

### Example 3.19

**Problem:** A digitized voice channel is made by digitizing a 4-kHz bandwidth analog voice signal. We need to sample the signal at twice the highest frequency (two samples per hertz). Assuming each sample requires 8 bits, what is the required bit rate?

**Solution:**

```
Bit rate = 2 × 4000 × 8 = 64,000 bps = 64 kbps
```

### Example 3.20

**Problem:** What is the bit rate for high-definition TV (HDTV)?

**Solution:** HDTV has 1920 by 1080 pixels per screen, renewed 30 times per second. Twenty-four bits represent one color pixel:

```
Bit rate = 1920 × 1080 × 30 × 24 = 1,492,992,000 ≈ 1.5 Gbps
```

TV stations reduce this to 20-40 Mbps through compression.

### Example 3.21

**Problem:** What is the required bandwidth of a low-pass channel if we need to send 1 Mbps using baseband transmission?

**Solution:** a. Minimum bandwidth (rough approximation): B = bit rate/2 = 500 kHz b. Better result using first and third harmonics: B = 3 × 500 kHz = 1.5 MHz c. Still better using first, third, and fifth harmonics: B = 5 × 500 kHz = 2.5 MHz

### Example 3.22

**Problem:** We have a low-pass channel with bandwidth 100 kHz. What is the maximum bit rate of this channel?

**Solution:**

```
Maximum bit rate = 2 × bandwidth = 2 × 100 kHz = 200 kbps
```

### Example 3.26

**Problem:** Suppose a signal travels through a transmission medium and its power is reduced to one-half (P₂ = ½P₁). Calculate the attenuation.

**Solution:**

```
dB = 10 log₁₀(P₂/P₁) = 10 log₁₀(0.5P₁/P₁) = 10 log₁₀(0.5) = 10(-0.3) = -3 dB
```

A loss of 3 dB is equivalent to losing one-half the power.

### Example 3.27

**Problem:** A signal travels through an amplifier, and its power is increased 10 times (P₂ = 10P₁). Calculate the amplification.

**Solution:**

```
dB = 10 log₁₀(P₂/P₁) = 10 log₁₀(10P₁/P₁) = 10 log₁₀(10) = 10(1) = 10 dB
```

### Example 3.28

**Problem:** A signal travels from point 1 to point 4 with the following changes: -3 dB (point 1 to 2), +7 dB (point 2 to 3), -3 dB (point 3 to 4). What is the resultant decibel value?

**Solution:**

```
Total dB = -3 + 7 - 3 = 1 dB
```

The signal has gained in power.

### Example 3.29

**Problem:** Calculate the power of a signal if its dBm = -30.

**Solution:**

```
dBm = 10 log₁₀(Pₘ)
-30 = 10 log₁₀(Pₘ)
log₁₀(Pₘ) = -3
Pₘ = 10⁻³ mW
```

### Example 3.30

**Problem:** The loss in a cable is -0.3 dB/km. If the signal at the beginning of a cable has a power of 2 mW, what is the power of the signal at 5 km?

**Solution:**

```
Loss = 5 × (-0.3) = -1.5 dB
dB = 10 log₁₀(P₂/P₁) = -1.5
P₂/P₁ = 10⁻⁰·¹⁵ = 0.71
P₂ = 0.71 × 2 mW = 1.4 mW
```

### Example 3.31

**Problem:** The power of a signal is 10 mW and the power of the noise is 1 μW. What are the values of SNR and SNRdB?

**Solution:**

```
SNR = 10,000 μW / 1 μW = 10,000
SNRdB = 10 log₁₀(10,000) = 10 log₁₀(10⁴) = 40 dB
```

### Example 3.33

**Problem:** Consider a noiseless channel with a bandwidth of 3000 Hz transmitting a signal with two signal levels. What is the maximum bit rate?

**Solution:**

```
BitRate = 2 × 3000 × log₂2 = 6000 bps
```

### Example 3.34

**Problem:** Consider the same noiseless channel (3000 Hz bandwidth) transmitting a signal with four signal levels. What is the maximum bit rate?

**Solution:**

```
BitRate = 2 × 3000 × log₂4 = 12,000 bps
```

### Example 3.35

**Problem:** We need to send 265 kbps over a noiseless channel with a bandwidth of 20 kHz. How many signal levels do we need?

**Solution:**

```
265,000 = 2 × 20,000 × log₂L
log₂L = 6.625
L = 2^6.625 = 98.7 levels
```

Since this is not a power of 2, we need either 128 levels (280 kbps) or 64 levels (240 kbps).

### Example 3.37

**Problem:** Consider an extremely noisy channel where SNR is almost zero. What is the capacity?

**Solution:**

```
C = B log₂(1 + SNR) = B log₂(1 + 0) = B log₂(1) = B × 0 = 0
```

The capacity is zero regardless of bandwidth.

### Example 3.38

**Problem:** Calculate the theoretical highest bit rate of a regular telephone line with bandwidth 3000 Hz and SNR = 3162.

**Solution:**

```
C = B log₂(1 + SNR) = 3000 log₂(1 + 3162) = 3000 × 11.62 = 34,860 bps
```

### Example 3.39

**Problem:** SNRdB = 36 and channel bandwidth is 2 MHz. What is the theoretical channel capacity?

**Solution:**

```
SNRdB = 10 log₁₀(SNR)
SNR = 10^(SNRdB/10) = 10^3.6 = 3981
C = B log₂(1 + SNR) = 2 × 10⁶ × log₂(3982) = 24 Mbps
```

### Example 3.40

**Problem:** When SNR is very high, simplify the capacity formula. Use the previous example (SNRdB = 36, B = 2 MHz).

**Solution:** When SNR is very high, SNR + 1 ≈ SNR:

```
C = B × (SNRdB/3) = 2 MHz × (36/3) = 24 Mbps
```

### Example 3.41

**Problem:** We have a channel with 1-MHz bandwidth and SNR = 63. What are the appropriate bit rate and signal level?

**Solution:** First, use Shannon formula:

```
C = B log₂(1 + SNR) = 10⁶ log₂(64) = 6 Mbps
```

Choose 4 Mbps for better performance. Then use Nyquist formula:

```
4 Mbps = 2 × 1 MHz × log₂L
L = 4 signal levels
```

### Example 3.42

**Problem:** The bandwidth of a subscriber line is 4 kHz. What is the bandwidth for data transmission?

**Solution:** Up to 56,000 bps using a sophisticated modem.

### Example 3.43

**Problem:** If the telephone company increases bandwidth from 4 kHz to 8 kHz, what is the new data rate using the same technology?

**Solution:** 112,000 bps (doubled).

### Example 3.44

**Problem:** A network with bandwidth of 10 Mbps can pass an average of 12,000 frames per minute with each frame carrying 10,000 bits. What is the throughput?

**Solution:**

```
Throughput = (12,000 × 10,000) / 60 = 2 Mbps
```

### Example 3.45

**Problem:** What is the propagation time if the distance is 12,000 km and propagation speed is 2.4 × 10⁸ m/s?

**Solution:**

```
Propagation time = (12,000 × 1000) / (2.4 × 10⁸) = 50 ms
```

### Example 3.46

**Problem:** What are the propagation time and transmission time for a 2.5-KB message if bandwidth is 1 Gbps? Distance is 12,000 km and light travels at 2.4 × 10⁸ m/s.

**Solution:**

```
Propagation time = (12,000 × 1000) / (2.4 × 10⁸) = 50 ms
Transmission time = (2500 × 8) / 10⁹ = 0.020 ms
```

Propagation time dominates.

### Example 3.47

**Problem:** What are the propagation time and transmission time for a 5-MB message if bandwidth is 1 Mbps? Distance is 12,000 km and light travels at 2.4 × 10⁸ m/s.

**Solution:**

```
Propagation time = (12,000 × 1000) / (2.4 × 10⁸) = 50 ms
Transmission time = (5,000,000 × 8) / 10⁶ = 40 s
```

Transmission time dominates.

---

## Unit Conversion Tables

### Period

|Unit|Equivalent|
|---|---|
|Seconds (s)|1 s|
|Milliseconds (ms)|10⁻³ s|
|Microseconds (μs)|10⁻⁶ s|
|Nanoseconds (ns)|10⁻⁹ s|
|Picoseconds (ps)|10⁻¹² s|

### Frequency

|Unit|Equivalent|
|---|---|
|Hertz (Hz)|1 Hz|
|Kilohertz (kHz)|10³ Hz|
|Megahertz (MHz)|10⁶ Hz|
|Gigahertz (GHz)|10⁹ Hz|
|Terahertz (THz)|10¹² Hz|

---

## Important Constants

- Speed of light in vacuum: 3 × 10⁸ m/s
- Speed of light in typical cable: 2.4 × 10⁸ m/s
- 1 radian = 360/(2π) degrees ≈ 57.3°
- 1 degree = 2π/360 radians ≈ 0.01745 radians
- 2π radians = 360°

---

## Key Relationships

1. **Frequency and Period**: Inverse relationship (f = 1/T)
2. **Bandwidth and Bit Rate**: Proportional in baseband transmission
3. **SNR and Capacity**: Logarithmic relationship (Shannon)
4. **Signal Levels and Bits**: Logarithmic relationship (log₂L)
5. **Bandwidth-Delay Product**: Determines maximum bits in transit