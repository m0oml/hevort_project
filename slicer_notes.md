# HevORT — slicer notes

Consolidated 19/09/2026 from the Claude session memory of
`/home/trev/.config/preFlight`. **This file is authoritative** for slicer work;
the memory files under
`~/.claude/projects/-home-trev-hevort-project/memory/` are short guardrails that
point back here.

## Which slicer

The HevORT is sliced in **preFlight** — preflight3d.com, a PrusaSlicer fork,
built from source, **v1.4.1** (`db7ae92`, installed 11/10/2026; was
1.4.0 `7561ccf` 26/09/2026, 1.3.0 `f74dc69` before that). Not OrcaSlicer.

OrcaSlicer 2.4.2 is installed as well but drives Trev's *other* machines (Voron,
Saladfork). A request for "a slicer profile" on this machine is ambiguous and has
already gone the wrong way once — **go to preFlight unless Orca is named.**

## Where things are — all on the WORKSTATION, not the Pi

Slicing happens entirely on this workstation. The Pi has no slicer, no presets
and no source (verified 19/09/2026).

```
~/preFlight-1.4.1-run/        ACTIVE preFlight 1.4.1 (src/preflight + python/ + resources/, 421M)
~/.local/bin/preflight        -> ~/preFlight-1.4.1-run/src/preflight
~/.local/bin/preflight-1.3.0  -> ~/preFlight/build/src/preflight   (rollback)
~/preFlight/                  v1.3.0 source + build tree (13G) - old, kept for rollback
~/.config/preFlight/          LIVE presets — the single source of truth
~/hevort_project/slicer_brief.txt   machine spec (current, 15/09/2026)
~/appimage/orca               OrcaSlicer 2.4.2 AppImage
~/.config/OrcaSlicer/user/default/   active Orca user dir
```

`~/.config/OrcaSlicer/user/` also holds `7eb55bcf-*` and `2062991811` — both
**stale**. `default/` is the live one.

`~/hevort_project/preFlight/` is a second, *unbuilt* checkout of the same commit
that came over from the Pi with the rest of the project. `~/preFlight` is the
real one. Do not confuse them.

`~/hevort_project/filament_preflight/` is a snapshot from 01/09/2026 and has
drifted ~144 lines per file from the live presets. It is history, not config.
Read `~/.config/preFlight/` for current values.

## Preset naming — the prefix is the printer

In `~/.config/preFlight`, the leading word of a preset filename is the physical
printer it belongs to. **HevORT and Saladfork are different machines.**

"All the HevORT filament profiles" means the `HevORT *.ini` files *only*, even
where the same material exists under the other prefix — both
`HevORT Qidi ABS-GF25.ini` and `Saladfork Qidi ABS-GF25.ini` exist.

Scope bulk edits by the prefix named; **never fan a change out to another
printer's presets without asking.**

Current set: printer `HevORT 0.6`; prints `HevORT 0.20/0.25/0.30/0.35mm`;
filaments `HevORT <material>`; physical printer `Hevort` -> `hevort.local`.

## Presets ↔ machine

Rebuilt from the **13/09/2026** brief. `config.g` on the Pi is authoritative
where the two disagree.

- `autoemit_temperature_commands=0` — `printstart.g` owns all heating.
- Chamber via `M98 P"0:/macros/chamber_heat.g"` before `G28`.
  Chamber off at end of print.
- `G29 S1` commented out pending a re-mesh.

> **The presets predate the brief they cite.** `slicer_brief.txt` was updated
> 15/09/2026 and contradicts the assumptions the presets were built on. The
> stale copy at `~/Downloads/` was deleted 19/09/2026; the current one is
> `~/hevort_project/slicer_brief.txt` (identical to `/opt/dsf/sd/sys/`'s, which
> Trev keeps there for easy retrieval). What changed:
>
> | Preset assumption (13/09) | Actual (15/09) |
> |---|---|
> | E steps UNCALIBRATED, `M92 E420` | **CALIBRATED `M92 E536`**, extruder 600mA |
> | bed controlled off mat sensor S2 | **controlled off SLAB RTD S5** — slicer bed temp *is* granite temp (see limits below) |
> | chamber "ASK TREV, do not exceed 75°C" | **no ceiling, hotter is better**; prints at 60°C |
> | — | fed 50 mm³/s at 220°C without skipping, but melt limit unmeasured: **keep max volumetric ≤ ~40 mm³/s** |
>
> **Bed temperature limits — from `config.g`, 19/09/2026.** The 15/09 brief is
> WRONG on these (it says mat soft 165 / hard 180); `config.g` is authoritative:
>
> ```
> M143 H0 P0 T5 S150 A0   ; SLAB (RTD S5) 150C — A0 LATCHES a heater fault
> M143 H0 P1 T2 S180 A2   ; mat soft 180C — A2 clamps PWM to 0, self-recovering
> M143 H0 P2 T2 S205 A0   ; mat hard  205C — A0 latches a heater fault
> ```
>
> The mat itself is rated 210°C, so 205 is the hard stop with margin. The
> binding constraint for the slicer is the **slab at 150** — that is the sensor
> the heater runs off, so a bed target at or above it faults the heater and
> needs `M562 P0` to clear. **Max settable bed ~140°C** (150 minus working
> margin). Trev prints at **105°C**. The earlier "keep to ~110" was the print
> temperature mistaken for a ceiling — it is not one.

