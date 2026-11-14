This page lists camera chips and their sizes. The app changes pixels to micrometres with the **Pixel pitch** in the **Sensor** section. If the pixel pitch has an error of 1 %, all heights have an error of 1 %. Thus, the values on this page must come from a source that you can name.

## Add a sensor

1. Find the chip name. It is on the data sheet of the camera, in a teardown, or on the chip.
2. Find the pixel pitch and the full size. If possible, use the data sheet. If you do not have a data sheet, refer to [Find the pixel pitch](#find-the-pixel-pitch).
3. Click **Edit** on this page.
4. Add a row to the table **Sensors**. Write the source of the values.
5. Click **Save page**.

## Sensors

| Sensor | Maker | Optical size | Full size | Pixel pitch | Shutter | Source | Cameras |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Unknown chip in the original 1080p webcam | unknown | unknown | 1920 × 1080 | about 3.07 µm | rolling | Photo of the board, scaled from a known width: the active area is about 5.9 × 3.6 mm. | [Camera 1080p webcam (original)](Camera-1080p-webcam-original) |
| AR0237 | onsemi | 1/2.7" | unknown | unknown | rolling | A sensor board of the same size as the chip in the original webcam. Not tested. | none yet |
| AR0234CS | onsemi | unknown | unknown | unknown | global | A person suggested it because it has a global shutter. Not tested. | none yet |
| IMX214 | Sony | unknown | 13 MP | 1.12 µm | rolling | A person planned to use it. No result yet. | none yet |
| OV2640 | OmniVision | unknown | 1600 × 1200 | unknown | rolling | In the ESP32-CAM. The app cannot open this camera. Refer to [Cameras](Cameras). | ESP32-CAM |
| OV5693 | OmniVision | unknown | 2592 × 1944 | unknown | rolling | A person asked about it. Not tested. | none yet |

**The columns:**

- **Full size** and **Pixel pitch**: the values for the **Sensor** section.
- **Shutter**: rolling or global. A rolling shutter reads the sensor rows one after the other. When the line goes across the long side of the sensor, each row holds one profile across the beam. Then flicker from the room light changes the full profile by the same quantity, and the background fit removes it. Thus, a global shutter gives only a small improvement.
- **Source**: the data sheet, a teardown, or a measurement. If you do not know the source, write "unknown".
- **Cameras**: links to the cameras with this chip, on the [Cameras](Cameras) page.

## Find the pixel pitch

The best source is the data sheet of the chip. If you do not have a data sheet:

1. Remove the lens. Refer to [Remove the lens](Remove-the-Lens).
2. Put the board on a flatbed scanner, or take a photo from directly above. A photo from an angle makes the sensor look smaller.
3. Put a part of known width adjacent to the sensor in the same picture, for example a ruler.
4. In an image editor, scale the picture from the known width.
5. Measure the width of the active area of the sensor.
6. Divide the width by the number of pixels across the full size. For example, 5.9 mm / 1920 px = 3.07 µm.

Do not put calipers on the sensor. They can scratch it.

Then do a test of the value with a shim. Refer to [Test the scale](Results#test-the-scale).

## Scaled or cropped

A camera can make a smaller mode in two ways. **Scaled** uses the full sensor, thus one frame pixel covers more than one sensor pixel. **Cropped** uses a window in the middle of the sensor, thus one frame pixel is one sensor pixel. Set **Smaller modes** in the **Sensor** section to the method of your camera.

This setting is important. One person measured a glass slide of known thickness, and the reading was 2.5 times too small. The camera cropped its smaller modes, but the old program used a scaled pixel size. To find the method of your camera:

1. In **Camera**, select a smaller mode.
2. If the picture shows the same scene but smaller, the camera scales.
3. If the picture shows the middle of the scene, larger, the camera crops.

Without the lens, there is no scene. For this test, install the lens. Or compare how far the laser line moves for the same shim in the two modes.

## Small or large pixels

- Small pixels give a more precise reading, but the sensor is also smaller. It can be difficult to keep a wide beam on a small sensor. For this reason, one person went back from a very small sensor to the original webcam.
- A smaller pixel does not always give a better result. In most rooms, the effects of air movement, vibration and heat are larger than 1 µm.
- The long side of the sensor gives the range of the heights. Turn the camera so that the line goes across the long side. Refer to **Orientation** in the [README](https://github.com/bhowiebkr/laser-level-webcam#orientation).
- You can use about 60 % of the sensor height. Near the edges, a part of the beam is not on the sensor.
- Different areas of a low-cost sensor can give different readings. Keep the line near the middle of the sensor during a run.
