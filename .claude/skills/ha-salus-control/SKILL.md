---
name: ha-salus-control
description: Control adapter for the trusted issue loop. Drives the operator's Home Assistant at localhost:8123 with a chosen build of this integration installed, so a Salus bug can be reproduced and a fix proven through the real UI. Use when the issue loop reaches stage 2.
---

# HA Salus control adapter

Status: **unverified**. Do not use for a repro until the setup-checklist check
(bring up, marker, one feature, screenshot, clip, cleanup) has passed once and
`repro_enabled` is true in `.claude/issue-loop/configuration.yaml`.

## Preconditions (fail closed if any is missing)

- `HA_TOKEN`: a long-lived access token, read from
  `~/.config/salus-issue-loop/ha_token` (mode 600, outside every repo). Never
  print it, never pass it to a subagent.
- The `homeassistant` Docker container is up and `GET /api/` answers 200.
- The operator has approved, in this chat, swapping the installed integration.
  The live HA heats a real house; a build of this repo replaces
  `rolki-png/ha-salus-it600-cloud` 1.6.x, which may not share unique ids.

## Prove the right app

- `GET http://localhost:8123/api/config` returns 200 and `components` contains
  `salus_it600_cloud`.
- `/config/custom_components/salus_it600_cloud/manifest.json` inside the
  container has the `version` and `documentation` of the build under test.
- Screenshots include the HA sidebar and the integration page header.

## Install a build

1. Back up: `cp -a ~/projects/home-assistant/config/custom_components/salus_it600_cloud
   "$ARTIFACTS/backup-$(date +%s)"`. Record the path.
2. Replace the directory with `custom_components/salus_it600_cloud` from the
   worktree under test (baseline or patched revision).
3. `docker restart homeassistant`, then wait until `/api/` answers and the
   config entry state is `loaded` (`GET /api/config/config_entries/entry`).

## Drive the UI

Use the T3 `preview_*` browser tools on http://localhost:8123. Navigate by
role and accessible name (sidebar "Settings", "Devices & services", the
"Salus iT600 Cloud" card, a device name, the more-info dialog). Record with
`preview_recording_start/stop` around the full path.

## Inspect without mutating

- `GET /api/states/<entity_id>` with `Authorization: Bearer $HA_TOKEN`.
- `docker logs --since 10m homeassistant 2>&1 | grep salus_it600_cloud`.

## Cleanup (always)

Restore the backup from step 1, `docker restart homeassistant`, confirm the
config entry is `loaded` again and the original manifest version is back.
Put any setpoint the run changed back to the value read before it.
