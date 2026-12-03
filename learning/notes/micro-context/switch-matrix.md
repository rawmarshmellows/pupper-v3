---
term: Switch Matrix
created: 2026-04-07
---
> **Related:** [[learning/notes/quick-context/covariance-matrix]] | [[learning/notes/micro-context/homogeneous-transformation-matrix]]

# Switch Matrix

**Definition:** A grid of electrical switches wired at the intersections of row and column lines, allowing a [[learning/notes/micro-context/stm32-microcontroller|microcontroller]] to monitor $N \times M$ switches using only $N + M$ [[learning/notes/quick-context/raspberry-pi-5-components|GPIO]] pins instead of one [[learning/notes/micro-context/stm32-microcontroller|pin]] per switch.

## How It Works

- Each switch sits at a unique (row, col) intersection — pressing it electrically connects that row wire to that column wire.
- A [[learning/notes/micro-context/scan-loop|scan loop]] drives one row LOW at a time and reads all columns; a LOW column means that intersection's switch is closed.
- Without protection, pressing 3+ keys in an L-shape creates a "sneak path" that makes a fourth key appear pressed (**ghosting**) — adding a [[learning/notes/quick-context/diode|diode]] in series with each switch blocks reverse [[learning/notes/quick-context/dupont-jumper-wires|current]] and eliminates this.

```
        Col 0    Col 1    Col 2
          │        │        │
Row 0 ────┤────────┤────────┤
          ╳        ╳        ╳    ← switch at each
Row 1 ────┤────────┤────────┤      intersection
          ╳        ╳        ╳
Row 2 ────┤────────┤────────┤
          ╳        ╳        ╳

  3 rows + 3 cols = 6 pins → 9 switches
  (vs. 9 pins if wired individually)
```

**Key insight:** The matrix trick works because each switch is uniquely addressed by activating its row and reading its column — the same multiplexing principle used in [[learning/notes/micro-context/sram|SRAM]] and DRAM arrays, where wordlines and bitlines [[learning/notes/quick-context/ram-addressing-decoder|address]] individual [[learning/notes/quick-context/firmware|memory]] cells.
