# Interfaces: EtherCAT motor controller

**Status: draft.** This file lists everything that connects to the board, and the main connections between blocks on it. Requirements are in `requirements_and_constraints.md`, the reasons behind choices in `design_choices.md`.

- Direction is seen from the board (external) or from the microcontroller (internal).
- *Proposal* means it isn't decided in the other two files yet.
- `TBD` means unknown.

## External interfaces

| ID | Interface | Connects to | Direction | Signals | Electrical | Connector | Status |
|---|---|---|---|---|---|---|---|
| X1 | Main bus supply | 24 V or 48 V supply of the arm | Power in, also back to the bus while braking | V+, GND | 18-56 V. Input current and inrush TBD. | Keyed, for example XT60 | Connector type open |
| X2 | Motor phases | Three-phase BLDC motor | Power out | U, V, W | 15 A continuous, 25 A for 2 s | TBD | Ratings set |
| X3 | Brake resistor | Brake resistor, if external | Power out | R+, R- | Up to 56 V. Current follows from the resistor value, TBD. | TBD | On board or external still open |
| X4 | Holding brake | Brake in the joint | Power out | BRAKE+, BRAKE- | Voltage and current TBD. Off when power is lost. | TBD | Waits for the choice of brake |
| X5 | EtherCAT in | Master or previous drive | In and out | TX+, TX-, RX+, RX- | 100BASE-TX, through magnetics | TBD, RJ45 or smaller | Connector open |
| X6 | EtherCAT out | Next drive | In and out | TX+, TX-, RX+, RX- | 100BASE-TX, through magnetics | TBD, same as X5 | Connector open |
| X7 | Encoder | Magnetic absolute encoder, one or two | Mostly in | Supply, GND, data signals TBD | Supply voltage, protocol and cable length TBD | TBD, none if the encoder is on the board | Protocol, position and number open |
| X8 | USB-C | Laptop or 5 V supply | Power in, data TBD | VBUS, GND, CC1, CC2, D+ and D- (*proposal*) | 5 V. Powers the logic only, not the motor. | USB-C | Power decided, data open |
| X9 | Debug | Debug probe | In and out | SWDIO, SWCLK, NRST, 3.3 V reference, GND. SWO and UART are optional. | 3.3 V | TBD | *Proposal* |
| X10 | E-stop input | E-stop circuit of the arm | In | TBD | TBD | TBD | *Proposal*. The E-stop could also cut the bus supply instead. |
| X11 | Motor temperature sensor | Sensor in the motor | In | TEMP, GND | TBD | TBD | *Proposal*, no requirement yet |
| X12 | Status LEDs | User | Out | EtherCAT run, link/activity per port, drive status, fault | - | - | *Proposal*, requirement is TBD |

## Internal interfaces

