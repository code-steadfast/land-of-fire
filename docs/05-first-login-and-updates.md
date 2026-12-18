# 5. First login and switching to free updates

## Log in from the browser

1. Connect the Mac to the **home Wi-Fi** (not mobile data).
2. Open `https://<SERVER-IP>:8006` (e.g. `https://192.168.1.200:8006`).
3. Browser warning *"Your connection is not private"* → **Show details → visit this website**. Normal: Proxmox uses a self-signed certificate.
4. Login:
   - User name: `root`
   - Realm: **Linux PAM standard authentication**
   - Language: English
   - Optional: tick *Save User name*
5. Popup *"No valid subscription"* → **OK**. Proxmox is free without one; this nag appears often.

## Fix the "update package database" error

Right after install you may see an error like `command 'apt-get update' failed`. Reason: Proxmox is set to the **paid (enterprise)** update channel by default. Without a subscription it is refused.

Switch to the free **no-subscription** channel:

1. Left tree: **Datacenter → konoha**.
2. Middle menu: **Updates → Repositories**.
3. Every line with **enterprise** in it (e.g. `pve-enterprise`, and a Ceph enterprise line if present) → select it → **Disable**.
4. Leave the **Debian** lines (`main contrib non-free-firmware`) alone.
5. Click **Add** → (subscription nag → OK) → Repository: **No-Subscription** → **Add**.

## Install the updates

1. Click **Updates** (just above Repositories) → **Refresh**. Nag → OK. Wait for `TASK OK`, close the window.
2. Click **Upgrade**. A terminal opens.
3. "Do you want to continue? [Y/n]" → type `y`, Enter.
4. Let it run for a few minutes. Lots of `Setting up …` and `Processing triggers …` lines are normal.
5. At the end it may say **"System not fully up to date (found N new packages)"** and drop you at a `root@konoha:/#` prompt. Finish the job there:

   ```bash
   apt update && apt full-upgrade
   ```

   Answer `y`. Repeat until it reports nothing left to upgrade (`0 upgraded, 0 newly installed`).
6. If a new kernel was installed (look for `Generating /boot/initrd.img-…-pve`), reboot: type `reboot`, or **konoha → Reboot** (top right). Wait a couple of minutes, then log in again in the browser.

> While the upgrade runs, the web page may show the login box again (session timed out or services restarted). Just log in again.

## Result

After refresh, upgrade and reboot, **Updates** showed "No updates available". The node is fully patched.

## Quick tour of the Proxmox page

- **Datacenter** – the whole setup (would hold more machines later).
- **konoha** – the mini PC itself.
  - **localnetwork** – network.
  - **local** – small storage for ISO files and templates.
  - **local-lvm** – the big storage where VM disks live.
- **konoha → Summary** – CPU, memory and disk usage.
- **Create VM / Create CT** (top right) – make a virtual machine or a container.
- **Notes** – your own notepad for the machine.
- **System → Network / Certificates / DNS / Hosts / Time** – leave alone for now; check Time shows the right time.
- **Firewall** – off by default; fine at home behind the router. Turning it on wrongly can lock you out.
- **Ceph / Replication** – need two or more servers; ignore with one.
- **Subscription** – "no key" is fine forever.

Check **Updates** about once a week: Refresh, then Upgrade if anything shows.
