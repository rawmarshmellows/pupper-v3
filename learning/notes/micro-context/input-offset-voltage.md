---
term: Input Offset Voltage (V_OS)
created: 2026-06-07
---
> **Related:** [[learning/notes/quick-context/voltage]] | [[learning/notes/micro-context/offset-voltage-drift]] | [[learning/notes/quick-context/comparator-specification]] | [[learning/notes/micro-context/ads1110-battery-adc]] | [[learning/notes/micro-context/capacitive-voltage-sensing]]

# Input Offset Voltage ($V_{OS}$)

> **See also:** [[learning/notes/quick-context/comparator-specification]] | [[learning/notes/quick-context/differential-pair]] | [[learning/notes/quick-context/comparator]]

**Definition:** A small built-in [[learning/notes/quick-context/voltage|voltage]] error between a [[learning/notes/quick-context/comparator|comparator]]'s (or op-amp's) [[learning/notes/micro-context/schmitt-trigger-hysteresis|two]] inputs, caused by [[learning/notes/quick-context/transistor|transistor]] mismatch in the [[learning/notes/quick-context/differential-pair|differential input pair]]. It shifts the real switching point to $V_{REF} \pm V_{OS}$ instead of exactly $V_{REF}$, so it sets your threshold accuracy.

## How It Works

- The input pair (Q1/Q2) is *drawn* identical, but real silicon etches slightly differently, so the two transistors don't split the [[learning/notes/micro-context/tail-current|tail current]] evenly at exactly $V(+) = V(-)$.
- The few millivolts of input difference needed to re-balance them *is* the offset voltage.
- It's a fixed DC error per part, [[learning/notes/micro-context/can-bus-termination|not]] noise — so it stacks directly onto any reference-divider tolerance to set total threshold accuracy.
- Datasheets list a *Typ* (statistical center at 25°C) and guaranteed *Limit* columns; the **boldface** limit holds over the full temperature range.

```
   ideal threshold        real threshold
        |                  |
        |   V_OS (a few mV)|
        v   |------------->v
  ------*------------------*------>  V(-) input voltage
     V_REF           V_REF + V_OS
                          |
   Output actually flips here, not at V_REF.

   Cause: Q1 and Q2 of the differential pair aren't
   perfectly matched, so they don't balance at V(+)=V(-).
```

**Key insight:** $V_{OS}$ is [[learning/notes/micro-context/jst-connector-families|not]] noise you can average away — it's a fixed error baked into each individual part, so the only honest design number is the guaranteed **boldface** limit (e.g. ≤8 mV over temperature), never the pretty "typical" 3 mV.
