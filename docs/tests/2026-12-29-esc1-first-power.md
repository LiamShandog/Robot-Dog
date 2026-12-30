# B-G431B-ESC1 first bench power-up after power-lead soldering (no motor)
2026-12-29 · C (driver) · B-G431B-ESC1, damaged: capacitor missing near the + pad · Firmware commit: n/a (as already on board) · Config file: none

## Question this test answers
Does the board power up from the bench supply, with a normal 10 V rail, after the soldering damage?

## Setup
- Bench supply at 12 V, 0.5 A current limit, on the board's + and - pads
- No motor. Multimeter on DC volts
- Known damage: one small ceramic capacitor missing next to the + pad. Suspected to be C41 (0.22 uF, L7986 input), not confirmed
- + pad has a small notch of missing copper
- Powered with the capacitor missing; risk accepted

## Procedure
Power on, watch supply current and LEDs, measure L2 to the - pad.

## Pass criterion (written before running)
12 V in, supply never hits 0.5 A, nothing heats or smells, about 10 V at L2.

## Results
| Measurement | Value |
|---|---|
| Supply voltage, set (V) | 12 |
| Supply current (A) | 0.057-0.067 |
| Voltage at L2 (V) | 9.85 |
| LEDs | 2 green on, red flashing |
| Heat / smell | none |

Raw data: none (values read by hand)  ·  Script: none

## Conclusion: PASS
All parts of the pass criterion met.

This is a no-load test. It does not show the regulator is reliable without the capacitor, under load or while switching a motor.
