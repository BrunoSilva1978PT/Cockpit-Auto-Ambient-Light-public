# Changelog

## 1.27.1 — 2027-01-02

Two false virus alarms on VirusTotal. The plugin works exactly as in 1.27.0.

### Fixed

- The plugin file was taken for an old worm by one antivirus of 70, ClamAV (Win.Worm.Scano-9948816-0). ClamAV only looks for five e-mail addresses, and they are in the license text of ONNX Runtime, the Microsoft library the plugin uses. That text is now stored compressed, so the alarm is gone. We also reported it to ClamAV.
- The 1.27.0 installer was flagged by Microsoft alone, with an automatic guess (Wacatac.B!ml). We sent it to Microsoft: their first analysis says "No malware detected", and VirusTotal now shows 0 of 70. The installer is the same file as in 1.27.0.

## 1.27.0 — 2027-01-02

### New

- New cockpit detection with a trained model: windows, car body, mirrors and camera screens are found better, and a new car is ready after about 15 seconds of driving. Your cars are learned again by themselves the next time you drive them by day; locked and edited masks are never touched.
- A second trained model tells day from night in every game, in about 5 seconds instead of 30. There are no hours to set any more: where the game gives its time, it is used only when there is no doubt.
- Both models improve without a new plugin version: newer ones are downloaded by themselves.
- Headlights from behind can light only the side the car comes from. Off by default.
- In VR the lights can follow the whole picture, or show the VR theme as before: choose on the VR mode page. If you already used VR detection, nothing changes until you do.
- VR detection is on for everyone and knows OpenXR, SteamVR and Meta headsets. You can also switch VR by hand, with a button on your wheel or the new VR key for Stream Deck, Stream Dock and Ulanzi.
- Flight games, such as Microsoft Flight Simulator, DCS and X-Plane, work with nothing to set up: the lights follow the whole picture. The Car Mask page says why VR and flight games have no mask.
- In Farming Simulator the lights follow the cockpit in the cab and the whole picture with the outside camera.
- Support tickets take short videos and photos, also from your phone with the link in the ticket email.

### Improved

- New screen capture: the plugin now uses Windows Graphics Capture instead of SimHub's own capture, so games keep more of their frame rate. SimHub's capture is used only where the new one is not possible.
- While the plugin is on, SimHub's Ambient Lights is set to Effects only; your setting comes back when you switch the plugin off. An excluded light that followed the screen without an effect of its own now stays dark.
- A locked mask counts for the FOV, seat and screens it was locked with, and comes back by itself when they are the same again.
- A mask made with another car alongside is made once more when the way is clear.
- Headlights from behind is easier to see when the lights are already strong, and follows Colour warmth.
- Headlights from behind and Gap behind also work in Assetto Corsa EVO, with a recent SimHub version.
- Options of something that is switched off are greyed out, on every page.
- The first Global profile of Light response starts as a copy of the game you are in.
- Diagnostics says in one line what the lights are doing and why, and tells more about the mask in use.
- The Car Mask page opens on the car you are driving.
- Masks are kept in Documents only, so saving the settings is faster. Yours are moved by themselves.
- The Control Bridge and the Stream Deck, Stream Dock and Ulanzi packages are only installed with our signature, and their updates are not offered while a game is running.

### Fixed

- The lights stayed on the idle theme while a car without a mask stood still.
- On triple screens, a small change of bezel correction put a car's mask out of use.
- After a change of seat or FOV, day could be taken for night.
- SimHub could close when you changed game while a SyncLight or Elgato light was slow to answer.
- Hue Direct lights stopped for a moment when the bridge missed one answer.
- Sliders of Headlights from behind and Elgato moved with the keyboard were not saved.
- Files being sent to a support ticket could be lost when you changed game.
- Factory reset left some profiles different from those of a new installation.

## 1.26.1 — 2026-12-27

### Improved

- Car masks, only if you share them: a car driven with different FOV or seat positions now shares one image for each, and improved masks are sent sooner. This helps cockpit detection for everyone.

## 1.26.0 — 2026-12-26

### Privacy

