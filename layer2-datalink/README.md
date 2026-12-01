# Layer 2 – Data Link Layer

## 1. Definition & Core Concepts

The **Data Link Layer (Layer 2)** is the second layer of the **OSI (Open Systems Interconnection) Reference Model** (defined in **ISO/IEC 7498-1**). While Layer 1 transmits raw, unstructured bits over a physical medium, Layer 2 organizes those bits into structured **Frames**, provides **node-to-node delivery** within the same local area network (LAN), and detects transmission errors.

To accomplish this, IEEE 802 splits Layer 2 into two distinct sublayers:

* **MAC (Media Access Control – IEEE 802.3):** Controls physical access to the transmission medium, handles hardware addressing via **48-bit MAC addresses**, and encapsulates data into **Ethernet frames**.
* **LLC (Logical Link Control – IEEE 802.2):** Acts as the bridge between the MAC sublayer and Layer 3 network protocols (such as IPv4 or IPv6), identifying which upper-layer protocol is encapsulated inside the frame.

### Key Responsibilities of Layer 2
* **Physical Hardware Addressing (MAC):** Every network interface card (NIC) has a globally unique 48-bit hexadecimal **MAC address** (e.g., `0001.6352.4539`), split into:
  * **OUI (Organizationally Unique Identifier – first 24 bits):** Identifies the hardware vendor.
  * **NIC Specific (last 24 bits):** Unique serial identifier assigned by the manufacturer.
* **Frame Types & Destination Modes:**
  * **Unicast:** Sent to one specific destination MAC address (e.g., `0090.2BC0.C2E8`).
  * **Broadcast (`FFFF.FFFF.FFFF`):** Delivered to every host inside the same broadcast domain.
  * **Multicast (`0100.5E00.0000` – `0100.5E7F.FFFF`):** Delivered to a subscribed group of hosts.
