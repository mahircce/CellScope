# 📡 CellScope — Interactive Wireless & Telecom Visualizer

**CellScope** is an interactive, bilingual (**Bangla & English**) web-based visual lab designed to demystify how modern cellular networks, cell towers, call handovers, IPABX office/area switching systems, and radio signal propagation work. Built as a zero-dependency, single-file web application, it turns complex telecom concepts into hands-on simulations.

## ✨ Interactive Labs Included

| Tab | Module | Interactive Features | 
| ----- | ----- | ----- | 
| **1** | **Tower & Call Journey** | 6 clickable tower hotspots, `360° Omni` vs `120° 3-Sector` patterns, BTS Shelter **X-Ray View**, 8-step animated **Call Journey** (Local & Roaming), live signal oscilloscope, and Half vs Full Duplex toggle. | 
| **2** | **Cells & Frequency Reuse** | Auto-fitted **19-cell & 37-cell** hexagonal grids, cluster switching ($N = 3, 4, 7, 12$), clickable Co-Channel Distance ($D$), **Cell Splitting** & **Sectoring** (`120°`/`60°`), live capacity calculator, and Cell Types explorer. | 
| **3** | **Call Handover Lab** | 3-cell driving simulator (`BS-1 → BS-2 → BS-3`), live `dBm` signal curves, adjustable handover margin ($\Delta = P_A - P_B$), **Hard vs Soft Handoff**, **MAHO** TDMA slot scanner, and Call Drop causes chart. | 
| **4** | **IPABX & Core Network** | Multi-building **Office & Area IPABX Simulator** (LAN, Fiber/VPN, SIP Cloud), working **Live Dialpad**, interactive **IVR Menu** (`1–4`), 3-way conference, Traditional PABX vs IPABX comparison, and Mobile Core Network explorer. | 
| **5** | **Signal & Fading Lab** | **Rician (LOS)** vs **Rayleigh (Multipath)** real-time wave simulator, **Rake Receiver** toggle, and interactive **Path Loss Calculator** (FSPL, Log-Distance, Okumura-Hata) with live phone signal bars. | 
| **6** | **Access, MIMO & 1G–5G** | **FDMA / TDMA / CDMA / OFDMA** spectrum visualizer, **MIMO** ($1\times 1, 2\times 2, 4\times 4$) Diversity vs Multiplexing, mouse-tracking **5G Beamforming**, **1G–5G** evolution timeline, and **Underwater Acoustic Communication**. | 

## 📚 Complete Theoretical Reference

### 1. Cell Tower Anatomy & BTS Components

A cellular base station (Cell Site) bridges wireless mobile handsets to the wired core network:

* **Cell Site Antennas:** Mounted at the top boom to radiate/receive RF electromagnetic waves. Can be **Omnidirectional** ($360^\circ$ horizontal coverage) or **Directional Sector Antennas** ($120^\circ$ or $60^\circ$ beams).

* **Microwave Dish Antenna:** Point-to-point Line-of-Sight (LOS) wireless backhaul linking towers to a Base Station Controller (BSC) where fiber is unavailable.

* **Coaxial Feeder & Waveguide:** Low-loss shielded cables (for RF antennas) and hollow metallic tubes (for high-frequency microwave dishes).

* **Cable Bridge (Ice Bridge):** Elevated metal tray protecting cables between the tower base and equipment shelter.

* **BTS Equipment Shelter:** Climate-controlled cabin containing:

  * **TRX (Transceivers):** Simultaneously transmit and receive radio channels.

  * **Duplexer:** Allows a single antenna to transmit and receive at the same time.

  * **RF Power Amplifier:** Boosts signal power for full-cell coverage.

  * **Dehydrator:** Pumps dry air into waveguides/cables to prevent moisture-induced signal loss.

  * **BBU (Baseband Unit) & Backup Battery:** Handles digital baseband processing, encryption, and uninterrupted power.

* **Underground Optical Fiber:** Converts RF signals into high-speed **light pulses** to carry voice and data to the core network (and undersea for international calls).

### 2. How a Mobile Call Works (8-Step Pipeline)

Unlike a **Walkie-Talkie (Half-Duplex)** where only one person can talk at a time on a shared frequency, mobile phones are **Full-Duplex** devices using separate uplink and downlink frequencies.

1. **Voice to Digital:** The phone's microphone (MEMS sensor + IC) converts analog voice into binary `0`s and `1`s.

2. **RF Transmission:** The internal antenna modulates these bits onto electromagnetic waves and transmits them to **Tower A**.

3. **Origin BTS Processing:** Tower A converts RF waves into high-frequency **light pulses** and processes/encrypts them in the BTS.

4. **Backhaul to BSC:** Light pulses travel via underground optical fiber (or microwave link) to the **Base Station Controller (BSC)**.

5. **Core Switching (MSC / HLR / VLR):** The **Home MSC** checks the **HLR** (Home Location Register) to locate the receiver. If the receiver is roaming, the call is forwarded to their **Foreign MSC (VLR)**.

