# Patches for SANE's genesys GL128 support

Nine patches against upstream SANE `master` (`f4bd0735`, November 2026) that bring the
genesys backend's Plustek OpticFilm 8200i SE (GL128, `07b3:1825`) support closer to
this repository's `plustek8200i` backend, and make it usable by a frontend that wants
the infrared plane. Apply with `git am *.patch`.

Nothing under `backend/genesys` changed upstream between the series' original base
(`982deaef`, October 2026) and `f4bd0735`, so the patches carried over unchanged; they
have been re-verified to apply to a clean clone of current `master`.

| # | Patch | What it fixes |
|---|---|---|
| 1 | Cover the whole film gate | Default window clipped the film's right edge and left 0.2-0.4 mm above and below the frame. Now 864 x 640 px at 600 dpi, film centred, 1.4-1.6 mm margins top and bottom. |
| 2 | Choose the front-end gain from the lit gate | SilverFast's fixed gain codes put the white strip at the ADC ceiling on this unit, so the shading table normalised clipped data. Gain is now chosen per channel; G/R colour ratio 0.472 -> 0.406 (this backend: 0.409). |
| 3 | 8-bit output | `--depth 8` for Color and Gray. |
| 4 | Infrared source | `--source "Transparency Adapter Infrared"`, the genesys convention for IR on film scanners. The commit now also sets out why the shared shading path is what makes the plane usable (see "Infrared flat fielding" below), and the unit tests check that the infrared method's geometry matches the visible one at every resolution. |
| 5 | IntelliScan / QuickScan buttons | Sensor options `extra` and `scan`. **A physical press has not been verified through genesys yet.** |
| 6 | Docs | `genesys.desc` and a newsfragment. |
| 7 | `--infra-red`: the plane as a second frame | The standard option name (`SANE_NAME_INFRARED`). The image frame (`last_frame` false), then a GRAY frame of the same area, resolution and depth (`last_frame` true), from a second `sane_start` with no cancel between. This is the paired-frames convention in *The Fourth Channel* (rev 4); patch 4's source value stays as the standalone scan. Generic in `genesys.cpp`, but tested only on the 8200i SE. |
| 8 | Describe the shading reference in the log | Debug output only: the white strip's median and falloff, and a count of the column gains that land on the table's limits, at `DBG_error` above 2% of the line. For an infrared pass that table is the plane's whole flat field, so this is how a bad reference can be recognised from a log instead of from the pictures. |
| 9 | No USB reset when closing a GL128 | `sane_close()` ends with `libusb_reset_device()` for every genesys scanner. On this one the device comes back from it with different descriptors, so the kernel logs `device firmware changed`, gives it a new address and loses its product strings — which is what breaks a frontend that lists the scanners and then opens one. This is the cause of Negative Vibes' risk R10. **Not verified on the hardware yet.** |

Tested on one unit with the repository's colour-negative frame: 600, 3600 and 7200 dpi
scans, IR at 600 and 1200 dpi, the two-frame sequence at 600 and 300 dpi (cancel after
frame one, and two images in one session), and upstream's genesys unit tests (updated in
patches 3 and 4). In one two-frame scan at 3600 dpi, scratches and dust in the IR frame lined up with
the image frame to within 2 pixels (0.015 mm) in five regions; separate scans of this
scanner repeat less well (about 0.1 mm).

The changes made after that hardware session — patches 5, 8 and 9, and the comments,
man-page text and tests added to 4 and 7 — have been checked only as far as a compiler
syntax check of every file they touch and a clean `git am` onto current `master`. The
series has not been built, its unit tests have not been run and nothing has been scanned
since. Patch 8 changes no behaviour. Patches 9 and 5 do: 9 drops the USB reset on close
and 5 changes when the interrupt endpoint is read. Re-test in that order; both are
self-contained and can be held back from a merge request without touching the rest.

## Where these are posted

Two merge requests against `sane-project/backends`, from the `cschalle/backends` fork:

