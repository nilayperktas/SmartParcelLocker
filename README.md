# Dual DMC8 Smart Parcel Locker

A two-compartment parcel locker simulated in DEEDS using two DMC8 processors programmed in Assembly. The system supports parcel deposit and pickup, checks whether each compartment is occupied, and allows one compartment to be unlocked at a time.

## How it works

1. The left DMC8 reads the PIN, locker selection, and operation when `CONFIRM` is pressed. If the PIN is valid, it sends a request to the right DMC8.
2. The right DMC8 checks occupancy and whether a lock is already active. It returns an acknowledgment and a result. Both controllers poll their inputs to complete the `REQ`/`ACK` handshake.
3. The left DMC8 shows the result on `STATUS`, `ACCEPTED`, and `DENIED`. The right DMC8 controls `UNLOCK1` and `UNLOCK2`.

The alarm LED flashes if a door opens without unlock permission or if three consecutive PIN attempts are incorrect.

## Files

| File | Purpose |
| --- | --- |
| [DEEDS circuit](Dual%20DMC8%20smart%20Locker%20System.pbs) | Complete schematic with both controller projects embedded. |
| [User_Controller_PinAlarm.mc8](User_Controller_PinAlarm.mc8) | Assembly for the left DMC8. |
| [Locker_Controller.mc8](Locker_Controller.mc8) | Assembly for the right DMC8. |
| [SmartParcelLocker_Report.pdf](SmartParcelLocker_Report.pdf) | Design, Assembly logic, comparison with Chapter 4, and test procedures. |

## Run the simulation

1. Install [DEEDS](https://www.digitalelectronicsdeeds.com/downloads.html) on Windows. The project was developed with Deeds-DcS and Deeds-McE 3.02.349.
2. Extract the project folder and open `Dual DMC8 smart Locker System.pbs` with **Deeds-DcS**. The controller projects are embedded. To reload a controller, right-click it, choose **Load Microcomputer Project**, then load `User_Controller_PinAlarm.mc8` on the left and `Locker_Controller.mc8` on the right.
3. Choose **Simulation by Animation** using the blue Play button. Enable clock animation with the clock icon near the frequency field, and move the animation speed slider to approximately **20 kHz**. This is the interactive playback rate for the simulator.
4. Set `DOOR1_OPEN`, `DOOR2_OPEN`, `OCCU1`, and `OCCU2` to `0` to begin with both compartments closed and empty. Choose a locker and enter its demonstration PIN using the table below.
5. Set `MODE = 0` to deposit a parcel or `MODE = 1` to pick one up. Press and release `CONFIRM` once and check `STATUS` and the `UNLOCK` indicators.
6. Simulate the door position with `DOOR1_OPEN` or `DOOR2_OPEN` (`1` for open). After a deposit, set the corresponding `OCCU` switch to `1`. After pickup, set it to `0`. Finish by setting the door switch to `0` and pressing `CLOSE` to relock.

| `LOCKER` | Compartment | Demo PIN |
| --- | --- | --- |
| `0` | 1 | `6` |
| `1` | 2 | `9` |

## Expected results

| `STATUS` | Meaning |
| --- | --- |
| `0` | Idle, or briefly clearing the display before a response. |
| `1` | Accepted, with unlock permission for the selected compartment. |
| `2` | Incorrect PIN. No request is sent to the locker controller. |
| `3` | Deposit blocked because the selected compartment is occupied. |
| `4` | Pickup blocked because the selected compartment is empty. |
| `5` | Busy. An unlock permission is already active. |

`ACCEPTED` and `DENIED` show the last decision. `UNLOCK1` and `UNLOCK2` show the current lock command. `CLOSE` clears the lock command, so the previous `STATUS` can remain on screen until the next request.

### Suggested demonstration

| Test | Action | Expected behavior |
| --- | --- | --- |
| Deposit | With both locks idle, select locker 1, `MODE = 0`, PIN `6`, and `OCCU1 = 0`. Press `CONFIRM`. | `STATUS = 1`, `ACCEPTED = 1`, `UNLOCK1 = 1`. While the lock is authorized, `DOOR1_OPEN = 1` should leave the alarm off. |
| Finish deposit | Set `OCCU1 = 1` and `DOOR1_OPEN = 0`, then press `CLOSE`. | `UNLOCK1 = 0`. |
| Occupied deposit | Repeat the deposit request with `OCCU1 = 1`. | `STATUS = 3`, `DENIED = 1`. |
| Pickup | With `OCCU1 = 1`, set `MODE = 1` and confirm PIN `6`. Finish with `OCCU1 = 0`, close the door sensor, then press `CLOSE`. | `STATUS = 1` and `UNLOCK1 = 1` on approval, followed by `UNLOCK1 = 0` after closing. Repeating the pickup with `OCCU1 = 0` gives `STATUS = 4`. |
| Door alarm | With both locks idle and PIN alarm cleared, set either door switch to `1`. Return it to `0`. | The red indicator flashes while the door is open without authorization and turns off when it closes. |
| PIN alarm | With both doors closed and `LOCKER = 0`, use PIN `5` and press and release `CONFIRM` three separate times. Then confirm with PIN `6`. | Each invalid confirmation produces `STATUS = 2`. The third consecutive invalid confirmation enables the alarm. A valid PIN clears the PIN-alarm condition. |
| Busy | While unlock permission for locker 1 is active, select locker 2 and confirm with PIN `9`. | `STATUS = 5`. Locker 1 retains its permission and locker 2 remains locked. |

## Technical reference

The REQ/ACK parallel link and polling follow the concepts in §§4.1.2 and 4.3 of Donzellini, Garavagno, and Oneto, [*Introduction to Microprocessor-based Systems Design*, Chapter 4](https://www.digitalelectronicsdeeds.com/ipsmp/enipsmp_c4.html). The two-compartment locker scenario adds authentication before a request, an operation-specific response, a one-lock policy, and two alarm triggers.
