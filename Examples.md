# Examples

Copy, paste and change the entity names. See [Configuration](Configuration) for
the options used here.

* [A simple camera](#a-simple-camera)
* [Front door with a lock and a bell](#front-door-with-a-lock-and-a-bell)
* [Camera with a siren and cloud recording](#camera-with-a-siren-and-cloud-recording)
* [Start streaming when opened](#start-streaming-when-opened)
* [Two cameras, one library](#two-cameras-one-library)
* [Two cameras, two doors](#two-cameras-two-doors)
* [European date and 24 hour clock](#european-date-and-24-hour-clock)
* [Minimal, image only](#minimal-image-only)
* [Camera that isn't named the Aarlo way](#camera-that-isnt-named-the-aarlo-way)

## A simple camera

Name, status and the usual icons. Clicking the image plays the last recording.

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
name: Front door
image_view: smart-modal
image_top: 'name,status'
image_bottom: 'motion,library,stream,snapshot,battery'
library_view: 'duration,download'
library_sizes: '2,3,4'
library_regions: '2,3'
```

## Front door with a lock and a bell

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
name: Front door
image_top: 'name,status'
image_bottom:
  - 'door,lock,bell,light'
  - 'motion,library,stream,snapshot,battery'
door: binary_sensor.front_door
door_lock: lock.front_door
door_bell: binary_sensor.aarlo_doorbell_front_door
door_bell_mute: switch.aarlo_doorbell_mute
light: light.front_porch
```

The lock and the light also appear in the stream's control bar, so you can
unlock the door or turn the porch light on without leaving the stream.

## Camera with a siren and cloud recording

The camera has its own siren, so no `siren` entity is needed. `record` records
to the Arlo cloud for a minute.

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_driveway_camera
name: Driveway
image_bottom: 'onoff,stream,snapshot,record,siren,battery,signal'
siren_duration: 15
siren_volume: 8
record_duration: 60
```

If your cameras don't have their own siren but there is a siren switch, point
the card at it:

```yaml
siren: switch.aarlo_base_station_siren
```

## Start streaming when opened

Streaming starts five seconds after the card is shown. The bars stay visible so
the status and icons are still reachable.

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
name: Front door
global: 'bars'
image_view: 'start-stream,smart-modal'
auto_play_delay: 3
image_top: 'name,status'
image_bottom: 'stream,snapshot,light,battery'
light: light.front_porch
```

If your browser refuses to autoplay, give it a moment and click the stream icon
- the card does not retry a stream it was not allowed to start.

## Two cameras, one library

Both cameras watch the same door and the image follows whichever camera is
active. The library merges the recordings of both cameras.

```yaml
type: custom:aarlo-glance
entities:
  - entity: camera.aarlo_front_door_camera
    name: Front door
  - entity: camera.aarlo_path_camera
    name: Path
global: 'active,blended'
image_view: smart-modal
image_top: 'name,status'
image_bottom: 'previous,motion,library,stream,next'
door: binary_sensor.front_door
door_lock: lock.front_door
library_sizes: '3,4'
```

## Two cameras, two doors

Each camera gets its own devices because the `door` and `door_lock` options are
set inside the `entities` entries.

```yaml
type: custom:aarlo-glance
entities:
  - entity: camera.aarlo_front_door_camera
    name: Front door
    door: binary_sensor.front_door
    door_lock: lock.front_door
  - entity: camera.aarlo_back_door_camera
    name: Back door
    door: binary_sensor.back_door
    door_lock: lock.back_door
global: 'active,blended,small'
image_view: smart-modal
image_bottom: 'door,lock,motion,library,stream,snapshot'
```

## European date and 24 hour clock

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
name: Haustür
lang: de
date_format: locale
time_format: 24
image_top: 'name,date,status'
```

## Minimal, image only

No bars at all, the image is the card.

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
image_click: stream
```

## Camera that isn't named the Aarlo way

```yaml
type: custom:aarlo-glance
entity: camera.driveway
name: Driveway
image_bottom: 'battery,signal,date'
motion_id: binary_sensor.driveway_motion
sound_id: binary_sensor.driveway_sound
date_format: time
```

Battery and signal come from the camera's own attributes if there are no
matching sensor entities. Streaming and snapshots need an Aarlo camera.

## Debugging a card

When something looks wrong, turn on logging and read the browser console
(`F12`):

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
logging: true
```

To find out which version is actually loaded:

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
version: true
```

The version is printed to the console. If you don't see it, the browser is
using a cached copy of the card - reload with the cache disabled.