6. **Paging & Channel Setup:** Destination **Tower B** pages the receiver's phone. Once it replies and rings, both towers assign unused voice channels (all in under 3 seconds).

7. **Destination Radiation:** Light pulses arrive at Tower B and convert back into RF electromagnetic waves.

8. **Digital to Voice:** The receiver's phone decodes the RF waves back into `0`s and `1`s, then into analog sound at the earpiece speaker.

### 3. Cellular Architecture, Hexagonal Cells & Frequency Reuse

Because electromagnetic waves weaken over distance and cannot bend around Earth's curvature, geographic regions are divided into **cells**. A **hexagon** is used as the theoretical model because it tiles an area without gaps or overlaps while approximating a circular radiation pattern (real-world footprints are irregular *amoeba* shapes due to terrain and buildings).

#### Key Formulas

* **Cluster Size (**$N$**):** Number of cells using the complete set of available frequencies:
  

  $$
  N = i^2 + i \cdot j + j^2 \quad (i, j \in \{0, 1, 2, 3, \dots\})
  $$

  
  *(Valid cluster sizes:* $N = 1, 3, 4, 7, 9, 12, 13, 19, \dots$*)*

* **Channels per Cell (**$k$**):** For $S$ total duplex channels, $k = \frac{S}{N}$.

* **Frequency Reuse Factor:** $\frac{1}{N}$

* **Co-Channel Reuse Ratio (**$Q$**):**
  

  $$
  Q = \frac{D}{R} = \sqrt{3N}
  $$

* **Co-Channel Distance (**$D$**):** Minimum distance between two cells using the same frequency band:
  

  $$
  D = R\sqrt{3N}
  $$

* **Hexagonal Cell Area:** $A \approx 2.6 R^2$

* **Total Network Capacity (**$C$**):** If a cluster is replicated $M$ times, $C = M \cdot S = M \cdot k \cdot N$.

#### Capacity Expansion & Cell Types

* **Cell Splitting:** Subdividing a congested macrocell into smaller microcells. Reducing radius by half ($R/2$) reduces required transmit power by $12\text{ dB}$ ($P_{t2} = \frac{P_{t1}}{16}$ for $n=4$) while multiplying capacity.

* **Cell Sectoring:** Replacing omnidirectional antennas with directional antennas (`120°` 3-sector or `60°` 6-sector) reduces co-channel interferers from $6$ down to $2$ (for `120°`, improving $S/I$ from $17\text{ dB}$ to $24.2\text{ dB}$) or $1$ (for `60°`).

* **Cell Hierarchy:** **Macrocell** ($1\text{–}30\text{ km}$), **Microcell** ($200\text{ m–}2\text{ km}$), **Picocell** ($4\text{–}200\text{ m}$), **Femtocell** ($10\text{–}30\text{ m}$), and **Umbrella Cell** (overlays microcells for fast-moving vehicles).

### 4. Call Handover (Handoff) & Call Drops

**Handover** is the seamless transfer of an active call or data session from one cell/channel to another as a user moves.

* **Handover Margin (**$\Delta$**):**
  

  $$
  \Delta = P_{\text{handoff}} (P_A) - P_{\text{min usable}} (P_B)
  $$

  * If $\Delta$ is **too small**, the call drops before the handover finishes.

  * If $\Delta$ is **too large**, unnecessary *ping-pong* handovers overload the MSC.

* **Hard vs. Soft Handoff:**

  * **Hard Handoff (*Break-before-Make*):** Disconnects from the old cell before connecting to the new one (e.g., GSM/LTE).

  * **Soft Handoff (*Make-before-Break*):** Maintains simultaneous connections to multiple towers during transition (e.g., CDMA).

* **MAHO (Mobile Assisted Handoff):** The mobile handset uses idle TDMA timeslots (`TS1–TS3`, `TS5–TS7`) to scan neighboring towers' **RSSI** and report measurements back to the serving base station.

* **4 Types of Handover:** **Intra-BTS** (same tower, new slot/freq), **Inter-BTS Intra-BSC** (same BSC), **Inter-BSC** (MSC-controlled), and **Inter-MSC** (between different MSC networks).

* **Typical Call Drop Causes:** Electromagnetic/fading issues (`51.4%`), irregular user/device behavior (`36.9%`), abnormal network signaling (`7.6%`), and others (`4.1%`).

### 5. IPABX (Office & Area Switching) & Mobile Core Network

#### IPABX vs. Traditional PABX

An **IPABX (Internet Protocol Private Automatic Branch Exchange)** is a private telephone switching system for offices, campuses, factories, or multi-building areas.

* **Internal & Multi-Building Calls:** Calls between office extensions (`100–104`) and remote branch/area extensions (`201–203`) route over existing **LAN, Fiber, or VPN** at **\$0 cost**.

* **IVR (Interactive Voice Response):** Automatically greets external callers and routes them based on keypad input (`Press 1 for Reception`, `Press 2 for IT`, etc.).

* **SIP Trunk / PSTN:** Dialing an access prefix (e.g., `9 + number`) bridges calls out to the public telecom network.

