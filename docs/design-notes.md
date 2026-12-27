# Design notes

## Why a rope and not a motor on the hinge

The door has to keep working by hand. Anything bolted to the hinge fights the door every time it is opened by hand. A rope on a spool only does work when it is winding, and the spool can free-wheel the rest of the time.

## Sequence

1. Person pulls the door to (the door does not have to latch).
2. Lock command arrives on the web page.
3. Stepper winds the rope until the door is pulled fully shut (time based, since there is no encoder).
4. Servo turns the pinion, the rack bolt slides into the catch on the frame.
5. Unlock reverses: bolt out, rope unwound.

## Torque notes

- SG-5010 is about 5-6 kg.cm, which is enough for a light rack bolt with a printed pinion, but not for anything that has to resist a shoulder. This is a room-door convenience lock, not a security lock.
- The stepper pulls a rope, so the force is limited by friction on the spool and the rope, not by the motor.

## Things I would change in v2

- Add a current sense on the stepper driver to stop winding when the door is shut, instead of a fixed time.
- Put the catch on the frame side, not the top, so the bolt is hidden from outside.
- One board, one supply: a single 12 V input with an on-board 5 V regulator for the ESP32 and the servo.
