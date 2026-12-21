<p align="center">
  <a href="https://www.lioncircuits.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/images/sponsors/lion-circuits-white.png">
      <img src="docs/images/sponsors/lion-circuits-color.png" alt="Lion Circuits" width="260">
    </picture>
  </a>
  <br>
  <sub>PCBs sponsored by <a href="https://www.lioncircuits.com/">Lion Circuits</a></sub>
</p>

# Maker Poocha Badge 2026 (മേക്കർ പൂച്ച)

A 40 × 40 mm cat-shaped PCB badge for the TinkerSpace **Space Carnival** [badge contest](https://space-carnival-psi.vercel.app/badge/). The cat's eyes are two green LEDs that blink on their own, driven by a classic two-transistor circuit. There's no microcontroller and no code: just resistors, capacitors and a CR2032 coin cell.

A solder jumper on the back picks how the eyes blink: **ALT** (the eyes take turns, like a wink) or **SYNC** (both blink together).

<p align="center">
  <img src="docs/images/render-front.png" alt="Maker Poocha badge, front" width="48%">
  <img src="docs/images/render-back.png" alt="Maker Poocha badge, back" width="48%">
</p>

**Building one?** Follow the illustrated [assembly guide](https://tinkerhub.github.io/maker-poocha-badge-2026/).

## Repository layout

```
maker-poocha-badge-2026/
├── README.md                     this file
├── hardware/
│   ├── gerber/
│   │   └── maker-poocha-badge-2026-gerber.zip   fab-ready Gerbers and drill files
│   └── case/
│       ├── maker-poocha-body.stl                sitting cat body (desk stand)
│       └── maker-poocha-back-cover.stl          back cover with keychain hole
└── docs/
    ├── index.html                illustrated assembly guide (GitHub Pages)
    ├── maker-poocha-assembly-guide.pdf   printable A4 version
    └── images/                   renders, schematic, timing and case pictures
```

## Documents

| What | File |
|---|---|
| Assembly guide | [tinkerhub.github.io/maker-poocha-badge-2026](https://tinkerhub.github.io/maker-poocha-badge-2026/) (source: [`docs/index.html`](docs/index.html)) |
| Assembly guide, printable | [PDF, A4](docs/maker-poocha-assembly-guide.pdf) |
| Gerber files (fab-ready zip) | [`hardware/gerber/maker-poocha-badge-2026-gerber.zip`](hardware/gerber/maker-poocha-badge-2026-gerber.zip) |
| 3D-printable cat body (stand) | [`hardware/case/maker-poocha-body.stl`](hardware/case/maker-poocha-body.stl) |
| 3D-printable back cover (keychain) | [`hardware/case/maker-poocha-back-cover.stl`](hardware/case/maker-poocha-back-cover.stl) |
| Schematic | [`docs/images/schematic.png`](docs/images/schematic.png) |
| Breadboard schematic (physical pin order) | [PNG](docs/images/schematic-breadboard.png), [SVG](docs/images/schematic-breadboard.svg) |
| Live circuit simulation (ALT mode) | [Open in Falstad](https://www.falstad.com/circuit/circuitjs.html?cct=%24%201%200.0001%203.6%2050%205%2050%205e-11%0AR%2048%2048%2048%2016%200%200%2040%203%200%200%200.5%0Aw%2048%2048%20128%2048%200%0Aw%20128%2048%20432%2048%200%0Aw%20432%2048%20480%2048%200%0Aw%20480%2048%20512%2048%200%0A162%20128%2048%20128%20112%202%20default-led%201%200%200%200.001%0Ar%20128%20112%20128%20192%200%201000%0Aw%20128%20192%20128%20208%200%0At%2096%20224%20128%20224%200%201%200%200%20400%20default%0Ag%20128%20240%20128%20272%200%200%0A162%20432%2048%20432%20112%202%20default-led%201%200%200%200.001%0Ar%20432%20112%20432%20144%200%201000%0As%20432%20144%20432%20192%200%200%20false%0As%20432%20144%20352%20144%200%201%20false%0Aw%20352%20144%20352%20112%200%0Aw%20352%20112%20176%20112%200%0Aw%20176%20112%20176%20192%200%0Aw%20432%20192%20432%20208%200%0Ar%20480%2048%20480%20160%200%2022000%0Aw%20480%20160%20480%20192%200%0Aw%20480%20192%20432%20192%200%0At%20464%20224%20432%20224%200%201%200%200%20400%20default%0Ag%20432%20240%20432%20272%200%200%0Ar%2048%2048%2048%20160%200%20100000%0Aw%2048%20160%2048%20224%200%0Aw%2048%20224%2096%20224%200%0Ar%20512%2048%20512%20160%200%20100000%0Aw%20512%20160%20512%20224%200%0Aw%20512%20224%20464%20224%200%0Aw%20128%20192%20176%20192%200%0A209%20176%20192%20256%20192%200%200.00001%200.3%200.3%201%0Aw%20256%20192%20256%20288%200%0Aw%20256%20288%20512%20288%200%0Aw%20512%20288%20512%20224%200%0A209%20384%20192%20304%20192%200%200.00001%200%200%201%0Aw%20384%20192%20432%20192%200%0Aw%20304%20192%20304%20304%200%0Aw%20304%20304%2048%20304%200%0Aw%2048%20304%2048%20224%200%0Ax%20440%20174%20470%20174%204%2013%20ALT%0Ax%20362%20136%20400%20136%204%2013%20SYNC%0Ax%20200%20368%20260%20368%204%2013%20SJ1%3A%5Csclose%5CsONE%5Cspad%5Cs%28ALT%5Csor%5CsSYNC%29%2C%5Csnever%5Csboth%0A) |
| Live circuit simulation (SYNC mode) | [Open in Falstad](https://www.falstad.com/circuit/circuitjs.html?cct=%24%201%200.0001%203.6%2050%205%2050%205e-11%0AR%2048%2048%2048%2016%200%200%2040%203%200%200%200.5%0Aw%2048%2048%20128%2048%200%0Aw%20128%2048%20432%2048%200%0Aw%20432%2048%20480%2048%200%0Aw%20480%2048%20512%2048%200%0A162%20128%2048%20128%20112%202%20default-led%201%200%200%200.001%0Ar%20128%20112%20128%20192%200%201000%0Aw%20128%20192%20128%20208%200%0At%2096%20224%20128%20224%200%201%200%200%20400%20default%0Ag%20128%20240%20128%20272%200%200%0A162%20432%2048%20432%20112%202%20default-led%201%200%200%200.001%0Ar%20432%20112%20432%20144%200%201000%0As%20432%20144%20432%20192%200%201%20false%0As%20432%20144%20352%20144%200%200%20false%0Aw%20352%20144%20352%20112%200%0Aw%20352%20112%20176%20112%200%0Aw%20176%20112%20176%20192%200%0Aw%20432%20192%20432%20208%200%0Ar%20480%2048%20480%20160%200%2022000%0Aw%20480%20160%20480%20192%200%0Aw%20480%20192%20432%20192%200%0At%20464%20224%20432%20224%200%201%200%200%20400%20default%0Ag%20432%20240%20432%20272%200%200%0Ar%2048%2048%2048%20160%200%20100000%0Aw%2048%20160%2048%20224%200%0Aw%2048%20224%2096%20224%200%0Ar%20512%2048%20512%20160%200%20100000%0Aw%20512%20160%20512%20224%200%0Aw%20512%20224%20464%20224%200%0Aw%20128%20192%20176%20192%200%0A209%20176%20192%20256%20192%200%200.00001%200.3%200.3%201%0Aw%20256%20192%20256%20288%200%0Aw%20256%20288%20512%20288%200%0Aw%20512%20288%20512%20224%200%0A209%20384%20192%20304%20192%200%200.00001%200%200%201%0Aw%20384%20192%20432%20192%200%0Aw%20304%20192%20304%20304%200%0Aw%20304%20304%2048%20304%200%0Aw%2048%20304%2048%20224%200%0Ax%20440%20174%20470%20174%204%2013%20ALT%0Ax%20362%20136%20400%20136%204%2013%20SYNC%0Ax%20200%20368%20260%20368%204%2013%20SJ1%3A%5Csclose%5CsONE%5Cspad%5Cs%28ALT%5Csor%5CsSYNC%29%2C%5Csnever%5Csboth%0A) |
| Renders and diagrams | [`docs/images/`](docs/images/) |

## The Space Carnival badge contest

This PCB was designed for the [**Badge Design Competition**](https://space-carnival-psi.vercel.app/badge/) run by TinkerSpace Kochi for the next Space Carnival. The contest asks makers to design the event's official PCB badge. The winning design is made for every attendee, who solders their own.

The brief, in short:

- **Budget:** under ₹60 in parts per badge, battery included. The PCB is sponsored by [Lion Circuits](https://www.lioncircuits.com/) and isn't counted.
- **Size:** fits inside 40 × 40 mm, in any shape.
- **Power:** a 3 V coin cell or USB.
- **Assembly:** a real soldering experience for attendees; through-hole is recommended.
- **Theme:** local maker culture: Kerala, Kochi, its communities, language and stories.
- **Manufacturing:** made by Lion Circuits, within their capabilities.
- **Submission:** a public GitHub repo with the schematic, Gerbers, a BOM priced at 300 units with source links, a render or photo, and a README.
- **Judging:** creativity 25 %, usability 25 %, design 20 %, theme 15 %, soldering experience 15 %.

Maker Poocha answers the theme with a Kerala cat and a Malayalam name (പൂച്ച, *poocha*, means cat). It answers the soldering brief with 13 through-hole parts and no microcontroller.

## Contest rules this badge meets

| Rule | Maker Cat |
|---|---|
| Board size 40 × 40 mm | Cat outline fits exactly in 40.0 × 40.0 mm |
| CR2032 coin cell | BS-2-1 through-hole holder on the back |
| All through-hole parts, no microcontroller | 13 THT parts; the blinking is analog |
| Slide switch | SW1, SS-12D00, top-centre on the back |
| Plated keychain hole | 3.2 mm plated hole in the left ear (4.6 mm ring), drawn as the knot of a silkscreen bow |
| Parts budget under ₹60 | About ₹27 in parts (see [BOM](#bill-of-materials)) |
| TinkerSpace and Lion Circuits logos | Both on the front paws |

## Schematics

### Circuit schematic

<p align="center"><img src="docs/images/schematic.png" alt="Maker Poocha circuit schematic" width="100%"></p>

### Breadboard schematic

This is the same circuit for testing on a breadboard. Each part is drawn as the real component, with its legs in physical order.

<p align="center"><img src="docs/images/schematic-breadboard.png" alt="Breadboard schematic with parts drawn in physical pin order" width="100%"></p>

- **BC547:** with the flat face toward you and the legs down, the legs are C, B, E from left to right.
- **LEDs and capacitors:** the long leg is +. C1 and C2 face opposite ways.
- **SJ1:** use one jumper wire from LED2's short leg, to Q2's collector for ALT or Q1's collector for SYNC. Never connect both.
- **SW1:** optional on a breadboard. Without it, connect battery + straight to the + rail.

## How it works

The eyes are driven by an **astable multivibrator**: two BC547 transistors that keep switching each other on and off. Each transistor's collector is coupled to the other transistor's base through a 10 µF capacitor.

1. Say Q1 is on. Its collector drops to almost 0 V, so LED1 (in series with 1 kΩ) lights.
2. That sudden drop is passed through C1 to Q2's base and pushes it below 0 V, so Q2 turns off.
3. C1 now charges slowly through the 100 kΩ resistor R2. When Q2's base climbs back to about 0.6 V, Q2 turns on.
4. Q2's collector drops, and C2 passes that drop to Q1's base, turning Q1 off. Now the same thing happens on the other side through R1.

As a rule of thumb, each side stays on for about **t ≈ 0.693 × R × C = 0.693 × 100 kΩ × 10 µF ≈ 0.69 s**, so one full blink cycle takes about 1.4 s. Bigger capacitors or base resistors give a slower blink.

In the real circuit the two halves aren't equal. While a transistor is off, its collector doesn't rise all the way to 3 V, so its capacitor passes on a smaller drop. Our simulation gives about 0.4 s for LED1 and 0.7 s for LED2, or about 1.1 s per cycle.

<p align="center"><img src="docs/images/how-blink-works.gif" alt="Animation of ALT mode: Q1 and Q2 switch each other on and off as C1 and C2 refill, so the LEDs take turns" width="100%"></p>

Green is LED current. Orange is the capacitor's charging current, which is far smaller. Steady DC can't pass through a capacitor: charge builds up on one plate and pushes an equal amount off the other, so current flows on both sides while nothing crosses the gap.

### ALT and SYNC (solder jumper SJ1)

LED1 always hangs off Q1's collector. LED2's cathode goes to the middle pad of SJ1, and you bridge it to one side:

- **ALT**: LED2 goes to Q2's collector. The eyes take turns.
- **SYNC**: LED2 goes to Q1's collector. Both eyes light while Q1 is on.

In SYNC mode, LED2 no longer loads Q2. R5 (22 kΩ) keeps Q2's collector pulled up so the oscillator keeps running in both modes.

<p align="center"><img src="docs/images/how-sync-works.gif" alt="Animation of SYNC mode: both LEDs hang off Q1's collector, so they light and go dark together" width="100%"></p>

> ⚠️ Bridge **one** side of SJ1 only. If you bridge both, Q1 and Q2's collectors are tied together and the circuit stops oscillating.

### Choosing the resistors and capacitors

- **LED1's on time** is set by R2 × C1.
- **LED2's on time** in ALT is set by R1 × C2. In SYNC, this is how long both eyes stay dark.
- Bigger values blink slower and smaller values blink faster.

<p align="center"><img src="docs/images/how-rc-values-work.gif" alt="Animation comparing blink speed for four sets of resistor and capacitor values" width="100%"></p>

| R1 | R2 | C1, C2 | LED1 on | LED2 on (ALT) | Full cycle |
|---|---|---|---|---|---|
| 100 kΩ | 100 kΩ | 10 µF (badge) | 0.4 s | 0.7 s | 1.1 s |
| 47 kΩ | 47 kΩ | 10 µF | 0.2 s | 0.3 s | 0.5 s |
| 100 kΩ | 100 kΩ | 22 µF | 0.9 s | 1.5 s | 2.4 s |
| 47 kΩ | 100 kΩ | 10 µF | 0.4 s | 0.3 s | 0.7 s |

These times come from a simulation with a 3 V supply and typical BC547 and 2 V green LED values. Real parts will vary.

### Simulation

[![Falstad simulation of the Maker Cat circuit, click to open it live](docs/images/simulation.gif)](https://www.falstad.com/circuit/circuitjs.html?cct=%24%201%200.0001%203.6%2050%205%2050%205e-11%0AR%2048%2048%2048%2016%200%200%2040%203%200%200%200.5%0Aw%2048%2048%20128%2048%200%0Aw%20128%2048%20432%2048%200%0Aw%20432%2048%20480%2048%200%0Aw%20480%2048%20512%2048%200%0A162%20128%2048%20128%20112%202%20default-led%201%200%200%200.001%0Ar%20128%20112%20128%20192%200%201000%0Aw%20128%20192%20128%20208%200%0At%2096%20224%20128%20224%200%201%200%200%20400%20default%0Ag%20128%20240%20128%20272%200%200%0A162%20432%2048%20432%20112%202%20default-led%201%200%200%200.001%0Ar%20432%20112%20432%20144%200%201000%0As%20432%20144%20432%20192%200%200%20false%0As%20432%20144%20352%20144%200%201%20false%0Aw%20352%20144%20352%20112%200%0Aw%20352%20112%20176%20112%200%0Aw%20176%20112%20176%20192%200%0Aw%20432%20192%20432%20208%200%0Ar%20480%2048%20480%20160%200%2022000%0Aw%20480%20160%20480%20192%200%0Aw%20480%20192%20432%20192%200%0At%20464%20224%20432%20224%200%201%200%200%20400%20default%0Ag%20432%20240%20432%20272%200%200%0Ar%2048%2048%2048%20160%200%20100000%0Aw%2048%20160%2048%20224%200%0Aw%2048%20224%2096%20224%200%0Ar%20512%2048%20512%20160%200%20100000%0Aw%20512%20160%20512%20224%200%0Aw%20512%20224%20464%20224%200%0Aw%20128%20192%20176%20192%200%0A209%20176%20192%20256%20192%200%200.00001%200.3%200.3%201%0Aw%20256%20192%20256%20288%200%0Aw%20256%20288%20512%20288%200%0Aw%20512%20288%20512%20224%200%0A209%20384%20192%20304%20192%200%200.00001%200%200%201%0Aw%20384%20192%20432%20192%200%0Aw%20304%20192%20304%20304%200%0Aw%20304%20304%2048%20304%200%0Aw%2048%20304%2048%20224%200%0Ax%20440%20174%20470%20174%204%2013%20ALT%0Ax%20362%20136%20400%20136%204%2013%20SYNC%0Ax%20200%20368%20260%20368%204%2013%20SJ1%3A%5Csclose%5CsONE%5Cspad%5Cs%28ALT%5Csor%5CsSYNC%29%2C%5Csnever%5Csboth%0A)

The animation above shows the [Falstad](https://www.falstad.com/circuit/) simulation we used to check the design. The ALT and SYNC switches stand in for the solder jumper. Click the image to run it live in your browser; click a switch to change modes. The simulator runs slower than real time, so the blink looks slower than on the badge.

- [Run ALT mode live](https://www.falstad.com/circuit/circuitjs.html?cct=%24%201%200.0001%203.6%2050%205%2050%205e-11%0AR%2048%2048%2048%2016%200%200%2040%203%200%200%200.5%0Aw%2048%2048%20128%2048%200%0Aw%20128%2048%20432%2048%200%0Aw%20432%2048%20480%2048%200%0Aw%20480%2048%20512%2048%200%0A162%20128%2048%20128%20112%202%20default-led%201%200%200%200.001%0Ar%20128%20112%20128%20192%200%201000%0Aw%20128%20192%20128%20208%200%0At%2096%20224%20128%20224%200%201%200%200%20400%20default%0Ag%20128%20240%20128%20272%200%200%0A162%20432%2048%20432%20112%202%20default-led%201%200%200%200.001%0Ar%20432%20112%20432%20144%200%201000%0As%20432%20144%20432%20192%200%200%20false%0As%20432%20144%20352%20144%200%201%20false%0Aw%20352%20144%20352%20112%200%0Aw%20352%20112%20176%20112%200%0Aw%20176%20112%20176%20192%200%0Aw%20432%20192%20432%20208%200%0Ar%20480%2048%20480%20160%200%2022000%0Aw%20480%20160%20480%20192%200%0Aw%20480%20192%20432%20192%200%0At%20464%20224%20432%20224%200%201%200%200%20400%20default%0Ag%20432%20240%20432%20272%200%200%0Ar%2048%2048%2048%20160%200%20100000%0Aw%2048%20160%2048%20224%200%0Aw%2048%20224%2096%20224%200%0Ar%20512%2048%20512%20160%200%20100000%0Aw%20512%20160%20512%20224%200%0Aw%20512%20224%20464%20224%200%0Aw%20128%20192%20176%20192%200%0A209%20176%20192%20256%20192%200%200.00001%200.3%200.3%201%0Aw%20256%20192%20256%20288%200%0Aw%20256%20288%20512%20288%200%0Aw%20512%20288%20512%20224%200%0A209%20384%20192%20304%20192%200%200.00001%200%200%201%0Aw%20384%20192%20432%20192%200%0Aw%20304%20192%20304%20304%200%0Aw%20304%20304%2048%20304%200%0Aw%2048%20304%2048%20224%200%0Ax%20440%20174%20470%20174%204%2013%20ALT%0Ax%20362%20136%20400%20136%204%2013%20SYNC%0Ax%20200%20368%20260%20368%204%2013%20SJ1%3A%5Csclose%5CsONE%5Cspad%5Cs%28ALT%5Csor%5CsSYNC%29%2C%5Csnever%5Csboth%0A)
- [Run SYNC mode live](https://www.falstad.com/circuit/circuitjs.html?cct=%24%201%200.0001%203.6%2050%205%2050%205e-11%0AR%2048%2048%2048%2016%200%200%2040%203%200%200%200.5%0Aw%2048%2048%20128%2048%200%0Aw%20128%2048%20432%2048%200%0Aw%20432%2048%20480%2048%200%0Aw%20480%2048%20512%2048%200%0A162%20128%2048%20128%20112%202%20default-led%201%200%200%200.001%0Ar%20128%20112%20128%20192%200%201000%0Aw%20128%20192%20128%20208%200%0At%2096%20224%20128%20224%200%201%200%200%20400%20default%0Ag%20128%20240%20128%20272%200%200%0A162%20432%2048%20432%20112%202%20default-led%201%200%200%200.001%0Ar%20432%20112%20432%20144%200%201000%0As%20432%20144%20432%20192%200%201%20false%0As%20432%20144%20352%20144%200%200%20false%0Aw%20352%20144%20352%20112%200%0Aw%20352%20112%20176%20112%200%0Aw%20176%20112%20176%20192%200%0Aw%20432%20192%20432%20208%200%0Ar%20480%2048%20480%20160%200%2022000%0Aw%20480%20160%20480%20192%200%0Aw%20480%20192%20432%20192%200%0At%20464%20224%20432%20224%200%201%200%200%20400%20default%0Ag%20432%20240%20432%20272%200%200%0Ar%2048%2048%2048%20160%200%20100000%0Aw%2048%20160%2048%20224%200%0Aw%2048%20224%2096%20224%200%0Ar%20512%2048%20512%20160%200%20100000%0Aw%20512%20160%20512%20224%200%0Aw%20512%20224%20464%20224%200%0Aw%20128%20192%20176%20192%200%0A209%20176%20192%20256%20192%200%200.00001%200.3%200.3%201%0Aw%20256%20192%20256%20288%200%0Aw%20256%20288%20512%20288%200%0Aw%20512%20288%20512%20224%200%0A209%20384%20192%20304%20192%200%200.00001%200%200%201%0Aw%20384%20192%20432%20192%200%0Aw%20304%20192%20304%20304%200%0Aw%20304%20304%2048%20304%200%0Aw%2048%20304%2048%20224%200%0Ax%20440%20174%20470%20174%204%2013%20ALT%0Ax%20362%20136%20400%20136%204%2013%20SYNC%0Ax%20200%20368%20260%20368%204%2013%20SJ1%3A%5Csclose%5CsONE%5Cspad%5Cs%28ALT%5Csor%5CsSYNC%29%2C%5Csnever%5Csboth%0A)

<p align="center"><img src="docs/images/timing.png" alt="LED timing in ALT and SYNC modes" width="80%"></p>

The timing above is the idealised version. In practice, BC547 gain and capacitor tolerance (often ±20%) shift the timing a little, and the two halves may not be exactly equal.

## Hardware overview

| Item | Value |
|---|---|
| Board size | 40.0 × 40.0 mm cat outline |
| Layers | 2 |
| Power | 1 × CR2032 (3 V lithium coin cell), switched by SW1 |
| Battery life | About a week of non-stop blinking with green or red LEDs (estimate, see [Battery life](#battery-life)) |
| LED current | Roughly 1 mA per lit LED (3 V − LED drop, through 1 kΩ). Gentle on the coin cell, but not very bright in daylight |
| Keychain hole | 3.2 mm plated hole, 4.6 mm ring, in the left ear; it is the knot of the silkscreen bow |
| Front silkscreen | Cat face, മേക്കർ പൂച്ച in a hand-lettered style, TinkerSpace wordmark, Lion Circuits logo |
| Back silkscreen | "NAME" write-on box for your initials, ALT / SYNC jumper labels |
| PCB fab | Lion Circuits |
| EDA tool | EasyEDA Standard (schematic first, PCB derived from it) |

### Battery life

Estimated run time on a fresh, good-quality CR2032 at room temperature:

| LEDs | Mode | Average current | Non-stop | At 8 hours a day |
|---|---|---|---|---|
| Green | ALT | about 0.95 mA | about 8 days | about 24 days |
| Green | SYNC | about 0.75 mA | about 10 days | about 32 days |
| Red | ALT | about 1.1 mA | about 7 days | about 20 days |
| Red | SYNC | about 0.9 mA | about 9 days | about 26 days |

- **How it's worked out:** run time = usable capacity ÷ average current. The current comes from our simulation at about 2.8 V, a typical voltage for the cell under this load. The capacity is about 190 mAh, read from the 1 mA point in [Panasonic's CR2032 datasheet](https://energy.panasonic.com/dam/master/pdf/en/datasheet/lithium/CR2032_Datasheet_EN.pdf); the 225 mAh on the label is for a lighter load.
- **Near the end:** the eyes get dimmer as the voltage drops. In simulation, green stops blinking between 2.2 V and 2.0 V, while red still blinks at 2.0 V.
- **Blue LEDs:** there's no reliable estimate, because in simulation they stop blinking at about 2.8 V, when the cell still has charge left.
- **Switched off:** SW1 disconnects the cell, so the badge draws nothing.

These are estimates, not measurements. Cheap or old cells and cold weather shorten the run time.

## Bill of materials

All parts are through-hole. Everything except the slide switch comes from [etstore.in](https://www.etstore.in/) (Emerging Technologies); the switch comes from [Robu](https://robu.in/). Prices were checked on 11 Dec 2026 and change often, so check the stores before ordering.

| Ref | Qty | Part | Footprint on the PCB | etstore.in | Price each |
|---|---|---|---|---|---|
| Q1, Q2 | 2 | BC547B NPN transistor, TO-92 | TO-92, 2.54 mm pitch | [BC547B CDIL](https://www.etstore.in/products/a1190) | ₹0.92 |
| LED1, LED2 | 2 | 5 mm LED, green or red (diffused looks best as eyes) ⁴ | 5 mm, 2.54 mm pitch | [5 mm green diffused](https://www.etstore.in/products/g7007) | ₹0.57 |
| R3, R4 | 2 | 1 kΩ resistor | 7.2 mm lead spacing ¹ | [1 kΩ 0.25 W CFR](https://www.etstore.in/products/d11420) | ₹0.14 |
| R1, R2 | 2 | 100 kΩ resistor | 7.2 mm lead spacing ¹ | [100 kΩ 0.25 W CFR](https://www.etstore.in/products/d10078) | ₹0.50 |
| R5 | 1 | 22 kΩ resistor | 7.2 mm lead spacing ¹ | [22 kΩ 0.25 W CFR](https://www.etstore.in/products/d10074) | ₹0.50 |
| C1, C2 | 2 | 10 µF 16 V electrolytic | 4 mm body, 1.5 mm pitch | [10 µF 16 V 4 × 5.4 mm](https://www.etstore.in/products/a2567) | ₹1.82 |
| BT1 | 1 | CR2032 holder, through-hole (BS-2-1 style) | 20 mm pin spacing ² | [CR2032 socket holder](https://www.etstore.in/products/b8044) | ₹3.98 |
| SW1 | 1 | SS-12D00 SPDT slide switch, vertical | 3 pins, 2.5 mm pitch | [Robu: SS-12D00 1P2T](https://robu.in/product/1-month-warranty-255/) ³ | ₹1.61 |
| | 1 | CR2032 coin cell | | [CR2032 3 V](https://www.etstore.in/products/b8042) | ₹12.74 |
| SJ1 | | Solder jumper on the PCB, no part needed | | | |

**About ₹27 per badge** in parts, well inside the ₹60 budget (the PCB is sponsored by Lion Circuits).

1. The resistor footprint is sized for small 1/6 W resistors. Standard ¼ W resistors fit if you bend the leads right at the body, or mount them standing up.
2. Check that the holder's two pins are 20 mm apart before buying in bulk.
3. The SS-12D00 is out of stock on etstore.in, so buy it from Robu. Robu's page title says SS-12D00, but its spec list mentions a different model (SS23D14), so check the photo or order a few first. [Sharvi Electronics](https://sharvielectronics.com/product/ss-12d00-mini-spdt-slide-switch-vertical-pcb-mountable/) also sells it. Other slide switches on etstore.in have different pin spacing and won't fit.
4. The event kit offers green, red or blue. Blue LEDs need almost the full 3 V of the coin cell. In simulation they blink dimly at best, and stop blinking as the battery drains, so test blue before using it.

## Assembly

For pictures of every step, use the [assembly guide](https://tinkerhub.github.io/maker-poocha-badge-2026/). The short version:

Only the two LEDs go on the front. Everything else is soldered on the **back** (the side with the coin-cell holder), with leads poking through to the front.

1. **Pick the blink mode:** bridge SJ1 on the back with a blob of solder, between the middle pad and either **ALT** or **SYNC**. Never both.

   > ⚠️ **Don't skip this bridge.** The pads are open on a new board. Without it, LED2 (the right eye, seen from the front) isn't connected and never lights.
2. Solder the two LEDs (same colour) on the front as the cat's eyes. In both eyes, the long leg (anode, +) goes in the right-hand hole, seen from the front. The flat side of the LED faces the short white line. Do this before the transistors, which sit right beside these joints and make them hard to reach. Trim the leads.
3. Solder R1 to R5 on the back. Resistors aren't polarised. Go by the stripes, not the body colour, which varies between batches:

   | Value | Goes in | 4 stripes | 5 stripes |
   |---|---|---|---|
   | 100 kΩ | R1, R2 | brown, black, **yellow**, gold | brown, black, black, **orange**, brown |
   | 1 kΩ | R3, R4 | brown, black, **red**, gold | brown, black, black, **brown**, brown |
   | 22 kΩ | R5 | red, red, **orange**, gold | red, red, black, **red**, brown |

   > **Check every resistor before you solder it.** Use the [resistor reader](https://tinkerhub.github.io/maker-poocha-badge-2026/#reader) in the guide, or a multimeter.

4. Solder C1 and C2 on the back. **They're polarised:** the long leg (+) goes to the + pad.
5. Solder Q1 and Q2 on the back. Match the flat face to the straight edge of the outline on the board; on both, the flat face points toward the middle of the board. With the flat face toward you and the legs down, a BC547's legs are C, B, E from left to right, which matches the pads. Keep the iron off the LEDs while you solder these joints on the front.
6. Solder SW1 (slide switch, top-centre) on the back. Then solder BT1 (coin-cell holder) on the back with its + pin in the top hole. The holder goes last because it covers the middle of the board.
7. Trim all leads flush so they don't scratch.
8. Slide in a CR2032 (+ side up), flip SW1 on, and the cat starts blinking.
9. Sign the "NAME" box on the back with a fine permanent marker and thread a keychain through the ear.
10. Take a photo or a short video, share it with **#makerpoocha**, and tag us and our PCB sponsor Lion Circuits. Instagram: [@tinkerspace.kochi](https://www.instagram.com/tinkerspace.kochi/) and [@lioncircuits](https://www.instagram.com/lioncircuits/); Facebook: [TinkerHub](https://www.facebook.com/tinkerhub) and [Lion Circuits](https://www.facebook.com/lioncircuits/); X (Twitter): [@TinkerSpaceHQ](https://x.com/TinkerSpaceHQ) and [@LionCircuits](https://x.com/LionCircuits); LinkedIn: [TinkerHub](https://www.linkedin.com/company/tinkerhub/) and [Lion Circuits](https://www.linkedin.com/company/lioncircuits/).

**Troubleshooting:** If both LEDs stay on, check SJ1 isn't bridged on both sides. If nothing lights, check the cell orientation and SW1. If the right eye never lights, check that SJ1 is bridged. If either LED never lights, check that LED's polarity and the capacitor polarity.

> ⚠️ **Coin-cell safety:** keep CR2032 cells and finished badges away from small children. A swallowed coin cell can cause serious internal burns within hours. If you think a cell has been swallowed, get medical help immediately.

## 3D-printed body

The badge doubles as a desk toy: [`hardware/case/maker-poocha-body.stl`](hardware/case/maker-poocha-body.stl) is a sitting cat body, and the badge slides into the slot on top as the head. It's one smooth shape, with front paws, rounded haunches and a tail that curls round the right side.

<p align="center">
  <img src="docs/images/case-hero.png" alt="Assembled badge standing in the printed cat body" width="60%">
</p>
<p align="center">
  <img src="docs/images/case-with-badge.png" alt="Front, side and back views of the badge in the cat body" width="100%">
</p>

The renders use the board's real outline and silkscreen with simple models of the main parts, including 11 mm tall capacitors. The bare body is in [`docs/images/case-body.png`](docs/images/case-body.png).

- **Size:** 45 × 34 × 20 mm, about 16 cm³ if printed solid (less with normal infill).
- **Printing:** print it standing on its flat base, with the slot facing up. PLA at 0.2 mm layers is fine. You shouldn't need supports.
- **Fit:** the slot is 1.9 mm wide for the 1.6 mm board (0.15 mm clearance on each side). If it's loose, scale the model to 99 % in X and Y; if it's tight, scale to 101 %.
- **What it holds:** the bottom edge of the board (the paws) and two shoulder grips beside the logos. The back of the body stays below the battery holder and the two capacitors, so nothing presses on them.
- **What stays visible:** the body doesn't cover any front silkscreen, including the TinkerSpace and Lion Circuits logos, or the text on the back.
- **Battery:** to change the coin cell, lift the badge out of the body.

## 3D-printed back cover (keychain)

[`hardware/case/maker-poocha-back-cover.stl`](hardware/case/maker-poocha-back-cover.stl) is a cat-head shell that covers the whole back of the badge, so the battery and parts don't catch on things in a bag or pocket.

<p align="center">
  <img src="docs/images/keychain-loop.png" alt="Front and back of the empty cover, with a split ring on the loop between the ears" width="70%">
</p>

- **Size:** 44 × 46 × 18.7 mm including the keyring loop, about 6.5 cm³ of plastic. There's 14.9 mm of room behind the board, enough for standard 11 mm tall capacitors standing upright. Keep every part under 14.5 mm, measured from the board.
- **Fitting it:** press the badge into the cover. Eight small clips hook 0.4 mm over the front edge, at places with no silkscreen or solder joints, so the artwork stays fully visible. Each clip has a sloped top, so the board slides in and clicks into place.
- **Keychain:** clip an ordinary split ring onto the loop between the ears. The loop is 3 mm thick with a 5 mm hole, and rings of 20 to 30 mm clear the ears. The ring doesn't go through the board, so the lips alone hold the badge in.
- **Extra lock (optional):** the hollow post behind the left ear still lines up with the board's 4.6 mm ring. Thread a thin cord or zip tie through both if the badge feels loose.
- **Switch:** a window in the back lines up with the slide switch. Push the lever with a fingernail or a toothpick.
- **Printing:** print it floor-down, with the open side up. PLA at 0.2 mm layers; no supports needed. The opening is 0.35 mm larger than the board all round, 0.55 mm at the ear tips, and 1 mm along the bottom edge, so small tabs left over from the PCB panel don't get in the way. If it's loose, print at 99.5 %.
- **Battery:** to change the coin cell, pop the badge out (remove the cord or zip tie first, if you used one).
- **The stand:** take the badge out of the cover to put it in the cat body.

## Contributing

Found a mistake, built one, or made your own version? Open an issue or a pull request at [github.com/tinkerhub/maker-poocha-badge-2026](https://github.com/tinkerhub/maker-poocha-badge-2026/issues). Photos of finished badges are welcome.

## Credits

- PCBs sponsored by [Lion Circuits](https://www.lioncircuits.com/)
- Designed by [Salman Faris](https://salmanfarisvp.com)
- Curated by the 2026 PCB Badge team: Jasim, Shaan and Saheen
- Made for the TinkerSpace Space Carnival, Kochi
- Circuit checked in the [Falstad circuit simulator](https://www.falstad.com/circuit/)
- The title's hand-lettered style is based on the [Chilanka](https://gitlab.com/smc/fonts/chilanka) Malayalam font (SIL Open Font License) by the Swathanthra Malayalam Computing (SMC) community
- The TinkerSpace and Lion Circuits names and logos belong to their owners