#### Mobile Core Network Elements

* **MS (Mobile Station):** Handset (**ME**, identified by **IMEI**) + **SIM** (stores **IMSI** and security keys).

* **BSS (Base Station Subsystem):** **BTS** (cell tower radio) + **BSC** (manages radio resources & local handovers).

* **NSS (Network Switching Subsystem):** **MSC** (core call switch), **HLR** (permanent home database), **VLR** (temporary visitor/roaming database), **AuC** (authentication & encryption), and **EIR** (IMEI White/Gray/Black lists).

* **OSS & PSTN:** **OSS** handles network monitoring/billing; **PSTN** connects mobile networks to landlines and global carriers.

### 6. Signal Propagation, Path Loss & Fading

* **Free Space Path Loss (FSPL):**
  

  $$
  PL(\text{dB}) = 20\log_{10}\left(\frac{4\pi d}{\lambda}\right)
  $$

* **Log-Distance Path Loss Model:**
  

  $$
  PL(d) = PL(d_0) + 10 n \log_{10}\left(\frac{d}{d_0}\right) + \chi_\sigma
  $$

  
  *(where* $n$ *is the Path Loss Exponent:* $2.0$ *for Free Space,* $2.7\text{–}3.5$ *Urban,* $3\text{–}5$ *Shadowed Urban,* $4\text{–}6$ *Obstructed Indoor).*

* **Okumura-Hata Model (Urban,** $150\text{–}1500\text{ MHz}$**):**
  

  $$
  L_U = 69.55 + 26.16\log_{10}(f) - 13.82\log_{10}(h_b) - C_H + \big(44.9 - 6.55\log_{10}(h_b)\big)\log_{10}(d)
  $$

* **Multipath Fading:** Reflection, diffraction, and scattering cause multiple delayed copies of a signal to interfere constructively or destructively.

  * **Rician Fading:** A strong dominant Line-of-Sight (LOS) path exists alongside reflected waves.

  * **Rayleigh Fading:** No direct LOS path; only scattered/reflected waves arrive, causing deep signal fades.

* **Rake Receiver:** Uses multiple sub-receivers (*fingers/correlators*) to align and combine delayed multipath signals, turning fading into signal gain.

### 7. Multiple Access, MIMO, 1G–5G & Underwater Wireless

* **Multiple Access Schemes:**

  * **FDMA:** Divides spectrum into separate frequency bands per user (1G).

  * **TDMA:** Shares one frequency band using rapid timeslots (2G GSM).

  * **CDMA:** All users share the full band simultaneously using unique orthogonal codes (3G).

  * **OFDMA:** Splits time and frequency into dense narrowband subcarriers for high throughput and multipath resilience (4G/5G).

* **MIMO (Multiple-Input Multiple-Output):** Uses multiple antennas ($2\times 2, 4\times 4, 8\times 8$) for **Spatial Diversity** (reliability) or **Spatial Multiplexing** (higher data rates). **5G Massive MIMO** adds **Beamforming** to steer focused radio beams directly toward moving users.

* **Cellular Generations:**

  * **1G (1979–84):** Analog voice (`AMPS`), up to `2.4 kbps`.

  * **2G (1991):** Digital voice (`GSM`), SIM cards, SMS (`64 kbps`), evolved to **GPRS/EDGE** (`384 kbps`).

  * **3G (2001):** Mobile broadband (`UMTS/HSPA+`), video calling (`2–21.6 Mbps`).

  * **4G (2009–10):** All-IP (`LTE`), `OFDMA` + `MIMO`, `VoLTE` (`100 Mbps–1 Gbps`).

  * **5G (2020+):** `5G NR`, `mmWave`, Massive MIMO, ultra-low latency, IoT (`1–20 Gbps`).

* **Underwater Wireless Communication:** Because RF waves attenuate rapidly in water, underwater networks use **Acoustic Waves** ($10\text{ Hz–}1\text{ MHz}$) to link ocean-floor sensors to an underwater sink (**UW-Sink**), which relays data vertically to a **Surface Buoy** and **Satellite**.

## 🚀 Getting Started

**CellScope** is built as a single, self-contained HTML file—no build tools, servers, or installations required!

1. **Clone the repository:**

   ```
   git clone https://github.com/mahircce/CellScope.git
   cd CellScope
   
   ```

2. **Launch the app:**
   Simply double-click `mobile_wireless_lab.html` (or `index.html`) to open it in any modern web browser (Chrome, Edge, Firefox, Safari).

## 👨‍💻 Author

Created by **T H Mahir**

* 🔗 **Portfolio & Links:** [bio.link/thmahir](https://bio.link/thmahir)

* 💻 **GitHub:** [github.com/mahircce](https://github.com/mahircce)

## ⚠️ Disclaimer

**CellScope** is an interactive educational visualizer built to simplify how mobile networks, cell towers, handovers, and IPABX switching systems work conceptually. Real-world telecom hardware, frequency allocations, and network configurations vary by carrier, standard, and region.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
