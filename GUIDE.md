# Cockpit Auto Ambient Light Guide

This guide mirrors the built-in plugin Guide. Use the Guide tab in SimHub for the same instructions.

## What the plugin does

Cockpit Auto Ambient Light watches the screen, learns the stable cockpit area, and drives selected lights and LED zones from the cockpit brightness and colour. Outputs include SimHub Ambient Lights, direct network devices, compatible SyncLight / DX Light USB controllers and Nitro's dedicated Telemetry LEDs profile.

The goal is to make physical cockpit lights react to sun, shadow and night lighting inside the car. The plugin owns the lights it drives, and its built-in alert effects can override cockpit and dark-mode output per lamp. For native Ambient Lights, hand a light back to your own effects through the Excluded lights tab. Nitro is different: its dedicated profile is exclusively controlled while the box is enabled on Hardware; disable that box to release control.

Alert effects can also be assigned to unticked endpoints. That lets some lights follow the cockpit while other lights stay effects-only.

The plugin captures the screen itself and uses SimHub's capture only as a fallback. While it is on, the Light mode of SimHub Ambient Lights is set to Effects only. Hue Direct V2, Govee Direct LAN, WLED and SyncLight USB work with Ambient Lights disabled. Nitro needs SimHub Devices. Ambient Lights is needed only for native light outputs.

If Ambient Lights is disabled, a prepared Hue Direct V2 or Govee Direct LAN setup can be used automatically. Home and Hardware show the active backend or offer Configure Direct when pairing, devices or matching assignments are missing. Your saved Native preference, existing assignments, themes and capture monitors are kept. Saved Direct serial Adalight controllers are used the same way. Bluetooth native output still requires Ambient Lights. Retry on Hardware keeps an automatic Direct LAN setup available if it could not start.

Home keeps an informational status visible while operating without Ambient Lights. Setup warnings apply only to configured hardware. Configure Direct opens the matching Hardware section without changing your saved backend; select Direct there to begin setup.

Native SimHub Ambient Lights is still the default device source. Configure and enable Hue V1, Govee, Bluetooth and Adalight devices in SimHub Ambient Lights first, then pick which endpoints this plugin should control.

Direct Hue V2 pairs directly with the Hue bridge, including Bridge Pro installations that expose the same local Hue API, discovers Hue V2 Entertainment lights and gradient segments, and sends output through Hue Entertainment sync instead of SimHub's native Hue V1 output.

Govee Direct LAN also bypasses SimHub output. It discovers and drives chosen LAN Control devices itself, and automatically disables their native SimHub entries to prevent UDP conflicts. Because there is no SimHub effect underneath, Direct LAN lights are not offered on the Excluded lights tab.

WLED is another direct path. WLED network LED controllers (ESP8266/ESP32) are driven straight over your local network using WLED's realtime UDP protocol, without SimHub Adalight, an app, the cloud or a SimHub Effects index. You add them on the Hardware tab by IP or by scanning, then split each controller into zones the same way as Adalight.

Nitro Concepts IMMERSION LED (experimental) uses the box installed under SimHub Devices, not Ambient Lights. SimHub handles USB, serial binding and LED count; this plugin sends colour and brightness through the box's selected Telemetry LEDs profile. Configure its two strips and physical zones on Hardware.

USB addressable LEDs (SyncLight / DX Light, experimental) are driven straight over USB by the plugin, without SimHub Ambient Lights, an Effects index or the vendor app. Controllers are found and reconnected automatically and report their own LED count; split each one into zones on Hardware, the same way as WLED.

Each native lamp or segment needs its own position (Effects index) in SimHub Ambient Lights. SimHub starts every new light at position 1, and lights on the same position always show the same colour and brightness, so they appear to ignore their cockpit zone or alert assignment. Home's Setup check and Lights setup name the lights that share a position; Make positions unique gives each its own after you confirm the list of changes. Direct network devices and Nitro do not use Ambient Lights positions.

Each output type on the Lights setup tab has its own Enabled / Disabled for this profile switch. Turning a type off disables its driving output without deleting saved selections, zones, brightness limits, fixed outputs or alert permissions. Nitro keeps its dedicated profile opaque and black rather than handing it to other effects. Global themes use enabled hardware independently of these driving-profile switches.

## First setup

A new install opens First setup by itself. It takes you through the pages below in 5 steps: monitors, profiles and layout, lights and modes, which lights follow the cockpit, and done. Run first setup on Home starts it again at any time. The list below has the same steps in more detail, and the optional ones.

Take the tour, also on Home, shows how to use the plugin and where things are, on the real pages. After an update, What's new shows the new things in the same way. Updates has a button to see them again.

1. Update SimHub to the latest available version before troubleshooting or reporting setup issues. Older builds can expose different Ambient Lights capture, effects or device behaviour.

2. For native output, configure Philips Hue V1, Govee, Bluetooth or Adalight devices in SimHub's Ambient Lights plugin. Check that every lamp or segment has a different Effects index in SimHub Ambient Lights.

3. For Direct Hue V2, open Hardware, select Direct V2, pair the bridge, then choose a Hue Entertainment Area. Hue lights controlled by Direct V2 should not also be active in SimHub's native Hue V1 group at the same time.

4. For Govee Direct LAN, enable LAN Control in Govee Home, close Govee Desktop, open Hardware, select Direct LAN, then use Add devices to scan and choose the devices the plugin should own.

5. On the plugin's Capture page, check Capture monitor and select the screen(s) showing the simulator. The current monitor selection is preserved when upgrading and is saved by CAAL. Direct devices and Nitro do not need Ambient Lights enabled for live cockpit colours.

6. Keep Enable plugin on in Home. On Lights setup, choose the Global output layout: Global for one shared cockpit value, or Cockpit zones / triples for per-light zone routing.

7. Open the Lights setup tab, enable the needed output types for this profile, refresh the list, tick the lights or zones this plugin should control, then adjust their available brightness limits or output ranges if needed. Also choose which alert effects each endpoint accepts, including unticked effects-only lights.

8. For WLED, add each controller on Hardware by IP (for example 192.168.1.50) or with Scan, then set its LED count and physical zones. On Lights setup, enable WLED for this profile and choose what each zone does. Set that device's brightness to 100% in its own WLED web page.

9. For Nitro, first add and enable the box in SimHub Devices and select its Telemetry LEDs profile. On Hardware, enable the box, name its two strips and define their physical zones. On Lights setup, enable Nitro for this profile and assign the zones to cockpit or fixed output.

10. For SyncLight / DX Light USB, close the vendor SyncLight app and connect the controller. On Hardware it is detected automatically (use Find controllers now only after plugging in new hardware); enable it and split its LEDs into zones. On Lights setup, enable SyncLight USB for this profile and choose what each zone does.

11. Optional: open the Themes tab to create the fixed-output themes used for idle output, manual idle hold and VR output.

12. Optional: open the Effects tab to tune built-in alerts such as flags, spotter, Custom 1, Custom 2, low fuel, redline, pit limiter, engine start, pedals, wheel lock, wheel spin, Gap behind, Impact, Best lap, Position gained / lost, Lap invalid, Sectors and DRS.

13. Start driving in cockpit camera, by day for a car's first drive. The mask and the painted parts are learned automatically while the car moves; in the dark the windows and paint cannot be seen well. Recalibrate this car (Diagnostics → Car mask) is only a fallback if the learned result is clearly wrong.

Home lists online equipment; saved offline devices remain on Hardware. Its Music indicator distinguishes enabled-but-waiting or paused Music from active output. Optional Music setup is under Modes / Music mode; controller packages and ready-made actions are under Controllers.

## License, activation and recovery

This topic covers the trial, lifetime licenses, PC slots, activation, recovery after reinstalling Windows or replacing a PC, transfer limits and offline access. All activation and recovery actions are on the License page.

### Trial access

Cockpit Auto Ambient Light is paid software with an online live-output trial per PC. During the trial, discovery, pairing, setup and output all work normally.

The trial uses short online leases from the activation API. If the internet or API is unavailable, live output keeps running only until the current lease expires; after that, all configuration pages stay available, but live cockpit output and alert effects stop. Selected lights are held on the configured idle theme until the plugin can confirm remaining trial time or is activated.

This license is separate from SimHub's own: a SimHub license does not include Cockpit Auto Ambient Light.

### Activate this PC

Buy lifetime access on the payment page, then enter the same email on the License page. Use Send activation code, check that email inbox, then enter the 6-digit code to activate this PC. The email is locked after activation so the local activation stays tied to the purchase account.

Each purchased license adds a PC slot to your checkout email. Multiple purchases can be used on separate PCs. Recovering one slot does not replace the other PCs on that email.

### Recover a license slot

After reinstalling Windows or replacing a PC, recover your activation on the PC you want to use. You do not need access to the old Windows installation or the previous PC, and you do not need to deactivate it first.

1. Open License and select Recover activation.

2. Enter your purchase email and select Send recovery code. Check that email inbox and its spam or junk folder for the 6-digit recovery code.

3. Enter the code and select Verify code and show slots. Your available slots and their PC names appear after the email is verified.

4. Under Slot to recover, choose the slot for the previous installation or PC you are replacing. Check its name and recovery details, then select Recover selected slot. Only that slot's previous activation is replaced; your other PCs stay activated.

### Reinstallation and transfer limits

Same PC means the hardware was recognized. Recognized reinstalls do not use a transfer, but still require the email code. Running recovery on the same Windows installation while it is already activated renews that activation without using a transfer either.

Different or unrecognized hardware uses the slot's transfer allowance. The default is 7 days between transfers, up to 6 in 12 months per slot, counted over a rolling period. The recovery window shows the current server policy and availability for the selected slot.

If a slot shows Transfer unavailable, check its next available date or contact support for an exception. If the recovery code expires, request a fresh one when Send recovery code becomes available again.

### Offline activation and deactivation

First activation requires the activation API to be online. After that, the plugin keeps a local offline activation and refreshes it automatically online. The default offline validity is 7 days; the purchase remains lifetime. A temporary internet problem does not immediately stop an already activated PC. Reconnect before the displayed validity expires.

The License page shows the current activation status and refreshes it automatically. Use Deactivate this PC to stop using this PC. Deactivation does not reset the slot's transfer limits.

If recovery is unavailable, the wrong email was used, or a transfer needs an exception, use Contact support or Copy support info from the License page, or email bruno.1978@gmail.com.

### Privacy

The plugin asks once whether to share device statistics and car masks; nothing is sent until you answer. Device statistics are the connection and model of each kind of light in use, once a day. Car masks are, for each learned car, one small game image, its mask and the game and car names, used only to improve detection. Change the answers in Maintenance → Privacy.

## Cockpit mask learning

The mask separates the cockpit (dashboard, frame, pillars) from the outside world seen through the windows. It is learned automatically while you drive and stored per game and car, so the next session with that car starts from the saved mask. It is made from three pictures of the driving view; then it is finished and stays until the view changes.

The first time you drive a car, the lights react straight away using the lower part of the view, where the dashboard usually is, until the learned mask is ready after about 15 seconds of driving. Track ambience starts with the learned mask.

Masks are learned by day. In the dark, even on a floodlit track, the windows, the car body and the painted parts cannot be told apart, so a mask learned at night is only temporary: as soon as it is day the car is learned again by itself, as Recalibrate does, and nothing learned at night is kept. A mask learned by day stays at night; only a change of FOV, seat or view makes a new one there. Diagnostics and the Car Mask page show a night mask over a brightened picture with lighter colours, so the car can be made out under it.

If no good mask can be learned, the lights use a basic mask: the parts of the screen that move like the track are the outside, and the rest is the cockpit. Track ambience and the day and night detection work with it, without separate windows. It is not saved on the Car Mask page or shared. If the camera shakes too much for that, only the lower part of the view is used. The setup check on Home says why. The full mask is tried up to 4 times each time you enter the car and replaces the basic one by itself; Recalibrate tries again at once.

In Le Mans Ultimate and rFactor 2 the mask is stored per real car model, so every team and livery of the same car shares one mask instead of learning it again for each entry. Masks already saved for a team are reused for that model.