> Pressure advance is MEASURED, not a starting point: **0.02**, found 21/09/2026
> via Ellis' pattern method, run in Orca (see `print_tuning_guide.txt` line
> 1023). Supersedes the earlier 0.03 coupled-tuning guess — that number was
> never actually measured on a print. Set live on the machine and in both the
> preFlight and Orca ABS filament profiles the same day.
>
> Order of work is PA, then flow (EM), then retraction — per Ellis' own stated
> prerequisites (`extrusion_multiplier.html`: "you should tune pressure advance
> first"), not the reverse as this file previously said. PA affects how the EM
> test cubes' walls look, so it has to be settled first.
>
> Extrusion multiplier: **0.97**, found 21/09/2026 via Orca's built-in Flow Rate
> calibration plate (11 objects, ±0.05 around the old 0.98 guess) — supersedes
> the coupled-tuning guess, same as PA. Set in both the Orca and preFlight ABS
> filament profiles. Unlike PA, this one is flagged PENDING a confirmation
> print in preFlight itself before being trusted fully — Ellis notes different
> slicers can compute flow differently, so a value measured in Orca isn't
> guaranteed to be exactly right in preFlight. Retraction is still a starting
> point, the remaining item.

## Extruder limits are coupled to pressure advance

On RRF the extruder limits are **not independent**. RRF applies the PA
correction as an instantaneous velocity step of `M572 S × M201 E`, so per
`gcodes.txt`:

```
max M201 E = (M566 E in mm/s) / (M572 S in seconds)
```

Set at PA 0.03 (19/09/2026), still valid unchanged now PA is measured at 0.02
(21/09/2026) — the constraint only got looser (`60 mm/s ÷ 0.02s = 3000` max
`M201 E`, vs the `2000` actually in use), so nothing here needed to move:
`M201 E2000` / `M566 E3600` (60 mm/s) / `M203 E6000` (100 mm/s — ~18 mm/s
steady at 44 mm³/s, plus the 60 mm/s PA step, plus margin).

Two consequences that are easy to miss:

- Raising `M201 E` without raising `M566 E` silently clips the PA correction.
  Raising it without raising `M203 E` clips it too — the PA spike sits **on top
  of** the steady feed rate, not instead of it.
- Retraction is **acceleration**-limited, not speed-limited: over a 0.3 mm
  retract the peak is `sqrt(M201 E × 0.3)` — 8.7 mm/s at E250, 24.5 mm/s at
  E2000. `M207 F` was never being reached, so retraction behaviour changes
  whenever `M201 E` moves.

**Whenever PA changes, recompute all three.** PA 0.05 caps `M201 E` at 1200
unless `M566 E` rises with it. This bit once already: `M566 E300` was
recommended alongside `M201 E2000` after correctly identifying a 60 mm/s PA
step — an incoherent pair that would have capped effective acceleration at
167 mm/s², *worse* than the E250 it replaced. Trev caught it from `gcodes.txt`.

## preFlight quirks

(1.4.0: the CLI now **exits 0** after slicing — the 1.3.0 segfault-on-exit below was not
seen again. The `bed_temperature_extruder=0` crash was not retested.)

- The CLI **segfaults on exit** after writing the G-code. Harmless — check the
  output file exists rather than trusting the exit status.
- It **crashes before export** if a print preset has `bed_temperature_extruder=0`
  or `wipe_tower_extruder=0`.

## The Orca conversion (18/09/2026)

The preFlight presets were also converted to Orca 2.4.2, living in
`~/.config/OrcaSlicer/user/default/`: machine `HevORT 0.6` (inherits
`MyRRF 0.4 nozzle`), processes `HevORT 0.20/0.25/0.30/0.35mm`, filaments
`HevORT <material>`.

**preFlight remains primary — the Orca set is a conversion, not a re-tune.**

- Any Orca process or filament preset for this machine must list **both**
  `HevORT 0.6` and `MyRRF 0.4 nozzle` in `compatible_printers`, or Orca rejects
  it as "process not compatible with printer".
- Orca has no `autoemit_temperature_commands`, so the `M140 S0` / `M104 S0`
  suppression in the start block is what keeps `printstart.g` owning all heating.

## Part cooling — ABS and ASA (24/09/2026)

The CPAP (fan 1, `X1`, no firmware cap) was over-cooling ABS/ASA: the profiles
ran 10–100% and ramped to full when a layer took under 30 s, which every small
calibration part does. Ellis (`cooling_and_layer_times.html`) wants ABS cooled
in a hot chamber but at a **constant** speed — his 40–80% figures are for a
5015 blower, and a CPAP moves far more air.

Set in preFlight and Orca, ABS and ASA only: fan **30% constant** (min = max),
bridges/overhangs **50%**, first 3 layers off (unchanged), minimum layer time
**15 s** (was 3). STARTING POINTS, not measured — adjust in 10% steps by
layer adhesion, cracking and warp. Other materials untouched.

## Bed compensation is now meshed per print (25/09/2026)

`printstart.g` meshes the bed itself when the slicer sends a first-layer
footprint (`L/F/W/D`, which both slicers already pass), over just the part's
area at the temperature the print runs at — see `project_notes.txt`. A hand-sent
`M98` with no footprint meshes the whole bed; nothing loads the named heightmaps
any more.

The Orca machine profile briefly bypassed `printstart.g` (and the map) on
25/09/2026 for a no-map test; **reverted the same day** to the standard one-line
`M98 P"0:/sys/printstart.g" B.. C.. T.. L.. F.. W.. D..` call.

Orca's `{ }` placeholder syntax collides with RRF meta-command expressions, so
never inline RRF logic in a slicer start block — keep it in `printstart.g`.

## preFlight 1.4.0 — built on trev-pc, installed on both machines (26/09/2026)

New engine (Luminary replaces libslic3r). **Checked against 1.3.0 with the live
HevORT profiles, four parts (40mm cube, cpap mount, c13 brace, DIN rail mount):**
same layer counts and estimated times on all; total extruded volume identical to
0.001mm on the cube and the DIN part; toolpaths differ only in curve sampling
(~0.01mm point positions, 54 of ~12000 short segments merged on the DIN part) plus
a bridge-fan `M106 S128` ramp line placed a few lines apart. Output from this
machine and trev-pc is byte-identical apart from the "generated by" line.

Where: built on **trev-pc** (192.168.32.6, i7-6900K, 16 threads with Hyper-Threading
enabled 26/09/2026) at `~/preFlight-1.4.0`; runs in place there
(`~/.local/bin/preflight`). Here it is the 420M unit above, streamed over with tar.
The slicer profiles in `~/.config/preFlight` are NOT yet copied to trev-pc.

Building it — the traps:
- `./build_deps.sh` then `./build.sh -jobs 14` (deps ~20 min, main build much faster
  than on the 4-core Garage-PC).
- **Needs Python 3.14** (Debian 13 has 3.13). `build.sh` uses `python3.14` on PATH.
  Here it is uv's standalone CPython 3.14.7 (`~/.local/share/uv/python/`); it was
  copied to trev-pc the same way with `~/.local/bin/python3.14` symlinked. A failed
  first configure caches the wrong Python: fix with `./build.sh -clean` (removes only
  the app build dir, not the deps).
- trev-pc's login shell is **fish** and it has no `rsync`, `bc` or `/usr/bin/time`:
  use `ssh trev-pc bash -s` and tar over ssh.
- Prerequisites installed there: cmake ninja-build autoconf automake libtool texinfo
  m4 libgtk-3-dev libwebkit2gtk-4.1-dev libglu1-mesa-dev libdbus-1-dev libssl-dev
  libcurl4-openssl-dev libssh2-1-dev libpng-dev libxkbcommon-dev libwayland-dev
  libepoxy-dev libfontconfig-dev.
- The binary has RUNPATH `$ORIGIN/../python/lib` and finds `../resources`, so
  `src/preflight` + `python/` + `resources/` is a relocatable unit.

## First-layer line width 120% -> 130% (26/09/2026)

Widths are percentages of the 0.6 nozzle and are identical across the 0.20/0.25/0.30
profiles (only layer height differs); first layer is a fixed 0.3mm in all three.
Bumped ONLY the first-layer width, 0.72 -> 0.78mm, on the 0.20/0.25/0.30 profiles in
BOTH slicers (preFlight `first_layer_extrusion_width`, Orca `initial_layer_line_width`).
External 0.66, perimeters 0.72, solid infill 0.66, top 0.60 unchanged; the 0.35mm
profile was NOT touched. preFlight infill is 0.75mm but Orca's is 0.69mm (a standing
mismatch), and Orca's ABS volumetric cap is 20 mm3/s vs preFlight's 40.
A wider first layer at the same nozzle height squishes more, so the G31 height tuning
(global.trigZ, currently -0.174) may want a small nudge once this has been printed.

