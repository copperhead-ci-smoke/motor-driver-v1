# motor-driver-v1

# Mini traction motor drive (100 V-class LEV)

Design a compact three-phase PMSM motor drive development board in the
architecture of a light-EV traction controller: 100 V-class power stage,
separate 12 V vehicle auxiliary supply for logic, CAN for the vehicle bus,
ride-by-wire throttle input.

## Requirements

- STM32G431 (or similar Cortex-M4 with advanced motor-control timers) as the
  controller, FOC-capable pinout: three complementary PWM pairs, ADC channels
  for current/voltage/temperature sense.
- DRV8353RS three-phase smart gate driver (SPI-configurable, 100 V rated)
  driving six discrete 100 V N-channel MOSFETs (D2PAK), sized for 48–72 V
  nominal DC link at up to 20 A phase current.
- DC-link input on screw terminals: input fuse, TVS clamp, bulk electrolytic
  and ceramic decoupling. High-voltage domain kept distinct from logic domain.
- Phase current sensing on two low-side shunts into the gate driver's
  integrated current-sense amplifiers, routed to MCU ADC pins.
- DC-link voltage sense divider to an ADC pin.
- Logic power from a separate 12 V auxiliary input (vehicle 12 V system, so
  logic stays alive while the DC link is disarmed): reverse-polarity
  protection, buck to 5 V, LDO to 3.3 V.
- Two protected low-side drivers (flyback diodes) for a precharge relay coil
  and a main contactor coil, MCU-controlled.
- Hall-sensor position input header (5 V tolerant, filtered).
- Ride-by-wire throttle input: two ratiometric analog channels (dual-output
  hall throttle) with RC filtering to ADC pins for plausibility checking.
- Motor temperature NTC input and an onboard bridge NTC, both to ADC pins.
- CAN-FD transceiver on a 4-pin header for the vehicle bus.
- SWD header, one "armed" status LED, one fault LED tied to the gate driver's
  nFAULT.

Target: 4-layer board, parts orderable from major distributors, hand-assembly
feasible (D2PAK FETs, 0603 passives elsewhere).
