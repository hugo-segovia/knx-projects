# 01 – Basic Lighting (switching + dimming)

First KNX project: one push button switches and dims one light.
Designed in **ETS6** and tested in **KNX Virtual** (official KNX simulator).

## Behaviour
- **Short press** → light ON / OFF
- **Long press** → dim up / dim down
- **Value telegram** (Group Monitor) → set brightness, e.g. 50 %

## Devices (manufacturer: KNX Association)
| Device | Individual address | Location | Channel / setting |
|---|---|---|---|
| Push button KliX (D4) | 1.1.1 | Living room | CH-1: Dimming – No Feedback |
| Dimming Actuator (D0) | 1.1.2 | Distribution board | CH-1 |

## Group addresses
| Address | Name | DPT | Push button (sends) | Dimmer (listens) |
|---|---|---|---|---|
| 0/0/1 | Switching | 1.001 | Dimming: OnOff | OnOff |
| 0/0/3 | Dimming | 3.007 | Dimming: Dimming Control | Dimming Control |
| 0/0/5 | Value | 5.001 | – | Dimming Value |

## What I learned
- KNX Virtual only simulates **KNX Association** devices, not real-manufacturer ones.
- Group addresses link **single objects**, not whole channels, and the object sizes must match.
- Every group address needs at least **one sender and one receiver**.
- The push button's parameter decides which objects exist: in "Switching" mode there is no dimming object.
- Commissioning = download the individual address + application, then press the programming button.

## Screenshots
![Push button objects](images/01-ets-pushbutton-objects.png)
![Dimmer objects](images/02-ets-dimmer-objects.png)
![Push button parameters](images/03-ets-pushbutton-parameters.png)
![KNX Virtual – devices loaded](images/04-kv-configuration-loaded.png)
![KNX Virtual – light dimmed](images/05-kv-light-on.png)
