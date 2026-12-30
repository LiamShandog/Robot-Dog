# Cobra CM-4510 motor profile on the B-G431B-ESC1
2026-12-30 · C (driver), E · B-G431B-ESC1, damaged: capacitor missing near the + pad · Firmware: ST Motor Profiler firmware (standalone tool; exact version not recorded) · Config file: none saved to the repo

## Question this test answers
Can ST's Motor Profiler run the Cobra on this damaged board, and what motor parameters does it measure?

## Setup
- Cobra CM-4510 motor on the three phase outputs
- Bench supply set for 12 V (1 A current limit advised; the setting used was not recorded)
- USB to the PC running Motor Profiler

Profiler inputs:

| Input | Value |
|---|---|
| Pole pairs | 7 (from a retailer listing for the CM-4510/28: 14 magnet poles; magnet count not recorded) |
| Max speed (RPM) | 4000 |
| Max current (Apk) | 2 |
| VBus (V) | 12 |
| Magnetic | SM-PMSM |

## Procedure
Connect in Motor Profiler, then Start Profile.

## Pass criterion (written before running)
None was written before this run.

## Results
The profile completed and the motor ran.

| Parameter | Value (as shown by the tool) |
|---|---|
| Rs | 0.1 ohm (flagged orange) |
| Ls | 0.04 mH (flagged orange) |
| Ke | 1.81 Vrms/kRPM |
| Vbus measured | 12.07 V |
| Friction | 387.87 nN·m·s |
| Inertia | 20.95 nN·m·s² |
| Max speed | 3680 RPM |

![Motor Profiler results](../images/2026-12-30-cobra-motor-profile.png)

Cross-check: a listed Kv of 420 RPM/V gives about 1.68 Vrms/kRPM (1000 / 420 / sqrt 2). The measured Ke is about 8% higher.

Raw data: the screenshot above  ·  Script: none

## Conclusion: INCONCLUSIVE as a formal test
No pass criterion was written beforehand. The profile did complete, which shows the board can drive the motor at this low current.

Rs and Ls are very low and were flagged by the tool; treat them as rough until checked another way. Heat on the motor and board was not recorded. This does not show the board is reliable at higher current with the capacitor missing.
