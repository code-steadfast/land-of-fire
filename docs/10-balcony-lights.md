# 10. Balcony lights on an outdoor smart plug (IKEA TOFSMYGGA)

## What's used

| Part | Details |
|---|---|
| Smart plug | IKEA **TOFSMYGGA**, outdoor (IP44), Matter over Thread, measures energy (kWh) |
| Light chain | toom **Mini-Lichterkette**, 160 LEDs, warm white, 11.1 m + 3 m lead, IP44, mains powered (*Netzbetrieb*), 3.6 W |
| Socket | Existing outdoor socket on the balcony, on the same fuse as the bathroom |
| Name | **Balcony lights** (Google Home and Home Assistant), area Balcony |

## Choosing the light chain

- **Mains powered (plug), not battery or solar.** A smart plug can only switch something that has a plug.
- **IP44 or higher** for outdoors, including the power adapter.
- **Steady light when power comes on.** Many chains have timers, dusk sensors and flashing modes. The smart plug just switches power, so the chain must come back on by itself in steady light. Avoid chains with many light effects.
- **Length**: our railing is 2.7 m, so ~11 m wrapped around the top rail fits well. A 1.2 m light curtain would cover less than half.

Our chain's control box has 4 modes: `1 Sensor + Timer`, `2 Timer`, `3 Sensor`, `4 AUS`. **Don't use the timer modes**: the built-in 6-hour timer would fight with Home Assistant. Ours came on steady out of the box.

## Set up and test (indoors first)

1. Plug the TOFSMYGGA into an **indoor** socket near the Google TV Streamer and pair it ([guide 9](09-lights-and-plugs.md), "Add a bulb", same steps; scan the code on the plug).
2. It shows two entries; rename the **on/off switch** to **Balcony lights**.
3. Plug the light chain into it. Switch on from the app: steady light?
4. **Switch off and on again from the app.** The lights may blink once or twice while starting, then must stay **steady**. If they come back flashing or wait for a button press, the chain isn't suitable for a smart plug.

## Mount outside

1. Plug the TOFSMYGGA into the balcony socket, the light chain into the TOFSMYGGA, and close its flip cover as far as it goes.
2. **Drip loop**: let the cable hang down a little below the socket before it goes up to the railing, so rain drips off the cable instead of running into the socket.
3. Hang the chain's control box **off the floor**, button facing down or sideways, so water doesn't sit on it.
4. If it goes offline outside, it's too far from the border router or other Thread devices.

## The balcony socket: a warning

While unplugging, the socket's **front cover came off** and exposed the live contacts. What we learned:

- **Don't touch the inside.** Switch off the fuse first. Our fuse box label says fuse 7 = *Bel + Steckd. Bad + Balkon* (lights and sockets for bathroom and balcony), so the bathroom goes dark too.
- With the fuse off, the cover could be pushed back on and now sits firmly. Two small internal parts (the lid latch and a spring insert) were broken and are kept in a bag for the landlord's electrician.
- There has always been a small gap at the top edge of the cover; the socket has been used like this for about three years.
- Use it with the drip loop, and **if the fuse ever trips, unplug and get the cover replaced** (cheap part, quick job for an electrician).

## Ideas for automations

- On at sunset, off at 23:00.
- Off when nobody is home.
- Show energy use from the plug's kWh meter.
