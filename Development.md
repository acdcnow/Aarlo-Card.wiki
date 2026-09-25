# Development

Notes for anyone changing the card.

* [How the card is built](#how-the-card-is-built)
* [The test harness](#the-test-harness)
* [What the Aarlo integration offers](#what-the-aarlo-integration-offers)
* [Adding a feature](#adding-a-feature)
* [Releasing](#releasing)

## How the card is built

The card is one hand written file:

```
dist/hass-aarlo.js
```

There is no build step and no framework. `hass-aarlo.js` is a plain script
which:

1. defines some helpers and an English message pack,
2. defines the `AarloGlance` custom element,
3. loads `hls.js` and `dash.js` from a CDN, and
4. registers `custom:aarlo-glance` once the players are in.

```mermaid
graph LR
  subgraph Card
    Config[setConfig reads the options]
    Hass[hass property receives state]
    Render[render builds the DOM]
    Setup[initialSetup loads language and library]
    Update[updateView refreshes the view]
  end
  Config --> Render
  Hass --> Setup
  Setup --> Update
  Update --> Update
```

The card keeps its state in groups, prefixed so it is obvious where something
belongs:

| Prefix | Meaning |
| --- | --- |
| `_gc` | global configuration, the same for every camera |
| `_gs` | global state, for example the current stream or recording |
| `_cc` | camera configuration, one entry per camera |
| `_cs` | camera state |
| `_lc` | library configuration |
| `_ls` | library state |

`blended` mode adds one extra library at the end of `_lc`/`_ls`, at index
`_cameraCount`, so the merged recordings have somewhere to live.

Views are driven by four functions each: `setup`, `update`, `show` and `hide`,
for the image, library, recording and stream views.

## The test harness

`test/index.html` is a small page which gives the card a fake `hass` object and
runs assertions against the rendered DOM. It needs no Home Assistant.

```powershell
# from the repository root
python -m http.server 8899 --bind 127.0.0.1 --directory .
```

Then open `http://127.0.0.1:8899/test/` and read the results at the bottom of
the page, or in the console:

```js
window.aarloTestResult
```

The harness checks things that are easy to break and easy to get wrong: the
configuration parser (lists, aliases), the icon set, the battery and signal
fallback, the service and websocket calls a click makes, the disabled states
when a camera is off, the library and the stream lifecycle.

Please run it before and after a change. It has already caught real bugs, for
example a single camera card with `global: blended` crashing while the library
loaded.

## What the Aarlo integration offers

The card talks to the Aarlo integration over the Home Assistant websocket API
and the action (service) API.

### Websocket commands

| Type | Card uses it for |
| --- | --- |
| `aarlo_library` | the video library. `at_most` limits how many recordings come back. |
| `aarlo_stream_url` | starting a stream. Optional `user_agent` lets the integration decide between HLS and MPEG-DASH. |
| `aarlo_stop_activity` | stopping any activity on the camera. |
| `aarlo_request_snapshot` | taking a snapshot. |
| `aarlo_camera_siren_on` | turning the camera's own siren on (`duration`, `volume`). |
| `aarlo_camera_siren_off` | turning the camera's own siren off. |
| `camera/stream` | Home Assistant's own stream endpoint, used as the fallback. |

### Actions

| Action | Card uses it for |
| --- | --- |
| `aarlo.camera_start_recording` | the `record` icon (`duration` is required, 10 to 3600 seconds). |
| `aarlo.camera_stop_recording` | the `record` icon while recording. |
| `camera.turn_on` / `camera.turn_off` | the `onoff` icon. |
| `lock.lock` / `lock.unlock` | the `lock` and `lock2` icons. |
| `light.turn_on` / `light.turn_off` | the `light` and `light2` icons. |
| `switch.turn_on` / `switch.turn_off` | the doorbell mute and siren switches. |

### Camera attributes the card reads

| Attribute | Card uses it for |
| --- | --- |
| `entity_picture` | the image URL. |
| `image_source` | the capture time and the label above the image. |
| `last_thumbnail` | the image when the camera is off. |
| `last_video` | noticing when a new recording is available. |
| `battery_level` | the battery icon when the battery sensor is missing. |
| `signal_strength` | the signal icon when the signal sensor is missing. |
| `charging`, `wired_only` | showing a plug instead of a battery. |
| `has_siren` | offering the siren icon for cameras which have one. |

The Aarlo integration also supports snapshot and video to file actions
(`aarlo.camera_request_snapshot_to_file`, `aarlo.camera_request_video_to_file`)
and alarm or siren actions for alarm panels. These are not used by the card yet:
they need a file name and a place to write it, which the card has no good answer
for.

## Adding a feature

1. Add the option in `getGlobalConfig`, `getCameraConfigNew` or
   `getLibraryConfig`, next to the other options of that kind. Use `_includes`
   for flag lists, `_array` for lists of values and `_value_int`/`_value_float`
   for numbers so YAML lists, strings and numbers all keep working.
2. Add the state it needs to `getCameraState` or `getGlobalState`.
3. Do the work in the view function it belongs to.
4. Add the messages to `defaultMessages` and to `lang/en.js`. Use `_msg()` for
   anything new so a language pack which is older than the card does not show an
   empty label.
5. Document it in the README, in the wiki configuration page and in the
   changelog.
6. Add a test to `test/index.html`.

## Releasing

1. Bump `this._version` in `dist/hass-aarlo.js`, `custom_cards.json` and the
   changelog.
2. Run the harness.
3. Commit and push.
4. Publish a GitHub release so HACS picks the version up. The tag is created by
   the release form, there is no need to create it first.
