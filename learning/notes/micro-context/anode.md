---
term: Anode
created: 2026-02-25
updated: 2026-03-27
---


> **Related:** [[learning/notes/quick-context/wire-bonding]] | [[learning/notes/quick-context/voltage-thermodynamics-electrolysis]] | [[learning/notes/quick-context/voltage-current-causality]] | [[learning/notes/quick-context/voltage]] | [[learning/notes/quick-context/uart]]
# Anode

> **See also:** [[quick-context/electrodes]]

**Definition:** The electrode where [[quick-context/anions-and-oxidation|oxidation]] occurs — species lose electrons here, and those electrons flow out through the external circuit. In [[learning/notes/quick-context/electrolysis|electrolysis]] the anode is positive (+); in [[quick-context/galvanic-cells-batteries|batteries]] it's negative (−). The name comes from Greek *anodos* ("way up").

## How It Works

- At the anode, chemical species lose electrons (oxidation) — these electrons flow out through the external circuit to do useful work.
- In [[learning/notes/quick-context/electrolysis|electrolysis]], the external power supply pulls electrons away from the anode, making it positive (+).
- In a battery, the anode material spontaneously oxidizes, pushing electrons out — making it the negative (−) terminal from the external circuit's perspective.

```
  ELECTROLYSIS                    BATTERY
  (energy IN)                     (energy OUT)

  ANODE (+)    CATHODE (-)    ANODE (-)    CATHODE (+)
    │              │            │              │
    │  ┌───────┐   │            │  ┌───────┐   │
    │  │       │   │            │  │       │   │
    ▼  │ e⁻ ──►├───┘            └──┤◄── e⁻ │   ▼
  Ox   │       │  Red          Ox  │       │  Red
       └───────┘                   └───────┘
    electrons OUT              electrons OUT
    from anode                 from anode

  BOTH: oxidation at anode, reduction at cathode
  FLIPPED: which terminal is + vs −
```

**Key insight:** "Anode" doesn't mean "positive electrode" — it means "where oxidation happens." The polarity flips between [[learning/notes/quick-context/electrolysis|electrolysis]] (+) and batteries (−), but oxidation at the anode is always the same.
