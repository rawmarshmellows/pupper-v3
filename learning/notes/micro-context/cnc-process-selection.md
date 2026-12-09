---
term: CNC Process Selection
created: 2026-01-27
updated: 2026-03-27
---> **Related:** [[learning/notes/micro-context/cnc-milling]] | [[learning/notes/micro-context/cnc-turning]] | [[learning/notes/quick-context/cnc-machining]]


# CNC Process Selection

> **See also:** [[quick-context/cnc-machining]] ([[learning/notes/quick-context/singular-value-decomposition|full]] treatment) | [[micro-context/cnc-milling]] | [[micro-context/cnc-turning]] | [[micro-context/edm-machining]]

**[[learning/notes/quick-context/capacitance|Definition]]:** [[learning/notes/quick-context/anions-and-oxidation|A]] decision framework for [[learning/notes/quick-context/bare-minimal-data-storage-circuit|when]] to use CNC machining over other methods, [[learning/notes/micro-context/push-pull-vs-open-drain|and]] which CNC process to choose. CNC excels at tight tolerances, metal parts, and low[[learning/notes/quick-context/3d-printing-filament-types|-]]to-medium volumes where tooling costs for casting/molding aren't justified.

## How It Works

- Evaluate part geometry: cylindrical parts favor turning, prismatic/complex shapes favor milling, hardened metals with sharp internal corners favor EDM.
- Consider volume: CNC is [[learning/notes/quick-context/bond-pad|cost]]-effective for 1–1000 parts; injection molding or casting wins at 10,000+.
- Check tolerance requirements: CNC achieves ±[[learning/notes/quick-context/meddpicc-qualification-framework|0]].001" routinely, which 3D printing and casting generally cannot match.

```
1. SHOULD YOU USE CNC AT ALL?

  Need tight tolerances (±0.001")?     ──► YES → CNC
  Metal part with full strength?       ──► YES → CNC
  Low volume (1-1000 parts)?           ──► YES → CNC
  Complex internals, no tool access?   ──► NO  → 3D print or casting
  High volume (10,000+)?               ──► NO  → Injection molding/casting

2. WHICH CNC PROCESS?

  Cylindrical?        Prismatic/complex?      Hard metal, sharp corners?
       │                     │                         │
       ▼                     ▼                         ▼
   TURNING              MILLING                      EDM
```

**Key insight:** CNC is the default for precision metal parts in low volumes—[[learning/notes/quick-context/comparator-specification|only]] consider alternatives when you need [[learning/notes/quick-context/cnc-machining|internal cavities]] (3D print), high volumes (molding), or [[learning/notes/quick-context/embedded-communication-protocols|can]] sacrifice precision (casting).
