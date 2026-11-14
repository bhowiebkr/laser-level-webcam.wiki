This is the 1080p webcam that the tool started with. Some persons bought the same model for this reason. The shop calls it a 1080p "HD N5" webcam with a 110° view angle.

## Camera

- **Name in the app**: unknown. Add it if you know it.
- **USB ID**: unknown. Add it from `laser camera --usb`.
- **USB speed**: unknown.
- **Sensor**: unknown chip. Refer to [Sensors](Sensors).
- **Pixel pitch** and **Full size**: about 3.07 µm, 1920 × 1080. A photo of the board, scaled from a known width, gave an active area of about 5.9 × 3.6 mm. The defaults of the app, 3.00 µm and 1920 × 1080, are near these values.
- **Smaller modes**: unknown. Add it if you know it.

## Modes

Unknown for 2.x. Paste the format and frame lines of `laser camera --usb`.

| Size | Format | Frame rate | Notes |
| --- | --- | --- | --- |
| | | | |

## Controls

Unknown for 2.x. Click **Lock for measuring**. Then write which controls stay amber or red.

## Remove the lens

1. Pry the case open at four places. The case has glue.
2. Remove the screws.
3. Unscrew the lens from the back of the circuit board.
4. A sticky compound also holds the lens housing. Carefully pry the housing with a small screwdriver.
5. To remove the compound, use ceramic tweezers and isopropyl alcohol (IPA). Or keep the compound. Then you can attach the lens again when you do not use the camera.
6. Unsolder the 2 LEDs. They are bright, and the sensor sees their light.

For the general steps, refer to [Remove the lens](Remove-the-Lens).

## Results

- **Tested on**: the 1.x Python program on Windows. Results with 2.x: unknown. Add them if you have them.
- **Repeatability**: with the 1.x program in a quiet room, 0.6 to 1 µm. With air conditioning on and persons in the room, 1 to 2 µm. Refer to [Results](Results).
- **Warm-up**: the reading drifted for some minutes after the camera started. Use **2 Wait**.
- **Problems**: none known.

## Where to buy

| Shop | Link | Date |
| --- | --- | --- |
| Amazon Canada | https://www.amazon.ca/dp/B07VL7BNLZ | Link from 2023, not looked at after that. A camera from the same shop page can have a different chip. |
