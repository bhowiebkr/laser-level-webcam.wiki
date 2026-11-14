Short notes from persons who used the tool: what helped, what was difficult, and what they want the tool to do. A note can be one line.

## Add a note

1. Click **Edit** on this page.
2. Add a line at the top of **Notes**. Start with the date (YYYY-MM) and the version, for example `2026-11, 2.0.0-alpha.3:`.
3. Click **Save page**.

For a bug, open an [issue](https://github.com/bhowiebkr/laser-level-webcam/issues). For a question, use [Discussions](https://github.com/bhowiebkr/laser-level-webcam/discussions). Then add a link to it in your note.

## Notes

- **2026-11, 2.x:** The browser version found the camera on a Mac, before the Mac app was available. The Mac app is now in the releases, with a Mac camera fix from a tester ([pull request 47](https://github.com/bhowiebkr/laser-level-webcam/pull/47)).
- **2026-11, 2.x:** The 50 Hz option of the **Mains** setting was useful.
- **2026-11, 1.x:** A user asked for the settings to stay between starts. The old program did not recover when a person disconnected the USB camera. After a restart, the settings were not there. 2.x keeps the settings.
- **2026-06, 1.x:** A user aligned the Y rails of a machine with epoxy. A laser on the frame of the machine decreased the effect of vibration very much. After shimming, the result was satisfactory.
- **2026-06, 1.x:** The laser was too near. The peak looked correct, but the program did not find a centre. Possibly, the beam was too bright and the top of the peak was flat. In 2.x, the **Clipped** warning shows this.
- **2026-06, 1.x:** The centre moved when the system changed the image filter or the camera settings. In 2.x, **Lock for measuring** holds the camera settings.
- **2026-06:** A very small camera sensor gave smaller pixels, but it was difficult to keep the wide beam on it. The user went back to the original webcam.
- **2025, 1.x:** A webcam with a 1/3" sensor had no control to stop auto white balance and the other automatic controls.
- **2023-07, 1.x:** A camera module became about 25 °C warmer than the room. In a plastic mount, it became stable after about one hour. Its front cover reflected a part of the line. The user removed the cover.
- **2023-04, 1.x:** A user put a camera on a micrometer stage on a steel block, to measure a large machine frame. In a quick test on a desk, the readings with the default settings were very near to the micrometer.
- **2023-03, 1.x:** In the first scale test, the result was 2.5 times too small. The camera cropped its smaller modes. Refer to [Sensors](Sensors#scaled-or-cropped).
- **2023-03, 1.x:** A clamp from a cold room moved about 1 µm every few seconds until it was warm.

## Requests

Requests from users, and their status in 2.x. For the latest status, refer to [STATUS.md](https://github.com/bhowiebkr/laser-level-webcam/blob/main/STATUS.md) and the [issues](https://github.com/bhowiebkr/laser-level-webcam/issues).

| Request | In 2.x |
| --- | --- |
| Enter the pixel size of the sensor | Yes: **Pixel pitch** in **Sensor**. |
| Tell the difference between scaled and cropped modes | Yes: **Smaller modes** in **Sensor**. |
| Keep the settings between starts | Yes. The app keeps the settings, the session and the saved sensors. |
| Units: µm, mm and inch | Yes: **Units** in **4 Results**, also for the CSV. |
| Take one point again | Yes: **Measure again** in **Visits**. |
| Scrape and shim values | Yes: **Show** in **4 Results**. |
| Ignore readings that do not agree | Yes. The beam finder ignores strips that do not agree. A sample does not use frames that are far from the other frames. |
| Wait until the set-up is warm | Yes: **2 Wait**. |
| Recover after a person disconnects the camera | Not tested. **Rescan** in **Camera** looks for cameras again. |
| LinuxCNC driver | No. It is a known limit in STATUS.md. |
| Serial output, or a relay when the beam is at the centre | No. |
| Map a surface with a CNC machine | No. |
| Run without a screen on a Raspberry Pi | No. The Linux app is for x86-64 only. |
| Use only the colour channel of the laser | No. The app uses the brightness (luma) of each pixel. |
| Subtract a frame from a time when the laser is off | No. The beam finder fits the background in each frame. |
| Read a dark line on a light background (taut wire) | No. |
