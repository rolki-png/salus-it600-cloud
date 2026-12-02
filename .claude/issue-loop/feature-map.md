# Feature map

User-side paths through Home Assistant at http://localhost:8123. Selectors are
entity ids and HA UI roles, never generated CSS. Every section's reset is
"reload the Salus config entry" unless it says otherwise.

Live devices on the operator's account: iT600 Gateway, SQ610RFNH (Konyha),
four SQ610NH_WB_, one it600ThermHW_AC. No UG800, VS20, OS600, MS600, SP600.

## Setup and discovery
- Path: Settings > Devices & services > Salus iT600 Cloud > devices list.
- States: every listed Salus device has a device page; none is missing.
- Capture: screenshot of the integration's device list; cross-check device
  count with `GET /api/states` filtered to the integration's entities.

## Thermostat card
- Path: open `climate.<room>` more-info dialog.
- States: current temperature, target temperature, HVAC mode heat/off, preset.
- Actions: change target by +0.5 °C, change mode heat/off.
- Correct final state: the card shows the new target and the Salus app agrees
  within one push update. Broken: error toast, or the value snaps back.
- Capture: recording of the change, screenshot of the settled card, read-only
  `GET /api/states/climate.<room>` before and after.
- Reset: set the target back to the value read before the test.

## Thermostat sensors
- Path: device page of a thermostat > Sensors.
- States: temperature, heating setpoint, humidity, battery (when reported).
- Capture: screenshot of the sensors panel, `GET /api/states/sensor.<id>`.

## Push updates
- Path: change a setpoint in the Salus app, watch the HA card.
- Correct: HA updates within ~10 s without a reload. Broken: only after the
  next poll or never.
- Capture: recording spanning both screens, HA log lines from `mqtt.py`.
