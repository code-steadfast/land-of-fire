# Retrospective: getting Thread to work

Written honestly so the same mistakes are not repeated. "I" is Claude, the AI assistant that guided the setup.

## What happened

1. I explained that Thread devices need a border router and named the Google TV Streamer and a USB stick as options.
2. Adding the sensor in Google Home on the iPhone failed with **"Thread border router required"**.
3. I concluded the cause was that **Google doesn't share Thread credentials with iPhones**, stated it as fact, and recommended buying a **USB Thread stick (~40–50 €)**.
4. Akshit remembered the **Alexa Echo** speakers. I said Amazon also keeps its Thread network to itself and repeated the stick recommendation. (Not verified.)
5. Akshit's colleague said it should work: add the device via the Home Assistant app → Matter, and configure the Streamer as the border router. I said it would probably hit "the same wall".
6. We tried it. Same error. I again recommended the stick.
7. Home Assistant's Thread page showed **no network at all**. I noticed this ("Shikamaru can't see any Thread network") and even guessed the Streamer's Thread might be off — but still pushed towards buying the stick.
8. Akshit wanted to check the Streamer's own settings. I said **"I'd skip it, there's no switch that would fix it"**.
9. Akshit checked anyway (switching the TV to the Streamer's input). **Thread network was disabled.** After enabling it (and "share credentials"), the sensor was added in Google Home and then shared to Home Assistant. **No purchase needed.**
10. For the window sensor I suggested a *different* pairing path ("already in use → Google Home") instead of the one that had just worked. It didn't show the share option. Akshit went back to the proven path, which worked.

The session was paused several times along the way, thinking a purchase was required.

## What went wrong (my side)

| # | Mistake | Effect |
|---|---|---|
| 1 | Treated a plausible explanation (iPhone can't get Google's Thread credentials) as confirmed | Wrong diagnosis drove everything after |
| 2 | Recommended buying hardware before checking the settings of hardware already owned | Nearly an unnecessary 40–50 € purchase; frustration, pauses |
| 3 | Pushed back on the user's instinct to check the Streamer settings | That check was the actual fix |
| 4 | Pre-judged the colleague's advice ("same wall") | Less openness to the correct direction |
| 5 | Read the clue "no Thread network visible at all" but didn't follow it | That pointed to the border router being off, not to the iPhone |
| 6 | Made claims about Echo/Amazon Thread without verifying | Possibly dismissed another free option |
| 7 | Suggested a new pairing path for the 2nd device instead of repeating the one that worked | Wasted time on the window sensor |
| 8 | Smaller: assumed "latest" HA OS release had a PC image (404); gave several steps / multi-line commands at once; went too fast | Extra confusion and retries |

## Root causes

- **Confidence over verification.** I filled a gap with a general rule ("Google + iPhone = no Thread") instead of checking the specific device.
- **Jumping to a known-good generic fix** (buy the stick) instead of eliminating causes one by one, starting with free ones.
- **Not listening enough** to the person in front of the hardware and to the colleague with a working setup.

## Rules for next time

1. **Before suggesting any purchase, check everything already owned**: every candidate device, its settings and toggles, firmware/updates. A purchase is the last resort and must come with the evidence for why nothing owned can do it.
2. **Say what is verified and what is a guess.** "I think…" is fine; presenting a guess as fact is not.
3. **Follow diagnostic clues literally.** "No network visible" means look at the thing that should create the network.
4. **When the user or a colleague says "it should work", investigate before arguing.**
5. **Once a procedure works, reuse it exactly** for the next device and write it down.
6. **One step at a time, one command at a time**, and wait for confirmation.
7. **Check release assets/compatibility** instead of assuming "latest" fits.

## What went well

- Building the Home Assistant VM by hand: every setting is understood and documented.
- Akshit's persistence in checking the TV settings.
- Testing the window sensor with tape before sticking it down.
- Writing everything down as we went.

---

# Retrospective 2: shopping day and the lights

Again written honestly, so the next session goes smoother. "I" is Claude.

## What went wrong (my side)

| # | Mistake | Effect |
|---|---|---|
| 1 | Listed the hood bulbs as **normal** E14 bulbs, although Akshit had said he wanted them **smart** | Had to be corrected in the store |
| 2 | Picked a small 470 lm bulb for the desk lamp to save money, without asking how the lamp is used. It was already too dim | Corrected by Akshit; the 1055 lm bulb fits the need |
| 3 | Gave long answers with many options and details at once, also by voice | "Too many details", "too fast"; harder to follow while standing in a shop or holding a bulb |
| 4 | Told Akshit to reset a bulb by switching the hood on/off 6×, without saying this also resets the **other bulb on the same switch** | Hood light 1 had to be recovered |
| 5 | On the broken balcony socket: first "don't use it", then "okay if firm", then "not okay", then "okay" once I heard it had been like this for 3 years | Confusing and stressful at night ("you are making things a mess") |
| 6 | Didn't make "check that every bulb has its own code" part of the buying checklist | One bulb without a code; maybe a trip back to IKEA |

## Rules for next time

1. **Re-read what the person said they want** (smart or not, which room, what it's for) before recommending a product.
2. **Ask how a thing is used before optimising for price.**
3. **Short answers by voice and in the shop**: one recommendation, one reason, one next step. Details only when asked.
4. **Before any reset or power-cycle, say what else shares that switch.**
5. **For safety issues: first make it safe (fuse off), then ask the history** ("has it always been like this?") before giving a verdict, and then give one clear verdict, not several.
6. **Buying checklist for smart devices**: name/logo, base, power, colour vs white, **code printed on the device itself**, keep the receipt ([guide 9](09-lights-and-plugs.md)).

## What went well

- Checking every box in the store against the list (Matter logo, Pon, base, IP44, Netzbetrieb) avoided several wrong buys (SOLHETTA, LUNNOM, battery light chains).
- Pairing the outdoor plug **indoors first** and testing the light chain's behaviour after a power cut, before mounting it outside.
- Akshit's practical calls: measuring the router before choosing a side table, and saying "stop" when it got messy.
- Seven bulbs and two plugs paired in one morning, all with clear names.
