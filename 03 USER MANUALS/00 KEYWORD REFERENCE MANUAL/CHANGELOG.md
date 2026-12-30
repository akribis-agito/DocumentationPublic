# Changelog

All notable changes to the **Keyword Reference Manual** are recorded here.

Revisions use **CalVer** (`YYYY.MM`). The current corpus revision is in
[`VERSION`](VERSION); each page also carries its own `last_updated` and
`doc_revision` in frontmatter, and [`manifest.json`](manifest.json) lists every
page with its revision and a body content-hash so a consumer can detect exactly
which pages changed between two revisions.

> Documentation versioning is independent of the firmware versions a keyword
> supports (the `availability: v4 / v5` facts in each page's frontmatter). A
> `doc_revision` tells you how current your copy of the *documentation* is; it
> says nothing about firmware compatibility.

## 2026.12 — unreleased

Firmware that sets bit `0x400` of `Identity[62]` (word 2), the continuous-domain convention. Released firmware sets it from v5.3.0-rc8 on. The 16,000 Hz products are AGM800-EC and the C28388 drives AGD155-EC, AGD156-EC and AGD101-EC.

### Changed

- **Timing and units at 16,000 Hz** (was "AGM800-EC timing and units"): rewritten for the continuous-domain convention and for every 16,000 Hz product. Velocity, acceleration and jerk keywords are physical, `About` reports ranges and defaults in the keyword's units, and gains mean the same at every control rate except the few filters that act per sample. The conversion table now covers only firmware without the flag.
- **UserTimeUnit:** new page. It stores, per axis, whether host software shows velocity, acceleration and jerk per second, per millisecond or per sample.
- **PosUnitGrp, VelUnitGrp:** `RefOffsetStep` is a velocity and moves from the position group to the velocity group, so the entries after it in `PosUnitGrp` move up by one. `CompTbleInit` was missing from the position list. Earlier firmware lists `RefOffsetStep` at `PosUnitGrp[16]`: read the group from the controller.
- **Identity:** bit `0x400` of `Identity[62]` (word 2) documented; the keyword pages describe firmware that sets it.
- **16,000 Hz callouts:** they name AGM800-EC, AGD155-EC, AGD156-EC and AGD101-EC, which all run at 16,000 Hz.

- **Velocity, acceleration and jerk keywords:** the AGM800-EC callout is removed. These keywords are in counts and seconds, or in user units, on every product. `UsrUnits`, `AuxUsrUnits` and `PDUsrUnits` apply on the 16,000 Hz products too.
- **Vel, PDVel, ddPosRef, dddPosRef:** the derivatives are scaled by the control rate, 16,384 or 16,000 samples per second, not by a power of two.
- **MasterFilt, HallOnlyFilt, EncAbsErrTime:** they count control cycles on every product. At 16,000 Hz the same value is 2.4% longer than on a 16,384 Hz product.
- **MapErrOnStep, MapType:** at 16,000 Hz the range is 0–16000 and the ramp's full scale is 16000. Engagement takes `1 / MapErrOnStep` seconds on every product.
- **dPosRefFilt:** the filter is off above half the control rate: 8192 Hz on a 16,384 Hz product, 8000 Hz on a 16,000 Hz product. The range and default are unchanged.
- **FIFOPushLinV, FIFOPushParA, FIFOStatus:** in counts/s and counts/s². At 16,000 Hz the smallest acceleration is 16000 counts/s².
- **ECAMGap:** at 16,000 Hz consecutive table entries may differ by up to about 134217 user units.
- **DualStuckVel:** both velocities are in counts/s.
- **Keyword facts:** ranges, defaults and scaling refreshed from the firmware.
- **CiLinkSpeed, CIConnect, CIAutoConnect:** a port connects at 20 Mbps where the FPGAs of the master and the remote both support it. The pages say what happens where one does not, and how the port returns to 10 Mbps.
- **AllStat, Identity:** bit 10 returns nine values, ending in `EncStatReg` and `Force`, on firmware that sets bit `0x2000` of `Identity[62]` (word 2).
- **CIStatus:** `[7]` is the speed the port runs at, 10 or 20 Mbps. Error code 17 documented: the remote does not support the 20 Mbps that `CiLinkSpeed` requests. Codes 6, 15 and 16 say when a 20 Mbps request sets them.
- "Legacy" in the 16,000 Hz callouts now reads "16,384 Hz products", so it is not mistaken for older firmware.

### Fixed

- **RefOffsetStep:** a velocity in counts/s, the same on every product. The total shift is `RefOffsetStep × RefOffsetSamp / control rate` counts. The range is ±163840 on a 16,384 Hz product and ±160000 on a 16,000 Hz product. **RefOffsetSamp** says the same in both languages.
- **Engineering units, error 338:** `AuxVel` and `PDVel` are subject to the global-versus-embedded units check on every product; the exception for AGM800-EC is gone, as it is in the firmware.
- **UsrUnits, AuxUsrUnits, PDUsrUnits:** the ratio also applies when a user program reads or writes a keyword. A program's read of an integer keyword cuts off the fraction, where the host's read rounds, and a read through a pointer returns the stored counts. **PDPos, PDVel** say the same about reads.
- **FwdPLim, RevPLim:** the braking formula uses the distance to the limit in counts, the same in both directions; the asymmetry note is removed. The range on a Central-i master is ±2^49 counts, not ±2^51.

## 2026.11 — 2026-11-01

The firmware 5.3.0 additions since 2026.09, with every page checked against
firmware 5.3.0-rc7 and corrected where it disagreed.

### Added

- **Push events** (`PushEv*`) on AGM800 and AGM800-EC, with each product's tick.
- **AGM800-EC:** product type 16 in `Identity`, six-axis motion, and the
  keyword conversions at its 16 kHz control rate.
- **Friction feedforward for 5.3.0:** `FricMethod` and its parameter pages, in
  the 5.3.0 numbering (0 off, 1 Stribeck, 2 linear, 3 hysteresis, 4 play,
  5 LuGre), with a note for values saved on 5.3.0-rc4 or rc5.
- **Lock capture:** coordinates across `SetPosition` and `ZeroPosErr`, the
  before-map capture tables, FIFO capture and its loss accounting.
- **Event generation:** the hardware-table preload (`EventLoad`,
  `EventType = 3`), finite and endless by-gap runs, pulse-width quantization.
- **Encoders:** the virtual encoder, Central-i status against feedback
  validity, absolute-feedback startup and the AGM800 Tamagawa startup rule.
- Smaller pages: `CIStatus` codes 15 and 16, `Map*` writes with the motor on
  at standstill, `UPMCalcCoeff` with the motor on, `DOutMode`, homing with
  tracking, AGD101 `MaxPWM`, `DOUBLE` math precision, `CalcIden` indices,
  logger upload, the AGM800 Ethernet port policy, the P/D count direction.

### Fixed — checked against firmware 5.3.0-rc7

- **Friction numbering:** the pages used the earlier numbering, so the
  documented replacement for `StribOn` selected LuGre.
- **`Identity[62]`:** no bit advertises the friction numbering; the page no
  longer tells hosts to refuse firmware without one.
- **Lock capture:** the AGM800 re-arm behaviour, the `LockFifoKeep = 1` case in
  `LockLost`, and the `EventType = 3` exception on `SetPosition`.
- **Event generation:** later table-point widths keep only their low 13 bits
  instead of clamping; the 1024-row legacy limit, which no released firmware
  has, is gone; preload width range, Ready and fault reporting corrected; the
  overlap fault applies from FPGA 5.5.0.
- **Encoders and AGM800-EC:** absolute-encoder startup, the missing friction
  rows in the AGM800-EC conversion table, and the Ethernet port policy, which
  ships in firmware 5.3.0.
- **Scope:** push events and the event-table preload exist on AGM800-EC as
  well as AGM800; `ForceInTStat` names EtherCAT object 0x2001.

## 2026.06 — 2026-06-02

First versioned release: a baseline of the corpus (926 pages) plus the
versioning machinery itself.

### Added

- **Documentation versioning.** Per-page `last_updated` (git last-commit date)
  and `doc_revision` (corpus CalVer) frontmatter stamps, a corpus `VERSION`
  file, and a machine-readable `manifest.json` (path, keyword, last_updated,
  doc_revision, body SHA-256) for incremental re-indexing. Stamps are derived
  automatically from git via `keyword-docgen version`.
- **58 previously-undocumented legacy keyword pages** (the `AutoG*`, `Spring*`,
  `UPM*`, `MotorLearn*`, `BurnIn*`, `Indirect*` and related families) gained
  generated firmware frontmatter.
- **New v5 data-capture documentation.** Documented the Central-i signal scope
  (`ScopeOn`, `ScopeGap`, `ScopeParams`, `ScopeStatus`, `ScopeAbout`,
  `ScopeUpload`) and the user-program `Print` statement, and reframed the
  **Data recording** overview to group its three capture mechanisms — the
  triggered recorder (`Rec*`), the continuous logger (`Logger*`), and the
  Central-i scope (`Scope*`).

### Changed / Fixed — firmware-grounded audit

247 keyword pages were corrected and completed against the firmware that
implements them (v4 and v5), each change verified against the firmware behavior
and independently re-checked:

- **Central-i:** `CIDeviceType` is rejected while a port is connected (error
  214), with the simulation-class encodings, power-on default, and 12-port
  status window corrected; `CIStatus`/`CIDisconnect`/`CIGlobalStat`/
  `CIOfflineSend` aligned to firmware.
- **System / status:** `AllStat` works over all four channels and rejects a
  function-type keyword (error 178); `ParamAbout` returns a single parameter's
  min/max/default (assignment-form mandatory); `ProductSN` updates `Identity`
  only at start-up; `About` streams the keyword-table definition; user-units
  group members conflict-check against embedded scaling (error 338, v5).
- **Control tuning:** filter / feed-forward / input-shaping / gain-scheduling
  pages corrected, including the CalcFilters motor-on gating (errors 102/87),
  force-filter validation (325/326), and the shaping/modulus fault (1032).
- **Gantry tuning:** corrected from a yaw-only model to the firmware's
  **per-axis** common/differential control model; v5 gain-scheduled arrays and
  ranges documented.
- **Auto-gain / auto-tuning:** legacy pages rewritten to firmware-exact
  behavior, ranges, defaults, and array sizes.
