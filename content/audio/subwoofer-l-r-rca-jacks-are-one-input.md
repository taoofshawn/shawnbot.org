---
title: "A subwoofer's L and R RCA jacks are one input, not two"
date: 2026-11-22
summary: "Wiring a home theater receiver and a stereo preamp into the Left and Right RCA jacks of one subwoofer does not damage it — the jacks are halves of a single mono input, and the worst case is a ground-loop hum; a line-level mixer is as safe as a switch for sharing one sub."
tags: [audio, subwoofer, rca, ground-loop, hum, mixer, switch, svs]
---

Two sources, one powered subwoofer with Left and Right RCA line inputs. Feeding
the receiver into L and the stereo preamp into R looks like the obvious
arrangement and is not: those are not two inputs, and the amp that later
failed was not damaged by the arrangement. This note covers what the jacks
actually are, how to tell a wiring hum from a hardware fault, and whether a
switch or a mixer is the right way to share one sub.

## One mono input, two jacks

The two RCA jacks are the halves of a single mono input, summed by a resistor
pair into one buffer stage, sharing one ground node:

```
L ──[R1]──┐
          ├──(buffer/diff stage)──► bass amp
R ──[R2]──┘
          │
         GND  ← single, shared node
```

R1/R2 are typically 10–47 kΩ. The SVS STA-400D manual spells out the intended
use: from a home-theater receiver, run the sub pre-out to **either** Left or
Right — "it does not matter which you use" — and use **both** only for a
two-channel preamp without bass management, where the sub's high-passed
outputs feed the main power amp.[^1]

Feeding two *separate* sources into that summing node gives you:

1. **No isolation.** Each source's output stage sees the other as a load and a
   crosstalk path.
2. **One shared ground.** Two sources on different mains circuits sit at
   different ground potentials; loop current flows through the shared node and
   the amp amplifies the voltage that current develops across its
   input-referred ground path.

```mermaid
flowchart TD
  AVR["AVR / HT LFE out"] -- "L hot" --> SUM
  PRE["Stereo preamp out"] -- "R hot" --> SUM
  SUM["Sub L/R summing<br/>R1, R2 into shared GND"]
  AVR -. "ground loop current<br/>(different mains circuits)" .-> PRE
  SUM --> BUF["Input buffer / diff stage"]
  BUF -. "loop voltage developed here<br/>is amplified" .-> AMP["Power stage to driver"]
```

That is a **hum** mechanism: milliamps of loop current, microvolts of error
signal. Line-level inputs are high-impedance circuits drawing microamps. The
amp's power draw is set by what it delivers to the driver, not by what is
plugged into its input, so this cannot cook capacitors or the supply.

## Diagnose before wiring anything

Which noise you have determines whether the fix is free or is a bench job:

| Observation | Cause | Fix |
|---|---|---|
| 60/120 Hz hum, changes when touching cables, only with both sources connected | Ground loop | Wiring |
| Hum disappears when the second source is unplugged | Ground loop through that source | Wiring |
| Hiss with **nothing** connected, louder with sub gain | Input stage or supply caps | Bench |
| Loud hum with **nothing** connected | Power-supply fault — reservoir or rectifier | Bench |
| Buzz under load, worse over time | Supply reservoir caps | Bench |
| Crackle, DC thump on power-up | Leaky coupling cap | Bench |

The decisive test is free: leave the sub powered and **unplug both sources**.
Quiet alone plus noisy with both connected means the amp is fine and the wiring
is the problem. Noisy with nothing connected means the amp failed on its own —
see [Fixing a humming Sledge STA-400D](../fixing-a-humming-sledge-sta-400d/).

Before blaming the amp, put both sources on the **same outlet or power strip**.
If that kills the hum, it was a ground loop and a switch or mixer is a
convenience purchase rather than a repair.

## Switch or mixer?

Both are safe. They work differently.

| | Passive A/B switch | Line-level mixer |
|---|---|---|
| Grounds | Still tied (shared bus) | Still tied (shared bus) |
| Loop through the idle source | **Broken** — its hot leg is disconnected | Persists, but lands on a differential input with real CMRR |
| What the sub sees | One source | One source |
| Switching transient | Possible thump if anything has DC offset | None — fades cleanly |
| Adds | Nothing | Active stage, own PSU, own noise floor |

A switch does not isolate grounds; nothing in this price class does. It breaks
the loop at the *hot* leg, which is enough. A mixer keeps both hot legs in
circuit but buffers them first, then sums on a low-impedance plane — the same
end condition the input was designed for: one well-defined source with a
defined ground reference feeding the summing network. Neither is more or less
"safe" than the other.

### Mixer caveats that actually bite

- **Line level, not mic.** A mic mixer brings 40–60 dB of gain and the wrong
  input impedance. Rolls MX41b (passive, cheapest correct answer), ART MX821,
  Behringer RX1602, Mackie Mix5, Yamaha MG06.
- **Gain staging.** A mixer outputting +4 dBu into a sub expecting −10 dBV is
  12 dB hot into the sub's input limit. Trim at the mixer and keep the sub's
  own gain low. HT LFE is often hot already — check headroom on a bass-heavy
  passage.
- **Mute the idle channel to −∞.** This is stronger than a taste preference: if
  the receiver runs bass management and the preamp runs its own, you are
  summing two different low-pass curves, which is acoustically wrong, not
  merely muddy.
- **A cheap wall-wart can introduce its own hum,** which moves the ground
  problem rather than solving it. Same fix: one outlet, or a better supply.

## The dual-connection did not cause the failure

Worth recording explicitly, because the coincidence invites the wrong
conclusion: an identical sub on a single source, same board and same age,
failed the same way. The documented failure mode for that amplifier is
age-and-heat-driven electrolytic degradation, present with no input connected
at all.[^2] The one plausible indirect link is that a second always-on source
keeps the amp out of standby, so it runs continuously instead of a few hours a
day — roughly an order-of-magnitude effect on electrolytic life over years.
That is a duty-cycle story, not an electrical-damage story.

## Sources

[^1]: [svsound.com — STA-400D Equipped Subs manual v1.4 (PDF)](https://3634088.app.netsuite.com/core/media/media.nl?_xt=.pdf&c=3634088&h=e0e67fa1c11887c86e24&id=555)
[^2]: [joeplaa.com — SVS SB12-NSD fix](https://blog.joeplaa.com/svs-sb12-nsd-fix)
