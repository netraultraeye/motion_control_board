# Motion control board

## Features

 - Stepper control (3 motors, 1A, electronic current limit)
    - [Option for 4 motors?]
 - Connections for switch/photo-interruptors as needed. Remote power-off for photo-interruptors [all channels together].
 - Connections for low speed accessories, [angle sensors, VFL, RFID etc].
 - Maintaining position fully within firmware -- no dynamic interaction with host computer required.
 - Non-volatile, long life memory for position recording [FeRAM]
 - Use off-the-shelf cables, avoid in-house crimp/solder connections. [Molex Picolock, 1.5 mm, as used in VFL driver]
   - Picolock adapter for mounting magnetic angle accessory on nema 14/8 pattern
   - Picolock adapter for photo-interruptors to minimize connections / avoid manual soldering of many wires.
 - Multi-use part : for OCT module reference arm also. Common firmware with jumpers to configure for application.
   
## Constraints
  
  - Very space constrained for connections. [~120 mm accessible board edge length.]
  - Height limitation since some area has <2mm clearance from CCFL Z-motor.
  - Ensure not possible to connect incompatible signals [seperate function by pin count]
  - Should be able to install either before or after cable clamp. [Installing when CCFL installed may not be possible.]
  - Clearance around holes for pins/fasteners in base of frame to avoid damage to board.
  - Need to take into account height of folded edge of frame and associated clips on cover.
   
## Connections

| Type |  J-head | OCT module | D (upgrade **) | 'K' system | 
| :--: | :--:    | :--:       | :--:           | :--:       |
| Stepper (1A)                          | Turret         | Ref. arm  | Turret (1)    | Turret (1)
|                                       | Bypass         | ND filter | Turret (2)    | Turret (2)
|                                       | Cf.Focus       | -         | Bypass        | Bypass
|                                       |                |           |               | Cf.Focus
| 5-pin (switch/photo-interruptor)      | CCFL limit     | Z-limits  | -             | CCFL limit
|                                       | Bypass         | -         | -             | Bypass
|                                       | Door           | -         | -             | Door
| 4-pin accessory (data, 3.3V)          | Dual VFL       | ND angle  | Dual VFL      | Dual VFL
|                                       |                |           | Turret angle  | Turret angle
|                                       | Turret angle   | -         | Turret angle  | Turret angle
| 6-pin accessory (data, int, 5V, 3.3V) | Well RFID      | -         |               | Well RFID
|                                       | Objective RFID | -         |               | Objective RFID

(*) with adapter cable

(**) not a requirement but tabulated in any case

[TODO: linear potentiometer option, space permitting]