| ID | From | To | Type | Signals | Notes | Status |
|---|---|---|---|---|---|---|
| I1 | STM32G474 | LAN9252 | SPI, microcontroller is master | SCK, SI, SO, SCS# | LAN9252 allows up to 80 MHz, but only 30 MHz for the normal read command. Clock speed TBD. | *Proposal* |
| I2 | LAN9252 | STM32G474 | Digital | IRQ | Can be set to push-pull or open-drain | *Proposal* |
| I3 | LAN9252 | STM32G474 | Digital | SYNC0, SYNC1 | Distributed clock signals, to line up the control loop with the EtherCAT cycle | *Proposal* |
| I4 | STM32G474 | LAN9252 | Digital | RST# | Active low. The LAN9252 can also pull it low itself, so drive it open-drain. | *Proposal* |
| I5 | LAN9252 | EEPROM | I2C | EESCL, EESDA | Holds the EtherCAT device configuration. The size strap (E2PSIZE) must match: low for 1-16 Kbit, high for 32 Kbit-4 Mbit. It shares a pin with the run LED. | Size TBD |
| I6 | STM32G474 | Gate driver | PWM | 3 high side, 3 low side | From an advanced motor timer. PWM frequency and dead time TBD. | Gate driver TBD |
| I7 | STM32G474 | Gate driver | Digital | ENABLE | Must be off by default, also when the microcontroller is in reset or unpowered | *Proposal* |
| I8 | Gate driver | STM32G474 | Digital | FAULT | To the break input of the motor timer, so the PWM stops without firmware | *Proposal* |
| I9 | Current measurement | STM32G474 | Analog | Phase currents, 2 or 3 | Must cover more than ±25 A. Method and accuracy TBD. | TBD |
| I10 | Bus voltage divider | STM32G474 | Analog | VBUS_SENSE | Must read above 56 V, to see overvoltage | Range TBD |
| I11 | Temperature sensors | STM32G474 | Analog | Motor stage, brake resistor | Number and location TBD | *Proposal* |
| I12 | STM32G474 or comparator | Chopper switch | Digital | CHOPPER | Switches the brake resistor. Switching voltages TBD. | Firmware or hardware control open |
| I13 | STM32G474 | Brake output switch | Digital | BRAKE_EN | Off by default, so the brake engages | Circuit TBD |
| I14 | Watchdog | Gate driver and brake output | Digital | SAFE_OFF | Switches both off within 10 ms if the firmware hangs or logic power is lost, without help from the firmware. Must stay off afterwards. | Circuit TBD |
| I15 | STM32G474 | Parameter storage | Internal flash or external memory | TBD | Keeps the parameters after power-off | TBD |

## Power rails

| Rail | Source | Feeds | Value | Status |
|---|---|---|---|---|
| VBUS | X1 | Motor stage, chopper, logic converter | 18-56 V, 24 V or 48 V nominal | Range set |
| 5 V | Logic converter from VBUS, or USB-C | 3.3 V regulator, possibly the encoder | 5 V, current TBD | How the two sources are combined is open |
| 3.3 V | Regulator from 5 V | STM32G474, LAN9252, EEPROM | 3.3 V, current TBD | *Proposal* |
| Gate drive supply | TBD | Gate driver | TBD | Depends on the gate driver |
| Brake supply | TBD | X4 | TBD | Depends on the brake |

## EtherCAT data (cyclic)

A starting point that assumes the CiA 402 drive profile. The profile itself is still TBD in the requirements.

| Direction | Object | Name | Type | Unit |
|---|---|---|---|---|
| Master to drive | 0x6040 | Controlword | UINT16 | - |
| Master to drive | 0x6060 | Modes of operation | INT8 | - |
| Master to drive | 0x607A | Target position | INT32 | TBD |
| Master to drive | 0x60FF | Target velocity | INT32 | TBD |
| Master to drive | 0x6071 | Target torque | INT16 | 0.1% of rated torque |
| Drive to master | 0x6041 | Statusword | UINT16 | - |
| Drive to master | 0x6061 | Modes of operation display | INT8 | - |
| Drive to master | 0x6064 | Position actual value | INT32 | TBD |
| Drive to master | 0x606C | Velocity actual value | INT32 | TBD |
| Drive to master | 0x6077 | Torque actual value | INT16 | 0.1% of rated torque |
| Drive to master | 0x603F | Error code | UINT16 | - |

Settable parameters (motor data, gear ratio, encoder offset and direction, limits, control gains) are set over EtherCAT, for example with SDOs. Object list TBD.

## Open points

| Question | Affects |
|---|---|
| Which encoder, how many, and on the board or on a cable? | X7 |
| Does the E-stop get its own input, or does it cut the supply? | X10, I14 |
| Is USB-C for power only, or also for data? | X8, X9 |
| Which connector for EtherCAT? RJ45 is large for a robot joint. | X5, X6 |
| Which brake, and which voltage does it need? | X4, I13, brake supply |
| Which gate driver? | I6, I7, I8, gate drive supply |
| Which drive profile does the company's master expect? | EtherCAT data |
| Do all signals fit on the 64 pins of the STM32G474RET6? Make a pin assignment. | All internal interfaces |
