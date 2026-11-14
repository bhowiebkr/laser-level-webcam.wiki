What to look for in a camera for this tool. Before you buy, look at the [Cameras](Cameras) page. A camera that others tried is the safest choice.

## The short version

- A USB webcam with a 1080p sensor and a lens that you can remove.
- Controls for exposure, gain and white balance that you can lock.
- 30 frames per second or more at the full size.
- The [original 1080p webcam](Camera-1080p-webcam-original) is a known good choice.

## What matters

**A lens that comes off.** The tool reads the line on the bare sensor. A lens that unscrews is the easiest. Refer to [Removing the lens](Removing-the-Lens).

**Controls that lock.** All automatic controls move the reading. After **Lock for measuring**, controls that are still automatic show in amber, and controls that the camera refused show in red. One webcam had no way to switch off auto white balance, and it did not work. Before you buy, ask the seller or look for a report.

**The full sensor.** The app must get the full sensor, not a window of it. Some cameras crop the sensor for their smaller modes. This is good if you know it: set **Smaller modes** to **Cropped**. Refer to [Sensors](Sensors#scaled-or-cropped).

**A known pixel pitch.** All heights scale with the **Pixel pitch**. A camera with a data sheet for its sensor is better. Without one, you can measure the sensor. Refer to [Find the pixel pitch](Sensors#find-the-pixel-pitch).

**A sensor that is not too small.** A small sensor has small pixels, but the beam must fit on it with space around it. One person changed from a very small sensor back to a 1080p webcam for this reason.

**The frame rate.** More frames give more readings to average in each sample. 30 frames per second or more is good. 1920 × 1080 at 60 frames per second is ideal with a fast computer. 1280 × 720 is also enough.

**The format.** Uncompressed (YUYV) frames contain all the pixels without compression. But on USB 2.0 the full size comes slowly, for example 5 frames per second at 1920 × 1080. MJPEG gives the full size fast, but JPEG compression can hide changes of 1 to 2 µm. Refer to **Format** in the [README](https://github.com/bhowiebkr/laser-level-webcam#camera).

**Little heat.** A camera warms up after it starts, and the reading drifts until the camera is warm. One camera module became 25 °C warmer than the room and needed about one hour. **2 Wait** tells you when the camera is ready.

## What does not work well

- **ESP32-CAM and other cameras on a microcontroller.** The app cannot open them. They also give few frames and compress them.
- **The camera of a laptop.** Its lens cannot be removed, and it often has no controls to lock.
- **A DSLR on HDMI.** The HDMI output is scaled down, not the raw sensor.
- **A webcam that crops for a smaller size and scales for another.** This makes the pixel pitch hard to know. Test each mode with a shim. Refer to [Check the scale](Results#check-the-scale).

## Check a camera that you have

On Windows and Linux, the `laser` command-line tool shows what a camera can do. It comes with the app.

1. Connect the camera.
2. Run `laser camera --list` to see the camera names.
3. Run `laser camera --usb` to see the USB ID, the link speed and all the modes that the camera sends.
4. In the app, open the camera and click **Lock for measuring**. Look for controls in amber or red.

Then add the camera to the [Cameras](Cameras) page, also if it does not work.

## Shop listings

Listings change, and the same name can ship with a different chip. Add the listing that you bought from to **Where to buy** on the [Cameras](Cameras) page, with the date and the price.
