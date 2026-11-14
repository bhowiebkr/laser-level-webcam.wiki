What to look for in a camera for this tool. Before you buy a camera, look at the [Cameras](Cameras) page. A camera that other persons tested is the safest.

## Summary

- A USB webcam with a 1080p sensor and a lens that you can remove.
- Controls for exposure, gain and white balance that you can lock.
- 30 frames per second or more at the full size.
- The [original 1080p webcam](Camera-1080p-webcam-original) is a known good camera.

## What is important

**A lens that you can remove.** The tool reads the line on the bare sensor. A lens that unscrews is the easiest. Refer to [Remove the lens](Remove-the-Lens).

**Controls that lock.** All automatic controls change the reading. After you click **Lock for measuring**, the app shows in amber the controls that are still automatic. It shows in red the controls that the camera did not accept. One webcam had no control to stop auto white balance, and it did not operate with the tool. Before you buy, ask the seller. Or look for a report.

**The full sensor.** The app must get the full sensor, not a window of it. Some cameras crop the sensor for their smaller modes. This is not a problem if you know it. Set **Smaller modes** to **Cropped**. Refer to [Sensors](Sensors#scaled-or-cropped).

**A known pixel pitch.** All heights are proportional to the **Pixel pitch**. A camera with a data sheet for its sensor is better. If there is no data sheet, you can measure the sensor. Refer to [Find the pixel pitch](Sensors#find-the-pixel-pitch).

**A sensor that is not too small.** A small sensor has small pixels, but the beam must fit on it with space around it. For this reason, one person went back from a very small sensor to a 1080p webcam.

**The frame rate.** More frames give more readings to average in each sample. A frame rate of 30 frames per second or more is good. With a fast computer, 1920 × 1080 at 60 frames per second is the best. A size of 1280 × 720 is also satisfactory.

**The format.** Uncompressed (YUYV) frames contain all the pixels without compression. But on USB 2.0, the full size is slow, for example 5 frames per second at 1920 × 1080. MJPEG gives the full size quickly, but JPEG compression can hide changes of 1 to 2 µm. Refer to **Format** in the [README](https://github.com/bhowiebkr/laser-level-webcam#camera).

**Low heat.** After a camera starts, it becomes warmer. The reading drifts until the camera is warm. One camera module became 25 °C warmer than the room. It became stable after about one hour. **2 Wait** tells you when the camera is ready.

## What does not operate well

- **ESP32-CAM and other cameras on a microcontroller.** The app cannot open them. They also give few frames, and compress them.
- **The camera of a laptop.** You cannot remove its lens, and frequently it has no controls to lock.
- **A DSLR on HDMI.** The HDMI output is a smaller, scaled picture, not the raw sensor.
- **A webcam that crops for one smaller size and scales for another.** Then it is difficult to know the pixel pitch. Do a test of each mode with a shim. Refer to [Test the scale](Results#test-the-scale).

## Examine a camera that you have

On Windows and Linux, the `laser` command-line tool shows what a camera can do. It is part of the app download.

1. Connect the camera.
2. To see the camera names, run `laser camera --list`.
3. To see the USB ID, the link speed and all the modes of the camera, run `laser camera --usb`.
4. In the app, open the camera.
5. Click **Lock for measuring**.
6. Look for controls in amber or red.

Then add the camera to the [Cameras](Cameras) page, also if it does not operate.

## Shop pages

Shop pages change. A camera with the same name can have a different chip. Add the shop page where you bought the camera to **Where to buy** on the [Cameras](Cameras) page. Write the date and the price.
