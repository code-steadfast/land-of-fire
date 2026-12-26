# Land of Fire

A beginner-friendly, step-by-step record of turning a mini PC into a home server with **Proxmox VE**, running **Home Assistant** for home automation, and connecting IKEA Matter-over-Thread devices.

Written while learning, so it includes the confusing bits, the mistakes and the fixes. If you have an old PC, a new mini PC or similar hardware and want to do the same, follow the guides in order.

My home lab, named after the world of Naruto. If you know the series, the names tell you how the setup fits together. If not, this table does:

| Name | Role in Naruto | Role here |
|---|---|---|
| **Land of Fire** | The country that contains the village | This repository: the whole home lab |
| **konoha** | The Hidden Leaf Village, where everyone lives | The Proxmox server (mini PC) that hosts everything |
| **shikamaru** | The strategist who thinks ahead | The Home Assistant VM that runs the home automation |
| **hokage** | The leader who watches over the village | Planned: monitoring of everything in konoha |
| **kakashi** | The teacher | Planned: an Ubuntu VM for learning Linux |

## Guides

| # | Guide |
|---|---|
| 0 | [What is Proxmox and why use it](docs/00-what-is-proxmox.md) |
| 1 | [Before you start: hardware, Windows licence, what you need](docs/01-before-you-start.md) |
| 2 | [Create the bootable Proxmox USB stick](docs/02-create-usb-stick.md) |
| 3 | [Install Proxmox VE on konoha](docs/03-install-proxmox.md) |
| 4 | [Move the server to the router (headless)](docs/04-move-to-router.md) |
| 5 | [First login, free updates and a tour](docs/05-first-login-and-updates.md) |
| 6 | [Home Assistant VM "shikamaru", built by hand](docs/06-home-assistant-vm.md) |
| 7 | [Thread network + temperature/humidity sensor](docs/07-thread-and-temperature-sensor.md) |
| 8 | [Window sensor on a Velux roof window](docs/08-window-sensor.md) |
| 9 | [Smart bulbs and the desk plug](docs/09-lights-and-plugs.md) |
| 10 | [Balcony lights on an outdoor smart plug](docs/10-balcony-lights.md) |
| 11 | [Remote access with Tailscale](docs/11-remote-access-tailscale.md) |
| 12 | [More sensors: temperature, windows, balcony door, motion](docs/12-sensors.md) |
| 13 | [First automations: balcony, kitchen motion, airing, rain, heating](docs/13-automations.md) |
| 14 | [Voice control (Siri), the amplifier and the robot vacuum](docs/14-voice-and-media.md) |
| next | Robot vacuum automations, Alexa, smart radiator thermostats |

Also see: [Troubleshooting](docs/troubleshooting.md) · [Glossary](docs/glossary.md) · [Retrospective: getting Thread to work](docs/retrospective.md)

## My setup

| Thing | Value |
|---|---|
| Hardware | Mini PC (came with Windows 11), 500 GB NVMe, 2 network ports |
| Hypervisor | Proxmox VE 9.x on `konoha.home`, `https://<server-ip>:8006`, wired to the router |
| Home Assistant | Home Assistant OS VM `shikamaru` (VM 100, 2 cores, 4 GB RAM), `http://<ha-ip>` (port 80, see [guide 11](docs/11-remote-access-tailscale.md)); remote access via Tailscale |
| Thread border router | Google TV Streamer (Thread enabled in its settings) |
| Devices | IKEA via Matter over Thread: TIMMERFLOTTE (temp/humidity), MYGGBETT (windows/door), MYGGSPRAY (motion), KAJPLATS bulbs (E27, E14, GU10), GRILLPLATS and TOFSMYGGA plugs. Full lists in [guide 9](docs/09-lights-and-plugs.md) and [guide 12](docs/12-sensors.md). Also: Eversolo PLAY amplifier, Roborock Qrevo ([guide 14](docs/14-voice-and-media.md)) |
| Voice | Google Assistant (Google Home), Siri (HomeKit Bridge) |

## Rules for this repo

- **No secrets here.** No passwords, API tokens, Wi-Fi keys or licence keys. They live in a password manager or in a `secrets.env` file that Git ignores (see `.gitignore` and `secrets.example.env`).
- Keep the repo private until it is tidied up, then share it.