## First-layer flow +3% for ABS, and trev-pc profile sync (26/09/2026)

Height is right at `global.trigZ` -0.174; a small amount of first-layer gapping remained.
Widening the first layer does NOT cure gapping (line spacing and material per mm both
scale with width, so fill per area is unchanged) - flow does. So:
- ABS filament start G-code (both slicers) now ends with `M221 S103` (+3% on top of the
  0.97 extrusion multiplier, i.e. ~1.00 effective on the first layer).
- Reset to `M221 S100` at layer 2: preFlight printer profile `layer_gcode` /
  Orca machine `layer_change_gcode`, guarded by `{if layer_num == 1}`. It has to be the
  filament start G-code, not layer_gcode, that raises it: **the first layer's
  layer_gcode is not emitted** (checked in 1.4.0 output; layers 2+ have it).
- To nudge: change the number in `M221 S103` in the ABS filament profile only (S105 = +5%).
  Other filaments are untouched (their layer-2 `M221 S100` is a no-op).
- If a print is cancelled during the first layer, +3% persists until the next print's
  first-layer reset (or `M221 S100`). Untested in Orca itself (JSON validated only).

trev-pc: the 14 HevORT presets (printer, 4 print, 8 filament, physical printer) were
copied to `~/.config/preFlight` there and are sha256-identical to this machine; slicing
from the installed copies gives byte-identical G-code here and there. NOT copied:
`preFlight.ini` (per-machine GUI state) and the other printer's presets. By-name CLI
slicing on trev-pc needs that app config, which the GUI creates on first launch; until
then use `--load` with the explicit ini paths.

