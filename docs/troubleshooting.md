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
