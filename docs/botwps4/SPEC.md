# Spec: botwps4 — BOTW on PS4 (project level)

Status: DRAFT — awaiting owner approval. Research basis: `docs/research/RESEARCH-switch-to-ps4.md`.

## Objective

Two goals, equally weighted:

1. **Understand.** The owner can explain, end to end, how a shipped Switch game becomes a native
   x86-64 binary: dumping, static recompilation, NVN→Vulkan replay, and the PS4 packaging path.
2. **Build.** BOTW runs on the owner's PS4 Pro. First via the Cemu-based quick win, then via the
   Savage Wind recomp — the real target.

Owner has both goals on record and owns BOTW on every platform. Every route below uses the owner's
own copies only.

## Target hardware (confirmed by owner)

| | Value |
|---|---|
| Console | PS4 Pro, already jailbroken |
| Firmware | 10.01 |
| Homebrew enabler | GoldHEN (browser exploit, re-run each boot — no persistent CFW exists) |
| CPU | 8× Jaguar @ 2.1 GHz, x86-64, **AVX but no AVX2, no FMA** |
| GPU | AMD Gladius, 36 CU — the existing PS4 recomp port was tested on the 18-CU base model only |
| Usable app memory | ~4.5–5 GB |

Firmware 10.01 is comfortably inside the settled exploit range (GoldHEN supports through 11.00).

## Approach (from research, ranked)

1. `quick-win` — BOTW via **Crema** (Cemu packaged for PS4). Gets a working game early; doubles as
   install-pipeline practice. Expected: 20–24 fps.
2. `ps4-recomp` — build on **dsxmello/SavageWindPS4's `ps4` branch**, which already ports Savage Wind
   (Switch 1.9.0 → native x86-64) to the PS4: PacBrew/OpenOrbis-style toolchain, Vulkan through Mesa
   RADV running on the console's own GPU, SDL3 pads and audio. We do not pioneer this — we reproduce
   it, verify it on the Pro (every published number is base PS4), then improve it.
   Correction to the earlier research framing: the AVX2/FMA wall I flagged is crossed by design —
   the recomp emits a "portable C SIMD" x86-64 mode for exactly this case. Our real work is
   verifying and tuning that path, the port's own quoted perf targets, and its open compat gaps.
3. Study material along the way: Savage Wind's own code and docs; the PS4 branch's runtime layer;
   `zeldaret/botw` function names as symbols; Wii U copy as a readability cross-reference only.

Out of scope: decompilation work, Switch emulators on PS4, engine rebuilds, anything distributed.

## Module specs (in dependency order)

| Module | Spec | Status |
|---|---|---|
| `ps4-env` | `SPEC-ps4-env.md` | rewritten around the Savage Wind runtime-only package |
| `source-dump` | `SPEC-source-dump.md` | written; runs parallel, no longer blocks the start |
| `recomp-study` | `SPEC-recomp-study.md` | after `source-dump` |
| `quick-win` | `SPEC-quick-win.md` | after `ps4-env` |
| `simd-tune` | `SPEC-simd-tune.md` | after `recomp-study` + `ps4-env` (was `avx-port`) |
| `ps4-recomp` | `SPEC-ps4-recomp.md` | after `simd-tune` |

Later specs are written when their dependencies complete, not now — their content depends on what
the earlier modules learn.

## Project structure

```
docs/research/   → verified research (done)
docs/runbooks/   → per-module step-by-step records of what actually worked
tools/           → build scripts for the PC-side pipeline
external/        → gitignored: cloned upstream repos (Savage Wind, toolchain)
dumps/           → NEVER created: game dumps and keys live outside the repo, full stop
```

## Boundaries

- **Always:** build only from the owner's own dumps; verify every stage on real hardware before
  calling it done; write what actually happened into `docs/runbooks/`, including failures.
- **Ask first:** installing new tools on the host; anything that writes to the consoles beyond the
  documented steps; changing any module's scope.
- **Never:** commit or upload keys, dumps, decrypted game files, or built packages; distribute
  anything derived from the game; let the PS4 go online in a jailbroken state (flight mode during
  install steps); push any of this repo public.

## Success criteria

1. `quick-win`: owner confirms BOTW boots and is playable on the PS4 Pro via Crema.
2. `source-dump`: Savage Wind runs on the PC from the owner's dump and reaches the Great Plateau.
3. `simd-tune`: the generated code's portable SIMD path is understood, measured on the console, and
   at least one tuning change lands with a before/after number.
4. `ps4-recomp`: BOTW boots on the PS4 Pro natively via the recomp.
5. `recomp-study`: a written doc the owner can follow to explain the whole pipeline to someone else.

## Open questions

1. Is the owner's Switch an original unpatched unit (RCM-hackable), or already modded? — blocks
   `source-dump` **only**; the runtime-only package needs no dump, so work starts regardless.
2. Which BOTW copies physically: Switch cartridge version, eShop, and is the console updated to 1.9.0
   (the Feb 2026 update Savage Wind requires)?
3. Build machine: the Linux host (where I can drive everything directly) or the owner's Mac?
   Savage Wind supports both; the OpenOrbis toolchain is Linux-native, so Linux host is proposed.
