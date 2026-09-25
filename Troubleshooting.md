# Troubleshooting

Common problems, what causes them and what to do about them.

**First, always:**

1. Reload the browser with the cache disabled: `CTRL+SHIFT+R` (or
   `CMD+SHIFT+R`). Home Assistant caches dashboard resources hard.
2. Turn on the card's logging, open the browser console with `F12`, and look
   for the card's messages:

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
logging: true
```

* [The card doesn't load](#the-card-doesnt-load)
* [The card works but the image never updates](#the-card-works-but-the-image-never-updates)
* [Streaming problems](#streaming-problems)
* [Snapshots](#snapshots)
* [The library is empty or won't play](#the-library-is-empty-or-wont-play)
* [Battery, signal, motion and sound](#battery-signal-motion-and-sound)
* [The camera is switched off](#the-camera-is-switched-off)
* [Not sure a fix helped](#not-sure-a-fix-helped)

## The card doesn't load

### `Custom element doesn't exist: aarlo-glance`

The browser could not load the card's JavaScript.

1. Check `Settings -> Dashboards -> Resources`. There must be a `module`
   resource pointing at the card.
   * HACS: `/hacsfiles/Aarlo-Card/hass-aarlo.js`
   * Manual: `/local/aarlo-glance.js`
2. Make sure there is only **one** `custom:aarlo-glance` resource. If you
   migrated from `lovelace-hass-aarlo`, remove the old resource.
3. Reload with the cache disabled.
4. Check the browser's Network tab for a 404 on the card file. A 404 means the
   path is wrong - the file has to be in `config/www/`, which is served as
   `/local/`.

### `Custom element doesn't exist` only when casting to a Nest display

Chromecast devices can only load resources they can reach and they cache
aggressively.

* The dashboard has to be reachable over HTTPS by the cast device. A dashboard
  URL like `http://homeassistant.local:8123/lovelace/0` will not work on a
  Chromecast - use the Nabu Casa URL or your own HTTPS URL.
* Home Assistant must be configured with `external_url` reachable from the cast
  device.
* Casting a *dashboard* uses the whole frontend. Make sure the dashboard
  resource is global (`Settings -> Dashboards -> Resources`, three dot menu,
  `Set as default` for all dashboards is not a thing - instead add the resource
  without a dashboard restriction).
* Nothing in the card needs the internet any more: the stylesheet is built in
  and there is an English language pack inside the card, so a device without
  internet access still renders.

### The card shows a message like `camera ... does not exist`

The configured `entity` is not in Home Assistant. Check the entity id in
`Developer tools -> States`. The card reports the problem in the console rather
than falling over, so the rest of the dashboard keeps working.

## The card works but the image never updates

* Arlo only refreshes a camera's image when there is activity, or when you ask
  for a snapshot. A still camera keeps showing the same picture.
* Use the `snapshot` icon to force a new image.
* If snapshots appear late, give the card more time:

```yaml
snapshot_retry: '1,3,6'
```

* A broken image icon means the browser could not load the picture. The card
  retries three times, five seconds apart, because this is almost always an
  expired authentication token which Home Assistant replaces by itself. If it
  stays broken, reload the integration.

## Streaming problems

### The stream never starts

1. The camera must be switched on - the card disables `stream` while the camera
   is off.
2. Check that the Aarlo integration can stream at all: from
   `Developer tools -> Actions`, run `aarlo.camera_start_streaming` on the
   camera. If that fails, the problem is in the integration, not the card.
3. Try forcing a method:

```yaml
image_view: 'ha-stream,smart-modal'   # always go through Home Assistant
# or
image_view: 'arlo-stream,smart-modal' # always talk to Arlo directly
```

`arlo-stream` is usually faster and lower latency, but it needs the browser to
be able to reach Arlo. `ha-stream` needs the Home Assistant `stream` component
(which needs `ffmpeg`) and puts extra load on Home Assistant.

### `image_view: start-stream` doesn't start anymore

* Browsers refuse to play sound without a user interaction. The card starts
  muted by default for exactly that reason; if you removed `muted` from
  `global`, the browser may block playback. Add it back:

```yaml
global: 'muted,bars'
image_view: start-stream
auto_play_delay: 5
```

* The card will not retry a stream that failed to start. Click the stream icon.

### The stream stops after a few seconds

This is almost always the integration or the camera, not the card: Arlo ends the
stream when the account has no free stream slots, or when the same camera is
already streaming somewhere else (the Arlo app, another dashboard, an
automation).

* Close the Arlo app and other dashboards, then try again.
* Check the Arlo account's plan - some plans allow only one simultaneous stream.
* `arlo-stream` avoids Home Assistant's `stream` component but still uses the
  same Arlo slot.

### Streaming on iOS or the Home Assistant app

* iOS can only play HLS, which the card handles, but iOS Safari refuses to start
  video with sound without a user interaction. Use `global: muted` or click the
  stream icon.
