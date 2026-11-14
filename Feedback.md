Short notes from people who used the tool: what helped, what was hard, and what they want it to do. A note can be one line.

## Add a note

1. Click **Edit** on this page.
2. Add a line at the top of **Notes**. Start with the date (YYYY-MM) and the version, for example `2026-11, 2.0.0-alpha.3:`.
3. Click **Save page**.

For a bug, open an [issue](https://github.com/bhowiebkr/laser-level-webcam/issues). For a question, use [Discussions](https://github.com/bhowiebkr/laser-level-webcam/discussions). Then link it from your note.

## Notes

- **2026-11, 2.x:** The browser version found the camera on a Mac, before there was a Mac app. The Mac app is now in the releases, with a Mac camera fix from a tester ([pull request 47](https://github.com/bhowiebkr/laser-level-webcam/pull/47)).
- **2026-11, 2.x:** Liked the 50 Hz choice of the **Mains** setting.
- **2026-11, 1.x:** Wanted the settings kept between starts. The old program did not recover when the USB camera was unplugged, so a restart lost the settings. 2.x keeps the settings.
- **2026-06, 1.x:** Aligned the Y rails of a machine with epoxy. A laser fixed to the frame of the machine helped a lot with vibration. Happy with the result after shimming.
- **2026-06, 1.x:** The laser was too close: the peak looked perfect, but the program found no centre. The beam was probably clipped. In 2.x, the **Clipped** warning shows this.
- **2026-06, 1.x:** The centre moved when the smoothing or the camera settings of the system changed. In 2.x, **Lock for measuring** holds the camera settings.
- **2026-06:** A very small camera sensor gave finer pixels, but the wide beam was hard to keep on it. Changed back to the original webcam.
- **2025, 1.x:** A webcam with a 1/3" sensor had no way to switch off auto white balance and other automatic controls.
- **2023-07, 1.x:** A camera module became about 25 °C warmer than the room. In a plastic mount it needed about one hour to settle. Its front cover reflected a part of the line, so it was removed.
- **2023-04, 1.x:** A camera on a micrometer stage, on a steel block, to measure a large machine frame. In a quick test on a desk, the readings with the default settings were very close to the micrometer.
- **2023-03, 1.x:** The first scale check was 2.5 times wrong. The camera cropped its smaller modes. Refer to [Sensors](Sensors#scaled-or-cropped).
- **2023-03, 1.x:** A clamp brought in from a cold room drifted about 1 µm every few seconds until it was warm.

## Requests

Requests from users, and where they are now. Check [STATUS.md](https://github.com/bhowiebkr/laser-level-webcam/blob/main/STATUS.md) and the [issues](https://github.com/bhowiebkr/laser-level-webcam/issues) for the latest state.

| Request | In 2.x |
| --- | --- |
| Enter the pixel size of the sensor | Yes: **Pixel pitch** in **Sensor**. |
| Tell scaled modes from cropped modes | Yes: **Smaller modes** in **Sensor**. |
| Keep the settings between starts | Yes. The settings, the session and the saved sensors come back. |
| Units: µm, mm and inch | Yes: **Units** in **4 Results**, also for the CSV. |
| Take one point again | Yes: **Measure again** in **Visits**. |
| Scrape and shim values | Yes: **Show** in **4 Results**. |
| Drop readings that do not agree | Yes. The beam finder drops strips that do not agree. A sample leaves out frames far from the rest. |
| Wait until the set-up is warm | Yes: **2 Wait**. |
| Recover when the camera is unplugged | Not checked. **Rescan** in **Camera** looks for cameras again. |
| LinuxCNC driver | No. It is a known limit in STATUS.md. |
| Serial output, or a relay when the beam is centred | No. |
| Map a surface with a CNC machine | No. |
| Run without a screen on a Raspberry Pi | No. The Linux app is for x86-64 only. |
| Use only the colour channel of the laser | No. The app uses the brightness (luma) of each pixel. |
| Subtract a frame taken with the laser off | No. The beam finder fits the background in each frame. |
| Read a dark line on a light background (taut wire) | No. |
