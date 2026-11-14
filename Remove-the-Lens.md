The tool reads the laser line directly on the bare sensor. Thus, you must remove the lens. This page shows how persons removed the lens from their cameras. For one camera in detail, make a camera page from [Template: Camera](Template-Camera).

## Before you start

- A camera with a lens that unscrews is the easiest. When you buy a camera, look for this. Refer to [Select a camera](Select-a-Camera).
- Work in a clean room. Dust on the bare sensor shows as dark spots. The beam finder then ignores those strips.
- Keep the lens. When you do not use the camera, install the lens again or put a cap on the sensor.

## Procedure

These steps come from different cameras. Not all steps apply to your camera.

1. Open the case. Some cases have glue in the joints. Carefully pry at the joints.
   - On the original 1080p webcam, pry at four places. Then remove some screws.
2. Find what holds the lens holder:
   - **Threads**: unscrew the lens.
   - **Glue**: make the glue soft with isopropyl alcohol (IPA) or lacquer thinner. Use ceramic tweezers. They do not scratch the sensor.
   - **Legs with solder**: on one webcam, the holder had two legs with solder on the board. Cut the legs. Then make the glue soft.
   - **Raspberry Pi camera**: the lens has glue. Use a knife to pry the lens from the holder.
3. Remove the lens holder. Do not touch the sensor.
4. Remove or cover the LEDs near the sensor. Their light goes on the sensor and adds to the background.
   - On the original webcam, unsolder the 2 LEDs.
5. Look for glass in front of the sensor:
   - A front cover or window on the case reflects a part of the line. Remove it.
   - Some "night vision" cameras have an IR-cut filter that a solenoid moves. It is below the lens holder. Its effect on the readings is not known. If you do a test, write the result here.
6. Use an air blower to remove dust from the sensor. Do not wipe the sensor.

## After you remove the lens

1. Connect the camera.
2. Open the camera in the app.
3. Point the laser at the sensor.
4. Make sure that the line is in the live view of **1 Set up**.
5. Click **Lock for measuring**.
6. Set the exposure. Refer to **Camera** in the [README](https://github.com/bhowiebkr/laser-level-webcam#camera).

Without a lens, the **Focus** control has no effect. But if the autofocus motor moves, it can shake the sensor. **Lock for measuring** locks the motor.

## Cameras with notes

| Camera | Lens | Notes |
| --- | --- | --- |
| Original 1080p webcam | threads and glue | Pry the case at four places. Remove the screws. Unscrew the lens. Unsolder the 2 LEDs. Refer to [Camera 1080p webcam (original)](Camera-1080p-webcam-original). |
| Night Vision USB camera | threads | You can unscrew the lens. It has IR LEDs, a light sensor and an IR-cut filter on a solenoid. The filter has 2 screws at the back. |
| HBVCAM-F1716HD module | unknown | Remove the front cover. It reflects a part of the line. |
| Raspberry Pi camera | glue | Use a knife to pry the lens from the holder. |
| A US 1080p webcam | legs with solder, and glue | Cut the two legs. Make the glue soft with lacquer thinner. The sensor was very small. |

Add your camera to this table, and to the [Cameras](Cameras) page.
