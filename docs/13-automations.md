# 13. First automations

Until now every light was switched by hand in the app. These automations make the home react by itself, and send notifications to the phone.

| Automation | What it does |
|---|---|
| Balcony lights on at sunset | Balcony lights on at sunset (follows the seasons) |
| Balcony lights off at midnight | Off at 00:00 |
| Kitchen Light On / Off | Motion after sunset → light on; no motion for 30 s → off |
| Window close reminder | Notification when a window has been open long enough for the season, or when the room's humidity is back below 50 % |
| Humidity open window reminder | Notification when a room is above 60 % humidity (07:00–23:00, only when home), re-checked every hour |
| Rain warning windows open | Notification when it starts raining, or rain is forecast within 2 hours, while a window or the balcony door is open |
| Heating reminder | Notification when a room is too cold or too warm (October–April, 07:00–23:00, only when home) |

## Before you start

- **Update first.** Settings showed updates for Home Assistant Core, Matter devices and apps (Matter Server, Tailscale). Turn on **"Create manual backup before update"**, then update. Do the apps first; lights may stop responding for a minute while Matter Server restarts.
- **Notifications** go to the Home Assistant companion app. Its notify action is called `notify.mobile_app_<your_phone>`. Find yours under **Settings → Tools → Actions**, search `notify.mobile` (in this version "Developer tools" is called **Tools**). Replace `<your_phone>` in the YAML below with it.
- **Pasting YAML**: Automations → Create automation → Create new automation → **⋮ → Edit in YAML** → delete everything → paste → Save. After saving, the visual editor shows each sensor by name. **"Unknown entity" means an entity ID is wrong**: look it up ([guide 12](12-sensors.md)) and fix it.

## Am I home? (presence without GPS)

Humidity and heating reminders are useless while at work, so those two only run **when I'm home**. Window close and rain warnings run everywhere.

GPS presence from the companion app needs the phone to reach Home Assistant when leaving, which away from home only works with Tailscale permanently on. Instead, Home Assistant checks whether the **iPhone is on the home Wi-Fi**:

1. iPhone: **Settings → Wi-Fi → ⓘ** on the home network → **Private Wi-Fi Address: Fixed** (not Rotating). Note the IP address.
2. Home Assistant: **Add integration → Ping (ICMP)** → host = the iPhone's IP.
3. Rename the new entity's ID to `binary_sensor.iphone_at_home` (gear icon).
4. Condition in the automations: "**not** off for 15 minutes". The 15 minutes cover a sleeping iPhone briefly dropping off the Wi-Fi.

To do: an **IP reservation** for the iPhone in the router, otherwise a new IP one day would make Home Assistant think I'm always away.

## 1. Balcony lights (built in the visual editor)

- **On**: trigger **Sun → Sunset** (no offset) → action **Switch: Turn on** → target area **Balcony**.
- **Off**: trigger **Time → 00:00** → action **Switch: Turn off** → area **Balcony**.

"Balcony (1)" in the action means the one device in that area.

## 2. Kitchen motion light

The two automations from the first test (occupancy detected → on; occupancy cleared for 30 s → off) got one extra **condition** on the "on" automation:

- **Add condition → Sun → "Sun is set"** (true from sunset to sunrise).

Why not "It is night": that means *fully dark* (astronomical night). Around June in Frankfurt it never gets fully dark, so the light would never come on. "Sun is set" already follows the seasons (sunset ≈ 21:30 in summer).

The orange ✕ on a condition in the editor only means "not true right now" (e.g. at noon). Remember to **Enable** automations that were disabled during testing. The "off" automation needs no condition.

## 3. Window close reminder

How long to air a room (*Stoßlüften*, window fully open) depends on the season. German guidance: about **5 min in December–February**, 10 min in March and November, up to 20–30 min in summer. In the heating season longer airing mostly cools the walls and wastes heat.

So the time limit comes from the month. On top, if humidity drops below 50 % earlier, it says the room is aired.

```yaml
alias: Window close reminder
description: Reminds me to close windows based on season and humidity
mode: queued
triggers:
  - trigger: state
    entity_id:
      - binary_sensor.living_room_living_room_window
      - binary_sensor.living_room_balcony_door
      - binary_sensor.bedroom_bedroom_window_1
      - binary_sensor.bedroom_bedroom_window_2
    to: "on"
    for:
      minutes: "{{ {1:5,2:5,3:10,4:15,5:20,6:30,7:30,8:30,9:20,10:15,11:10,12:5}[now().month] }}"
    id: time
  - trigger: numeric_state
    entity_id: sensor.living_room_living_room_humidity
    below: 50
    id: living_room
  - trigger: numeric_state
    entity_id: sensor.bedroom_bedroom_temperature_humidity_humidity
    below: 50
    id: bedroom
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: time
        sequence:
          - action: notify.mobile_app_<your_phone>
            data:
              title: "Close the window"
              message: "{{ trigger.to_state.name }} has been open long enough. Time to close it."
      - conditions:
          - condition: trigger
            id: living_room
          - condition: template
            value_template: >
              {{ is_state('binary_sensor.living_room_living_room_window','on')
                 or is_state('binary_sensor.living_room_balcony_door','on') }}
        sequence:
          - action: notify.mobile_app_<your_phone>
            data:
              title: "Living room aired"
              message: "Humidity is down to {{ states('sensor.living_room_living_room_humidity') }}%. You can close the window/door."
      - conditions:
          - condition: trigger
            id: bedroom
          - condition: template
            value_template: >
              {{ is_state('binary_sensor.bedroom_bedroom_window_1','on')
                 or is_state('binary_sensor.bedroom_bedroom_window_2','on') }}
        sequence:
          - action: notify.mobile_app_<your_phone>
            data:
              title: "Bedroom aired"
              message: "Humidity is down to {{ states('sensor.bedroom_bedroom_temperature_humidity_humidity') }}%. You can close the windows."
```

