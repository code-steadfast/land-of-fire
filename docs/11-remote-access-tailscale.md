# 11. Remote access with Tailscale (free, no open ports)

## The problem

At home the Home Assistant app connects to `192.168.1.40`. That address only exists inside the home Wi-Fi, so on mobile data the app can't reach Home Assistant.

Options:

| Option | Cost | Notes |
|---|---|---|
| **Tailscale** (chosen) | Free | Private VPN between your own devices. Nothing is opened to the internet |
| Home Assistant Cloud (Nabu Casa) | Monthly | Easiest, supports the HA project |
| Open a port on the router | Free | **Don't.** Exposes Home Assistant to the whole internet |

Tip: the **Google Home app** already controls the Matter lights and plugs from outside, without any of this.

## How it works

Every device with Tailscale joins a private network called a **tailnet** (ours: `code-steadfast.github`). Devices in it get a `100.x.y.z` address and a name like `homeassistant.<tailnet>.ts.net`. Traffic between them is encrypted (WireGuard), and only devices logged in to your account can join.

## Setup

### 1. Update Home Assistant first

Before making it reachable from anywhere, install pending updates (**Settings** shows them at the top). In December 2026 the HA website announced a critical security update (2026.12.2).

### 2. Install the Tailscale app in Home Assistant

1. **Settings → Apps → Install app** (since HA 2026.2, "Add-ons" are called "Apps").
2. Search **Tailscale** (the official one, maintained by Frenck) → **Install**.
3. Turn on **Start on boot** and **Watchdog** → **Start**.

### 3. Log Home Assistant in to Tailscale

1. Tailscale app → **Log** tab → tap the `https://login.tailscale.com/a/...` link.
2. Sign in with **GitHub** (code-steadfast). This creates the free Tailscale account.
3. On GitHub's "Authorize Tailscale" page: **Authorize**. **Don't** grant access to any organisations (work/shared accounts); it isn't needed.
4. "Login successful: homeassistant is logged in to the code-steadfast.github tailnet."

### 4. Put the iPhone in the tailnet

1. Install **Tailscale** from the App Store → log in with the same GitHub account.
2. Allow the **VPN configuration** (Face ID/passcode). Only traffic to your tailnet devices goes through it; normal browsing doesn't.
3. The app should list the iPhone and **homeassistant**, both connected.
4. Tap homeassistant → note its **MagicDNS name** and **100.x address**. The **Ping** there should show "Direct connection".

### 5. Test in Safari, Wi-Fi off

Wi-Fi off, Tailscale on, normal Safari tab (not private, which can bypass the VPN):

```
http://<homeassistant-100.x-address>
```

**No `:8123`.** See below why.

### 6. Set up the Home Assistant app

**HA app → Settings → Companion app → "Home"** (the server is listed by your home's name):

| Field | Value |
|---|---|
| Internal URL | `http://192.168.1.40` |
| External URL | `http://homeassistant.<tailnet>.ts.net` |

Connection security: **"Less secure: Do not allow this app to know when you're home"**. With "Most secure", the app refuses any `http://` address away from home and shows *"You're disconnected… there's no URL that we are allowed to use"*. The app also warns about `http`; that's expected, because the Tailscale tunnel is already encrypted.

Test: Wi-Fi off → app loads. Wi-Fi on → app still loads.

## The port 80 surprise

The HA console banner and most guides say Home Assistant runs on **port 8123**. Over Tailscale, port 8123 was **refused** and the Tailscale log showed:

```
netstack: could not connect to local backend server at 127.0.0.1:8123: connect: connection refused
```

`http://192.168.1.40` (port 80) and `http://<100.x address>` (port 80) worked. A Home Assistant OS bug report says new installations since 2026.8 serve the web UI on port 80 while the banner still advertises 8123 ([home-assistant/operating-system#4993](https://github.com/home-assistant/operating-system/issues/4993)). **If an address with `:8123` doesn't work, try it without the port.**

## Settings changed while debugging

These were changed before the port 80 discovery. They are probably not needed now, but nothing is broken with them:

- Tailscale app → **Userspace networking mode: on** (default off).
- Tailscale app → **Advertise subnet routes: `192.168.1.0/24`**, approved in the Tailscale admin console (Machines → homeassistant → Subnets). This lets tailnet devices reach every device on the home network, not only Home Assistant.

To do: test whether remote access still works with both reverted, and revert them if so (smaller attack surface).

## Later

- HTTPS via Tailscale Serve (valid certificate, no warning, allows "Most secure" in the app).
- Tailscale node keys expire after 6 months; the admin console can disable key expiry for homeassistant.
