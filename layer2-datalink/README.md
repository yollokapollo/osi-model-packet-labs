# Layer 2 – Data Link Layer

## 1. Definition & Core Concepts

The **Data Link Layer (Layer 2)** is the second layer of the **OSI (Open Systems Interconnection) Reference Model** (standardized in **ISO/IEC 7498-1**). While Layer 1 transmits raw, unstructured bitstreams (`1`s and `0`s) across physical media, Layer 2 groups those bits into structured **Frames**, provides reliable **node-to-node delivery** within the same local area network (LAN), controls access to the shared physical medium, and detects transmission bit errors.

To separate hardware medium access from upper-layer protocol identification, IEEE 802 divides Layer 2 into two sublayers:

* **MAC (Media Access Control – IEEE 802.3):** Controls how network interfaces access the physical medium, provides unique **48-bit MAC hardware addressing**, constructs **Ethernet frames**, and verifies frame integrity via CRC checksums.
* **LLC (Logical Link Control – IEEE 802.2):** Acts as the interface between the MAC sublayer and Layer 3 network protocols (such as IPv4, ARP, or IPv6), identifying which upper-layer protocol is encapsulated inside the frame payload.

### Key Responsibilities of Layer 2
* **Physical Hardware Addressing (MAC):** Every network interface card (NIC) is assigned a 48-bit (6-byte) hexadecimal **MAC address** (e.g., `0001.6352.4539`), split into two halves:
  * **OUI (Organizationally Unique Identifier – first 24 bits):** Assigned by the IEEE to identify the hardware vendor.
  * **NIC Specific (last 24 bits):** Unique serial identifier assigned by the manufacturer.
* **Layer 2 Addressing & Delivery Modes:**
  * **Unicast:** Addressed to a single destination NIC's burned-in MAC address (e.g., `0090.2bc0.c2e8`).
  * **Broadcast (`FFFF.FFFF.FFFF`):** Addressed to every host within the same Layer 2 broadcast domain.
  * **Multicast (`0100.5E00.0000` – `0100.5E7F.FFFF`):** Addressed to a specific group of subscribed hosts.
* **Ethernet II Frame Structure:**
  * **Preamble (7 Bytes) & SFD (1 Byte):** Alternating bit pattern (`101010...10`) that synchronizes receiver clocks, followed by the Start Frame Delimiter (`10101011`) marking byte `0` of the actual frame.
  * **Destination MAC (6 Bytes) & Source MAC (6 Bytes):** Hardware addresses of the receiving node and the transmitting node.
  * **EtherType (2 Bytes):** Identifies the encapsulated upper-layer protocol (`0x0800` = IPv4, `0x0806` = ARP, `0x86DD` = IPv6).
  * **Payload / Data (46–1500 Bytes):** Encapsulated Layer 3 packet data (zero-padded if smaller than 46 bytes to meet the 64-byte minimum Ethernet frame size).
  * **FCS – Frame Check Sequence (4 Bytes):** Contains a **CRC-32** checksum calculated over the frame. If bit corruption occurred on Layer 1, the receiving NIC's CRC check fails and the corrupted frame is **silently dropped** without Layer 2 retransmission.
* **Switch Forwarding Logic (Learn, Flood, Forward, Filter):**
  1. **Learn:** Reads the **Source MAC** of every incoming frame and records it alongside the ingress port and VLAN ID in the switch's **MAC Address Table (CAM Table)**.
  2. **Flood:** If the **Destination MAC** is a broadcast (`FFFF.FFFF.FFFF`) or an unknown unicast address, the switch forwards the frame out of **all active ports in the same VLAN except the ingress port** (*Ingress Filtering*).
  3. **Forward:** If the Destination MAC is already present in the CAM table, the switch forwards the frame exclusively out of that single mapped port.
  4. **Filter:** Never sends a frame back out of the same port on which it arrived.

---

## 2. Data Link Layer Hardware & Components

| Category | Components / Examples | Function on Layer 2 |
| :--- | :--- | :--- |
| **NIC (MAC Controller)** | Ethernet / Wi-Fi Network Interface Card | Encapsulates packets into Ethernet II frames, verifies FCS checksums, and filters incoming frames by destination MAC. |
| **Layer 2 Switch** | Cisco Catalyst `2960-24TT`, Linux Bridge | Inspects Ethernet headers in hardware (ASIC), dynamically learns Source MACs into its CAM table, and isolates collision domains per port. |
| **Network Bridge** | Legacy 2-Port Bridge / Software Virtual Bridge | Connects two LAN segments and filters local frames based on learned MAC addresses. |
| **Wireless Access Point (WAP)** | `IEEE 802.11` Access Point | Bridges wireless `802.11` frames onto wired `802.3` Ethernet segments on Layer 2. |

