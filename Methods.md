This page shows methods to measure with the tool, and other methods that persons compared with the tool. The [README](https://github.com/bhowiebkr/laser-level-webcam#the-four-steps) tells how to use each step of the app.

## The standard method

1. Put the laser at one end, near the surface. Do not move it during the run.
2. Point the beam along the line that you measure. It is not necessary for the laser to be level. The beam must be almost parallel to the surface, so that the line is on the sensor at all stations.
3. Move the camera block from station to station. Take a sample at each station.
4. Return to the zero station at intervals. The app removes the drift.
5. In **4 Results**, look at **Shape**. It shows the heights from the best straight line. This removes the tilt of the laser.

The best line also removes a constant slope of the surface. The tool shows the straightness of the surface, not its slope. For the slope, use a precision level.

## Straightness of a rail or a way

Use **Along a line**. Make the distance between stations about equal to the length of the block.

## Flatness of a table or a plate

Use **Across a surface**. With a 360° or rotary laser, the plane of light can be a shallow cone. Refer to [Lasers](Lasers#360-and-rotary-lasers). On a small plate, also measure the diagonals.

## Two parallel rails

1. Measure one rail. Make it straight. It is the reference.
2. Put the laser where its line goes across the two rails. This is easy with a 360° level.
3. Measure the second rail against the same line.
4. Examine the twist between the rails with a precision level.

## Scrape or shim, and measure again

1. Measure the surface.
2. In **4 Results**, select **Scrape** or **Shim** in **Show**. **Scrape** is the metal to remove at each station. **Shim** is the shim to put below each station. Use one of the two for all stations.
3. Mark the high spots. Remove metal or add shims.
4. Measure again.

One person adjusted the bolts of a gantry when the app showed the line live, as when you true a bicycle wheel. This did not work, because each bolt moved the full gantry. Preload the two sides first.

To machine a surface flat from the map, one person suggested a small grinding wheel. Use a cycle of probe, cut and probe to a set height. If you measure along one axis only, you can miss a twist in the surface.

## The null method

Put a micrometer stage below the camera. At each station, use the stage to move the line to the same position on the sensor. Then read the height from the micrometer, not from the sensor. This method does not use the pixel pitch, and the beam is always near the middle of the sensor.

## Reversal

Take each reading two times: with the laser upright, and with the laser upside down. The mean removes the slope of the laser. The best line in **4 Results** removes a constant slope already. Thus, reversal helps most with a laser that has a line that is not straight.

## Support a straightedge

Support a straightedge or a long level at its Bessel points or Airy points. At these points, it bends the least. One person found that a long level was less straight than a steel tube.

## Taut wire

A taut wire is another method to make a straight line. It does not vibrate as a self-levelling laser does.

1. Clamp a 1-2-3 block at each end of the rail.
2. Pull a thin steel music wire tight across the blocks. Do not use copper wire, because it stretches too much.
3. Calculate the sag of the wire with a catenary calculator, from the tension and the weight of the wire.
4. At each station, read the position of the wire with a microscope or a camera. One person used a 10× microscope objective in front of a sensor without its lens.

Use new wire each time. A kinked wire is not straight.

The tool finds a bright line on a dark background. A wire is a dark line on a light background. Thus, the tool cannot read a wire now. For one person, electrical contact with the wire was not reliable.

## More information

- *Foundations of Mechanical Accuracy*, by Wayne R. Moore.
- [A low-cost straightness system with a CMOS sensor](https://www.mdpi.com/1424-8220/19/24/5461), in MDPI Sensors 19(24):5461, 2019.
- [Straightness measurement with a wire and photodiodes](https://eprints.hud.ac.uk/id/eprint/24846/1/oborisovfinalthesis.pdf), a thesis from the University of Huddersfield. It compares methods.
- [A wire method for straightness](https://core.ac.uk/download/pdf/30732652.pdf).
- [Powell lens primer](https://laserlineoptics.com/powell_primer.html).
- An autocollimator measures angle, not height. To get flatness from it, measure in steps and add the angles.
