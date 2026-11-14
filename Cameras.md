This page lists the cameras that persons tested with the tool. Add each camera that you test, also a camera that does not operate.

## Add a camera

1. Get the name and the USB ID of the camera. On Windows and Linux, run `laser camera --usb`. The first line gives the name and the USB ID, for example `B525 HD Webcam  046d:0836`. On a Mac, use the name that the app shows.
2. Click **Edit** on this page.
3. Add a row to the table **Cameras**. Keep the rows in alphabetical order.
4. If you bought the camera from an online shop, add a row to the table **Where to buy**.
5. For long notes, make a page from [Template: Camera](Template-Camera). An example of a long note is how to remove the lens.
6. Add a link to that page in **Details**.
7. Click **Save page**.

## Cameras

| Camera | USB ID | Sensor | Best mode | Tested on | Operates | Details |
| --- | --- | --- | --- | --- | --- | --- |
| 1080p webcam, the original ("HD N5", 110°) | unknown | [unknown chip, about 3.07 µm](Sensors) | 1920×1080 | 1.x Python program | Yes | The first camera of the tool. Repeatability 0.6 to 1 µm in a quiet room with 1.x. [Camera 1080p webcam (original)](Camera-1080p-webcam-original) |
| Aukey webcam with a 1/3" sensor | unknown | unknown | unknown | 1.x Python program | No | No control to stop auto white balance and the other automatic controls. |
| B525 HD Webcam | 046d:0836 | unknown | 1920×1080, 30 fps, MJPEG | Windows app | Yes | Also 1920×1080, 5 fps, YUYV. |
| C922 Pro Stream Webcam | unknown | unknown | unknown | `laser` tool, Mac | Yes | Six modes gave frames of the correct size. **Auto** and lock operate for **Exposure** and **Focus**. [Pull request 47](https://github.com/bhowiebkr/laser-level-webcam/pull/47) |
| ESP32-CAM | not USB | [OV2640](Sensors) | none | its own code, not the app | No | The app cannot open it, because it is not a USB camera. It also gives few frames (about 15 fps at 1600×1200), and compresses them. |
| HBVCAM-F1716HD module | unknown | unknown | unknown | 1.x Python program | With limits | It became about 25 °C warmer than the room. In a plastic mount, it became stable after about one hour. Its front cover reflected a part of the line. Remove the cover. Some frames had errors. |
| MacBook Pro camera | built in | unknown | unknown | `laser` tool, Mac | With limits | No camera controls, thus no lock. You cannot remove its lens. [Pull request 47](https://github.com/bhowiebkr/laser-level-webcam/pull/47) |
| Night Vision USB camera (the name in the shop) | unknown | unknown | unknown | 1.x Python program | Yes | You can unscrew the lens. It has IR LEDs, a light sensor, and a glass filter that a solenoid moves in front of the sensor. The user did not remove the filter. Its effect on the readings is not known. With the default settings, the readings were very near to a micrometer stage. |

**The columns:**

- **Camera**: the name that the app shows. If the camera name has your name in it, remove your name.
- **USB ID**: vendor:product, from `laser camera --usb`. The app uses it to find the saved sensor of the camera.
- **Sensor**: the chip in the camera. Add a link to its row on the [Sensors](Sensors) page.
- **Best mode**: the mode that gave the best readings for you: size, frame rate and format.
- **Tested on**: the Windows app, the Mac app, the Linux app, the browser version, the `laser` tool or the 1.x Python program.
- **Operates**:
  - **Yes**: the camera gives a beam position and stable readings.
  - **With limits**: the camera operates, but with a problem. Write the problem in **Details**.
  - **No**: write what occurs in **Details**, and add a link to the issue.
- **Details**: short notes. For more data, add a link to a camera page or an issue.

## Where to buy

Shop pages change, and shops remove them. Write the date when you looked at the page, and the price on that date.

| Camera | Shop | Title in the shop | Price on that date | Date | Link |
| --- | --- | --- | --- | --- | --- |
| [1080p webcam, the original](Camera-1080p-webcam-original) | Amazon Canada | 1080p "HD N5" webcam, 110° | unknown | 2023, not looked at after that | https://www.amazon.ca/dp/B07VL7BNLZ |
| *Add a shop page here* | | | | | |

**Rules for links:**

- Use the plain link to the item. Remove the tracking part after the `?`.
- Do not use affiliate or referral links.
- The same model name can have a different chip in it. If your camera is different from the shop page, write it in **Details**.
