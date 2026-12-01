# Layer 1 – Physical Layer

## 1. Definition & Core Concepts

The **Physical Layer (Layer 1)** is the lowest layer of the **OSI (Open Systems Interconnection) Reference Model** (defined in **ISO/IEC 7498-1**). Its sole responsibility is the **unstructured, raw transmission of bits (`0`s and `1`s)** over a physical medium.

At Layer 1, devices have **no awareness** of MAC addresses, IP addresses, packets, frames, or applications. Instead, this layer defines the mechanical, electrical, functional, and procedural specifications required to activate, maintain, and deactivate physical links between network nodes:

* **Signal Representation & Line Coding:** Translating binary bits into physical signals:
  * **Electrical voltage changes** over copper cables (e.g., Twisted Pair).
  * **Light pulses** (LED or laser) over fiber-optic cables.
  * **Electromagnetic radio waves** (RF) over wireless media.
* **Bit Synchronization & Clocking:** Ensuring sender and receiver agree on when a bit starts and ends.
* **Transmission Modes:**
  * **Simplex:** Unidirectional communication only (e.g., radio broadcast).
  * **Half-Duplex:** Bidirectional communication, but only one device can transmit at a time (requires collision detection).
  * **Full-Duplex:** Simultaneous bidirectional transmission and reception on separate wire pairs or channels.
* **Physical Topology:** How devices are physically wired together (point-to-point, star, bus, mesh).

---

## 2. Physical Layer Hardware & Media

Layer 1 encompasses all passive cabling components as well as active hardware that regenerates or converts raw signals without inspecting frame or packet headers:

| Category | Components / Examples | Function on Layer 1 |
| :--- | :--- | :--- |
| **Transmission Media** | Copper Twisted Pair (`Cat5e`, `Cat6`, `Cat6a`, `Cat7`), Fiber Optic (`Single-Mode` / `Multi-Mode`), Coaxial | Carries electrical currents or light pulses between endpoints. |
| **Connectors & Patching** | `RJ45`, `LC` / `SC` / `ST` fiber connectors, Patch Panels, Wall Jacks | Standardizes physical plug interfaces and structured cabling terminations. |
| **NIC (PHY Transceiver)** | Network Interface Card (physical port/transceiver part) | Converts digital data from the host bus into physical signals on the wire. |
| **Repeater** | Signal Booster / Copper or Fiber Repeater | Receives weak/attenuated signals, amplifies/reshapes them, and retransmits them to extend range. |
| **Hub (Multiport Repeater)** | Legacy Ethernet Hub | Floods every incoming electrical bit out of all other ports indiscriminately (creates a single collision domain). |
| **Media Converter** | Copper-to-Fiber Converter, `SFP` / `SFP+` Transceivers | Converts electrical signals (1000BASE-T) into optical signals (1000BASE-LX/SX) and vice versa. |

---

## 3. Standards & Physical Signaling ("Protocols")

Unlike Layers 2 through 7, Layer 1 does **not** use logical protocols with headers, trailers, or addressing. Instead, it relies on **physical layer standards** that govern cabling, pinouts, frequencies, and line coding:

* **IEEE 802.3 (Ethernet PHY):** Defines physical Ethernet variants such as `10BASE-T`, `100BASE-TX` (Fast Ethernet, 100 Mbps), `1000BASE-T` (Gigabit Ethernet, 1 Gbps), and `10GBASE-SR`.
* **Line Coding Schemes:** `Manchester Encoding` (10 Mbps Ethernet), `4B5B` + `MLT-3` (100BASE-TX), and `PAM-5` (1000BASE-T).
* **CSMA/CD (Physical Carrier Sense):** *Carrier Sense Multiple Access with Collision Detection* — listens for electrical voltage on the wire before transmitting on half-duplex links.
* **Other Physical Standards:** `IEEE 802.11` PHY (Wi-Fi radio modulation), `ITU-T G.992` (DSL), `RS-232` (serial console cables), `SONET/SDH`, and `Bluetooth` PHY.

