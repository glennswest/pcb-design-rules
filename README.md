# PCB Design Base Rules

A portable, defensible PCB design ruleset and the presentation that teaches it — covering the
full range from ESP32-class boards through telco backplanes, FPGA fabric, and 100G–400G NICs.

The ruleset is written to be **machine-consumable**: the YAML/JSON are intended as a reference
that downstream tooling (including AI design assistants) can parse directly, while the Markdown
and the slide deck are the human-facing views of the same content.

---

## The core model

Two **independent axes**, resolved together:

1. **Signal class (electrical).** Driven by **edge rate, not clock frequency.** Impedance, skew,
   spacing, and via discipline scale with how fast the edge is.
2. **Manufacturing tier (fab).** Stackup, copper geometry, and via technology. Component type —
   especially **BGA pitch** — forces a minimum tier; signal class can force it higher.

```
required_tier = max_by_ordinal(component_min_tier, signal_class_min_tier)
```

Plus two things that override the simple max:

- **Power can set the floor.** Dense BGA power/ground fields may need buried via drops into planes,
  raising the tier even when signal escape would be fine lower.
- **Current sizes the copper.** Capacity comes from copper cross-section (width × thickness). Size
  power traces to current — or use planes — so nothing melts. (See §6 of the ruleset.)

Base routing rule throughout: **45° chamfers or arcs, never 90° corners** (arcs above ~2 GHz edge
rate to hold impedance through bends).

---

## Files

| File | What it is |
|---|---|
| `pcb_design_rules.md` | Human-readable ruleset. Definitions, signal classes, fanout, manufacturing tiers, power/current. Authoritative for the terms used everywhere else. |
| `pcb_design_rules.yaml` | Machine-consumable source of truth. Keyed signal classes, tiers, component→tier map, resolution rule, power/current. |
| `pcb_design_rules.json` | Generated **from** the YAML (identical content) for tools that prefer JSON. |
| `pcb-design-rules.pptx` | 21-slide deck (Red Hat dark theme) presenting the ruleset, with labeled diagrams for newcomers. |

`.md`, `.yaml`, and `.json` are three views of one ruleset. The YAML is the source; the JSON is
regenerated from it. If you edit the rules, edit the YAML and regenerate:

```bash
python3 -c "import yaml,json; json.dump(yaml.safe_load(open('pcb_design_rules.yaml')), open('pcb_design_rules.json','w'), indent=2, ensure_ascii=False)"
```

---

## The deck

21 slides, structured as concept → illustration:

- Framing (two axes) · base routing rule · the right-angle myth · five universal constraints
- Signal classes · differential pairs · 100G/400G as a channel-simulation regime
- Fanout by pitch · fanout principles · manufacturing tiers T1–T5 · component→tier
- **Power & current** (trace sizing / ampacity) · the resolution rule · summary

Each major concept is followed by a **two-column illustration slide** — bullets on the left,
a labeled diagram on the right — written for someone who has never seen the terms (BGA, dog-bone,
via-in-pad, back-drill, stackup, pitch, differential skew). Diagrams are original and labeled, not
stock photos.

---

## Caveats

- Geometry values (trace/space, via drills, widths) are **representative defaults.** Confirm against
  the chosen fab's capability sheet.
- Power/current widths are conservative **IPC-2221** rules of thumb. **IPC-2152** is the modern,
  more accurate standard — use a calculator for final widths.
- 100G/400G PAM4 passes or fails on **COM / eye / BER after equalization** (IEEE 802.3), not on
  geometric DRC. Treat those nets as a channel-simulation problem.

---

*Version 1.1 — Glenn West, gwest@redhat.com*
