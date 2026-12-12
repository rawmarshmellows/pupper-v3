---
term: SPIneV1.elf
created: 2026-03-26
updated: 2026-03-27
---


> **Related:** [[learning/notes/quick-context/wire-bonding]] | [[learning/notes/quick-context/voltage-thermodynamics-electrolysis]] | [[learning/notes/quick-context/voltage-current-causality]] | [[learning/notes/quick-context/voltage]] | [[learning/notes/quick-context/uart]]
# SPIneV1.elf

**Definition:** The compiled firmware binary for the [[learning/notes/quick-context/pupper-v3-labs|Pupper]] v3's motor control [[micro-context/stm32-microcontroller|STM32F446]] (U5). It receives joint angle targets from the main MCU (U1) over [[micro-context/spi|SPI]], translates them into [[micro-context/can-bus-transceiver|CAN bus]] messages, and sends position commands to all 12 servo motors at 1 kHz. The name "[[learning/notes/micro-context/spi|SPI]]ne" likely reflects [[learning/notes/micro-context/spi|SPI]] + CAN interface (the "spine" connecting brain to legs).

## How It Works

- At boot, U5's Cortex-M4 core begins executing [[learning/notes/micro-context/spi|SPI]]neV1 code from flash, initializing [[learning/notes/micro-context/spi|SPI]] (slave to U1) and four [[learning/notes/quick-context/can-bus|CAN bus]] interfaces.
- U1 sends 12 joint angle targets over [[learning/notes/micro-context/spi|SPI]] at 1 kHz; [[learning/notes/micro-context/spi|SPI]]neV1 unpacks them into individual motor commands.
- Each motor command is formatted as a CAN frame and dispatched to the correct bus (one bus per leg, 3 motors each).
- The servo motors receive their CAN position commands and close their own internal [[learning/notes/quick-context/pupper-lab1-pid-control|PID]] loops to reach the target angles.

```
SPIneV1 FIRMWARE — WHAT IT DOES ON U5:

  U1 (Main MCU)         U5 (Motor MCU)         Servos
  ┌──────────┐   SPI    ┌──────────────┐  CAN   ┌─────┐
  │ IMU read │─────────►│  SPIneV1.elf │──Bus1─►│ x3  │
  │ Control  │  joint   │              │──Bus2─►│ x3  │
  │ calc     │  targets │ SPI → CAN    │──Bus3─►│ x3  │
  └──────────┘          │ translation  │──Bus4─►│ x3  │
                        └──────────────┘        └─────┘
                                              12 motors
```

**Key insight:** The `.elf` format contains both machine code and debug symbols — it gets [[quick-context/firmware|flashed]] onto U5's 512KB flash via [[micro-context/swd-serial-wire-debug|SWD]], but unlike a stripped `.bin`, you can also use it for step-through debugging in [[learning/notes/micro-context/stm32-microcontroller|STM32]]CubeIDE.
