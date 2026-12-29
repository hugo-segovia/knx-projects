# 04 – Heating for 5 rooms (window contacts + HVAC modes)

Room-by-room heating with thermostats, a setpoint manager, a heat controller and valve actuators.
Opening a window switches the room to protection and closes its valve.
Designed in **ETS6** and tested in **KNX Virtual**.

## How it works
Each room is a control chain. Every arrow is a group address:

```text
Thermostat ──(user mode + setpoints)──► Setpoint manager D15 ◄── Window contact D11
     ▲                                          │ effective mode + setpoint
     │ actual mode + setpoint (feedback)        ▼
     └──────────────────────────── Heat controller D16 ──(valve %)──► Valve actuator D6 ──► Heat exchanger D17
```
- The **thermostat** sends the room temperature and what the user asks for (mode and setpoints).
- The **setpoint manager (D15)** decides the effective setpoint, taking the window into account.
- The **heat controller (D16)** compares setpoint and room temperature, sets the valve position and sends the actual values back to the thermostat.
- **Command, effective and actual values travel on separate group addresses**, like command and status in the previous projects.

## Topology
In KNX Virtual the thermostat D4 sits on a different TP segment from the HVAC devices, so the project uses a **line coupler**:

| Line | Devices |
|---|---|
| 1.0 (TP) | D4 thermostat (1.0.1) |
| 1.1 (TP) | **D5 line coupler (1.1.0)**, D16, D15, D6, D11, D17 and thermostats D21–D24 |

The coupler only passes the group addresses in its filter table, which ETS generates when the coupler is programmed.

## Rooms
| Room | Thermostat | Channel (D15/D16/D6/D11) | Group addresses | Tested |
|---|---|---|---|---|
| Entrance | D4 (1.0.1) | 1 | 0/0/x | ✅ |
| Living room 1 | D21 (1.1.3) | 2 | 0/1/x | ✅ |
| Living room 2 | D22 (1.1.8) | 3 | 0/4/x | ✅ |
| Bedroom 1 | D23 (1.1.9) | 4 | 0/2/x | ⚠️ see limitations |
| Bedroom 2 | D24 (1.1.10) | 5 | 0/3/x | ⚠️ see limitations |

## Group address pattern (same numbers in every room)
| No. | Name | DPT | Sent by | Received by |
|---|---|---|---|---|
| x/x/1 | Temperature | 9.001 | Thermostat | D16 |
| x/x/2 | User mode | 20.102 | Thermostat | D15 |
| x/x/3 | Heat setpoints (user) | 275.100 | Thermostat | D15 |
| x/x/4 | Cool setpoints (user) | 275.100 | Thermostat | D15 |
| x/x/5 | Effective mode | 20.102 | D15 | D16 |
| x/x/6 | Effective heat setpoint | 9.001 | D15 | D16 |
| x/x/7 | Actual mode | 20.102 | D16 | Thermostat |
| x/x/8 | Actual setpoint | 9.001 | D16 | Thermostat |
| x/x/9 | Actual heat/cool | 1.100 | D16 | Thermostat |
| x/x/10 | Heat valve | 5.001 | D16 | D6 |
| x/x/11 | Window | 1.002 | D11 | D15 |
| 0/7/0 | Heat/cool status (whole house) | 1.100 | D17 | D16 channels 1–5 |

## Tests
| Test | Result |
|---|---|
| Comfort mode, setpoint above room temperature | Valve opens (75.3 % in the Group Monitor), channel shown in red |
| Window open (x/x/11 = 0) | Effective mode = protection, valve 0 %, heating stops |
| Several rooms at once | Each room heats independently |

## Known limitations (KNX Virtual)
- The application download to the simulated thermostats **D23 and D24** failed, so bedrooms 1 and 2 are configured in ETS but were not tested.
- The window contacts were simulated by writing to the window group addresses from the ETS Group Monitor.
- The simulated room temperature stayed at 17–18 °C during the tests; the valve position proves the control works.
- Outside temperature was fixed at 17 °C, so frost protection (8 °C) never had to act. Economy mode is not implemented in KNX Virtual.
- The ETS project file is password-protected because it contains a KNX Secure device (the coupler). Project password: `Acoplador`.
  
## What I learned
- How a KNX HVAC chain works: **user → effective → actual**.
- **Topology matters**: devices on another segment need a line coupler, and individual addresses must match the real line.
- A **KNX Secure** device (the coupler) can be commissioned in plain mode by turning off secure commissioning.
- Using a **consistent group address pattern** makes 5 rooms (60+ addresses) easy to check and maintain.
- Troubleshooting with the **Telegram Tracer and the Group Monitor**: follow the signal link by link until it stops.
- An open window contact is not an error: it is the protection function doing its job.

## Screenshots
![Topology](01-ets-topology.png)
![D15 parameters](02-ets-d15-parameters.png)
![D16 objects](03-ets-d16-objects.png)
![Group addresses](04-ets-group-addresses.png)
![KNX Virtual – devices loaded](05-kv-configuration-loaded.png)
![KNX Virtual – three rooms heating](06-kv-heating-three-rooms.png)
![KNX Virtual – independent rooms](07-kv-independent-rooms.png)
![KNX Virtual – windows open, heating off](08-kv-windows-open.png)
![Group Monitor – valve 75.3 % / 0 %](09-ets-group-monitor-valve.png)