A stable game plus car change saves the previous mask, loads the new car's stored mask when available, or starts a fresh learn after a short debounce.

### FOV, seat and camera changes

A reference of the camera framing is saved with each mask. If you change FOV, seat position or cockpit view, the plugin notices after about 30 seconds of driving and learns the mask again for the new framing, even after restarting SimHub. Menus, pauses, replays and a camera that moves for a few seconds and comes back do not count as a camera change.

When the car has a locked mask, a mask for the new framing is learned meanwhile, and the locked one comes back as soon as its framing does.

While a new mask is being made, the one in use keeps driving the lights. A finished mask is left alone: the plugin only watches whether the view changes. A change of FOV, seat or view, Recalibrate or a newer version of the mask detection makes a new one; the newer version waits for daylight and never replaces a locked or edited mask.

A mask made while another car is alongside is made once more when the way is clear, in games that tell where the other cars are. Until then the first one drives the lights.

### See the learned mask

Turn on Show mask in Diagnostics → Car mask to see the active mask over the picture it was made from: cockpit in green, the left window in blue, the windscreen in amber, the right window in purple and any other exterior in red. That picture only changes with the mask: a mask made by day keeps its day picture, also at night. A new mask appears there as soon as it is ready.

A mask without a saved picture is shown over the current view until it has one. Mirrors and camera screens are white, or green when they count as cockpit. Mask opacity, next to it, sets how strongly the mask covers the picture. Day and night pictures each keep their own value, also on the Car Mask page.

### Mask model

The plugin looks for a newer mask model on GitHub when SimHub starts and every 6 hours, and downloads it by itself (about 11 MB). Each car is then learned again the next time you drive it by day; until then its mask stays in use. Locked and edited masks are never changed. Diagnostics → Car mask shows the version in use and whether it is the newest.

### Best results

Use a stable cockpit camera while the mask is made. Look-to-apex or head movement and large HUD or overlay elements over the cockpit view can confuse the detection: the view must be the same in all pictures, and what is covered cannot be seen.

### Recalibrate as a fallback

Use Recalibrate this car in Diagnostics → Car mask only when the learned result is clearly wrong. It resets learning for the current car so the detector can learn again while you drive. Do it by day: in the dark the windows cannot be told apart from the cockpit, so a recalibration with the same camera framing keeps the mask learned with light, and Diagnostics says so. Normal setup does not need manual calibration or mask drawing.

Recalibrate also unlocks a locked mask. The earlier masks stay on the Car Mask page.

### Car Mask page: history, lock and editor

Car Mask in the sidebar keeps the last 10 masks of each car, each with an image of the game taken while you drove with it, and works without the game running. Use it only when a car's mask stays wrong, for example mirrors or fenders read as cockpit. Use and lock picks a mask for the car: no automatic correction changes a locked mask, and no painted parts are learned on it. Edit opens the mask over its image: paint each layer with the brush or a rectangle, and the right button puts back the mask as it was. Saving adds the edited mask to the history and locks it; the original stays. Unlock returns the car to automatic learning with the mask in use. Delete removes a mask and its image; the mask in use and the locked one cannot be deleted.

The page opens on the car you are driving, with the mask it uses now, and Car in use goes back to it. Diagnostics → Car mask says whether the car has a locked mask and whether it is the one in use.

The editor can also paint a polygon: click each corner, then the first corner again, double-click or press Enter to fill it. Image brightness only makes a dark image easier to see. The Mirrors and cameras layer marks mirrors and camera screens; Light response decides whether they count.

## Lighting modes

### Global

Every selected lamp follows the combined cockpit signal. This is the safest mode for most rigs.

### Cockpit zones / triples

Wide/triple captures split the learned mask into cockpit zones for multi-light rigs. Single-screen captures use adaptive mask zones instead of raw screen columns. Lamps can follow All, Left outer, Left inner, Center-left, Center-right, Right inner, Right outer, Lower cockpit or its left/center/right subzones, Upper cockpit (the cockpit above Lower cockpit) or its left/center/right subzones, and Track ambience or its left window, windscreen and right window. Left, Center and Right remain available as combined outputs for simpler rigs. Assign lamps to zones on the Lights setup tab.

On triple/wide captures, the Mid zones controls beside the Lights setup map can enable Left mid, Center mid and Right mid independently. They are global and off by default. Off keeps two full-width halves on that monitor; on uses three equal thirds and adds its Mid choice. The map adapts immediately. Existing assignments and learned masks are preserved. If a saved Mid is switched off or used outside triples, it follows the whole corresponding monitor until Mid is available again.

### Captured colour and brightness are separate

One shared detector estimates illumination colour for All, every cockpit zone and Track ambience. Surface colour protection is disabled by default, using the captured mask colour. Enable it in Light response to keep plausible cool, neutral and warm white illumination while suppressing strong material colours. Colour amount controls that colour: 0% removes it and 100% preserves it. Colour warmth applies afterwards: 0% adds no warmth and 100% gives whites a strong warm tone, even in bright scenes or with Colour amount at 0%. Night-time bright-point rejection and exposure calculate brightness separately from colour. RGB channels are scaled together; strong colour or warmth may reach the hardware limit before the requested brightness. These controls do not recolour alerts, output themes, dark mode base colour or fixed outputs. They also apply to Nitro live cockpit output. Brightness boost changes adaptive cockpit gain; Driving brightness scales the final driving output; a zone's Luminosity gamma changes its brightness response. None replaces Colour amount or Colour warmth.

### Painted cockpit parts

Large painted parts, such as the yellow or beige headrests of many prototypes, show their own colour in any light and tint the lights. With Painted cockpit parts on in Light response (off by default, per game), they keep counting for brightness but their colour is replaced by the colour of the rest of the cockpit. They are found per car while driving by day, after 15 seconds to a minute, and saved with its mask: a part must be large and add more colour than the light on the cockpit explains, and a part of a weak colour needs its pair on the other side, as headrests have. Buttons, small trims, grey parts tinted by the sky or a low sun and passing lights are left out. They are learned by day only: at night nothing is learned or dropped, and parts learned by day stay. Show painted parts in Diagnostics marks them in pink, and a line under the mask says whether they are being learned, how far, how many were found, or that it waits for daylight.

### Mirrors and cameras

Only mirrors and camera screens inside the cockpit count here. Those in a window, such as door mirrors, are treated as part of that window and never count as cockpit.

Mirrors and camera screens are found per car with its mask. With Mirrors and cameras on in Light response (off by default, per game), they count as part of the cockpit; off, the cars and scenery passing in them do not change the lights. Show mask in Diagnostics and the Car Mask page show them in white when they are left out and in green when they count.

### Dashboard displays and lights (experimental)

The dashboard displays, lit buttons and warning lights shine by themselves: their light does not come from outside, but it can raise the lights and change their colour, above all at night. With this on, the plugin finds them while you drive and leaves them out, so the lights follow only what falls into the cockpit.

The night decides: what stays lit in the dark is found in about a minute of driving and saved with the car's mask. By day only clearly bright displays are left out, until the first night replaces them. Another FOV, seat or view starts again. Show mask in Diagnostics marks what is left out in yellow.

### Track ambience (optional)

In Cockpit zones / triples mode, Track ambience is an independent lamp zone, not another left/centre/right cockpit split. The amber outline on the Lights map shows its full-capture source; it is selectable in both single-screen and triple-screen layouts. It learns the parts of the full capture that repeatedly change structure while driving, and combines six hidden screen regions so one bright area cannot dominate the result. Learning works progressively by day or night: darkness or temporarily static scenery keeps previous evidence instead of erasing it. Blocks already classified as cockpit are accepted only when stronger repeated motion and nearby support indicate that they are really track scenery. Assign it explicitly to a lamp or LED zone on the Lights setup tab; All never includes it, and leaving it unassigned has no effect on existing cockpit output. Its brightness uses a fixed response curve rather than adaptive exposure. Track ambience boost in Light response controls that curve independently: 0% sends the raw Track mask brightness, 100% keeps the default response, and higher values strengthen it. Its colour follows the same Surface colour protection choice as All and the cockpit zones; it uses the same cool/neutral/warm-white filter and the same Colour amount and Colour warmth controls. Because it only sees pixels, it can still react to headlights, fog, illuminated signs and track floodlights, especially at night.

Track ambience is everything in the learned mask that is not cockpit, windows included. For more localised light, a lamp can instead follow Track ambience left window, Track ambience windscreen or Track ambience right window. The plugin finds them automatically from the mask: the windscreen is the large opening across the middle of the view, and every opening left or right of it (side, vent or quarter windows, mirrors) belongs to that side. Side windows are not always on screen; it depends on the car, your FOV and the screen's aspect ratio. A window that is not visible follows the whole Track ambience, so the lamp never goes dark. Diagnostics → Show mask colours the left window blue, the windscreen amber, the right window purple and any other exterior red. An open car or a single-seater with a halo has no side windows: everything outside is exterior.

### Light response profiles

Brightness boost, Track ambience boost, response smoothing, Surface colour protection, Colour amount, Colour warmth, Dark-mode cockpit blend start, Dark cutoff and Headlights from behind are configured on the Light response page. The current game profile loads from the game selected by SimHub, so these values can be edited before live telemetry starts. When a game is selected for the first time, the plugin creates its Light response profile with the default values in the background. Keep Brightness boost at 100% and smoothing at 50% for the default response. Lower smoothing means a faster, more aggressive response, while higher smoothing slows transitions for trucks, open cockpits or games with rapid shadow changes. Brightness boost controls the adaptive exposure gain of the cockpit zones only, not its response speed. Lower values keep cockpit output closer to the raw mask brightness; higher values make the cockpit lights reach maximum brightness with a lower mask percentage. Track ambience boost is independent: 0% sends raw Track mask brightness, 100% keeps its default fixed-curve response, and higher values strengthen only Track ambience. It never enables adaptive min/max exposure for Track ambience. Response smoothing controls how quickly transitions occur for both outputs. Enable advanced smoothing to set Brightening and Darkening separately under Brightness smoothing, with an independent Colour smoothing slider. All three use the same 0–100% scale: higher values mean slower, smoother response. Brightening controls increases in brightness; Darkening controls decreases. For fast tunnel darkening, lower Darkening. For a smoother return to sunlight, raise Brightening. Colour smoothing independently controls how quickly the colour changes, so a slower colour transition does not require slower brightness response. First use inherits this profile's current Response smoothing; equal values preserve the normal response. The normal slider is saved and disabled while advanced mode is active. Turning advanced mode off restores it without losing the advanced values. Advanced response applies while driving; parked brightness protection is unchanged. The mode and its values are included when copying, importing or exporting a Light response profile. Dark-mode cockpit blend start controls when that game's adaptive cockpit brightness starts layering over the dark-mode base colour. Dark cutoff drops very low cockpit output to the bottom of each light's brightness range: off at a 0% minimum, or its configured minimum otherwise, with a short soft ramp above the cutoff. Mask learning is unchanged by these sliders. Use Copy from on the Light response row to apply another game's response profile, or the Global Light response profile, to the current game only. The confirmation dialog lists the values that will be replaced and Lights setup selections are left unchanged.

### Different brightness and colour by day and at night

Off, the same Brightness and Colour settings count day and night. Switched on, two buttons, Day and Night, choose which values the same controls show and change. The night starts as a copy of the day. The page opens on the values in use now, and the lights take about ten seconds to go from one to the other. Each Light response profile, Global or per game, has its own choice. Night comes from Night detection, or from Dark mode when it is on.

### Headlights from behind