* **Ethernet II Frame Structure:**
  * **Preamble (7 Bytes) & SFD (1 Byte):** Synchronizes receiver clocks and marks the start of the frame.
  * **Destination MAC (6 Bytes) & Source MAC (6 Bytes):** Layer 2 hardware addresses of receiver and sender.
  * **EtherType (2 Bytes):** Identifies the encapsulated Layer 3 payload (`0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6).
  * **Payload / Data (46–1500 Bytes):** Encapsulated packet data (padded if smaller than 46 bytes).
  * **FCS – Frame Check Sequence (4 Bytes):** Uses a **CRC-32** checksum to detect corrupted bits; damaged frames are silently dropped without retransmission on Layer 2.
* **Switch Forwarding Logic (Learn, Flood, Forward, Filter):**
  1. **Learn:** Examines the **Source MAC** of every incoming frame and records it alongside the ingress port and VLAN in the **MAC Address Table (CAM Table)**.
  2. **Flood:** If the **Destination MAC** is a broadcast (`FFFF.FFFF.FFFF`) or an unknown unicast address, the switch forwards the frame out of **all active ports in the same VLAN except the ingress port** (*Ingress Filtering*).
  3. **Forward:** If the Destination MAC is already known in the CAM table, the switch forwards the frame exclusively out of that single target port.
  4. **Filter:** Never reflects a frame back out of the port on which it arrived.

---

## 2. Data Link Layer Hardware & Components

| Category | Components / Examples | Function on Layer 2 |
| :--- | :--- | :--- |
| **NIC (MAC Controller)** | Ethernet / Wi-Fi Network Interface Card | Constructs and parses Ethernet II frames, verifies FCS checksums, and filters incoming frames by MAC address. |
| **Layer 2 Switch** | Cisco Catalyst `2960-24TT`, Linux Bridge | Forwards frames based on hardware MAC addresses using an ASIC-backed CAM table; breaks up collision domains per port. |
| **Network Bridge** | Legacy 2-Port Bridge / Virtual Software Bridge | Connects two LAN segments and filters local traffic based on MAC addresses. |
| **Wireless Access Point (WAP)** | `IEEE 802.11` Access Point | Translates wireless `802.11` frames into wired `802.3` Ethernet frames at the data link layer. |

---

## 3. Protocols & Standards on Layer 2

* **IEEE 802.3 (Ethernet):** Defines standard wired Ethernet framing, MAC addressing, and medium access control.
* **ARP (Address Resolution Protocol – RFC 826, EtherType `0x0806`):** Resolves a known Layer 3 **IPv4 address** into an unknown Layer 2 **MAC address** within a local subnet.
* **STP / RSTP (Spanning Tree Protocol – IEEE 802.1D / 802.1w):** Prevents Layer 2 switching loops and broadcast storms in redundant switch topologies by blocking redundant paths.
* **IEEE 802.1Q (VLAN Tagging):** Inserts a 4-byte VLAN tag into the Ethernet header to logically segment a physical switch into multiple isolated broadcast domains.
* **Link Discovery & WAN Framing:** `CDP` (Cisco Discovery Protocol), `LLDP` (Link Layer Discovery Protocol), `PPP` (Point-to-Point Protocol), and `HDLC`.

---

## 4. Address Resolution Protocol (ARP) & Switch CAM Table Mechanics

When Host A (`192.168.1.10`) wants to send an IP packet to Host B (`192.168.1.20`) on the same subnet for the first time, it knows Host B's IP address but **not** its MAC address. Because an Ethernet II frame cannot be transmitted without a destination MAC address, ARP resolves this gap in four steps:

1. **ARP Request (Broadcast):** Host A constructs an ARP Request (`Opcode: 0x0001`) asking *"Who has 192.168.1.20? Tell 192.168.1.10"*, sets `TARGET MAC: 0000.0000.0000`, and encapsulates it inside an Ethernet broadcast frame (`DEST ADDR: FFFF.FFFF.FFFF`).
2. **Switch Learning & Flooding:** The switch records Host A's Source MAC (`0001.6352.4539`) on `Fa0/1` and floods the broadcast out of `Fa0/2` and `Fa0/3`—**never back to `Fa0/1`** (preventing redundant traffic and loops).
3. **Host Filtering & ARP Reply (Unicast):**
   * Unrelated hosts (e.g., `PC2` at `192.168.1.30`) inspect the Target IP, realize it does not match their own IP, and **drop** the frame.
   * The target host (`PC1` at `192.168.1.20`) updates its own ARP cache with Host A's MAC and sends an **ARP Reply (`Opcode: 0x0002`)** directly to Host A's MAC address as a **Unicast** frame.
4. **Selective MAC Learning:** The switch learns `PC1`'s MAC address on `Fa0/2` from the ARP Reply's Source MAC. Because `PC2` dropped the request and never transmitted a frame back, **`Fa0/3` remains absent from the switch's MAC address table**.

---

## 5. Typical Layer 2 Failures, Diagnostics & Remediation

| Failure Type | Root Cause | Symptoms | How to Verify / Diagnose | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **Port Security Violation (`err-disabled`)** | Unauthorized MAC address connected to a secured access port (`maximum` exceeded) | Link turns red immediately upon frame arrival; host loses all connectivity | `show port-security interface <intf>` shows `Secure-shutdown`; `show interfaces status` shows `err-disabled` | Reconnect the authorized device, then manually reset the port via `shutdown` followed by `no shutdown`. |
| **Switching Loop / Broadcast Storm** | Redundant physical cables between switches with STP disabled or misconfigured | Extreme CPU load, switch freezes, rapid LED blinking, total network outage | `show interfaces` shows massive broadcast packet counters; Wireshark flooded with identical broadcast frames | Enable **RSTP/STP** (`spanning-tree mode rapid-pvst`) and configure `bpduguard` on edge ports. |
| **MAC Address Flapping** | Same MAC address rapidly appearing on two different switch ports (loop or duplicate MAC) | Intermittent packet loss and unstable switch forwarding | Syslog warning `%SW_MATM-4-MACFLAP_NOTIF` in Cisco IOS CLI | Locate and break the physical loop or fix the cloned/duplicate MAC configuration on the endpoint. |
| **Corrupted Frames / FCS Errors** | EMI noise, faulty cabling, or duplex mismatch corrupting bits inside frames | Slow throughput, retransmissions, silent frame drops | `show interfaces` shows rising `CRC` and `input errors` counters | Replace damaged cables, fix duplex mismatches, and shield runs from power interference. |
| **ARP Spoofing / Poisoning** | Rogue host sends forged ARP Replies associating its MAC with the gateway's IP | Man-in-the-Middle traffic interception or blackholed LAN traffic | `arp -a` shows two different IPs sharing the exact same MAC address | Enable **Dynamic ARP Inspection (DAI)** and **DHCP Snooping** on managed switches. |
| **VLAN Mismatch** | Host or trunk ports assigned to wrong/mismatched VLAN IDs | Devices in the same IP subnet cannot ping or resolve ARP | `show vlan brief` and `show interfaces trunk` reveal mismatched VLAN assignments | Assign both communicating access ports to the same VLAN (`switchport access vlan <id>`). |

---

## 6. Cisco Packet Tracer

> *Containerlab (`clab`) Linux bridge & `tcpdump` / Wireshark implementation will follow in [Section 7](#7-containerlab).*

### Lab Overview & Addressing Table (`layer2.pkt`)

To observe Ethernet framing, ARP broadcasts, dynamic MAC learning, and Layer 2 security enforcement, a star-topology LAN was built in Cisco Packet Tracer (`layer2.pkt`):

| Device | Role / Model | Switch Port | IPv4 Address | Subnet Mask | MAC Address |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Switch2`** | Cisco Catalyst `2960-24TT` | `Fa0/1` – `Fa0/3` | — *(Layer 2 Switch)* | — | — |
| **`PC0`** | Legitimate Host 1 (`PC-PT`) | `FastEthernet0/1` | `192.168.1.10` | `255.255.255.0` | `0001.6352.4539` |
| **`PC1`** | Target Host 2 (`PC-PT`) | `FastEthernet0/2` | `192.168.1.20` | `255.255.255.0` | `0090.2BC0.C2E8` |
| **`PC2`** | Bystander Host 3 (`PC-PT`) | `FastEthernet0/3` | `192.168.1.30` | `255.255.255.0` | *(Silent bystander)* |
| **`PC3`** | Rogue / Unauthorized Host (`PC-PT`) | `FastEthernet0/1` *(Phase 3)* | `192.168.1.10` | `255.255.255.0` | `0001.4293.676C` |

![Layer 2 Baseline Topology](screenshots/cpt-topology.png)

---

### Phase 1: Initial Switch CAM Table State

Before any traffic is transmitted between the hosts, `show mac address-table` on the switch confirms that the CAM table is completely empty—the switch has no knowledge of which MAC addresses reside behind `Fa0/1`, `Fa0/2`, or `Fa0/3`:

![Empty Switch MAC Address Table](screenshots/cpt-mac-table-empty.png)

---

### Phase 2: Live ARP Broadcast, Frame Inspection & MAC Learning

Switching to **Simulation Mode** (filtered to `ARP` and `ICMP`) and sending a **Simple PDU** from `PC0` (`192.168.1.10`) to `PC1` (`192.168.1.20`) visualizes the complete Layer 2 resolution and unicast ping cycle:

![ARP Broadcast and ICMP Unicast Simulation](screenshots/arp-simulation.gif)

#### 1. Switch Forwarding & Ingress Filtering Decision
When `PC0`'s ARP Request arrives on `FastEthernet0/1`, the switch inspects the **OSI Model** layers of the frame:
* **Dynamic MAC Learning:** The switch sees unknown source MAC `0001.6352.4539` on `FastEthernet0/1` and adds it to its MAC table.
* **Broadcast Flooding with Ingress Filtering:** Because the destination MAC is `FFFF.FFFF.FFFF` (Broadcast), the switch floods the frame out of **`FastEthernet0/2` and `FastEthernet0/3`**, intentionally excluding the ingress port `FastEthernet0/1` so `PC0` never receives its own broadcast back.

![Switch OSI Model ARP Flooding Decision](screenshots/cpt-arp-switch-osi.png)

#### 2. Ethernet II & ARP Header Inspection
Inspecting the **Inbound PDU Details** on `PC2` exposes the exact Layer 2 header fields of the flooded broadcast frame:
* **Ethernet II Header:**
  * `DEST ADDR: FFFF.FFFF.FFFF` (Layer 2 Broadcast)
  * `SRC ADDR: 0001.6352.4539` (`PC0`'s burned-in MAC address)
  * `TYPE: 0x0806` (Identifies the payload as an ARP message)
* **ARP Payload:**
  * `OPCODE: 0x0001` (ARP Request)
  * `SOURCE MAC: 0001.6352.4539` / `SOURCE IP: 192.168.1.10`
  * `TARGET MAC: 0000.0000.0000` (Blank placeholder because `PC1`'s MAC is still unknown)
  * `TARGET IP: 192.168.1.20`

![Inbound Ethernet II and ARP Frame Details](screenshots/cpt-inbound-pdu-frame-bc.png)

#### 3. Host Filtering (Drop vs. Reply) & Updated CAM Table
* **Selective Host Processing:** `PC2` (`192.168.1.30`) sees that `TARGET IP: 192.168.1.20` does not match its interface and discards the frame (**red X**). `PC1` (`192.168.1.20`) recognizes its IP (**green checkmark**) and returns a **Unicast ARP Reply** directly to `0001.6352.4539`. Subsequent ICMP Echo Request/Reply frames travel strictly between `PC0` and `PC1`, leaving `PC2` completely isolated from their unicast conversation.

![ARP Broadcast Filtering at PC1 and PC2](screenshots/cpt-arp-broadcast.jpg)

* **Updated CAM Table Proof:** Running `show mac address-table` after the ping confirms that only `Fa0/1` (`0001.6352.4539`) and `Fa0/2` (`0090.2bc0.c2e8`) were learned. **`Fa0/3` (`PC2`) is still absent** because a switch learns MAC addresses exclusively from incoming source frames, and `PC2` never transmitted any traffic.

![Updated Switch MAC Address Table](screenshots/cpt-mac-table-updated.png)

---

### Phase 3: Layer 2 Security Lab – Port Security Violation (`err-disabled`)

To demonstrate Layer 2 access control and a real-world failure mode, **Port Security** was configured on `Switch2` (`FastEthernet0/1`) so that **only `PC0`'s MAC address (`0001.6352.4539`)** is permitted on that port:

```text
Switch2> enable
Switch2# configure terminal
Switch2(config)# interface FastEthernet0/1
Switch2(config-if)# switchport mode access
Switch2(config-if)# switchport port-security
Switch2(config-if)# switchport port-security maximum 1
Switch2(config-if)# switchport port-security mac-address 0001.6352.4539
Switch2(config-if)# switchport port-security violation shutdown
Switch2(config-if)# end

```

#### 1. Live Simulation: Rogue Host (`PC3`) Blocked by Port Security

`PC0` was disconnected from `FastEthernet0/1` and replaced with a rogue host (`PC3`, configured with cloned IP `192.168.1.10` but a different hardware MAC address `0001.4293.676C`). Initially, the physical link shows green triangles because Layer 1 has valid carrier—until `PC3` transmits its first ARP frame and `Switch2` immediately drops it and shuts down the port:

#### 2. Frame Inspection & Violation Drop on Switch2

Inspecting the blocked PDU on `Switch2` shows the incoming Ethernet II frame from `0001.4293.676C` arriving on `FastEthernet0/1` while `Out Layers` remains completely empty—Port Security detects the unauthorized MAC address and drops the frame before forwarding:

#### 3. CLI Verification (`Secure-shutdown` & `err-disabled`)

Inspecting `Switch2` via CLI confirms the exact Layer 2 security lockdown:

* `show port-security interface FastEthernet0/1`: Reports **`Port Status : Secure-shutdown`**, **`Security Violation Count : 1`**, and logs the offending MAC **`Last Source Address:Vlan : 0001.4293.676C:1`**.
* `show interfaces status`: Shows `Fa0/1` in the **`err-disabled`** state while `Fa0/2` and `Fa0/3` remain `connected`.

#### 4. Recovery Behavior: Why Reconnecting `PC0` Alone Is Not Enough

Unplugging `PC3` and reconnecting the legitimate `PC0` (`0001.6352.4539`) back into `FastEthernet0/1` **does not restore connectivity**—the link triangles remain **red** because an `err-disabled` port requires explicit administrative recovery:

To clear `err-disabled` and restore the port on `Switch2`:

```text
Switch2# configure terminal
Switch2(config)# interface FastEthernet0/1
Switch2(config-if)# shutdown
Switch2(config-if)# no shutdown
Switch2(config-if)# end

```

---

### Key Takeaways & What Was Demonstrated

* **Broadcast vs. Unicast efficiency:** ARP uses Layer 2 broadcasts (`FFFF.FFFF.FFFF`) only to discover an unknown MAC address; once learned, all subsequent traffic uses targeted unicast frames.
* **Ingress Filtering prevents switch loops:** A switch floods broadcasts out of every active port in the VLAN **except** the port on which the frame arrived.
* **Switches only learn from incoming Source MACs:** Silent hosts like `PC2` that drop broadcasts without replying never appear in `show mac address-table`.
* **Layer 2 Port Security enforces hardware identity:** Spoofing an IP address (`192.168.1.10`) does not bypass Layer 2 security when a port is locked to a specific MAC address (`0001.6352.4539`), immediately placing the interface into `err-disabled` until manually reset (`shutdown` / `no shutdown`).

---

## 7. Containerlab

*Coming soon: Building a multi-node Linux bridge topology in Containerlab, inspecting kernel FDB/MAC tables (`bridge fdb show`) and ARP neighbor caches (`ip neigh`), and capturing live Ethernet II & ARP frames with `tcpdump` / Wireshark.*
