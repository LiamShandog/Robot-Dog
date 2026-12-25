# Safety procedures

Status: draft, to be reviewed by Liam. Current scope: bench work with one motor.

## Stop rule

Smoke, smell, heat, odd noise or unexpected motion: **supply output off first**, then investigate. Don't touch the motor or board while powered.

## Every session

- [ ] Bench clear of loose metal, wire offcuts and flammables
- [ ] Motor clamped, nothing on the shaft unless the test calls for it
- [ ] Hair, sleeves and cables clear of the shaft
- [ ] Supply output button within reach
- [ ] Voltage and current limit set and checked **before** connecting the board
- [ ] Wiring changed only with supply output off
- [ ] USB connected and supply output off: **disconnect the supply leads from the board**. UM2516 warns that some supplies can overheat it otherwise

## First power-up (new board, wiring change or repair), no motor

- [ ] Pass criterion written down
- [ ] Solder joints inspected; no bridges or loose strands
- [ ] Multimeter: no short across the power input
- [ ] Polarity checked at the board
- [ ] Supply at 12 V, 0.5 A limit (within UM2516 ratings)
- [ ] Output on; watch the current reading. If it hits the limit, output off
- [ ] Nothing heating up

## First run of new firmware or motor

- [ ] No-motor power-up passed
- [ ] Firmware has a current limit and a way to disable the PWM outputs
- [ ] Current limit starts at 1 A; raise in small steps, only after understanding why
- [ ] First command is small and slow
- [ ] Check motor and MOSFET temperature between runs

## Measurement

- Logic analyzer on logic-level signals only. **Never on motor phases or the power rail.**
- Connect probes with power off.

## Motion and regeneration

A bench supply generally can't absorb current. Braking or back-driving a motor can raise the bus voltage: avoid hard stops and fast reversals, and watch bus voltage.

## Not yet covered (required before the leg moves under power, Phase 2)

- [ ] Hardware e-stop that cuts motor power
- [ ] Harness procedure. Rule: nothing new runs on the ground before it has run suspended
- [ ] LiPo handling, charging and storage. Rule: charge in a fire-safe bag, never unattended
- [ ] Higher voltage and current limits