On the Light response page, Headlights from behind lights the cockpit at night as a car closes in from behind, like its headlights reaching into your car. Every light that follows the cockpit gets brighter in its own colour, so it keeps matching the screen, gradually from Starts at up to Max extra light at Full light at, then goes back as the car moves away. A near-black cockpit has no colour to brighten and gets the headlights' white light instead, so it shows even when the cockpit is dark. It never makes a light darker, and never goes above a light's own brightness range maximum. When a light is already strong, the extra light it has no room for turns it whiter, like the headlights themselves. The Dark mode colour is left as it is: a light that only shows Dark mode does not change. Night comes from Night detection, or from Dark mode when it is on; the Night line shows whether it is night now. Distance is measured along the track and cars in the pits are ignored. Only Le Mans Ultimate and rFactor 2 report the other cars' headlights: there, Only if its headlights are on ignores a car with its lights off, and a flash of its lights gives two short bursts at Max extra light while the car is within Starts at. Other games use the distance alone. These settings are part of each game's Light response profile, so it can be on in one game and off in another (for example off in a game that already shows the headlights in the cockpit). For a separate light that signals the car behind, use Gap behind in Effects. Preview works in or out of a game: it shows a dark night cockpit, a car closing in, staying close and leaving, then a flash of its lights when that option is on.

Choose lights sets which lights get it. By default every light that follows the cockpit does. The choice is saved in the Light response profile.

Light only the side the car comes from is off by default. With it on, a car on your right lights the lights on the right and a car on your left the ones on the left, while the centre goes to half. The side is measured against the way you have just driven, so it stays right in bends. A car straight behind or far away lights them all. Each light takes its side from the part of the cockpit it follows; Choose lights can give it another one, for example with two lights that both follow the whole cockpit. A light without a side always lights up, and when no light is on the car's side all of them do. iRacing only tells the side once the car is beside yours, and some games do not tell it at all. The headlights' white light is as warm as Colour warmth makes it.

### Lights setup profiles

Light selections, cockpit zones, cockpit max brightness limits, unselected fixed outputs, per-lamp dark-mode routing and per-lamp alert permissions can be saved per game on the Lights setup tab. Driving brightness is under Output brightness on Home and is shared by every game and Streaming, regardless of the selected profile. Dragging Driving brightness temporarily previews white at the chosen level on enabled, non-excluded outputs, even without a game. Release the slider to save and resume normal output. This preview does not change the Idle master or the idle theme. The current game profile loads from the game selected by SimHub. When a game is selected for the first time, the plugin automatically creates that game's Lights setup profile from the Global settings in the background. With no active game, changes on the Lights setup tab edit those Global settings for future games. This lets truck, car and other simulator layouts use different lamp routing without creating separate settings per vehicle. Use Copy from on the Lights setup row to apply another game's profile, or the Global Lights setup profile, to the current game only. The copy replaces selected endpoints, zones, output ranges, fixed unselected output, dark-mode routing and alert permissions; Light response, global driving brightness and cockpit masks are left unchanged. If Hue backend IDs differ between Native V1 and Direct V2, the plugin translates matching endpoint settings when the current bridge/area map is available.

A new install starts with Global for both Lights setup and Light response: one lights setup and one light response for every game. Switch either to Per game when a game needs its own.

While something is switched off, its options are greyed out and cannot be changed. The first time you choose Global for Light response, it starts as a copy of the game you are in.

One thing is never per game: how the Adalight, WLED, SyncLight USB and Nitro strips are split into zones — the zone count, each zone's LED range and its name. Those describe where the strip is physically mounted, so they are configured on Hardware, shared by every game and by both profile modes, and copying a Lights setup profile does not change them. Everything each zone then does is part of the profile as usual.

### Output type switches

Hue, Govee, Bluetooth, Adalight, WLED, SyncLight USB and Nitro each have an Enabled / Disabled for this profile switch on the Lights setup tab. Disabling one type stops its driving output in the current Lights setup profile, but keeps all saved selections and tuning. Re-enable it later to restore the same routing. Disabling Hue also releases Direct Hue V2 Entertainment sync and restores the matching SimHub native Hue group if this plugin had disabled it. Nitro instead keeps the dedicated profile black while disabled for driving; its Hardware Enable device switch releases plugin ownership. These profile switches do not remove enabled hardware from global themes.

### Hardware connection status

Hardware uses one status convention for direct controllers and Nitro boxes. Grey means disabled or that no current state is available; blue means discovered but not configured; yellow means checking, connecting or reconnecting; orange means a configuration warning; red means a configured device is offline, busy or in error; and green means connected or reachable.

Colour is never the only indication. Every device card also shows a written state, while the status-dot tooltip gives details and a recommended action. WLED changes from yellow Checking to green Reachable, orange for a firmware or LED-count warning, or red when its web API gives no answer. Nitro is grey when disabled in SimHub, orange for a layout warning and red when disconnected. SyncLight is blue when first discovered, yellow while reconnecting, red when unplugged, occupied by another application or in error, and grey only when disabled.

### Setup check

Home shows a Setup check block only while the plugin can confirm something to fix: a screen chosen for capture that is not connected (for example after turning NVIDIA Surround on or off), screen capture that delivers no picture for several seconds while the lights need it, a SyncLight controller that is unplugged or in use by another app, a Nitro box disabled in SimHub or disconnected, an Elgato light offline, a WLED device that missed two status checks in a row, a Hue entertainment area that is not streaming or not paired, and the Govee LAN port in use by another app. Each line says what is wrong and what to do; its button closes the other app or opens the page where it is fixed. Notes in blue are not problems: they say when the cockpit of the car is still being learned, or was learned at night.

It also names lights that share a SimHub Ambient Lights position, and warns when no light of a type follows the cockpit in a lights setup, so those lights only show alerts and fixed colours. Press GOT IT when that is on purpose.

### Philips Hue backends

Native V1 uses SimHub Ambient Lights as the Hue backend. Configure the Hue bridge and entertainment group in SimHub, then select the Hue endpoints in this plugin. This is the safest default path and behaves like other SimHub Ambient Lights devices.

Direct V2 uses this plugin's saved Hue bridge pairing and selected Hue Entertainment Area. It discovers Hue V2 lights directly and sends identify, previews, idle output, cockpit output and built-in alert effects through Hue Entertainment sync. Bridge discovery uses Hue cloud discovery, Hue mDNS discovery and local HTTPS probing, so normal Hue bridges and Bridge Pro setups can be found when they expose the same local Hue API. A Hue bridge only allows one Entertainment sync owner at a time, so the matching SimHub native Hue group is disabled while Direct V2 owns it and restored when Direct V2 is released, disabled or forgotten.

Direct V2 can only control lights and channels that belong to the selected Hue Entertainment Area. If a light is on the bridge but not in that area, it will not appear as a controllable endpoint here. Disabled Direct V2 areas stay saved, but their endpoints are not used by Identify, themes or live output until that area is enabled again.

Native V1 and Direct V2 can expose the same physical Hue lights with different names and endpoint IDs. V1 usually follows SimHub's group order, while Direct V2 uses Hue's real light names and Entertainment channel IDs. The plugin copies matching theme and device settings when a safe V1/V2 map is available, but switching backend can still require reviewing Themes.

XY + brightness colour mode (Direct V2 only, off by default) sends colour and brightness separately instead of RGB, so coloured light is brighter. Its Brightness boost raises dim colours further. Hue Entertainment sync has its own maximum brightness: while syncing, Hue lights cannot reach the full brightness they have in the Hue app, especially on whites and greys. That limit is set by Hue, not by the plugin.

Use Resync if the Hue app or SimHub native Hue takes over the same Entertainment Area. Use Forget Direct V2 bridge to remove only this plugin's saved Hue pairing and return to SimHub native Hue V1. Forget does not delete anything from the Hue bridge itself.

### Hue gradient lights

Hue V2 gradient-capable lights are represented by their Entertainment channels. A gradient strip can therefore appear as multiple segment rows in Direct V2, and each segment can have its own cockpit zone, max brightness limit, dark-mode permission and alert permissions. Identify and output also target the selected segment/channel instead of treating the whole gradient light as one lamp when the bridge exposes separate channels.

The supported Hue Play gradient light tube model is corrected automatically to 2+2+2 when its six segment references are reported as uneven groups across three channels. Recovery is automatic if that corrected mapping is lost; your original Entertainment Area is preserved. Other gradient models keep the channels they expose. Segment references are not separate physical lamps. Identify flashes the chosen Direct V2 endpoint without blacking out the others.

### Cockpit max brightness limit

Cockpit max brightness is configured on the Lights setup tab and applies only to cockpit/dynamic output. It caps brightness but does not force lamps to stay on. Idle and VR output use themes edited on the Themes tab. Built-in alert effects use the Alert brightness control from the Effects tab. These limits are part of the current game's Lights setup profile. Philips Hue rows, Direct V2 segment rows and Bluetooth rows use their own cockpit max limit per endpoint; Govee rows share one cockpit max limit per device group while each segment still keeps its own zone selection.

### Unselected lamps

Available lights or zones not ticked for live cockpit output can use their own fixed colour and brightness on the Lights setup tab. 0% brightness keeps that unticked endpoint dark. Unticked endpoints can still accept built-in alert effects, so you can reserve lamps for alerts only. These choices are saved per game. To leave an endpoint to your own SimHub effects instead of holding it at a fixed colour, use the Excluded lights tab for supported Ambient Lights endpoints. Nitro fixed zones belong to the box's exclusive profile and cannot be excluded.

### Excluded lights

The Excluded lights tab lists the lights the plugin drives through the SimHub Ambient Lights effects profile: native Hue V1, Govee and generic Bluetooth endpoints. Tick Exclude on a light to hand it back to your own SimHub effects profile: the plugin then sends that light a fully transparent colour, so whatever your own containers put on it comes through untouched. Use it for a light you drive yourself, for example from a Stream Deck script or a computed-property colour in the base ambient plugin.

An excluded light disappears from cockpit zone selection, themes, animation layers and alert effects, because the plugin no longer drives it at all. Its other settings are kept, so removing it from the list restores exactly how it was set up before.

This list is global: it is not saved per game, unlike Lights setup profiles and Light response. WLED, Direct Hue V2 and Govee Direct LAN lights are not listed because the plugin drives them over the network instead of through the effects profile, so there is no SimHub effect underneath to show through. A stored native Govee exclusion is ignored while Direct LAN is active and becomes effective again if that device returns to Native. Nitro is not listed either: its Telemetry LEDs profile is exclusively owned while enabled on Hardware. Disable the box there to remove only the plugin's own layers and return the profile to your effects.

Adalight zones are listed too. Excluding a zone here frees its LEDs on every game; to free it for the current game only, set that zone's output mode to Excluded on the Lights setup tab. Either way the plugin writes those LEDs fully transparent. A zone excluded globally stays visible on the Lights setup tab, locked, so you can still see which LEDs it covers. LEDs outside every zone are left alone as well while the outside brightness is 0%.

### Effects priority

Cockpit Auto Ambient Light writes its own layer through SimHub's colour effects profile, on top of the other containers, so effects from the current Ambient Lights profile do not run on the lights it drives. This is what keeps the cockpit light visible instead of being hidden by a continuous effect. Built-in alert effects from the Effects tab can override cockpit or dark-mode output per lamp, and can also drive unticked effects-only endpoints.

Lights you would rather keep for your own effects are set on the Excluded lights tab: the plugin sends those a fully transparent colour and stops driving them altogether. This does not apply to Nitro: its separate Telemetry LEDs profile always receives opaque plugin output while enabled.

The plugin manages and rebuilds its own SimHub layers. Manual edits to generated base-layer scripts are not a persistent customization method. Use the plugin's colour controls and themes; for your own Ambient Lights script, exclude the relevant supported endpoint instead. There is no user-script post-processing hook, and Nitro has no per-zone hand-off to other layers.

Live driving uses cockpit or VR output. After pause, replay, menus, no game, waiting for data or no learned mask, the plugin keeps the idle theme until the first ignition, engine, RPM or movement signal arms live cockpit output. Once armed, stopping the car or switching ignition off does not by itself return to idle; the cycle resets when runtime becomes unavailable again.

SimHub can report a pause for a moment while driving when the game data stalls. A pause shorter than 3 seconds that begins while driving keeps the lights as they are.

Hold idle theme can be bound to a button on the Controls page. It temporarily keeps available theme endpoints on the selected Hold idle theme until pressed again, even while driving. Choose it on Themes; Same as idle theme keeps the existing behaviour and follows the normal idle theme selection. It needs at least one light ticked for cockpit output.

### Music mode

