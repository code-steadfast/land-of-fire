# 12. More sensors: temperature, windows, balcony door and motion

All IKEA, all Matter over Thread, added exactly like in [guide 7](07-thread-and-temperature-sensor.md) and [guide 8](08-window-sensor.md): Google Home first, then share to Home Assistant with a pairing code.

## What's installed

| Device | IKEA model | Name | Area |
|---|---|---|---|
| Temperature & humidity | TIMMERFLOTTE | Living Room Temperature & Humidity | Living Room ([guide 7](07-thread-and-temperature-sensor.md)) |
| Temperature & humidity | TIMMERFLOTTE | Bedroom Temperature & Humidity | Bedroom |
| Temperature & humidity | TIMMERFLOTTE | Bathroom Temperature & Humidity | Bathroom |
| Window sensor | MYGGBETT | Living Room Window | Living Room ([guide 8](08-window-sensor.md)) |
| Window sensor | MYGGBETT | Bedroom Window 1 | Bedroom |
| Window sensor | MYGGBETT | Bedroom Window 2 | Bedroom |
| Door sensor | MYGGBETT | Balcony Door | Living Room |
| Motion sensor | MYGGSPRAY | Kitchen Motion | Kitchen |
| Motion sensor | MYGGSPRAY | Entrance Motion | Entrance |

Batteries: rechargeable AAA (the sensors only need a few; buy one charger pack).

## Entity IDs

Automations need the technical name (entity ID), not the display name. Home Assistant builds it from **area + device name**, but not always the same way, so **look each one up** instead of guessing: Devices → the device → tap the sensor → gear.

| What | Entity ID |
|---|---|
| Living room window | `binary_sensor.living_room_living_room_window` |
| Balcony door | `binary_sensor.living_room_balcony_door` |
| Bedroom windows | `binary_sensor.bedroom_bedroom_window_1`, `..._2` |
| Living room humidity / temperature | `sensor.living_room_living_room_humidity`, `sensor.living_room_living_room_temperature` |
| Bedroom humidity / temperature | `sensor.bedroom_bedroom_temperature_humidity_humidity`, `..._temperature` |
| Bathroom humidity / temperature | `sensor.bathroom_bathroom_temperature_humidity_humidity`, `..._temperature` |
| Weather (built in, Met.no) | `weather.home` |

Note the living room sensor's IDs are shorter than the others: it was added first, with a different name.

## Placement

### Temperature & humidity

- On a wall or shelf at **chest height (1–1.5 m)**.
- **At least 1 m from the radiator**, never on it. On the radiator it measures the radiator (40–50 °C), and heat is bad for the battery.
- Out of direct sunlight.

### Tilt-and-turn balcony door

The door opens two ways: it **tilts** at the top and **swings** on the handle side. Put the pair at the **top corner on the handle side**, so both movements pull the magnet away:

- **Magnet** on the moving door, top edge, at the handle side.
- **Sensor** on the fixed frame directly above it, small gap.

Test both: tilt → Open, close → Closed, swing open → Open.

### Motion sensors

- **Stand it up, facing the walking path.** Lying flat, it only noticed a hand waved right above it.
- **Kitchen**: on the tiles in the back corner, facing the kitchen door, so it sees you as you walk in and while you cook. It sits next to the air fryer: if the light turns on by itself while the air fryer runs (hot air can fool it), move it higher or further away.
- **Entrance**: on the shoe cabinet in the corridor, facing the front door.
- **Not in the living room or bedroom**: when you sit or lie still, it thinks nobody is there and switches the light off.

## Batteries

- A sensor with an almost empty battery (1 %) may still show up but stops reporting. Replace it before testing anything.