---

## 4. Pinouts & Cabling: Straight-Through vs. Cross-Over (`MDI` / `MDI-X`)

Standard Fast Ethernet (`100BASE-TX`) uses four wires (two twisted pairs) inside an 8-pin RJ45 connector (wired according to **TIA/EIA-568A** or **TIA/EIA-568B**):

* **Pins 1 & 2:** Transmit (`TX+`, `TX-`) on a PC NIC.
* **Pins 3 & 6:** Receive (`RX+`, `RX-`) on a PC NIC.

Because endpoints and switches have opposite internal pin assignments, the cable type determines whether signals align properly:

1. **MDI (Medium Dependent Interface — PCs, Routers, Servers):** Transmits on Pins 1 & 2 (`TX`), receives on Pins 3 & 6 (`RX`).
2. **MDI-X (MDI Crossover — Switches, Hubs):** Receives on Pins 1 & 2 (`RX`), transmits on Pins 3 & 6 (`TX`).

### Why Cable Selection Matters
* **Copper Straight-Through Cable (Pin 1→1, 2→2, 3→3, 6→6):**
  * **PC (`MDI`) ↔ Switch (`MDI-X`):** Works because PC `TX` (1, 2) connects directly to Switch `RX` (1, 2).
  * **PC (`MDI`) ↔ PC (`MDI`):** **Fails** because both devices transmit on Pins 1 & 2 (`TX ↔ TX`) and listen on Pins 3 & 6 (`RX ↔ RX`). Neither device hears any signal.
* **Copper Cross-Over Cable (Pin 1→3, 2→6, 3→1, 6→2):**
  * **PC (`MDI`) ↔ PC (`MDI`):** **Works** because the cable internally crosses the transmit pair of one PC to the receive pair of the other PC.

> **Auto-MDI-X in Practice (`2960-24TT` vs. `PC-PT`):** Modern switches like the **Cisco 2960-24TT** have **Auto-MDI-X** enabled by default, allowing the switch port to automatically detect swapped TX/RX pairs and electronically reconfigure its internal pinout. As a result, replacing the Straight-Through cable between `PC0` and `Switch0` with a **Cross-Over** cable still produces a **green link** (after the 30-second STP transition). Basic `PC-PT` endpoints in Packet Tracer, however, lack Auto-MDI-X—meaning a direct `PC-to-PC` link with a Straight-Through cable fails (red) because neither side can automatically adapt its transmit and receive pins.

---

## 5. Typical Layer 1 Failures, Diagnostics & Remediation

| Failure Type | Root Cause | Symptoms | How to Verify / Diagnose | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **Unplugged / Broken Cable** | Disconnected RJ45 plug, severed wire, or powered-off NIC | Red link lights; no traffic possible | Visual inspection; `show interfaces` shows `down, line protocol is down (notconnect)` | Reseat or replace the patch cable; verify NIC power state. |
| **Wrong Cable Type (Pinout Mismatch)** | Straight-through cable used between two `MDI` devices (e.g., PC-to-PC) without Auto-MDI-X | Link indicators stay red on both ends; zero carrier signal | Check cable type (solid vs. dashed in Packet Tracer) or use a hardware cable tester | Use a **Cross-Over** cable (or place a switch between the devices). |
| **Administratively Disabled Port** | Port manually shut down via CLI (`shutdown`) | Link indicator is red; interface refuses carrier | `show interfaces` reports `administratively down, line protocol is down (disabled)` | Enter interface configuration mode and execute `no shutdown`. |
| **Speed / Duplex Mismatch** | One side hardcoded to `100Mb/s Full-Duplex`, the other set to `Auto` (falls back to `Half-Duplex`) | Slow throughput, packet drops, intermittent timeouts | `show interfaces` shows `Full-duplex` on one end, `Half-duplex` on the other, plus rising **late collisions** and **CRC errors** | Set both sides to `speed auto` and `duplex auto` (or hardcode identical values on both ends). |
| **Attenuation / Max Length Exceeded** | Copper run exceeds **100 meters** (328 ft) | High bit-error rate, flapping link, dropped frames | Rising `CRC` and `input errors` in `show interfaces`; test with a TDR cable certifier | Keep copper runs under 100 m; add a switch/repeater or switch to fiber optics. |
| **Electromagnetic Interference (EMI) / Crosstalk** | Unshielded cable routed near power lines or untwisted pairs | Corrupted bits and invalid frame checksums | Rising `CRC` and `frame` errors in `show interfaces` | Reroute cables away from power sources or use shielded twisted pair (`STP`/`S/FTP`). |