- New Maintenance → Privacy: the plugin asks once what it may share, and you can change it at any time. Nothing extra is sent unless you allow it.
- You can allow device statistics (the kinds of light you use, never your name, email or settings) and car masks (one small game image per car, to improve detection for everyone). The EULA has the details.

### New

- Support tickets inside the plugin (with a license): describe the problem, attach the files that help and read the answers there and by email. Keys and passwords are taken out first.
- Different brightness and colour by day and at night (Light response, off by default), for all games or per game.
- Dashboard displays and lights (Light response, experimental, off by default): leaves out the glow of the dashboard and lit buttons, so it no longer changes your lights.
- Mirrors and cameras (Light response, off by default): choose whether they count in the cockpit light.
- Headlights from behind: choose which lights react.
- Pit limiter reminder (Effects → Pit limiter, off by default): your lights blink when you leave the pits with the limiter still on, in the colour and speed you choose.
- Mask editor: polygon tool, image brightness and a Mirrors and cameras layer.
- What's new after an update, and a short tour of the plugin from Home.
- Correct translation (sidebar): click a text on the page that sounds wrong, correct it, and send it for a next version if you want.
- Setup check warns when lights share an Ambient Lights position, with one button to fix it, and when no light of a type follows the cockpit.
- A basic mask is used when no good one can be learned for a car, and the plugin says why.

### Improved

- More accurate cockpit detection, also on triple and ultrawide screens: car body seen through the glass stays out, and mirrors and camera screens are found.
- Masks are learned by day and checked a second time, never in the garage or pit lane in games that tell where the car is. A mask learned at night is replaced as soon as it is day.
- Your masks keep working and improve by themselves the next time you drive each car by day. Locked and edited masks are not analysed again.
- Painted cockpit parts are found faster and in more cars.
- Night is recognised from the picture in every game, also on floodlit tracks, so its options per game are gone.
- The lights keep following light and shadow below 5 km/h, and a pause under 3 seconds no longer flashes the idle theme.
- Night masks are easier to see in Diagnostics and the Car Mask page, with a Mask opacity slider in Diagnostics.
- The Light response page is split into four areas. The options and their values are the same.
- New Govee devices join every lights setup by themselves.

### Optimised

- The mask analysis runs in its own 64-bit helper program: half the time, much less of SimHub's memory and more processor left for the game.
- Less work for the lights: colours are worked out only when something changes, and WLED and SyncLight get fewer messages.

### Fixed

- Lights lagging or stopping for many seconds in races while SimHub was busy.
- Recalibrate staying at "Learning a new mask" for good, or showing the idle theme for a few seconds.
- Govee Direct holding up SimHub when the lights changed between the theme and the cockpit, or keeping its port after closing.
- Painted cockpit parts not found when they fill much of the view, such as in the Porsche 963 on triple screens.
- Mask recordings of triple screens stopping after about 10 seconds.
- A rare SimHub crash with a slow SyncLight USB controller, and a rare clash when changing a setting while driving.
- Updates no longer use PowerShell to remove the previous plugin file.

### Other

- The mask history is now in Documents\CockpitAmbientLight\Masks. It is moved there by itself.

## 1.25.1 — 2026-12-07

### Optimised

