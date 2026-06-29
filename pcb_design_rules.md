# PCB Design Base Rules

Scope: ESP32-class boards through telco backplanes, FPGA fabric, and 100G–400G NICs.
Format intent: machine-parseable reference for a downstream AI project. Definitions are
authoritative for terms used in the tables.

---

## 0. Base Routing Rule

**Route with 45° chamfers or curved (arc) traces. No 90° corners. Organic, flowing geometry is the default.**

- Below ~2 GHz edge rate: this is cosmetic/consistency, not electrical. Apply it anyway for uniformity.
- Above ~2 GHz edge rate: use **arcs**, not just 45° chamfers — arcs hold impedance more constant through the bend than a chamfered corner.
- Compensate any skew at the point where it is created (e.g. immediately at a bend), never downstream.

---

## 1. Definitions

| Term | Definition |
|---|---|
| **Edge rate** | Signal rise/fall time. The true driver of SI behavior, not clock frequency. Faster edge = more reflection, crosstalk, EMI. |
| **Critical length** | Trace length above which a net must be treated as a transmission line: `ℓ ≈ tr / (6 × tpd)`, with `tpd ≈ 150–180 ps/inch` on FR-4. Below it, treat as lumped. |
| **Controlled impedance** | Trace geometry + stackup tuned to a defined characteristic impedance (e.g. 50 Ω single-ended, 100 Ω differential). |
| **Reference plane** | Continuous copper plane (GND or PWR) adjacent to a signal layer carrying its return current. |
| **Return path** | The path return current takes in the reference plane, directly under the trace at high frequency. Must never cross a plane gap. |
| **Differential pair** | Two coupled traces carrying equal/opposite signals. Impedance defined as differential (Zdiff). |
| **Intra-pair skew** | Length/timing mismatch between the P and N legs of one pair. The skew that actually matters. |
| **Inter-pair skew** | Length mismatch between separate pairs/lanes. Mostly irrelevant for modern CDR-equipped SerDes lanes. |
| **Back-drill** | Controlled-depth drilling that removes the unused via barrel ("stub") to kill resonance. Mandatory at high SerDes rates. |
| **Fanout / escape routing** | Getting signals out from under a BGA/fine-pitch package to open routing space. |
| **Dog-bone** | Fanout pattern: SMD pad → short trace → via placed in the gap between balls. |
| **Via-in-pad (VIP)** | Via placed directly in the component pad, filled and plated over. Required for fine-pitch and high-speed. |
| **Microvia / HDI** | Laser-drilled via spanning adjacent layers only. Enables fine-pitch BGA escape. |
| **Pitch** | Center-to-center spacing of BGA balls or package pins. |
| **COM** | Channel Operating Margin — IEEE 802.3 pass/fail metric for high-speed channels. Replaces geometric DRC at 100G+. |

---

## 2. Signal-Class Rules

| Class | Examples | Impedance | Route style | Intra-pair skew | Spacing | Via rule | Reference plane |
|---|---|---|---|---|---|---|---|
| **LS-SE** Low-speed single-ended | GPIO, I2C, SPI, UART, control | none | 45° / curve | n/a | ≥ 3× width | any | continuous GND under |
| **CI-SE** Controlled single-ended | clocks, RGMII, 50 Ω nets | 50 Ω | 45° / curve | n/a | ≥ 3× width (≥ 5× for clocks) | min stub | continuous GND under |
| **DP-LO** Diff low-speed | USB2 (90 Ω), CAN, RS-485 | 90 Ω diff | 45° / curve, coupled | ≤ 5 mil | ≥ 3× width pair-to-pair | symmetric | continuous GND under |
| **DP-HI** Diff high-speed SerDes | 1G–25G, PCIe, 10/25GbE, FPGA GTx | 100 Ω (85 Ω PCIe Gen4+) | arc, tightly coupled | ≤ 2 mil | ≥ 4–5× width pair-to-pair | back-drill ≥ 10 Gbps | continuous, field-solved |
| **DP-UL** Diff ultra PAM4 | 50G/100G/400G lanes (28–56 GBd) | 100 Ω / 85 Ω | arc only, field-solved | ≤ 1 mil | guard-GND, max separation | back-drill mandatory, sim every via | low-Df laminate, VLP copper |
| **DDR** Parallel memory | DDR3/4/5 DQ/DQS/CA | 40 Ω SE / 80 Ω diff | 45° / curve, fly-by | per vendor (tight DQ/DQS) | serpentine bump ≥ 3–4× width | min stub | continuous GND under |

