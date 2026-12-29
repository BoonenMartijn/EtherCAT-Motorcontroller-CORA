# Requirements and constraints: EtherCAT motor controller

A general servo drive for robot joints. Values that belong to one joint are settable parameters, not fixed requirements. The CORA shoulder joint is the reference application: the worst case that shows the drive is large enough.

## How to fill this in

- Give each line a number, a reason and a way to test it.
- Mark unknowns `TBD`, with how and when you'll find out.
- Priority: **M** = must, **N** = nice to have.
- Requirements say *what* the board must do. *How* it does that goes in `design_choices.md`.
- Fill in the lines that drive the most others first.

## Requirements

### Electrical input

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Nominal voltages | 24 V and 48 V | Common voltages for small servo drives, and the current and future voltages of the CORA joints. | At 24 V and at 48 V, run at continuous current for 30 minutes at 25 °C. Pass if all parts stay below their temperature limits and the drive doesn't fault. |  |
| Operating voltage range | 18-56 V | Covers 24 V and 48 V supplies with margin, stays below 60 V. Margin not yet verified. | Sweep the supply from 18 V to 56 V with the motor attached and loaded. Pass if it works at both ends. Needs an adjustable supply that reaches 56 V. |  |
| Behavior below 18 V | Motor stage switches off cleanly, reports the fault to the master and doesn't flicker on and off | MOSFETs can't switch on fully at low voltage and overheat. | Lower the supply slowly below 18 V, then raise it. Pass if the motor stage switches off once and the master receives the fault. |  |
| Surges | Survives hot plugging, braking and sudden disconnects without damage | These happen in normal use. | Do each event while measuring the bus with a scope. Pass if nothing is damaged and the drive still works. |  |
| Reverse polarity | Must not be possible to connect. Not survived electrically. | A reversed supply would destroy the board. | Try to connect the supply backwards, unpowered. Pass if it isn't possible. Check once that plus on the connector goes to plus on the board. |  |
| Input current, continuous | TBD |  |  |  |
| Input current, peak | TBD |  |  |  |
| Behavior above maximum input current | TBD |  |  |  |
| Maximum inrush current | TBD | Must not trip the supply or damage the connector. |  |  |

### Motor output

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Supported motors | Three-phase BLDC | Standard motor type for robot joints. | Run at least two different motors by changing only the parameters. |  |
| Continuous current | 15 A | Covers the reference application, which needs about 14 A. | At 48 V, run 15 A continuous for 30 minutes at 25 °C, measured with an external current probe. Pass if no part exceeds its temperature limit and the drive doesn't fault. |  |
| Peak current and duration | 25 A for 2 s | Covers the reference application, which needs about 22 A. | On the bench, motor without gearbox, shaft blocked, at 48 V, drive 25 A for 2 s. Pass if no fault and no part exceeds its temperature limit. |  |

### Braking

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Braking energy to handle | At least 120 J per stop, and 450 W while lowering a load | Reference application, losses ignored. See elaboration.md. | Repeat the worst-case braking cycle for 30 minutes. Pass if no part exceeds its temperature limit and the drive doesn't fault. |  |
| Maximum bus voltage | 56 V while braking | Top of the operating voltage range. | Measure the bus with a scope during a worst-case stop, and while lowering the worst-case load at top speed. Pass if it stays below 56 V. |  |

### Control

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Loop rates | TBD | | | |
| Current accuracy | TBD | | | |
| Position accuracy | TBD | | | |
| Speed accuracy | TBD | | | |

### Feedback

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Position at power-up | Known without homing | The arm can't always move safely to find its position. | Power off, move the joint, power on. Pass if the reported position is correct without moving. |  |
| Resolution | TBD | | | |
| Interface | TBD | | | |
| Cable length | TBD | | | |

### EtherCAT

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Cycle time | 1 ms (starting value) | Common for robot joints. To be checked against the master used by the company. | Run at 1 ms for 30 minutes under load. Pass if no cycle is missed and the drive doesn't fault. |  |
| Sync jitter | TBD | | | |
| Services | TBD | | | |
| Drive profile | TBD | | | |

### Configuration

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Settable parameters | Motor (pole pairs, torque constant), gear ratio, encoder offset and direction, limits, control gains | One drive design for different joints. | Change each parameter and check its effect, without new firmware. |  |
| Access and storage | Set over EtherCAT, kept after power-off | Joints can be configured without opening the arm. | Set the parameters, switch the power off and on, and read them back. |  |
| Missing or invalid parameters | Motor stays disabled and the drive reports a fault | A wrong motor or limit setting can damage the joint. | Start with empty and with invalid parameters. Pass if the motor can't be enabled. |  |

### Protection

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Current and torque limit | Settable per joint, up to 25 A | Protects the motor and gearbox of each joint. | Set a limit and command more. Pass if the measured current stays below it. |  |
| Speed limit | Settable per joint | Protects the motor and gearbox of each joint. | Set a limit and command more, at 56 V without load. Pass if the measured speed stays below it. |  |
| Position limits | Settable per joint | Protects the mechanical end stops. | Set limits and command a position outside them. Pass if the joint stays inside. |  |
| What counts as a fault | TBD | | | |
| Reaction time | TBD | | | |
| End state after a fault | TBD | | | |

