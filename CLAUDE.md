# CLAUDE.md

ESPHome external component: a working copy of ESPHome's `pylontech` component (Pylontech battery BMS over the console
UART), for fixing problems the user has hit and possibly upstreaming the fixes. Source of truth for upstream is the
local ESPHome clone at `/home/neji/repos/_other/esphome` (`esphome/components/pylontech`,
`tests/components/pylontech`). Repo conventions (tooling, CI, example/fixture layout, workflow) follow the user's
earlier component, `/home/neji/repos/_mine/esphome_qwiic_keypad`.

## Baseline

- Imported from ESPHome `dev` at `9d4e2a7641` (`2026.11.1-906`) in commit `3608a39`. Diff against that commit to see
  our changes.
- Lint/format settings match upstream ESPHome (clang-format v23.1.3, ruff isort config in `pyproject.toml`), so the
  hooks don't reformat upstream code. Keep it that way: diffs should only contain real changes.
- `tests/` is upstream's, kept for reference. It only runs inside an ESPHome checkout.

## Dev vs release

The only pylontech change between the `2026.11.1` release and the baseline is `sensor/__init__.py` (ESPHome #22068),
which uses `sensor_schema(kind=sensor.VOLTAGE, ...)` presets that don't exist in 2026.11.1. With the dev file,
`esphome config` fails on 2026.11.1 (`module 'esphome.components.sensor' has no attribute 'VOLTAGE'`). With the
2026.11.1 version of that file, both CI fixtures validate on 2026.11.1 (checked 2026-11-28).

**Decision (2026-11-28):** use the 2026.11.1 `sensor/__init__.py` so the component runs on released ESPHome. The
rest of the component stays at the dev baseline. Re-adopt the presets once a release that has them becomes the
minimum version.

## Workflow

- Work happens on `develop`, and reaches `main` through a pull request.
- The user builds and flashes from their own ESPHome instance, so hardware test configs pull the component from
  GitHub (`ref: develop`): changes must be pushed before they can be tested on hardware.
- `tmp/` is local notes only (gitignored).
