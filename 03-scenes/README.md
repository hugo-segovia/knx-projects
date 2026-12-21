# 03 – Scenes (cinema + leaving home)

One button press sets several lights and blinds at once.
Designed in **ETS6** and tested in **KNX Virtual**.

## Behaviour
- **Scene 1 – Cinema** (push button row 6): lights 1–3 off, cinema light dimmed to 25 %, blinds fully down
- **Scene 2 – Leaving home** (push button row 7): everything off, blinds fully down
- Each scene row on the push button has two keys: **A** = activate, **L** = learn
- **Learn:** set the room as you want it, press L → the scene controller stores the current state of every light and blind
- Lights, cinema light and blinds can still be controlled one by one
## How it works
1. The push button sends **one telegram** to address 0/2/0 (DPT 18.001), containing the scene number.
2. The **scene controller (D13)** has one channel per scene. The channel whose scene number matches sends its stored values to the normal command addresses of the actuators.
3. To **learn**, the D13 reads the **status objects** of the actuators (Info OnOff, Info Dimming Value, Info Position) through its Learn Objects.

## Devices (manufacturer: KNX Association)
| Device | Individual address | Location | Use |
|---|---|---|---|
| Push button KliX (D4) | 1.1.1 | Entrance | CH-1 blinds · CH-2/3/5 lights 2/3/1 · CH-4 cinema light · CH-6/7 scenes 1/2 |
| Blinds/Shutter Actuator (D2) | 1.1.2 | Distribution board | CH-1–3: three blinds moving together |
| Dimming Actuator (D0) | 1.1.3 | Distribution board | CH-1: cinema light |
| Switching Actuator (D7) | 1.1.4 | Distribution board | CH-1–3: lights 1–3 |
| Scene Controller (D13) | 1.1.5 | Distribution board | CH-1: scene 1 · CH-2: scene 2 |

## Group addresses
| Address | Name | DPT | Sent by | Received by |
|---|---|---|---|---|
| 0/0/1 | Cinema light – On/Off | 1.001 | Push button CH-4 | Dimmer |
| 0/0/3 | Cinema light – Dimming | 3.007 | Push button CH-4 | Dimmer |
| 0/0/4 | Cinema light – Value status | 5.001 | Dimmer (Info Dimming Value) | D13 Learn Object 5 |
| 0/0/5 | Cinema light – Value | 5.001 | D13 Scene Object 5 | Dimmer |
| 0/1/0 · 0/1/2 · 0/1/4 | Lights 1–3 – On/Off | 1.001 | Push button / D13 Scene Objects 2–4 | Switching actuator |
| 0/1/1 · 0/1/3 · 0/1/5 | Lights 1–3 – Status | 1.001 | Switching actuator (Info OnOff) | D13 Learn Objects 2–4 |
| 0/1/6 | Blinds – Move | 1.008 | Push button CH-1 | Blinds actuator |
| 0/1/7 | Blinds – Position | 5.001 | D13 Scene Object 1 | Blinds actuator |
| 0/1/8 | Blinds – Step/Stop | 1.007 | Push button CH-1 | Blinds actuator |
| 0/1/9 | Blinds – Position status | 5.001 | Blinds actuator (Info Position) | D13 Learn Object 1 |
| 0/2/0 | Scenes | 18.001 | Push button CH-6, CH-7 | D13 CH-1, CH-2 |

## What I learned
- **Command and status always use separate group addresses**: one direction each.
- Status objects are **hidden by default**: they appear only after enabling them in the actuator parameters.
- An object **sends only to its first group address**; any others it only listens to.
- One group address carries all scenes: the scene number travels inside the telegram.
- Scene values are not typed in ETS: the scene controller **learns** them from the real state of the room.
- For blinds, 0 % = fully open and 100 % = fully closed.

## Screenshots
![Push button objects](01-ets-pushbutton-objects.png)
![Scene controller parameters](02-ets-scene-controller-parameters.png)
![Scene controller objects](03-ets-scene-controller-objects.png)
![Dimmer objects with status](04-ets-dimmer-objects.png)
![KNX Virtual – devices loaded](05-kv-configuration-loaded.png)
![KNX Virtual – scene 1 (cinema) active](06-kv-scene-1.png)
![KNX Virtual – scene 2 (leaving home) active](07-kv-scene-2.png)
