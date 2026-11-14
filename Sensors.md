This page lists camera chips and their sizes. The app changes pixels to micrometres with the **Pixel pitch** in the **Sensor** section. If the pixel pitch has an error of 1 %, all heights have an error of 1 %. So the values on this page must come from a source that you can name.

## Add a sensor

1. Find the chip name. It is on the data sheet of the camera, in a teardown, or printed on the chip.
2. Find the pixel pitch and the full size. Use the data sheet if you can. Refer to [Find the pixel pitch](#find-the-pixel-pitch) if you cannot.
3. Click **Edit** on this page.
4. Add a row to the table **Sensors**. Write the source of the values.
5. Click **Save page**.

## Sensors

| Sensor | Maker | Optical size | Full size | Pixel pitch | Shutter | Source | Cameras |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Unknown chip in the original 1080p webcam | unknown | unknown | 1920 × 1080 | about 3.07 µm | rolling | Photo of the board, scaled from a known width: the active area is about 5.9 × 3.6 mm. | [Camera 1080p webcam (original)](Camera-1080p-webcam-original) |
| AR0237 | onsemi | 1/2.7" | unknown | unknown | rolling | A sensor board of the same size as the chip in the original webcam. Not tried. | none yet |
| AR0234CS | onsemi | unknown | unknown | unknown | global | Suggested because it has a global shutter. Not tried. | none yet |
| IMX214 | Sony | unknown | 13 MP | 1.12 µm | rolling | Reported as planned. No result yet. | none yet |
| OV2640 | OmniVision | unknown | 1600 × 1200 | unknown | rolling | In the ESP32-CAM. The app cannot open this camera. Refer to [Cameras](Cameras). | ESP32-CAM |
| OV5693 | OmniVision | unknown | 2592 × 1944 | unknown | rolling | Asked about. Not tried. | none yet |

**The columns:**

- **Full size** and **Pixel pitch**: the values for the **Sensor** section.
- **Shutter**: rolling or global. A rolling shutter reads the sensor rows one after the other. When the line crosses the long side of the sensor, each row holds one profile across the beam. Flicker from the room light then changes the whole profile by the same amount, and the background fit removes it. So a global shutter gives little more.
- **Source**: the data sheet, a teardown, or a measurement. Write "unknown" if you do not know the source.
- **Cameras**: links to the cameras with this chip, on the [Cameras](Cameras) page.

## Find the pixel pitch

The best source is the data sheet of the chip. If you do not have one:

1. Remove the lens. Refer to [Removing the lens](Removing-the-Lens).
2. Put the board on a flatbed scanner, or take a photo from straight above. A photo from an angle makes the sensor look smaller.
3. Put a part of known width next to the sensor in the same picture, for example a ruler.
4. In an image editor, scale the picture from the known width. Measure the width of the active area of the sensor.
5. Divide the width by the number of pixels across the full size. For example, 5.9 mm / 1920 px = 3.07 µm.

Do not put calipers on the sensor. They can scratch it.

Then check the value with a shim. Refer to [Check the scale](Results#check-the-scale).

## Scaled or cropped

A camera can make a smaller mode in two ways. **Scaled** uses the full sensor, so one frame pixel covers some sensor pixels. **Cropped** uses a window in the middle of the sensor, so one frame pixel is one sensor pixel. Set **Smaller modes** in the **Sensor** section to the method of your camera.

This setting matters. One person measured a glass slide of known thickness, and the reading was 2.5 times too small. The camera cropped its smaller modes, and the old program used a scaled pixel size. To find the method of your camera:

1. In **Camera**, select a smaller mode.
2. If the picture shows the same scene but smaller, the camera scales.
3. If the picture shows the middle of the scene, larger, the camera crops.

With the lens off there is no scene. Put the lens on for this check, or look at how far the laser line moves for the same shim.

## Small or large pixels

- Small pixels give a finer reading, but the sensor is also smaller. A wide beam can be hard to keep on a small sensor. One person changed from a very small sensor back to the original webcam for this reason.
- A smaller pixel does not always give a better result. Air movement, vibration and heat in the room are larger than 1 µm in most rooms.
- The long side of the sensor gives the range of the heights. Turn the camera so that the line crosses the long side. Refer to **Orientation** in the [README](https://github.com/bhowiebkr/laser-level-webcam#orientation).
- About 60 % of the sensor height is a usable range. Near the edges the beam is cut off.
- Different parts of a cheap sensor can read differently. Keep the line near the middle of the sensor during a run.
