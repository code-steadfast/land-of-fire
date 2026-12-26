# Troubleshooting and lessons learned

| Problem | Cause | Fix |
|---|---|---|
| Rufus: "DD image writing mode will be enforced" | Proxmox ISO is ISOHybrid | Normal, click OK |
| Windows asks to format the USB stick after Rufus | Linux partitions | Click Cancel |
| Wrong letters in password at console | German keyboard swaps Y/Z | Avoid Y, Z and odd symbols in the root password |
| "IP address is not valid" in installer | Typo | Type `192.168.1.200/24` exactly, no spaces |
| Typed password at `konoha login:` and saw it | That prompt asks for the **username** | Type `root` first; the password prompt is hidden |
| Can't reach the Proxmox page | Mac on mobile data / router still booting | Join the home Wi-Fi; wait for the router |
| No Wi-Fi option for Proxmox | Proxmox is designed for wired networking | Use a cable, powerline, or move the PC |
| "No valid subscription" popups | Free version | Click OK, harmless |
| `apt-get update` failed | Enterprise repo enabled | Switch to No-Subscription repo ([guide 5](05-first-login-and-updates.md)) |
| Passwords app shows the entry on iPhone but not on Mac | iCloud sync delay | Wait, or edit it on the iPhone |
| Task log times look wrong (end time before start, entries "in the future") | The PC's hardware clock was set to local time by Windows; Proxmox reads it as UTC, so it ran ~1 hour ahead until it synced with an internet time server (after reboot) | Nothing to do. Check **konoha → System → Time** shows the right time. Old log entries keep the wrong timestamps |
| Red "Update package database: Error command 'apt-get update' failed" in the task log | Leftover from before switching to the No-Subscription repo | Ignore once later refreshes say OK |
| Updates list still shows packages after upgrading | List not refreshed | Click **Refresh**; if packages remain, click **Upgrade** again |
| HA OS download: `404 Not Found` | "Latest" release (18.5) had no PC image (Pi/Yellow-only security release) | Use the newest release that contains `haos_ova-<ver>.qcow2.xz` (we used 18.4) |
| "No such file or directory" after pasting several commands | Long line broke while pasting | Paste one command at a time |
| Imported disk not visible under Hardware | Page not refreshed | Reload the browser page |
| CPU type shows `x86-64-v2-AES` on Confirm | Type "host" didn't stick | Go back to CPU tab, select **host** |
| HA location detection shows the wrong city | Guessed from the internet connection | Type the city and drag the pin |
| "Thread border router required" when adding a Matter device | Thread was **disabled** on the Google TV Streamer | Enable **Thread network** (+ share credentials) in the Streamer settings ([guide 7](07-thread-and-temperature-sensor.md)) |
| HA Thread settings: no network listed at all | No border router active | Same as above: the border router is off |
| Google TV Streamer offline in Google Home | Still on the old Wi-Fi | Reconnect it to the current Wi-Fi |
| Sensor screen blank | No batteries / plastic strip | Insert AAA batteries |
| Can't tap the sensor in Google Home | Climate view is a summary | Use the grid (all devices) view |
| No share option via "already in use → Google Home" (iPhone) | Path didn't work for us | Use the pairing code + **More options** path ([guide 8](08-window-sensor.md)) |
| "Error updating entity: not found" while naming | Renamed before setup finished | Close; device is there |
| Window sensor says open while window is shut | Magnet too far / grooves not aligned | Slide magnet along the sensor until it shows Closed; tape-test before sticking |
| Bulb's box card QR code won't scan / isn't accepted | The yellow card in the box is a link to the IKEA app, not the Matter code | Scan the **Matter QR code printed on the bulb's base** ([guide 9](09-lights-and-plugs.md)) |
| A bulb has no Matter code on it and won't pair ("Unable to add accessory") | Probably a packing mix-up or faulty bulb | Check every bulb for its code **in the store**; otherwise swap it with the receipt |
| "Thread border router required" again, although Thread is enabled | The Google TV Streamer was dozing / not reachable | Switch the TV on so the Streamer wakes; if it persists, unplug the Streamer for 10 s, wait 2 min, retry |
| "Getting your device ready…" never finishes | Google Home screen hangs, but setup completed | After ~2 min close it and check the device list |
| Tapping a light tile in Google Home only switches it; no gear icon | Light tiles toggle on tap | **Press and hold** the tile to open its page with the gear |
| Only "Help & feedback" in the menu | You opened the **room group** ("Kitchen lights"), not the single device | Go back and hold the single device tile |
| All kitchen lights change together | The room control at the top switches the whole room | Use the single device tiles below it |
| Resetting one bulb (switching power on/off 6×) also affected another bulb | Both bulbs are on the same wall/hood switch | Unscrew the other bulbs on that switch before resetting |
| A bulb shows "Something went wrong" or the wrong on/off state after bulbs were swapped | It lost connection; the app shows an old state | Switch its power off for a few seconds and on again, wait a minute |
| Hood bulb reacts slowly | Metal hood blocks the signal; border router is in another room | Expected; improves as more Thread devices are powered |
| Plug shows two devices in Google Home | One is the on/off switch, one the device/settings entry | Rename the switch to what it controls |
| Smart plug makes no click | Some plugs switch silently | Check whether the connected device turns on |
| Streamer setting "Shut off timer when inactive" | Setting it to *Never* keeps the TV screen on | Don't change it; check instead whether lights respond with the TV off |
| Outdoor socket cover came off when unplugging | Old cover with broken clips | Switch off the fuse, don't touch inside; see [guide 10](10-balcony-lights.md) |
| HA app on mobile data: keeps loading | Its address (`192.168.1.40`) only exists at home | Remote access with Tailscale ([guide 11](11-remote-access-tailscale.md)) |
| Tailscale ping works, but `http://<100.x>:8123` doesn't load | Home Assistant serves on **port 80** on this install; 8123 is refused | Use the address **without `:8123`** |
| Tailscale log: `could not connect to local backend server at 127.0.0.1:8123: connection refused` | Nothing listens on 8123 | Same: use port 80 |
| HA app: "You're disconnected… no URL that we are allowed to use" | "Most secure" mode doesn't allow `http://` addresses away from home | Choose "Less secure" (Tailscale encrypts anyway), or set up HTTPS later |
| Tailscale admin console: "This machine does not expose any routes" | No subnet routes advertised | Tailscale app → Advertise subnet routes → add `192.168.1.0/24`, then approve in the console |
| Automation editor shows "Unknown entity" | An entity ID in the YAML is wrong (guessed) | Look it up: Devices → device → sensor → gear; IDs don't always follow the same pattern ([guide 12](12-sensors.md)) |
| Orange ✕ on a condition in the editor | The condition isn't true right now (e.g. "Sun is set" at noon) | Normal |
| Humidity above 60 %, but no "open the window" notification | `numeric_state` fires only when the value **crosses** 60 % | Hourly re-check trigger ([guide 13](13-automations.md)) |
| No "Developer tools" in Settings | Renamed to **Tools** in this version | Settings → Tools → Actions |
| Motion sensor only reacts to a hand right above it | Lying flat | Stand it up, facing the walking path |
| Siri answers only in text | "Siri Responses: Automatic" + phone on silent | Choose **Prefer Spoken Responses** |
| "Hey Siri" doesn't react while filming | The camera uses the microphone | Film with another device |
| Can't scan the HomeKit QR code | It's shown on the same phone | Home app → Add Accessory → **More options…** → enter the 8-digit code |
| TV has no sound after playing music from the phone | Amplifier stays on the AirPlay input | Switch the Eversolo back to **HDMI ARC** |
| Reminders arrive while away from home | Automation doesn't know whether you're home | Presence via Ping on the iPhone's Wi-Fi IP ([guide 13](13-automations.md)) |
| Notifications without Tailscale? | Push notifications go through Apple's push service | They work anywhere; only opening the app away from home needs Tailscale |