---

## 3. Protocols & Standards on Layer 2

* **IEEE 802.3 (Ethernet):** Defines wired Ethernet framing, MAC addressing, and medium access control (`CSMA/CD` on half-duplex, full-duplex point-to-point switching).
* **ARP (Address Resolution Protocol – RFC 826, EtherType `0x0806`):** Resolves a known Layer 3 **IPv4 address** to an unknown Layer 2 **MAC address** inside a local broadcast domain.
* **STP / RSTP (Spanning Tree Protocol – IEEE 802.1D / 802.1w):** Prevents Layer 2 switching loops and broadcast storms in redundant switch topologies by placing redundant links into a blocking state.
* **IEEE 802.1Q (VLAN Tagging):** Inserts a 4-byte VLAN tag into the Ethernet II header to logically divide a physical switch into isolated Layer 2 broadcast domains.
* **Link Discovery & WAN Framing:** `CDP` (Cisco Discovery Protocol), `LLDP` (Link Layer Discovery Protocol), `PPP` (Point-to-Point Protocol), and `HDLC`.

---

## 4. Address Resolution Protocol (ARP) & Switch CAM Table Mechanics

Before a host can transmit an IPv4 packet over Ethernet, it must populate the 6-byte **Destination MAC** field in the Ethernet II header. When `PC0` (`192.168.1.10`) pings `PC1` (`192.168.1.20`) for the first time, `PC0` knows `PC1`'s IP address (`192.168.1.20`) but has no entry for it in its local ARP cache. Layer 2 resolves this in four steps:

1. **ARP Request Encapsulation (Broadcast):** `PC0` buffers the outgoing ICMP Echo Request and builds an **ARP Request** (`Opcode: 0x0001`) asking *"Who has 192.168.1.20? Tell 192.168.1.10"*, leaving `TARGET MAC: 0000.0000.0000`. It wraps this ARP payload inside an Ethernet II broadcast frame (`DEST ADDR: FFFF.FFFF.FFFF`, `TYPE: 0x0806`).
2. **Switch Dynamic Learning & Ingress-Filtered Flooding:** When the frame enters `FastEthernet0/1`, the switch learns `PC0`'s source MAC (`0001.6352.4539`) on `Fa0/1`. Because the destination MAC is `FFFF.FFFF.FFFF`, the switch floods the frame out of `Fa0/2` and `Fa0/3`—**explicitly excluding `Fa0/1`** so the sender never receives its own broadcast back.
3. **NIC Acceptance vs. ARP Target Filtering:**
   * Because the Ethernet destination is `FFFF.FFFF.FFFF`, **every NIC in the broadcast domain accepts the frame on Layer 2** and passes the `0x0806` payload to its ARP process.
   * Bystander `PC2` (`192.168.1.30`) sees that `TARGET IP: 192.168.1.20` does not match its own IPv4 address and **drops the packet** without replying.
   * Target `PC1` (`192.168.1.20`) matches `TARGET IP`, caches `PC0`'s MAC/IP mapping, and sends an **ARP Reply (`Opcode: 0x0002`)** directly to `0001.6352.4539` as a **Unicast** Ethernet frame.
4. **Unicast Forwarding & Asymmetric CAM Table Population:** The switch learns `PC1`'s source MAC (`0090.2bc0.c2e8`) on `Fa0/2` from the ARP Reply and forwards the reply strictly out of `Fa0/1`. Because `PC2` never transmitted a frame back, **`Fa0/3` remains unlearned in the switch's MAC address table**.

---

## 5. Typical Layer 2 Failures, Diagnostics & Remediation

