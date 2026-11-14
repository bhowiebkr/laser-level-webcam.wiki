Questions that persons ask frequently. The [README](https://github.com/bhowiebkr/laser-level-webcam#readme) tells how to use the program. [STATUS.md](https://github.com/bhowiebkr/laser-level-webcam/blob/main/STATUS.md) tells what operates now.

## The laser

**Must the laser be level?**
No. **4 Results** fits a straight line (or a flat plane) through the heights and removes its tilt. The **Laser tilt** tile shows the tilt. Point the beam almost parallel to the surface, so that the line is on the sensor at all stations.

**Must the part be level?**
No, for the same reason. But then the tool cannot show a constant slope of the part. A slope of the part and a tilt of the laser look the same. Read the results as ± from the best line.

**Is the accuracy on the box of the laser important?**
No. A level that is accurate to ±3 mm at 30 m is good enough. The important property is a line that does not move during the run. Refer to [Lasers](Lasers).

**Red or green?**
Green is easier. A red beam can clip a bare sensor, also at low power.

**A line or a dot?**
A line is easier. It covers the full width of the sensor. A dot must stay fully on the sensor at all stations.

**Does a 360° or rotary laser make a flat plane?**
Not always. The light can make a shallow cone. Measure along one straight line away from the laser. Refer to [Lasers](Lasers#360-and-rotary-lasers).

**How far away can the laser be?**
Nearer is better. One person got good measurements at 1.5 m on a machine table. At 3 to 4.5 m on a wood table, the line moved too much. Beyond about 5 m, the line of a self-levelling laser moves a little.

## The camera

**Which camera is good for this tool?**
Refer to [Select a camera](Select-a-Camera) and [Cameras](Cameras).

**Must I remove the lens?**
Yes. The tool reads the line on the bare sensor. Refer to [Remove the lens](Remove-the-Lens).

**Is a global shutter necessary?**
No. Turn the camera so that the line goes across the long side of the sensor. Then a rolling shutter gives good readings. Refer to [Sensors](Sensors).

**Can I use an ESP32-CAM?**
No. The app opens USB cameras and the cameras of the browser. The ESP32-CAM also gives few frames, and compresses them.

**Can I use a Raspberry Pi?**
The Linux app is for x86-64 only. The browser version on a Raspberry Pi has no test result yet. If you try it, write the result on [Feedback](Feedback).

**Can I use the camera in my laptop?**
It can show how the app operates. But you cannot remove its lens, and frequently it has no controls to lock. Some laptops have more than one camera. Select the correct camera in **Camera**.

## The readings

**How accurate is it?**
The README gives 0.5 µm to 2 µm between repeated measurements. Your room sets the limit. Refer to [Results](Results#what-limits-the-result).

**Why does the reading drift?**
The camera, the laser and the stand become warmer after you start them. Wait until **2 Wait** shows **Ready to measure**. Some cameras need about one hour.

**Why are my heights too large or too small?**
Examine the **Pixel pitch** and **Smaller modes** in **Sensor**. Then do a test with a shim. Refer to [Test the scale](Results#test-the-scale).

**Why does the reading jump?**
Look for a flat top on the beam in **Profile across the line**. A flat top shows a clipped beam. Click **Lock for measuring**. Then click **Step the exposure** until the app shows **Exposure is good**. Also look for automatic controls that are still amber.

**Why are there waves in the reading?**
The causes are persons who walk, fans, air conditioning and room lights that flicker. Set **Mains** to the frequency of your mains power. If possible, do not use the room lights.

**Does the sensor know if the block tilts?**
No. The tool shows a tilt of the block as a height. Keep the sensor low and above the middle of the block. Refer to [Mounts and blocks](Mounts-and-Blocks).

## The program

**Windows says that the app is not safe.**
The app has no code signature yet. The README tells how to start it: [The Windows app](https://github.com/bhowiebkr/laser-level-webcam#the-windows-app).

**Does the app keep my settings?**
Yes. At the next start, the app uses the same settings, session and saved sensors.

**Can I still use the Python program?**
Yes. It is on the [`python` branch](https://github.com/bhowiebkr/laser-level-webcam/tree/python). New work is on version 2.

**What can I measure?**
Persons measured these items: machine rails and ways, machine frames and gantries, machine tables, surface plates, workbenches and spoil boards. Add your set-up on [Setups](Setups).