**Notes that override the table:**
- **Match within a pair, not between independent SerDes lanes.** CDR/per-lane deskew makes inter-lane matching an over-constraint for DP-HI / DP-UL.
- DDR tolerances come from the **memory vendor datasheet**, not generic numbers.
- DP-UL is a **channel-simulation regime** (COM / IBIS-AMI), not a geometric-DRC regime. The table values are a starting budget, not compliance.

---

## 3. Fanout Rules

Selection is driven by **pitch** and signal class.

| Pitch | Fanout method | Traces between vias | Layers needed |
|---|---|---|---|
| ≥ 1.0 mm | dog-bone | 1–2 (standard process) | dog-bone on outer, escape on 1–2 inner |
| 0.8 mm | dog-bone | 1 (standard) / 2 (HDI) | 2–4 signal layers typical |
| 0.65 mm | via-in-pad or dog-bone | 1 | HDI recommended |
| ≤ 0.5 mm | **via-in-pad + microvia / HDI** | 0–1 | stacked/staggered microvias |

**Fanout principles:**
1. **Dog-bone** for pitch ≥ 0.8 mm and low-speed nets. Place the via in the diagonal gap between balls; route the breakout at 45°/arc.
2. **Via-in-pad (filled, capped, plated)** for fine pitch (≤ 0.65 mm) **and for all high-speed nets regardless of pitch** — it removes the dog-bone stub and its impedance discontinuity.
3. **Microvia / HDI** when a single escape layer can't clear the ball field — laser microvias span only to the next layer, freeing the breakout to start one layer down.
4. **Quadrant escape:** route outer ball rows on top layers, inner rows on progressively deeper layers. Plan layer count from ball-rows ÷ traces-per-channel.
5. **Keep differential pairs together through the entire escape** — both legs use symmetric via positions and equal-length breakouts. Never split a pair across the fanout.
6. **Ground via stitching** adjacent to high-speed signal via transitions to give return current a low-inductance path through the layer change.
7. **Power/ground balls:** flood into planes with multiple vias each; don't dog-bone individually.
8. **Decoupling on the back side** directly under the BGA power/ground via field, minimizing the via + trace inductance path.

---

## 4. Universal Constraints (apply to every class)

1. Solid continuous reference plane under every signal. No routing across plane gaps.
2. Decouple every power pin; place by **inductance of the path**, not just proximity.
3. Minimize every current-loop area (EMI ∝ loop-area × dI/dt).
4. Stitch grounds at board edges and near every layer transition.
5. Compensate skew at its source; keep pairs coupled through bends and vias.

---

## 5. Manufacturing Tiers

Orthogonal axis to signal class. A tier defines stackup, copper geometry, and via technology.
**Component type — especially BGA pitch — forces the minimum tier; signal class can force higher.**
Geometry values are representative and fab-dependent; treat as defaults, confirm against the chosen fab's capability sheet.

### 5.1 Tier definitions

| Tier | Layers | Stackup / pour structure | Via technology | Min trace/space | Min via (drill / pad) |
|---|---|---|---|---|---|
| **T1** | 2 | GND pour top, PWR pour bottom. Reference is pour, not solid plane. | through only | 6 / 6 mil | 0.30 / 0.60 mm |
| **T2** | 4 | SIG–GND–PWR–SIG. Internal PWR plane, GND plane; solid reference now available. | through only | 5 / 5 mil (4/4 capable) | 0.25 / 0.50 mm |
| **T3** | 6–8 | Multiple GND/PWR plane pairs; every signal layer referenced to an adjacent GND. | through + buried/blind (mechanical) | 3.5 / 3.5 mil | 0.20 / 0.45 mm |
| **T4** | 8–12 HDI | 1+N+1 build: laser microvia outers over a buried core. | stacked/staggered microvia + buried | 2.5 / 2.5 mil | µvia 0.10 mm laser |
| **T5** | 12+ any-layer | Any-layer HDI, multiple microvia builds, back-drilled through-vias. | any-layer µvia + back-drill | < 2 / 2 mil | µvia 0.075 mm |

