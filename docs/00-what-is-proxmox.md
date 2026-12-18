# 0. What is Proxmox and why use it

## In one sentence

Proxmox VE is free, open-source software that you install **directly onto a computer** (instead of Windows). It turns that one machine into a box that runs many **virtual machines (VMs)** and **containers** side by side, all managed from a web page.

## Why install it instead of using Windows

- **One machine, many jobs.** Home Assistant in one box, an ad blocker in another, a media server in a third. If one breaks, the others keep running.
- **Snapshots.** Before a risky change, take a snapshot. If it goes wrong, roll back in seconds. Perfect for learning.
- **Runs 24/7 quietly.** No forced Windows restarts or pop-ups.
- **Managed from any browser.** After setup the mini PC needs no screen, keyboard or mouse.
- **Windows is still possible.** You can run Windows as a VM inside Proxmox later if you need it.

## Downsides

- Some learning curve at the start.
- It **wipes the whole drive**. It is not dual boot.
- It needs a **network cable**. Proxmox does not work properly over Wi-Fi.

## How the pieces fit

```
Mini PC
└── Proxmox VE (the "host", named konoha)      ->  https://<SERVER-IP>:8006
    ├── VM: Home Assistant                      ->  its own web page for the smart home
    ├── VM: Ubuntu / Windows (optional)
    └── Containers: small services (later)
```

Two web pages to remember:

- **Proxmox** page manages the boxes (create, start, stop, snapshot).
- **Home Assistant** page manages the house (lights, sensors, automations).

## VM vs container

| | Virtual machine (VM) | Container (LXC) |
|---|---|---|
| What it is | A full pretend computer with its own OS | A lightweight, isolated Linux environment |
| Good for | Home Assistant OS, Windows, anything needing its own kernel | Small services (ad blocker, dashboards) |
| Resource use | Heavier | Very light |