Music mode is an optional global idle effect with automatic colours by default, an optional custom palette and its own brightness and light selection. See the Music mode topic below for setup, styles, controller actions and the Home status indicator.

### Streaming mode

Streaming mode is one global device override, independent from the normal Global or per-game Lights setup profiles. Configure every available endpoint on the Streaming mode tab. Ticked endpoints follow their cockpit zone while driving; unticked endpoints keep their fixed output and can still use the current general theme's Driving unselected animation layers. Alert and dark-mode permissions also come from the Streaming profile.

Streaming changes output only while driving. In menus, idle and before live driving is armed, the normal global idle theme runs exactly as it does with Streaming off. Hold idle stays above Streaming. One global driving master brightness is shared by normal and Streaming driving output and is applied last to all cockpit, fixed, animation and alert output. Copy current Lights setup replaces only the Streaming endpoint profile after confirmation; it never changes themes or any normal game profile.

OBS automatic control is optional. In OBS open Tools > WebSocket Server Settings, enable the WebSocket server, then enter its host and port in the plugin. Port 4455 is the OBS default. Enable Automatically enable while OBS is live after applying the connection settings. The plugin watches OBS's real streaming output state, so merely opening OBS does not activate Streaming mode.

When Enable Authentication is active in OBS, use Show Connect Info in the same OBS dialog and copy its Server Password into WebSocket password (optional) in the plugin. This is an OBS WebSocket password, not an OBS, Twitch or YouTube account password. The plugin protects it for the current Windows user. Authentication may instead be disabled in OBS; in that case leave the plugin password empty. Keeping authentication enabled is recommended, especially when OBS is reachable from the LAN.

### VR mode

In VR the whole picture moves with your head, so no cockpit stays in place and no mask is made. On the VR mode page you choose what the lights do instead. By zones, the default: each light follows its own part of the whole picture, with the zone it already has in Lights setup. Whole picture: all lights show the same. VR theme: a fixed look. The first two need the game to be visible on your monitor while you play; if the monitor is black or its picture stands still, the lights show the VR theme until it is back.

Automatic experimental VR detection looks at which program uses the files of your headset (OpenXR, SteamVR, Meta) while SimHub has an active game, and asks SteamVR and OpenXR Toolkit. The game itself is never opened. With only one of these signs the picture decides: a cockpit on a screen stands still, what a headset shows moves as a whole. Until that is known, a few seconds of driving, no mask is made. SimHub property remains the most reliable source for custom VR detectors or button/plugin workflows.

If the detection gets it wrong, switch it off: the VR mode page then shows I'm in VR, which you switch on and off yourself, there or with the Toggle VR (manual) button on the Controls page. It stays as you leave it. The button does nothing while the automatic detection is on.

### Flight games and outside cameras

In flight games the view turns all the time, so no mask is made: each light follows its own part of the whole picture, with nothing to set up. In Farming Simulator the lights follow the cockpit in the cab and the whole picture with the outside camera; the plugin changes between the two by itself, and the mask of the cab is kept.

### Govee devices

Govee devices are grouped by SimHub controller/device, but each segment is listed as its own selectable light endpoint. Use Identify per segment to map the physical layout.

A new Govee Direct LAN device joins every lights setup at once and follows the whole cockpit, until you change it on Lights setup.

### Govee Direct LAN compatibility

Known realtime cockpit models: H6047, H6056, H6061, H6062, H6065, H6066, H6067, H6072, H619A, H619B, H619C, H619D, H619E, H619Z, H61A0, H61A1, H61A2, H61A3, H61A5, H61C2, H61C3, H61E0, H61E1, plus the Gaming Light Kit G1 (H6608, 23 zones) and Gaming Light Strip G1 (H6609, 11 zones).

Other LAN-enabled Govee models may still appear in Add devices and work as a single zone, but their realtime cockpit response is not guaranteed; they are best suited to idle themes and animations. Direct LAN also bypasses SimHub native Govee compatibility issues seen with some newer firmware revisions. Enable LAN Control in Govee Home and close Govee Desktop before scanning.

Govee Direct LAN devices do not appear under Excluded lights: Direct LAN owns their UDP output, so a transparent SimHub effect cannot hand them to another container. Untick segments to stop using them for cockpit output, remove the device from Direct LAN, or switch the Govee backend to Native before assigning that physical light to your own SimHub effects.

### Nitro Concepts IMMERSION LED (experimental)

Experimental support. Validated with one physical box; multi-box setups are covered by software tests but have not yet been physically verified.

Add and enable the Nitro Concepts IMMERSION LED Box in SimHub Devices first, with a Telemetry LEDs profile selected. The box name comes from SimHub Devices; rename it there, not in this plugin. Duplicate box names display a short serial suffix automatically. When using several boxes, associate each SimHub entry with its own serial number.

On Hardware, enable the box for this plugin, name its two strips and define their physical zones using the same zone cards and blue LED range map as WLED and Adalight. The supported layout is 130 LEDs: two 65-LED strips, with LED count read from SimHub. Each strip uses local LED numbers 1-65 and supports 1 to 24 virtual zones. Changing the zone count or pressing Distribute evenly covers all 65 LEDs without gaps or overlaps; zone sizes differ by at most one LED when the division is not exact. Names and ranges can then be edited independently. Press Enter or leave a field to save. Overlapping ranges are rejected. Identify briefly lights the chosen strip or zone in red and finishes automatically. Layout and strip names are global; choose cockpit zones, fixed colours, brightness ranges, dark mode and effects on Lights setup.

Nitro uses a dedicated Telemetry LEDs profile, not the Ambient Lights effects profile, and is not listed in Excluded lights. While hardware control is enabled, all 130 LEDs are owned by the plugin: unassigned gaps and unavailable or stale output are black, not transparent. Existing SimHub layers are preserved but cannot show through the plugin's output. The Nitro profile switch turns driving lighting off for that profile without releasing the box to other effects. The Hardware Enable device switch removes the plugin's own layers and releases the box. Global themes remain independent of the driving-profile switch. The status dot shows SimHub's connection state; Plugin output ready means this plugin's layer is configured, not a physical LED acknowledgement. Periodic discovery leaves existing output unchanged.

Themes and Streaming use the same named zone endpoints for static colours. In Themes / Animations (advanced), add each full strip instead: its 65 LEDs animate individually, including LEDs outside static zones, without creating extra zones. Use the existing Order and Left/Center/Right controls when required by the animation. Ordered effects also offer Reverse LEDs for a strip mounted in the opposite direction. These animation controls do not change physical zones. Driving-unselected animations leave cockpit-selected ranges alone. Stopping an animation restores the static zone colours and leaves gaps black.

Nitro applies an automatic RGB output correction to driving, themes, animations, effects and previews to reduce washed-out mixed colours. It adjusts relative RGB channels with a 2.2 curve while preserving the strongest channel, neutral greys and pure primary colours. The darkest levels (peak channel up to 26/255) stay unchanged; correction increases smoothly above them. This is separate from Colour amount, Colour warmth and Surface colour protection, which process captured colours, and from Luminosity gamma, which changes brightness response. It is not another surface-colour filter and has no extra user control. SimHub device/profile brightness limits still apply; physical LED colour and brightness can differ from Hue lights.

Under When plugin stops, Restore SimHub profile (the default) removes the plugin's output and returns the box to its selected SimHub Telemetry LEDs profile. Turn off leaves a persistent black output, while Fixed color leaves the chosen colour and brightness. This is applied when the plugin deliberately releases the box and during a normal SimHub shutdown; a crash or power loss cannot guarantee a final frame.

### Bluetooth and Adalight

Generic Bluetooth lights are treated as single-zone endpoints from SimHub Ambient Lights. Adalight uses SimHub's configured physical Adalight output and maps this plugin's virtual zones to LED ranges. The outside-zone colour and brightness, and what each zone does, are saved in the current Lights setup profile and are not deleted when Adalight is disabled.

How the strip is split is shared by every game. The number of zones, each zone's LED range and its name are not saved per game — they describe where the strip is physically mounted, which does not change from one sim to the next. Editing them on the Hardware tab changes them everywhere, in Per game and Global mode alike, and copying a Lights setup profile leaves them untouched. This applies to WLED, SyncLight USB and Nitro strips too.

What each zone does is a different matter and stays with the Lights setup profile: output mode, cockpit zone, brightness limits, fixed colour, alert permissions and dark-mode routing all follow Per game or Global like every other Lights setup setting. So the same physical zone can drive a different cockpit area in a truck than in a car.

Each Adalight zone outputs Ambient, a Fixed colour, or Excluded. Excluded writes those LEDs fully transparent, leaving them to your own SimHub effects, and the LED range map marks them so you can see which stretch was handed over. LEDs not covered by any zone take the outside-zone colour, or are left alone too while its brightness is 0%. WLED zones offer the same choice as Disabled: WLED is driven directly over the network, so there is no SimHub effect underneath and those LEDs simply take the outside colour.

Direct Adalight. On Hardware → Adalight, set Backend to Direct serial, like Direct LAN for Govee, and the plugin writes to the serial port itself, without SimHub Ambient Lights. Add each controller with Add device, as for the other direct backends; SimHub's own Adalight output is switched off so the two do not fight over the port; it is switched back on when you go back to Native. The zones and what they do stay exactly the same. Several controllers can be added: they form one strip in list order, each continuing the LED numbers of the one above it, with up to 8 controllers, 1000 LEDs per controller and 2000 in total. Find port finds a controller by the "Ada" greeting most Adalight firmware sends, or, like SimHub's Identify, when you unplug it and plug it back in; the port list also updates by itself when a USB device is plugged in or out. Next to the LED count, Hardware shows how many updates per second the chosen speed allows: at 115200 baud, a few hundred LEDs already lag, so use a higher speed if the firmware supports it. Colour correction is on by default and sends the colours through the same hue-preserving LED curve as WLED, because Adalight writes the colours to the LEDs as they are; turn it off for a controller whose firmware already corrects them. With direct output there is no SimHub effect underneath, so Excluded zones and LEDs outside the zones at 0% are off. If SimHub Ambient Lights is not running, the saved Direct serial controllers are used automatically.

### WLED (network LEDs)

WLED controllers are driven directly over your network with WLED's realtime UDP protocol, not through SimHub Ambient Lights, so they need no SimHub Adalight, app, cloud or Effects index. Add a device by IP or wled-xxxx.local, or press Scan. Scan uses mDNS and also sweeps the local subnet, so it still finds devices on networks that block mDNS; it shows what it found and lets you pick which to add. If nothing appears on the first scan, run it once more.

Each device shows its IP, LED count and reachability, with Rename (duplicate WLED names are also numbered automatically), Identify and Open (its web page). Set the LED count and, if needed, the realtime UDP port. A device is split into virtual zones mapped to LED ranges just like Adalight: each zone can follow a cockpit zone, show a fixed colour or be disabled, and can accept alert effects and appear in fixed-output themes. LEDs outside any zone use a separate outside colour and brightness.

How a strip is split — the number of zones, their LED ranges and their names — is shared by every game, for WLED, Adalight, SyncLight USB and Nitro alike, because it describes where the strip is physically mounted. What each zone then does (cockpit zone, fixed colour, excluded, brightness limits, alerts, dark mode) is part of the Lights setup profile, so it follows Per game or Global like every other Lights setup setting.

Set each device's brightness to 100% in its WLED web page, because WLED scales the plugin's output by its own brightness. WLED colour is gamma-corrected automatically by the plugin. Normal output uses the same 2.2 RGB tone curve for driving, idle, themes and effects, with each channel's lowest levels up to 26/255 left unchanged to avoid crushing dark colours. White brightness-reference previews use raw brightness instead. This backend correction is separate from each zone's Luminosity gamma and the captured-colour controls on Light response. Leave WLED's own gamma options as they are. Reserving a static IP per device in your router keeps it from changing.

RGBW strips keep the dedicated white channel across their full configured length. For RGBW above 367 LEDs, the plugin requires WLED 0.14.0 or later. With older or unverified firmware, long-strip output waits for a compatible connection instead of reducing RGBW to RGB. Check Diagnostics if long-strip output is waiting for the firmware check.

