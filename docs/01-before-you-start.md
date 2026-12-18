# 1. Before you start

## What you need

- The mini PC (or old PC) plus its power adapter
- A monitor, keyboard (and mouse) **for the install only**
- A USB stick, 8 GB or bigger (everything on it gets erased)
- A **network cable** from the PC to the router (Cat 5e is fine, Cat 6 if buying new)
- Another computer with a browser (Mac, laptop) to manage it afterwards
- A password manager entry ready for the new root password

## Check the Windows licence before wiping

The mini PC came with Windows. Installing Proxmox deletes it, so check the licence first.

1. **Settings → System → Activation.** It should say *Active*.
2. Take a photo of that screen for your records (keep it private, not in this repo).
3. Optional: try to read the key stored in the firmware. Right-click Start → **Terminal** and run:

   ```powershell
   (Get-CimInstance SoftwareLicensingService).OA3xOriginalProductKey
   ```

   - Shows a key: save it in your password manager.
   - **Blank** (my case): Windows uses a *digital licence* tied to the hardware on Microsoft's side. If you ever reinstall Windows on this same PC, it should activate by itself. Nothing to save.

## Back up

If the PC is brand new (my case), there is nothing to back up. Otherwise copy anything you care about off the drive first.

## Plan where the server will live

Proxmox needs a **wired** connection. Decide now where the PC will sit permanently:

- next to the router with a short cable, or
- elsewhere with a long cable or powerline adapters.

I learned this the hard way during install (see [guide 4](04-move-to-router.md)).
