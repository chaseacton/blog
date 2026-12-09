+++
authors = ["Chase Acton"]
title = "More Home Assistant automations: blinds, mailbox, and squawk 7700"
date = "2026-12-08"
description = "A follow-up on Home Assistant: weather-driven blinds, arrival routines, interactive arm prompts, ADS-B emergency alerts, and a few odd ones I added for fun."
tags = [
    "home-assistant",
    "automation",
    "smart-home",
]
slug = "home-assistant-automations-part-2"
+++

The [first Home Assistant post](/blog/home-assistant-automations/) covered the core of the setup: SimpliSafe, Protect, lighting wind-down, Dyson AQI, leaks, and OctoPrint safety. The config has grown since then. This round is the stuff that felt worth writing up because it fixed a real annoyance, did something I didn't expect to care about, or was just fun to run.

Same rule as before. The best automation is the kind you stop noticing.

---

## Weather-Driven Bedroom Blinds

Bedroom blinds go through a [Motionblinds Matter Bridge CM-55](https://www.motionblinds.com/). Home Assistant treats them like normal covers. What I actually care about is using the daily forecast to decide whether the blinds should block the sun.

If the forecast high is over 72°F, both blinds close at 9 AM and reopen at 5 PM. On cooler days, a 10 AM automation opens them instead. The small window also closes every day 30 minutes after sunset. On Friday and Saturday nights both blinds close on that same sunset offset.

```yaml
alias: Hot day close blinds (illustrative)
triggers:
  - trigger: time
    at: "09:00:00"
actions:
  - wait_template: "{{ states('weather.home') not in ['unavailable', 'unknown'] }}"
    timeout: "00:10:00"
    continue_on_timeout: false
  - action: weather.get_forecasts
    target:
      entity_id: weather.home
    data:
      type: daily
    response_variable: forecast_data
  - variables:
      today_high: "{{ forecast_data['weather.home'].forecast[0].temperature }}"
  - if:
      - condition: template
        value_template: "{{ today_high | float > 72 }}"
    then:
      - action: cover.close_cover
        target:
          entity_id:
            - cover.small_window
            - cover.large_window
```

72°F is just what works for this house and the west-facing glass. The pattern is simple: pull the daily forecast, stash the high in a variable, then branch. The 5 PM reopen is intentionally dumb so I don't have to carry state from the morning run.

---

## Arrive Home Without Thinking About It

Unlocking the front door is still the signal I trust most for "someone just got home." What happens next depends on the sun.

During the day, unlocking disarms SimpliSafe. I don't want to dig for the alarm app with groceries in my hands.

After sunset, the den light and entry relay turn on. The automation remembers which of those were already off, waits 15 minutes, and only turns off the ones it turned on. That way a late unlock doesn't kill lights someone was already using.

```yaml
alias: Front door unlock arrive home (illustrative)
triggers:
  - trigger: state
    entity_id: lock.front_door
    to: unlocked
actions:
  - if:
      - condition: sun
        after: sunrise
        before: sunset
    then:
      - action: alarm_control_panel.alarm_disarm
        target:
          entity_id: alarm_control_panel.alarm
  - if:
      - condition: sun
        after: sunset
        before: sunrise
    then:
      - variables:
          den_was_off: "{{ is_state('light.den', 'off') }}"
          relay_was_off: "{{ is_state('switch.entry_relay', 'off') }}"
      - action: light.turn_on
        target:
          entity_id: light.den
      - action: switch.turn_on
        target:
          entity_id: switch.entry_relay
      - delay:
          minutes: 15
      - if:
          - condition: template
            value_template: "{{ den_was_off }}"
        then:
          - action: light.turn_off
            target:
              entity_id: light.den
      # same pattern for the relay
```

The overnight unlock alert from the first post still fires in the late window. Same lock sensor, different job depending on the hour.

---

## Gate, Mailbox, and a Little Night Light

Two outdoor sensors pull more weight than they look like they should.

When the front gate opens, the family gets a push notification. After dark it also turns on the string lights for 15 minutes, same idea as person detection in the first post.

Mailbox vibration usually means mail showed up (or a raccoon got curious). It gets the same night-lights treatment. There's also an offline alert if the sensor stays `unavailable` for five minutes, which is handy when the battery dies or the sensor ends up somewhere it shouldn't.

```yaml
alias: Mailbox opened (illustrative)
triggers:
  - trigger: state
    entity_id: binary_sensor.vibration_mailbox
    to: "on"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: You've got mail
      message: Mailbox was opened
  - if:
      - condition: or
        conditions:
          - condition: sun
            after: sunset
          - condition: sun
            before: sunrise
    then:
      - action: light.turn_on
        target:
          entity_id: light.string_lights
      - delay:
          minutes: 15
      - action: light.turn_off
        target:
          entity_id: light.string_lights
```

Cheap sensors. Still one of the more satisfying "the house noticed" moments.

---

## Interactive Arm Prompts

The staggered evening arm times from the first post are still there. What's new is the prompt path. At 10 PM, if SimpliSafe is still disarmed, I get a time-sensitive iOS notification with an **Arm Home** button. Weekday mornings get a similar **Arm Away** prompt if we left without arming.

Tapping the button fires a `mobile_app_notification_action` event. A small companion automation does the arm and clears the notification tag so the banner doesn't stick around.

```yaml
alias: Prompt to arm at 10 PM (illustrative)
triggers:
  - trigger: time
    at: "22:00:00"
conditions:
  - condition: state
    entity_id: alarm_control_panel.alarm
    state: disarmed
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: SimpliSafe
      message: Still disarmed. Arm Home?
      data:
        tag: simplisafe-arm-prompt
        push:
          interruption-level: time-sensitive
        actions:
          - action: ARM_SIMPLISAFE_HOME
            title: Arm Home
```

```yaml
alias: Handle Arm Home notification action (illustrative)
triggers:
  - trigger: event
    event_type: mobile_app_notification_action
    event_data:
      action: ARM_SIMPLISAFE_HOME
actions:
  - action: alarm_control_panel.alarm_arm_home
    target:
      entity_id: alarm_control_panel.alarm
```

I still auto-arm later at night. Earlier in the evening I'd rather get asked, because someone might still be up. That cut down on false arms a lot.

---

## Alarm Triggered: Lights On Everywhere

If SimpliSafe goes to `triggered`, every light jumps to 100%, a couple of entry and kitchen relays flip on, and the family gets a push notification. I mentioned a similar idea next to person detection in the first post. This is the dedicated version.

```yaml
alias: Alarm all lights (illustrative)
triggers:
  - trigger: state
    entity_id: alarm_control_panel.alarm
    to: triggered
actions:
  - action: light.turn_on
    target:
      entity_id: all
    data:
      brightness_pct: 100
  - action: switch.turn_on
    target:
      entity_id:
        - switch.entry_relay
        - switch.shelly_kitchen
  - action: notify.family
    data:
      title: Alarm triggered
      message: All lights on
```

I want the house bright if something is actually wrong. Better for the cameras, and better for anyone who should be there.

---

## Furnace Off When Someone Leaves

Presence tracking is still imperfect, but "person went from `home` to `not_home`" is good enough here. When either of us leaves, if the Ecobee isn't already off, Home Assistant turns HVAC off and sends the family a push notification saying who triggered it.

```yaml
alias: Furnace off on leave (illustrative)
triggers:
  - trigger: state
    entity_id:
      - person.one
      - person.two
    from: home
    to: not_home
conditions:
  - condition: not
    conditions:
      - condition: state
        entity_id: climate.living_room
        state: "off"
actions:
  - action: climate.set_hvac_mode
    target:
      entity_id: climate.living_room
    data:
      hvac_mode: "off"
  - action: notify.family
    data:
      title: Furnace turned off
      message: "{{ trigger.to_state.name }} left home"
```

This only covers leaving. Coming home still means turning the furnace back on yourself for now. I might automate that later.

---

## Squawk 7700 (and 7500): Aircraft Emergencies

This one has nothing to do with running the house. I just live near busy airspace and like knowing what's overhead when something unusual shows up.

A REST/template sensor watches [adsb.lol](https://adsb.lol) for aircraft squawking **7700** (general emergency) or **7500** (hijack). When the count changes, the automation:

1. Filters to aircraft with positions roughly over the US and Canada
2. Skips hexes it has already notified on (stored in an `input_text`)
3. Waits 45 seconds and force-refreshes the sensor so a one-tick blip doesn't wake the phone
4. If they're still there, sends the family a push notification with flight, type, alt, speed, vertical rate, and links to [ADS-B Exchange](https://globe.adsbexchange.com)

```yaml
alias: Squawk 7700 alert (pattern)
triggers:
  - trigger: state
    entity_id: sensor.squawk_7700_count
conditions:
  - condition: template
    value_template: "{{ trigger.to_state.state | int(0) > 0 }}"
actions:
  # build first_hexes from attr 'ac', skip seen hexes, US/Canada lat/lon box
  - delay:
      seconds: 45
  - action: homeassistant.update_entity
    target:
      entity_id: sensor.squawk_7700_count
  # rebuild list; if still present, notify.family with track links
  # then append hexes to input_text.squawk_7700_seen
```

A separate automation clears the seen list every few hours so a long-lived emergency can alert again if it shows back up. 7500 uses the same basic flow with a louder title and no dedupe list. Those are rare enough that I want every hit.

It's a weird hobby automation. I'm still weirdly proud of it.

---

## The Odd Ones

Not everything in the config is safety or comfort. A few exist because it's more fun when the phone pings for the right nonsense.

**Zach Bryan store restocks.** Binary sensors watch a couple of merch URLs. When one flips from out of stock to in stock, the family gets a time-sensitive push notification with a Safari action. Those drops disappear fast if you're still refreshing the page by hand.

**Ryan Hall Y'all goes live.** When the YouTube live sensor flips on, the family gets a push notification with a link to the stream. Weather YouTube as a normal notification channel.

**Leo used the litter box.** When the visit counter goes up, we get a notify with today's visit number and current weight. Mostly for the bit. Occasionally useful if the pattern changes.

**Safe climate.** Humidity outside 30-55% for half an hour, or temperature over 90°F for half an hour, sends a phone alert. The safe gets unhappy in swamp air.

```yaml
alias: Safe humidity high (illustrative)
triggers:
  - trigger: numeric_state
    entity_id: sensor.safe_humidity
    above: 55
    for: "00:30:00"
actions:
  - action: notify.mobile_app_your_phone
    data:
      title: "Safe: high humidity"
      message: "{{ trigger.to_state.state }}%"
```

---

## What Stuck From This Round

Interactive notification actions fixed the "still up at 10 PM" arm problem better than another blind schedule ever would.

For the blinds, today's forecast high matters more than a fixed seasonal calendar.

Night arrival lighting only undoes what it turned on. Small detail. Fewer arguments.

The 45-second recheck on squawk alerts is what keeps that hobby from turning into notification spam.

Stock alerts and litter-box telemetry aren't why I installed Home Assistant. They're part of why the setup still feels like mine though.

---

For the core security, lighting, AQI, and printer stack, start with [My home automation setup with Home Assistant](/blog/home-assistant-automations/). For the rack that hosts the Pi running all of this, see [My home networking rack](/blog/home-networking-setup/).
