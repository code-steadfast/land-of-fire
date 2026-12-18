# 8. Window sensor (IKEA MYGGBETT) on a Velux roof window

## What it does (and doesn't)

It only knows **open** or **closed**. It can't open or close the window. Use it for things like a reminder when the window has been open too long while airing the room (*Lüften*), or to know when a door opens.

Two pieces:

- **Sensor**: the bigger piece with the round button.
- **Magnet**: the plain piece.

When the magnet is right next to the sensor → closed. When it moves away → open.

## Add it (same procedure as the temperature sensor)

**Reuse exactly what worked in [guide 7](07-thread-and-temperature-sensor.md).**

1. Power it on (battery).
2. **Google Home**: + → Device → scan the QR code → name it with the room, e.g. **`Living room window`** (there are roof windows in several rooms) → room Living Room → done.
3. **Google Home → Living room window → settings → Linked Matter apps & services → Link apps & services → Use pairing code → copy.**
4. **Home Assistant app → Settings → Devices & services → Devices → Add device → Add Matter device** → in the iOS sheet choose **"No, it's new" → More options → Door/window sensor → setup code** → paste → continue → name it.

> Don't use the "It's already in use → Google Home" path on the iPhone: it didn't show any share option for us. The pairing-code path above works.

If **"Error updating entity: not found"** appears when renaming, it was renamed before setup finished. Close it; the device is there (`binary_sensor … Living room window`).

Quick test before mounting: hold the magnet against the sensor → **Closed**; pull it away → **Open**.

## Placement on a Velux centre-pivot roof window

These windows tip around a pivot in the **middle of the sides**: the top swings in, the bottom swings out. Near the pivot the window barely moves, so the sensor wouldn't notice.

- Mount on the **bottom edge** (or the side near a bottom corner), away from the pivot. Avoid the top, where the roller blind is.
- **Sensor on the fixed frame**, **magnet on the sash** (the moving part), side by side when closed. (The other way round also works.)
- Line up the **little grooves** on both pieces directly opposite each other.
- Keep the gap as small as possible.

### Test before sticking

1. Fix both pieces with **tape** first.
2. Close the window → Home Assistant should say **Closed**. Open it → **Open**.
3. No place to hold the phone? Open/close a few times, then check the device's **history/logbook** in Home Assistant; every change is logged with the time.
4. If it says *open* while shut: the magnet is too far or misaligned. **Slide** it slowly along the sensor (easier than pulling it away) until it flips to Closed. A few millimetres make the difference.
5. Then stick both pieces down.

Note: a window that is pushed shut but **not latched** still shows Closed, because the sensor only detects the magnet's distance. Making it stricter means moving the magnet to the very edge of the range, which is fiddly; we kept the reliable position.

## Next

- **GRILLPLATS smart plug**: same procedure. No use yet (all lights are wired to wall switches); a lamp or fairy lights are the classic first use.
- Automation idea: notify the phone if the living room window is open longer than 10 minutes.
- Reserve the Home Assistant IP in the router.
