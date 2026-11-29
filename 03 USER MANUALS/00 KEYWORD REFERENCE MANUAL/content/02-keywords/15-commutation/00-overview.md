# Commutation

Commutation is the process of finding the electrical-angle offset of a DC brushless motor (with at least 3 phases). It ensures that, as the controller alternates the phase currents during motion, the applied current vector stays 90 electrical degrees from the magnetic field so that force/torque is produced efficiently.

![Establishing the electrical angle: ComtMode selects the method (search, Hall, absolute encoder or minimal-jumps search); StatReg bit 0 is set and normal motion allowed once a usable angle exists (the rough Hall angle at ComtStatus 300/400 for methods 3/4, or 100 / not-required 200 otherwise); ComtAng reports the angle in effect](commutation-overview.svg)

To commutate correctly the controller must know the motor electrical angle. This can come directly from Hall sensors, from a previously stored absolute-encoder reference, or be found by a search that applies a small command and observes the response. In the absence of Hall sensors the angle must be derived from the encoder, which is generally not aligned with the motor electrical phase, so an initialization (phasing) process is needed to align the two.

When commutation runs is configured by [ComtMode](ComtMode.md) (after power-on, on motor-on, both, or manual only); the process can also be re-triggered on request. The commutation-complete bit of [StatReg](../07-status-and-faults/StatReg.md) (bit 0) gates normal motion: for most methods it is set when commutation finishes ([ComtStatus](ComtStatus.md) `100`) or is not required (`200`), but for the Hall-start switching methods (`ComtMode[1]=3` or `4`) it is set already at the rough stage (`ComtStatus` `300`/`400`) so the axis can move immediately. The bit stays cleared, blocking normal motion, only before any usable angle is available (status `0`/`1`) or when commutation has failed (a negative status).

The category contains:

| No. | Keyword | Summary |
|-----|---------|---------|
| 1 | [ComtAng](ComtAng.md) | Instantaneous commutation (electrical) angle |
| 2 | [ComtMode](ComtMode.md) | Array of commutation settings (method and mode) |
| 3 | [ComtStatus](ComtStatus.md) | Commutation process status |
| 4 | [HallsValue](HallsValue.md) | Raw Hall-sensor state |
| 5 | [HallsAngle](HallsAngle.md) | Electrical angle mapped to each Hall state |
| 6 | [HallsAngleSw](HallsAngleSw.md) | How the HallsAngle entries are interpreted  |
| 7 | [HallOnlyFilt](HallOnlyFilt.md) | Filter for the Hall-only commutation angle |

## Choosing a phasing method in PCSuite

Start with the axis’s angle source. PCSuite offers the searches supported by the connected drive. A search can move the motor. Check the available travel and support gravity- or spring-loaded axes as required for commissioning.

| Angle source | How to use it |
|---|---|
| Incremental encoder | Jump to detent (method 0) uses a series of electrical steps to check the direction and distance moved. Minimal motion (method 5) narrows the angle range when limiting movement matters. |
| Absolute encoder (method 2) | Start from a commissioned electrical zero. On a drive with zero learning, use a method 0 learn pass to record the zero before relying on method 2. |
| Special encoder (method 3) | The encoder’s startup code gives a rough angle. Status 300 means the axis can move. Crossing the encoder index refines the angle. |
| Hall + encoder (method 4) or Hall only (method 6) | Method 4 starts from the Hall table, permits motion at status 400 and refines the angle at a suitable Hall transition. Method 6 uses the Hall angle continuously. |
| Known electrical angle (method 7) | Apply a known angle at the present position. The drive accepts it without a search or independent check. A wrong angle can destabilize an enabled axis. See [ComtMode](ComtMode.md) for input units. |

### Open-loop and closed-loop searches

**Open-loop search.** Methods 0 and 5 can use voltage or, where supported, regulated current. Enter the peak phasing current in mA for current-domain searches. Method 0 also offers voltage learning on supported drives. Enter the target current and the drive finds the required voltage before continuing into phasing. External-amplifier axes refuse voltage-domain phasing. [ComtStatus](ComtStatus.md) identifies the voltage-learning result, search window and final status separately.

**Closed-loop search.** First commission a stable position loop and check the travel needed for the measurement. Both searches use the data recorder.

- Hall state search moves the axis through the selected travel and records Hall transitions against electrical angle to measure the motor’s Hall table. A short sweep can miss transitions. Check the reported coverage. If the motor is enabled, PCSuite asks before turning it off to write the table.
- Minimum current search is useful when a spring or gravity loads the axis. It compares the current needed to hold one or more positions at different electrical angles. Choose curve fit or golden-section search. PCSuite offers this for sources other than user-defined angle when the drive reports a completion counter. If the measured angle deviation varies along the stroke, check encoder resolution, pole pairs and magnetic pitch.
- PCSuite applies a valid correction immediately. An incremental encoder keeps it for the session. An absolute encoder gets an updated zero. A corrected Hall table can be written only with the motor off. Check the status log for what was stored before saving parameters. If communication is interrupted, verify the phasing method, motor state and angle before continuing.

### Reading the result

[ComtAng](ComtAng.md) shows the live electrical angle. [ComtStatus](ComtStatus.md) gives the search progress, accuracy readings and outcome. The method 5 window remains visible after the search. For a fast run, compare the completion counter before and after the trigger to confirm the outcome.
