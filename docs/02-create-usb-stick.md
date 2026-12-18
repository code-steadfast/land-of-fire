# 2. Create the bootable Proxmox USB stick

Done on the mini PC itself while it still had Windows. Any Windows PC works.

## Download two things

1. **Proxmox VE ISO** from <https://www.proxmox.com/en/downloads>
   - The site lists three products. Pick **Proxmox Virtual Environment** (the main one).
   - *Proxmox Backup Server* and *Proxmox Datacenter Manager* are extras for later. Ignore them.
   - I used the *Proxmox VE 9.x ISO Installer*.
2. **Rufus** from <https://rufus.ie>
   - Pick the plain `rufus-4.xx.exe`.
   - The `_x86` version is for old 32-bit PCs, `_ARM64` is for ARM laptops. Not needed for a normal Intel/AMD mini PC.

> Do **not** copy these files onto the USB stick. They stay on the PC. Rufus writes the stick for you.

## Write the stick with Rufus

1. Plug in the USB stick.
2. Open Rufus. "Check for updates online?" → **No** is fine.
3. **Device:** select the USB stick (check the size so you pick the right drive!).
4. **Boot selection:** click **SELECT** and choose the Proxmox ISO.
5. Popup *"ISOHybrid image… DD image writing mode will be enforced"* → **OK**. This is normal for Proxmox.
6. Leave everything else as is. Greyed-out options are normal in DD mode.
   - Do **not** tick "Check device for bad blocks", it just takes ages.
7. Click **START** → warning that all data will be destroyed → **OK**.
8. Wait until the status says **READY**. Close Rufus.

## What you will see afterwards

Windows now shows the stick as two or more drives (for me `D:` "not accessible" and `E:`). This is normal: the stick has Linux partitions Windows cannot read.

> If Windows asks **"Format the disk?"**, click **Cancel**. Formatting would undo what Rufus did.

Renaming the stick is pointless before this step, as Rufus overwrites the label anyway.
