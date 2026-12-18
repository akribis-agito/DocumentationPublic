---
summary: Number of bits of the absolute encoder reading.
last_updated: '2026-12-16'
doc_revision: '2026.12'
---
# EncAbsBits/AuxEncAbsBits

Number of bits of the absolute encoder reading.

## Overview

`EncAbsBits` defines the number of bits in the single-turn-plus-multi-turn word read from an absolute encoder. It applies only when the encoder type ([EncType](EncType-AuxEncType.md)) is an absolute encoder — EnDat 2.2 (`EncType=3`), BiSS-C (`EncType=6`) or Tamagawa (`EncType=8`). The bit count tells the controller (and the encoder-interface hardware) how wide the absolute word is, which fixes the unsigned range of the raw reading and the point at which it rolls over. `AuxEncAbsBits` is the auxiliary-encoder counterpart and operates the same way.

Range 12–45 bits, default 22.

## How it works

`EncAbsBits` is consumed in two places.

**1. It configures the encoder-interface hardware.** When `EncAbsBits` (or the encoder type) is written, the firmware programs the interface with `EncAbsBits − 1`:

- On the standalone controller it writes `EncAbsBits − 1` to the encoder-length register.
- On central-i it builds a configuration word whose low 6 bits hold `EncAbsBits − 1` together with the protocol selector (BiSS-C / EnDat) in the next byte, and sends it to the remote encoder interface. Because only 6 bits carry the length, the hardware-programmable width tops out at 64 bits even though the keyword range stops at 45.

**2. It defines the rollover modulus used when the position is accumulated.** Each control cycle the absolute reading is turned into an incremental delta, and the firmware needs to know the value at which the unsigned word wraps. That modulus is precomputed once, when `EncAbsBits` or [EncAbsMB](EncAbsMB-AuxEncAbsMB.md) is written, as

$$\text{ReadingCycle} = 2^{\,\text{EncAbsBits} - \text{EncAbsMB}}$$

