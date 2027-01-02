# Cockpit Auto Ambient Light

Cockpit Auto Ambient Light is a SimHub plugin that makes your room lights react to the light inside the car you are driving. It watches the game picture, learns by itself which part of it is the cockpit, and follows its brightness and colour: sun and shadow, tunnels, sunset and the lights of the night.

There is nothing to draw or calibrate. Choose your lights, drive in cockpit camera, and the lights follow.

- [Download the latest version](https://github.com/BrunoSilva1978PT/Cockpit-Auto-Ambient-Light-public/releases/latest)
- [Guide](https://github.com/BrunoSilva1978PT/Cockpit-Auto-Ambient-Light-public/blob/main/GUIDE.md): every page and option explained, the same Guide as inside the plugin
- [Changelog](CHANGELOG.md)

## What it does

**Lights that follow the cockpit**

- Finds the cockpit, windows and mirrors of each car with a trained model while you drive, and remembers them for the next time.
- Works with single, ultrawide and triple screens. All lights can follow the whole cockpit, or each one its own zone.
- Can also give a light the scenery outside, as a whole or through the left window, the windscreen or the right window.
- Brightness, colour and smoothing for all games or per game, and different by day and at night if you want.
- Knows day from night by the picture, in every game and with nothing to set, for Dark mode and for the glow of the headlights of a car behind.
- In VR, in flight games and with the outside camera of Farming Simulator, where no cockpit stays in place, the lights follow the whole picture.
- Car Mask page with the last masks of each car, a lock and an editor, for the rare car that does not come out right.

**Lights for everything else**

- Themes with colours and animations for menus, pauses and VR.
- Alert effects: flags, spotter, low fuel, redline, pit limiter, engine start, pedals, wheel lock and spin, gap behind, impact, best lap, position, lap invalid, sectors, DRS and two of your own.
- Music mode, Streaming mode with OBS, and Dark mode.
- Buttons for the wheel or keyboard, and for Elgato Stream Deck. Stream Dock / MiraBox and Ulanzi are experimental.

**Easy to live with**

- A first setup in 5 steps, a short tour, and a setup check that says what is wrong and how to fix it.
- 18 languages, a search box and automatic updates that never restart SimHub without asking.

## Supported lights

| Lights | How they connect |
| --- | --- |
| Philips Hue | Through SimHub, or directly to the bridge with an Entertainment Area (gradient lights included) |
| Govee | Through SimHub, or directly over the network with LAN Control |
| WLED | Directly over the network |
| Adalight | Through SimHub, or directly on the serial port |
| Bluetooth lights | Through SimHub |
| Elgato Key Light and Light Strip | Directly over the network; fixed light only, they do not follow the cockpit |
| Nitro Concepts IMMERSION LED | Through SimHub Devices (experimental) |
| SyncLight / DX Light USB | Directly over USB (experimental) |

The [Guide](https://github.com/BrunoSilva1978PT/Cockpit-Auto-Ambient-Light-public/blob/main/GUIDE.md) says which models were tested and how to set each one up.

## Requirements

- Windows with the latest version of [SimHub](https://www.simhubdash.com/).
- At least one of the lights above. SimHub's Ambient Lights is only needed for lights that connect through it.
- A game played in cockpit camera. In VR the game must also be visible on your monitor; without that the lights show a theme.
- An internet connection for the trial and to activate a license.

## Install and start

1. Download `Install-CockpitAutoAmbientLight.exe` from the [latest version](https://github.com/BrunoSilva1978PT/Cockpit-Auto-Ambient-Light-public/releases/latest) and run it.
2. Open SimHub and turn the plugin on if SimHub asks.
3. Open the plugin. The first setup opens by itself and helps you choose the screens and the lights.
4. Drive in cockpit camera, by day the first time with each car. The lights react straight away and get more precise once the cockpit is learned, after about 15 seconds of driving.

New versions install by themselves and start with the next SimHub start. This can be turned off on the Updates page.

## Trial, license and privacy

The plugin is paid software with a free trial on each PC, with everything working. A [lifetime license](https://caal.nolimit.pt/buy) covers one PC and can be moved to a new one. It is separate from the SimHub license.

The plugin asks before it shares any device statistics or car masks, and the answer can be changed at any time in Maintenance → Privacy. The [EULA](EULA.md) says what is sent and why.

## Help

- Look first at the setup check on Home and at Troubleshooting in the [Guide](https://github.com/BrunoSilva1978PT/Cockpit-Auto-Ambient-Light-public/blob/main/GUIDE.md).
- With a license, open a ticket on the Support page of the plugin. You can add short videos and photos.
- Or [open an issue](https://github.com/BrunoSilva1978PT/Cockpit-Auto-Ambient-Light-public/issues) here. The Guide has the other contacts.

## Legal

Cockpit Auto Ambient Light is proprietary software. It is not open source.

Public release binaries, installers, documentation and repository materials are provided only under the included [End User License Agreement](EULA.md) and [proprietary license](LICENSE.md).

No permission is granted to copy, modify, redistribute, reverse engineer, decompile, disassemble, sell, sublicense, or create derivative or competing software from this project, except where applicable law does not allow such restriction.

All rights are reserved by Bruno Silva. See also the [third-party notices](THIRD-PARTY-NOTICES.md).