## Bridge fill not reaching the wall at shallow angles (27/09/2026)

Seen in preFlight's own preview: on a non-rectangular bridge opening, fill lines
meeting the wall square-on anchored fine, but the same lines meeting it at a shallow
angle (an acute corner of the opening) fell short - a zero-overlap line clipped at a
glancing angle leaves a sliver too short to bond or to survive the slicer's own
minimum-length filter. `bridge_infill_overlap` was 0% (separate from
`bridge_infill_perimeter_overlap`, already 21.46%) - raised to **21%** to match,
across all four print profiles (0.20/0.25/0.30/0.35), so every bridge line explicitly
reaches into the wall regardless of the angle it meets it at.

Separate issue, not yet fixed: preFlight's own "Detected unsupported geometry"
warning on wide bridges is `dont_support_bridges = 1` (see 28/09 discussion) -
this doesn't address span/sag, only the angled-miss adhesion problem.

Copied to trev-pc 28/09/2026 (delayed by the DNS issue below), sha256-verified
identical. Not applied in Orca: no
`bridge_infill_overlap`-equivalent key exists in the Orca HevORT process
profiles (only `infill_wall_overlap`, a different setting - wall/infill, not
bridge-specific); whatever Orca inherits from its base template was left alone.


## `trev-pc` hostname resolution and Wake-on-LAN (28/09/2026)

**Standing permission (28/09/2026): wake trev-pc via WoL whenever needed** for a
profile sync or similar, unasked - it's expected to be asleep or off. MAC
`34:97:f6:5c:02:36`, see below for how to send the packet and what to expect.

