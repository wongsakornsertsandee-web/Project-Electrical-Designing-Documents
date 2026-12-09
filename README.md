# THE FINAL DESIGNING DOCUMENTS

## Mixing Tank Automation System

This project was part of my Electrical and Automation Engineering studies at HAMK. The goal was to document how the equipment in a mixing tank process connects to a Siemens S7-1500 PLC and how the control equipment fits inside the electrical cabinet.

The process includes a powder silo conveyor, a tank mixer, water and sodium hydroxide (NaOH) inlet valves, and a storage tank. The design covers both sides of the system: the power circuits that supply the equipment and the signals used to control and monitor it.

## What the system controls and measures

- **Motors.** The motor list identifies the powder silo conveyor as `M001` and the tank mixer as `M002`. It records the start command, running feedback, fault signal and safety switch for each motor.
- **Valves.** The water and NaOH inlets use pneumatically operated valves. Each valve has a solenoid for the control command and limit switches that report its open and closed positions.
- **Process measurements.** The instrumentation includes mixing tank weight and temperature, powder silo level detection, storage tank level and flow. For example, the weight transmitter `WT-512` sends a 4–20 mA signal representing the measured weight.
- **Control cabinet.** The layout shows the positions of the PLC, protective devices, terminals and cable ducts. It also shows where the KTP700 HMI is mounted on the cabinet door.

## How to read the drawings

The water inlet valve is a good starting point. Open the field device and I/O list and find loop `HS-510`. This entry groups the valve `HV-510` with its solenoid and position switches.

Next, open the electrical schematics and search for `HV-510`. The solenoid wiring shows how the valve receives a command. The switches `ZSO-510` and `ZSC-510` provide separate signals for the open and closed positions. This distinction matters because sending a command alone does not confirm that the valve has moved.

## Project documents

| Document | What to look for |
| --- | --- |
| [Electrical schematics](PLC1.pdf) | The 400 V AC supply, 24 V DC circuits, motor wiring and field device connections |
| [Control cabinet layout](Cabinet_layout_.pdf) | The physical arrangement of the PLC, terminals, cable ducts and door-mounted HMI |
| [Field device and I/O list](FIELDDEVICE%20LIST%20WITH%20IO.xlsx) | Loop tags, device descriptions, instrument models and PLC signal types |
| [Motor list](MOTOR%20LIST.xlsx) | Conveyor and mixer entries, motor specifications and control signals |
| [Cable list](Cables%20list.xls) | The cable schedule used alongside the electrical drawings |
