# Design choices: EtherCAT motor controller

Requirements say *what* the board must do. This file says *how*. Each choice points to the requirement it serves in `requirements_and_constraints.md`.

Test: could a different solution also meet the requirement? Then it belongs here.

## Decided

| Choice | Serves requirement | Reason | Alternatives |
|---|---|---|---|
| EtherCAT slave chip: LAN9252I/PT | EtherCAT communication | Industrial temperature range, leads can be soldered by hand, same chip family as the evaluation board. The company also uses the LAN9252. | LAN9252 in QFN package, ET1100 |
| Microcontroller: STM32G474RET6 | Control, EtherCAT, configuration | Motor-control peripherals, solderable by hand, same chip as on the NUCLEO-G474RE development board. | LQFP80 version if pins run out |
| Logic power: main bus in normal use, 5 V via USB-C when the bus is not connected | Operating voltage range, programming and debugging | No extra 5 V cable to each joint, and the logic can still be used on the bench without the bus. | USB-C only, bus only |
| Brake resistor with chopper | Maximum bus voltage, braking energy | Capacitors alone would need about 0.29 F to absorb 120 J between 48 V and 56 V, which isn't realistic. | Larger bus capacitors, shared bus, battery |
| Keyed connector | Reverse polarity | Simple mechanical protection. Only works if every supply uses this connector. | Protection circuit |
| Magnetic absolute encoder | Position at power-up, holding still | Gives the position directly at power-up. Sensorless control doesn't work well at standstill. | Optical encoder, Hall sensors, sensorless |
| Field-oriented control (FOC) | Current accuracy, position accuracy | Smooth torque at low speed and standstill. | Six-step (trapezoidal) control |

## Still open

| Design value | Serves requirement | What it depends on |
|---|---|---|
| How the bus supply and USB-C are combined | Operating voltage range, programming and debugging | Both can be connected at once. They must not feed into each other, and the ground path from the bus to a connected laptop needs checking. |
| When the bus supply for the logic is added | Operating voltage range, behavior below 18 V | First board version or a later one. Until then, the logic needs USB-C, also when the motor runs. |
| Chopper switch-on and switch-off voltage | Maximum bus voltage | Highest supply voltage including tolerance, and the 56 V limit |
| Brake resistor value and power | Braking energy | Stop energy, lowering the arm, how often it brakes |
| Undervoltage lockout thresholds | Behavior below 18 V | Gate driver and logic converter. Logic must stay on longer than the motor stage to report the fault. |
| Absolute maximum voltage and TVS | Surges | Calculated spikes from hot plugging, braking and disconnects |
| MOSFET and capacitor voltage ratings | Surges, maximum bus voltage | Clamping voltage of the TVS, plus margin |
| Bus capacitance | Operating voltage range | Switching current of the motor stage |
| Inrush limiting, for example pre-charge | Maximum inrush current | Bus capacitance |
| Input protection, for example a fuse | Behavior above maximum input current | Maximum input current |
| Connector type, for example XT60 | Reverse polarity, input current | Maximum input current and inrush |
| Encoder position, and one or two encoders | Position at power-up, position accuracy | FOC needs the motor shaft angle. But one motor turn is only 1/160 of a joint turn, so a single-turn encoder there doesn't give the joint position at power-up. |
| How the limits are enforced | Current, torque, speed and position limits | Accuracy of the current measurement and torque constant. For the shoulder, 25 A could exceed the gearbox limit of 229 Nm if gear losses are low. |
| Brake resistor on the board or external | Braking energy | Heat, board size. An external resistor can be matched to each joint. |
| Brake output circuit | Brake output, E-stop behavior | Voltage and current of the brake |