`ssh trev-pc` failed intermittently with "Could not resolve hostname" - not a network
fault, `getent hosts trev-pc` resolves it via **mDNS** to a link-local IPv6 address
(`nsswitch.conf`: `mdns4_minimal`), which needs `avahi-daemon` on trev-pc to be up and
announcing. Right at wake-from-sleep or right after power-on it hasn't yet - it settled
within under a minute both times. If `ssh trev-pc` fails, retry after a short wait, or
use the IP `192.168.32.6` directly with `-i ~/.ssh/id_ed25519_garagepc` (the `Host
trev-pc` block in `~/.ssh/config` sets that identity file only for the *name*, not the
bare IP).

trev-pc was regularly asleep/off. WoL now set up end to end:
- **BIOS** (ASUS, Advanced > APM Configuration): `Power On By PCI-E` was Disabled -
  this is the actual WoL toggle on this board despite the generic label (onboard NIC
  sits on PCIe). Now Enabled. `ErP Ready` correctly left Disabled - enabling it would
  have switched off every other PME wake option including this one. `Network Stack`
  under Advanced is unrelated (UEFI PXE network boot) - not touched.
- **NIC/driver**: `igb` (Intel), interface `enp14s0`, already reports `Wake-on: g`
  (magic packet) at runtime with no extra config needed.
- **Persistence**: that runtime setting isn't guaranteed to survive a reboot on its
  own. This machine uses plain ifupdown (`/etc/network/interfaces`, DHCP), not
  NetworkManager, so added `post-up /sbin/ethtool -s enp14s0 wol g` under the
  `enp14s0` stanza. Backup: `~/interfaces.bak-20260928-pre-wol` on trev-pc. Validated
  with `ifup --no-act` (no syntax error), then **confirmed live through a full
  power-off 28/09/2026**: WoL packet sent, machine answered ping ~50s later,
  `Wake-on: g` still set afterwards - the post-up hook works.
- **Sending it**: no `wakeonlan`/`etherwake` installed here; sent as a raw magic
  packet via a short Python one-liner (MAC from the LAN ARP cache, broadcast to both
  255.255.255.255 and the subnet-directed 192.168.32.255).
- **MAC address**: `34:97:f6:5c:02:36`.

## Walls dropped to 2, new "Strong" profile added (28/09/2026)

3 walls is the 0.4mm-nozzle convention. At this 0.6mm nozzle, 2 walls (1 external
0.66mm + 1 internal 0.72mm = ~1.38mm) already exceeds the equivalent thickness of
3 walls at 0.4mm (~1.2mm), so dropped `perimeters`/`wall_loops` 3 -> 2 across all
four print profiles, both slicers.

For load-bearing parts, added a separate **Strong** variant per layer height -
`HevORT 0.20/0.25/0.30/0.35mm Strong` - 4 walls, 40% infill, everything else
(speeds, widths, bridge settings, acceleration) copied from the matching base
profile. **The two are not linked** - a future change to a base profile's speeds
etc. needs manually repeating on its Strong twin, there is no inheritance wiring
this together. Verified by slicing all 8: correct wall count and infill density
on every one, in both preFlight and Orca.

Synced to trev-pc: the 8 preFlight `.ini` files, sha256-verified identical. Orca's
8 `.json` files are NOT copied there - Orca isn't set up on trev-pc yet.


## preFlight 1.4.1 build, and trev-pc's toolchain drift (11/10/2026)

One commit since 1.4.0 - no Luminary engine changes, confirmed by slicing the
same test cube on both: byte-identical G-code except the timestamp line.
Mostly preview/rendering fixes (large-file pan/zoom, MSAA actually works now).

**trev-pc had drifted since the 1.4.0 build** (26/09) via routine `apt upgrade`
- GCC 14.2 -> 16.2, CMake 3.31 -> 4.3 - and that broke the build in ways
unrelated to preFlight itself:
- GCC 16 is stricter: TBB (a bundled dependency) hit `-Werror=stringop-overflow`
  in `<bits/atomic_base.h>` and failed to compile outright.
- Renaming the checkout dir (`preFlight-1.4.0` -> `preFlight-1.4.1`, done to keep
  the old one for rollback, same pattern as 1.3.0) broke things that bake in
  absolute build paths: `deps/build/.DEPS_PATH.txt`, and `wx-config` itself is a
  SYMLINK whose target string includes the build path. CMake's own cache
  (`build/CMakeCache.txt`) breaks the same way. **Lesson: don't rename a
  preFlight checkout after `build_deps.sh` has run - clone fresh under the final
  name, or always `-deps -clean` after any rename.**
