# Research: getting Breath of the Wild running on a PS4

Status: research complete, approach not yet chosen. Nothing here has been built.
Date of sources: 2026-12-01. Every repo claim below was read live from the GitHub API or the
project's own file, not recalled.

---

## 1. The question

Get *Breath of the Wild* (or any comparable Switch-era Nintendo title) running on a PS4.

The owner's constraint: the source build does not have to be the Switch version. Wii U, or anything
else, is acceptable. Rank every approach.

---

## 2. What "a Switch game on a PS4" actually means

Three pipelines get conflated in every discussion. Naming them correctly is most of the work.

| Pipeline | What happens | Runs on PS4? |
|---|---|---|
| **Static recompilation** | The shipped ARM64 binary is translated ahead of time into C, compiled for x86-64, and its graphics calls replayed on Vulkan | **Yes — this is the only thing that works** |
| **Emulation** | A Switch/Wii U emulator compiled for PS4 | Exists, far too slow |
| **Decompilation / engine rebuild** | Recover source, rebuild for the new platform | Does not exist in any usable form |

Almost nothing in this field is a "port" in the normal software-engineering sense.

---

## 3. Verified state of the art on PS4

| Project | Source | Method | Reported result |
|---|---|---|---|
| `dsxmello/SavageWindPS4` | BOTW Switch 1.9.0 | Recomp of Savage Wind, OpenOrbis + RADV | Shrine ~43 fps, Great Plateau ~28, Kakariko 21–23 |
| `iHaiDeeZ/BOTW` | BOTW Switch 1.6.0 | Recomp, NVN replayed on Vulkan | Boots, plays, ~9 fps outdoors |
| `iHaiDeeZ/Crema` | Wii U | Cemu packaged as a PS4 fake PKG | BOTW 20–24 fps, "playable" |
| `iHaiDeeZ/SMW` | Mario Wonder | Recomp | Courses ~30 fps, menus 60 |
| `iHaiDeeZ/SSBU` | Smash Ultimate 13.0.2 | Recomp of WindowSmash | Menus 60, most stages 60 with dips |
| `iHaiDeeZ/TOTK-PS4` | Tears of the Kingdom | Recomp | 2–10 fps, abandoned at v00.72 |
| `alechurri/nx-on-orbis` | Switch | Eden (yuzu fork) emulator | MK8D races 13–16 fps, colour bug, project closed |

Enabling infrastructure: `OpenOrbis/OpenOrbis-PS4-Toolchain` (742★), `orbis-ports/mesa-ps4` (RADV on
the PS4 GPU), `GoldHEN/GoldHEN` (3.4k★), `PS4-OpenGNM/opengnm-stack`.

**Four Switch titles run natively on retail PS4 hardware as of late 2026.** Two at a usable frame rate.
All from roughly three people, all since October 2026, none distributed as packages — every one is built
locally from your own dump.

---

## 4. Which source build to use

| | Switch | Wii U | "PC" |
|---|---|---|---|
| CPU | ARM64 (A57), little-endian | PowerPC, **big-endian** | x86-64 — **does not exist** |
| GPU | NVIDIA Maxwell / NVN | AMD Latte = **TeraScale 2** / GX2 | — |
| Decomp | `zeldaret/botw`, 2,516★, **34.9% of functions** | **None** (one 2★ repo, 2 weeks old) | — |
| Recomp | `Revivedx/SavageWindRecomp`, 5,460★, full game claimed | `CafeRecomp`, 49★, ~12% | — |
| Asset tools | Switch Toolbox, UKMM, oead — mature | Same tools, plus endian swaps and split textures | — |

**Verdict: Switch 1.5.0**, with Wii U kept only as a readability and Cemu-oracle reference.

Reasons, in order: only the Switch build has any code knowledge (34.9% of functions, named and typed);
only the Switch build has a working native pipeline (Savage Wind); and little-endian matches the x86-64
target, so an entire class of silent endian corruption disappears from the asset path.

The tempting counter-argument — that Wii U's GPU is AMD so it's closer to the PS4 — is false. Latte is
TeraScale 2, two generations before the PS4's GCN, with no compute. Maxwell is the closer feature match.
Both renderers have to be replaced anyway, so the GPU is a wash.

No official PC build of BOTW has ever existed. "PC version" means Cemu, or a recomp.

---

## 5. The routes, ranked

### Rank 1 — Static recompilation → PS4. Expert, and the only route with working results.