| MR | Branch | Patches |
|---|---|---|
| [!1059](https://gitlab.com/sane-project/backends/-/merge_requests/1059) | `opticfilm-8200i-se-parity` | 1-6, 8, 9 |
| [!1060](https://gitlab.com/sane-project/backends/-/merge_requests/1060) | `opticfilm-8200i-se-infra-red` | the above, then 7 |

The branches order the series as 1-6, 8, 9, 7, so that the parity branch stays an ancestor
of the infra-red one and `--infra-red` remains a separate, later review. The files here
keep their original numbering, because *The Fourth Channel* and work item #886 both refer
to "patch 7" by that number. Either order applies to the same tree.

## Against `plustek8200i` as it stands now

Four changes landed in this repository's backend after the patches were first posted.
What each means for genesys:

- **Per-column infrared flat field** (`c77b4d2`). **Already there, in hardware.** See
  below.
- **Image frame first in Color+Infrared** (`f0f20a4`). **Already there.** Patch 7
  delivers the image frame first and streams both frames through `sane_read`, which is
  what that commit had to rearrange `plustek8200i` to do. The man page and patch 7's
  commit message now say so, since a frontend's progress bar depends on it.
- **Lanczos-3 line resampling** (`fa4c56b`). **Does not apply at the resolutions that
  matter.** `plustek8200i` scans every resolution at one hardware line rate and squashes
  by a non-integer ratio (2.483 at 600 dpi), so the choice of kernel changes every scan.
  genesys sets DPISET per resolution — the ASIC scans at `register_dpiset * 6`, which
  equals the requested resolution for 600 dpi and above — so `ImagePipelineNodeBlockAverage`
  only runs at 150 dpi (factor 4) and 300 dpi (factor 2). Those are below anything
  Negative Vibes uses (600 dpi preview, 3600 dpi scan). A box at an integer factor is
  still a poor low-pass, so Lanczos-3 would help there too; what it would not have to
  undo is the sample-centre drift of a non-integer squash, which is part of what the
  figures in `fa4c56b` measure. Porting the kernel means a new pipeline node for two
  resolutions neither this repository's frontend nor the comparison uses; not done.
- **Bounded feed save/restore** (`7261567`). **No analogue.** That bug needed a function
  that returns early without setting a count, a caller that restores unconditionally, and
  an unbounded restore loop over a fixed-size buffer. genesys reads registers into
  scalars and its interface throws on a failed control transfer, so the shape cannot
  arise: there is no partial-save struct to get wrong.

## Infrared flat fielding

Worth stating plainly, because it is the property a frontend's dust detection rests on
and because `plustek8200i` had to add it in software.

`gl128_run_asic_shading()` runs before **every** image pass, under the illumination that
pass will use. For an infrared pass the dark strip is read with the lamp and the LED off,
and the white strip through the open gate under the infrared LED, so the table the ASIC
applies is a per-column infrared flat field measured on the same sensor columns the pass
reads out. The dark offset is per column too.

`plustek8200i` cannot do this — `DVDSET` clips IR there, so the hardware correction is off
for the infrared pass — and until `c77b4d2` it divided the whole plane by one scalar.
Measured on a dusty frame at 600 dpi, that left a column pattern of 0.0200 of full scale
against 0.0081 for the sensor's own pixel-to-pixel spread; it raised the residual's median
absolute deviation from 0.008 to 0.023, and a 2-4 px speck sat at 6.5 MAD instead of 18.9,
below a frontend's detection threshold. genesys gets the per-column correction from the
hardware table, so it never had the defect. Patch 8 adds the log line that lets that be
checked on another unit, and patch 7's man page tells frontends they may rely on it.

## Using it from Negative Vibes

The patches give genesys everything Negative Vibes needs from a driver except the exposure
multiplier. Four changes are needed on the application side; none of them are backend
work, and the first two are already on the application's own to-do list in
*The Fourth Channel* §5.

1. **Detect the option by its standard name.** `nv-device`'s `detect_ir_from_options()`
   tests `o.name == "infrared"`; `SANE_NAME_INFRARED` is `"infra-red"`, which is what
   patch 7 uses (and `avision`). Until it matches the hyphen, genesys is filed as
   `IrStyle::None` and scans without the plane.
2. **Set it.** `apply_plan_options()` sets `mode`, `resolution`, `depth` and `preview`
   but no infrared option: the `IrStyle::MultiFrame` path assumes a `mode` value of
   `"Color+Infrared"`. For genesys the mode stays `"Color"` and the boolean `infra-red`
   is set to true. The frame loop itself already does the right thing — it keeps calling
   `sane_start` until `last_frame`, which is exactly patch 7's sequence.
3. **Map the second button.** `ScanButton::from_option_name()` knows `"scan"` and
   `"intelliscan"`. genesys reports IntelliScan as `"extra"`, the name it uses for a
   second panel button on every model. QuickScan works as `"scan"` today.
4. **A `devices.toml` entry**, since several of these cannot be read from the option
   descriptors:

   ```toml
   [[device]]
   match = { backend = "genesys", model = "OpticFilm 8200i" }
   film-window-mm = [36.58, 27.3]   # patch 1's x_size_ta / y_size_ta
   holder = "manual-advance"
   optical-dpi = [600, 720, 900, 1200, 1440, 1800, 2400, 3600, 7200]  # 150 and 300 scan at 600
   recommended-dpi = 3600
   ir = "multi-frame"               # --infra-red: RGB frame, then IR GRAY frame
   ir-registered = false            # patch 7 delivers the pair but promises no registration
   preview-dpi = 600
   streaming-progress = true        # both frames stream, so progress is real
   ```

   No `exposure-option` and no `neutralise`: genesys has neither an exposure multiplier
   nor host-side dust removal or auto white balance to switch off.

Two things to watch, neither of them fixed here:

- **Opening the genesys entry.** `DESIGN.md` R10 records that on 2026-10-16 `nv-cli probe`
  opened the stock genesys entry for this scanner and the kernel logged `device firmware
  changed` with a new USB address and the product strings gone. The cause is in `sane_close()`,
  not open: it ends with `sanei_usb_reset()`, which is `libusb_reset_device()`, for every
  genesys scanner ("we need this to avoid these ASIC getting stuck in bulk writes"). Patch 9
  skips it for GL128, but that has not been confirmed on the hardware — check for the kernel
  message and for `scanimage -L` still naming the scanner after a probe.
- **Alternating backends.** As before, genesys has refused to start after `plustek8200i`
  had used the scanner ("the carriage isn't at home") until a power cycle.

## Not ported

- **Speed.** At 3600 dpi genesys takes about 53 s against 34.6 s for this backend. It
  samples Y twice per output line and averages, copying SilverFast's captured motor ramp,
  so the image pass takes twice as long. Halving LINCNT alone changed the vertical scale
  instead of the time, so the motor and line-period registers would have to be
  re-derived. With `--infra-red` the second pass repeats the calibration and the
  positioning feed, so an infrared image costs about twice a plain one.
- **Exposure multiplier** (`--exposure`), and so Negative Vibes' multi-exposure merge.
  `plustek8200i` scales the line exposure (0x7d-0x7f) and the scan motor table's period
  by the same factor, so the carriage slows to match and the geometry stays put. genesys
  reuses the fast ramp left in place by the second positioning feed for the image pass
  and never builds a scan slope of its own, so there is nothing to scale alongside the
  exposure; scaling the exposure alone would stretch the image. A port means giving
  gl128 its own scan motor profile, which cannot be done without the hardware.
- **`--ir-clean` and `--auto-wb`.** Host-side processing that genesys has no place for.
  With patch 4 or 7 a frontend can do dust removal itself.
- **Registration guarantee.** Patch 7 delivers the pair but does not promise one-pixel
  registration; the man page says to verify and correct it. Other models' IR methods are
  untested.
- **Lanczos-3 resampling.** See above: it would change 150 and 300 dpi only.
