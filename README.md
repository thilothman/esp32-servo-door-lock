# ESP32 servo door lock

A wireless lock for my room door. The door is pushed shut by hand; the robot does the rest: a stepper winds a rope that pulls the door closed, then a servo drives a gear bolt into a catch on the frame. Both motors are controlled by an ESP32 that serves its own web page, so the door can be locked from a phone.

**Status: design stage.** The mechanism and the parts are worked out, and a firmware version and printed parts were made during the design. The files from that stage are not in this repository, so this README is the design record rather than a working build. I am writing it down because the mechanism is the part worth keeping.

## Mechanism

- **Pull closed.** A NEMA17HS4401 stepper on a DRV8825 driver winds a rope onto a spool. One end of the rope anchors to the door frame, the spool sits on the door at the top corner near the latch edge, and winding the rope pulls the door shut.
- **Spool direction.** The spool disc stands perpendicular (90 degrees) to the door face, so the rope comes off the spool straight toward the frame instead of rubbing against the door.
- **Lock.** A TowerPro SG-5010 servo turns a pinion that drives a sliding rack bolt into a catch fixed to the side frame. A gear lock rather than a deadbolt, because it is short, flat and easy to 3D print.
- **Control.** ESP32 in access point mode with a web page: unlock, lock, and a rope wind/unwind button. Everything printed in PLA.

## Parts

| Part | Role |
| --- | --- |
| ESP32 | WiFi control and web page |
| NEMA17HS4401 + DRV8825 | Rope spool, pulls the door closed |
| TowerPro SG-5010 servo | Gear bolt lock |
| 12 V supply + 5 V buck | Motors and servo |
| 3D printed spool, bracket, rack and catch | Mounting and the lock itself |

## Open questions from the design

- Door width and hinge side (the rope pull angle depends on both).
- Whether to add a reed switch so the ESP32 knows if the door is actually shut before it winds the rope.
- A separate 5 V supply for the servo, so a stall does not brown out the ESP32.

## Repo layout

```
README.md   the design record
docs/       notes that go with the build
```
