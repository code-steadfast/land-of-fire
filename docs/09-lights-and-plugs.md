# 9. Smart bulbs and the desk plug (IKEA KAJPLATS, GRILLPLATS)

## What's installed

| Name (Google Home + Home Assistant) | Room | Device | Status |
|---|---|---|---|
| Hood light 1 | Kitchen | KAJPLATS E14, 806 lm, white spectrum | ✅ paired (slow to react, see below) |
| Hood light 2 | Kitchen | KAJPLATS E14, 806 lm, white spectrum | ❌ won't pair, see [open items](#open-items) |
| Kitchen light | Kitchen | KAJPLATS GU10, 575 lm, white spectrum, 5 W | ✅ |
| Bedroom light | Bedroom | KAJPLATS E27, 1521 lm, white spectrum (ceiling pendant) | ✅ |
| Desk lamp | Bedroom | KAJPLATS E27, 1055 lm, colour + white | ✅ |
| Hall light 1–3 | Hall | KAJPLATS E27, 1055 lm, colour + white (3-arm ceiling lamp) | ✅ |
| Desk power | Bedroom | GRILLPLATS smart plug → power strip → monitor + dock | ✅ |
| Balcony lights | Balcony | TOFSMYGGA outdoor plug → light chain, see [guide 10](10-balcony-lights.md) | ✅ paired, mounting pending |

All are **Matter over Thread**, added in Google Home first and then shared to Home Assistant, exactly like the sensors in [guide 7](07-thread-and-temperature-sensor.md).

## Before you buy: check in the store

1. **Name and logo**: the box says **KAJPLATS** and has the **Matter logo** (three small triangles). Look-alikes on the same shelf are **not** smart: SOLHETTA (normal LED), LUNNOM (decorative filament).
2. **Base**: E27 (big screw), E14 (small screw), GU10 (two pins). Take the old bulb or a photo of it.
3. **Power**: the real power is printed as **"Pon"** on the box (e.g. `Pon 5 W`). It must be below the lamp's maximum (our kitchen spot: max 7 W). The "75 W" on the front is only a brightness comparison.
4. **Colour or white**: "Weißspektrum" = warm to cool white only. "Farb- und Weißspektrum" = colours as well, usually a bit less bright.
5. **Open the box and check the bulb itself has a Matter QR code printed on its base.** One of our bulbs had no code on the bulb and could not be paired. The yellow card in the box is **not** the pairing code.
6. Keep the receipt.

## Rules that save trouble

- **Wall switches stay on.** A smart bulb with no power is offline, and it also stops passing the Thread signal on to other devices.
- **Never put a smart bulb behind a smart plug.** Same reason. The desk lamp goes into an always-on socket, not into the "Desk power" strip.
- **Name a device after what it switches**, not after the plug or bulb: "Balcony lights", "Desk power", "Kitchen light". Don't use a room name alone ("Kitchen"), or voice commands for the room hit everything in it.
- **More powered Thread devices = a stronger network.** Every bulb and plug relays the signal.

## Add a bulb (same procedure every time)

One bulb at a time, so you always know which code belongs to which bulb.

1. Screw in the bulb and **switch the light on**. It must have power while pairing.
2. **Google Home**: **+** → **Add device** → **Matter device** → **scan the QR code on the bulb** → name it → room.
   - The screen "Getting your device ready…" can hang. After ~2 minutes, close it and check the device list; it is usually already added.
3. **Google Home → press and hold the device tile** (a short tap only switches it on/off) → **gear icon** → **Linked Matter apps & services** → **Link apps & services** → **Use pairing code** → copy.
   - If you only see "Help & feedback", you are on the **room group** (e.g. "Kitchen lights"), not the single device, or setup isn't finished yet. Go back and hold the single tile.
4. **Home Assistant app** → **Settings** → **Devices & services** → **Add device** → **Add Matter device** → **"No, it's new"** → **More options** → paste the code → same name, same area.
5. Test: switch it on and off from both apps.

### Plugs show two entries

The TOFSMYGGA and GRILLPLATS appear twice in Google Home: one entry with an **on/off switch** and one **device/settings** entry. Rename the switch to the useful name ("Desk power"); the settings entry ("Desk plug") is only for the pairing code. Some plugs switch almost silently, so no click doesn't mean it failed.

## Desk power

Wall → **GRILLPLATS** → 3-way strip → monitor + laptop dock. Switching it off removes standby power at the desk. Note: when it's off, the laptop doesn't charge through the dock.

## Notes on the kitchen hood

The hood is metal, which weakens the radio signal, and the Google TV Streamer (border router) is in another room. The hood bulb reacts noticeably slower than the others. Expected to improve as more Thread devices are powered around the flat.

## Open items

- **Hood light 2**: Google Home finds it, then fails with "Unable to add accessory". The bulb has no Matter code printed on it, and the card in its box doesn't match. Plan: try once more later (stronger Thread network now), otherwise swap it at IKEA with the receipt. Until then it works as a normal bulb.
- **Google TV Streamer standby**: check whether all lights still respond with the TV switched off for a while (see troubleshooting).
- **Sensors** (2× TIMMERFLOTTE, 3× MYGGBETT, 1× MYGGSPRAY motion sensor): waiting for AAA batteries.
