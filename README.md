# 3D Home Designer

[![HACS Default](https://img.shields.io/badge/HACS-Default-41BDF5?logo=homeassistantcommunitystore&logoColor=white)](https://hacs.xyz/) [![Release](https://img.shields.io/github/v/release/spikey1965/ha-3d-home-designer)](https://github.com/spikey1965/ha-3d-home-designer/releases/latest) [![Buy me a coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/bobgreggr)

Draw your own 3D floor plan right on your Home Assistant dashboard: rooms, doors, windows, furniture, gardens and a roof. Then link things to Home Assistant, and the lamps glow, the TVs show what's playing and the doors open when they open. You draw it all on the card itself, with no code or YAML.

📖 [Step-by-step guide and live demo](https://mymediabuild.uk/home-assistant-3d-floor-plan/) · ☕ [Buy me a coffee](https://buymeacoffee.com/bobgreggr)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=spikey1965&repository=ha-3d-home-designer&category=plugin)

![A two-floor house drawn with the 3D Home Designer: tiled roof, front lawn with a picket fence, a block-paved drive, a car and a garage](images/house-outside.webp)

## What it does

- **Draw it on the dashboard.** Rooms (including L-shaped rooms), floors, doors and windows on a plan grid. Drag to move, pull a corner to resize, undo anything. Start from a ready-made house or flat, or from blank.
- **About 60 fittings.** Sofas, beds, kitchens, a washer with a spinning drum, TVs, lamps, plants, stairs, plus trees, a shed, a garage and a car for outside.
- **Live lights.** Lamps and ceiling lights glow in their real colour and brightness. Tap one to switch it.
- **TVs with a remote.** The screen shows the cover art of what's playing and glows behind. Tap it for power, play/pause, volume and source.
- **Doors, blinds and locks.** Doors open with their sensors, blinds and curtains follow their covers, the garage door rolls up, and locks show Locked or Unlocked (and ask before they unlock).
- **Plugs, sensors and alarms.** Smart plugs show their power use, any sensor can be a live badge, motion lights up its room, and smoke or leak alarms flash their room red with an alert bar. Cameras can open in a pop-up too.
- **Areas.** Link a room to a Home Assistant area and it lists every device in it, ready to place with one tap.
- **Gardens and a roof.** Lawns, patios, drives and fences, and a pitched, hipped or flat roof in the House view.
- **The real sun.** Shadows follow `sun.sun` through the day.
- **Made for wall tablets.** It only redraws when something changes, joins fixed parts together so tablets have less to draw, and has full screen, low walls and a turn/tilt pad.
- **One file.** three.js is built in, so it works without the internet.

| | |
|---|---|
| ![The designer: rooms, gardens and fittings on a plan, with the panel for a floor lamp](images/designer.webp) | ![The ground floor at night with the lamps glowing](images/evening-lights.webp) |
| ![A TV showing what's playing, with the remote open](images/tv-remote.webp) | ![The kitchen smoke alarm flashing the kitchen red](images/smoke-alarm.webp) |
| ![The back garden with a patio, parasol, BBQ, tree, shed and fence](images/back-garden.webp) | ![The garage door rolled up, with the car on the drive](images/garage-open.webp) |

## Install

### HACS (recommended)

3D Home Designer is in the default HACS list (Marketplace from Home Assistant 2026.11):

1. Open HACS and search for **3D Home Designer**, or press the **Open in HACS** button above.
2. Download (Install) it, then refresh your browser.

If your HACS doesn't find it yet, add it by link: ⋮ menu → **Custom repositories** (Marketplace: **Add from link**), `https://github.com/spikey1965/ha-3d-home-designer`, type **Dashboard**.

### Manual

1. Download `home3d-builder-card.js` from the [latest release](https://github.com/spikey1965/ha-3d-home-designer/releases/latest) and copy it to your `config/www/` folder.
2. Go to **Settings → Dashboards → ⋮ → Resources → Add resource**, enter `/local/home3d-builder-card.js?v=1.1.1` and choose **JavaScript module**. (No Resources? Turn on Advanced mode in your user profile.)
3. Refresh your browser.

## Add the card

Edit your dashboard, press **Add card** and search for **3D Home Designer**, or use a Manual card:

```yaml
type: custom:home3d-builder-card
title: My home
```

It looks best with lots of room: a **Panel** view, or the full width of a Sections view.

Then open the card's settings (edit the dashboard, press **Edit** on the card). The designer is there: start from a layout or from blank, draw your home and link things to Home Assistant. The preview shows it in 3D. Press **Save** and Home Assistant keeps the design with the card, like any other setting, so every tablet and phone sees the same house.

### Options

| Option | Default | What it does |
|---|---|---|
| `title` | none | The card's title. |
| `height` | `560` | Height of the 3D view in pixels. |
| `north` | `0` | How far the plan's top edge is turned from north, in degrees, so the sun's shadows fall the right way. |
| `design` | | Your house, written by the designer in the card's settings. You don't need to edit it. |

### Saving

Home Assistant saves the design with the card when you press **Save** in the card's settings; the card itself never writes your dashboard. (Before 1.1.0 it did, and could undo a change made to the same dashboard from another tab at the same time.) A YAML dashboard has no card settings: press **✏️ Design** on the card and choose **Draw here, copy it out**. That designer saves nothing; when you're done, open **Copy or load a design** in the floor panel, press **Copy**, and paste the text under `design:` in the card's YAML. That text also works as a backup.

## Help

- **"Custom element doesn't exist"**: the resource isn't added, or the browser has the old list. Check the install steps and refresh. In the phone app: Settings → Companion app → Debugging → Reset frontend cache.
- **"3D isn't available in this browser"**: WebGL is off. Turn on hardware acceleration in the browser, or try another browser.
- **Slow on an older tablet**: use fewer lamps and small decorations, and Low walls or a single floor rather than All floors.

More help, how-tos and an FAQ are in the [guide](https://mymediabuild.uk/home-assistant-3d-floor-plan/). Found a bug or have an idea? [Open an issue](https://github.com/spikey1965/ha-3d-home-designer/issues).

## Support

The card is free. If it's useful to you, you can ☕ [buy me a coffee](https://buymeacoffee.com/bobgreggr). It helps me keep making the guides and cards.

## Licence

GPL-3.0-or-later, see [LICENSE](LICENSE). Copyright (C) 2026 My Media Build. Up to and including v1.0.2 it was released under the MIT licence. three.js is included under its own MIT licence (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
