---
title: "Fixing a humming Sledge STA-400D: what the L/R RCA jacks aren't, and what the caps are"
date: 2026-11-22
summary: "A loud hum from an SVS SB12-NSD with nothing connected means the plate amp's reservoir electrolytics, not a wiring mistake — the STA-400D is fixable for about $25 in caps, and since SVS no longer sells a drop-in, an external amp plus a miniDSP is the stronger long-term path."
tags: [audio, subwoofer, svs, sta-400d, sledge, repair, capacitors, miniDsp, crossover]
---

Two identical SVS SB12-NSD subwoofers, one per channel. The one driving the
home theater **and** a separate stereo preamp — both preamps wired into the
sub's L and R line inputs — developed a hum that grew until it was unusable
and present with no input cable connected at all. The natural conclusion was
that feeding two sources into "two inputs" damaged the amp.

It didn't. This note records what the L/R jacks actually are, why the failure
is unrelated (and what it is), what the documented repairs look like, and why
the best fix for this specific sub is probably not a replacement plate amp.

**Bottom line:** the two RCA jacks are one mono input, not two. Cross-wiring
two line-level sources cannot damage the power supply — it produces hum
through a ground loop at worst. The amp failed the way this model fails from
age and heat, and it fails the same way with one source connected. The
repair is four snap-in electrolytics, or a bench tech doing the same job for
the price of a dinner.

## The L/R jacks are one input, not two

The two RCA jacks are the halves of a single mono input summed by a resistor
pair into one buffer stage, with one shared ground node:

```
L ──[R1]──┐
          ├──(buffer/diff stage)──► bass amp
R ──[R2]──┘
          │
         GND  ← single, shared node
```

R1/R2 are typically 10–47 kΩ. The SVS manual confirms the intent: for a
home-theater receiver, use **either** Left or Right from the sub pre-out —
"it does not matter which you use" — and use **both** only for a two-channel
preamp without bass management, where the sub also passes high-passed signal
back out to the main power amp.[^1]

Two consequences of feeding two *separate* sources into that summing node:

1. **No isolation.** Each source's output stage sees the other as a load and a
   crosstalk path.
2. **One shared ground.** Two sources on different mains circuits sit at
   different ground potentials, and loop current flows through the shared
   node. The amp then amplifies the voltage that current develops across its
   input-referred ground path.

That is a **hum** mechanism — milliamps and microvolts, not damage. The amp's
power draw is set by what it delivers to the driver, not by what is plugged
into its input.

## What the failure actually is

The decisive evidence is the symptom: **loud hum with nothing connected.**
That rules out ground loop, source interaction and input-stage problems,
because there is no input in circuit to blame. The noise is generated inside
the amp, and it is a power-supply fault.

The same failure is documented on an identical SB12-NSD: hum that appeared
occasionally, grew more frequent, then constant, until it "sometimes became so
loud, it would sound like an earthquake before the amp would clip and turn
off." The owner tried different cables, a different receiver channel, a
different mains circuit and a different source — all without effect. The fix
was replacing **four capacitors on the power input**, both pairs visibly
bulging on top.[^2]

That is the classic aged-plate-amp failure: dried reservoir electrolytics lose
capacitance and ESR, ripple rides on the rails, and the amp faithfully
amplifies 120 Hz (or 100 Hz on 230 V mains) into the driver.

A phone spectrum app distinguishes the sub-failure modes in 30 seconds:
**120 Hz** points at dried reservoir caps, **60 Hz** at an open bridge
rectifier diode. Either way it is the same class of part and the same bench
job.

### Why the dual-connected unit was probably not the victim

There is no mechanism by which line-level cross-connection stresses a
reservoir cap. Honest ranking:

| Mechanism | Verdict |
|---|---|
| Line-level cross-connection loading the supply | Implausible by orders of magnitude |
| Identical units fail at different times from cap tolerance, ventilation, ambient heat | Most likely — electrolytic life varies 2–3× even within a batch |
| Auto-on never sleeping, so the amp ran 24/7 instead of a few hours a day | Plausible and indirect — two sources means one is usually emitting something, so standby never engages; electrolytic life roughly halves per 10 °C, which is an order-of-magnitude effect over years |
| A source with DC offset biasing the input buffer | Possible, but usually damages the input stage and sounds like distortion, not clean hum |

The second unit is the control: same board, same age, single source, still
working. That is weak evidence either way, but combined with the documented
identical failure on a single-source unit, the wiring is exonerated.

