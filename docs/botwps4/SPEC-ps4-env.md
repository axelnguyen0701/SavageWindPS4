# Spec: ps4-env — Savage Wind PS4 toolchain proven on real hardware

Status: DRAFT (rewritten) — awaiting owner approval. Depends on: nothing. First build target.

## Objective

Prove the complete PC→PS4 path using the real project's own test build: the Savage Wind PS4
**runtime-only** package. It contains no game code at all — on the console it exercises exactly what
the full port needs and logs the results:

- guest-memory fault handling (the "pretend Switch memory" layer)
- Vulkan through Mesa RADV running on the PS4's own GPU — the screen clears in a cycling color
- pad input — the color follows the left stick, face buttons and Options are logged
- everything written to `/data/savagewind/savagewind.log`

Why this and not a toy OpenOrbis sample: it tests the actual stack the BOTW port runs on, it needs
**no game dump**, and it has never been confirmed on a PS4 Pro — every published number is base PS4.

## Prerequisites

- PS4 Pro on 10.01 with GoldHEN working (owner has this; confirm the GoldHEN version).
- Linux host: `cmake`, `ninja`, `git`, `curl`; `nasm` optional (FFmpeg assembly).
- The **TriAevum PS4** toolchain (`coccofresco/TriAevum`, 776★, real and active): PacBrew OpenOrbis
  SDK, libc++ 21 / glslang sysroot, Mesa 26.0.8 RADV tree, patched DolphinPS4. Used read-only;
  `ps4/env.sh` points at it (`PS4_VK_ROOT`).

## Steps

1. Clone `dsxmello/SavageWindPS4` branch `ps4` on the Linux host (outside this repo, gitignored).
2. Set up the TriAevum PS4 toolchain.
3. `ps4/build.sh` — builds SDL3, FFmpeg, volk and Mesa deps when missing, then the runtime-only eboot.
4. `ps4/package.sh 00.01` → fake PKG (`IV0000-SVWD00001_00-SAVAGEWIND000000.pkg`).
5. Owner-hand steps (documented, never automated): install the PKG via GoldHEN's Package Installer
   with the console in flight mode, launch from the XMB, watch the cycling color respond to the
   left stick, press Options to end, retrieve the log.
6. Write `docs/runbooks/ps4-env.md`: exact commands, the GoldHEN version, every failure hit.
   Expect friction — this toolchain is weeks-old scene software; record what fights us.
7. Fallback if blocked: a plain OpenOrbis sample to prove the packaging loop, then return to this.

## Verification

- [ ] Runtime-only PKG builds on the Linux host using only commands recorded in the runbook
- [ ] Installs via GoldHEN without error on the Pro
- [ ] Owner sees the cycling color and stick/button response on the TV
- [ ] Log retrieved; runbook written so a second person could repeat it unaided
- [ ] Bonus recorded: first-ever Savage Wind PS4 data point on a Pro

## Boundaries

- The runtime-only build contains no game code; nothing copyrighted enters the repo or the build.
- Console-side steps are owner-hand only; flight mode throughout; no PSN login while jailbroken.
- Nothing built here is redistributed, ever.
