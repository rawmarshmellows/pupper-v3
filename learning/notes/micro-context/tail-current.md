---
term: Tail Current
created: 2026-04-02
---
> **Related:** [[learning/notes/micro-context/ac-dc-current]] | [[learning/notes/micro-context/current-mirror]] | [[learning/notes/quick-context/electric-current]] | [[learning/notes/micro-context/input-bias-current]] | [[learning/notes/micro-context/quiescent-supply-current]]

# Tail Current

**Definition:** A fixed-[[learning/notes/quick-context/pupper-bom-control-board|value]] [[learning/notes/quick-context/voltage-current-causality|current source]] connected to the shared [[learning/notes/quick-context/electricity-generation|source]] [[learning/notes/quick-context/ros2-architecture|node]] of a [[learning/notes/quick-context/differential-pair|differential pair]]. It sets the [[learning/notes/quick-context/similarity-transform|total]] [[learning/notes/quick-context/dupont-jumper-wires|current]] budget that the two transistors must split between them, ensuring the pair operates as a current-steering switch rather than two independent amplifiers.

## How It Works

- A current source (typically a [[micro-context/current-mirror|current mirror]]) forces a constant total current $I_{tail}$ through the shared source node — e.g., 100 $\mu$A.
- The differential input [[learning/notes/quick-context/dupont-jumper-wires|voltage]] $V(+) - V(-)$ steers this fixed current left or right: if $V(+)$ is slightly higher, more current flows through the left [[learning/notes/quick-context/silicon-die|transistor]] and less through the right.
- Because $I_{tail}$ is constant, the two drain currents always sum to $I_{tail}$ — one side's gain is the other side's loss.
- This constant-sum constraint is what converts a voltage difference into a differential current signal, which is the core [[learning/notes/quick-context/raspberry-pi-ai-hat|function]] of the [[learning/notes/quick-context/differential-pair|differential pair]].

```
                 Vdd
                  |
            +-----------+
            |   Loads   |
            +-----+-----+
            |           |
          I_L          I_R       I_L + I_R = I_tail (always)
            |           |
  V(+)--| M1         M2 |--V(-)
            \           /
             \         /
              +---+---+
                  |
            shared source
                  |
            +-----+-----+
            |   I_tail   |      Fixed current source
            +-----+-----+
                  |
                 GND
```

**Key insight:** The [[learning/notes/quick-context/differential-pair|tail current source]] is what makes a [[learning/notes/quick-context/differential-pair|differential pair]] reject common-mode signals — if both inputs rise together, neither [[learning/notes/quick-context/transistor|transistor]] can draw more current because the total is clamped, so the [[learning/notes/quick-context/comparator|output]] doesn't change.
