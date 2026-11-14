This page collects measurements from all set-ups in one table. Then you can compare cameras, lasers and rooms.

## Add a result

1. Make a page for your set-up. Refer to [Setups](Setups).
2. Click **Edit** on this page.
3. Add a row to the table **Results**.
4. Click **Save page**.

## Results

| Set-up | Version | What was measured | Repeatability | Straightness or flatness | Compared with | Date |
| --- | --- | --- | --- | --- | --- | --- |
| Original webcam, quiet room, laser near the sensor | 1.x | Repeated readings of one point | 0.6 to 1 µm | not measured | nothing | 2023-03 |
| Original webcam, air conditioning on, persons moving | 1.x | Repeated readings of one point | 1 to 2 µm | not measured | nothing | 2023-03 |
| Self-levelling laser on a chair on a wood floor | 1.x | A machine gantry | about 6 µm | not measured | nothing | 2023-03 |
| Night Vision USB camera on a micrometer stage, steel block | 1.x | A quick test on a desk | not measured | not measured | The micrometer: very close with the default settings | 2023-04 |
| *Add your result here* | | | | | | |

**The columns:**

- **Version**: the version of the tool, for example 2.0.0-alpha.3. **1.x** is the Python program.
- **Repeatability**: the scatter of repeated visits to the same station. **3 Measure** shows it under **This run** when a station has repeated visits.
- **Straightness or flatness**: the headline of **4 Results**.
- **Compared with**: another method and its result, for example a dial indicator, a precision level or a surface plate of known grade.

## Check the scale

A shim of known thickness tests the **Pixel pitch** and the **Smaller modes** setting. Use a part that is 0.5 to 1 mm thick, for example a glass microscope slide. Measure it with a micrometer or a dial indicator first.

1. In **3 Measure**, click **New run**.
2. Select **Along a line**. Set 2 stations.
3. Put the block on the zero station. Take a sample.
4. Put the shim below both feet of the block, at the other station. Take a sample.
5. Remove the shim. Take the last sample on the zero station.
6. Compare the height in **Heights so far** with the thickness of the shim.

If the height is wrong by a constant factor, check the **Pixel pitch** and **Smaller modes**. Refer to [Sensors](Sensors#scaled-or-cropped). A reading that was 2.5 times too small came from a camera that cropped its smaller modes.

A flat plate is not a scale check. It tests the line and the noise, not the µm per pixel.

## Check the set-up

- **On a surface plate.** Measure a surface plate of known grade. Use the diagonals on a small plate.
- **With three gauge blocks.** Put three gauge blocks of the same height on a granite plate. Set the beam so that it gives the same reading on all three. Then measure.
- **With repeated runs.** Measure the same line two times. The difference between the runs shows what your set-up can see.

## What limits the result

From the reports so far, in order:

1. Vibration: persons who walk, fans, machines, air conditioning, a wood floor.
2. A laser that moves: a self-levelling pendulum, a light mount, a long distance.
3. Heat: a camera, laser or part that is not warm yet. Use **2 Wait**.
4. A clipped beam: decrease the exposure until the top of the peak is not flat.
5. Room light that flickers.
6. Your own movement: sit still during a sample.

## How small is a micrometre

| Thing | Size |
| --- | --- |
| The smallest thing that the eye can see | about 40 µm |
| A human hair | 50 to 100 µm |
| A red blood cell | 6 to 8 µm |
| Spider silk | 2 to 3 µm |
| One pixel of a 1080p webcam sensor | about 3 µm |

For building machines, 10 to 20 µm along a rail is good. 100 µm or more is a problem.
