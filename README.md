> [!WARNING]
> **WIP: PRELIMINARY PLANNING/BRAINSTORMING**

# SPACE Cable Spec: Open Single-Cable Power + Data Bus for Robotics

Dec 15, 2026 · @Alain Millan

**SPACE** (Sensing, Power, Actuation & Control Electronics) is the open hardware ecosystem we are building for assistive technology and robotics. This spec is its interconnect layer; **ATOS**, our assistive-technologies operating system, runs on top.

- **What:** every board connects with **one off-the-shelf USB-C cable** that carries power and Ethernet, for links up to 5 A. Above 5 A, other cables are better (heavy link profile); everything from L2 up stays the same.
- **For:** **prototyping and R&D** of human-sized robots (wheelchairs, dog robots, small drones), not final products ([Scope](#scope)).
- **Bought:** industrial PoE switch (backbone), battery, PC, cameras, cables, mikroBUS sensor boards.
- **Designed:** two PCBs: a **Hub** (bridges the PoE backbone to a USB-C *island*, a group of Leaves) and a **Leaf** (any sensor or actuator node).
- **Data:** 100BASE-T1 (single-pair Ethernet, 100 Mb/s) on the cable’s D+/D−, with RTPS on top. It is a real switched Ethernet bus; USB-C is only the connector.
- **Power:** VBUS at 20 V / 100 W for first prototypes, 48 V / 240 W (PD EPR) later; switched on per cable after a PD handshake. A device that doesn’t answer (phone, laptop) gets 5 V and no data.
- **To decide:** [Decisions](#decisions-and-next-steps).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/example-system-dark.svg">
  <img alt="Off-the-shelf PoE backbone, USB-C islands at the edge" src="docs/img/example-system-light.svg">
</picture>

Here, two Battery Hubs and one PoE→USB Hub feed 12 Leaves that chain and branch along the frame; the joystick is dual-homed (linked to both Battery Hubs). Every board has a small switch, so **data** can chain, branch or loop (RSTP blocks loops); **power** is always a tree.

## Scope

- **Prototyping only.** Industrial products should use an existing ecosystem: Single Pair Ethernet (SPE: 100BASE-T1, 10BASE-T1L with PoDL power over the data pair, IEC 63171 connectors) or Beckhoff EtherCAT P.
- **EMC is considered, not required.** It becomes critical only in final products, which use shielded industrial cables.

**Prototype → product, at least:**

- Swap consumer USB-C for the automotive or M8 tier ([Connectors](#connectors-and-emc)), or move to an industrial ecosystem.
- Run EMC pre-compliance; qualify vibration, shock and temperature to the product’s standard.
- Replace the custom black channel with a certified safety protocol and stack.
- Add galvanic isolation where the product’s safety standard requires it.

## Why USB-C

**USB-C is the best link for ≤ 5 A, and only for ≤ 5 A.** Above 5 A (large drives, power distribution), hybrid M8/M12 or a separate power pair wins; see Power rules.

Versus the closest alternative (same PCBs, RJ45 + 100BASE-TX + PoE):

| Criterion | USB-C + 100BASE-T1 + PD | RJ45 + 100BASE-TX + PoE | Better |
| --- | --- | --- | --- |
| Power per link | Up to 240 W (48 V EPR) | \~71 W at the device (802.3bt) | USB-C |
| Power when branching | eFuse per out port; each subtree up to its link’s 240 W | Out ports split what the Leaf receives | USB-C |
| Data branching | 3-port switch per Leaf, RSTP | Same | Tie |
| Reach per cable | \~4 m | 100 m | Ethernet |
| Data rate | 100 Mb/s | 100 Mb/s, or 1 Gb/s on 4 pairs | Ethernet |
| EMC | 1 pair, automotive PHY + CMC; USB 2 cable quality varies | 2 pairs + magnetics; S/FTP cable easy to buy | Ethernet |
| Isolation | Optional variant | Built in, 1.5 kV | Ethernet |
| Interop | Custom VDM bring-up | Any Ethernet or PoE device works | Ethernet |
| Hubs | Custom Hub PCB | Off-the-shelf PoE switch + \~54 V boost | Ethernet |
| Leaf size, prototype / product (est.) | \~16 / \~6 cm³ | \~48 / \~30 cm³ | USB-C |
| Cable | \~4 mm OD, flexible | \~6 mm OD, stiffer | USB-C |

**Result:** USB-C suits dense, power-hungry builds (RJ45 Leaves: \~3× the volume in the example system, est.); Ethernet suits sparse, long-run or product builds. We use both: a PoE backbone with USB-C islands.

Also rejected: 10BASE-T1S multidrop (10 Mb/s shared, no branching; a possible cost-down once 802.3da adds power) and EtherCAT P / CAN-FD / fiber (vendor lock-in, too slow, few hybrid cables).

## How it works

### Boards

| Block | Main parts | Ports | Role |
| --- | --- | --- | --- |
| PoE switch (bought) | Battery-powered; VLAN, RSTP, PTP | RJ45 | Backbone; powers PC, cameras, lidar |
| **Hub**, Battery variant | LAN9372 switch + ESP32-P4; fused 48 V battery lead | RJ45 + 4 USB-C | Main island entry, up to 240 W per link |
| **Hub**, PoE→USB variant | Same PCB; PoE in (≤71 W shared) | RJ45 + 4 USB-C | Far, low-power island (10–20 m RJ45 run) |
| **Leaf** | ESP32-P4 + 3-port LAN937x switch + PD; mikroBUS + Qwiic | 1 in + 2 out USB-C, debug USB-C | Any sensor or actuator node |

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/hub-pcb-dark.svg">
  <img alt="Hub PCB: one board, two power options, four link ports" src="docs/img/hub-pcb-light.svg">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/leaf-pcb-dark.svg">
  <img alt="Leaf PCB: chains and branches; the local side can be isolated from the bus" src="docs/img/leaf-pcb-light.svg">
</picture>

The Leaf’s switch keeps forwarding while its MCU reboots, so a chain survives a firmware crash. Products reuse the Leaf’s KiCad design block next to their sensor; end nodes may drop the switch, keeping one PHY.

**Racer motor drive:** today it joins the backbone over its W5500 (100BASE-TX). The next Racer revision adds a 100BASE-T1 front end so it can sit in an island.

**Leaf variants** (same port block and firmware base):

| Variant | Adds | Use |
| --- | --- | --- |
| **Bus Leaf** | CAN (ESP32-P4 TWAI, classic CAN) with switchable termination, Qwiic/I²C (PCA9615 differential extender for runs over \~1 m), optional RS-485 for Dynamixel | Many devices on one Leaf for researchers and hobbyists; each device appears as RTPS topics in the manifest |
| **Camera Leaf** | USB-C host port (5 V out to the camera), UVC driver (esp-usb), P4 hardware H.264 encoder, RTP/RTSP streaming | Any off-the-shelf USB webcam becomes a network camera; \~2–4 Mb/s at 720p H.264 (est.), small share of the island’s 100 Mb/s |

### Link ports and bring-up

Every link port is identical: USB-C, CMC + ESD, PD controller, eFuse, 100BASE-T1 PHY.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/usbc-pinout-dark.svg">
  <img alt="SPACE link port: only VBUS, CC, D+/D− and GND are used" src="docs/img/usbc-pinout-light.svg">
</picture>

Only 12 of the 24 pins carry anything: VBUS for power, CC for the PD handshake, D+/D− for the 100BASE-T1 pair (tied across rows so either plug orientation works) and GND. The SuperSpeed pairs and SBU stay unconnected because SPACE uses USB 2.0 cables.

1. CC detects a partner at 5 V.
2. Both sides exchange a custom PD message (VDM: node ID, capabilities, hop count).
3. VBUS rises to 20 V (later 48 V) and the PHY starts; the power source is the PHY master.

Flashing and console go over Ethernet (OTA) or the debug USB-C.

### Power rules

Two link profiles share everything from L2 up (Ethernet, RTPS, VDM identity, safety layer); only the cable and power stage differ.

| Profile | Cable and connector | Current | Use |
| --- | --- | --- | --- |
| **USB-C** | USB-C, 100BASE-T1 on D+/D−, PD-negotiated VBUS | ≤ 5 A | Sensors, I/O, HMI, cameras, small drives |
| **Heavy** | M8/M12 hybrid, or 100BASE-T1 plus a separate power pair | > 5 A | Large drives (Racer), power distribution |

- **Power is a tree**; a dual-homed node ORs its two feeds.
- **eFuse per out port**, on only after the handshake; a short trips one cable.
- **Every buck takes 5–48 V**, since USB-C starts at 5 V.
- **≤5 A per cable** on the USB-C profile: up to 3 A with any data cable, 3–5 A only with e-marked cables, 240 W only with EPR (50 V) cables; \~0.2–0.5 V drop per hop.
- **48 V needs** EPR receptacles and an EPR PD controller. Prototype at 20 V with 60 V-rated parts, so 48 V is a port-block change.
- **Motor drives:** drives up to 5 A may draw from a USB-C link if they have a local brake chopper and reverse blocking, since regen can’t flow back into a PD source. Drives above 5 A (the Racer reaches \~1 kW) use the heavy link profile.

### Protocol and safety

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/osi-stack-dark.svg">
  <img alt="One Ethernet for everything; safety rides on top as a black channel" src="docs/img/osi-stack-light.svg">
</picture>

| Topic | Design |
| --- | --- |
| Traffic | RTPS on every node (full participant, no agent or bridge; contract in rammp-rtps), RTP video, OTA over TCP |
| Safety | Black channel: end-to-end CRC, sequence, IDs and timeout; a missed deadline → safe state. E-stop runs on top of RTPS with a watchdog/deadman |
| Priority | Safety and control in a high-priority VLAN class |
| Latency | \~10 µs per hop (small frames); +\~120 µs for a full frame |
| Time | PTP transparent clock in every switch |

### Sensors and USB devices

Prototypes plug bought Click boards into the mikroBUS socket (auto-identified by ID EEPROM); products put the sensor on the Leaf’s PCB. No sensor wires leave the enclosure; a remote sensor gets its own Leaf. With a USB host connector, a Leaf can bridge USB devices: webcam → RTP, USB-serial → TCP, keypad → RTPS topic.

🚀 A full USB/IP server for the ESP32-P4 (none exists in ESP-IDF yet) would let any Leaf carry **any USB device** over IP to the PC’s standard `usbip`, at up to \~60 Mb/s.

## Connectors and EMC

Same port design in every tier: CMC + ESD at the connector, 360° shell-to-chassis bond. Consumer parts have no vibration rating.

| Tier | USB-C link | Ethernet / PoE | When |
| --- | --- | --- | --- |
| Consumer | Standard USB-C | RJ45 | Prototypes |
| Automotive | Latched USB-C (Molex HSAutoLink C, Hirose AU1) | MATEnet / H-MTD | Vibration test fails; products |
| Industrial | M8 SPE hybrid | M8 D-coded; M12 X-coded for GbE | Sealed or high vibration; products |

## Standard USB devices on the bus

Any USB device plugged into a link port is safe because USB-PD gates power and data: an out port offers 20 V only after the SPACE VDM, and the PHY stays off until then.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/standard-usb-vs-space-dark.svg">
  <img alt="A phone or PC on a SPACE port gets 5 V and no data" src="docs/img/standard-usb-vs-space-light.svg">
</picture>

A standard device only gets what standard USB-PD gives every unknown partner: 5 V on VBUS. The 20 V offer and the Ethernet PHY both wait for the SPACE VDM, which no phone or PC can answer.

| Plugged in | Result |
| --- | --- |
| Phone or laptop into an out port | 5 V only; no data |
| PD charger into an in port | Leaf may run at 20 V (bench power); no data |
| Dual-role laptop or power bank into an out port | Our port is source-only, so it sinks 5 V; its USB host never sees T1 |
| Two out ports, or an out port into a PC source | Two sources never attach; nothing happens |

**Hardware rules:**

- PHY AC-coupled to D+/D− and off until the VDM completes.
- Hardware interlock holds out ports at 5 V until the MCU arms them; a firmware bug can’t put 20 V on a phone.
- MCU reset or watchdog timeout drops the port to 5 V or 0 V.

**Test matrix** (device × in / out / debug port, scope on VBUS, CC and D±): phones, laptops, PD and EPR chargers, power banks, docks, audio and debug accessories, legacy A-to-C cables (56 kΩ Rp), C-to-C couplers, charge-only cables, hot unplug at 20 V / 3 A, and a T1 PHY wrongly transmitting into a USB 2 PHY.

## Safety and redundancy

Redundancy buys availability, not safety: every lost link must end in a safe stop, and redundancy only makes those stops rarer.

**Safety layer** (works with zero redundancy):

- E-stop runs on top of RTPS with a watchdog/deadman: a missed message triggers the safe state.
- Black channel (CRC, sequence, timeout) plus a per-node watchdog (Racer: 200 ms); VBUS loss is a safe-state trigger.
- Switch ports boot blocked; chains capped at \~16 hops.

**Availability layer:**

| Option | How | Recovery | Cost |
| --- | --- | --- | --- |
| Dual-homed critical nodes | Joystick/HMI, power distribution and drive gateways get 2 sink ports (ideal-diode OR) to different Hubs or branches | Power: instant. Data: RSTP, roughly tens of ms to \~1 s, not bounded | One extra port on those nodes |
| Zero-loss data | PRP / 802.1CB (FRER): frames on both paths, duplicates dropped | 0 ms | Check LAN937x 802.1CB support; else software PRP on the P4 for safety topics only |
| Ring (dual-fed chain) | Fed from both ends; the middle tie link is data-only. On a break, the cut side does a PD Power Role Swap | Hundreds of ms; hold-up \~1.6 mF per 2 W node for 100 ms at 20 V | DRP ports, PR\_Swap firmware, hold-up caps |

**v1:** tree plus dual-homing for safety-critical nodes; black-channel timeout above worst-case RSTP recovery, or accept a safe stop on a single link fault. Add PRP/FRER only if zero-loss redundancy is required; rings in v2. Route redundant cables apart to avoid a common-cause cut.

## Isolation

A per-board option; cables, protocol and bring-up don’t change. Hubs ship isolated; the Leaf has both variants.

| Board | Barrier | Added parts | Cost | Efficiency |
| --- | --- | --- | --- | --- |
| Battery Hub | Battery + backbone ↔ USB-C island | Isolated 48 → 48 V converter as bus regulator | +$30–80 | \~96 → \~93% |
| PoE→USB Hub | Already isolated (PoE flyback) | None | $0 | — |
| Leaf, isolated | Bus side (ports, PD, eFuses, VBUS pass-through) ↔ local side (switch, MCU, sensors) | 3× T1 transformer, \~3 W isolated DC-DC, I²C isolator | +$8–15, +1.5–2.5 cm² | \~90 → \~82% on the local 1–3 W |

Downstream power never crosses a Leaf’s barrier. Isolating the whole example system adds \~$130–280 and \~9 W (estimates).

**GND mode jumper**, 3 positions, across each barrier (Leaf: local ↔ bus GND; Hub: island ↔ chassis):

| Position | Across the barrier | Use |
| --- | --- | --- |
| ISO | Nothing | Full isolation |
| SOFT | 1 MΩ ∥ 4.7 nF Y-cap | **Default:** DC-isolated, HF path for noise and ESD |
| BOND | 0 Ω | One ground; easiest scope debugging |

- Pads need ≥ 2–3 mm creepage: 3.96 or 5.08 mm pitch header, or a slot (not 2.54 mm).
- Prototypes: latching shunt. Products: solder jumper or 0 Ω.
- A spare contact to a GPIO reports the mode in telemetry.
- BOND still pays the converter’s loss; for efficiency, populate the non-isolated variant.
- Patient isolation (IEC 60601, 2 MOPP: means of patient protection) is out of scope.

## Fit with SPACE and ATOS

This spec is SPACE’s network physical layer. It follows the PACE team deck (Oct 2026) and extends it in one place: USB-C islands below the PoE backbone.

| Topic | SPACE / ATOS rule | In this spec |
| --- | --- | --- |
| Net port | Deck proposed PoE on every non-drive node | Two port types: PoE (RJ45 / M8) on the backbone, USB-C T1 + PD in islands |
| Middleware | RTPS is settled; no micro-ROS agent or bridge | RTPS on every Hub and Leaf |
| Drives | 12–48 V battery bus, never PoE | ≤ 5 A drives may use the USB-C profile (with brake chopper); larger ones use the heavy profile |
| Load shedding | Layer 2 = USB-PD renegotiation + managed PoE ports | PD contract and eFuse per link port |
| Safety | Hardwired e-stop chain ends at power distribution; 200 ms command watchdog on the Racer | E-stop on top of RTPS with a watchdog/deadman |
| Hardware manifest | Every node publishes one | VDM node ID and capabilities + mikroBUS ID EEPROM feed it |
| I/O node | Fronts Qwiic, CAN, servo and Dynamixel buses | The Leaf |

The spec also answers three of the deck’s open questions: PHY (100BASE-T1 in islands, TX on the backbone), connector (the tiers in Connectors and EMC), and MCU for Hubs and Leaves (ESP32-P4).

## Risks

| Risk | Mitigation |
| --- | --- |
| Phone or laptop in a link port | 5 V, no data; logged in the ISO 14971 risk file |
| Cable loop | RSTP blocks it; port LED shows it |
| Network loss on a control node | Watchdog/deadman timeout → safe state |
| +0.3–0.8 W per Leaf for the switch | Disable unused ports; budget per Hub |
| Single-vendor switch (LAN937x) | Keep the port block generic |

## Decisions and next steps

- [ ] Approve USB-C + 100BASE-T1 islands on an off-the-shelf PoE backbone
- [ ] 20 V for first prototypes; 48 V once EPR parts are chosen
- [ ] USB 2.0 cables only; gigabit devices go to the switch or PC
- [ ] Consumer connectors now; automotive or M8 if vibration testing fails
- [ ] Choose the black-channel protocol
- [ ] Team sign-off: net port = PoE backbone + USB-C islands (extends the PACE deck)
- [ ] Bench test T1 over \~20 retail USB-C cables (BER soak beside a loaded motor lead, flex and vibration with live link)
- [ ] Run the standard-USB-device test matrix and write up the safety case
- [ ] Design the 5 V hardware interlock and watchdog fallback for out ports
- [ ] Check LAN937x 802.1CB/FRER support; else plan software PRP for safety topics
- [ ] Specify dual-homing for critical nodes and the black-channel timeout vs RSTP recovery
- [ ] Define the heavy link profile (connector, current) for drives above 5 A
- [ ] Design the Bus Leaf (CAN, Qwiic/I²C, RS-485)
- [ ] Design the Camera Leaf (UVC host + H.264 + RTP) and measure stream rate
- [ ] Plan the Racer revision with a 100BASE-T1 front end
- [ ] Confirm the isolation default for Leaves

**Open questions:** v1 node count · EPR PD controller · exact LAN937x part for the Leaf · EMC target for the device (IEC 60601-1-2 / ISO 7176-21; CISPR 25 for the link)

**Next steps:**

1. **Bench proof:** EVB-LAN9370 over 0.5 / 2 / 4 m USB-C cables, EMC pre-scan, live-link vibration test.
2. **Port-block reference schematic** and **VDM spec**.
3. **Hub and Leaf prototypes** and the safety message format with an ESP32 reference.

## Glossary

| Term | Meaning |
| --- | --- |
| **100BASE-T1** (802.3bw) | 100 Mb/s Ethernet over one twisted pair, point-to-point |
| **Black channel** (IEC 61784-3) | End-to-end safety layer over an untrusted network |
| **CC** | USB-C pins that detect a partner and carry PD messages |
| **mikroBUS / Qwiic** | Open socket for plug-in sensor boards (Click boards) / I²C sensor connector |
| **PD / EPR / VDM** | USB power negotiation over CC (to 20 V / 100 W) / its 48 V / 240 W extension / custom PD message (node ID, capabilities) |
| **PHY / CMC / eFuse** | Ethernet transceiver / common-mode choke / electronic fuse (current limit + port switch) |
| **PoE** (802.3af/at/bt) | Power over Ethernet: \~13 / 25.5 / 51–71 W at the device |
| **PTP** | Network clock sync; transparent clocks correct for switch delay |
| **RSTP** | Blocks loops in a switched network |
| **STO** | Safe Torque Off: hardwired motor-drive disable |
| **VLAN** | Isolated traffic group with a priority class |
| **RTPS** | DDS wire protocol (pub/sub) used by ROS 2; SPACE nodes run it natively |

## Sources

- [IEEE 802.3da approval (Feb 2026)](https://grouper.ieee.org/groups/802/3/da/index.html)
- [IEEE 802.24 SPE overview (100BASE-T1, 15 m)](https://mentor.ieee.org/802.24/dcn/21/24-21-0020-00-0000-single-pair-ethernet-for-the-wired-world.pdf)
- [Microchip LAN9370 product brief](https://www.mouser.lt/datasheet/2/268/LAN9370_Product_Brief_00002819-3071233.pdf) and [DigiKey pricing](https://www.digikey.com/en/products/detail/microchip-technology/LAN9370T-I-KCX/16915523)
- [onsemi FUSB302B](https://www.digikey.com/en/products/detail/onsemi/FUSB302BMPX/6138869)
- [TI TPS1663 eFuse](https://www.ti.com/product/TPS1663)
- [ESP-IDF Ethernet (ESP32-P4)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/api-reference/network/esp_eth.html)
- [ESP-IDF USB host (ESP32-P4)](https://docs.espressif.com/projects/esp-usb/en/latest/esp32p4/usb_host.html)
- [OMG DDSI-RTPS specification](https://www.omg.org/spec/DDSI-RTPS/)
- [EtherCAT P](https://ethercat.org/en/ethercat-p.html)
- [Belden M8 D-coded cordset (IEC 61076-2-114)](https://belden.com/products/Connectors/Industrial-Connectors/Data-Connectors/RSMGVS-4D-RSMWVS-4D-0467)
- [TE SPE M8 hybrid (IEC 63171-6)](https://www.digikey.com/en/product-highlight/t/te-connectivity-amp/spe-m8-hybrid-board-recept-hybrid-cordset)