- Without a SimHub licence, the lights now follow light and shadow as quickly as with one: they update with every captured frame (about 30 a second, the limit of SimHub's screen capture) instead of 10 times a second, while driving and while parked.

## 1.25.0 — 2026-12-06

### New

- The plugin and its Guide in 18 languages, following SimHub or Windows. Translations can be corrected from the sidebar.
- Guided first setup, and a Setup check on Home that shows what needs fixing.
- Car Mask page: the last 10 masks of each car, each with a picture of the game. Lock the best one, or fix it in the new mask editor.
- Headlights from behind (off by default): at night, your cockpit lights up as a car closes in from behind.
- Seven new effects: Gap behind, Impact, Best lap, Position gained / lost, DRS, Lap invalid and Sectors. Each racing flag can have its own colour, and the black flag is supported.
- Dark mode can use the colour of the car's own cabin night light.
- New Upper cockpit zones, and Track ambience zones for the left window, windscreen and right window.
- Optional Painted cockpit parts (Light response): brightly painted parts such as yellow headrests no longer tint the lights.
- Elgato Key Light and Light Strip support.
- Adalight can work without SimHub Ambient Lights (experimental).
- Search for any setting from the sidebar.

### Improved

- Cockpit detection is more accurate, and the lights react as soon as you start driving a new car.
- A change of FOV or seat position is noticed, also at night, and the mask is learned again for the new view.
- Recalibrate keeps the current mask in use until the new one is ready, and at night it keeps the mask learned by day.
- Le Mans Ultimate and rFactor 2 share one mask per car model across teams and liveries.
- Night detection works in more games, including F1 26, Assetto Corsa Rally and Gran Turismo 7. The last two need SimHub 9.13.9 or later.
- Govee: faster start, support for the Gaming Light Kit G1 and Gaming Light Strip G1, and a segment count you can set on Glide kits and models Govee does not list.
- Philips Hue: optional mode for brighter colours in Direct V2.
- SyncLight: richer colours.
- Response smoothing at 0% is now instant: lights follow light and shadow on the next frame. Values from 50% up are unchanged.
- New games start with the lights you already set up, and Lights setup shows only the light types you have.

### Optimised

- Screen capture and light output run apart from SimHub's game data updates, for smoother lights and less load on SimHub.
- Lighter on older PCs: cockpit analysis gives the game the processor first and does less work per frame.
- Smaller plugin: the cockpit detection files (about 60 MB) are downloaded once in the background.
- More reliable updates, also when GitHub is slow, busy or its certificate is rejected by Windows.

### Fixed

- Some Govee lights freezing and restarting while driving.
- SyncLight lights sometimes staying on after closing SimHub.
- Lights dropping out for a moment in Forza.
- Night detection in AMS2 taking tunnels and garages for night.
- Saving settings could briefly hold up the plugin while driving.
- A Nitro warning at startup when SimHub devices were not ready yet.
- The license server status flickering between "checking" and online.

## 1.24.6 — 2026-11-15

- Fixed an issue that could leave SimHub stuck on “Loading Cockpit Auto Ambient Light UI…” during startup.
- Fixed a potential freeze when switching Philips Hue modes or changing light selections.

## 1.24.5 — 2026-11-13

- When an automatic update is ready, a notice offers Update and restart now or When I close SimHub. Choosing later keeps the session running and activates the new version on the next start, with a reminder on Home and Updates.
- Direct Hue V2, Govee Direct LAN, WLED and SyncLight can now work with SimHub Ambient Lights completely disabled. Native light outputs still need Ambient Lights.
- Existing capture monitors, light settings and themes are preserved. When Ambient Lights is unavailable, a prepared Direct Hue V2 or Govee Direct LAN setup can be used automatically while keeping the saved Native preference.
- Home shows when CAAL is operating without Ambient Lights. Setup warnings only appear for configured hardware, and opening setup keeps the selected mode unchanged.
- Govee Direct LAN can be retried without returning to unavailable native output, and no longer starts automatically when no devices have been added.
- Automatic update test: this release can be received through automatic updates from version 1.24.4. It becomes active after the next SimHub restart.

## 1.24.4 — 2026-11-13

- Fixed screen capture being lost after updating to SimHub 9.13.4 or later, which stops Ambient Lights capture when no native lighting devices are enabled.
- Added automatic updates, enabled by default. New versions take effect the next time SimHub is restarted.
- Added an Updates page to view changelogs and install other versions. Installing an older version pauses automatic updates until re-enabled.

## 1.24.3 — 2026-11-01

### Controller integrations

- Added a persistent **Don't ask again** choice and a Controllers-page switch for missing integration offers during SimHub startup. Installed integrations continue to receive automatic update checks, and manual installation remains available.
- Stream Deck versions older than the integration's 6.9 minimum are now reported as incompatible instead of receiving a package they cannot install.
- First-time Stream Deck installation now waits for and validates the installed plugin before installing the shared bridge or restarting SimHub, so a rejected package is no longer treated as success.

### SyncLight / DX Light USB controllers

- Marked this integration as experimental: the current 27-inch, 63-LED controller is physically validated, while other compatible controller models and LED layouts still require physical verification.
- Added direct USB support for compatible addressable LED controllers, with automatic detection and reconnection and controller-reported product identity, UUID, firmware, display size and LED count.
- Added global virtual LED-zone layouts and per-profile Ambient, Fixed or Disabled zone behaviour across cockpit output, fixed theme colours, Streaming, dark mode, effects and previews.
- Animation layers now treat each SyncLight controller as one individual-LED strip in its native controller order and automatically preserve cockpit-selected ranges while driving.
- Ordered animations now offer **Reverse LEDs** per assigned Nitro strip or SyncLight controller, without changing hardware zones or cockpit routing.
- Migrates existing SyncLight animation assignments from separate virtual-zone rows to one full-controller row, preventing saved USB lights from disappearing from "Lights in this layer" after the individual-LED animation upgrade.
- Added connection status, Rename and targeted red Identify without blacking out the rest of the strip. The controller runs at full hardware brightness while user controls remain percentage-based.
- Added automatic RGB channel-order selection for known controller product IDs, with a manual override for other layouts.
- Detects conflicting SyncLight / DX Light applications, reports the owning process and PID where available, and can close the application and retry.

### Direct-output shutdown state

- Added a per-controller **When plugin stops** choice for SyncLight USB: Turn off, Fixed color and Keep last color.
- Added a per-box **When plugin stops** choice for Nitro: Restore SimHub profile, Turn off and Fixed color.
- Shutdown states are applied on deliberate output release and normal SimHub shutdown.

### Hardware connection status

- Unified WLED, SyncLight USB and Nitro status colours and added a visible legend on Hardware.
- Grey now means disabled or unavailable, blue discovered, yellow checking or reconnecting, orange a configuration warning, red offline/busy/error and green connected.
- Added written state labels and actionable tooltips so connection status does not rely on colour alone.
- Changing one WLED device now preserves every other device's last connection state and limits the immediate status/brightness refresh to the device that changed.
- Replaced the SyncLight Home-row Wi-Fi hotspot glyph with the correct USB symbol.

### Themes

- Added Reorder with a drag-and-drop theme list in a custom dialog. A translucent theme preview follows the cursor and a line marks the drop position. Save applies the order to all theme selectors and Previous/Next while preserving each theme and the Idle, Hold idle and VR selections.
- Added Add theme and Delete theme with a custom confirmation dialog. Existing themes and selections are preserved; Previous/Next cycles only the remaining themes. Deleting a theme used by Idle, Hold idle or VR shows its replacement before confirmation.
- Hold idle can use a separate saved theme. The default, Same as idle theme, preserves existing settings and follows the normal idle selection.
- Renamed Output themes to Theme editor and its theme selector to Theme. Updated the built-in Guide.

### Govee Direct LAN

- Added more detailed LAN discovery, firmware and packet diagnostics to help distinguish missing replies, invalid packets and network configuration issues.
- Improved discovery handling when a device reports a missing or stale IP address.
- Port-conflict status now identifies the process using UDP 4002 where possible and offers recovery actions for external applications, while keeping SimHub-owned conflicts separate.

### LED animations

- Corrected ordered strip animation handling and animation-layer refreshes for individual LEDs.

### Advanced smoothing

- Added optional independent Brightening, Darkening and Colour smoothing controls in Light response, all using the existing 0–100% response scale.
- First use inherits the profile's current smoothing. Normal response and existing profiles stay unchanged when advanced smoothing is off; saved advanced values are retained when switching modes and included in profile copying, import and export.
- Email-code requests now wait up to 60 seconds, reducing false timeout messages when activation or recovery emails take longer to send.

## 1.24.1 — 2026-10-26

### Version selection

- Choose a published stable GitHub release directly in About or the standalone installer, including older versions. View its release date and changelog before installing or reinstalling that exact version.
- Downloads are validated before installation. Installation does not reset settings or keep local version backups; older releases may not support newer features or their settings.
- Added themed version selectors and a confirmation dialog using the plugin's current accent colour, with readable text in the selected version and dropdown list. Updated the built-in Guide.

## 1.24.0 — 2026-10-25

### Music mode

- Added music-reactive lighting while idle, with movement based on the cockpit zones assigned to your lights.
- Choose Auto, Ambient, Pulse, Flow, Chase, Mirror, Spectrum or Classic.
- Use automatic colours, preset palettes or your own custom palette.
- Select participating lights and adjust Music brightness independently, with live preview. Other lights keep their normal idle output.
- Automatic audio-output detection supports virtual mixer channels, with manual device selection available.
- Added filtering for Windows system sounds and short alerts, automatic audio recovery and diagnostics.
- Added Home status, bindings and Music power, style, colours and brightness controls across Stream Deck, Stream Dock and Ulanzi.

### Automatic Dark mode

- Added a configurable night schedule using supported games’ session time.
- Optional experimental visual detection is available per game, with configurable night/day confirmation delays.
- Automatic and Manual control support local, Lovely or DNR colours. Follow Lovely/DNR uses that plugin’s state and colour, with a local colour fallback.
- Manual bindings take priority, with a Resume source button to return to automatic or external control.
- New settings default to Automatic control and local colour; existing preferences are preserved.

### Nitro Concepts IMMERSION LED — experimental

- Added hardware setup, zone editing, Identify, cockpit lighting, themes, per-LED animations, effects and previews.
- Integrated Nitro zones into Lights setup and Streaming mode.

### Triple-monitor Mid zones

- Added optional Mid zones independently for the left, centre and right monitors.
- Disabled by default, with an adaptive zone map and existing configurations preserved.

### License recovery

- Added email-confirmed activation recovery after reinstalling Windows or replacing a PC.
- Recognized reinstalls do not consume a transfer; replacement affects only the selected slot.

### Other improvements

- Added the Engine start **Voltage dip** style, up to ten repetitions and finer timing controls.
- Improved Philips Hue Direct V2 reliability, WLED output and telemetry-based effects.
- Home now shows only online equipment.
- Added a visible choice when another ambient-light plugin conflicts with CAAL, without requiring a SimHub restart.
- Improved brightness previews, controller feedback, update reliability and the built-in Guide.
- Surface colour protection is now off by default for new settings; saved preferences are preserved.

## 1.23.0 - 2026-10-17

- Separated captured colour from night-time bright-point rejection and exposure. Dashboard highlights remain limited for brightness without suppressing their colour contributions.
- Reworked Surface colour protection to preserve plausible cool, neutral and warm whites, followed by Colour amount and Colour warmth in one shared pipeline.
- Renamed Sun warmth to Colour warmth (with the old name shown in the interface and saved values retained), with stronger warming that also works in bright scenes.
- Preserved RGB channel ratios during brightness boost, lamp gamma and output-range adjustments instead of whitening colours through per-channel clipping.

## 1.22.1 - 2026-08-15

- Added a Surface colour protection toggle to each Global or per-game Light response profile. Protection remains enabled by default; turning it off preserves the captured colours for All, cockpit zones and Track ambience without changing their brightness response.

## 1.22.0 - 2026-07-31

### Govee Direct LAN

- Fixed compatibility with Govee lights using newer firmware that SimHub can no longer detect reliably.
- Added Direct LAN support so the plugin can discover and connect directly to compatible Govee lights.
- Added device scanning, Identify, segment support and automatic hand-off between Native and Direct LAN output.

### Streaming mode and global controls

- Added a global Streaming mode with its own complete driving endpoint profile. Selected endpoints follow cockpit zones; unselected endpoints keep fixed output or the current theme's Driving unselected animations.
- Added optional OBS WebSocket automation that activates Streaming mode only while OBS is actually live.
- Added Streaming mode, idle-brightness and driving-brightness actions to SimHub bindings, Control Mapper, Control Bridge, Elgato Stream Deck, Stream Dock / MiraBox and Ulanzi, including live state and encoder support.
- Added one global Driving brightness control on Home, shared by normal and Streaming driving output and independent from the selected per-game or Global profile.
- Removed the Logitech / Loupedeck integration because its controller actions could not be maintained reliably across the supported hardware and software.

### Hardware, profiles and interface

- Separated global physical Hardware configuration from per-game Lights setup behaviour. Devices, backends and physical LED layouts remain global, while endpoint selection, cockpit routing, fixed output, dark mode and alert permissions remain profile-based.
- Kept available hardware endpoints consistent across normal profiles, Streaming and themes without duplicating physical configuration per game.
- Added Select all and Unselect all controls to endpoint groups and improved the organisation of native and Direct LAN Govee device cards.
- Updated profile names, navigation labels, the built-in Guide and public documentation to match the current interface.

### Racing flags and capture reliability

- Added a recommended Driver's zone trigger for yellow flags. It uses player-local or current-sector telemetry where supported and falls back to SimHub's standard yellow signal; All reported yellows keeps the previous behaviour.
- Added recovery for stalled SimHub Ambient Lights capture and safer output restart handling without clearing learned cockpit masks or plugin settings.

## 1.21.2 - 2026-07-27

- Stopped controller integration updates from targeting software that is not installed. Residual plugin files and configuration folders left behind by Stream Deck, Stream Dock, Ulanzi Studio or Logitech / Loupedeck no longer trigger downloads, installers or file-association prompts during SimHub startup.
- Revalidate the corresponding controller application immediately before installation, so an application removed after the update check is safely skipped too.

## 1.21.1 - 2026-07-26

- Fixed Stream Dock not reopening after its integration was installed or updated. The updater now resolves the application from the running process or its standard install locations, starts it from its own working directory and confirms that it is running; rollback uses the same verified restart path.
- Made controller integration checks read the public `component-versions.json` release asset directly and download known assets through GitHub's `releases/latest/download` URLs, avoiding unauthenticated GitHub Releases API rate limits.

## 1.21.0 - 2026-07-26

### Cockpit response, Track ambience and colour

- Replaced the old cascading adaptive-exposure windows with stable per-zone brightness controllers. Steady daylight no longer makes the exposure range close and fade the lights, while rapid mask changes through trees, tunnels and track lighting still drive immediate transitions according to Response smoothing.
- Renamed Light sensitivity to **Brightness boost** and clarified that it controls cockpit-zone gain, not transition speed. The same mask percentage now has a stable relationship with output while the controller still adapts to the usable brightness range of each zone.
- Added **Track ambience**, an optional independent lamp zone learned from moving track/world areas across the full capture. It works as one zone on single or triple screens, normally excludes the cockpit, combines several screen regions so one bright or dark area cannot dominate, uses its own fixed response curve and has an independent Track ambience boost.
- Added Track ambience learning and output diagnostics, plus a compact amber full-capture map on the Lights tab that clearly separates it from the combined cockpit **All** zone.
- Unified natural-illumination colour filtering across All, every cockpit zone and Track ambience. Coloured surfaces such as grass, walls, kerbs, dashboards and cockpit materials are pulled towards neutral light without changing brightness, while spatially supported warm sunlight is preserved.
- Hardened frame capture hand-off and Track ambience learning for day and night so temporary capture contention, dark scenery or a limited set of active screen regions no longer leaves the new zone unnecessarily unavailable.

### Controller integrations

- Added the **Controllers** tab and Bruno Silva SimHub Control Bridge integration for Elgato Stream Deck, Stream Dock / MiraBox, Ulanzi Studio and Logitech / Loupedeck. Stream Dock, Ulanzi and Logitech / Loupedeck support remains experimental until validated on physical hardware.
- Added ready-made controller actions for plugin power, selecting or displaying the current idle theme, previous/next theme, idle brightness, dark mode, idle hold, car-mask reset, output reset and low-fuel acknowledgement, with live names, percentages and on/off state.
- Added encoder support where the controller provides it: rotate to change idle theme or brightness, with fine brightness adjustment while held. Stream Deck + receives native dial/touch-strip feedback.
- Added per-action text sizing where supported, automatic icons and plugin-specific action groups so users do not need to prepare images or manually create commands.
- Added guided installation and component updates from inside Cockpit Auto Ambient Light. Controller-only updates restart the relevant controller software where possible; shared bridge updates always request permission before restarting SimHub.

### Light ownership and physical strip layouts

- Made how the Adalight and WLED strips are split into zones — the zone count, each zone's LED range and its name — shared by every game instead of stored per game. That split describes where the strip is physically mounted, so keeping a separate copy per game only meant re-drawing the same ranges for every sim. What each zone then does (cockpit zone, fixed colour, excluded, brightness limits, alerts, dark mode) still follows the per-game or Default device profile as before. On upgrade the split is taken from the Default profile, which is both the template new games are created from and what the Default profile mode already used; if it was never set up, the first configured game profile is used instead, and the plugin log records which one it adopted.
- Added an "Excluded lights" list: lights picked there are left entirely to the user's own SimHub effects. Every endpoint the plugin reached through the SimHub effects profile was written on every frame, and lights that were not selected for cockpit tracking were held at an opaque colour, so a light driven by the user's own effects container (for example from a Stream Deck script) was overwritten by the plugin. Excluded lights now receive a fully transparent colour instead, so whatever the user's own effects put on them comes through, and they are hidden from cockpit zones, themes, animation layers and alerts. The list is global rather than per game, and the light's other settings are kept, so removing it from the list restores its previous setup. WLED and Hue V2 direct lights are not listed because they are driven over the network and never reach the effects profile.
- Made Adalight LEDs outside every zone stay untouched when the outside brightness is 0%, instead of being held at opaque black, leaving them free for the user's own effects. Setups with an outside brightness above 0 are unchanged.
- Renamed the Adalight zone output mode "Disabled" to "Excluded" and made it write those LEDs fully transparent. It previously skipped the zone, which left its LEDs showing the outside-zone colour, so a zone switched off to free its LEDs stayed lit whenever an outside colour was set — and the LED range map showed them as free while the plugin was still painting them. Adalight zones can also be excluded on the new Excluded lights tab, which frees them on every game rather than only the current one; a zone excluded that way stays visible but locked on the Lights tab so the LED range it covers is still readable. WLED zones keep the name "Disabled" and their previous behaviour, because WLED is driven directly over the network and has no SimHub effect underneath to reveal.

### Brightness ranges, WLED and fixes

- Added a single navigable message centre for simultaneous plugin notices. Users can move between unread messages, mark only the current message or all of them as read, or close the window and keep the remaining notices for the next SimHub session.
- Fixed the plugin's effects containers accumulating as duplicates in a SimHub profile across sessions. The plugin injects a base-layer container (and an Adalight-zones container) into the active effects profile and removed it by object reference on shutdown; if a crash or a mid-session SimHub save persisted it, the next launch created a fresh container that never matched the stale copy, leaving a new duplicate each such session. The plugin now removes any leftover copies of its own containers (matched by their description) before placing the current one.

- Reworked WLED colour rendering around a single tone curve (the WLED firmware's default 2.2 gamma with a linear toe) applied to every frame the plugin sends. Previously themes/idle went out through a 2.8 gamma, live driving went out linear and previews got neither, so the same colour rendered differently per path: mid colours washed out while driving (WLED never gamma-corrects realtime UDP, only colours set on the device itself) and the brightness previews looked wrong. Colours now match the device's own picker while driving, and dim moving content stays on the linear part of the curve, so the low-brightness flicker and red/green colour shifts that gamma used to cause at night cannot return.
- Made the WLED per-zone brightness range map output duty directly, after the tone curve: a zone minimum now sits at exactly the value set and the light responds immediately as the cockpit brightens (before, the floor rendered well below the set value and the rise out of it felt stuck), and the zone brightness preview shows exactly what the range produces while driving.
- Restored the per-light minimum output brightness, alongside the existing maximum and luminosity gamma. It raises the bottom of the cockpit/dynamic output range for lights that only become visible above a certain level, such as diffused or softbox fixtures, and it lives under "Advanced & effects" so it stays out of the way. Left at 0 (the default) nothing changes. Adalight and WLED zones keep their maximum and gamma only for now.
- Made a dark scene drive each light to the bottom of its own output range instead of always to black, so the Dark Cutoff no longer overrides a light's configured minimum. With the default minimum of 0 the bottom is still black, so lights without a minimum behave exactly as before.
- Kept a light with a minimum lit through a fully black cockpit, where it previously dropped out: such a scene now holds the light at its minimum in a neutral tone, since a black signal carries no colour to follow. Lights with no minimum still go fully dark, and no light is ever lit while the plugin is not driving it.
- Fixed the Dark Cutoff judging darkness from a light's already-limited output rather than from the cockpit signal, which made two lights in the same zone cut out at different scene brightness purely because their maximums differed. Only affects setups with a Dark Cutoff above 0 and a maximum below 100%.
- Added live brightness previews while dragging lamp and strip-zone controls.

## 1.20.0 - 2026-07-07

- Added WLED as a direct network output: WLED controllers (ESP8266/ESP32) are driven over realtime UDP (DRGB/DRGBW), independent of SimHub Ambient Lights, with no Adalight, app, cloud or Effects index.
- Added WLED device discovery by IP or `wled-xxxx.local`, plus a Scan that uses mDNS with a local subnet fallback (and a retry) so it still finds devices on networks that block mDNS, showing a pick list of what it found.
- Added WLED virtual zones mapped to LED ranges (cockpit zone, fixed colour or disabled), an outside-zone colour, per-zone alert effects, and WLED zones as fixed-output theme endpoints.
- Added per-device WLED controls: editable/auto-unique names, Identify, Open web page, LED count and realtime UDP port.
- Gamma-corrected WLED colour automatically to match the other outputs and the WLED colour picker: a fixed 2.8 curve for idle, themes and the dark-mode base, and a linear curve while driving to avoid low-brightness flicker, plus the same per-zone luminosity gamma control as Adalight.
- Made WLED behave like the other outputs across all states: cockpit while driving, idle otherwise (including while the mask is still learning), and off when output is disabled.
- Made the alert-effect previews drive WLED zones, not only Hue and Adalight.
- Made WLED consistent with the other output types: the master enable and per-device zone routing are saved per game (honouring the global all-games profile mode and Copy device profile), while the device hardware and its Enabled switch stay global.
- Redesigned the plugin interface, and moved license activation and status into their own License tab with the API status shown in the top bar.
- Added colour palettes to animation layers: a layer can cycle or randomise through a palette of colours over time or along the lights, instead of only fixed colours.
- Added a global (all-games) profile mode so devices and light response can be shared across every game instead of kept per game, alongside the existing per-game and Copy profile options.

## 1.17.1 - 2026-06-23

- Added a short trial lease renewal grace period so idle animations do not flash back to static base colours during transient refresh gaps.
- Hardened Direct Hue V2 frame output so duplicate logical endpoints resolve to one colour per Entertainment channel.
- Kept Direct Hue V2 unselected/base output from competing with selected endpoints that share the same physical channel.
- Fixed Direct Hue V2 segment labels so multi-segment lights show Segment 1 as well as later segments.
- Removed the incorrect optional deploy copy path for `SimHub\Plugins`; SimHub plugin DLL deployment uses the SimHub root folder.

## 1.17.0 - 2026-06-23

- Added ten fixed-output theme slots for idle, manual idle hold and VR output.
- Added independent theme-layer scopes for idle animation layers and driving unselected lights.
- Added driving unselected light animations so lights that are not selected for cockpit output can still animate while driving.
- Kept selected cockpit-output lights out of driving unselected layers automatically, with ignored lights shown in the layer list.
- Added live preview support for the selected theme-layer scope while editing.
- Added theme layer ordering controls and clearer row headers for order-based and position-based animations.
- Simplified theme layer endpoint rows by removing bridge/IP/channel detail from assigned layer lists.
- Added Identify buttons in assigned and available theme layer light lists.
- Kept saved animation layers intact when activation is required, while applying only static theme base output until activated.
- Expanded the animation effect list with Sparkle breath, Comet sweep, Scanner sweep, Mirror pulse, Side alert, Aurora wave and Police.
- Reworked overlapping/unclear effects: Sweep fill now replaces Wipe, Center out and Edge in cover middle/edge motion, and Mirror sweep combines both directions.
- Changed layer speed to milliseconds, from 50 ms to 10000 ms.
- Improved effect brightness handling so effects can reach the configured brightness.
- Added optional second-colour support where useful and effect-specific labels for clearer setup.
- Reworked Police into a two-colour emergency pattern with split bursts, ping-pong, in/out and full-sync strobe phases.
- Updated the plugin guide and public README for the current Themes workflow and animation setup.
- Fixed per-game device profile persistence when changing selected lights before live telemetry starts.
