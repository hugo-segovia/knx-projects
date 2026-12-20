# 02 – Blinds (up / down / stop + position)

One push button controls three blinds: one in the bedroom and two in the living room.
Designed in **ETS6** and tested in **KNX Virtual**.

## Behaviour
- **Long press** → blind moves up / down to the end position
- **Short press** → stop (or one step)
- **Position telegram** (Group Monitor) → move to a position, e.g. 50 %
- Each blind works **independently**: one channel per blind, as shown in the last screenshot.

## Devices (manufacturer: KNX Association)
| Device | Individual address | Location | Setting |
|---|---|---|---|
| Push button KliX (D4) | 1.1.1 | Bedroom | CH-1, CH-2, CH-3: Blinds/Shutter – No Feedback |
| Blinds/Shutter Actuator (D2) | 1.1.2 | Distribution board | CH-1, CH-2, CH-3 |

## Group addresses
| Address | Name | DPT | Push button (sends) | Actuator (listens) |
|---|---|---|---|---|
| 0/0/1 | Bedroom – Up/Down | 1.008 | CH-1: Move | CH-1: Move |
| 0/0/3 | Bedroom – Stop | 1.007 | CH-1: Step/Stop | CH-1: Step/Stop |
| 0/0/2 | Bedroom – Position | 5.001 | – | CH-1: Position |
| 0/1/0 | Living room 1 – Up/Down | 1.008 | CH-2: Move | CH-2: Move |
| 0/1/1 | Living room 1 – Stop | 1.007 | CH-2: Step/Stop | CH-2: Step/Stop |
| 0/1/2 | Living room 1 – Position | 5.001 | – | CH-2: Position |
| 0/1/6 | Living room 2 – Up/Down | 1.008 | CH-3: Move | CH-3: Move |
| 0/1/7 | Living room 2 – Stop | 1.007 | CH-3: Step/Stop | CH-3: Step/Stop |
| 0/1/8 | Living room 2 – Position | 5.001 | – | CH-3: Position |

## What I learned
- An actuator only **receives** (W flag): a sensor such as a push button is needed to **send** (T flag).
- A KNX blind is not "up / down / stop": it uses **Move** (1 bit, 0 = up, 1 = down), **Step/Stop** (1 bit) and **Position** (1 byte).
- One actuator has several channels: one D2 drives all three blinds.
- A device keeps its individual address until it is reprogrammed or reset ("Device ex-factory" in KNX Virtual).
- Note: in a real home each room would have its own push button. KNX Virtual has only one D4, so one push button controls all three blinds here.

## Screenshots
![Push button objects](01-ets-pushbutton-objects.png)
![Actuator objects](02-ets-actuator-objects.png)
![Push button parameters](03-ets-pushbutton-parameters.png)
![KNX Virtual – devices loaded](04-kv-configuration-loaded.png)
![KNX Virtual – three blinds at different positions (50 %, fully down, partly down)](05-kv-blinds-positions.png)
