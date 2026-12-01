# Capability Map — botwps4 (DRAFT, pending owner approval)

Goal: BOTW running on the owner's PS4, with the owner understanding every layer of how it happens.
Owner has their own copy of every version (Switch, Wii U), so all routes are legally sourced.

| Module id | Responsibility | Depends on |
|---|---|---|
| `ps4-env` | Build the Savage Wind PS4 **runtime-only** package (no game code) and run it on the console — proves the real toolchain and graphics stack, and unblocks the start before the Switch question is settled | — |
| `source-dump` | Own Switch 1.5.0 and 1.9.0 dumps decrypted to RomFS/ExeFS on the PC, usable by Savage Wind | — |
| `recomp-study` | Savage Wind / LAS Recomp running on the PC from the owner's dump; written understanding of its runtime architecture (recompiler, NVN→Vulkan layer, shader pipeline) | `source-dump` |
| `quick-win` | BOTW playable on the PS4 via Crema (Cemu as a PS4 package) — the "have it now" deliverable while the real work proceeds | `ps4-env` |
| `simd-tune` | Verify what Savage Wind's "portable C SIMD" x86-64 mode actually does on Jaguar (no AVX2/FMA), and tune it | `recomp-study`, `ps4-env` |
| `ps4-recomp` | Build on dsxmello/SavageWindPS4 `ps4` branch with the owner's dump — BOTW booting natively on the Pro, plus Pro-side tuning the scene has never done | `simd-tune`, `ps4-env` |

Build order:

```
ps4-env ─┬─→ quick-win ──────────────→ (playable BOTW early)
         │
source-dump ─→ recomp-study ─→ simd-tune ─→ ps4-recomp
```

`ps4-env` and `source-dump` are independent and can run in parallel. `quick-win` is deliberately
early: it gives a working game on the console while the harder modules proceed, and doubles as
practice for the PS4 install pipeline.

Not in scope (per research): decompilation, Switch emulators on PS4, engine rebuilds.