Like the other direct output types, each WLED device and its Device enabled switch are global (shared by all games), while the WLED Enabled for this profile switch and each zone's behaviour are saved per game. Choosing Global for Lights setup shares them across games instead, and copying a Lights setup profile brings the WLED zone behaviour along without changing the physical layout.

### USB addressable LEDs (SyncLight / DX Light) — experimental

Experimental support. It has been physically validated with the current 27-inch, 63-LED controller; other compatible USB controller models and LED layouts have not yet been physically verified. Compatible USB lighting controllers are driven directly by the plugin and need no SimHub Ambient Lights device or Effects index. Detection and reconnection are automatic. Use Find controllers now only after connecting new hardware; it is not a connection mode or a separate retry step. The controller reports its product ID, UUID, firmware, display size and LED count, so do not enter a strip size manually. Non-lighting HID interfaces exposed by the same device, such as its keyboard controls, are ignored.

RGB channel order is selected automatically from the controller's Product ID using the vendor SyncLight model rules; the controller does not report that order directly. Automatic is the safe default and keeps the validated 000603 controller on RGB. Hardware also provides an advanced manual override for unusual revisions or compatible clones whose red, green and blue channels are swapped.

Hardware shows connection state, Enable device, Rename and Identify for each controller. Identify blinks the selected controller or zone red while all other LEDs continue their normal output. The controller's raw hardware brightness is kept at its full 255 internally; use the plugin's percentage brightness controls instead. Brightness, colour and effect previews replace only their target LEDs and resume normal output automatically.

Split the detected LED count into named virtual zones and map each zone to its physical LED range. The layout is global because it describes the installed strip; Ambient / Fixed / Disabled, cockpit assignment, brightness range, dark mode and alert permissions belong to the current Lights setup profile. The same zone endpoints are available to fixed theme colours, Streaming mode and effect previews. Animation layers list the whole controller once and drive every reported LED individually in the controller's native order. For ordered effects, Reverse LEDs reverses only that controller inside the animation. Driving-unselected animations leave cockpit-selected LED ranges under live cockpit control.

Under When plugin stops, Turn off is the default. Fixed color leaves the selected colour and percentage brightness, and Keep last color leaves the last complete frame unchanged. This is applied when the plugin deliberately releases the controller and during a normal SimHub shutdown; a crash, forced termination or power loss cannot guarantee a final frame.

### Elgato Key Light & Light Strip (network)

Elgato lights are static lights: they never follow the cockpit, alerts or animations, because their local network API accepts only a few changes per second. Set each light up in Elgato Control Center first. On Hardware, Find lights now lists the lights on the network so you can choose which to add, or add one by the IP address Control Center shows. No account or cloud is used. Hardware also has Identify, Remove and When plugin stops.

Their look is set where the other lights keep theirs. Outside driving they take the current theme's static look on Themes: Key Lights use brightness and colour temperature (2900–7000 K, 0% switches them off) in every theme mode, since they have no colour; one not set yet uses the theme brightness at a neutral 5000 K. Light Strips use one colour for the whole strip and follow Single colour like the other lights. While driving, Lights setup decides for the current profile: Keep theme, Off or Fixed. Streaming mode has the same choice for driving while streaming. Changes fade on the light itself.

Under When plugin stops, Restore previous state is the default: it puts back how the light was before the plugin first changed it in that session. Turn off, Fixed and Keep last are also available. A light the plugin never changed is left alone. The choice applies when SimHub closes normally and when the light is disabled or removed.

### Ambient Lights effect indexes

SimHub routes Ambient Lights colour effects through indexes. Keep one unique Effects index per native physical lamp, Hue segment, Govee segment or other Ambient Lights endpoint. If two endpoints share the same index, they can mirror the same output even when this plugin assigns them to different cockpit zones. The plugin warns about this setup requirement but leaves the SimHub indexes untouched. Nitro uses device LED positions instead; direct network and SyncLight USB devices also do not require Ambient Lights Effects indexes.

## Theme editor

Themes are fixed-output presets edited on the Themes tab. They are used when the plugin needs steady output instead of live cockpit capture, such as idle output, manual idle hold and VR output. Idle theme is selected on Home or the Themes page; Hold idle theme is selected on Themes; VR theme is selected on the VR mode page. Use Theme editor on Themes to select a Theme, then Edit its colours, brightness and animation layers and Save. Selecting a theme to edit does not change the idle or Hold idle selections.

Existing themes are kept when updating. Use Add theme to create another preset and Delete theme to remove one you no longer use. Deletion requires confirmation in a custom dialog, which names any replacement for Idle, Hold idle or VR. At least one theme must remain. Save or cancel an edit before adding, deleting or reordering themes. Controller buttons assigned directly to a deleted theme need to be reassigned. Each theme can be renamed and set to Single colour or Custom per endpoint. Single colour applies one colour and brightness to every available endpoint. Custom per endpoint lets each endpoint keep its own colour and brightness, with Use default returning an endpoint to the theme default.

Use Reorder to open Theme order, then drag themes by their handles to the highlighted position. A translucent copy follows the cursor while the original row is dimmed. Save applies the new order to every theme selector and Previous/Next. Cancel or closing the dialog discards the order changes. Reordering keeps each theme's name, colours, animation layers and Idle, Hold idle and VR selections.

Each theme can also use up to eight idle animation layers and eight driving-unselected layers. A layer overrides the static base only for the endpoints assigned to it, and each endpoint can belong to one layer at a time. Endpoints not assigned to a layer keep the theme's single-colour or custom-per-endpoint base output. See the Animations: idle and driving topic for how the idle and driving-unselected layer sets work and when each one plays.

Layer speed is set in milliseconds from 50 ms to 10000 ms. The brightness controls set the base/resting brightness and the effect brightness. Effects that support two colours show an effect colour plus a base colour; on some effects the base colour is optional. Police uses a single Strobe brightness instead, with the lights off between flashes.

### Animation layer effects

Whole-layer effects: Breathing, Sparkle breath, Colour fade, Heartbeat, Twinkle, Confetti, Random burst, Flash and Strobe burst.

Ordered effects: Marquee, Runner, Comet, Comet sweep, Scanner, Scanner sweep, Sweep fill, Center out, Edge in, Mirror sweep, Mirror pulse and Aurora wave. Move rows in Light order in this layer until the animation follows the physical strip or lamp layout. Center out, Edge in, Mirror sweep, Mirror pulse, Aurora wave and the sequence effects expect the order to run from one physical end to the other.

Dense LED strips briefly hold completed fills before resetting so the final LEDs can be seen between output updates. Comet tails scale with LED count and speed; Runner and Scanner also widen at fast speeds to reduce skipped positions. Compound effects use their own subcycle timing. Extremely short cycles cannot show every intermediate step if the device or SimHub profile refreshes more slowly. Use a longer Speed duration for clearer movement.

Position effects: Side pulse, Side alert and Police use the Left, Center and Right assignment on each light instead of row order, so they are best for left/right rigs. Police runs split bursts, ping-pong, in/out and full-sync strobe phases.

The Effect help panel changes with the selected effect. It shows the best setup, whether the layer needs order or positions, and which colours or speed ranges make the effect easier to tune.

Press Edit before changing a theme. Edit mode previews changes live on the lights, Identify can be used to confirm the physical endpoint, Save stores the theme and returns the lights to normal output, and Cancel restores the previous theme values.

The endpoint lists are grouped by output type: Philips Hue, Govee, Bluetooth, Adalight, WLED, SyncLight USB and Nitro. Themes use available, enabled hardware, not only endpoints ticked for cockpit output or output types enabled in the current driving profile. Excluded Ambient Lights endpoints are not offered. Adalight requires a configured, enabled and connected physical SimHub output. WLED, SyncLight USB and Nitro require enabled devices and configured zones on Hardware. Static Nitro and SyncLight colours use zones; animation lists offer each whole strip/controller instead.

Hue theme colours are stored per endpoint ID. Because native V1 and Direct V2 expose different Hue endpoint IDs and display names, changing backend is treated like changing the Hue source. Review custom per-endpoint theme colours after switching backend.

The Controls page exposes Previous idle theme and Next idle theme bindings. These cycle the idle theme selected on Home or the Themes page, in the order shown in the theme list, visiting only themes that still exist. They provide StreamDeck Control Mapper roles named Cockpit Ambient - Previous idle theme and Cockpit Ambient - Next idle theme.

Global idle master brightness scales the completed idle or Hold idle theme from 0 to 100%. It is applied after per-light brightness and idle animation frames are calculated, so dimmer lights stay proportionally dimmer. It does not change live cockpit, VR or alert-effect brightness. Dragging the idle master previews the idle output; Driving brightness on Home has its own temporary white reference preview and does not change this value.

## Animations: idle and driving (theme layers)

A theme layer is a moving effect - pulse, sweep, breathing and more - played on top of a theme's base colour. A theme can hold several layers, and each light belongs to one layer at a time. Lights not added to any layer simply show the theme's base colour.

### Two kinds of layers - and when each one plays

On the Themes tab, under Animations (advanced), the Edit layers for: tabs switch between two separate sets of layers. Both sets are saved at the same time - the tabs only change which set you are editing right now.

Idle animation layers play while this theme is the active idle output (the idle theme is chosen on the Themes tab). Use them for a calm resting effect with no game, in menus, while paused/replaying, or while waiting for live data. Stopping or parking the car does not itself enter idle; the current cockpit output remains active.

Driving unselected lights play while you are driving, on the lights you did not tick on the Lights setup tab. Ticked lights follow the live cockpit brightness; unticked lights would otherwise sit on a fixed colour, so this lets them run an animation instead - for example a slow breathing on rear or side lamps while the cockpit lamps react to the track.

### Building a layer

1. Open the Themes tab and press Edit on the theme.

2. Under Animations (advanced), pick Idle animation layers or Driving unselected lights.

3. Press Add layer.

4. Add lights to the layer from the available list on the right. Identify confirms which physical lamp is which.

5. Choose an Effect, then set the speed, brightness and colours.

6. Press Save. The lights return to normal output.

The available light lists differ per tab: the Idle tab offers the theme's base lights, while the Driving tab offers the lights left unticked on the Lights setup tab. The Effect help panel on the right explains each effect and whether it needs a particular light order or left/center/right positions.

Nitro and SyncLight are added as whole strips/controllers in animation layers, not as separate virtual zones. Ordered effects run across their individual LEDs in native controller order; Order arranges multiple strips/lights in the layer, and Left/Center/Right assigns each strip to a side for position effects. Reverse LEDs corrects one Nitro or SyncLight strip mounted in the opposite direction without changing its hardware zones. No extra animation zones are needed. Driving-unselected animations only write LEDs outside cockpit-selected ranges, leaving the live cockpit response in control of those ranges.

Tip: idle animations look best slow and gentle. Driving animations work well on lamps that are not tracking the cockpit, so they add motion without fighting the live reaction.

## Built-in alert effects

Each endpoint decides which alerts it accepts on the Lights setup tab, even when it is not ticked for cockpit output. Those endpoint permissions are saved in the current game's device profile. Lights on the Excluded lights tab never show alerts, because the plugin does not drive them at all. Direct network outputs are not part of that list; their alert permission is controlled directly on the Lights setup tab. Nitro follows these same per-zone alert permissions through its dedicated box profile, including Effects-tab previews, without using Ambient Lights exclusions.

### Per-lamp priority

Priority is resolved per lamp, so different lamps can show different alerts at the same time. Pit limiter and engine start are always highest priority. The Effects tab lets you reorder spotter, racing flags, Impact, Best lap, Position gained / lost, Lap invalid, Sectors, Custom 1, Custom 2, wheel lock, wheel spin, low fuel, redline, DRS, pedals and Gap behind. Normal cockpit, VR, dark-mode or idle output stays underneath alert effects.

### Racing flags

Configure each flag separately. You can disable a noisy flag, choose Static, Blink or Pulse, set its blink speed, and optionally show it only for a fixed duration. Duration hides a flag until the sim clears it and raises it again. Yellow also has a trigger shared across games: Driver's zone uses the local player flag where the sim provides one, or matches the current sector to that sector's yellow state. Games without local or sector telemetry fall back to SimHub's standard yellow signal. All reported yellows keeps the previous behaviour. If multiple flags are active at once, the flag priority list on the Effects tab decides which one wins.