| Failure Type | Root Cause | Symptoms | How to Verify / Diagnose | Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **Port Security Violation (`err-disabled`)** | Unauthorized MAC address connected to a secured switchport (`maximum` exceeded) | Link triangles turn red immediately upon frame transmission; complete Layer 2 isolation | `show port-security interface <intf>` shows `Secure-shutdown`; `show interfaces status` shows `err-disabled` | Reconnect the authorized device, then manually reset the port via `shutdown` followed by `no shutdown`. |
| **Switching Loop / Broadcast Storm** | Redundant physical cables between switches without active Spanning Tree (`STP`/`RSTP`) | Switch CPU spikes to 100%, CLI lags, rapid LED flashing, total LAN outage | `show interfaces` shows skyrocketing broadcast packet counters; captures flooded with duplicate broadcasts | Enable **RSTP** (`spanning-tree mode rapid-pvst`) and configure `spanning-tree bpduguard enable` on access ports. |
| **MAC Address Flapping** | Same source MAC rapidly arriving on two different switch ports (physical loop or cloned MAC) | Intermittent packet drops and erratic switch forwarding | Cisco IOS logs `%SW_MATM-4-MACFLAP_NOTIF` warnings | Break the physical Layer 2 loop or fix the duplicate MAC address configuration on the host. |
| **Corrupted Frames / FCS Errors** | EMI interference, damaged patch cables, or duplex mismatch corrupting frame bits | Slow throughput, upper-layer retransmissions, silent frame drops | `show interfaces` shows incrementing `CRC` and `input errors` counters | Replace faulty cabling, enforce matching speed/duplex, and route cables away from power sources. |
| **ARP Spoofing / Poisoning** | Malicious host sends forged ARP Replies mapping its own MAC to another host's IP | Traffic interception (MitM) or blackholed LAN communication | `arp -a` shows multiple IP addresses mapped to the same MAC address | Enable **Dynamic ARP Inspection (DAI)** alongside **DHCP Snooping** on managed switches. |
| **VLAN Mismatch** | Access ports or trunk ports assigned to different VLAN IDs | Hosts in the same IP subnet cannot resolve ARP or ping each other | `show vlan brief` and `show interfaces trunk` show mismatched VLAN assignments | Assign both communicating access ports to the same VLAN (`switchport access vlan <id>`). |

---

## 6. Cisco Packet Tracer

