# esphome_pylontech_ng

[![CI](https://github.com/ThatOneNeji/esphome_pylontech_ng/actions/workflows/ci.yml/badge.svg)](https://github.com/ThatOneNeji/esphome_pylontech_ng/actions/workflows/ci.yml)

A working copy of the ESPHome [`pylontech`](https://esphome.io/components/pylontech/) component, used for fixes and
changes.

## Installation

Add this repository as a [git external component](https://esphome.io/components/external_components#git):

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/ThatOneNeji/esphome_pylontech_ng
      ref: main
    components: [pylontech]
```

Minimum ESPHome version: `2026.11.1`.

See [`example.yaml`](example.yaml) / [`example.esp-idf.yaml`](example.esp-idf.yaml) for complete configs, and the
[ESPHome documentation](https://esphome.io/components/pylontech/) for the configuration reference.

## Upstream baseline

Copied from [`esphome/esphome`](https://github.com/esphome/esphome), `dev` branch, at commit `9d4e2a7641`
(`2026.11.1-906-g9d4e2a7641`), except `components/pylontech/sensor/__init__.py`, which is the `2026.11.1` version
so the component works on released ESPHome (the dev version uses sensor presets that aren't in a release yet).

| Here                          | Upstream                         |
|-------------------------------|----------------------------------|
| `components/pylontech/`       | `esphome/components/pylontech/`  |
| `tests/components/pylontech/` | `tests/components/pylontech/`    |

The tests are kept for reference and for upstreaming changes. They depend on the ESPHome repo's test harness
(`test_build_components`, gtest), so they run only inside an ESPHome checkout.

## Development

[pre-commit](https://pre-commit.com/) is used for linting/formatting, with the same tools and settings as
[ESPHome](https://github.com/esphome/esphome) itself (`ruff`, `flake8`, `clang-format`, `yamllint`, `pyupgrade`), so
code here stays formatted like upstream:

```sh
pip install pre-commit
pre-commit install       # optional: run automatically on every commit
pre-commit run --all-files
```

CI (`.github/workflows/ci.yml`) runs the same pre-commit checks, plus `esphome config`/`esphome compile` against the
example configs (via the local-source fixtures in `.github/ci/`) on every push to `main` and every pull request.

## License

The C++ files (`.cpp`, `.h`) come from ESPHome and are licensed under GPLv3, like ESPHome's C++ code. Everything else
is MIT, see [LICENSE](LICENSE).