Each flag also has its own colour. Change it when a light shows the standard colour poorly (pure yellow often looks green or orange on LED strips, and deep blue is dim on some bulbs), for colour blindness, or to tell a flag apart from another effect of the same colour; Standard returns it to the usual colour. The black flag cannot be shown as black light, so it uses red by default and shows for 10 seconds.

### Spotter

Spotter uses the same colour and blink speed, but Lights setup lets you decide which lamps accept left-side and right-side spotter alerts.

### Low fuel

Low fuel can use percent or liters. There are separate low and critical thresholds, and each stage can be Static or Blink. The acknowledge button hides the current low or critical alert until the fuel stage clears or changes.

### Redline, pit limiter and engine start

Redline uses SimHub's current car/gear redline automatically. Pit limiter alternates between two user colours and can either flash all accepted lamps together, which is the most compatible option, or use cockpit zones so left-side zones start on Colour 1 while right-side zones start on Colour 2. Engine start offers Warm afterglow, Hard flash, Ignition burst or Voltage dip when SimHub reports the engine starting. Voltage dip briefly dims the current light output and restores it, keeping its colour to imitate the starter drawing power. Animations that use repetitions allow up to 10; millisecond timing sliders use 25 ms steps.

The Pit limiter section also has a reminder, off by default. When you leave the pits with the limiter still on, the lights that accept Pit limiter blink until you switch it off. It has its own colour and blink speed, and Preview reminder shows it without driving. It does nothing in games that do not tell whether the limiter is on, such as Assetto Corsa.

### Impact, best lap, position and DRS

Impact flashes and fades out on contact: a sudden jolt in the car's acceleration, or new damage reported by the game. Braking and cornering change acceleration gradually and do not count. Sensitivity sets how strong the jolt must be, in G, and the reading next to it shows the strongest jolt of the last 10 seconds while the panel is open, even before Impact is on a light, to help set it; raise it if kerbs set the effect off. Games without acceleration data use a sudden loss of speed instead, and the pits are ignored. Best lap blinks when a lap beats your best lap of the session; the first timed lap only sets the reference. Position gained / lost blinks green after an overtake and red after losing a place in a race, ignoring the pits and standings jumps of more than three places. DRS is steady while DRS is open and can blink while it is available, in games that report DRS to SimHub. These four effects sit high in the priority order so a continuous effect does not hide them; turn them on per light in Lights setup.

### Lap invalid and sectors

Lap invalid shows when the game marks the lap as invalid, for example after exceeding track limits. Flash blinks briefly; Until next lap keeps the colour, steady or blinking, until you cross the line. Sectors fades green after a sector that matches or beats your best for that sector and yellow after a slower one; turn off slower sectors to see only personal bests. The first time through a sector only sets the reference. Both ignore the pits and need a game that reports lap validity or sector times to SimHub.

### Pedals

Pedals can show throttle and brake as static colours or as brightness scaled from pedal travel. Brake has priority over throttle. Use the throttle and brake enable switches when a lamp should react to only one pedal.

### Wheel lock and wheel spin

Wheel lock uses ABS active when the sim reports it, then calculated wheel lock while braking as a fallback. Wheel spin uses TC active when available, then calculated wheel spin while accelerating. Each effect stays active only while the signal is active.

### Gap behind

Shows how close the car behind is, day or night. Distance is measured along the track and cars in the pits are ignored. Starts showing at sets the distance where it appears. Fixed uses one colour that gets brighter as the car closes in, Gradient fades from the far colour to the near colour, and Zones uses three colours (far, middle, near) with their own start distances. At the limit can keep the mode colour, switch to a fixed limit colour or blink in it when the car is closer than the chosen distance. Only while it closes in shows the effect only while the gap is shrinking.

### Custom 1 and Custom 2

Custom 1 and Custom 2 are user-defined alert slots. Each slot has its own optional display name, formula, mode, colours, blink speed and duration limit. The display name is shown in the Effects tab header and alert priority list as a hint, while the Lights setup tab keeps the compact Custom 1 / Custom 2 labels.

The Edit button opens SimHub's native JavaScript/NCalc formula editor and the effect is active when the formula returns a truthy value. This is useful for simulator-specific properties such as iRacing off-track or incident logic, without adding a separate fixed effect for every possible game property.

Each custom slot supports Blink, Fixed and Fade modes. Blink uses primary and secondary colours; Fixed and Fade use the primary colour. If Limit duration is off, a truthy formula keeps the custom effect active while it stays true. If Limit duration is on, a rising true result starts the effect for the selected number of seconds and it can trigger again after the condition clears.

### Preview

Preview buttons play the selected effect on endpoints that accept that effect. Alert brightness preview uses all endpoints with at least one alert effect because it is the shared brightness scale for the Effects tab.

## Dark mode

Dark mode control chooses Automatic, Manual, Follow Lovely or Follow DNR for ON/OFF. In Automatic and Manual, Colour source independently chooses Local colour, Lovely Plugin, Daniel Newman Racing or Cockpit night light (auto). Follow Lovely and Follow DNR always use that plugin's colour, with the local colour as fallback. Cockpit night light (auto) reads the colour of the cabin night light from the cockpit on screen at night: many endurance cars light the cabin in one colour, often blue, and Dark mode then uses that colour. Only blue to purple counts: amber, yellow, white, green and red at night come from dash displays, instrument lights and track lighting, also in cars that have no cabin light, so they are ignored. The colour must hold for a few seconds before it is used; while none is found, Dark mode shows the fallback colour, or no base colour when that option is switched off. New settings default to Automatic with Local colour; existing settings keep their previous control and colour combination. External dark-mode effects can still run through SimHub even when this plugin is not the source.

The Dark mode control and existing controller action toggle the actual output immediately for every source. In Automatic, Lovely or DNR mode, this creates a manual override until Resume source is pressed on the Dark mode page, the control source is changed, or a new session starts. Changing the colour source keeps that manual override. External plugin settings are preserved. In Manual mode, the manual state remains saved as before.

Automatic and Manual can use an external colour without following that plugin's ON/OFF state. With Follow Lovely or Follow DNR, the colour selector shows that plugin and cannot be changed. Returning to Automatic or Manual restores the previous independent colour choice. External colours are read even when that plugin's Dark mode is OFF. If the selected external colour is unavailable, the local fallback colour is used without changing the state. The effective colour and any colour fallback are shown on the page.

When dark mode is active, the lights stay on the selected dark mode colour until the cockpit brightness passes that game's Dark-mode cockpit blend start from Light response. The plugin still uses the selected dark mode colour as the base and layers cockpit light over it when the car passes brighter zones, so the base colour does not hide modest brightness changes.

The Lights setup tab controls which endpoints accept dark mode. This can be enabled on selected cockpit lights or on unticked available endpoints, including Nitro zones, so only the lamps you choose receive dark-mode output.

### Night detection

Night detection finds out from the picture whether it is day or night, in every game. A small trained model looks at the whole view and says how much it looks like night. It needs no mask, so it also works in a car you have never driven. There is one answer for everything: the cockpit masks and painted parts, Dark mode in Automatic and Headlights from behind, whatever the Dark mode control is. The Night detection page and Diagnostics show it, with how sure the picture is.

When the picture is clear, the first answer comes in about 5 seconds; a later change takes 15, so a shadow or a bridge does not count. When it is not clear, it takes 30 seconds, or 10 when the hour in the game agrees, or when the headlights are on for the first night of a session. In the pits nothing hurries a night, because a dark garage looks like one.

These games give their time: iRacing, ACC, Assetto Corsa EVO, Le Mans Ultimate, F1 22-26, ETS2, ATS and any other game whose time of day SimHub 9.13.9 or later sends. Their hours from 19:00 to 7:00 agree with a night, the others with a day. In the other games the hour changes nothing. The PC clock is never used.

In games that give their time, the hour decides alone when there is no doubt: from 23:00 to 3:00 it is night, from 9:00 to 15:00 it is day.

A new car has an answer after a few seconds in it, also standing still; until then Automatic keeps the state of the manual control. Pauses, replays and menus hold the answer. A new session or a restart on the same track starts with the last answer until the picture has shown it again; the masks learn nothing from a day that is not confirmed yet. A tunnel longer than 15 seconds can count as night. The Dark mode binding can change the lights at any time.

The night model can get better without a new plugin version. The plugin looks for a newer one on GitHub when SimHub starts and every 6 hours, and downloads it by itself (about 0.1 MB). The masks of your cars stay as they are. Diagnostics → Status shows the version in use and whether it is the newest.

### Why there are no settings any more

The settings existed because the plugin could not see for itself whether it was night. It went by the clock of the game, and a game without one, such as AMS2, needed its own settings. The picture now gives the answer in every game, so there is nothing left to set, and no wrong hour or forgotten switch can leave the lights on day colours at night.

What was saved in the old settings is no longer used. This is what happened to each one:

Enable Track ambience detection: there is no switch any more. The picture is always read, in every game.

Use raw cockpit mask: gone. A cockpit can be dark at noon, so its brightness says nothing about day or night.

Use headlights: always used where the game reports them, but only to confirm the first night of a session sooner. Many drive with the lights on by day.

Confirm night and Confirm day: now the same for every game, from 5 to 30 seconds depending on how clear the picture is. Day used to take 3 minutes by default.

Night schedule: the last setting, removed after version 1.26.1. One pair of hours was never right everywhere, because the sun sets at a different time on each track and date. The hour now decides alone only when there is no doubt, deep in the night or in the middle of the day. The rest of the time the picture decides.

To decide yourself when Dark mode is on, set Dark mode control to Manual, or use the Dark mode binding at any time.

### Base colour brightness

This scales only the steady dark-mode base colour used by this plugin. Cockpit highlights, whites and brighter areas are still added by the capture blend, then each device max brightness limit is applied.

While adjusting Base colour brightness, only lights and zones with Dark mode enabled in the active Lights setup profile preview the base colour. Other lights and LEDs keep their normal output. This also works while configuring with Dark mode off. Releasing the slider or leaving the page restores normal output.

### Dark-mode cockpit blend start

This Light response value is based on the adaptive cockpit light output before each device applies its own max brightness limit, not raw mask percentage. Lower values let real cockpit light start layering over the dark mode colour sooner for that game. The layer ramps in over a short output range instead of waiting for 100% brightness.

### Dark cutoff

Turns very low cockpit output fully off for the current game. Output just above the cutoff fades back in through a short soft ramp, avoiding a visible jump from black. Idle, VR, alerts and the steady dark-mode base colour are not affected.

The Dark mode page shows the colour currently detected from the selected source for quick diagnosis.

## Music mode

### Idle only, global and optional

Under Modes, open Music mode and turn on Enable Music mode in idle. It is off by default; its style, colours, brightness, audio output and light selection are global. Under Audio output, Automatic finds an active playback output, including virtual mixer channels such as Sonar Media. It keeps the current output through brief pauses and prefers the Windows default between equally suitable sources. All audio on the captured output can influence the lights; no microphone or music account is needed.

### Automatic and fixed audio output

Automatic follows activity across playback outputs without changing Windows or mixer routing. Only one output is captured at a time. Select a specific Audio output if multiple devices play different audio at once or you want to capture one virtual mixer channel. The choice is saved by device ID, so devices with the same name stay separate. If a fixed device is disconnected, Music keeps the normal idle theme and waits for that device to return; it does not capture another output silently. Choose Automatic again to resume automatic selection.

### Short alerts and system sounds

Music starts after about 2 seconds of sustained audio, so brief application alerts do not take over the idle theme. Confirmed Windows system-sounds-only playback is ignored. Brief pauses retain immediate response; a longer silence requires confirmation again. Beat detection or a minimum BPM is not required, so calm music is supported. If Windows session information is unavailable, duration filtering remains active and diagnostics report the fallback. Notifications mixed into ongoing music are still part of the captured mix; longer speech, videos or application sounds may still react.

