# Routing

Match on the confirmed code path, not the visible symptom.

| Area | Code path | Owner |
| --- | --- | --- |
| Login, tokens, Cognito | `api.py`, `config_flow.py` | this repo |
| Device listing, groups, models | `api.py` listing parse, `devices.py` | this repo |
| Push updates, commands failing, "Failed to connect to AWS IoT MQTT" | `mqtt.py` (load the `mqtt-lifecycle-model` skill) | this repo |
| Thermostat state, setpoints, hold, range | `heating.py`, `climate.py`, `coordinator.py` | this repo |
| Sensors and binary sensors | `sensor.py`, `binary_sensor.py`, `wire.py` | this repo |
| Salus cloud outage or account-side refusal | none: not fixable here | tell the reporter to contact Salus |
| Behaviour of `rolki-png/ha-salus-it600-cloud` (the 1.6.x line) | other repository | reroute there |

No named owners: owner mentions stay off.
