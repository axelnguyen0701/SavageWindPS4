# Spec: source-dump — owner's own Switch dump, usable by Savage Wind on PC

Status: DRAFT — awaiting owner approval. Depends on: nothing (parallel with `ps4-env`).
**Blocked on Open Question 1: is the owner's Switch RCM-hackable or already modded?**

## Objective

The owner's own BOTW (Switch, updated to 1.9.0) dumped, decrypted, verified, and running through
Savage Wind on the PC. No downloads, no borrowed files — the game's files come from the owner's
own console and copy.

Savage Wind requires the 1.9.0 update (Feb 2026). The 1.5.0 build is optional extra credit: it is
the version `zeldaret/botw` decompiles, so it makes the study material line up function-for-function.

## Prerequisites

- Owner's Switch, hackable: original unpatched units are RCM-hackable (jig + Hekate + Atmosphère);
  patched units, Lite, OLED and Switch 2 have no equivalent public path — this must be confirmed
  before anything else in this module.
- Owner's BOTW copy on that Switch, updated to 1.9.0.

## Steps

1. Confirm Switch hackability (owner check: model/serial, or "already modded").
2. Mod the Switch if needed: RCM jig, Hekate, Atmosphère SD setup. Owner-hand steps, documented.
3. Dump on the console: game (NSP/XCI) and keys via the standard homebrew dumpers. Owner-hand.
4. On the Linux host: verify and extract with hactool-equivalent tooling → ExeFS/RomFS.
5. Lay out the dump per Savage Wind's expected directory structure and run its setup process.
6. Playtest on PC: reach the Great Plateau, make a save, reload it.
7. Optional: repeat for 1.5.0 if the owner's update history allows getting that dump.
8. Write `docs/runbooks/source-dump.md`.

## Verification

- [ ] Dump extracted cleanly on the Linux host (no missing sections)
- [ ] Savage Wind setup accepts the dump and builds
- [ ] BOTW reaches the Great Plateau on the PC with sound, and saving works
- [ ] Dump and keys stored outside the repo; repo stays clean (checked with a grep for any
      game-content path ever referenced in tracked files)

## Boundaries

- Dumps, keys, decrypted content live outside this repo in a dedicated non-git directory.
- Never uploaded anywhere, never committed, never pasted into any tool that phones home.
- Only the owner's own console and own copy; no "helper" downloads of anyone else's dump.
- The modding steps touch the owner's Switch — owner-hand only, runbook documents each.
