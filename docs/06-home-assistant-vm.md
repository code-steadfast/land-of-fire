# 6. Home Assistant VM ("shikamaru"), built by hand

## Why Home Assistant

There are alternatives (openHAB, ioBroker, or just the IKEA / Apple / Google apps). Home Assistant was picked because:

- it is the biggest open-source smart home platform and supports almost every brand, including IKEA Matter devices;
- there is an answer online for almost every problem;
- the vendor apps are simpler but hit their limits quickly.

Building our own smart home software is not realistic: talking to Matter, Thread and all the brands is years of work by thousands of people.

## Why Home Assistant **OS** in a VM

Home Assistant comes in several flavours. **Home Assistant OS** is the full package: add-on (app) store, backups and updates built in. Running it in Docker on Ubuntu loses those and means more fiddling forever.

Plan: Home Assistant OS for the house (it just works), and later a separate Ubuntu VM ("kakashi") to tinker and learn Linux on.

## Why by hand and not with a script

A popular one-line community script can create the VM automatically. We built it manually instead, to understand what a VM is made of. Nothing is "cloned": the official Home Assistant disk image is downloaded either way.

Think of it like this: the VM is an **empty computer** (CPU, memory, network, no disk). The Home Assistant image is a **ready-made hard drive** with the OS and Home Assistant already installed. We create the empty computer, then plug in that drive.

## Naming

| Thing | Name | Why |
|---|---|---|
| Proxmox host | `konoha` | The village where everything lives |
| Home Assistant VM | `shikamaru` | The strategist: watches everything, thinks ahead, makes things happen |
| Reserved | `hokage` | Later: something that oversees the whole village, e.g. monitoring |
| Reserved | `kakashi` | Later: Ubuntu learning VM (the teacher) |

Use **lowercase** names. In the Linux world some tools treat `Shikamaru` and `shikamaru` as different things.

## Step 1: Create the empty VM

Proxmox → top right **Create VM**.

| Tab | Setting | Value | Note |
|---|---|---|---|
| General | Node / VM ID / Name | `konoha` / `100` / `shikamaru` | |
| General | Advanced (bottom) | ticked | shows extra options |
| General | Start at boot | ticked | starts by itself when konoha restarts |
| General | Add to HA | **unticked** | HA here means *High Availability* (multi-server), not Home Assistant |
| OS | Media | **Do not use any media** | the disk comes later |
| OS | Guest OS | Linux | |
| OS | Architecture | default (host) | mini PC is x86 |
| System | Graphic card | Default | |
| System | Machine | **q35** | |
| System | BIOS | **OVMF (UEFI)** | Home Assistant OS needs UEFI |
| System | Add EFI disk | ticked, storage `local-lvm` | |
| System | Pre-Enroll keys | **unticked** | that is Secure Boot, which HA OS doesn't like |
| System | SCSI Controller | VirtIO SCSI single | fastest, Proxmox default |
| System | Qemu Agent | ticked | |
| System | Add TPM | unticked | |
| Disks | scsi0 | **delete it** | we import the HA disk instead |
| CPU | Sockets / Cores | 1 / **2** | HA is light; leaves room for other VMs; can be changed later |
| CPU | Type | **host** | a bit faster. *I first missed this and the summary showed `x86-64-v2-AES` — check on the Confirm page.* |
| CPU | other options | leave | CPU limit 0 = unlimited |
| Memory | Memory (MiB) | **4096** | default was 2048 |
| Memory | Ballooning / KSM | leave ticked | |
| Network | Bridge / Model | `vmbr0` / VirtIO | defaults, firewall on |
| Confirm | Start after created | **unticked** | no disk yet, it would not boot |

Click **Finish**. `100 (shikamaru)` appears under konoha. Its Summary shows boot disk size 0 — an empty computer.

## Step 2: Download the Home Assistant OS disk

**konoha → Shell** (the host's shell, not the VM's). Paste commands **one at a time**; long lines can break when pasting several at once.

```bash
cd /tmp
VER=$(curl -s https://api.github.com/repos/home-assistant/operating-system/releases/latest | grep tag_name | cut -d '"' -f4)
echo $VER
```

