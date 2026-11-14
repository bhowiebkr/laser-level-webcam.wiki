This page lists lasers that people used with the tool, and what they learned about them.

## Add a laser

1. Click **Edit** on this page.
2. Add a row to the table **Lasers**. Keep the rows in the order of the type.
3. If you bought the laser from a shop listing, write the plain link in **Notes**. Remove the tracking part after the `?`.
4. Click **Save page**.

## Lasers

| Laser | Type | Colour | Self-levelling | Tried on | Result | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Low-cost 360° self-levelling level, 4 cone reflectors (2 horizontal) | 360° line | green | yes, magnetic damping | 1.x | Works | About 90 CAD in 2023. At high brightness the beam pulses (PWM) and the profile is noisy. The low brightness setting gives a smoother beam. https://www.amazon.ca/gp/product/B0B9MVMSB6 |
| 16-line green level from Banggood | 360° lines | green | yes; the slide switch locks the pendulum | 1.x | Works | Locked, it is a rigid laser. Refer to [Lock the pendulum](#lock-the-pendulum). |
| 16-line green level from AliExpress | 360° lines | green | yes; no lock | 1.x | Works with limits | The touch button only stops the beeping. It does not lock the pendulum. |
| Hand-held line laser | line | unknown | unknown | 1.x | Works with limits | The line covered about 70 % of the sensor height. Use a thinner line or a longer distance. |
| Low-cost laser, about 1 USD | line | unknown | no | unknown | unknown | A sharp line, 2.7 mm wide at 4.6 m. |
| Red laser pointer | dot | red | no | 1.x | Works with limits | At 30 cm it clipped the bare sensor. With many samples it gave steady readings, because it does not wobble. |
| 532 nm 20 mW line module, 18 × 78 mm, with holder | line module | green | no | not tried | unknown | Suggested. https://www.amazon.ca/dp/B07DH657D8 |
| 650 nm cross module without a driver | cross module | red | no | not tried | unknown | Needs a constant-current driver. Refer to [Power](#power). |

**The columns:**

- **Type**: line, cross, 360° line, rotary, dot, or a module.
- **Self-levelling**: yes or no, and if it has a lock.
- **Tried on**: the version of the tool, for example 2.0.0-alpha.3, or **1.x** for the Python program.
- **Result**: **Works**, **Works with limits** or **Does not work**. Tell why in **Notes**.

## What matters in a laser

- **A steady line.** The tool finds the centre of the beam. The shape of the beam matters less than a beam that does not move.
- **Not the accuracy on the box.** A level that is accurate to ±3 mm at 30 m is good enough. The tool fits a straight line through the readings and removes the tilt of the laser. The line must only land on the sensor at all stations.
- **Green or red.** Green is easier. A red beam can clip a bare sensor, also at low power. With red, set a short exposure and the gain to minimum, or use a slit. Refer to [Slits and shields](#slits-and-shields).
- **A line or a dot.** A line covers the full width of the sensor, so all the strips get a part of the beam. A dot must stay fully on the sensor at all stations, and must not clip.
- **A thin line.** The beam must fit on the sensor with space around it for the background fit.
- **The distance.** A laser near the sensor gives a brighter, thinner line that moves less. One person measured well at 1.5 m on a machine table. At 3 to 4.5 m on a wood table the line shook too much.
- **The mount.** Put the laser on something heavy and stiff. A laser on a chair on a wood floor gave about 6 µm repeatability. The same laser on a heavy stand was much steadier. A laser fixed to the frame of the machine also helps.

Light in the air is straight. But a line from a cone reflector or a lens is not always a flat plane. Refer to [360° and rotary lasers](#360-and-rotary-lasers).

## Self-levelling lasers

A self-levelling laser hangs on a pendulum. The pendulum moves with all vibration, and it shakes for some seconds after a touch. A magnetic damper (a copper disc over magnets) slows it, but small movements of the line are normal beyond about 5 m. Thus:

- A level without self-levelling, or with a lock, is better for this tool.
- Do not touch the laser during a run. Move the camera block, not the laser.
- If the laser has brightness settings, try the low setting. At high brightness some levels pulse the diode, and the beam flickers.

### Lock the pendulum

Some levels lock the pendulum with the power switch. To use the laser locked:

1. Find out if the switch locks the pendulum. Switch the laser off and shake it a little. A locked pendulum does not rattle.
2. To keep the laser on with the pendulum locked, one person added a second power switch on the side of the case. The original slide switch then only locks the pendulum.
3. Keep the thin wires to the pendulum. They are thin so that they do not push on the pendulum.

A quick test without a modification: hold the slide switch in the locked position with a rubber band.

## 360° and rotary lasers

A 360° level makes its line with a cone reflector. A rotary laser turns a beam. In both cases the plane of light can be a shallow cone, not a flat plane. Thus:

- Measure along one straight line away from the laser. Then the cone error is the same at all stations.
- A map of a surface from a 360° or rotary laser includes the cone error.
- A simple cross laser that projects straight out has less in the light path.
- With a cross laser, put only the horizontal line on the sensor. Use the vertical line to square the camera to the beam.

## Line modules and Powell lenses

- A green 532 nm line module with its own driver is a low-cost choice.
- A Powell lens makes a cleaner line than a cylinder lens. They cost about 30 to 70 USD. The lens must be aligned to the diode, or the line makes an arc. Refer to the [Powell lens primer](https://laserlineoptics.com/powell_primer.html).
- Along a Powell line the brightness is flat. Across the line the profile is still a peak, and the tool reads across the line.
- Lasers from printers, CD drives and DVD drives focus to a point. They are not useful.

## Slits and shields

- Two razor blades in front of the diode make a slit. The slit gives a sharper beam with less power on the sensor, and it removes side lobes from the profile. This helps with a red laser that clips the sensor. Refer to [Laser collimation](https://essentialscrap.com/tips/laser_collimation/).
- Shields ("barn doors") on a 360° level cut the line down to a narrow fan. Then there are fewer reflections, for example from a steel panel, and less light goes into the room.

## Power

- A laser diode needs a constant current, not a constant voltage. A diode is not a resistor, so measure the current in series.
- Start with a very small current and increase it slowly.
- A clean supply without ripple gives a steadier beam.
- A module in a low-cost level comes out with 4 screws and 2 wires. The wires are thin and can break. Test the level with the pendulum locked before you take a module out.

## Eye safety

- Do not look into the beam, and do not point it at persons.
- Some people got the beam in their eyes during set-up. A shield around the laser and a short fan of light help.
- Use the lowest power that gives a good peak. The **Histogram** in **Camera** shows when the beam is bright enough.
- Read the laser class on the label. A module without a label can be stronger than its listing says.