## What the board is

The STA-400D is an **IRS2092** class-D design on ±60 V rails, close to
Infineon's IRS2092 reference design.[^3] That matters three ways:

- **Not potted.** Someone took thermal images of the board and replaced SMD
  diodes on it. Serviceable.
- **±60 V rails** explain the cap values in the repair write-ups: 2200 µF /
  100 V and 470 µF / 200 V snap-ins.
- **No schematic.** SVS will not release one, and confirmed as much to a
  customer.[^4] You do not need it: read the values off your own board.

### Documented failure modes

| Failure | Symptom | Fixable |
|---|---|---|
| **Dry / bulging reservoir electrolytics** | Progressive hum, eventually constant and loud, survives input and mains changes | **Yes** — four snap-in caps, 1–2 h |
| **Zobel network** (R20 10 Ω/1 W + C15 0.1 µF/400 V) and output clamp diodes D3/D4 | Loud *high-frequency* noise, not mains hum; hot spot near the speaker output, found with a thermal camera | Yes — a few dollars in SMD parts[^3] |
| **Primary-side short** | Fuse blows instantly, even with the driver disconnected | Marginal — SVS's own engineer called the failure mode "often complex and involves multiple components"[^4] |

The hum-with-no-input symptom maps to the first row, which is the good one.

## Parts

Match your own board's values; the widely reported set for this amp is:

- 2× **2200 µF / 100 V** snap-in — e.g. Epcos B41252A9228M000
- 2× **470 µF / 200 V** snap-in — e.g. Vishay MAL225952471E3

Use 105 °C, low-ESR parts, one voltage step up, and buy one spare of each —
desoldering snap-ins from a plate amp is the hard part of the job. The
published repair came to roughly €45 including shipping and spares, about 10%
of SVS's quoted replacement price.[^2]

Inspect while open: domed tops, crusty brown residue at the cap bases, shrunken
rubber bungs — and **cracked solder joints on the cap leads**, which thermal
cycling produces and which mimic a dead cap. Reflow before condemning.

### Check the driver before powering it again

A failed reservoir can pass DC to the voice coil, turning a $25 cap job into a
$300 driver replacement. Multimeter across the driver terminals: roughly 6–7 Ω
DCR for an 8 Ω nominal driver, 3–3.5 Ω for 4 Ω. Open, or far off, means the
driver needs its own investigation. The SB12-NSD woofer is a variant of the
Peerless XXLS12, which is 8 Ω in stock form.[^5]

### Safety

Reservoir caps hold lethal charge after unplugging. Discharge through a
resistor (10 kΩ / 5 W, ~30 s per cap), verify with a meter, and work with one
hand behind your back. If 340 V DC on a board you are desoldering is not
appealing, hand it to a bench tech — this is one of the rare subwoofer amps
where that is clearly worth it.

## Replacement: why there isn't one

SVS's Ed Mullen, on a customer's identical problem: the plate is a unique
square size shared with no other amp SVS offers, "so we can't replace it with a
newer amp."[^4] A Dayton SPA250 or SPA500DSP therefore will not drop in — you
would be cutting the cabinet or fabricating an adapter baffle, and the SPA250
is 250 W with a 6 dB @ 35 Hz boost that is wrong for a sealed 12.

Availability is inconsistent enough to be worth one phone call:

- **SVS out-of-warranty sale.** One owner reported in June 2025 buying a
  replacement Sledge STA-400D **direct from SVS for $250**;[^6] the
  cross-ship product page for the SB12-NSD is still live. But in September
  2025 SVS told another customer they no longer had a replacement plate amp
  for the SB12.[^4] Call rather than email, and mention owning two.
- **Used stock.** An Australian dealer had ex-authorised-repairer plates (STA-300D,
  STA-400D, STA-1000D) at ~A$400, sold out at time of writing, and described
  them as "getting harder and harder to come by."[^7] eBay and Reverb turn them
  up occasionally.

## The better path: external amp plus the DSP you already own

SVS's own advice for an un-replaceable plate was to "keep the plate and use an
external amp with a miniDSP 2x4 and keep it running that way."[^4] If a
miniDSP DDRC-88BM is already in the chain doing Dirac and an LR4 crossover at
80 Hz, the plate amp's DSP is redundant — you need a dumb power amp, and the
DDRC-88BM supplies the crossover, EQ and subsonic protection.

This is arguably better than stock:

1. Keep the dead plate as the cabinet blank. Drill **it**, not the cabinet, for
   insulated binding posts wired to the driver.
2. Add a power amp making roughly 300–500 W into 8 Ω — Crown XLS 1002,
   Behringer A800, Dayton SA1000, or a Hypex/Purifi module.
3. Drive it from a DDRC-88BM output. Apply the LR4 low-pass already measured,
   and **add a high-pass at ~18–20 Hz**: the stock SVS DSP had a subsonic
   filter, and a sealed 12 will unload and bottom out without one.
4. Match gain to the other sub with DDRC-88BM trims, then re-run Dirac.

Two risks, both manageable. **No limiter:** SVS's limiter was tuned to this
driver, so keep gain conservative and set the DDRC-88BM output ceiling.
**Matching the two subs:** the DDRC-88BM gives both the same transfer function
for free — better than two analog plates that can drift as their caps age.

```mermaid
flowchart TD
  Q{"Open it up.<br/>Caps bulging or crusty?"}
  Q -- "yes, driver DCR ok" --> R["Replace 4 snap-in caps<br/>~$25, 1-2 h"]
  Q -- "no visible damage" --> M{"Fuse blows instantly?"}
  M -- "no, just hums" --> S["Still rails: scope +/-60 V<br/>for ripple, recap anyway"]
  M -- "yes" --> X["Multi-component supply short<br/>-> bench tech, or abandon"]
  R --> A{"SVS still sells<br/>a STA-400D?"}
  A -- "yes, ~$250" --> B["Buy it as a drop-in spare"]
  A -- "no" --> C["External amp + DDRC-88BM<br/>SVS's own recommendation"]
  S --> A
  B --> D["Keep the other plate<br/>as backup and donor board"]
```

## If two sources must coexist on one sub

Once the amp is healthy, the question of switching versus mixing returns. Both
are safe; they work differently.

A **passive A/B switch** breaks the loop at the hot leg — with A selected,
source B's output is out of circuit even though its ground is still tied. A
**line-level mixer** keeps both hot legs in circuit but routes them through
input buffers with real common-mode rejection, then sums them on a
low-impedance plane. Different mechanisms, same outcome: one well-defined
source feeding the summing network, which is exactly the condition the input
was designed for. A switch does not isolate grounds; nothing in this price
class does.

Caveats that actually bite:

- **Line level, not mic.** A mic mixer brings 40–60 dB of gain and the wrong
  impedance. Rolls MX41b (passive), ART MX821, Behringer RX1602, Mackie Mix5.
- **Gain staging.** +4 dBu out into a −10 dBV input is 12 dB hot into the
  sub's input limit. Use the mixer's trim and keep the sub gain low.
- **Mute the idle channel to −∞.** This is more than taste: if the receiver
  runs bass management and the preamp runs its own, you sum two different
  low-pass curves.
- **A cheap wall-wart can introduce its own hum** — that moves the ground
  problem rather than solving it.

## Sources

[^1]: [svsound.com — STA-400D Equipped Subs manual v1.4 (PDF)](https://3634088.app.netsuite.com/core/media/media.nl?_xt=.pdf&c=3634088&h=e0e67fa1c11887c86e24&id=555)
[^2]: [joeplaa.com — SVS SB12-NSD fix](https://blog.joeplaa.com/svs-sb12-nsd-fix)
[^3]: [eevblog.com — SVS Sledge STA-400D Subwoofer Amplifier Repair](https://www.eevblog.com/forum/repair/svs-sledge-sta-400d-subwoofer-amplifier-repair)
[^4]: [avsforum.com — Repair Service for SVS Subwoofer BASH amps](https://www.avsforum.com/threads/repair-service-for-svs-subwoofer-bash-amps.3332317)
[^5]: [seriousaudioblog.blogspot.com — SAB Hall of Fame: SVS SB12-NSD and PB12-NSD](https://seriousaudioblog.blogspot.com/2012/05/hall-of-fame-svs-sb12-nsd-and-pb12-nsd.html)
[^6]: [reddit.com — r/diyaudio: My SVS sub amplifier has blown, what are my options?](https://www.reddit.com/r/diyaudio/comments/16guk1v/my_svs_sub_amplifier_has_blown_what_are_my_options/)
[^7]: [nbaudio.com.au — Sledge/SVS Plate Amplifiers](https://nbaudio.com.au/collections/sledge-svs-plate-amplifiers)