### Style and colours are separate choices

Auto is the default style: it adapts movement and contrast to live musical energy, blending scenes across groups of beats. It estimates rises and quieter passages rather than identifying song sections in advance. Classic keeps the previous Auto effect. Ambient gives gentle energy-driven changes; Pulse sends beat accents through the zones; Flow moves waves with accents driven by musical attacks. Chase steps through zones on attacks and reverses at the ends. Mirror sends matching colours and accents from the sides to the centre or back out. Spectrum distributes bass, midrange and treble across the zones; one or two zones combine bands so instruments remain visible. Changing the style keeps the Music on/off setting unchanged.

The Colours selector defaults to Automatic. For your own colours, choose Custom palette and set Colours in palette to 1, 2 or 3. One colour keeps a single hue; two or three blend or alternate the chosen colours to suit the style. Preset offers Neon (cyan, magenta, violet), Fire (red, orange, gold), Ocean (blue, turquoise, green), Ice (blue and cool white) and Sunset (amber, pink, violet). Switching to Automatic or Preset keeps your custom palette saved for later use and does not alter the idle theme.

### Which lights follow music

All lights participate by default, including newly added hardware. Uncheck a light in the Music page to keep its normal idle theme and animations. SELECT ALL and UNSELECT ALL change only Music participation. Saved selections for offline equipment are remembered.

Music uses the cockpit zones assigned in Lights setup across the supported hardware types. Lights in the same zone move together. All or unassigned lights use a stable fallback order. Movement follows these positions; it is not a mapping of the audio's left and right channels.

### Independent Music brightness

Music brightness has its own 0-100% master, independent of idle and driving brightness. While adjusting its slider, only selected Music lights preview white at that brightness. Finishing the adjustment restores normal output. The other lights keep their normal idle brightness; changing styles, colours or effect permissions does not request this white preview.

### Priority and Home status

Driving, Streaming mode, Hold idle and previews pause Music without turning its setting off. When audio stops, the normal idle theme returns smoothly. Home shows Music with the active style, or Off, Waiting for audio, Paused, Recovering or No lights. Waiting for audio is normal when the playback device is silent; No lights means no participating lights are available.

### Controls and controller buttons

Controls offers Toggle Music mode, Previous Music style, Next Music style and Music brightness down / up bindings, also available as Control Mapper roles. On Stream Deck, Stream Dock / MiraBox and Ulanzi, MUSIC uses a power symbol and shows the current status; STYLE uses blue cycle arrows and shows Auto, Ambient, Pulse, Flow, Chase, Mirror, Spectrum or Classic. MUSIC toggles power without changing the style. STYLE only changes the style, so it can be prepared while Music is off. Dedicated Music brightness keys and supported knobs adjust the Music master and show its current percentage. COLOURS shows a palette icon and the current selection: Auto, Neon, Fire, Ocean, Ice, Sunset or Custom. Press to advance or rotate a supported knob in either direction. Custom restores your saved palette. Colours can be prepared while Music is off and do not change style or brightness. STYLE and COLOURS have an amber musical note to identify them as Music controls.

### Audio recovery and diagnostics

Capture errors retry automatically. If a capture stops delivering blocks while Windows still reports playback, Music reopens it automatically; actual silence does not trigger repeated restarts. Enable logging on Diagnostics when troubleshooting. The plugin's plugin.log records [Music] device and format details, recovery events and periodic audio/processing summaries.

## Controller integrations

### Controls page (wheel buttons and keyboard)

The Controls page binds any SimHub input, such as a wheel button or a key, to plugin actions: Toggle plugin, Toggle dark mode, Toggle streaming mode, Toggle VR (manual), Hold idle theme, Previous / Next idle theme, Idle and Driving brightness down / up, Music mode, style and brightness, Acknowledge low fuel, Recalibrate this car, Reset plugin output and Record mask capture. Each action is also available as a Control Mapper role (Cockpit Ambient - ...) for Stream Deck and other Control Mapper devices.

### Controllers page (Stream Deck, Stream Dock, Ulanzi)

Open the Controllers tab to install or update Bruno Silva SimHub Control Bridge and the Cockpit Auto Ambient Light integration for Elgato Stream Deck, Stream Dock / MiraBox or Ulanzi Studio devices. The bridge is a separate headless SimHub plugin shared with other Bruno Silva products; it has no settings page of its own.

If the shared bridge DLL was newly installed or updated, restart SimHub when prompted. Add the Cockpit Auto Ambient Light actions from your controller application. All button artwork is included. Plugin power, Dark mode, Streaming mode and Idle hold show their real current state. Select idle theme lists the saved themes; its button gets a green border and check when that specific theme is active. Theme buttons use a neutral centre because a theme can contain several colours and animations; the theme name is the identity shown on the key. Current idle theme always follows and displays the active theme. On a supported model with knobs, place Current idle theme on a knob and rotate it for previous / next. Changes made in this UI, with Next/Previous or from another controller are reflected on every visible controller button. Theme actions that show text or numbers have their own size slider in Stream Deck, Stream Dock and Ulanzi, stored independently for each key or encoder. New controls start at their largest supported size and can be reduced for longer names.

VR (manual) shows AUTO or MANUAL at the top, for who decides, and whether VR is on below. Pressing it switches I'm in VR on or off; while the automatic VR detection is on, it changes nothing and the key shows a warning.

Idle brightness down and Idle brightness up adjust the idle master by 5% on normal keys. Driving brightness down and Driving brightness up adjust the one global driving master shared by normal and Streaming output. Music brightness down and Music brightness up adjust the independent Music master. IDLE, DRIVING and MUSIC identify these keys above the icon, with the current percentage below. On a supported model with knobs, use the matching brightness dial: rotate for 5% steps, or hold the knob while rotating for 1% fine adjustment. Elgato Stream Deck + also shows the real percentage and progress.

Music mode (MUSIC) has a power symbol and displays Off, Waiting, Active, Paused, Recovering or No lights. Green means the mode is enabled, even while it is waiting or paused. Music style (STYLE) has blue cycle arrows and displays the selected style. Press it for the next style, or rotate a supported knob to move backwards or forwards. Changing STYLE does not enable or disable Music; MUSIC preserves the style when toggled. These actions are available in all three controller integrations and stay synchronized with the Music page and Controls bindings. Music colours (COLOURS) shows the current colour selection and palette swatches. Press to cycle Auto, Neon, Fire, Ocean, Ice, Sunset and Custom, or rotate a supported knob backwards or forwards. Custom uses the palette stored on the Music page; choosing other options keeps those colours saved. Auto uses representative multicolour swatches. COLOURS changes neither Music power nor style nor brightness. An amber musical note on STYLE and COLOURS links them visually to Music. The new colours action requires a compatible CAAL plugin; older builds can still use the existing actions.

Experimental - Stream Dock integration: its normal keys and knob actions are implemented against the official Stream Dock SDK, but have only been tested in the desktop application. The entire integration still requires validation on real Stream Dock or MiraBox hardware. Knob actions additionally require a real knob-equipped model because the application cannot emulate one.

Experimental - Ulanzi integration: buttons, live states, per-key text sizing and D200X encoder actions are implemented against the official Ulanzi SDK and have only been validated with its simulator. Support for physical D200, D200H, Dial and D200X hardware still requires user validation. Ulanzi Studio does not load controller plugins without compatible hardware, so Disconnected is expected when no physical device is attached and does not indicate an installation failure. Encoder rotation changes themes, Music styles or idle, driving and Music brightness; held rotation uses the same 1% fine brightness adjustment as Stream Deck +.

The Ulanzi adapter writes a low-volume diagnostic log containing startup, Ulanzi Studio and bridge connections, added actions, user commands and errors. It deliberately omits routine image and live-state refreshes. When physical testing fails, send %USERPROFILE%\Documents\CockpitAmbientLight\Logs\ulanzi-controller.log.

Reset car mask and Reset plugin output are momentary actions: a successful command shows a short confirmation rather than remaining lit. If SimHub, the bridge or this plugin is unavailable, the button shows an offline state and reconnects automatically when the provider returns.

Elgato Stream Deck 6.9 or newer uses its official package installer and may show its own confirmation. Stream Dock and Ulanzi integrations are installed directly after your confirmation in Cockpit Auto Ambient Light. Later controller-only updates are automatic where the controller platform permits it. You never need to download or assign icon files manually; each controller application provides its own runtime.

A startup offer identifies the compatible controller software found on this PC. Choose Don't ask again when you do not want these integrations, or turn off startup offers on Controllers. Installed integrations still receive automatic update checks, and manual Check now / Install remains available. Stream Deck versions older than 6.9 are reported as incompatible instead of repeatedly receiving an installer they cannot use.

If actions or icons remain old after updating, fully quit the controller application from its tray menu and reopen it. Closing its window may only minimize it. Controller-only updates do not require a SimHub restart; the restart is needed when the shared bridge DLL changes.

When supported controller software is installed but these controls are missing, Cockpit Auto Ambient Light offers their first installation during SimHub startup. Once the components are installed, the plugin checks them automatically when SimHub starts. The bridge and each controller integration are versioned independently. SimHub restarts only when the shared bridge DLL itself needs an update, and a confirmation window is always shown before that bridge update is installed.

## Updates

### Updates tab and automatic updates

Open Updates in the sidebar's System group, just above About. This page brings together automatic updates, the running and installed versions, update status, published stable releases and their changelogs. Open Updates in the sidebar footer takes you to the same page.

The Automatic updates toggle is on by default and follows the plugin's selected theme colour. When enabled, stable plugin updates are downloaded, validated and installed in the background. Turn it off for manual installation; checks and version selection remain available. Check for updates runs a check immediately and can install a newer version when automatic updates are on.

Background checks begin about 5 seconds after SimHub starts and repeat every 6 hours while SimHub stays open. If a background check or installation fails, the next background attempt is scheduled about 30 minutes later. Changing games does not reset the normal check interval.

Once an automatic update is installed, Updates shows the running version separately from the installed version, with the notice "active after next SimHub restart". The sidebar footer shows the installed version and "Active after restart". An update-ready notice offers Update and restart now or When I close SimHub. The automatic window waits until SimHub is foreground and live driving output is inactive. Closing the notice also chooses later. A reminder stays on Home and Updates, so you can restart when convenient. SimHub is never restarted automatically; only Update and restart now requests an immediate restart. Choosing later activates the new version the next time you start SimHub. Changing games does not activate the installed update. "No restart pending." means no different installed version is waiting.

### Install a different plugin version

Open Updates and use Install a version to choose a published stable GitHub release. The list shows versions with the official plugin DLL, newest first, with release dates and the selected version's changelog. Refresh reloads the list; drafts and prereleases are excluded.

Select the version you want and press Install or Reinstall, then confirm the SimHub restart. The selected release is downloaded and its DLL identity, version and available checksum are checked before installation. This can upgrade, reinstall or return to an older release. Installation does not reset your settings or activation. Older versions may ignore or change settings for newer features; choosing an older release does not restore its previous settings.

The standalone installer has the same version selector and changelog. Use it if SimHub cannot start with the installed plugin. Choose a release, accept the EULA and install it; the installer can close SimHub when necessary, and Launch SimHub opens it again afterwards. If GitHub's full version list is unavailable, the installer can offer only the latest release; Refresh retries the list.

Version selection requires internet access. It downloads the chosen release directly from GitHub; it does not keep local version backups or settings snapshots. Temporary downloads are removed after the operation.

### Rollback and resuming automatic updates

Rolling back also cancels pending automatic work and pauses automatic updates, including when replacing a newer DLL already installed for the next restart. Checks and manual installation remain available. This pause survives restarts and version changes until you turn Automatic updates on again in Updates. The standalone installer preserves the same rollback decision.

## Troubleshooting

### Another ambient-light plugin is detected

Sim Ambiance FX uses the same SimHub Ambient Lights control path as CAAL. Running both at the same time can send competing colour and brightness updates to the same lights, causing conflicts and unpredictable output. Home shows a notice so you can choose which plugin should control the lights; CAAL waits for your choice.