- Fixed by pinning both toolchains LOCALLY, without touching the system
  packages (same approach as the python3.14 pin for the version jump):
  `~/.local/gcc14-bin/{gcc,g++,cc,c++}` -> symlinks to `/usr/bin/gcc-14`/`g++-14`
  (`sudo apt install g++-14` first - `gcc-14` alone was already present,
  `g++-14` wasn't), and `~/.local/cmake-3.31.6/` - a portable binary release
  from Kitware's GitHub, since Debian only ships 4.x now. Both prepended to
  PATH ahead of the system versions for the build only.
  CC/CXX environment variables alone were NOT enough - each dependency's
  `ExternalProject_Add` runs its own independent `cmake` configure that
  auto-detects a compiler fresh, and doesn't reliably inherit the outer shell's
  CC/CXX. Putting the pinned compilers on PATH under the plain `gcc`/`g++` names
  is what actually makes every nested sub-build pick them up consistently.
- **Self-inflicted failure, for the record**: deleted `deps/build-default`
  while an earlier build attempt was still actively compiling into it, which
  produced a tree-wide "No such file or directory" cascade across every OCCT
  source file that looked like severe corruption but was just yanking the rug
  out from under a live process. Always confirm nothing is running
  (`pgrep -af "build.sh|cc1plus|gmake|cmake|ninja"`) before wiping a build dir.

Verified after: 1.4.1 launches on both machines, `ldd` resolves cleanly, output
matches 1.4.0 byte-for-byte on the test cube. Old `preFlight-1.4.0-run` removed
from here; the pinned toolchains were left in place on trev-pc rather than
removed, since the next version bump will need them again.

## OrcaSlicer AppImage crashing on launch, same rolling-release pattern (06/12/2026)

OrcaSlicer 2.4.2 (`~/appimage/orca/OrcaSlicer_Linux_AppImage_Ubuntu2404_V2.4.2.AppImage`,
built 20/07/2025) started segfaulting on launch with no change on our side -
`journalctl -k` showed `orcaslicer_main[...]: segfault at 0 ... in libc.so.6`,
happening in well under a second, every time.

**Root cause, confirmed with gdb**: the AppImage bundles a private
`lib/orca-runtime/libexpat.so.1` (version 1.9.1 - old) and its `AppRun` wrapper
(`orca-slicer-env`) puts that directory FIRST on `LD_LIBRARY_PATH`, ahead of
the system's own expat. That was presumably there to insulate the app from
host expat differences. Debian sid's system `libexpat1` has since moved to
2.9.0, which added `XML_SetHashSalt16Bytes` (hash-flood-protection hardening).
Other host libraries the app also loads (fontconfig, pulled in transitively
during GTK/webkit init) have been rebuilt against that newer symbol. When the
bundled OLD expat shadows the system one, that symbol can't resolve, and the
failure surfaces as a null-pointer jump deep inside libc rather than a clean
"symbol not found" error - because PLT binding is lazy, the real break only
shows at the first call, not at load time.

Proved directly: running gdb itself with the same `LD_LIBRARY_PATH` override
produced the SAME symbol error, in plain text this time -
`libpython3.14.so.1.0: undefined symbol: XML_SetHashSalt16Bytes` - confirming
the mechanism rather than just theorising from `ldd`/`objdump` output.

Same underlying pattern as the preFlight 1.4.1 build saga above: a pinned
build from mid-2025 vs. Debian testing/sid's continuous library churn. Nothing
changed on our end: the OS moved.

**Fix**: extracted the AppImage to a permanent, patched copy rather than
editing the read-only squashfs in place -
`~/appimage/orca/OrcaSlicer-2.4.2-run/` (`--appimage-extract`, then deleted
`lib/orca-runtime/libexpat.so.1` and `libexpat.so.1.9.1`, letting the loader
fall through to the system's 2.9.0). `~/.config/fish/functions/orca.fish`
repointed from the raw `.AppImage` glob to
`~/appimage/orca/OrcaSlicer-2.4.2-run/AppRun`. Original `.AppImage` left
untouched for reference/rollback. Verified: launches and stays up via the real
`orca` command, no segfault in `journalctl -k`, `--help` exits 0.

**Watch for this again** on the next OrcaSlicer version bump or any future
rolling-release library churn - the same private `lib/orca-runtime/` also
bundles `liblzma`, `libmspack` and `libz`, any of which could shadow a newer
system symbol the same way. If `orca` starts segfaulting again after a
version bump, check whether the new AppImage still ships a stale `orca-runtime`
copy before assuming it's something else.