> *Containerlab (`clab`) Linux bridge & `tcpdump` / Wireshark implementation will follow in [Section 7](#7-containerlab).*

### Lab Overview & Addressing Table (`layer2.pkt`)

To observe Ethernet II framing, ARP broadcast flooding, dynamic CAM table learning, and Layer 2 Port Security enforcement, a star-topology LAN was built in Cisco Packet Tracer (`layer2.pkt`):

| Device | Role / Model | Switch Port | IPv4 Address | Subnet Mask | MAC Address |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Switch2`** | Cisco Catalyst `2960-24TT` | `Fa0/1` – `Fa0/3` | — *(Layer 2 Switch)* | — | — |
| **`PC0`** | Authorized Host 1 (`PC-PT`) | `FastEthernet0/1` | `192.168.1.10` | `255.255.255.0` | `0001.6352.4539` |
| **`PC1`** | Target Host 2 (`PC-PT`) | `FastEthernet0/2` | `192.168.1.20` | `255.255.255.0` | `0090.2bc0.c2e8` |
| **`PC2`** | Silent Bystander Host 3 (`PC-PT`) | `FastEthernet0/3` | `192.168.1.30` | `255.255.255.0` | *(Silent bystander)* |
| **`PC3`** | Rogue / Unauthorized Host (`PC-PT`) | `FastEthernet0/1` *(Phase 3)* | `192.168.1.10` | `255.255.255.0` | `0001.4293.676C` |

![Layer 2 Baseline Topology](screenshots/cpt-topology.png)

---

### Phase 1: Initial Switch CAM Table State

Before any host transmits traffic, `Switch2` has no knowledge of which MAC addresses reside behind `Fa0/1`, `Fa0/2`, or `Fa0/3`. Querying the CAM table via CLI confirms it is completely empty:

```text
Switch>enable
Switch#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

Switch#
```

![Empty Switch MAC Address Table](screenshots/cpt-mac-table-empty.png)

---

### Phase 2: Live ARP Broadcast, Frame Inspection & Dynamic MAC Learning

Switching to **Simulation Mode** (filtered to `ARP` and `ICMP`) and sending a **Simple PDU** from `PC0` (`192.168.1.10`) to `PC1` (`192.168.1.20`) demonstrates the complete Layer 2 discovery and unicast forwarding sequence:

![ARP Broadcast and ICMP Unicast Simulation](screenshots/arp-simulation.gif)

#### 1. Switch Forwarding & Ingress Filtering Decision
When `PC0`'s ARP Request enters `FastEthernet0/1`, the switch processes the Layer 2 header *(note: captured while the device was still named `Switch1` before being renamed to `Switch2`)*:
* **Dynamic Source Learning:** The switch checks `0001.6352.4539` against its CAM table, finds no entry, and dynamically binds `0001.6352.4539` to `FastEthernet0/1` in VLAN 1.
* **Broadcast Flooding with Ingress Filtering:** Because the destination MAC is `FFFF.FFFF.FFFF` (Broadcast), the switch floods the frame out of **`FastEthernet0/2` and `FastEthernet0/3`**, intentionally excluding `FastEthernet0/1` so `PC0` never receives its own broadcast back.
* **No Switch ARP Reply:** Step 6 in the OSI panel notes *"The active VLAN interface is not up. The ARP process ignores the frame"*—because `Switch2` operates purely at Layer 2 with no active Layer 3 SVI IP address, it forwards the broadcast transparently without answering it itself.

![Switch OSI Model ARP Flooding Decision](screenshots/cpt-arp-switch-osi.png)

#### 2. Ethernet II & ARP Header Inspection
Inspecting the **Inbound PDU Details** on bystander `PC2` (`192.168.1.30`) exposes the exact bit-level fields of the flooded Layer 2 frame:
* **Ethernet II Header:**
  * `PREAMBLE: 101010..10` (7 bytes) & `SFD` (1 byte): Physical clock synchronization and start-of-frame marker.
  * `DEST ADDR: FFFF.FFFF.FFFF`: Layer 2 broadcast MAC address forcing all NICs in the LAN to accept the frame.
  * `SRC ADDR: 0001.6352.4539`: Burned-in MAC address of `PC0`.
  * `TYPE: 0x0806`: EtherType indicating that the payload is an ARP message rather than an IPv4 packet (`0x0800`).
  * `FCS: 0x00000000`: 4-byte Frame Check Sequence trailer for CRC-32 error detection.
* **ARP Payload:**
  * `HARDWARE TYPE: 0x0001` (Ethernet) & `PROTOCOL TYPE: 0x0800` (IPv4)
  * `HLEN: 0x06` (6-byte MAC length) & `PLEN: 0x04` (4-byte IPv4 length)
  * `OPCODE: 0x0001` (ARP Request)
  * `SOURCE MAC: 0001.6352.4539` / `SOURCE IP: 192.168.1.10`
  * `TARGET MAC: 0000.0000.0000` (All-zeros placeholder because `PC1`'s MAC is unknown)
  * `TARGET IP: 192.168.1.20`

![Inbound Ethernet II and ARP Frame Details](screenshots/cpt-inbound-pdu-frame-bc.png)

#### 3. Host Filtering (Drop vs. Unicast Reply) & Updated CAM Table
* **Selective Host Processing:** `PC2` (`192.168.1.30`) decapsulates the ARP request, sees `TARGET IP: 192.168.1.20 != 192.168.1.30`, and discards it (**red X**). `PC1` (`192.168.1.20`) matches `TARGET IP` (**green checkmark**), records `PC0`'s MAC in its ARP table, and sends a **Unicast ARP Reply (`OPCODE: 0x0002`)** directly to `0001.6352.4539`. Once `PC0` learns `PC1`'s MAC (`0090.2bc0.c2e8`), the ICMP Echo Request and Echo Reply travel strictly as **Unicast** frames between `Fa0/1` and `Fa0/2` (`Last Status: Successful`), leaving `PC2` completely untouched.

![ARP Broadcast Filtering at PC1 and PC2](screenshots/cpt-arp-broadcast.png)

* **Updated CAM Table Proof:** Re-running `show mac address-table` after the ping confirms that `Switch2` learned `0001.6352.4539` on `Fa0/1` and `0090.2bc0.c2e8` on `Fa0/2`. **`Fa0/3` (`PC2`) is still absent** because a Layer 2 switch learns MAC addresses exclusively from incoming source frames—and `PC2` never sent any traffic back:

```text
Switch>show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0001.6352.4539    DYNAMIC     Fa0/1
   1    0090.2bc0.c2e8    DYNAMIC     Fa0/2
Switch>
```

![Updated Switch MAC Address Table](screenshots/cpt-mac-table-updated.png)

---

### Phase 3: Layer 2 Security Lab – Port Security Violation (`err-disabled`)

To demonstrate Layer 2 access control and a real-world switchport failure mode, **Port Security** was configured on `Switch2` interface `FastEthernet0/1` so that **only `PC0`'s MAC address (`0001.6352.4539`)** is permitted on that port:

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
`PC0` was unplugged from `FastEthernet0/1` and replaced with a rogue host (`PC3`), configured with the exact same IPv4 address (`192.168.1.10`) as `PC0`, but possessing a different burned-in MAC address (`0001.4293.676C`). Initially, the physical link displays green triangles because Layer 1 has valid electrical carrier—until `PC3` transmits its first ARP frame to reach `PC1` (`192.168.1.20`). The instant that frame arrives on `Fa0/1`, `Switch2` drops it and shuts down the port:

![Port Security Violation Simulation](screenshots/port-security.gif)

#### 2. Switch PDU Inspection on Port Security Violation
Inspecting the blocked frame at `Switch2` shows `PC3`'s Ethernet II frame (`0001.4293.676C >> FFFF.FFFF.FFFF`) entering `FastEthernet0/1` on `In Layers`, while **`Out Layers` remains completely empty**. `Switch2` evaluates the frame against the port's security table before any flooding or forwarding occurs and drops it immediately:

![Switch Port Security Violation Drop](screenshots/cpt-pdu-osi-port-security.png)

#### 3. CLI Verification (`Secure-shutdown` & `err-disabled`)
Querying `Switch2` via CLI confirms the exact security state, violation counter, and offending MAC address:

```text
Switch#enable
Switch#show port-security interface FastEthernet0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Aging Time                 : 0 mins
Aging Type                 : Absolute
SecureStatic Address Aging : Disabled
Maximum MAC Addresses      : 1
Total MAC Addresses        : 1
Configured MAC Addresses   : 1
Sticky MAC Addresses       : 0
Last Source Address:Vlan   : 0001.4293.676C:1
Security Violation Count   : 1

Switch#show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        err-disabled 1          auto    auto  10/100BaseTX
Fa0/2                        connected    1          a-full  a-100 10/100BaseTX
Fa0/3                        connected    1          a-full  a-100 10/100BaseTX
```

![Switch CLI Port Security and Interface Status](screenshots/cpt-switch-port-security.png)

#### 4. Recovery Behavior: Why Reconnecting `PC0` Alone Is Not Enough
Disconnecting `PC3` and plugging the legitimate `PC0` (`0001.6352.4539`) back into `FastEthernet0/1` **does not restore connectivity**—the link triangles remain **red** and traffic continues to fail (`Last Status: Failed`) because `violation shutdown` places the interface into an administrative `err-disabled` state:

![Persistent err-disabled State After Reconnecting PC0](screenshots/cpt-recovery-failed.png)

To recover an `err-disabled` port after removing the unauthorized device, an administrator must explicitly bounce the interface on `Switch2`:

```text
Switch2# configure terminal
Switch2(config)# interface FastEthernet0/1
Switch2(config-if)# shutdown
Switch2(config-if)# no shutdown
Switch2(config-if)# end
```

---

### Key Takeaways & What Was Demonstrated

* **Broadcast vs. Unicast efficiency:** ARP uses Layer 2 broadcasts (`FFFF.FFFF.FFFF`) strictly to resolve an unknown MAC address; once learned, all subsequent frames are forwarded as targeted unicasts.
* **Ingress Filtering prevents switch loops:** A switch floods broadcasts out of every active port in the VLAN **except** the port on which the frame was received.
* **Switches learn exclusively from Source MACs:** Silent hosts like `PC2` that drop broadcasts without replying never appear in `show mac address-table`.
* **Layer 2 Port Security enforces hardware identity:** Cloning an IP address (`192.168.1.10`) cannot bypass Layer 2 access control when a switchport is locked to a specific MAC address (`0001.6352.4539`), immediately putting the port into `err-disabled` until manually reset (`shutdown` / `no shutdown`).

---

## 7. Containerlab

*Coming soon: Building a multi-node Linux bridge topology in Containerlab, inspecting kernel FDB/MAC tables (`bridge fdb show`) and ARP neighbor caches (`ip neigh`), and capturing live Ethernet II & ARP frames with `tcpdump` / Wireshark.*
