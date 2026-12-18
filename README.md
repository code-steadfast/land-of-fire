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

## My setup

| Thing | Value |
|---|---|
| Hardware | Mini PC (came with Windows 11), 500 GB NVMe, 2 network ports |
| Plan | Proxmox VE, then Home Assistant in a VM |

## Rules for this repo

- **No secrets here.** No passwords, API tokens, Wi-Fi keys or licence keys. They live in a password manager or in a `secrets.env` file that Git ignores (see `.gitignore` and `secrets.example.env`).
- Keep the repo private until it is tidied up, then share it.

