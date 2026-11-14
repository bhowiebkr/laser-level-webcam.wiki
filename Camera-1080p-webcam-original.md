This is the 1080p webcam that the tool was first made with. Several people bought the same model on purpose. The listing calls it a 1080p "HD N5" webcam with a 110° view angle.

## Camera

- **Name in the app**: unknown. Please add it.
- **USB ID**: unknown. Please add it from `laser camera --usb`.
- **USB speed**: unknown.
- **Sensor**: unknown chip. Refer to [Sensors](Sensors).
- **Pixel pitch** and **Full size**: about 3.07 µm, 1920 × 1080. A photo of the board, scaled from a known width, gave an active area of about 5.9 × 3.6 mm. The app's defaults, 3.00 µm and 1920 × 1080, are near these values.
- **Smaller modes**: unknown. Please add it.

## Modes

Unknown for 2.x. Please paste the format and frame lines of `laser camera --usb`.

| Size | Format | Frame rate | Notes |
| --- | --- | --- | --- |
| | | | |

## Controls

Unknown for 2.x. Please write which controls stay amber or red after **Lock for measuring**.

## Removing the lens

1. Pry the case open at four places. The case is glued.
2. Remove the screws.
3. Unscrew the lens from the back of the circuit board.
4. A sticky compound also holds the lens housing. Pry it off carefully with a small screwdriver. To remove the compound, use ceramic tweezers and isopropyl alcohol (IPA). Or leave it, so that you can stick the lens back on when you do not use the camera.
5. Unsolder the 2 LEDs. They are bright, and the sensor sees their light.

Refer to [Removing the lens](Removing-the-Lens) for general steps.

## Results

- **Platforms tried**: the 1.x Python program on Windows. Results with 2.x: unknown, please add them.
- **Repeatability**: with the 1.x program in a quiet room, 0.6 to 1 µm. With air conditioning on and persons in the room, 1 to 2 µm. Refer to [Results](Results).
- **Warm-up**: the reading drifted for some minutes after the camera started. Use **2 Wait**.
- **Problems**: none known.

## Where to buy

| Shop | Link | Checked |
| --- | --- | --- |
| Amazon Canada | https://www.amazon.ca/dp/B07VL7BNLZ | Link from 2023, not checked since. The same listing can ship a different chip. |
