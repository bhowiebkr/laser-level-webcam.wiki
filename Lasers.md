This page lists lasers that persons used with the tool, and what they learned about them.

## Add a laser

1. Click **Edit** on this page.
2. Add a row to the table **Lasers**. Keep the rows in order of type.
3. If you bought the laser from an online shop, write the plain link in **Notes**.
4. Remove the tracking part after the `?`.
5. Click **Save page**.

## Lasers

| Laser | Type | Colour | Self-levelling | Tested on | Operates | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Low-cost 360° self-levelling level, 4 cone reflectors (2 horizontal) | 360° line | green | yes, magnetic damper | 1.x | Yes | About 90 CAD in 2023. At high brightness, the beam pulses (PWM) and the profile has noise. The low brightness setting gives a more stable beam. https://www.amazon.ca/gp/product/B0B9MVMSB6 |
| 16-line green level from Banggood | 360° lines | green | yes; the slide switch locks the pendulum | 1.x | Yes | With the pendulum locked, it is a rigid laser. Refer to [Lock the pendulum](#lock-the-pendulum). |
| 16-line green level from AliExpress | 360° lines | green | yes; no lock | 1.x | With limits | The touch button only stops the sound. It does not lock the pendulum. |
| Hand-held line laser | line | unknown | unknown | 1.x | With limits | The line covered about 70 % of the sensor height. Use a thinner line or a longer distance. |
| Low-cost laser, about 1 USD | line | unknown | no | unknown | unknown | A sharp line, 2.7 mm wide at 4.6 m. |
| Red laser pointer | dot | red | no | 1.x | With limits | At 30 cm, it clipped the bare sensor. With many samples, it gave stable readings, because it does not move. |
| 532 nm 20 mW line module, 18 × 78 mm, with holder | line module | green | no | not tested | unknown | A person suggested it. https://www.amazon.ca/dp/B07DH657D8 |
| 650 nm cross module without a driver | cross module | red | no | not tested | unknown | It must have a constant-current driver. Refer to [Power](#power). |

**The columns:**

- **Type**: line, cross, 360° line, rotary, dot, or a module.
- **Self-levelling**: yes or no, and if it has a lock.
- **Tested on**: the version of the tool, for example 2.0.0-alpha.3, or **1.x** for the Python program.
- **Operates**: **Yes**, **With limits** or **No**. Write the reason in **Notes**.

## What is important in a laser

- **A stable line.** The tool finds the centre of the beam. A beam that does not move is more important than the shape of the beam.
- **Not the accuracy on the box.** A level that is accurate to ±3 mm at 30 m is good enough. The tool fits a straight line through the readings and removes the tilt of the laser. The line must only be on the sensor at all stations.
- **Green or red.** Green is easier. A red beam can clip a bare sensor, also at low power. With red, set a short exposure and the minimum gain, or use a slit. Refer to [Slits and shields](#slits-and-shields).
- **A line or a dot.** A line covers the full width of the sensor, thus all the strips get a part of the beam. A dot must stay fully on the sensor at all stations, and must not clip.
- **A thin line.** The beam must fit on the sensor with space around it for the background fit.
- **The distance.** A laser near the sensor gives a brighter, thinner line that moves less. One person got good measurements at 1.5 m on a machine table. At 3 to 4.5 m on a wood table, the line moved too much.
- **The mount.** Put the laser on a heavy and stiff object. A laser on a chair on a wood floor gave about 6 µm repeatability. The same laser on a heavy stand was much more stable. A laser on the frame of the machine also helps.

Light in the air is straight. But a line from a cone reflector or a lens is not always a flat plane. Refer to [360° and rotary lasers](#360-and-rotary-lasers).

## Self-levelling lasers

A self-levelling laser hangs on a pendulum. The pendulum moves with all vibration, and it continues to move for some seconds after a touch. A magnetic damper (a copper disc above magnets) makes it slower. But beyond about 5 m, small movements of the line are normal. Thus:

- A level without self-levelling, or with a lock, is better for this tool.
- Do not touch the laser during a run. Move the camera block, not the laser.
- If the laser has brightness settings, try the low setting. At high brightness, some levels send pulses to the diode, and the beam flickers.

### Lock the pendulum

Some levels lock the pendulum with the power switch. To use the laser with the pendulum locked:

1. Set the power switch to off.
2. Shake the laser a little. If the pendulum does not rattle, the switch locks it.
3. To keep the laser on with the pendulum locked, add a second power switch on the side of the case. One person did this.
4. Then the original slide switch only locks the pendulum.
5. Keep the thin wires to the pendulum. They are thin so that they do not push on the pendulum.

For a quick test without a modification, hold the slide switch in the lock position with a rubber band.

## 360° and rotary lasers

A 360° level makes its line with a cone reflector. A rotary laser turns a beam. In the two cases, the plane of light can be a shallow cone, not a flat plane. Thus:

- Measure along one straight line away from the laser. Then the cone error is the same at all stations.
- If you use a 360° or rotary laser to make a map of a surface, the map includes the cone error.
- A simple cross laser that sends its light straight has fewer parts in the light path.
- With a cross laser, put only the horizontal line on the sensor. Use the vertical line to align the camera at 90° to the beam.

## Line modules and Powell lenses

- A green 532 nm line module with its own driver is a low-cost option.
- A Powell lens makes a cleaner line than a cylinder lens. A Powell lens costs about 30 to 70 USD. Align the lens to the diode. If not, the line makes an arc. Refer to the [Powell lens primer](https://laserlineoptics.com/powell_primer.html).
- Along a Powell line, the brightness is constant. Across the line, the profile is still a peak. The tool reads across the line.
- Lasers from printers, CD drives and DVD drives focus to a point. They are not useful.

## Slits and shields

- Two razor blades in front of the diode make a slit. The slit gives a sharper beam with less power on the sensor, and it removes side lobes from the profile. This helps with a red laser that clips the sensor. Refer to [Laser collimation](https://essentialscrap.com/tips/laser_collimation/).
- Shields ("barn doors") on a 360° level make the line into a narrow fan. Then there are fewer reflections, for example from a steel panel, and less light goes into the room.

## Power

- A laser diode must have a constant current, not a constant voltage. A diode is not a resistor. Measure the current in series.
- Start with a very small current. Increase it slowly.
- A clean supply without ripple gives a more stable beam.
- To remove the module from a low-cost level, remove 4 screws and 2 wires. The wires are thin and can break. Before you remove a module, test the level with the pendulum locked.

## Eye safety

- Do not look into the beam. Do not point it at persons.
- Some persons got the beam in their eyes during the set-up. A shield around the laser and a short fan of light help.
- Use the lowest power that gives a good peak. The **Histogram** in **Camera** shows when the beam is bright enough.
- Read the laser class on the label. A module without a label can be stronger than the shop page says.