`ReadingCycle` is the size of one full turn of the masked absolute word. If `EncAbsBits ≥ 32` the firmware sets `ReadingCycle = 0`, because the value does not fit its 32-bit storage. See [32-bit words](#32-bit-words).

Each control cycle the raw reading is first right-shifted by [EncAbsMB](EncAbsMB-AuxEncAbsMB.md), then direction-handled, then accumulated; the delta between consecutive cycles is corrected by ±`ReadingCycle` when the masked reading wraps past its top or bottom quarter. So `EncAbsBits` indirectly sets both ends of the wrap window.

The bit layout the controller assumes for an absolute word is:

![Absolute-encoder word bit layout](EncAbsBits-layout.svg)

The full word is `EncAbsBits` wide. The lowest `EncAbsMB` bits are discarded; what remains is the meaningful position. The high bits act as the multi-turn count and the low bits as the single-turn (within-one-revolution) position — see [EncAbsMB](EncAbsMB-AuxEncAbsMB.md) for the multi-turn split. The controller treats this as one contiguous word: it does **not** decode the multi-turn and single-turn halves separately, and `EncAbsMB` is a count of low bits to discard, not a selector for how many multi-turn bits the encoder carries. If the encoder reports more single-turn resolution than you want to accumulate, raise `EncAbsMB`; the high/low naming is only a description of where the turn boundary falls in the masked word.

Changing `EncAbsBits` on a brushless motor invalidates the commutation (the count-to-electrical-angle mapping changes), so the controller flags that commutation must be repeated.

### 32-bit words

A 32-bit word reaches 2^31 counts in the middle of its range (2147.48 mm at 1 nm per count). How the upper half is read depends on the product and firmware:

| Product | Position at power-up with a raw word of 2^31 or more |
|---|---|
| AGM800 and AGM800-EC, firmware with the unsigned-word fix (see the release notes) | The unsigned word, so the same as after travelling there |
| AGM800 and AGM800-EC, earlier firmware | 2^32 counts too low: the word is read as signed |
| Standalone controllers | The word is read as signed; positions are 32-bit |

With the fix:

- The position counts continuously across 2^31 and across the encoder's own wrap (from 2^32 − 1 to 0), for any `EncAbsMB`.
- The word itself still repeats after 2^32 counts. If the travel crosses the encoder's own wrap, power-up on the two sides of it gives positions one full word apart. Mount or preset the encoder so that the travel does not cross the wrap.
- With [EncDir](EncDir-AuxEncDir.md) reversed, the reading is the negative of the word, because `ReadingCycle` is 0.
- [EncAbsVal](EncAbsVal-AuxEncAbsVal.md) is a signed 32-bit value, so it still reads negative from 2^31 counts when `EncAbsMB` is 0.

> [!warning]
> Updating to firmware with the fix moves the power-up position by 2^32 counts (2^(32 − `EncAbsMB`) with low bits removed) on every axis that stands at a raw word of 2^31 or more. Before updating, check [EncAbsOff](EncAbsOff-AuxEncAbsOff.md), the software limits and the taught points of axes with `EncAbsBits = 32`.

### BiSS-C frame and read cycle

For a BiSS-C encoder (`EncType=6`) the `EncAbsBits` data field is one field inside a larger serial frame that the controller clocks out of the encoder. Each cycle the master sends a clock burst and the encoder returns, in order: an acknowledge bit, a start bit, a single CDS (control-data) bit, the absolute position word, two error/warning status bits, and a CRC. The position word is `EncAbsBits` wide and is transmitted most-significant-bit first. `EncAbsBits` is what tells the controller where the data field ends and the trailing status and CRC bits begin, so an incorrect bit count misframes the whole reading. The two error/warning bits and a failed CRC are surfaced to the host through [EncStatReg](EncStatReg.md).

The firmware accumulates changes between processed absolute readings, rather than treating the encoder as an incremental counter. A control cycle does not guarantee a new valid absolute measurement: a remote may retain a word, transport may reject a frame, or error handling may predict position. See [EncAbsVal](EncAbsVal-AuxEncAbsVal.md) for retained-feedback behavior and [EncStatReg](EncStatReg.md) for diagnostic limits.

During the startup window, the accumulated feedback position is seeded from the processed absolute reading plus [EncAbsOff](EncAbsOff-AuxEncAbsOff.md). The countdown does not qualify that sample; it does not by itself prove the machine position is correct. Exception: on AGM800 and AGM800-EC, active standard AMP main Tamagawa feedback with [EncAbsErrTime](../07-absolute-encoder/EncAbsErrTime.md) `>= 0` is not seeded during the countdown and keeps its preceding position; only after the countdown does a reply that passed the Central-i CRC1 check in the current control cycle with clear quality bits set the position to the absolute reading plus `EncAbsOff`.

### Auxiliary encoder (AuxEncAbsBits)

`AuxEncAbsBits` configures the auxiliary absolute encoder identically. It feeds the same `2^(AuxEncAbsBits − AuxEncAbsMB)` rollover modulus for the auxiliary accumulation path and, on central-i, the auxiliary remote-encoder configuration word.

## Examples

```text
AEncAbsBits=26          ; 26-bit absolute encoder
AEncAbsBits             ; query the configured bit count
AAuxEncAbsBits=22       ; auxiliary absolute encoder is 22-bit
```

## See also

- [EncType](EncType-AuxEncType.md) — encoder type; `EncAbsBits` applies for absolute encoders (3, 6, 8)
- [EncAbsMB](EncAbsMB-AuxEncAbsMB.md) — low bits removed; combines with `EncAbsBits` to set the rollover modulus
- [EncAbsOff](EncAbsOff-AuxEncAbsOff.md) — offset added to the reading at power-up
- [EncAbsVal](EncAbsVal-AuxEncAbsVal.md) — processed absolute reading (after masking and direction)
- [Pos](../../10-motion/01-kinematics-status/Pos.md) — feedback position seeded from the absolute reading at power-up