This printed `18.5`, but downloading gave **404 Not Found**. Reason: 18.5 was a security release only for Raspberry Pi and Home Assistant Yellow, so it has no PC (`ova`) image. Lesson: check <https://github.com/home-assistant/operating-system/releases> for the newest release that actually contains `haos_ova-<version>.qcow2.xz`. We used the previous one:

```bash
VER=18.4
wget https://github.com/home-assistant/operating-system/releases/download/$VER/haos_ova-$VER.qcow2.xz
unxz haos_ova-$VER.qcow2.xz
```

No need to organise folders: `/tmp` is a scratch area, and Proxmox stores the imported disk in `local-lvm` itself.

## Step 3: Import the disk into VM 100

```bash
qm disk import 100 haos_ova-$VER.qcow2 local-lvm
```

`qm` is the Proxmox VM tool. It copies the image into `local-lvm` as a disk belonging to VM 100. Output ends with `unused0: successfully imported disk 'local-lvm:vm-100-disk-1'`.

Afterwards the file in `/tmp` can be deleted: `rm /tmp/haos_ova-*.qcow2`

## Step 4: Attach the disk and set boot order

1. **shikamaru → Hardware**. (Reload the browser page if the new disk doesn't show.)
2. Double-click **Unused Disk 0** → Bus **SCSI** → tick **Discard** (frees space on the SSD when HA deletes files) → leave the rest (IO thread on, no cache, unlimited bandwidth) → **Add**.
3. Result: **Hard Disk (scsi0)** `local-lvm:vm-100-disk-1, discard=on, iothread=1, size=32G`.
4. **shikamaru → Options → Boot Order** → tick **scsi0**, drag it to position 1, untick `ide2` and `net0` → **OK**.

## Step 5: First boot

1. **Start** (top right), then **Console**.
2. First boot shows messages like "A start job is running for HassOS data disk detach". Normal; wait a few minutes.
3. The banner "Welcome to the Home Assistant command line interface" shows the IP address (mine: `192.168.1.40/24`), the **Home Assistant URL** (`http://<ip>:8123`) and the **Observer URL** (`http://<ip>:4357`, a small health page, no login).
4. Close the console ("leave this page?" → yes). The VM keeps running.

> To do: the `.40` address came from the router (DHCP) and could change. Reserve it in the router so it stays fixed.

## Step 6: Onboarding in the browser

1. Open `http://<ip>:8123` (**http**, not https). If that is refused, try `http://<ip>` without the port: newer installs serve on port 80 although the banner says 8123 ([guide 11](11-remote-access-tailscale.md)). First start can show "Preparing Home Assistant" for up to ~20 minutes.
2. **Create my smart home** → your name, a **lowercase username**, a strong password → **save it in your password manager** with the `:8123` address. This is *your* login, so use your own name, not the machine's.
3. **Home location**: the address search is picky, and "detect location" guessed Amsterdam (it uses the internet connection). Type the city and drag the pin. Used for sunset times and weather; it stays on your server.
4. **Analytics**: optional. I left everything off.
5. **Discovered devices** (TV, router, media renderer): skip for now → **Finish**.

## Step 7: Home Assistant app on the phone

Needed later to add Matter devices (it scans their QR codes).

1. Install **Home Assistant** (blue icon with a house) from the App Store.
2. It finds the server on the home Wi-Fi. Log in with your HA user.
3. Device name: keep the default (e.g. "Akshit's iPhone").
4. Connection: **local** for now (remote access later, properly).
5. Location: **Allow while using**, then **Change to Always Allow**. Needed for "when I leave home" automations; it goes only to your own server.
6. Security: **Most secure**. Allow notifications / critical alerts.

## Password manager tidy-up

Rename entries so they are easy to find, and keep the web address on each so autofill works:

| Entry | Address |
|---|---|
| Konoha (Proxmox, user `root`) | `https://<server-ip>:8006` |
| Shikamaru (Home Assistant) | `http://<ha-ip>:8123` |
| Router | `http://192.168.1.1` |

Delete duplicates once the address is on the right entry.
