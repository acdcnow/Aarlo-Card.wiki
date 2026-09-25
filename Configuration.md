# Configuration

Everything the card can be configured with. The
[README](https://github.com/acdcnow/Aarlo-Card/blob/master/README.md) has a
shorter version of this page.

* [Card type](#card-type)
* [One camera or many](#one-camera-or-many)
* [Global options](#global-options)
* [Image options](#image-options)
* [Library options](#library-options)
* [Device options](#device-options)
* [Entity and sensor options](#entity-and-sensor-options)
* [Date and time options](#date-and-time-options)
* [Siren, recording and streaming options](#siren-recording-and-streaming-options)
* [Advanced options](#advanced-options)
* [Lists, groups and layout](#lists-groups-and-layout)

## Card type

```yaml
type: custom:aarlo-glance
```

## One camera or many

Use `entity` for a single camera and `entities` for several. If both are
present at the top level, `entities` wins.

```yaml
# single camera
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
```

```yaml
# multi camera
type: custom:aarlo-glance
entities:
  - entity: camera.aarlo_front_door_camera
  - entity: camera.aarlo_front_camera
```

| Option | Type | Required | Description |
| --- | --- | --- | --- |
| entity | entity_id | for a single camera | The camera entity, for example `camera.aarlo_front_door_camera`. |
| entities | list | for a multi camera card | A list of single camera configurations. |
| name | string | no | Display name. Defaults to the entity's friendly name. |

Anything you put inside an `entities` entry overrides the shared value for that
camera, so a shared layout with per camera doors looks like this:

```yaml
type: custom:aarlo-glance
entities:
  - entity: camera.aarlo_front_door_camera
    door: binary_sensor.front_door
    door_lock: lock.front_door_lock
  - entity: camera.aarlo_back_door_camera
    door: binary_sensor.back_door
    door_lock: lock.back_door_lock
global: 'active,blended'
image_bottom: 'motion,library,stream,snapshot,battery'
```

## Global options

These can be set at the top level or per camera.

| Option | Type | Default | Values |
| --- | --- | --- | --- |
| global | list | | `active`, `muted`, `square`, `blended`, `small`, `tiny`, `bars` |
| lang | string | Home Assistant's language | for example `en`, `de`, `fr` |

| Value | What it does |
| --- | --- |
| `active` | On a multi camera card, show the most recently active camera. |
| `muted` | Start muted. The mute state is remembered across recordings and streams. |
| `square` | Use a square image and a square library. Useful for Arlo video doorbells. |
| `blended` | Merge the recordings of all cameras into one library. |
| `small` | Smaller fonts and icons. |
| `tiny` | Even smaller fonts and icons. |
| `bars` | Keep the image bars visible while a stream or a recording plays. |

## Image options

| Option | Type | Default | Values |
| --- | --- | --- | --- |
| image_view | list | | `start-stream`, `arlo-stream`, `ha-stream`, `modal`, `smart-modal`, `numeric`, `active`, `square` |
| image_click | list | `recording` | `stream`, `recording`, `recordings`, `library`, `snapshot`, `none` |
| image_top | list | | see the icon list below |
| image_bottom | list | | see the icon list below |
| snapshot_retry | seconds | `2,5` | When to ask for a fresh image after a snapshot. |

### image_view

| Value | What it does |
| --- | --- |
| `start-stream` | Start streaming as soon as the card is shown. The delay is `auto_play_delay`. |
| `arlo-stream` | Always stream directly from Arlo. |
| `ha-stream` | Always stream through Home Assistant. |
| `modal` | Play recordings and streams in a modal window. |
| `smart-modal` | Modal window on a desktop, inline on a phone. |
| `numeric` | Show the number of clips captured today in the library icon, `9+` after nine. |
| `active` | Same as `global: active`. |
| `square` | Same as `global: square`. |

You only need `arlo-stream` or `ha-stream` when you have streaming trouble. The
default is a smart mode which picks direct playback from Arlo when it thinks the
device can handle it and falls back to Home Assistant otherwise.

`image_view: start-recording` and `library_view: start-recording` are accepted
but **not implemented**; they do not do anything yet.

### image_click

| Value | What happens when the image is clicked |
| --- | --- |
| `stream` | Start a live stream. |
| `recording`, `recordings` | Play the last recording. This is the default. |
| `library` | Open the video library. |
| `snapshot` | Take a snapshot. |
| `none` | Do nothing. |

### Icons and text

`image_top` and `image_bottom` decide what is shown, and where. Anything you
leave out is simply not shown.

| Item | What it is |
| --- | --- |
| `name` | The camera name. |
| `date` | The time of the last capture. |
| `status` | The camera state: `Idle`, `Recording`, `Streaming`, ... |
| `motion` | Motion state. Click for the sensor history. |
| `sound` | Sound state. Click for the sensor history. |
| `battery` | Battery level. Click for the history. |
| `signal` | Wifi strength. Click for the history. |
| `library` | Library state. Click to open the library. |
| `stream` | Click to start and stop a live stream. |
| `onoff` | Click to turn the camera on and off. |
| `snapshot` | Click to take a snapshot. |
| `record` | Click to start and stop recording to the Arlo cloud. |
| `siren` | Click to turn the siren on and off. |
| `door`, `door2` | Door state, if you configured a `door` or `door2`. |
| `lock`, `lock2` | Lock state, click to lock and unlock. |
| `bell`, `bell2` | Doorbell state, click to mute and unmute when a mute switch is configured. |
| `light`, `light2` | Light state, click to turn it on and off. |
| `previous`, `next` | Move between cameras on a multi camera card. |

`SHIFT+CLICK` (or `CTRL+CLICK`) on `lock`, `bell` and `light` opens the entity's
history instead of operating it.

Icons that need something that isn't there are disabled:

* `stream`, `snapshot` and `record` are disabled while the camera is off.
* `siren` only appears when a `siren` is configured, the camera has its own
  siren, or you asked for the `siren` icon in the layout.

### snapshot_retry

Arlo takes a moment to make a new snapshot available, so the card asks for
fresh images a few times after one is taken:

```yaml
snapshot_retry: '1,3,6'
```

If your snapshot images don't update, try adding extra timeouts.

## Library options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| library_view | list | | `download`, `duration`, `modal`, `smart-modal`, `blended` |
| library_sizes | list | `3` | The grid sizes the library can cycle through. |
| library_regions | list | same as `library_sizes` | The grid sizes which highlight what caused the recording. |
| max_recordings | integer | `100` | How many recordings to fetch, per camera. |
| library_animal | css colour | `orangered` | Highlight colour for an animal. |
| library_vehicle | css colour | `yellow` | Highlight colour for a vehicle. |
| library_person | css colour | `lime` | Highlight colour for a person. |
| library_package | css colour | `cyan` | Highlight colour for a package. |

| Value | What it does |
| --- | --- |
| `download` | Show a download icon when the mouse hovers over a thumbnail. |
| `duration` | Show how long the recording is. |
| `modal` | Play recordings in a modal window. |
| `smart-modal` | Modal on a desktop, inline on a phone. |
| `blended` | Same as `global: blended`. |

`library_sizes` is a comma separated list of grid sizes, for example `3,6`.
Clicking the resize icon cycles through them from the library view.
`library_regions` limits the object highlight boxes to the smaller grids, which
is useful because the boxes get in the way on a large grid.

```yaml
library_view: 'duration,download'
library_sizes: '2,3,4'
library_regions: '2,3'
max_recordings: 200
```

## Device options

Everything else in the picture, such as doors, locks, lights and sirens.

| Option | Type | Description |
| --- | --- | --- |
| door | entity_id | A door contact sensor (binary sensor). |
| door_lock | entity_id | A door lock. |
| door_bell | entity_id | A doorbell. |
| door_bell_mute | entity_id | A switch which mutes the doorbell. |
| door2 | entity_id | A second door contact sensor. |
| door2_lock | entity_id | A second door lock. |
| door2_bell | entity_id | A second doorbell. |
| door2_bell_mute | entity_id | A switch which mutes the second doorbell. |
| light | entity_id | A light. |
| light2 | entity_id | A second light. |
| siren | entity_id | A siren switch. If you leave this out and the camera has its own siren, the camera's siren is used. |

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
image_bottom: 'door,lock,bell,light,stream,snapshot'
door: binary_sensor.front_door
door_lock: lock.front_door
door_bell: binary_sensor.aarlo_doorbell_front_door
light: light.front_porch
```

The locks and lights also appear in the stream's control bar, so you can unlock
the door or turn the light on while watching the stream.

## Entity and sensor options

The Aarlo integration names its entities after the camera:

| Entity | Default |
| --- | --- |
| camera | `camera.aarlo_<device>` |
| motion | `binary_sensor.aarlo_motion_<device>` |
| sound | `binary_sensor.aarlo_sound_<device>` |
| battery | `sensor.aarlo_battery_level_<device>` |
| signal | `sensor.aarlo_signal_strength_<device>` |
| captured today | `sensor.aarlo_captured_today_<device>` |
| last capture | `sensor.aarlo_last_<device>` |

You can override any of them, or use a camera entity that has nothing to do
with Aarlo:

| Option | Default | Description |
| --- | --- | --- |
| camera_id | the `entity` value | Override the camera entity. |
| motion_id | `binary_sensor.aarlo_motion_<device>` | Override the motion sensor. |
| sound_id | `binary_sensor.aarlo_sound_<device>` | Override the sound sensor. |
| battery_id | `sensor.aarlo_battery_level_<device>` | Override the battery sensor. |
| signal_id | `sensor.aarlo_signal_strength_<device>` | Override the signal sensor. |
| capture_id | `sensor.aarlo_captured_today_<device>` | Override the captured today sensor. |
| last_id | `sensor.aarlo_last_<device>` | Override the last capture sensor. |

`<device>` is the camera entity with `camera.` and an `aarlo_` or `arlo_` prefix
removed: `camera.aarlo_front_door_camera` becomes `front_door_camera`.

### Using a camera that isn't named the Aarlo way

Any `camera.*` entity works:

```yaml
type: custom:aarlo-glance
entity: camera.driveway
name: Driveway
image_bottom: 'battery,signal,stream,snapshot'
motion_id: binary_sensor.driveway_motion
sound_id: binary_sensor.driveway_sound
```

* The id of the card is based on the entity you set, so two cameras can never
  collide.
* Battery and signal are read from the camera's own attributes if there is no
  matching sensor entity, so they keep working.
* Streaming and snapshots use the Aarlo websocket API, so they only work with
  Aarlo cameras. Plain cameras still show their image.

### Cameras without the Aarlo sensors

You do not have to enable all of the Aarlo sensors for the card to be useful:

* **Battery and signal** fall back to the camera attributes `battery_level` and
  `signal_strength`.
* **Motion and sound** need the `binary_sensor` entities. Enable them in the
  Aarlo integration options if the icons stay clear.

## Date and time options

| Option | Type | Default | Values |
| --- | --- | --- | --- |
| date_format | list | *(as reported)* | `locale`, `iso`, `time`, `date`, `datetime` |
| time_format | integer | *(from the locale)* | `12` or `24` |

By default the capture time is shown exactly as the integration reports it:

```
2024-11-19 14:42:48
```

The same time with the different formats:

| `date_format` | Example |
| --- | --- |
| *(unset)* | `2024-11-19 14:42:48` |
| `iso` | `2024-11-19T14:42:48.000Z` |
| `locale` | `19/11/2024, 14:42:48` (depends on the browser) |
| `date` | `19/11/2024` |
| `time` | `14:42:48` |
| `datetime` | `19/11/2024, 14:42:48` |

```yaml
date_format: locale
time_format: 24
```

`time_format` forces the clock. Without it the browser's locale decides between
the 12 and 24 hour clock. The format also applies to the recordings in the
library.

## Siren, recording and streaming options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| siren_duration | integer | `10` | How long the camera's own siren sounds, in seconds (5-60). |
| siren_volume | integer | `6` | How loud the camera's own siren is, `1` to `11`. |
| record_duration | integer | `30` | How long `record` records to the cloud for, in seconds (10-3600). |
| auto_play_delay | integer | `5` | How long to wait before `start-stream` starts the stream, in seconds. |

These limits come from the Aarlo integration. A camera which has its own siren
can be operated directly; a camera without one needs a `siren` switch.

## Advanced options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| card_size | integer | `3` | How much space lovelace should allocate for the card. |
| logging | boolean | `false` | Log the card's activity to the browser console. |
| modal_multiplier | float | `0.8` | How much of the window a modal should use. |
| swipe_threshold | integer | `150` | How long a swipe has to be to change camera or page. |
| version | - | | Set this to print the card's version to the browser console. |

Turning on logging is the first thing to do when something isn't working:

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
logging: true
```

Then open the browser console (`F12`) and look for lines starting with the
camera entity.

## Lists, groups and layout

Every list option accepts a comma separated string, a string using `|` to make
groups, or a YAML list.

```yaml
# one group, spread across the card
image_bottom: 'onoff,motion,library,stream,snapshot,battery'

# two groups, one on the left and one on the right
image_bottom: 'onoff,motion,library,stream|snapshot,battery'

# empty first group pushes everything to the right
image_bottom: '|onoff,motion,library,stream,snapshot,battery'

# the same thing as a YAML list
image_bottom:
  - 'onoff,motion,library,stream'
  - 'snapshot,battery'
```

A double comma inserts a small gap between icons, which is handy to separate
groups of related icons inside one group:

```yaml
image_bottom: 'onoff,motion,,stream,snapshot'
```