---

## 6. Cisco Packet Tracer

> *Containerlab (`clab`) implementation will follow below.*

### Lab Overview & Ports Used (`layer1.pkt`)

To isolate and observe pure Layer 1 behavior, three side-by-side scenarios were built in Cisco Packet Tracer (`layer1.pkt`):

1. **Scenario A – Standard LAN Connection (`PC0` ↔ `Switch0` ↔ `PC1`):**
   * **Devices:** `PC0` (`PC-PT`), `Switch0` (`Cisco 2960-24TT`), `PC1` (`PC-PT`)
   * **Ports Used:**
     * `PC0` (`FastEthernet0`) ↔ `Switch0` (`FastEthernet0/1`)
     * `PC1` (`FastEthernet0`) ↔ `Switch0` (`FastEthernet0/2`)
   * **Cabling:** **Copper Straight-Through** (solid black lines)
2. **Scenario B – Direct Peer-to-Peer with Cross-Over (`PC2(1)` ↔ `PC3(1)`):**
   * **Devices:** `PC2(1)` (`PC-PT`), `PC3(1)` (`PC-PT`)
   * **Ports Used:** `PC2(1)` (`FastEthernet0`) ↔ `PC3(1)` (`FastEthernet0`)
   * **Cabling:** **Copper Cross-Over** (dashed black line)
3. **Scenario C – Direct Peer-to-Peer with Straight-Through (`PC2` ↔ `PC3`):**
   * **Devices:** `PC2` (`PC-PT`), `PC3` (`PC-PT`)
   * **Ports Used:** `PC2` (`FastEthernet0`) ↔ `PC3` (`FastEthernet0`)
   * **Cabling:** **Copper Straight-Through** (solid black line — intentional Layer 1 wiring error)

---

### Link Status Indicators & Why Orange Turns Green After 30 Seconds

![Fresh Connection with Orange Switch Ports](screenshots/fresh-connection-orange.png)

When cabling devices in Cisco Packet Tracer, the small shapes at each cable end represent the **Layer 1 / Layer 2 port states**:

* **Green Triangles (`PC0`, `PC1`):** The network interface card has electrical power, detects a valid physical carrier signal on the wire, and is immediately ready to transmit bits.
* **Red Inverted Triangles (`PC2`, `PC3`):** Layer 1 link is **down**. Because a Straight-Through cable connects two identical `MDI` interfaces (`TX` to `TX`, `RX` to `RX`), no carrier signal is detected on the receive pins.
* **Orange Circles (`Switch0` ports `Fa0/1` and `Fa0/2`):**
  * **Why orange?** On the physical layer, the cable is already connected, but Cisco Catalyst switches run **Spanning Tree Protocol (STP, IEEE 802.1D)** by default on switch ports to prevent switching loops.
  * **Why does it switch to green after ~30 seconds?** A newly connected switch port must pass through two STP transition timers before forwarding user traffic:
    1. **Listening State:** `15 seconds` (listens for BPDUs to ensure no loop exists)
    2. **Learning State:** `15 seconds` (populates the MAC address table without forwarding frames yet)
    3. **Forwarding State (`30 seconds` total):** The orange circle turns into a **green triangle**, and normal traffic flows.

---

