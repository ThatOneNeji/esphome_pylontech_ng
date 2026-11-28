# esphome_pylontech_ng

A working copy of the ESPHome [`pylontech`](https://esphome.io/components/pylontech/) component, used for fixes and changes.

## Upstream baseline

Copied from `esphome/esphome`, `dev` branch, at commit `9d4e2a7641` (`2026.11.1-906-g9d4e2a7641`).

| Here | Upstream |
| --- | --- |
| `components/pylontech/` | `esphome/components/pylontech/` |
| `tests/components/pylontech/` | `tests/components/pylontech/` |

The tests are kept for reference and for upstreaming changes. They depend on the ESPHome repo's test harness (`test_build_components`, gtest), so they run only inside an ESPHome checkout.

## Using it

```yaml
external_components:
  - source: github://ThatOneNeji/esphome_pylontech_ng@main
    components: [pylontech]
```

For local development, `example.yaml` loads the component from `components/`:

```sh
esphome compile example.yaml
```

This code tracks ESPHome `dev`. It may need a matching ESPHome version, because it uses recent codegen APIs such as `cg.slot_counter` and `automation.register_apply_action`.
