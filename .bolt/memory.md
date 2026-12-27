# Project memory

## Product intent & audience

- Project: fixes/patches to flsynclient (touchpad settings GUI) for EasyOS.
- Upstream lineage: Matteo Lucarelli's flsynclient 0.6 → robwoj44's locale/internationalization changes (2015) → EasyOS package `flsynclient-0.6-patched3` → user's own corrections.
- Key stakeholder: Barry Kauler (EasyOS maintainer/developer) requested patch files of the user's changes.

## Brand personality & voice

- (Nothing inferred yet.)

## Visual design & UX direction

- (Nothing inferred — patch/source work only; no UI changes made.)

## Decisions, constraints & rationale

- Original pre-correction sources were not stored separately; patches were reconstructed by diffing against the pristine upstream base.
- Base identified as EasyOS's own source archive `flsynclient-0.6-patched3.tar.bz2` (found on ibiblio mirror) — matched the project base exactly; PET package (`flsynclient-0.6-patched3-excalibur.pet`) contains only a binary, no sources.
- Only `main.c` and `UImain.c` were modified; UI header files and Makefile are unchanged, so no patches needed for them.
- Delivered three patch files in the project folder: `flsynclient-main.patch`, `flsynclient-UImain.patch`, and a combined `flsynclient-0.6-patched3-fixes.patch`.
- Patch paths normalized to standard `a/ b/` format; patches apply cleanly via `patch -p1 < <file>` inside the source directory and reproduce the corrected files exactly.
- Changelog updated with a note about the patches.
- Project files are also kept in a GitHub repo; its initial commit already contained corrected files, so repo history alone couldn't yield the diff — hence the external base-source approach.

## Open questions & assumptions

- Assumed the EasyOS `flsynclient-0.6-patched3` source is exactly the base Barry uses — confirmed by clean diff match but not yet confirmed by Barry himself.
- Whether Barry wants future changes delivered as patches from the start (worth asking to avoid reconstruction work next time).
- Consider: store pristine upstream sources alongside local changes going forward to make patch generation trivial.