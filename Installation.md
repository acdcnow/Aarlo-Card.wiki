# Installation

There are two ways to install the card: HACS (recommended) or by copying the
file yourself.

The card needs:

* Home Assistant with the
  [Aarlo integration](https://github.com/twrecked/hass-aarlo) configured, and
* the resource added to your dashboard with type `module`.

## Which file do I need?

The card is a single JavaScript file:

```
dist/hass-aarlo.js
```

The card type is `custom:aarlo-glance`.

> **Upgrading from `lovelace-hass-aarlo`?** You can keep your existing card
> configuration. Only the resource URL changes, because this is a different
> repository. Remove the old resource (and the old card if you installed it with
> HACS) so you don't end up with two cards fighting over the same
> `custom:aarlo-glance` element.

## HACS

HACS is the easiest way to install and, more importantly, to update the card.

1. Install [HACS](https://hacs.xyz/) first and let it finish its initial data
   download.
2. Open `HACS` from the sidebar.
3. Open the three dot menu in the top right and choose `Custom repositories`.
4. Enter the repository and category:

```
Repository: https://github.com/acdcnow/Aarlo-Card
Category:   Dashboard
```

5. Click `Add` and close the dialog.
6. Search for "Aarlo Card", open it and click `Download`.
7. Reload your browser when HACS asks you to.

HACS adds the dashboard resource for you. If you add the card twice, check
`Settings -> Dashboards -> Resources` and remove any duplicate
`custom:aarlo-glance` entries.

### If the card doesn't appear

Older versions of HACS or Home Assistant do not always add the resource
automatically, and you get:

```
Custom element doesn't exist: aarlo-glance
```

Add it by hand:

1. `Settings -> Dashboards` (or `Configuration -> Lovelace Dashboards`)
2. Open the `Resources` tab.
3. Click `+` and add:

```
URL:  /hacsfiles/Aarlo-Card/hass-aarlo.js
Type: JavaScript Module
```

The HACS download page for the card also shows the exact URL to use.

## Manual install

1. Download `hass-aarlo.js` from
   [the repository](https://github.com/acdcnow/Aarlo-Card/raw/master/dist/hass-aarlo.js).
2. Copy it to `config/www/aarlo-glance.js`.
3. Add the resource to your dashboard:

```yaml
resources:
  - type: module
    url: /local/aarlo-glance.js
```

There is also a small install script in the repository if you keep a checkout:

```bash
./install /config
```

## Adding the card

Add a card to your dashboard, choose `Manual` at the bottom of the card list,
and enter a configuration:

```yaml
type: custom:aarlo-glance
entity: camera.aarlo_front_door_camera
name: Front door
image_top: 'name,date,status'
image_bottom: 'motion,library,stream,snapshot,battery'
```

See [Configuration](Configuration) for every option and [Examples](Examples)
for complete cards.

## After an upgrade

Always reload the browser after an update. Home Assistant caches dashboard
resources aggressively:

* Desktop: `CTRL+SHIFT+R` (or `CMD+SHIFT+R`).
* The Home Assistant app: `Settings -> Companion app -> Debugging -> Reset
  frontend cache`, or pull down to refresh.

If you still see the old version, check the resource URL in
`Settings -> Dashboards -> Resources`: a stale query string such as
`?hacstag=...` is normal, but the path must point at the card you installed.