Test: open a window, wait 5 minutes (in winter) → notification. In our first real test humidity dropped from about 65 % to 55 % in those 5 minutes.

## 4. Humidity open window reminder

Healthy indoor humidity is about **40–60 %**; above 60 % mould becomes a risk. Indoor laundry drying and many plants push it up.

**Open above 60 %, close below 50 %.** The gap matters: with one threshold (50/50) the humidity hovers around it and the phone buzzes "open… close… open…" all day.

A `numeric_state` trigger only fires when the value **crosses** the threshold. A room that is already above 60 % never "crosses", so there's also an **hourly re-check**. `if` blocks are used instead of `choose` so the re-check can notify for several rooms at once (`choose` runs only the first match).

```yaml
alias: Humidity open window reminder
description: Tells me to air a room when humidity is above 60% (only when I'm home)
mode: queued
triggers:
  - trigger: numeric_state
    entity_id: sensor.living_room_living_room_humidity
    above: 60
    for:
      minutes: 10
    id: living_room
  - trigger: numeric_state
    entity_id: sensor.bedroom_bedroom_temperature_humidity_humidity
    above: 60
    for:
      minutes: 10
    id: bedroom
  - trigger: numeric_state
    entity_id: sensor.bathroom_bathroom_temperature_humidity_humidity
    above: 60
    for:
      minutes: 10
    id: bathroom
  - trigger: time_pattern
    minutes: 0
    id: recheck
conditions:
  - condition: time
    after: "07:00:00"
    before: "23:00:00"
  - condition: not
    conditions:
      - condition: state
        entity_id: binary_sensor.iphone_at_home
        state: "off"
        for:
          minutes: 15
actions:
  - if:
      - condition: or
        conditions:
          - condition: trigger
            id: living_room
          - condition: trigger
            id: recheck
      - condition: numeric_state
        entity_id: sensor.living_room_living_room_humidity
        above: 60
      - condition: state
        entity_id: binary_sensor.living_room_living_room_window
        state: "off"
      - condition: state
        entity_id: binary_sensor.living_room_balcony_door
        state: "off"
    then:
      - action: notify.mobile_app_<your_phone>
        data:
          title: "Air the living room"
          message: "Humidity is {{ states('sensor.living_room_living_room_humidity') }}%. Open the window or balcony door."
  - if:
      - condition: or
        conditions:
          - condition: trigger
            id: bedroom
          - condition: trigger
            id: recheck
      - condition: numeric_state
        entity_id: sensor.bedroom_bedroom_temperature_humidity_humidity
        above: 60
      - condition: state
        entity_id: binary_sensor.bedroom_bedroom_window_1
        state: "off"
      - condition: state
        entity_id: binary_sensor.bedroom_bedroom_window_2
        state: "off"
    then:
      - action: notify.mobile_app_<your_phone>
        data:
          title: "Air the bedroom"
          message: "Humidity is {{ states('sensor.bedroom_bedroom_temperature_humidity_humidity') }}%. Open a window."
  - if:
      - condition: or
        conditions:
          - condition: trigger
            id: bathroom
          - condition: trigger
            id: recheck
      - condition: numeric_state
        entity_id: sensor.bathroom_bathroom_temperature_humidity_humidity
        above: 60
    then:
      - action: notify.mobile_app_<your_phone>
        data:
          title: "Air the bathroom"
          message: "Humidity is {{ states('sensor.bathroom_bathroom_temperature_humidity_humidity') }}%. Open the door or window."
```

The bathroom has no window sensor, so it always reminds when above 60 % (e.g. after a shower).

## 5. Rain warning windows open

Uses the built-in weather forecast (Met.no, entity `weather.home`). Works from anywhere, e.g. while at work.

