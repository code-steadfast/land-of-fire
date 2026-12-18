# 7. Thread network + first sensor (IKEA TIMMERFLOTTE temperature/humidity)

## The idea in plain words

- **Matter** is the common language of new smart home devices.
- **Thread** is the small radio network many Matter devices (like IKEA's TIMMERFLOTTE, MYGGBETT, GRILLPLATS) use.
- Shikamaru can't hear Thread radio by itself. It needs a **Thread border router**: a device that connects the Thread network to the home network.

Possible border routers:

| Option | Cost | Notes |
|---|---|---|
| **Google TV Streamer** (2024, the flat box) | already owned | **What worked.** Thread was switched off in its settings. |
| Amazon Echo (4th gen) / some Echo Shows | already owned | Has Thread built in. **Not tested.** |
| USB Thread stick (e.g. Home Assistant Connect) | ~40–50 € | Plugs into the server; HA runs its own Thread network |
| IKEA DIRIGERA hub | extra box | Devices go through the IKEA app first |
| Apple TV / HomePod mini | most expensive | |

> **Check what you already own first** — including its settings — before buying anything. See [the retrospective](retrospective.md) for how we nearly bought a stick we didn't need.

Google Home / Alexa don't replace Home Assistant here. Google Home is only the **doorway** to get a device onto Google's Thread network. After that, the device is shared to Home Assistant, and Home Assistant is where you use it.

## Step 1: Turn on Thread on the Google TV Streamer

1. Turn on the TV and switch to the Streamer's HDMI input.
2. Make sure the Streamer is online on the home Wi-Fi (it was offline after the Wi-Fi had been changed).
3. Open the quick settings panel, then the **gear icon** at the top right of the blue panel → **All settings**.
4. Scroll down to **Network & Internet**.
5. Under the Wi-Fi list, open **See all** → **Other options**. There you'll find *Quick connect*, *Add new network*, *Scanning always available* and **Thread network**.
6. **Thread network** was **disabled** → **enable** it.
7. Also enable **Share Thread network credentials**.

Path in short: **Settings (gear) → All settings → Network & Internet → See all → Other options → Thread network**

## Step 2: Matter and Thread in Home Assistant

In the Home Assistant app: **Settings → Devices & services → Add integration**

1. **Matter** → it installs the **Matter Server** app/add-on → wait → "Created configuration for Matter" → **Finish**.
2. **Thread** → add it. Then **Thread → Thread settings** shows the networks it can see.
   - Before step 1: "You don't have a preferred network yet" and **no network listed at all** → the border router was not running.
   - After step 1: one Google border router appeared (named like `Google XXXXX`).

## Step 3: Power the sensor

- Blank screen = no power. Twist the back cover off, insert AAA batteries (IKEA usually doesn't include them) or pull the plastic strip.
- The screen then shows humidity (%) and temperature (°C).
- **Take a photo of the QR code / Matter number on the back** before mounting it. You need it to re-add the device later.

## Step 4: Add the sensor to Google Home (the doorway)

Google Home app on the iPhone:

1. **+ → Device → New device** → pick your home. It found the TIMMERFLOTTE nearby.
2. "Connect this device to your Google account" → continue.
3. "Your device will be added to iOS and Google Home" → next. (The iPhone keeps a note of it too.)
4. iOS **Accessory setup** sheet → scan the QR code. (If you cancel by mistake, just start again.)
5. Name it (e.g. `Living room`) and pick the room → **Done**.

It now shows the temperature in Google Home (Climate view).

## Step 5: Get a pairing code from Google Home

The tile in the **Climate** view can't be tapped; it's only a summary.

1. Tap the **grid icon** (four squares) at the top to see all devices.
2. Tap the sensor → **gear** (settings).
3. **Linked Matter apps & services** (it lists vendor IDs already linked, e.g. IKEA and Google).
4. **Link apps & services → Use pairing code** → **copy** the code.

## Step 6: Add it to Home Assistant with that code

Home Assistant app:

1. **Settings → Devices & services → Matter** (or the **Devices** tab) → **Add device → Add Matter device**.
2. The iOS sheet shows the nearby device (TIMMERFLOTTE). Select it.
3. Don't scan. Tap **More options** → enter setup code → **paste the pairing code**.
4. "This may take a few minutes" → name it (`Living room`) → done.

**Result:** Home Assistant shows living room **temperature and humidity**. First device working end to end, with no extra hardware.