USE CAAL stops Sim Ambiance FX, disables its next startup and enables CAAL without restarting SimHub. KEEP SIM AMBIANCE FX keeps that plugin running and turns CAAL off. Both choices preserve your settings.

### Saved equipment is missing from Home

Home shows online equipment only. Saved offline devices remain on Hardware so you can inspect their connection and enable state without deleting the setup.

### Music is enabled but the lights keep the idle theme

Check the Music status on Home or the Music page, the Audio output selection, Music brightness and the selected Music lights. Driving, Streaming mode, Hold idle and previews intentionally pause Music. Silence intentionally keeps the idle theme. Capture failures recover automatically; use the [Music] entries in plugin.log if recovery repeats.

### Controller icons or actions have not updated

Use CHECK NOW and INSTALL / UPDATE on Controllers to update the matching integration. Then fully quit and reopen the controller application, including its tray process. MUSIC and STYLE are different actions; changing STYLE does not turn Music on. An offline marker means the action's state is unavailable. Check that SimHub, the bridge and a compatible CAAL build are running. Music being disabled has its own Off status.

### Start with latest SimHub

Update SimHub first, especially for Ambient Lights, Govee, Bluetooth, capture or effects routing problems. This plugin uses the native Ambient Lights effects pipeline for native devices and SimHub's screen capture as a fallback, so older SimHub builds can cause compatibility problems.

### Lights do not react

Check Enable plugin on Home, Capture monitor on Capture, and the output type switch and selected lights/zones on Lights setup. Native devices must also be enabled in SimHub Ambient Lights; direct network devices, SyncLight USB and Nitro must be enabled on Hardware. Identify confirms the output path, not that the correct screen is being captured. Live output needs valid game data and cockpit capture; a paused game or idle fallback intentionally shows the idle theme instead.

### Direct Hue V2 sync stays Starting

A Hue bridge can run only one Entertainment sync owner for the same area at a time. If Direct V2 stays on Starting, first make sure the matching SimHub native Hue group is not manually enabled while Direct V2 owns it. Then click Resync once. The plugin stops stale V2 sessions, disables the matching native group before starting Direct V2, and ignores any old connection attempt that finishes after the backend has been disabled or changed. If the bridge was replaced or migrated to Bridge Pro, use Forget Direct V2 bridge and pair again so the saved bridge ID, IP and Entertainment Area match the new bridge.

### Switching Hue back to SimHub native V1

Turn Direct V2 off on Hardware or disable Hue for the profile on the Lights setup tab to release the Hue Entertainment sync. If this plugin disabled the matching SimHub native Hue group, it restores that group after the V2 sync has been stopped. Use Forget Direct V2 bridge only when you want this plugin to remove its saved Hue bridge pairing and return to the native V1 flow.

### No Hue V2 lights after pairing

Pairing only authorizes the bridge. Direct V2 also needs a Hue Entertainment Area. Use Pair again to select the correct Entertainment Area, then Refresh or Resync. Direct V2 builds its endpoint rows from the Entertainment channels reported by that area. Gradient strips can expose different channel counts by model and area layout, and after Resync existing Direct V2 selections or theme endpoint assignments may need to be set again.

### WLED does not react or looks wrong

Check that WLED is enabled for the profile on the Lights setup tab and the device shows Reachable. Set that device's brightness to 100% in its WLED web page, or a lower value dims everything. If Scan finds nothing, add the device by IP if discovery cannot reach it. The plugin applies its automatic RGB tone curve, so leave the WLED web page gamma options unchanged. If red and green look swapped, fix the Color Order in the WLED web page. Reserve a static IP per device so it does not change.

### SyncLight / DX Light USB does not react

Check that the controller is enabled on Hardware, SyncLight USB is enabled for the current Lights setup profile, and at least one valid zone is assigned. Reconnection is automatic; Find controllers now performs an immediate discovery after new hardware is connected. Identify should blink only the selected LEDs red without turning the rest of the strip off.

### Another app owns the SyncLight USB controller

The vendor SyncLight / DX Light application can keep exclusive control of the same USB lighting interface. Hardware shows the conflicting process name and PID when it can identify the owner. Save any work in that app, then use Close app and retry, or close or disable its lighting plugin yourself. The plugin retries automatically afterwards. If the app immediately restarts, disable it in its host application or remove it from startup before retrying.

### Nitro Identify works, but driving output does not

Check that SimHub Devices has the correct box enabled, with a Telemetry LEDs profile selected and the expected 130 LEDs. Check Enable device on Hardware, Nitro enabled for the current Lights setup profile, valid strip ranges and zones selected for cockpit output. Then check Capture monitor and that the simulator is providing live driving data, not paused or in idle fallback. Check Driving brightness, per-zone output ranges and SimHub device/profile brightness limits. Plugin output ready confirms profile configuration, not a physical hardware acknowledgement.

### Nitro colours differ from Hue

Different LEDs do not guarantee the same physical colour or brightness. Nitro's automatic RGB correction reduces washed-out mixed colours in both themes and driving; it preserves neutral greys, pure primaries and the darkest levels. For captured colour, first check Surface colour protection, Colour amount and Colour warmth on Light response. These do not recolour themes: use a static theme colour to distinguish capture tuning from physical LED rendering.

### Themes tab shows no endpoints

Themes list available, enabled hardware independently of driving-profile output switches. Check hardware discovery and enable state, plus any Ambient Lights exclusions. Direct Hue V2 requires a paired bridge and enabled Entertainment Area. Adalight requires a configured, enabled and connected physical SimHub output. WLED, SyncLight USB and Nitro need enabled hardware and configured zones. SyncLight lists use zones for static and animated output; static Nitro lists show zones while Nitro animation lists show whole strips.

### Theme preview does not change lights

Theme editing previews through this plugin's fixed-output layer. Make sure the plugin is enabled and the hardware is available and enabled. Check the idle master and device/profile brightness limits, and ensure no competing Hue Entertainment session owns the same area. Nitro keeps priority in its dedicated profile. Save or Cancel exits preview and returns the lights to normal output.

### Other effects override the cockpit light

Temporary alert effects are expected to override this plugin. The plugin's own layer sits on top of the other containers in the effects profile, so a constant ambient-light effect from another plugin or profile should not hide the cockpit light. If one still does, check that the lamp has a unique Effects index in SimHub Ambient Lights.

### A light I control myself is overwritten by the plugin

The plugin writes every endpoint it finds in the SimHub effects profile, including lights not ticked for cockpit output. If you drive one of those lights yourself, for example from a Stream Deck script or a computed property, tick it on the Excluded lights tab. The plugin then sends it a fully transparent colour and your own effect comes through. This applies to supported Ambient Lights endpoints, not Nitro. For Nitro, disable the whole box on Hardware to release the plugin's exclusive Telemetry LEDs profile control; the driving-profile switch is not a hand-off.

### Lights stay faintly on in dark scenes

Use Dark cutoff on the Light response page for that game. Start low, such as 3-6%. This only affects live cockpit output, so idle themes, VR themes, alert effects and the dark-mode base colour keep their own brightness controls.

### Effects-only lights do not show alerts

Effects-only lamps need at least one alert effect ticked on the Lights setup tab, and must not be on the Excluded lights tab. They do not fire during Hold idle theme, pause or idle fallback; those states intentionally keep alerts cleared.

### SimHub scene settings restore

When native lights are used, the plugin saves the current SimHub Ambient Lights scene brightness, effect profile brightness and luminosity gamma settings before applying its own 100% brightness and neutral gamma defaults. When the plugin is disabled, those saved settings are restored. If you change those SimHub settings while this plugin is active, the plugin keeps the new values instead of overwriting them on disable, and saves them as the new restore point.

### Mask never becomes active

Drive faster than 20 km/h on track in cockpit camera: the pictures for the mask are only taken there. Disable heavy cockpit camera movement and move large overlays away from the cockpit area when possible. Diagnostics → Car mask shows the learning state and, with Show mask on, the current result.

In the pits the mask analysis waits until the car is back on track. Diagnostics shows what the game reports about the pits, which analysis is running and whether the camera view still is that of the mask.

### Screen capture freezes in fullscreen

In exclusive fullscreen some games give no picture to any screen capture. Borderless/windowed mode is the safe choice for them. If a game has no such mode, check the game executable Compatibility settings and leave Disable fullscreen optimizations off.

### Wrong colours in triples

Surface colour protection is the optional cool/neutral/warm-white filter shared by All, cockpit zones and Track ambience. For captured colours, turn protection off and set Colour amount to 100%. Set Colour warmth to 0% to avoid adding a warm bias, or raise it for a warmer result. Night-time bright-point protection still controls brightness without attenuating coloured samples. Lamp brightness ranges preserve channel ratios rather than whitening the signal.

### Plugin debug logs

Enable the debug log on the Diagnostics tab only when troubleshooting. The plugin writes plugin.log under Documents\CockpitAmbientLight\Logs, including capture, device, Hue sync, Music and output diagnostics. Every start of SimHub begins a new file, and the logs of the last 5 starts are kept: plugin.previous.log is the one before, plugin.previous-2.log the one before that, and so on.

### Support recordings

Diagnostics has two recordings for bug reports. Record light trace writes a CSV of how the measured cockpit brightness becomes light output; starting a trace keeps only the one before it, and mask images are saved next to it (latest 10 per game and car). Record mask capture records up to 30 seconds of the captured screen while driving into a ZIP for offline mask analysis. Bind Record mask capture on the Controls page to start or stop it without leaving the game, then use Open recordings folder to find the file.

The lights blink red when a recording starts, green when it is saved and orange when it fails. In exclusive full screen the notice on the monitor cannot be seen.

### Restart light output

If the lights stop reacting or get stuck, use Restart light output on the Maintenance page first. It safely restarts capture and light output without clearing the learned cockpit mask or any settings.

### Factory reset plugin settings

Use Factory reset on the Maintenance page only as a last resort for corrupted or legacy plugin configuration. It resets this plugin's settings and backups, but keeps your capture monitors and SimHub Ambient Lights devices, profiles and Effects indexes untouched.

Factory reset also clears the saved masks and the mask locks. The masks and images on the Car Mask page are kept, so a mask can be locked again with one click.

### Diagnostics zones

The Diagnostics brightness tables show Overall and, in Cockpit zones mode, the zones that this car and this screen have: Left outer, Left inner, Center-left, Center-right, Right inner and Right outer, then Lower cockpit, Upper cockpit, the Mid zones of triple screens, and Track ambience with its windows. Left, Center and Right are still valid lamp selections, but they are combined outputs, so they have no column. The tables are empty while the car is not on track.

### Correct a translation

If a text sounds wrong in your language, press Correct translation at the bottom of the sidebar and click that text on the page. A small window shows it in English and in your language; correct it and press Save. Keep the marks in brackets. Search finds texts that are not on the screen, such as messages.

Your corrections are used on this PC at once and stay after an update. With Send it too ticked, the text is also sent, so it can come with a next version once approved. You keep it either way. To go back to the text of the plugin, click the text again, or find it in My texts, and press Reset.

### Support tickets

With a license, the Support page is the quickest way to get help. Press New ticket, choose what it is about, write what happened and tick what to attach: the plugin and SimHub logs, the light trace, the mask of the car you drove last, and the settings and system details. See what is sent shows the exact files. Answers appear on the same page and by email.

A short video of the lights often says more than the logs. Add video or photo takes files from this PC. For one on your phone, open the link in the ticket email on your phone and add it there. Videos and photos are sent as they are and are deleted from the server at the latest a day after the ticket is resolved.

If support needs more, such as a light trace or a recording of up to 30 seconds, it asks for it in the ticket. Nothing more is recorded or sent until you allow it, and then it is taken on your next drive. Support can also offer a test version for your problem: it is installed only if you accept, and SimHub restarts to load it.

Keys, passwords, MAC and email addresses and your Windows user name are removed before sending. Files are deleted from the server once they have been looked at, and at the latest a day after the ticket is resolved.

### Need help?

For setup questions, problems or bug reports, email bruno.1978@gmail.com, open an issue on the GitHub repository, or send a Discord message to Bruno Silva (brunosilva1978).