* `arlo-stream` uses MPEG-DASH when Arlo hands out an `egressToken`. iOS cannot
  play MPEG-DASH. The card detects iOS and asks Home Assistant for an HLS stream
  instead, so this should look after itself; if you forced `arlo-stream`, remove
  it on iOS.
* In the Home Assistant companion app, a stream opened in a modal can be
  dismissed by the app's own background handling. Use
  `image_view: 'smart-modal'` so the stream is inline on a phone.

### Full screen

The full screen button uses the video element's own full screen API, which is
the only one iPhone and iPad Safari support. It should work on the Home
Assistant app and Safari now; if it does not, update the card - this was broken
in 0.3.

## Snapshots

* Snapshots need the camera switched on.
* The card asks the integration for a snapshot and then waits for Arlo to
  publish the new image. `snapshot_retry` controls how often the card looks.
* If the snapshot never appears, test the integration on its own with the
  `aarlo.camera_request_snapshot` action. If that doesn't update the camera
  picture either, the problem is on the Arlo side (a camera which is offline, or
  an account which has run out of snapshot quota).
* Snapshots only replace the `image` view. The library is filled from the
  recordings Arlo has already stored.

## The library is empty or won't play

* The library shows Arlo's *cloud* recordings. If your camera records to a local
  storage device (an Arlo base station or SmartHub with an SD card or USB
  drive), those recordings are not in the Arlo cloud library, so the card cannot
  show them. This is an Arlo limitation.
* A camera on a wired power supply records more than a battery camera, and the
  library is per camera. Use `global: blended` to see every camera's recordings
  in one library.
* If thumbnails show but a recording does not play, the recording has probably
  expired in the Arlo cloud (Arlo keeps recordings for a limited time depending
  on the plan).

## Battery, signal, motion and sound

The card reads these from the Aarlo sensors, and falls back to the camera's own
attributes where it can:

| Value | Sensor entity | Fall back |
| --- | --- | --- |
| battery | `sensor.aarlo_battery_level_<device>` | camera attribute `battery_level` |
| signal | `sensor.aarlo_signal_strength_<device>` | camera attribute `signal_strength` |
| motion | `binary_sensor.aarlo_motion_<device>` | - |
| sound | `binary_sensor.aarlo_sound_<device>` | - |

* If the battery or signal icon shows `-1`, neither the sensor nor the camera
  attribute was available. Enable the corresponding sensor in the Aarlo
  integration options, or point the card at your own entity with `battery_id`
  and `signal_id`.
* If the motion and sound icons never change, the sensors are not enabled:

```yaml
binary_sensor:
  - platform: aarlo
    monitored_conditions:
      - motion
      - sound
```

The card logs which sensors it could not find, so turn on `logging` first - it
saves guessing.

### "The last capture sensor only updates in the aarlo-glance card"

An entity card shows the state the integration last wrote, and the Aarlo
integration updates some sensors only when the camera pushes an event. The card
reads the camera's own attributes (`last_video`, `image_source`,
`last_thumbnail`) on every state change, so it notices more often. If a separate
entity card looks stale, that is the integration's update interval, not the
card.

## The camera is switched off

When the camera is off the card:

* disables `stream`, `snapshot` and `record` and says why (`camera off, feature
  disabled`),
* uses a power icon so the `onoff` icon is clearly a camera switch,
* keeps showing the last snapshot, so you can still see what the camera last
  saw.

`onoff` still works while the camera is off - that is how you turn it back on.

## Changing the layout, date or click behaviour

* **Date or time format** - use `date_format` and `time_format`, see
  [Configuration](Configuration#date-and-time-options).
* **What a click on the image does** - `image_click` takes `stream`,
  `recording`/`recordings`, `library`, `snapshot` or `none`.
* **Bars while streaming** - add `bars` to `global`.
* **A bigger or smaller library** - `library_sizes` and `max_recordings`.

## Known differences from the upstream card

* `image_click: recording` and `image_click: recordings` are both accepted.
  Older documentation only mentioned one of them.
* The `onoff` icon is a power symbol rather than a camera, so on and off are not
  confused with the snapshot icon.
* `global: active` works when written as a YAML list
  (`global: ['active', 'blended']`). It used to throw an exception.
* A single camera card with `global: blended` no longer crashes.
* Camera entity names do not have to start with `camera.aarlo_`.
* `date_format: locale` respects the browser or `lang` setting instead of
  forcing a US format.

## Not sure a fix helped

Two things to check before reporting a problem:

1. Print the version the browser is actually running:

```yaml
version: true
```

The version is written to the browser console. `0.4.0` or higher means you have
the fixes listed above.

2. Capture the console output with `logging: true` enabled. It includes the
camera state changes, the library requests and the stream requests, which is
normally enough to see where it went wrong.

Then open an issue at
[github.com/acdcnow/Aarlo-Card/issues](https://github.com/acdcnow/Aarlo-Card/issues)
with the card configuration, the Home Assistant version, the Aarlo version and
the console output.
