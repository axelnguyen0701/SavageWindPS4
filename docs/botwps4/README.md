# botwps4 — planning and research (by REA)

Working notes for porting **Savage Wind (BOTW recomp) to a jailbroken PS4 Pro**, added by REA on a
planning branch. Nothing here contains game files, keys, or built packages — it is research and
specification only, and everything it describes requires your own legally obtained copy of the game.

Read in this order:

| File | What it is |
|---|---|
| [`01-research.md`](01-research.md) | Verified landscape research: every route to BOTW-on-PS4, ranked, with sources |
| [`02-capability-map.md`](02-capability-map.md) | The modules and build order for the whole project |
| [`SPEC.md`](SPEC.md) | Project-level spec: goals, target hardware, boundaries, success criteria |
| [`SPEC-ps4-env.md`](SPEC-ps4-env.md) | First build target: the runtime-only package (no game code), proven on a Pro |
| [`SPEC-source-dump.md`](SPEC-source-dump.md) | Getting the owner's own 1.9.0 dump running through Savage Wind on PC |

Facts that shaped the plan:

- The PC→PS4 port already exists (this repo's `ps4` branch) — we reproduce it, then improve it.
- Every published performance number is from a **base** PS4; a Pro has never been tested.
- A runtime-only build mode exists (`ps4/no_game.c`) that needs no game dump — work can start
  before any dumping question is settled.
- The recomp emits portable C SIMD x86-64, which is how it runs on the Jaguar CPU at all; tuning
  that path is the real perf work, alongside the port's own quoted targets.