### Safety

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Brake output | Voltage and current TBD. Off when power is lost, so the brake engages. | The joint needs a brake to hold the arm when the motor has no torque. The brake itself is part of the joint design. | Cut the power while the brake is released. Pass if the output switches off. |  |
| E-stop behavior | Motor torque is removed and the brake output switches off (proposal, to be confirmed) | Removing torque alone could let the arm drop. | On the bench, press the E-stop while the motor holds torque. Pass if torque is removed and the brake output switches off. Allowed time TBD. |  |
| Behavior when communication fails | After 10 ms without valid data (starting value, settable): controlled stop, then brake output off, then motor torque off. Reports a fault and doesn't restart by itself. | The microcontroller still works, so it can stop without a jerk or a drop. | Unplug the EtherCAT cable while the motor moves. Pass if it stops as described and stays stopped after reconnecting. |  |
| Behavior when firmware fails or logic power is lost | Motor stage and brake output switch off within 10 ms (starting value), without help from the firmware. Doesn't restart by itself. | A hung or unpowered microcontroller can't stop the motor. | Stop the firmware on purpose, and separately remove the logic power, while the motor runs. Measure the gate signals and brake output. Pass if both are off in time and stay off. |  |

### Thermal

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Ambient temperature | TBD | | | |
| Maximum part temperature | TBD | | | |
| Cooling | TBD | | | |

### EMC

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Noise immunity | TBD | | | |
| Emissions | TBD | | | |
| Grounding and shielding | TBD | | | |

### Test and service

| Item | Value | Reason | How to test | Priority |
|---|---|---|---|---|
| Programming and debugging | TBD | | | |
| Test points | TBD | | | |
| Status LEDs | TBD | | | |
| Firmware updates | TBD | | | |

## Constraints

| Area | Item | Limit | Imposed by |
|---|---|---|---|
| Mechanical | Board size | TBD | |
| Mechanical | Mounting | TBD | |
| Mechanical | Height | TBD | |
| Mechanical | Connector positions | TBD | |
| Mechanical | Vibration | TBD | |
| Motor | Voltage rating of any connected motor | At least 56 V on a 48 V bus | Maximum bus voltage |
| Supply | Voltages the arm provides | TBD | |
| Manufacturing | Fab limits | TBD | |
| Manufacturing | Layer count | TBD | |
| Manufacturing | Assembly method | TBD | |
| Parts | Availability | TBD | |
| Parts | Second sources | TBD | |
| Project | Budget | TBD | |
| Project | Deadline | TBD | |
| Project | Tools and lab access | TBD | |
| External | Communication | EtherCAT | The whole arm uses it |
| External | Company requirements | TBD | |
| External | Standards to follow | TBD | |

## Reference application: CORA shoulder joint

These numbers are not requirements for the drive. They show that its ratings are large enough, and they are the parameter settings for this joint. Items marked * are estimates.

| Item | Value | Source |
|---|---|---|
| Motor | Three-phase BLDC, 120 KV*, model not final | Planned |
| Torque constant | 0.069 Nm/A* | 8.27 / KV |
| Gearbox | Harmonic drive SHG-25-160, 160:1 | Mechanical design |
| Gear efficiency | 75%* | Assumption |
| Gearbox torque limits | 87 Nm rated at 2000 rpm, 140 Nm average, 229 Nm repeated peak | Datasheet |
| Gearbox input speed | 5600 rpm maximum, 3500 rpm average (grease) | Datasheet |
| Holding torque | 119 Nm, margin included | Mechanical design |
| Inertia at the joint | 16.5 kg m² (arm 11.2, rotor 2.6*, gearbox 2.7) | CAD, estimate, datasheet |
| Acceleration | 4 rad/s²* | Assumption |
| Top joint speed | 3.8 rad/s, no load at 48 V | 120 KV × 48 V / 160 |
| Continuous current needed | About 14 A | 119 Nm / 160 / 0.75 / 0.069 |
| Peak current needed | About 22 A | 185 Nm / 160 / 0.75 / 0.069 |
| Braking | 120 J per stop, 450 W while lowering | See elaboration.md |

**Limits to set for this joint:** joint torque at most 229 Nm, motor speed at most 5600 rpm.

**Check on the arm:** log the current during a worst-case acceleration. Pass if the peak stays below 25 A.

## Open TBDs

| Item | How to find out | By when |
|---|---|---|
| Input current, continuous and peak | Calculate from motor power and losses |  |
| Behavior above maximum input current | Decide after the input current is known |  |
| Maximum inrush current | Overcurrent behavior of the supply and rating of the connector |  |
| Brake output voltage and current | Datasheet of the brake chosen in the joint design |  |
| Kt and rotor inertia | Motor datasheet, or measure |  |
| Braking duty: how often, how long | Worst-case movement cycle of the arm |  |

