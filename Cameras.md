This page lists the cameras that people tried with the tool. Add each camera that you try, also a camera that does not work.

## Add a camera

1. Get the name and the USB ID of the camera. On Windows and Linux, run `laser camera --usb`. The first line gives the name and the USB ID, for example `B525 HD Webcam  046d:0836`. On a Mac, use the name that the app shows.
2. Click **Edit** on this page.
3. Add a row to the table **Cameras**. Keep the rows in the order of the name.
4. If you bought the camera from a shop listing, add a row to the table **Where to buy**.
5. For long notes, for example how to remove the lens, make a page from [Template: Camera](Template-Camera) and link it in **Details**.
6. Click **Save page**.

## Cameras

| Camera | USB ID | Sensor | Best mode | Tried on | Status | Details |
| --- | --- | --- | --- | --- | --- | --- |
| 1080p webcam, the original ("HD N5", 110°) | unknown | [unknown chip, about 3.07 µm](Sensors) | 1920×1080 | 1.x Python program | Works | The camera that the tool was first made with. Repeatability 0.6 to 1 µm in a quiet room with 1.x. [Camera 1080p webcam (original)](Camera-1080p-webcam-original) |
| Aukey webcam with a 1/3" sensor | unknown | unknown | unknown | 1.x Python program | Does not work | Auto white balance and other automatic controls could not be switched off. |
| B525 HD Webcam | 046d:0836 | unknown | 1920×1080, 30 fps, MJPEG | Windows app | Works | Also 1920×1080, 5 fps, YUYV. |
| C922 Pro Stream Webcam | unknown | unknown | unknown | `laser` tool, Mac | Works | Six modes gave frames of the correct size. **Auto** and lock operate for **Exposure** and **Focus**. [Pull request 47](https://github.com/bhowiebkr/laser-level-webcam/pull/47) |
| ESP32-CAM | not USB | [OV2640](Sensors) | none | its own code, not the app | Does not work | The app cannot open it, because it is not a USB camera. It also gives few frames (about 15 fps at 1600×1200), and compresses them. |
| HBVCAM-F1716HD module | unknown | unknown | unknown | 1.x Python program | Works with limits | Became about 25 °C warmer than the room. In a plastic mount it needed about one hour to settle. Its front cover reflected a part of the line, so remove it. Some frames were corrupt. |
| MacBook Pro camera | built in | unknown | unknown | `laser` tool, Mac | Works with limits | No camera controls, so it cannot be locked. Has a lens that cannot be removed. [Pull request 47](https://github.com/bhowiebkr/laser-level-webcam/pull/47) |
| Night Vision USB camera (the shop listing name) | unknown | unknown | unknown | 1.x Python program | Works | The lens unscrews. Has IR LEDs, a light sensor, and a glass filter that a solenoid moves over the sensor. The filter was left in place; its effect on the readings is unknown. Readings with the default settings were very close to a micrometer stage. |

**The columns:**

- **Camera**: the name that the app shows. Remove your name if the camera name has it.
- **USB ID**: vendor:product, from `laser camera --usb`. The app uses it to find the saved sensor of the camera.
- **Sensor**: the chip in the camera. Link it to its row on the [Sensors](Sensors) page.
- **Best mode**: the mode that gave the best readings for you: size, frame rate and format.
- **Tried on**: the Windows app, the Mac app, the Linux app, the browser version, the `laser` tool or the 1.x Python program.
- **Status**:
  - **Works**: gives a beam position and steady readings.
  - **Works with limits**: works, but with a problem. Tell the problem in **Details**.
  - **Does not work**: tell what happens in **Details**, and link the issue.
- **Details**: short notes. Link a camera page or an issue for more.

## Where to buy

Shop listings change and go away. Write the date that you checked the listing and the price on that date.

| Camera | Shop | Listing title | Price then | Checked | Link |
| --- | --- | --- | --- | --- | --- |
| [1080p webcam, the original](Camera-1080p-webcam-original) | Amazon Canada | 1080p "HD N5" webcam, 110° | unknown | 2023, not checked since | https://www.amazon.ca/dp/B07VL7BNLZ |
| *Add a listing here* | | | | | |

**Rules for links:**

- Use the plain link to the item. Remove the tracking part after the `?`.
- Do not use affiliate or referral links.
- The same model name can have a different chip inside. Write in **Details** if your camera differs from the listing.
