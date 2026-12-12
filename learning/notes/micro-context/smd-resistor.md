---
term: SMD Resistor
created: 2026-01-27
updated: 2026-03-27
---


> **Related:** [[learning/notes/quick-context/resistor]] | [[learning/notes/quick-context/wire-bonding]] | [[learning/notes/quick-context/voltage-thermodynamics-electrolysis]] | [[learning/notes/quick-context/voltage-current-causality]] | [[learning/notes/quick-context/voltage]]
# SMD Resistor

> **See also:** [[quick-context/pcb-printed-circuit-board]] | [[quick-context/electric-current]] | [[learning/notes/small-context/pull-up-pull-down-resistors]]

**Definition:** Surface-mount resistors are tiny rectangular components that limit current flow. The "0402" size (1.0mm × 0.5mm) used in your [[learning/notes/quick-context/pupper-v3-labs|Pupper]] [[learning/notes/quick-context/pcb-assembly-files-bom-cpl|BOM]] is about the size of a grain of sand. Values like "10kΩ" set voltage dividers, pull-ups, current limits, and feedback networks throughout the circuit.

## How It Works

- A thin film or thick film of resistive material is deposited on a ceramic [[learning/notes/quick-context/substrate-ic-packaging|substrate]], with metal terminations on each end for [[learning/notes/quick-context/soldering|soldering]].
- Current flowing through the resistive film converts electrical energy to heat according to $P = I^2R$.
- The resistance value is set during manufacturing by the film's composition, thickness, and laser-trimmed geometry.

```
SMD RESISTOR SIZES (to scale):

  0402     0603      0805      1206
  ┌─┐      ┌──┐      ┌───┐     ┌────┐
  └─┘      └──┘      └───┘     └────┘
  1.0mm    1.6mm     2.0mm     3.2mm
  (grain   (sesame   (rice     (easily
  of sand)  seed)    grain)    hand-solderable)

  COMMON USES IN YOUR BOM:
  ┌────────────┬─────────┬─────────────────────────┐
  │ Value      │ Qty     │ Typical use             │
  ├────────────┼─────────┼─────────────────────────┤
  │ 120Ω       │ 4       │ CAN bus termination     │
  │ 10kΩ       │ 3       │ Pull-up/pull-down       │
  │ 2.2kΩ      │ 4       │ I2C pull-ups            │
  │ 60.4kΩ etc │ various │ Voltage dividers/       │
  │            │         │ feedback networks       │
  └────────────┴─────────┴─────────────────────────┘
```

**Key insight:** The odd resistor values (60.4kΩ, 11.5kΩ, 174kΩ) in your [[learning/notes/quick-context/pcb-assembly-files-bom-cpl|BOM]] are feedback resistors for the [[learning/notes/micro-context/buck-converter|buck converter]]—they set the exact output voltage through a voltage divider ratio.