```yaml
alias: Rain warning windows open
description: Warns me if rain is coming while windows or doors are open
mode: single
triggers:
  - trigger: state
    entity_id: weather.home
    to:
      - rainy
      - pouring
      - lightning-rainy
      - snowy
      - snowy-rainy
      - hail
    id: raining_now
  - trigger: time_pattern
    minutes: /30
    id: forecast
conditions:
  - condition: template
    value_template: >
      {{ is_state('binary_sensor.living_room_living_room_window','on')
         or is_state('binary_sensor.living_room_balcony_door','on')
         or is_state('binary_sensor.bedroom_bedroom_window_1','on')
         or is_state('binary_sensor.bedroom_bedroom_window_2','on') }}
actions:
  - variables:
      open_list: >
        {{ expand(['binary_sensor.living_room_living_room_window',
                   'binary_sensor.living_room_balcony_door',
                   'binary_sensor.bedroom_bedroom_window_1',
                   'binary_sensor.bedroom_bedroom_window_2'])
           | selectattr('state','eq','on') | map(attribute='name') | join(', ') }}
  - choose:
      - conditions:
          - condition: trigger
            id: raining_now
        sequence:
          - action: notify.mobile_app_<your_phone>
            data:
              title: "It's raining!"
              message: "Still open: {{ open_list }}. Close them."
      - conditions:
          - condition: trigger
            id: forecast
        sequence:
          - action: weather.get_forecasts
            target:
              entity_id: weather.home
            data:
              type: hourly
            response_variable: fc
          - variables:
              rain_soon: >
                {% set f = fc['weather.home'].forecast[:2] %}
                {{ f | map(attribute='precipitation', default=0) | map('float', 0)
                   | select('gt', 0.2) | list | count > 0 }}
          - condition: template
            value_template: "{{ rain_soon }}"
          - action: notify.mobile_app_<your_phone>
            data:
              title: "Rain expected soon"
              message: "Rain forecast within 2 hours. Still open: {{ open_list }}."
```

**Humidity high and raining at the same time?** Both messages can come, and that's fine. Cold winter air holds little moisture even when it rains, so 5 minutes of airing still lowers indoor humidity. The rain warning is about windows left open for a long time.

## 6. Heating reminder

The radiators have normal manual thermostat knobs, so Home Assistant can only **remind**. Comfort ranges: living room 20–22 °C, bedroom 17–19 °C, bathroom 21–23 °C. Only October–April, 07:00–23:00, after 15 minutes out of range, and not while that room is being aired.

```yaml
alias: Heating reminder
description: Tells me to turn heating up or down per room (only when I'm home)
mode: queued
triggers:
  - trigger: numeric_state
    entity_id: sensor.living_room_living_room_temperature
    below: 20
    for: { minutes: 15 }
    id: living_cold
  - trigger: numeric_state
    entity_id: sensor.living_room_living_room_temperature
    above: 22
    for: { minutes: 15 }
    id: living_warm
  - trigger: numeric_state
    entity_id: sensor.bedroom_bedroom_temperature_humidity_temperature
    below: 17
    for: { minutes: 15 }
    id: bedroom_cold
  - trigger: numeric_state
    entity_id: sensor.bedroom_bedroom_temperature_humidity_temperature
    above: 19
    for: { minutes: 15 }
    id: bedroom_warm
  - trigger: numeric_state
    entity_id: sensor.bathroom_bathroom_temperature_humidity_temperature
    below: 21
    for: { minutes: 15 }
    id: bathroom_cold
  - trigger: numeric_state
    entity_id: sensor.bathroom_bathroom_temperature_humidity_temperature
    above: 23
    for: { minutes: 15 }
    id: bathroom_warm
conditions:
  - condition: time
    after: "07:00:00"
    before: "23:00:00"
  - condition: template
    value_template: "{{ now().month in [10,11,12,1,2,3,4] }}"
  - condition: not
    conditions:
      - condition: state
        entity_id: binary_sensor.iphone_at_home
        state: "off"
        for:
          minutes: 15
actions:
  - variables:
      room: "{{ trigger.id.split('_')[0] }}"
      cold: "{{ trigger.id.endswith('cold') }}"
      airing: >
        {% if room == 'living' %}
          {{ is_state('binary_sensor.living_room_living_room_window','on')
             or is_state('binary_sensor.living_room_balcony_door','on') }}
        {% elif room == 'bedroom' %}
          {{ is_state('binary_sensor.bedroom_bedroom_window_1','on')
             or is_state('binary_sensor.bedroom_bedroom_window_2','on') }}
        {% else %}false{% endif %}
      names:
        living: Living room
        bedroom: Bedroom
        bathroom: Bathroom
  - condition: template
    value_template: "{{ not airing }}"
  - action: notify.mobile_app_<your_phone>
    data:
      title: "{{ names[room] }}: turn heating {{ 'up' if cold else 'down' }}"
      message: >
        It's {{ trigger.to_state.state }} °C.
        {{ 'Turn the radiator up a bit.' if cold else 'Turn the radiator down to save energy.' }}
```

### Later: smart radiator thermostats

A smart thermostat replaces the knob (screws on, no plumber, old knob kept for moving out, so fine for a rented flat). Then Home Assistant could turn the heat down when a window opens, run schedules, and replace these reminders with real control. IKEA's **LILJEBAGGE** (Matter over Thread, about €15) is expected in German stores in **January 2027**. Early buyers reported a firmware bug where the radiator didn't shut off, so wait for an update. Alternative: Eve Thermo (~€60–80).
