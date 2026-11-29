---
keyword: ComtMode
summary: Array of commutation settings that configure how the motor electrical angle is established.
availability:
- controller
- ci-master
can_code: 72
attributes:
  access: rw
  scope: axis
  flash: true
  type: array
  array_size: 34
  data_type: int32
  ok_in_motion: true
  ok_motor_on: true
  units: none
  range:
  - -2147483648
  - 2147483647
  default: 0
  scaling: 1.0
  implemented: final
overrides: {}
last_updated: '2026-11-29'
doc_revision: '2026.11'
---
# ComtMode

Array of commutation settings that configure how the motor electrical angle is established.

## Overview

`ComtMode` is an array that stores the commutation settings for the axis. These settings select and configure the method used to find and maintain the motor electrical angle for a DC brushless motor, which is required so that the controller can correctly drive the phase currents during motion. The resulting angle is reported by [ComtAng](ComtAng.md), and the progress and outcome of the commutation process are reported by [ComtStatus](ComtStatus.md).

The *method* element (index `[1]`) selects how the angle is found; depending on the method, the angle may be derived from Hall sensors (see [HallsAngle](HallsAngle.md), [HallsValue](HallsValue.md), [HallOnlyFilt](HallOnlyFilt.md)), from the encoder readings, or from an absolute encoder. The *mode* element (index `[19]`) selects *when* the commutation process runs (power-on, motor-on, both, or manual only). On drives with `ComtStatus[11]`, settings can be edited with the motor enabled, including during motion. Error 417 means automatic phasing is in progress. Wait for it to finish before editing. A change to [1] takes effect at the next phasing run. Read `ComtStatus[11]` for the method in use.

The resulting electrical angle is reported by [ComtAng](ComtAng.md), and progress/outcome is reported by [ComtStatus](ComtStatus.md). The commutation-complete bit of [StatReg](../07-status-and-faults/StatReg.md) (bit 0) gates normal motion: for the Hall-start switching methods (`ComtMode[1]=3` or `4`) it is set once a usable rough Hall angle is established ([ComtStatus](ComtStatus.md) `300`/`400`) and stays set through refinement to `100`; otherwise it is set when commutation finishes (`100`) or is not required (`200`). The bit stays cleared, blocking normal motion, only before any usable angle is available ([ComtStatus](ComtStatus.md) `0`/`1`) or when commutation has failed.

## How it works

### Array layout (1-indexed)

