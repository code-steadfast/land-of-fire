# 14. Voice control (Siri), the amplifier and the robot vacuum

## Which voice assistant?

| Assistant | Status | How |
|---|---|---|
| **Google Assistant** | Works, nothing to set up | Lights are in Google Home; the Google TV Streamer is the Thread border router |
| **Siri** | Set up (below) | Home Assistant **HomeKit Bridge** → Apple Home app |
| **Alexa** | Open | Only if the Echo models support Matter (Alexa app → Devices → Echo & Alexa → About). Then add the lights directly with a Matter pairing code. Routing Alexa through Home Assistant needs a paid Nabu Casa subscription, so we skip that |

## Turn on Siri on the iPhone

1. **Settings → Siri** (on some models "Apple Intelligence & Siri") → turn on **"Siri" or "Hey Siri"** and do the short voice setup.
2. **Allow Siri When Locked**: on.
3. **Siri Responses → "Prefer Spoken Responses"**. With "Automatic", Siri answers only in text while the phone is on silent. With headphones connected, the voice goes to the headphones.
4. Button: **press and hold the side (power) button**, the upper one on the right. The lower button on the right is **Camera Control**, not Siri.

Siri doesn't listen while the camera records video (the microphone is busy). Film a demo with a second device.

## HomeKit Bridge (Siri controls the lights)

1. Home Assistant: **Settings → Devices & services → + Add integration → HomeKit Bridge**.
2. Domains: tick only **Light** and **Switch**. (Sensor would let Siri read temperatures but adds clutter like battery sensors. Climate is for smart thermostats, add it once there are any.)
3. Name the bridge **HomeKit Bridge**; no area needed.
4. Open Home Assistant's **Notifications** (bell): there's an **8-digit pairing code** and QR code. Never share the code.
5. iPhone **Home** app → **+ → Add Accessory → More options…** (you can't scan a QR code shown on the same phone) → **HomeKit Bridge** → enter the code.
6. Pick a room for the bridge, then a room for **each light**. Rooms make "Siri, turn off the bedroom" work.

Phrases:

- "Hey Siri, turn on the kitchen light."
- "Hey Siri, turn off the bedroom."
- "Hey Siri, dim the hall lights to 50 %."
- "Hey Siri, turn off all the lights."

Without an Apple TV or HomePod as home hub, Siri control works **only at home** (iPhone on the home Wi-Fi). Motion sensors are still needed: Siri is for asking, motion sensors switch lights by themselves.

Siri mostly needs a new "Siri" for each command; it only listens again by itself when it asks a question back. Several things fit in one sentence: "Siri, turn on the hall lights and the desk lamp."

## Amplifier: Eversolo PLAY

A streaming amplifier (DAC + amp) in the living room, connected to the TV by **HDMI ARC**. It supports AirPlay, Spotify Connect, Tidal/Qobuz Connect, UPnP/DLNA and Bluetooth 5.3. It showed up in Home Assistant as **PLAY** (DLNA Digital Media Renderer).

**Play music from iPhone or Mac: AirPlay.** In the music app (e.g. YouTube Music) tap the AirPlay/cast icon → **PLAY**. AirPlay has better sound and range than Bluetooth.

**Voice while AirPlaying**: "Hey Siri, pause / next song / volume up" work, because Siri controls the phone. "Hey Siri, play music on PLAY" works only if Apple treats it as an AirPlay 2 speaker; try it.

**In Home Assistant**: added via **Settings → Devices & services → DLNA Digital Media Renderer → Add** (area Living Room). For now it only shows play/pause and volume. Possible later: spoken announcements through the speakers (e.g. the rain warning), volume automations. Picking songs is better done from the phone. The TV also shows up under DLNA; not needed.

**TV has no sound after AirPlaying from the phone**: the amplifier has one active input. AirPlay switches it away from **HDMI ARC**, and it doesn't switch back when the phone stops. Switch the input back to **HDMI ARC** in the Eversolo app or on its touchscreen. The DLNA connection in Home Assistant can't change inputs; an auto-switch setting in the amplifier or a community integration might, still to check.

## Robot vacuum: Roborock Qrevo

Home Assistant discovered it. **Settings → Devices & services → Roborock → Add** → server region **EU** → email of the Roborock app account → code from the email. Area can be skipped (the robot drives everywhere; the dock went to Living Room). It added the **Roborock Qrevo** and **Roborock Qrevo Dock** (54 entities).

Automations come later, after tidying the cables so the robot doesn't get stuck. Ideas: clean when nobody is home (needs location permission "Always" in the companion app), clean on a schedule, notify when done or when the water tank or dustbin needs attention, "Hey Siri, start the vacuum".

## Other devices Home Assistant found

Philips TV (optional: TV on/off), Google Cast (the Hall TV Streamer), UPnP for the O2 router (not needed: **Ignore**).
