The tool reads the laser line directly on the bare sensor. So the lens must come off. This page collects how people removed the lens from their cameras. For one camera in detail, make a camera page from [Template: Camera](Template-Camera).

## Before you start

- A camera with a lens that unscrews is the easiest. Look for this when you buy. Refer to [Buying a camera](Buying-a-Camera).
- Work in a clean room. Dust on the bare sensor shows as dark spots and causes dropped strips.
- Keep the lens. Put it back, or put a cap on the sensor, when you do not use the camera.

## Steps that worked

These steps come from different cameras. Not all steps apply to your camera.

1. Open the case. Some cases are glued. Pry gently at the joints. On the original 1080p webcam, pry at four places and then remove a few screws.
2. Find how the lens holder is held:
   - **Threads**: turn the lens out.
   - **Glue**: soften it with isopropyl alcohol (IPA) or lacquer thinner. Ceramic tweezers do not scratch the sensor.
   - **Soldered legs**: on one webcam the holder had two legs soldered to the board. Cut the legs, then soften the glue.
   - **Raspberry Pi camera**: the lens is glued in. Pry it off with a knife.
3. Remove the lens holder. Do not touch the sensor.
4. Remove the LEDs near the sensor, or cover them. They light the sensor and add light to the background. On the original webcam, unsolder the 2 LEDs.
5. Look for glass in front of the sensor:
   - A front cover or window on the case reflects a part of the line. Remove it.
   - Some cameras have an IR-cut filter that moves on a solenoid ("night vision" cameras). It is below the lens holder. Its effect on the readings is not known yet. If you test it, write the result here.
6. Blow dust off the sensor with an air blower. Do not wipe the sensor.

## After you remove the lens

1. Connect the camera and open it in the app.
2. Point the laser at the sensor.
3. Check that the line is in the live view of **1 Set up**.
4. Lock the camera and set the exposure. Refer to **Camera** in the [README](https://github.com/bhowiebkr/laser-level-webcam#camera).

Without a lens, the **Focus** control has no effect. But an autofocus motor that moves can shake the sensor. **Lock for measuring** locks it.

## Cameras with notes

| Camera | Lens | Notes |
| --- | --- | --- |
| Original 1080p webcam | threads and glue | Pry the case at four places, remove the screws, unscrew the lens, unsolder the 2 LEDs. Refer to [Camera 1080p webcam (original)](Camera-1080p-webcam-original). |
| Night Vision USB camera | threads | The lens unscrews. Has IR LEDs, a light sensor and an IR-cut filter on a solenoid (2 screws from the back). |
| HBVCAM-F1716HD module | unknown | Remove the front cover. It reflects a part of the line. |
| Raspberry Pi camera | glued | Pry the lens off with a knife. |
| A US 1080p webcam | soldered legs and glue | Cut the two legs, soften the glue with lacquer thinner. The sensor was very small. |

Add your camera to this table, and to the [Cameras](Cameras) page.