### Scenario Comparison & ICMP Reachability Test

![Layer 1 Topology Comparison](screenshots/topology.png)

Once all valid links stabilized (green triangles), IPv4 addresses in the same subnet were assigned to test reachability using **Simple PDU (ICMP Ping)** in the bottom-right PDU List Window:

1. **`PC0` ↔ `Switch0` ↔ `PC1` (Green / Green):** Full Layer 1 connectivity established through the switch's `MDI-X` ports.
2. **`PC2(1)` → `PC3(1)` via Cross-Over (Green / Green):**
   * **Result:** `Successful` (ICMP).
   * **Why:** Crossing Pins 1 & 2 to Pins 3 & 6 aligns `TX` with `RX` between the two PCs, proving that two hosts can form a valid Layer 1 link without a switch when the correct cable medium is used.
3. **`PC2` → `PC3` via Straight-Through (Red / Red):**
   * **Result:** `Failed` (ICMP).
   * **Why:** Without a working Layer 1 physical carrier (`no carrier`), the NIC cannot place electrical bits onto the wire. Higher-layer protocols (ARP on Layer 2, IP/ICMP on Layer 3) never even leave the source interface.

---

### Switch CLI Verification (`show interfaces`)

To verify Layer 1 states beyond visual indicators, the Cisco IOS CLI on `Switch0` was inspected using `show interfaces FastEthernet0/1`:

#### 1. Disconnected / Disabled State (`down / down`)

![Switch CLI Interface Down](screenshots/show-interfaces-FE01-down.png)

When the physical link on `FastEthernet0/1` and `FastEthernet0/2` was disconnected/disabled, IOS logged real-time syslog alerts (`%LINK-3-UPDOWN` and `%LINEPROTO-5-UPDOWN`) and reported:

* **`FastEthernet0/1 is down, line protocol is down (disabled)`:**
  * The first `down` confirms **Layer 1 failure** (no physical signal detected on the port).
  * `line protocol is down` indicates **Layer 2 is down** as a direct consequence (Layer 2 framing cannot operate without a working Layer 1 link).

#### 2. Connected & Operational State (`up / up`)

![Switch CLI Interface Up](screenshots/show-interfaces-FE01.png)

After restoring the physical connection to `PC0`, `show interfaces fastEthernet0/1` confirmed healthy Layer 1 operation:

* **`FastEthernet0/1 is up, line protocol is up (connected)`:** Physical electrical signaling (`is up`) and data link framing (`line protocol is up`) are both active.
* **Physical Layer Negotiation:** `Full-duplex, 100Mb/s` (`100BASE-TX` Fast Ethernet).
* **Layer 1 Error Counters:** `0 input errors, 0 CRC, 0 frame`, `0 output errors, 0 collisions`, `0 lost carrier, 0 no carrier` — confirming a clean physical link free of electrical interference or duplex mismatches.

---

### Key Takeaways & What Was Demonstrated

* **Layer 1 is the foundation of the entire OSI stack:** If Layer 1 is `down` (red triangles / `no carrier`), Layer 2 frames and Layer 3 IP packets cannot be transmitted regardless of correct IP configuration.
* **Hardware roles dictate cabling:** Connecting identical interfaces (`MDI` to `MDI`) requires a **Cross-Over** cable (or `Auto-MDI-X`), whereas connecting `MDI` to `MDI-X` (PC to Switch) requires a **Straight-Through** cable.
* **Switch ports have a 30-second convergence delay:** Orange circles on switch ports indicate STP Listening/Learning phases before transitioning to green Forwarding state.
* **CLI verification confirms physical health:** `show interfaces` exposes exact Layer 1 parameters (`up/up`, speed, duplex mode, CRC errors, collisions, and carrier loss).

---

## 7. Containerlab

*Coming soon: Simulating Layer 1 virtual Ethernet (`veth`) pairs, inspecting carrier state via `ip link` / `ethtool`, and testing link-down behavior in Linux containers.*