Recompiler translates ARM64 → C++ (BelmanteGu's recompiler, `LASRecomp` as the documented toolchain,
5,460★ Savage Wind as the reference BOTW build), then compiles that for x86-64. NVN graphics calls are
replayed through Vulkan on a RADV port for the PS4 GPU. Per-title work: function-boundary recovery, NEON→SSE
mapping, NVN→Vulkan semantics, shader translation.

Blocker: **not** the translation. It's the PS4's Jaguar CPU throughput and the shader/compat gaps.

### Rank 2 — Cemu (Wii U build) packaged for PS4. Moderate, already done.

`iHaiDeeZ/Crema` takes the mature Wii U emulator and ships it as a PS4 package. BOTW at 20–24 fps.
Cheapest path to a playable-ish game, and it is a *finished* piece of work rather than a research project.
Ceiling is the same CPU wall.

### Rank 3 — PS4 Linux, then run an x86-64 build. Moderate setup, but does not solve the problem.

Genuinely healthy in late 2026: `blue0x1/ps4-multiboot` (64★, Nov 2026) ships patched Mesa giving OpenGL 4.5
and Vulkan 1.3 on the PS4 GPU; loader covers firmware 5.05–14.02; install is jailbreak, FTP four files,
pick a distro from a menu, non-destructive. Cemu under PS4 Linux gets BOTW 17–30 fps; Yuzu gets the Switch
build 8–14 fps.

Blocker: it changes the API, not the arithmetic. Same silicon, same speeds.

### Rank 4 — Engine rebuild from extracted assets. Practically impossible for BOTW.

BOTW runs on Nintendo's custom **KingSystem** engine, not Unity or Unreal. Renderer only speaks NVN/GX2;
physics is licensed Havok; audio/FX/UI are NintendoWare. There is no asset-import path to any hobbyist engine.
For the Unity/Unreal Switch titles generally, PS4 export requires Sony's licensed devkit and the original
project, neither of which exists outside the publisher.

### Rank 5 — Decompilation → native PS4 port. Not a route; a multi-decade one.

`zeldaret/botw` is 34.9% of 113,491 functions (20.8% by bytes), produces no runnable executable, and states
that porting is an explicit non-goal. Its real value to this project is its function-name list, which
recompilers feed in as symbols.

Honest estimate for a from-scratch native port: tens of person-years.

### Rank 6 — Switch emulator on PS4. Dead.

`alechurri/nx-on-orbis` and its descendants exist and run at 13–16 fps with a colour bug. The author's own
README says it is not a way to play Switch games. This is a tech demo.

---

## 6. The actual wall

The GPU is not the problem. Every project reports it half-idle. Two things bind:

1. **Single-core CPU.** PS4's Jaguar is 1.6 GHz (2.1 on Pro), roughly Pentium-4-class per core. Replaying
   thousands of draw calls per frame at tens of microseconds each is what eats the budget.
2. **Instruction set.** The recompiled-code runtimes are built for **x86-64 with AVX2 and FMA** — LAS Recomp
   states these as minimum requirements. **Jaguar has AVX but not AVX2 and not FMA.** Any recomp runtime
   has to be ported down to a pre-AVX2 target before it will run at all on a PS4.

Consequence for expectations: a locked 30 fps is the credible ceiling. 60 fps is not achievable on this console.

---

## 7. Where the real work is available

Ranked by how much is genuinely open, given the existing projects:

1. **The AVX2/FMA problem.** Making a recomp runtime run correctly on a CPU without AVX2 or FMA is a
   concrete, bounded, unsolved-in-public engineering problem that every PS4 recomp project hits. It also
   applies to the whole class of Switch→low-power-x86 ports, not just BOTW.
2. **Compatibility gaps in the PS4 recomp runtime.** Missing movies, loading-screen images, and a handful
   of effect vertex shaders are listed as open items on the public BOTW PS4 port.
3. **Performance work.** Draw-call translation cost (5 µs → 2 µs per draw is the quoted target), PGO and
   ThinLTO tuned for Jaguar (documented as worth ~12%).
4. **Portal 2 on PS4** via `nillerusr/source-engine` — a real gap in an otherwise-covered engine, and a
   tractable one because the engine is open source and the PS4 platform layer already exists.

---

## 8. Open questions for the owner

1. Study/understand the pipeline, or contribute to a working build? The specs differ completely.
2. What hardware is on hand — base PS4, Pro, firmware version, and is it already jailbroken?
3. Is there a Switch or Wii U to dump from? Every route requires your own copy of the game.
