# Test runs

One entry per game run: the build, the switches, the problem we were looking
at, what we tried and what came of it. Runs are on the test PC in the README
("Tested on") unless they say "second test PC" (a faster NVIDIA card, used to
check whether a result depends on the card). Every run uses the Series S
profile, a 1280x720 window, `VICTORY_RELAY=2` and the base switches below.

Base switches (since b79run1): `VICTORY_CARD_ROOM_FOR_BUFFERS=1`,
`VICTORY_AMBIENT=0.6`, `VICTORY_TEXTURE_BACK=1`, `VICTORY_SETTLE_ROOM=1`,
`VICTORY_RAW_OWN_COPY=1`, `VICTORY_CARD_ROOM_FOR_TARGETS_MB=1536`,
`VICTORY_CARD_FETCH_INFLIGHT=1`; skipped programs `eeed82b877b44b5f`,
`b83629b90cd2b7bc`, `f607780aa8e502d0`, `f133e35efed2a48a`.

Frame numbers are medians over frames with the full scene drawn. "Preparing"
is the CPU work before a frame is submitted (uploads of title memory and
textures); "GPU" is the card's time; "copy-back" is shader writes brought back
to title memory on a separate thread.

## Summary so far

| Problem | What we found | State |
|---|---|---|
| Frame rate (~3-5 fps; 12.6 fps on the VIctory-NVIDIA base, same PC) | Bound by preparing (uploads of ~100-120 MB per frame) plus GPU. Removing barrier waits gave nothing on either PC. Faster copy-back did not raise fps. | Open. Next lever: card-side copy steps (port from VIctory-NVIDIA). |
| Confetti faces / skin noise | Small packed texture levels read past their end into a neighbour (fork #1401). Level-by-level residency removed it but broke other textures and cost speed. A narrow port (b81) removed the garbage tiles; some skin noise still appears while a new copy waits for its upload. | Partly fixed. |
| One-frame black textures | Idle texture copies were let go while the card had room and made again black. The pressure sweep (b74/b76) keeps them. | Better with `VICTORY_TEXTURE_SWEEP_PRESSURE=1`. |
| No mouth / lip animation | Same on other 32-lane NVIDIA cards; 64-lane cards work. Leads: 16-bit face data read as floats (fork #927), or a refused 64-lane program. | Open. |
| Water holes (dark grid-snapped tiles) | Seen on both PCs, with and without the tests. | Open. |
| Vertex spikes (stretched triangles from characters) | Not touched by any change so far. | Open. |
| Six compute programs refused on 32-lane hosts | All 64-lane programs. Fork #1141 (b82, `VICTORY_WAVE_WIDE=last`) makes three of them here (water, tracing tiles, particle visibility) with no device loss. | 3 left (02384a60, 2da4beb3, 6b82bc7d). |

## Runs

### b78run1 (b78, clean baseline)
- Problem: where the per-frame time goes.
- Tried: new diagnostics (relay landings, fill settles).
- Result: 4.8 fps; card-memory copies 147 ms per frame; fills wait on a written range of 174 MiB (the whole heap a view declares). Confetti on faces, no lip sync, a weapon missing in a cutscene.

### b79run1 (b79 + `VICTORY_CARD_FETCH_INFLIGHT=1`)
- Problem: the 147 ms of card-memory copies.
- Tried: fetching pieces inside their flights (an existing switch).
- Result: copy-back 153 -> 64 ms, memory 17.4 -> 13.4 GB, fill settles gone; fps unchanged (~4.5) because copy-back runs beside the submitting thread. Water lighting works; water holes and one-frame see-through water remain. Kept.

### b79 on the second test PC (as shipped, then + `VICTORY_LAND_ECHO=1`)
- Problem: does a faster card change the picture; does skipping re-uploads help.
- Result: ~5.5 fps (about twice the test PC). Land echo skipped ~33 MB per frame of re-uploads but saved no time. Got past the bank robbery. One compute program (`926c46bab3b86bd6`, under-water volumetrics) refused only there.

### b79run2 (`VICTORY_BARRIER_TEST=groups`, timing only)
- Problem: about 800 "wait for every earlier shader write" barriers per frame from the title's barrier groups.
- Tried: leaving them out (unsafe, for timing).
- Result: no gain, GPU time went up; black bars from the missing waits as expected. Lead closed.

### b80run1 and the second test PC (`VICTORY_BARRIER_TEST=indirect`, timing only)
- Problem: two full waits around each of ~3,900 indirect commands per frame.
- Tried: leaving them out (unsafe, for timing).
- Result: no gain on either PC (second PC 5.5 vs 5.8 fps). Lead closed.

### b80run2 and the second test PC (`VICTORY_LEVELS_ON_DEMAND=1`)
- Problem: confetti faces and skin noise.
- Tried: level-by-level texture residency (an existing switch), as a proxy for fork #1401.
- Result: confetti gone on both PCs (cause found), but garbage-tile surfaces, black forearms and ~3.2 fps. Not a fix.

### b81run1 (b81 + `VICTORY_PACKED_LEVELS=1`)
- Problem: the same, narrowly.
- Tried: hand port of fork #1401: textures another texture starts inside are read only up to it.
- Result: no garbage tiles, faces mostly clean, fewer black pops; skin and hair noise on some characters comes and goes. Kept.

### b81run2 (b81 + `VICTORY_PACKED_LEVELS=1` + `VICTORY_TEXTURE_SWEEP_PRESSURE=1`)
- Problem: one-frame black textures and the skin noise that comes and goes.
- Tried: the pressure sweep (oldest idle copies go first, only past 75% of the card budget).
- Result: 3.4 fps; fewer one-frame black pops, textures stay; skin noise still appears until a new copy's upload lands; vertex spikes unchanged. Kept.

### b82run1 (b82 + `VICTORY_PACKED_LEVELS=1` + `VICTORY_TEXTURE_SWEEP_PRESSURE=1` + `VICTORY_WAVE_WIDE=last`)
- Problem: six 64-lane compute programs refused by the card on a 32-lane host.
- Tried: fork PR #1141, the wave-wide form as a last resort (security-reviewed before use).
- Result: refused 6 -> 3 (a10179ab water, 2cc4c197 tracing tiles, 369cbe90 particle visibility now made); no device loss. New translator hash, so a cold shader cache this run (frame numbers not comparable). Lip sync still missing; skin-noise bands still seen early. Kept.

### nvrun1 (comparison: VIctory-NVIDIA main e1f2eb604, unchanged, diagnostics build, its own launcher defaults)
- Problem: is our base the reason for the low frame rate?
- Tried: the VIctory-NVIDIA tree as its users run it (card-side copy steps, upload ahead, texture pool and ~45 other launcher settings), same PC, same profile, same scene; reviewed for security before it was built.
- Result: 12.6 fps (80 ms per frame, preparing 54 ms, copies 27 ms / 49 MB) against 3.4 fps (305 ms, preparing 132 ms) for our b81; no refused programs; lip sync works. Next: move this fork onto that base and keep only our fixes it lacks.

## Next- A same-scene comparison with the VIctory-NVIDIA tree, then possibly moving this fork onto that base.
- A build without diagnostics, to measure the true frame rate.
- A test for the water holes (every submission settled before the next).
- Card-side copy steps (VIctory-NVIDIA) for the upload cost; the face-data fix (fork #927) for lip sync.