| Index | Setting | Values / meaning |
|---|---|---|
| `[1]` | Commutation **method** | `0` search "jump to zero"; `2` absolute encoder; `3` special-encoder switching, fixed built-in code→angle table, not [HallsAngle](HallsAngle.md) (waits for index pulse for fine adjustment); `4` Hall + encoder switching (waits for a Hall transition for fine adjustment); `5` minimal-jumps search; `6` Hall-only; `7` user-defined angle — the angle is taken directly from index `[33]`, with no search and no motion |
| `[2]` | Voltage increment per step (search methods) | Output-voltage step added each iteration. Default `1` |
| `[3]` | Number of steps (search methods) | Step count over which the search voltage is ramped/applied |
| `[4]` | Absolute-encoder zero | Method 2 recalls this value. On firmware with the revised search, a successful search updates it only when the learn word includes bit 2. |
| `[5]` | **Repeat-commutation request** | Write `1282` to re-run commutation now; write `202` to re-run with a learn pass. The controller clears the request back to `0` after acting; with the motor enabled, only method 7 on drives with `ComtStatus[11]` accepts a repeat request (otherwise error 22) |
| `[6]` | Smooth voltage rise | `0` off, `1` on — ramps the applied search drive instead of stepping it (useful on vertical/gravity-loaded axes). For method `5` it also advances the flux angle continuously across each jump instead of stepping the angle between jumps |
| `[7]` | Initial voltage rise time | Time (ms) over which the initial search voltage is reached. Default `5` |
| `[8]`–`[17]` | Reserved | Not used (formerly an obsolete search method) |
| `[18]` | Commutation accuracy | Required accuracy, in percent. Default `10` |
| `[19]` | Commutation **mode** | `0` run after power-on (default); `1` manual only (never automatic — trigger via index `[5]`); `2` run when the motor is turned on; `3` run after power-on and on motor-on |
| `[20]`–`[24]` | Minimal-jumps search parameters | Voltage increment, step count, delta-position threshold, stop-time, and minimal range used by method `5` |
| `[25]` | Legacy VBus learn switch | Firmware with the revised search uses bit 9 of `[30]`. |
| `[26]` | VBus learn target current | Desired motor current in mA for the method 0 voltage-domain search. |
| `[27]` | Phasing **domain** | `0` voltage domain (default) — the phasing drive is applied as phase voltages `Va`/`Vb`/`Vc`; `1` current domain — the phasing drive is applied as a current reference and the current loop drives the phases. Read by methods `0` and `5`. A value that is neither `0` nor `1` is coerced to `0` on write and on parameter restore. On an axis configured for an external amplifier, the voltage domain is refused ([ComtStatus](ComtStatus.md) `-17`). |
| `[28]` | Phasing current peak | Peak of the current command that each jump of method `0` or `5` ramps up to, in mA, when `[27]=1`. Not read in the voltage domain, where the peak is `[2] × [3]` for method `0` and `[20] × [21]` for method `5` instead. Not clamped, and has no non-zero default — left at `0` in the current domain, no phasing drive is produced. |
| `[29]` | Phasing **direction** | Initial direction of the commutation jumps of method `0`: `-1` or `+1`. Any negative value is normalized to `-1` and any other value to `+1`, on write and on parameter restore. Hard-stop learning and bidirectional phasing may reverse it during the process. |
| `[30]` | **Learn** options | Bit field selecting what a learn pass (`[5]=202`) learns, for method `0` — see [Learn options](#learn-options-30). `0` selects the default combination (0x00B). |
| `[31]` | Maximum attempted jumps | Number of jumps method `0` may attempt before failing with [ComtStatus](ComtStatus.md) `-3`. Clamped to `3`–`144` on write and on parameter restore; note that a value below `3` is reset to `12` — one full electrical revolution of 30° steps — not to `3`. |
| `[32]` | Minimum required successful jumps | Number of consecutive in-window jumps method `0` requires to declare success. Clamped to `3`–`60` on write and on parameter restore. |
| `[33]` | **User-defined phasing angle** | Electrical angle for method `7`. Range 0–359999 millidegrees where `ComtStatus[11]` exists, or 0–359 whole degrees on earlier firmware. |

> [!note]
> Index `[5]=1282` is a *re-trigger now* command, not the automatic power-on setting. Automatic phasing after power-on is governed by the **mode** at index `[19]` (default `0` already runs commutation after power-on). The legacy phrasing "`ComtMode[5]=1282` to commutate after power-on" works only because writing `1282` forces an immediate re-commutation.

### Search-based methods

Method 0 steps through electrical angles and checks the measured travel. Set the voltage increment and step count in [2] and [3], and the accepted error in [18]. Where available, [31] limits attempts and [32] sets the consecutive good jumps required. Follow the count in ComtStatus[2]. Method 5 uses [20]–[24] to limit probe movement and narrow its search interval. In the current domain both methods use [28] for peak current. Use [6] to select stepped or smooth excitation. Allow for physical movement and support a vertical load during the search.

### Hall- and encoder-based methods

Methods `4` and `6` derive the rough angle from the Hall sensors via the [HallsValue](HallsValue.md) → [HallsAngle](HallsAngle.md) mapping. Method `3` is for special encoders that report a Hall-like code directly: it uses a **fixed, built-in** code → angle table (it does **not** read [HallsAngle](HallsAngle.md)), mapping the six legal codes to 90, 210, 150, 330, 30 and 270 electrical degrees respectively, accurate to within ±30°. Methods `3` and `4` start from this rough angle (a "rough" commutation, [ComtStatus](ComtStatus.md) `300`/`400`) and then refine it; method `6` (Hall-only) uses the Hall angle continuously, optionally smoothed by [HallOnlyFilt](HallOnlyFilt.md). Method `2` uses the stored zero at [4] without a search move. With DualLoopOn = 1 the commutation uses the auxiliary encoder. Otherwise it uses the main encoder.

The refinement works as follows:

- **Method `4`** (status `400`, *waiting for a Hall change*): on the next Hall transition that is *adjacent* — where the [HallsAngle](HallsAngle.md) entries of the new and previous states differ by less than 90° (i.e. ignoring the wrap-around edge) — the offset is set to the **midpoint** of those two states' [HallsAngle](HallsAngle.md) entries, and [ComtStatus](ComtStatus.md) advances to `100` (finished).
- **Method `3`** (status `300`, *waiting for the index pulse*): when the encoder index is detected the offset is fixed to electrical-angle **zero** (the index marks commutation angle 0 in these special encoders) and [ComtStatus](ComtStatus.md) advances to `100`.

> [!note]
> Because method `3` reads the special-encoder code latched in hardware once and then clears the latch, a software reset or a re-commutation request (`[5]`) issued without an intervening power cycle finds the latch empty and fails with [ComtStatus](ComtStatus.md) `-6` (amplifier power cycle is required).

### User-defined angle

Method `7` applies a known electrical angle in one control cycle without driving a search. Drives exposing `ComtStatus[11]` use millidegrees in `ComtMode[33]` (360000 per turn) and allow re-phasing with the motor enabled. Earlier drives use whole degrees (360 per turn). In both cases the offset equals the electrical cycle multiplied by the register value divided by the units per turn. For a motor characterized by its detent position, enter the detent angle plus 90°.

Convert saved parameters and program writes before enabling an upgraded axis. For 90°, change the raw value from 90 to 90000. PCSuite 19.1.1 sends whole degrees. Use a PCSuite build that recognizes the new firmware; its angle field continues to display degrees.

Method `7` differs from method `2` (absolute encoder), which also completes
without motion: method `2` recalls a zero reference the *controller* previously
measured and stored in index `[4]`, whereas method `7` accepts a number the
*user* supplies. Neither verifies the value it is given.

![Hall-start-then-refine commutation: a rough angle from the Hall state lets the axis begin, then the controller refines it to a fine angle at the next index pulse (method 3) or Hall transition (method 4)](hall-encoder-switching.svg)

### Learn options (`[30]`)

Index `[30]` is a **bit field**, not a list of alternatives: several options can be
selected at once by adding their values together. It is read only when a learn
pass is requested by writing `202` to index `[5]`, and only by commutation method
`0`. A plain re-commutation (`[5]=1282`) and the automatic power-on / motor-on
phasing selected by `[19]` always run with no learning, whatever `[30]` holds.
Writing `[30]=0` and then requesting a learn pass selects the default combination — bits 0, 1
and 3 together (`0x00B`).



| Bits | Value | Meaning |
|---|---|---|
| 0 | `0x001` | Learn current direction. After two consecutive jumps of the right size but the wrong direction, [CurrDir](../09-current-and-voltage/02-motor-variables/CurrDir.md) and the phasing direction are both flipped and phasing restarts |
| 1 | `0x002` | Learn hard stop. After two consecutive jumps shorter than half the expected distance, the phasing angle is shifted away from the obstruction (on a second encounter the direction is also flipped) and phasing restarts |
| 2 | `0x004` | Record the absolute-encoder zero in `[4]` on firmware with the revised search. |
| 3 | `0x008` | Learn rough Hall angles. The [HallsValue](HallsValue.md) readings collected during phasing are analyzed at the end and the [HallsAngle](HallsAngle.md) table is rewritten |
| 4–5 | field | Fine Hall-angle learn method: `0` off, `1` closest neighbour, `2` least-squares fit, `3` averaging |
| 6–7 | field | Detent curve-fit method: `0` off — take the commutation offset from the last successful detent; `1` least-squares fit; `2` averaging over the recorded detents |
| 8 | `0x100` | Bidirectional phasing. The search is run once in each direction |
| 9 | `0x200` | For method 0 in the voltage domain, learn the voltage for the current in `[26]` and continue directly into phasing. |

Bits 4–5 and 6–7 hold a small number rather than a single flag, so shift the
method number into place: least-squares fine Hall learning is `2 << 4` = `0x020`,
and least-squares curve fitting is `1 << 6` = `0x040`. The two fields are
independent and can be combined with each other and with the single-bit options.

Fine Hall learning takes precedence over rough learning and uses a smooth waveform for that run. The configured [6] setting is retained afterward. Learn options apply to the requested run only. At the end, review any learned voltage increment, encoder zero or Hall table. Values already learned can change even if a later step fails. Status 500 indicates changed parameters. Verify the results before saving them to flash.

> Identity word 62 bit `0x100` identifies the revised VBus search. ComtStatus[5] reports the learned peak in PWM codes. ComtMode[2] holds the per-step increment.

## Checking the settings

Read `AComtMode[1]` for the configured method and, where available, `AComtStatus[11]` for the method the last run started with. Write 1282 to [5] to repeat phasing, or 202 to request learning. Applying method 7 with the motor enabled changes the torque-producing angle immediately. Use a verified angle. Older drives may offer fewer indices. Use only those reported by the connected drive.

## See also

- [ComtAng](ComtAng.md) — instantaneous commutation angle produced by the configured method
- [ComtStatus](ComtStatus.md) — reports the commutation process status
- [HallsAngle](HallsAngle.md) — electrical angle mapped to each Hall state
- [HallsValue](HallsValue.md) — current raw Hall sensor state
- [HallOnlyFilt](HallOnlyFilt.md) — filter for Hall-only commutation angle
- [StatReg](../07-status-and-faults/StatReg.md) — bit 0 reports commutation complete