### 5.2 Component → minimum tier

| Component / feature | Min tier | Reason |
|---|---|---|
| Through-hole, large SMD, connectors | T1 | no reference-plane demand |
| QFN/QFP ≥ 0.5 mm, ESP32 module | T1 | dog-bone-free, pour reference adequate |
| BGA 0.8–1.0 mm | T2 | needs solid plane + dog-bone escape (1 trace between balls) |
| BGA 0.65 mm | T3 | escape needs buried/blind to clear ball field |
| BGA 0.5 mm fine pitch | T4 | requires microvia via-in-pad to escape at all |
| BGA ≤ 0.4 mm | T5 | any-layer HDI is the only manufacturable escape |
| DDR4 / 25G SerDes | T3+ | reference-plane integrity + back-drill |
| 100G PAM4 | T4+ | loss budget + via-stub control |
| 400G (56 GBd) | T5 | any-layer + back-drill + low-Df mandatory |

### 5.3 Tier principles

1. **BGA pitch is the dominant gate.** Below 0.5 mm pitch the package is simply not escapable without microvia via-in-pad — the tier is forced regardless of speed.
2. **Blind/buried may be required for power alone.** In dense BGA fields the power/ground balls need buried via drops into internal planes even when signal escape would otherwise be possible at a lower tier. Power delivery, not signal routing, can set the floor.
3. **Each tier up unlocks tighter geometry** (smaller trace/space, smaller vias) — use it to relieve congestion, but tighter geometry costs yield. Don't jump tiers for neatness; jump when a component or signal class requires it.
4. **Through-via aspect ratio** (~10:1 typical) sets the minimum drill for a given board thickness — thick high-layer boards can't use the smallest through drills, which itself pushes toward blind/buried.
5. **Mixed tiers on one board:** the board is fabricated at the highest tier any component demands. Isolate the expensive technology (HDI region) under the part that needs it where the fab allows.
6. **Signal class can override component tier upward** — a 0.8 mm BGA (T2 by pitch) carrying 100G (T4 by class) is built at T4.

---

## 6. Power and current

Signal rules keep the data clean; **current rules keep the copper from melting.** A trace's
current capacity comes from its copper **cross-section — width × thickness — not width alone.**

**Basis for the numbers below:** IPC-2221, 1 oz copper, external layer, 10 °C rise. These are
deliberately conservative. **IPC-2152** is the modern, more accurate standard and generally
permits more current; use a calculator for final widths.

### 6.1 Width vs. current (starting points)

| Current | Trace width (1 oz, external, 10 °C rise) |
|---|---|
| 0.5 A | ~6 mil |
| 1 A | ~10–12 mil |
| 2 A | ~30 mil |
| 3 A | ~50–55 mil |
| 5 A | ~100 mil |

### 6.2 Modifiers

- **Copper weight.** 1 oz ≈ 1.37 mil thick is the default. **2 oz doubles thickness** and so
  roughly doubles current at the same width.
- **Internal layers carry ~half.** Buried copper sheds heat poorly; derate internal traces to
  roughly half of an external trace for the same geometry.
- **Temperature rise is the budget.** 10 °C is a typical allowance; 20 °C is aggressive and lets
  a trace run narrower.

### 6.3 Principles

1. **Past a few amps, stop using traces.** Use a copper pour or plane for power distribution.
2. **Vias have limits too.** A single small via carries little current (~1–3 A for a 0.3 mm
   plated through-via, plating-dependent). **Parallel multiple vias** on every real power net.
3. **Verify, don't trust the rule of thumb.** Confirm final widths with an IPC-2152 calculator
   and against the fab capability sheet and the board's thermal environment.
