---
title: "DGX Spark fan control after EC 3.13.7: what the firmware change broke, and whether a serving cluster should chase it"
date: 2026-12-01
summary: "EC 0x03000d07 deliberately closes host fan control and ships a slow fan curve; on our four-node capped TP4 cluster that fix buys nothing, because measured hottest-zone peaks are 67 °C under real inference and 81 °C under an all-core burn, with zero thermal-throttle time in 28 days."
tags: [dgx-spark, gb10, cooling, fans, firmware, homelab]
---

The [DGX Spark fan thread](https://forums.developer.nvidia.com/t/new-dgx-spark-fans-barely-speed-up-at-high-temps-and-cant-be-adjusted-critical-please-open-fan-control/386805)
(41 posts, Oct–Nov 2026) is worth reading
in full, but its conclusion is narrower than the title suggests: the fans
are slow because of an **EC firmware access-control change**, not a broken
sensor or a missing kernel knob. This note is the "should we act on it"
side of that thread, measured against the four hosts this site already
runs. It pairs with [DGX Spark thermal control](../dgx-spark-thermal-control/)
(software levers, ranked) and [Cooling a DGX Spark with an external 120 mm
fan](../dgx-spark-external-fan-power-and-control/) (hardware side).

**Bottom line:** the thread is correct that NVIDIA's September EC release
removed host fan control on the Founders Edition, and that the stock curve
on the affected units leaves ~30 % of fan headroom unused at 92 °C. It is
also correct that the fix is a firmware fix. But on this cluster the lever
is not worth pulling: the real serving workload draws 29–32 W on the GPU
per node and peaks at **67 °C** hottest-zone, an all-core synthetic burn
peaks at **81 °C**, the critical trip is **104.8 °C**, and 28 days of
uptime contain **0 µs** of thermal slowdown on all four nodes. The
remaining viable fan path also requires Secure Boot key enrollment on four
production nodes, which this playbook's `handoffs/` note already
rejected once.

## What the thread actually established

Three separate findings, in increasing order of importance.

1. **The ACPI fan knob is accepted and ignored.** `\_SB.FAN0`/`FAN1` expose
   `_FSL`/`_FIF`, Linux exposes them as `cooling_device` levels 0–100, and
   writing 100 reads back 100 while the fans do not move. One FE owner
   mapped `_FSL` to a target of `975 + 33.75 × level` rpm written through
   the SoC FF-A eSPI service — the request travels, the EC on 3.13.7 never
   acts on it.[^1] An earlier thread covers the related symptom of fans that
   stop when the console goes dark.[^5]
2. **EC 0x03000d07 gates the write path deliberately.** Diffing the June
   (0x03000508) and September (0x03000d07) MEC images shows one fan-relevant
   change: host command `0xEB` ("write EC register") now consults a
   permission table and skips registers marked read-only, which includes
   the fan/thermal block. The table was already there; the old firmware
   just didn't apply it to `0xEB`. The `-5`/`-116` responses everyone sees
   are that gate, not a flaky EC.[^1]
3. **Which fan curve a unit runs is decided at boot, and both curves are in
   the shipped image.** Curve 1 ramps from ~40 °C and reaches full speed by
   85 °C. Curve 2 holds idle speed to 80 °C, steps to ~2,520, ~3,080 rpm at
   90 °C, and only asks for full speed above 101 °C. An NVIDIA engineer
   replied that there should only be one curve; a second FE owner running
   eight units reproduced Curve-2 behaviour on the current firmware, with
   93.6–94.5 °C under a 20-core load and ~3,100 rpm.[^1]

The useful part, for anyone who just wants the machine cooler today, is
the post-21 recipe:[^1] flash **only** the EC back to 3.5.8, leave the SoC,
USB-C PD and BIOS alone, then drive the ACPI fan level from a small
fail-hot service. That measured
73 °C peak on a 20-core load versus 92 °C on 3.13.7, and ~4,320 rpm at
level 100 versus ~2,500 stock. Two details matter and are easy to skip:

- The level is converted to a **target rpm**, so level 0 stops the fans and
  the second fan stalls around level 20. Never write below 30; the
  post-21 recipe uses 40 as a floor.
- Once `cur_state` is written, that writer is the whole control loop. The
  EC curve does not add on top. The controller must fail **hot** (100 on
  any read error, on service stop, on crash) and must not trust a last
  known value.

That recipe is also the one that does not transfer to every unit: it needs
the ACPI fan device, and it only works while the EC is 3.5.8. The next
firmware is not going to restore it, and downgrading is a support-boundary
move, not a fix.

## What is true on this fleet

Four Founders Edition hosts (`spark-0f0b`, `spark-6d14`, `spark-6d90`,
`spark-6d24`), one `spark-ds41f` vLLM container per node, TP4 over the
ConnectX-7 ring. Read-only survey, 2026-12-01:

| Item | Value |
|---|---|
| EC firmware | `0x03000508` (June) on all four |
| SoC firmware | `0x02009b0b` (June) on all four |
| BIOS | `5.36_0ACUM018` (0f0b, 6d14), `5.36_0ACUM027` (6d90, 6d24) |
| DGX OTA | 7.5.0 on 0f0b/6d14, 7.6.0 on 6d90/6d24 |
| Kernel / driver | `6.17.0-1032-nvidia` / 580.173.02 |
| Secure Boot | enabled; only Canonical CA enrolled, no MOK key |
| `acpi_fan` hwmon | **absent** |
| `Fan` thermal cooling device | **absent** (all 26 cooling devices are `Processor` or `PCIe_Port_Link_Speed`) |
| DSDT fan symbols | 0 occurrences of `FAN0`, `FAN1`, `_FSL`, `_FIF`, `PNP0C0B` in 70,143 bytes, identical on ACUM018 and ACUM027 |

That last row is the one that changes the plan: **this firmware mix has no
ACPI fan device at all**, so the post-21 `cooling_device` path cannot be
used here even after an EC downgrade — there is nothing to write to. The
only host path our DSDT leaves is the EC mailbox through FF-A, i.e. the
DKMS module route (`nvfancontrol` / `dgx-spark-fan-control`).[^2][^3][^4]
It also means there is no fan tach to read: any fan experiment on this
fleet has to be judged by temperature response, not rpm.

The fleet is also **not** in the state the thread's units reached: our EC
(June) matches our SoC (June), which is how the machines shipped. The
mailbox timeouts in the thread came from pairing the June EC with the
October SoC — the mismatch a downgrade creates. What our pairing actually
answers is unverified: no DKMS module is loaded on any node, so nobody has
sent it a fan request.

And those updates are pending, on every node: `fwupdmgr get-updates` offers
EC `0x03000d07`, SoC `0x02009e0f` and USB-C PD `0x00000519` as available.
OTA 7.6.0 on two nodes did not pull them — firmware and OS updates are
separate — but a single `fwupdmgr upgrade` would take all three, and the
new EC is the one that closes the mailbox.[^1]

### Measured thermal headroom under the existing caps

The caps already in the playbook are the ones the thread's CPU-cap
advocates recommend: P-cores at 3000 MHz with `auto_select=0`, GPU
`-lgc 250,2000` with persistence. With those in place:

| Test | Hottest ACPI zone | GPU | GPU power | Notes |
|---|---|---|---|---|
| Idle, model loaded, no requests | 54–57 °C | 52–55 °C | 7–9 W | all four nodes, settled |
| 20 busy cores, 60 s (0f0b) | **81 °C**, flat from ~9 s | 60–61 °C | ~10 W | GPU untouched by the burn |
| 8 concurrent 900-token generations, all four nodes | **64–67 °C** peak | 60–63 °C | 29–32 W | GPU util 86–96 %, wall 149 s, 7,200 tokens |
| 28-day counters, all four | — | — | — | `SW Thermal Slowdown = 0 µs`, `HW Thermal Slowdown = 0 µs` |

Critical trip on zone0 is 104.8 °C. The worst synthetic case leaves 24 °C
of margin; the real case leaves 38 °C. There is no kernel thermal or trip
log entry in the journal on any node.

Why so much cooler than the thread's 92–95 °C: a fourth of the model per
node, a 2000 MHz GPU ceiling (~30 W peak here versus 70–84 W on a single
uncapped unit), and the 3000 MHz P-core ceiling. The CPU cap is doing the
job the thread's posters get from `schedutil` or their own scripts, and the
GPU cap is doing what the EC-diff author recommends — "GPU clock cap plus
airflow does more for sustained temps than the fan delta".[^1] Both share
one heatsink weighted toward the GPU, which is why a GPU-only cap does not
reliably cool the CPU side.[^7]

## Benefits, if the controls land

Worth being honest about the upside, because it is real on a hot unit:

- **Full-speed fans cut the pathological case a lot.** 4,320 rpm versus
  ~2,500 took a 20-core load from 92 °C to 73 °C peak on the post-21 unit,
  with SoC returning to ~60 °C between requests.
- **A corrected default curve would need no software at all.** The
  Curve-1/full-range behaviour (ramp from 40 °C, full speed by 85 °C)
  fixes the FE regression without a daemon, a module, or a MOK key.
- **sustained throughput on an uncapped unit** improves indirectly: less
  thermal headroom consumed means fewer clock-limit interventions. On the
  capped fleet this benefit is already largely banked.

## Costs and impacts

- **Firmware hold versus support boundary.** Staying on 3.5.8 means the EC
  never gets its "performance and stability" updates, and every OTA has to
  be re-checked so it doesn't quietly replace it. On our fleet the pairing
  is the original matching one, so this is less risky than in the thread —
  but it is still an untested combination by NVIDIA's own matrix.
- **The upgrade is a one-way door for fan control.** `0xEB` gating is
  deliberate; a later EC will not restore it unless NVIDIA chooses to.
  Taking the pending update is the only change in this whole area that
  actively makes our position worse.
- **Secure Boot on four production nodes.** The mailbox route needs a DKMS
  module and a MOK enrollment; the module private key becomes part of the
  nodes' trusted-boot story, and every kernel bump needs a rebuild. The
  `ansible-sparks` `handoffs/` note already recorded that as a reason not
  to install one.
- **A new always-on control daemon with an asymmetric failure mode.**
  Parking the fans at 0 is a fire-risk bug, not a slow bug. The thread's
  own recipe has to encode "fail hot" three ways (read error, service stop,
  crash) precisely because the EC will not step back in.
- **Unquantified fan wear and noise.** 4,300 rpm continuous is roughly
  double stock; a poster asked about MTBF and got no answer. The 45 %
  → 100 % step also raised that unit's idle draw from ~5 W to ~10 W.
- **Cluster parity.** `host_parity_strict` and `kernel_readiness.py` fail on
  node disagreement, so any firmware or module experiment has to go one
  host at a time, worker before head, with a rollback plan.

## Recommendation: do not implement, hold the EC, wait for NVIDIA

The thread's ask is right — restore the override, fix the curve, document a
setting. None of that is something this cluster should work around, and
none of it addresses a problem this cluster has.

1. **Leave the EC and SoC where they are.** EC `0x03000508` / SoC
   `0x02009b0b` is the shipped pair, and the thread's failures are all on
   mismatched or gated firmware. Do not run `fwupdmgr upgrade` on these
   nodes until
   there is an official fan setting — the update closes a path we have not
   needed so far, for no thermal gain. `fwupd-refresh.timer` is already
   disabled by the `headless` role and fwupd has no automatic upgrade unit,
   so the remaining exposure is a human running the upgrade.
2. **Make that hold explicit and observable.** The cheap version is a note
   in `handoffs/`; the durable version is an assert in `host-baseline`
   alongside the existing cross-node drift check — fail (or warn while
   `host_parity_strict: false`) when the EC is not `0x03000508`, so an OTA
   that takes the new EC is visible in the next play run rather than the
   next thermal incident.
3. **Re-run the thermal baseline after any OTA.** The numbers above are the
   reference: 81 °C all-core, 64–67 °C under 8-way concurrency, 0 µs thermal
   slowdown. Any firmware change that moves those is worth investigating;
   the roles already assert cap integrity (`auto_select=0`,
   `scaling_max_freq=3000000`, `-lgc 2000`, persistence `Enabled`).

If a node ever *does* get hot — an uncapped workload, a 30 °C room, a
different model shape — then the mailbox override is the only lever this
firmware offers, and it should be piloted rather than rolled out.

## What would need to change, if we did pilot it

Design plus validation, in the order it has to happen. Nothing here has
been applied.

**Design**

- One small DKMS module (the recipe already wires
  `christopherowen/dgx-spark-fan-control` v0.1.4)[^3] plus a MOK key
  enrolled on the pilot host only.
- A controller that clamps to a floor of 40, holds 100 % on any read error
  or service stop, and re-asserts the level if something else writes it.
  Model it on post 21's `spark-fans` rather than inventing a new shape.
- Run it as a unit with `Restart=always` and a `ExecStopPost` that pins
  100 %, and never make it depend on the vLLM container's lifecycle.

**Validation gate, before touching serving**

1. Capture the baseline on the pilot node with serving stopped: 15 min at
   fixed GPU clock (`-lgc 250,2000`), 8 concurrent 900-token generations,
   1 Hz samples of all seven ACPI zones plus GPU temp/power/util/clocks and
   tok/s. We have a partial version of this; repeat it on the pilot.
2. Same run with the override at 40 % and at 100 %, same room. Because
   there is no tach on this firmware, the only honest metric is the zone
   delta at matched power.
3. All-core burn (20 spinners, 60 s) with the override on, to confirm the
   CPU-side ceiling responds.
4. Compare `nvidia-smi -q -d PERFORMANCE` thermal-slowdown counters before
   and after; they must stay at 0 µs.
5. Confirm the controller survives `systemctl stop` and a killed PID by
   observing the fans go to 100 % (temperature response, not rpm).
6. Only then restart serving and repeat step 1 with the controller live.

**Blast-radius rules**

- Pilot on a worker (`spark-6d90` or `spark-6d24`), never the head.
- Stop serving deliberately (`bin/stop.sh` from the recipe) before any
  reboot: the container's restart policy is `no`, so it will not come back
  by itself.
- Keep the EC .cab and its sha256 for `--allow-older` rollback; do not cut
  power during the ~30 s EC self-update.
- Keep `host_parity_strict: false` and do not let the pilot host drift into
  a playbook assert that assumes all four are identical.

## What would make the cost/benefit flip

- An official NVIDIA fan setting (UEFI profile, `nvidia-smi`, or a
  documented sysfs knob). Then there is nothing to build, and the fix is a
  playbook task with a clean rollback.
- A workload that puts 70–85 W sustained on each node's GPU instead of
  29–32 W, i.e. dropping TP4 or lifting the 2000 MHz ceiling.
- Ambient above ~28 °C, or a repeat of the idle hot-spot some units show;
  the official operating ambient is 5–30 °C on a 140 W part.[^6]
- A unit that lands on Curve 2 *and* needs to run uncapped — at that point
  the 3,400 rpm ceiling and the 104.8 °C trip stop being comfortable.

Until one of those happens, the numbers say this cluster has more thermal
margin than the fix would buy, and the only irreversible step available is
the one to avoid.

## Sources

[^1]: [NVIDIA Developer Forums — New DGX Spark: fans barely speed up at high temps and can't be adjusted](https://forums.developer.nvidia.com/t/new-dgx-spark-fans-barely-speed-up-at-high-temps-and-cant-be-adjusted-critical-please-open-fan-control/386805) — EC image diff (post 13), dual-curve finding (post 16), the 3.5.8 + ACPI recipe and its fan-speed table (post 21), the eight-unit reproduction (post 34), two-unit load data (post 41), MSI/ASUS differences (posts 39–40)
[^2]: [NVIDIA Developer Forums — DGX Spark fan control](https://forums.developer.nvidia.com/t/380995) — origin of the FF-A mailbox override and the 9000 rpm efficiency point
[^3]: [christopherowen/dgx-spark-fan-control](https://github.com/christopherowen/dgx-spark-fan-control) — the module the recipe's `install-fan-control` installs
[^4]: [Z841973620/dgx-spark-fan-override](https://github.com/Z841973620/dgx-spark-fan-override) — the original `nvfancontrol` module
[^5]: [NVIDIA Developer Forums — fans stop when the screen goes dark](https://forums.developer.nvidia.com/t/378945) — the earlier symptom that led to the same override work
[^6]: [NVIDIA DGX Spark hardware documentation](https://docs.nvidia.com/dgx/dgx-spark/hardware.html) — 140 W TDP, 240 W PSU, 5–30 °C operating ambient
[^7]: [NVIDIA Developer Forums — GPU underclock warning](https://forums.developer.nvidia.com/t/381549) — GPU-temperature-weighted fan on the shared heatsink

Fleet measurements (firmware inventory, ACPI table symbols, thermal sampling,
throttle counters) were taken read-only on 2026-12-01 against
`spark-0f0b`, `spark-6d14`, `spark-6d90` and `spark-6d24` with the existing
`spark-ds41f` serving stack up. No host configuration was changed.
