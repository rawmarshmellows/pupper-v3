---
term: Thermal Runaway
created: 2026-01-26
updated: 2026-03-27
---
> **Related:** [[learning/notes/quick-context/thermal-noise-electronics]]

# Thermal Runaway

> **See also:** [[quick-context/transistor-analog-to-digital]] | [[quick-context/thermal-noise-electronics]] | [[micro-context/clock-speed-vs-temperature]]

**Definition:** A destructive feedback loop where heat increases [[quick-context/transistor-analog-to-digital|leakage current]], which generates more heat, which increases leakage further—until the [[learning/notes/quick-context/raspberry-pi-5-components|chip]] throttles, shuts down, or permanently damages itself.

## How It Works

- [[learning/notes/quick-context/silicon-die|Transistor]] [[learning/notes/quick-context/transistor-analog-to-digital|leakage current]] grows exponentially with [[learning/notes/quick-context/dupont-jumper-wires|temperature]] due to increased carrier energy in the [[learning/notes/quick-context/transistor|silicon]].
- More leakage means more [[learning/notes/quick-context/d-flip-flop|power]] dissipated as heat, even when the chip is [[learning/notes/quick-context/pupper-lab7-vision-tracking|idle]].
- The extra heat further raises temperature, creating a [[learning/notes/quick-context/pupper-lab7-vision-tracking|positive feedback]] loop that accelerates until cooling can no longer [[learning/notes/quick-context/existing-account-management-playbook|keep]] up.
- Protection circuits detect the rising temperature and throttle [[learning/notes/micro-context/clock-speed|clock speed]] or shut down the chip before permanent damage occurs.

```
THE THERMAL RUNAWAY FEEDBACK LOOP
════════════════════════════════════════════════════════════════

     ┌──────────────────────────────────────────────┐
     │                                              │
     ▼                                              │
  TEMPERATURE ──► LEAKAGE CURRENT ──► MORE HEAT ───┘
     rises         increases              generated
                   (I ∝ e^(T))            (P = I×V)

  Leakage grows EXPONENTIALLY with temperature!
  At some point, idle power alone exceeds cooling capacity.

  PROTECTION MECHANISMS:
  ├── Thermal throttling: reduce clock speed
  ├── Emergency shutdown: cut power before damage
  └── Thermal design power (TDP): design limit
```

**Key insight:** The "off" transistors that [[quick-context/transistor-analog-to-digital|leak current even when supposedly off]] leak MORE when hot—this is why cooling isn't optional and why chips have thermal limits baked into [[learning/notes/quick-context/firmware|firmware]].
