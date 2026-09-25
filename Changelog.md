# Changelog

Full change history of the card. Version 0.3 and earlier are from the original
[lovelace-hass-aarlo](https://github.com/twrecked/lovelace-hass-aarlo); 0.4 and
later are from this fork.

## 0.4.0

### Fixed

* `global: blended` with a single camera crashed the card when the library
  loaded.
* The second door lock read the state of the first lock, which crashed the card
  when only `door2_lock` was configured.
* The battery could never show the error colour - the warning branch was checked
  first.
* The card could hang forever if no language pack could be downloaded, and
  hammered the network while doing it.
* A camera entity which wasn't named `camera.aarlo_*` was given a made up entity
  id and then failed.
* A failed image load was never retried.
* The HLS and DASH cleanup functions were swapped (the right things were cleaned
  up by accident, but it was very confusing).
* Full screen did not work on iPhone or iPad Safari.
* Writing lists in the configuration (`global: ['active', 'blended']`) threw
  `config.split is not a function` and took the card down.
* `image_top: 'name,date'` and friends no longer break on spaces around the
  commas.

### Added

* Siren control, using a `siren` switch or the camera's own siren
  (`siren_duration`, `siren_volume`).
* On demand recording to the Arlo cloud with the `record` icon
  (`record_duration`).
* `image_click` accepts `stream`, `recording`/`recordings`, `library`,
  `snapshot` and `none`.
* `date_format` (`locale`, `iso`, `time`, `date`, `datetime`) and `time_format`
  (`12` or `24`) options for capture times, also applied to the library.
* `global: bars` keeps the image bars on screen while streaming or playing a
  recording.
* `auto_play_delay` to control how long `start-stream` waits.
* Battery and signal strength fall back to the camera's own attributes, so they
  work when the Aarlo sensors are not enabled.
* The card works with any `camera.*` entity, not only `camera.aarlo_*`.
* `library_size` is accepted as an alias for `library_sizes`.
* The stream icon changes to a stop icon while streaming.
* An English language pack is built into the card.
* `siren` and `record` icons also appear in the stream control bar.

### Changed

* The card no longer loads a stylesheet from `w3schools.com`. The modal styling
  is built in, which makes the card work offline and on cast devices.
* Language packs are loaded from this repository first, with the original
  project's hosting as a fallback.
* `max_recordings` defaults to 100, matching the documentation.
* The `onoff` icon uses a power symbol instead of a camera.
* A missing entity is reported in the console instead of taking the card (and
  the row it is on) down.
* `hacs.json` sets `filename`, so HACS can find the card in this repository.
* Documented options match the code again: `library_sizes` (not
  `library_size`), the correct `image_click` values, and the real defaults.

## 0.3.0b4

* Bump revision and make a proper release.

## 0.3.0b3

* Fix HACS install.

## 0.3.0a2

* Check for a null region value.
* Support Chromecast devices.

## 0.3.0a1

* Set up the stream view programmatically.
* Add both locks and lights to the stream view.
* Remove old configuration support.
* Print the version when asked.

## 0.3.0a0

* Moved to `HTMLElement`.
* Fixed the lock and light in the stream player.
* Fixed the second bell display.

## 0.2.x

* `0.2.0b5` fix the plugin icon
* `0.2.0b4` replace `alert()` with logs, use Home Assistant icons
* `0.2.0b3` better mouse handling
* `0.2.0b2` remove an `alert()` that could happen at any time
* `0.2.0b1` use a package instead of parcel
* `0.2-alpha.3` multiple language support, UI size hint, maximum library
  download size
* `0.2-alpha.2` colour trigger indicators in the library grid
* `0.2-alpha.1` different sized library grids, large internal changes
* `0.2-alpha.0` rewrite for a more interactive experience

## 0.1.x

* `0.1.6` experimental modal window support
* `0.1.5` experimental square aspect ratio support
* `0.1.4` used a fixed version of dash
* `0.1.3` better name parsing, camera on/off support
* `0.1.2` mpeg-dash support
* `0.1.1` added a missing update call
* `0.1.0` custom component naming, tidied the README

## 0.0.x

* `0.0.17` use request snapshot
* `0.0.16` better image update
* `0.0.15` remove camera_thumbnail
* `0.0.14` add the light switch to streaming
* `0.0.13` add the light switch
* `0.0.12` quiet down logs
* `0.0.9` removed JavaScript fields
* `0.0.8` custom controls for the video component
* `0.0.7` distinguish between mobile and desktop video controls
* `0.0.6` tidy up battery and wired statuses
* `0.0.5` speed up by reducing render calls
* `0.0.4` litelement support
* `0.0.3` ...
* `0.0.2` added manifest to aarlo
* `0.0.1` initial version
