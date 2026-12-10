---
title: MCU Code
---

# Board 3 — Force Sensing Node: Firmware Description

**Team 104**
**Target:** PIC18F57Q43 Curiosity Nano · XC8 v3.10 · MCC Melody
**Source:** `main.c`

---

## Purpose

Read a force-sensitive resistor, digitise it, and report the value to the hub
board over UART. The node makes no decisions — it measures and reports. All
thresholds and display logic live on the hub.

---

## Hardware

### Analog front end

```
5 V ─ FSR402 ─┬─ R2 (1 kΩ) ─ GND
              └─► MCP6004 A  (gain 1.5, R3 10k / R4 20k)
                    └─► Sallen-Key LPF  (36 kΩ, 220 nF / 100 nF)
                          f_c ≈ 29.8 Hz, Q ≈ 0.74
                          └─► MCP6004 B  (unity buffer) ─► RA0
```

The FSR and R2 form a divider off the 5 V rail: more force, lower resistance,
higher voltage. Stage A amplifies ×1.5, the filter band-limits to ~30 Hz as an
anti-aliasing stage, and stage B buffers the ADC input.

### Pins used

| Pin | Function |
|-----|----------|
| RA0 | ADC input (ANA0), from MCP6004 stage B |
| RA2 | STATUS_LED heartbeat output |
| RB2 | UART2 TX → J3 pin 1 → hub `C2_UART_RX` (RA4) |

### Power note

The board supplies the Nano's VTG from its own LM7805, so **VOFF is tied to
GND** on the Nano header to disable the on-board regulator. The barrel jack must
be connected for the PIC to run — USB alone powers only the debugger.

---

## Peripheral configuration

| Peripheral | Setting | Reason |
|-----------|---------|--------|
| Clock | HFINTOSC, 64 MHz | No crystal on the board; all timing derives from this |
| ADC | 12-bit, V<sub>REF</sub> = VDD, F<sub>OSC</sub>/64 | VDD reference makes the reading ratiometric |
| TMR0 | 16-bit, F<sub>OSC</sub>/4, 1:2 prescaler, 5 ms | Produces the 200 Hz sampling tick |
| UART2 | 115200 8N1, STDIO redirected | RB1/RB2 are the pins routed to J3; UART1 cannot reach PORTB (PPS restriction) |

Timer arithmetic: F<sub>OSC</sub>/4 = 16 MHz, prescaled to 8 MHz, so 5 ms needs
40,000 counts — within the 16-bit limit. At 1:1 the maximum period would have
been 4.096 ms.

---

## How the code works

### Interrupt-paced main loop

A hardware timer sets a flag; the main loop does the work.

```c
static volatile bool sample_tick = false;

static void on_sample_timer(void)
{
    sample_tick = true;
}
```

The ISR deliberately does nothing else. Transmitting a line blocks for hundreds
of microseconds, and doing that inside the interrupt would risk the next tick
arriving before the previous one returned.

`volatile` is required: the main loop polls `sample_tick` without modifying it,
so an optimising compiler would otherwise cache it in a register and spin
forever.

### Initialisation

```c
SYSTEM_Initialize();
TMR0_OverflowCallbackRegister(on_sample_timer);
TMR0_Start();

INTCON0bits.GIEH = 1;
INTCON0bits.GIEL = 1;
```

Both interrupt bits are needed. TMR0 is a *peripheral* interrupt, and on PIC18
that requires a second enable alongside the global one — with `IPEN = 0`,
`GIEH` acts as `GIE` and `GIEL` acts as `PEIE`. Setting only `GIEH` leaves the
timer flag setting but the ISR never running.

Interrupts are enabled last, so nothing fires half-initialised.

### Main loop

```c
if (!sample_tick) { continue; }
sample_tick = false;

accumulator += ADC_ChannelSelectAndConvert(ADC_OUT);   // every 5 ms
sample_count++;

if (sample_count < SAMPLES_PER_REPORT) { continue; }   // not yet 20

force = accumulator / SAMPLES_PER_REPORT;
accumulator = 0u;  sample_count = 0u;

printf("F:%u\n", (unsigned)force);                     // every 100 ms

if (++frame_count >= 5u) { frame_count = 0; STATUS_LED_Toggle(); }
```

An early-exit ladder: sample every tick, average every twentieth, report, and
toggle the heartbeat every fifth report.

---

## Timing

| Stage | Rate |
|-------|------|
| Timer interrupt / ADC conversion | 200 Hz |
| UART line transmitted | 10 Hz |
| STATUS_LED toggle | 1 Hz |

**200 Hz sampling** — the filter rolls off at ~30 Hz, so Nyquist needs >60 Hz.
200 Hz gives margin and allows averaging.

**10 Hz reporting** — averaging 20 samples cuts random noise by √20 at no CPU
cost. More importantly, the hub does blocking LCD writes of several milliseconds
with only a 2-byte UART FIFO; a faster stream would overrun it and drop lines.

**Overflow safety** — the accumulator is `uint32_t` because 20 × 4095 = 81,900,
which exceeds the 65,535 limit of a 16-bit integer.

---

## Why VDD as the ADC reference

The divider, the op-amp supply and the ADC reference all come from the same 5 V
rail. Since

```
count = 4095 × (V_signal / V_REF)
```

and both terms scale together, regulator drift cancels out. Using the internal
Fixed Voltage Reference instead would make readings sensitive to supply
variation.

Resolution is 5 V ÷ 4095 = **1.22 mV per count**, finer than the FSR's own
repeatability.

---

## Wire protocol

The node sends one line type:

```
F:<0..4095>\n
```

The hub's parser rejects anything whose second character is not a colon:

```c
if(line[0] == '\0' || line[1] != ':') return;
```

so the format is a single-character key, colon, decimal value, newline. The hub
identifies the sender by which UART the bytes arrive on, so no board ID is
transmitted — this node must land on the hub's UART3 (`C2_UART_RX`, RA4).

Each character is sent as 10 bits (start + 8 data + stop). A full line is 7
bytes = 70 bits ≈ 608 µs at 115200 baud, so the link is active about 0.6% of the
time.

The hub converts the digits back to an integer and compares against its own
threshold. No analog processing happens on the hub side.

---

## Limitation: saturation above ~3000 counts

The ×1.5 gain drives the op-amp into the 5 V rail once the FSR falls below
roughly 1.5 kΩ.

| FSR resistance | After ×1.5 | ADC count |
|---------------|------------|-----------|
| > 1 MΩ (at rest) | ~0.008 V | 0–10 |
| 30 kΩ | 0.242 V | ~198 |
| 10 kΩ | 0.682 V | ~559 |
| 3 kΩ | 1.88 V | ~1538 |
| 1 kΩ | 3.75 V | ~3072 |
| 500 Ω | 5.00 V | **clipped ≈ 4091** |

Counts near 4091 mean "at least this much force," not a measurement. Usable
linear range is approximately 0–3000 counts.

Shorting R3 and removing R4 would make stage A a unity buffer and recover the
full range.

# MCU Code

Final MPLAB project files available here:

[Download Final MPLAB Project Files](304-final.zip)
