# esphome-relay-link

## Purpose
`relay_link`: the device's link to the relay integration in Home Assistant (esphome-media-relay) for what an MCU
cannot do alone (keyboard layouts, languages, certificates, cover art, screen captures, server-rendered streams).
`fixed_containers`: fixed-size strings and lists in PSRAM for components that must not grow memory at runtime.

## How it works
The relay integration calls the API action `relay_link_set` (URL, token, stream port) once; the values are kept in
the preferences. `relay_link` runs one task that carries the consumers' requests over `http_request`. Consumers load
`relay_link` themselves (`relay: true` of `keyboard_layouts`, `runtime_language`, `cert_store`, ...) and can take
plain HTTP servers instead (`http_sources`). Its stream channel list and LVGL dropdown are switched on by
esphome-esp-video (`USE_RELAY_LINK_CHANNELS` / `_WIDGET`). Take `relay_link` from this repository only.

## Quick start
Chips: ESP32, ESP32-S2, ESP32-S3, ESP32-P4

Needs: [esphome-network](https://github.com/p1ngb4ck/esphome-network),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-relay-link@main
    components: [relay_link, fixed_containers]
  - source: github://p1ngb4ck/esphome-network@main
    components: [network, ethernet, api]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

ethernet: {type: W5500, clk_pin: GPIO18, mosi_pin: GPIO21, miso_pin: GPIO14, cs_pin: GPIO13, interrupt_pin: GPIO4}
api: {custom_services: true}
http_request:
relay_link:
```

Use your board's pins (or your Wi-Fi).

## Main options
| Option | What it does | Default |
|---|---|---|
| [`relay_link:`](CONFIGURATION.md#relay_link) | no options of its own; needs `api: custom_services: true` | - |
| [`relay: true`](CONFIGURATION.md#relay_link) (consumers) | the consumer asks the relay integration | off |
| [`http_sources`](CONFIGURATION.md#plain-http-sources) (consumers) | up to 4 plain web servers, no relay | none |
| [`FixedString` / `FixedList`](CONFIGURATION.md#fixed_containers-for-component-authors) | fixed capacity, PSRAM | - |

## Catalog
- Components:
  - `relay_link`: [folder](https://github.com/p1ngb4ck/esphome-relay-link/tree/main/components/relay_link),
    [configuration](CONFIGURATION.md#relay_link)
  - `fixed_containers`:
    [folder](https://github.com/p1ngb4ck/esphome-relay-link/tree/main/components/fixed_containers),
    [configuration](CONFIGURATION.md#fixed_containers-for-component-authors)
- Branches:
  - [`main`](https://github.com/p1ngb4ck/esphome-relay-link/tree/main): the whole topic
  - [`pr/fixed-containers`](https://github.com/p1ngb4ck/esphome-relay-link/tree/pr/fixed-containers)
  - [`pr/relay-link`](https://github.com/p1ngb4ck/esphome-relay-link/tree/pr/relay-link)
- Needed repos: [esphome-network](https://github.com/p1ngb4ck/esphome-network) (network, ethernet / wifi, api),
  [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (esp32)
- Used by: [esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video) (channels / widget, media player),
  [esphome-keyboard-layouts](https://github.com/p1ngb4ck/esphome-keyboard-layouts),
  [esphome-runtime-language](https://github.com/p1ngb4ck/esphome-runtime-language),
  [esphome-cert-store](https://github.com/p1ngb4ck/esphome-cert-store)
- All topics together: `github://p1ngb4ck/esphome@dev`

---

# Detailed version

`relay_link`: the device's link to a relay integration in Home Assistant (esphome-media-relay), for what an MCU
cannot do on its own - keyboard layouts, languages, certificates and pictures served by Home Assistant, cover art,
screen captures sent to Home Assistant, streams rendered on the server. And `fixed_containers`: fixed-size strings
and lists for components that must not grow memory at runtime.

`relay_link` has no YAML block of its own: a component that uses a relay feature loads it (`keyboard_layouts:
relay: true`, `runtime_language: relay: true`, `cert_store: relay: true`, `screen_capture: relay: true`, a media
player's `extended_api_services` or `queue: relay: true`). URL, token and stream port are pushed by the relay
integration through the API action `relay_link_set` and kept in the preferences.

Needs / used by: take `relay_link` from this repository only (other topic repos may still carry an older copy). Its
stream channel list and LVGL dropdown are switched on by esphome-esp-video (`USE_RELAY_LINK_CHANNELS` /
`USE_RELAY_LINK_WIDGET`).

## Examples

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-relay-link@main
    components: [relay_link, fixed_containers]
  - source: github://p1ngb4ck/esphome-keyboard-layouts@main
    components: [keyboard_layouts]

api:
  custom_services: true

keyboard_layouts:
  relay: true
  keyboards:
    - keyboard
```

The relay integration then calls `relay_link_set` on the device once; from then on the device reaches it on its own.

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: what the relay link serves, the plain HTTP sources (`http_sources`) the
consumers take as an alternative, and `fixed_containers` for component authors.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `994a87176f`.

| Branch | Change | Needs | Chips |
|---|---|---|---|
| `pr/fixed-containers` | `FixedString`, `TextView`, `FixedList` (no heap growth) | - | ESP32 family |
| `pr/relay-link` | `relay_link`: the link to the relay integration (see below) | `pr/fixed-containers` | ESP32 family |

`pr/relay-link`: URL, token and stream port through `relay_link_set`, kept in the preferences; one task for the
consumers' requests; `http_at()` for their plain HTTP sources.

All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).

## Thanks

Everyone this project builds on: [ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Every branch holds only this topic's components in `components/` (for `external_components`); the ESPHome core and every other component come from the installed ESPHome or from the topic repos named above. Each `pr/` branch holds one part of this topic and says in its `BRANCH.md` what it is based on.
`main` holds all of them. The same base information as the table under "Branches".

| Branch | Based on |
|---|---|
| `pr/fixed-containers` | upstream only |
| `pr/relay-link` | `pr/fixed-containers` |
