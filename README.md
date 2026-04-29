<pre> 
      |\_/|
      (o.o)   > system watching...
      > ^ <
</pre>

# ⚙️ a system, still becoming

> *some build things to show they work.*
> *i build things to see what breaks — and why.*

---

## ▸ core

there's no clean starting point.
just a system taking shape —
part curiosity, part frustration, part need to understand what's underneath.

this isn't a portfolio.
it's a place to **trace understanding as it forms** —
before it becomes neat, before it becomes certain.

**primary domain:** Linux systems and low-level C/C++ —
memory access patterns, execution behavior, performance bottlenecks at the register level.

**parallel threads:**
- RF engineering — SDR, 2.4GHz ISM band, signal pipeline design, antenna fundamentals
- CubeSat firmware — bare-metal ADCS, attitude estimation, IMU data pipelines
- GPU behavior — memory coalescing, occupancy, execution model
- Research translation — taking papers and ideas, building minimal implementations, measuring what actually holds

**hardware in the lab:**
Blue Pill (STM32F103) · STM32 Nucleo · ESP32 · Lambda 6D IMU · breadboard + components

---

## ▸ signals

it usually begins the same way:

everything looks correct. everything runs.
but something feels… off.

I2C reads arrive — but the timing doesn't match the datasheet.
the Kalman filter converges — but not to the expected attitude.
cache behavior changes — not because the algorithm changed, but because the access pattern did.
the SDR receives — but the signal shape says something the theory didn't predict.

and the question returns:

> *what is it actually doing when no one is looking?*

---

## ▸ experiments

so instead of trusting it — it gets tested.

not projects. **probes.**

each one starts small:
- isolate a behavior
- reduce it to something minimal
- force it to respond

then:
- measure what actually happens
- compare what was expected
- break assumptions

sometimes the answer is useful.
sometimes it's just:

> *that should've worked — it didn't.*

both are kept.

---

### active
  - [-] memory access patterns — cache behavior, sequential vs stride     Linux/C
  - [+] bare-metal ARM kernel — scheduler, context switch, hard fault     STM32/C
  - [+] I2C driver → Lambda 6D IMU — raw registers, no library           embedded/C
  - [+] BLE advertisement loop — ESP32, raw broadcast, no pairing         RF/embedded

### queued
  - [ ] UART bootloader — PC sends binary, MCU writes flash, jumps
  - [ ] Kalman filter — attitude estimation from raw IMU data
  - [ ] RSA from scratch + timing side-channel on own implementation
  - [ ] RISC-V core in Verilog — synthesize and run on iCEstick FPGA
  - [ ] Hydrogen line telescope — RTL-SDR + LNA PCB + signal pipeline

 ~ measuring ;  - building ;  + scoping ;  [ ] queued 

---

## ▸ research → build

some questions come from papers, not hardware.

the workflow is the same:
read → extract the core claim → build the minimal version → measure whether it holds → push until it breaks.

current translations in scope:
- attitude determination algorithms — from aerospace literature to firmware on constrained MCUs
- cache hierarchy models — from architecture papers to measurable behavior in C
- signal propagation at 2.4GHz — from RF theory to antenna experiments with real hardware

not everything survives contact with reality.
that's the point.

---

## ▸ logs

not explanations — fragments:
- things misunderstood
- things corrected later
- ideas that almost made sense

they don't try to teach.
they try to **capture thinking before it stabilizes**.

*(long-form notes and raw explorations will surface here)*

---

## ▸ drift

not everything stays contained. some questions wander:

- into how GPS/GNSS receivers lock onto signals at the front-end level
- into what FPGAs actually do differently from MCUs when timing is everything
- into the 1420MHz hydrogen line and whether a homemade LNA can hear the galaxy
- into what the Lorenz attractor looks like in analog, not simulation

most stay small. some don't.

---

## ▸ direction

there's no fixed destination.
but there is a pull:

toward systems that are not just used — but understood.
toward moving across layers without guessing.
toward building things that hold because their behavior is known.

**long arc:** CubeSat firmware design, satellite ADCS, RF front-end hardware,
hardware-software integration at the edge of what embedded systems can do.

**immediate:** understand what the machine is actually doing, one register at a time.

---

## ▸ loop

```
observe → build → measure → doubt → repeat
```

---

## ▸ entry points

- → experiments *(systems under pressure)*
- → logs *(thinking in motion)*
- → drift *(side explorations)*

or just follow whatever catches your attention.
