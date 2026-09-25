# Aarlo Card

A Lovelace card for the **Aarlo** integration (Arlo cameras in Home Assistant).
It keeps the `custom:aarlo-glance` card type, so existing configurations keep working.

This is a maintained fork of [twrecked/lovelace-hass-aarlo](https://github.com/twrecked/lovelace-hass-aarlo).

## Start here

* [Installation](Installation) - HACS or manual install
* [Configuration](Configuration) - every option, with defaults
* [Examples](Examples) - card configurations ready to paste
* [Troubleshooting](Troubleshooting) - common problems and fixes
* [Changelog](Changelog) - what changed in each version

## What the card can do

* Motion and sound notifications, click through to the sensor history
* Live streaming, directly from Arlo or through Home Assistant
* Video library with thumbnails, durations, downloads and object highlights
* Doorbells, door sensors and door locks
* Camera lights, including during a stream
* Siren control
* Recording to the Arlo cloud on demand
* Snapshots on demand
* Localisation with an English fallback built into the card

## Requirements

* Home Assistant with the [Aarlo integration](https://github.com/twrecked/hass-aarlo) configured
* The card installed as a dashboard resource with type `module`
* A camera entity, usually `camera.aarlo_<device>`

## The repository

* [Source code](https://github.com/acdcnow/Aarlo-Card)
* [README](https://github.com/acdcnow/Aarlo-Card/blob/master/README.md)
* [Issues](https://github.com/acdcnow/Aarlo-Card/issues)

Upstream Aarlo documentation lives [here](https://github.com/twrecked/hass-aarlo/blob/master/README.md).
