# 4. Move the server to the router (headless)

## The problem I hit

Proxmox needs a **network cable**. My router and my desk with the monitor are in different places, and the cable was not long enough.

## The fix

Finish the install at the desk with the monitor (the network settings are typed in by hand, so no cable is needed during install). Then move the PC.

After install, the server **never needs a monitor, keyboard or mouse again**. Only power and a network cable.

## Steps

1. At the console, log in as `root` and shut down cleanly:

   ```bash
   poweroff
   ```

2. Wait until the PC's light is off. Unplug everything.
3. Take the PC **and its power adapter** to the router.
4. Plug in power (a power strip if the socket is taken).
5. Plug a network cable from the PC (first port, `nic0`) into a **LAN** port on the router (`LAN 1`, `LAN 2`, …).
   - **Not** the `WAN` / DSL port. That is where the internet comes in.
   - A blinking light next to the port means the cable works.
6. Switch the PC on and give it about two minutes.

## Router hiccups

When I moved plugs around, the router lost power and took a long time to come back (red blinking, Wi-Fi network missing). Fix: unplug the router fully, plug it back in, and **wait several minutes**.

Good to know: the **home network works even when the internet is down**. As long as the Mac is on the home Wi-Fi, it can reach the server.

## Later improvements

- A longer flat Cat 6 cable along the wall, or
- Powerline adapters (network through the power sockets)

…so the server can live wherever is convenient.
