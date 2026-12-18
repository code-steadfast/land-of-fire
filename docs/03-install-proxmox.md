# 3. Install Proxmox VE

> Warning: this erases the PC's internal drive, including Windows.

## Boot from the USB stick

1. Leave the USB stick plugged in. Restart the PC.
2. As soon as the screen goes dark, tap the **boot menu key** repeatedly. On my mini PC it was **F7** (others use F12, F11 or Esc).
3. A boot menu appears, e.g.:
   - Windows Boot Manager
   - **UEFI USB … Partition 2**  ← pick this
   - UEFI PXE IPv4 / IPv6 Realtek (network boot, ignore)
   - Enter Setup
4. The Proxmox menu appears. Choose **Install Proxmox VE (Graphical)**.

## Installer screens

| Screen | What I chose | Notes |
|---|---|---|
| EULA | I agree | |
| Target hard disk | the internal NVMe (~500 GB) | **Options**: filesystem `ext4` (default). Leave hdsize, swapsize, maxroot, minfree, maxvz **blank** — Proxmox picks sensible sizes. |
| Location & time zone | Germany, Europe/Berlin, keyboard German (`de`) | |
| Password & email | strong root password, my normal email | Email is for alerts. **Save the password in your password manager immediately.** |
| Management network | see below | |
| Summary | check everything | "Automatically reboot after successful installation" ticked |

### Password tip

With a German keyboard layout, **Y and Z are swapped**. Avoid those letters (and special characters whose position differs) in the root password, or you may not be able to log in at the console.

Save it as: name `Proxmox`, username `root`. Add the website `https://<SERVER-IP>:8006` once you know it.

### Management network

| Field | Value | Why |
|---|---|---|
| Management interface | `nic0` | My mini PC has two ports (`nic0`, `nic1`). If one does not connect later, try the other port. |
| Hostname (FQDN) | `konoha.home` | Just the machine's name. Use `.home` (or `.lan`), **not** `.com`. You log in by IP, not by this name. |
| IP address (CIDR) | `192.168.1.200/24` | A fixed address for the server. |
| Gateway | `192.168.1.1` | The router. |
| DNS server | `192.168.1.1` | The router. |

#### How to find the right numbers

On an iPhone: **Settings → Wi-Fi → (i) next to your network → Router**. Mine was `192.168.1.1`. That is the gateway and DNS.

#### Why `.200`?

Think of the home network as a street. The router is house number 1. Phones and laptops get other numbers automatically. The server needs its **own fixed house number** so you always know where to find it.

- Any number from 2 to 254 that nobody else uses works.
- Routers usually hand out low numbers first, so a high one like 200 is safer.
- `/24` just means "same street" (`192.168.1.x`).
- It can be changed later in Proxmox, but it is fiddly.

**My mistake:** I typed the IP wrong at first and got *"IP address is not valid"*. Check for dots and no spaces: `192.168.1.200/24`.

## Install and reboot

1. Click **Install**. It takes a few minutes (it showed 3% … 99%).
2. "Installation successful" → the PC reboots.
3. **Pull out the USB stick** when the screen goes black. If you miss it and the installer starts again, just pull the stick and restart. Nothing breaks.

## After reboot

The console shows something like:

```
Welcome to the Proxmox Virtual Environment. Please use your web browser to
configure this server - connect to:

  https://192.168.1.200:8006/

konoha login:
```

`konoha login:` asks for the **username**. Type `root`, Enter, then the password (it stays invisible while typing).

A successful login shows a prompt like `root@konoha:~#`.
