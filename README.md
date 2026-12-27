# 70mai A800S Map Firmware

**[English](#en) · [فارسی](#fa) · [Русский](#ru)**

An unofficial firmware for the **70mai A800S (DR2800)** dash cam, based on the official **2.2.31ww**. It adds an offline full-screen map on the camera's screen, offline turn-by-turn navigation with voice guidance, a compass, smart speed-camera alerts on your own road, live traffic, a settings page, a web admin page for your phone, seven languages (English, Persian, Russian, Turkish, Spanish, Portuguese, Polish), and a Windows app that builds the map of any country.

| | | |
|---|---|---|
| ![Route guidance at a highway exit](images/nav-guidance.png) | ![Route on the map](images/map-route.png) | ![Compass](images/compass.png) |
| ![Speed-camera alert](images/map-camera-alert.png) | ![Overspeed](images/map-overspeed-en.png) | ![Map settings](images/map-settings-en.png) |
| ![Web page: set a destination](images/web-navigate.png) | ![Web page: status](images/web-admin.png) | ![Map Builder](images/mapbuilder-window.png) |
| ![Moscow: route on the ready map of Russia](images/map-russia-moscow-route.png) | ![Moscow: route guidance](images/nav-moscow.png) | ![Route guidance at a roundabout](images/nav-roundabout.png) |

**Download:** [Releases](../../releases/latest) · firmware, ready maps and navigation files (Iran, Russia), Map Builder for Windows. · **[Donate](#donate)**

---

<a id="en"></a>

## English

An unofficial firmware for the **70mai A800S (DR2800)** dash cam, built on the official **2.2.31ww**. Video recording is exactly as in the official firmware; everything new runs next to it.

### ⚠️ Read before installing
- **A800S (DR2800) only.** Do not flash it on another model.
- This is not official firmware; install it at your own risk. To go back, or if the camera no longer starts, flash the recovery file (the official firmware); see "Recovery".

### New in v4.1
**Clock and date set themselves**
- **From the GPS:** about 10 seconds after a steady GPS fix the camera's clock and date are set, and they stay right after a power-off. No phone app needed.
- **From the internet:** on a phone hotspot the clock is also set from the internet. This is on by default now; `wifi_sta_time_sync=0` in `config.txt` switches it off.
- **Time zone:** choose yours in the camera menu; an hour of summer time already on the clock is kept. If the menu doesn't have yours, write it in `config.txt`, for example `timezone=5:45`. In Iran a camera still on the factory GMT is set to GMT+3:30 once.
- After an internet sync the camera no longer falls back to UTC at the next power-on, so video names and stamps show local time.
- The clock on the map and the arrival time use the camera's local time in every country (they always showed Iran time before).
- The first time, the clock may jump by hours; video names follow it from then on.

**Parking**
- The knock sensitivity you chose stays after a knock wakes the camera. Before, it dropped to the official firmware's level until the next drive.
- A parking video that is still being recorded is no longer moved, and no wrong "new parking video" prompt plays when you get in after a second knock.

**Other**
- Full log: the clock's log (`clock.log`) and the process numbers are in it.

### In v4.0
**Turkish, Spanish, Portuguese and Polish**
- The map, the map's settings page, the route guidance and compass screens, the web page and the Map Builder window are now also in Türkçe, Español, Português (Brazil) and Polski.
- The map follows the camera menu (Turkish, Spanish, Portuguese or Polish), or pick a language on the map's settings page under "Map and voice language", which now has 8 choices. Ukrainian uses Russian; Japanese, Korean, Thai and the other menu languages use English.
- **The voices of these four languages come from a voice pack on the card,** because the firmware has no room for them: camera alerts, overspeed, police, rest reminder and route guidance, 57 clips per language in `MAP\nav\tr`, `es`, `pt` and `pl`. Unzip `70mai-A800S_voice_pack_tr_es_pt_pl_v4.0.zip` into the card root. Map Builder writes these clips with every map it builds, so a map built with it needs no pack.
- Without the pack, the text stays in your language and the voice is English.
- When the map opens, the clips are copied into the camera's memory, so a busy memory card can't cut a voice prompt short.
- Web page: TR, ES, PT and PL buttons next to FA, EN and RU.
- Map Builder: Portuguese and Polish street names too.

### In v3.9.4
**Navigation**
- **Cancel a route on the camera, without the phone:** OK on the map or the route screen opens the settings at "Cancel route"; press OK twice more.
- **New settings** (camera and web page): route voice guidance on or off, turns announced early ("in 500 m, turn left") on or off, route screen for a new destination on or off.
- **Parked near the destination** (within 500 m, car off): the route ends by itself. While the car is off, route guidance stays quiet.
- Voice guidance plays on time even while the memory card is busy.

**Parking**
- **Getting in after a knock woke the camera:** the "new parking video" prompt no longer plays even when you start the car within seconds, and the clip goes to the normal videos. A real parking event still gets its prompt the next time you switch the car on.

**Other**
- A memory card that stops answering for a while can no longer make the camera restart while the map is open.
- Live traffic: each traffic tile is read once instead of every 5 seconds, and old traffic is removed from the map.
- The red recording dot (map and web page) also shows while an emergency video is being recorded.
- English and Russian: "Traffic N min ago" reads left to right.
- Web page: two settings saved at the same moment are both kept.

### In v3.9.1
**Navigation (offline, turn by turn)**
- **Set a destination on the web page** (tab "Navigate"): search for a city, village, area, square, hospital and so on, paste a map link or coordinates, or pick a saved place (for example "Home", saved where the car stands) or a recent destination. The camera works out the route itself; no internet needed.
- **Route guidance screen:** a big arrow for the next turn and the distance to it, your speed, the distance and time left, and the turn after it. It comes up by itself when a destination is set; the map comes back when you arrive.
- **Turns:** left, right, slight left or right, highway exit left or right, keep left or right at a fork, roundabout with the exit number, U-turn. Turn restrictions from OpenStreetMap (no left turn and the like) are followed.
- **Voice guidance** in English, Persian or Russian (the map language), also while the camera picture is on screen.
- **Leave the route and a new one is found by itself.** The destination stays after the camera is switched off, until you arrive or cancel it.
- The route line and the next turn show on the map too.
- The card needs `MAP\route.bin`, `MAP\places.txt` and the voice clips in `MAP\nav`: ready for Iran and Russia on the Releases page; Map Builder makes them for any country.

**Compass**
- Heading up, the course in degrees and in words (North, North-east and so on), and the direction of the destination as the crow flies.
- On the map, a **short press** of the left button switches map → route guidance (with a destination) → compass. Holding it still goes back to the camera picture.

**Parking**
- **Getting into the car after a knock woke the camera:** when the car (or the camera) is switched on within about 2.5 minutes, the clip of you getting in goes to the normal videos and the "new parking video" prompt does not play.

**Map Builder**
- Also makes the navigation files (route, place search, voice clips): box "Navigation files", on by default.
- Downloads over several connections at once (4 by default, up to 8); from Geofabrik usually 2 to 3 times faster.
- "Use a downloaded file (.osm.pbf)": builds from a file you already have, also on a PC without internet.

### In v3.7.2
- **Starting the car right after a knock woke the camera** (for example opening the door and starting at once): the screen used to stay on the logo for the whole drive. Now the normal screen comes up; in this case picture and recording start about 20 seconds after power-on.
- **The official firmware's own speed-camera sign and alert never show any more;** camera alerts and the sign come only from the map.
- **Knock while parked:** the menu program starts only after the parking recording has begun, so the knock video is not saved as a normal video.
- **Turning the car off:** the "entering parking mode" prompt plays in full, then the closing chime; the camera switches off about 3 seconds later than before.
- Full log: new file `boot_wait.log` (on a knock wake: when and why the menu program started).

### In v3.6
- **Settings survive firmware updates.** Every firmware update (the official one too) erases the camera's settings memory. The camera now keeps its menu settings, Wi-Fi settings, language and custom logos in `MAP\settings_backup` on the card and puts them back by itself after an update. It works from the next update on: installing v3.6 itself still resets the settings once.
- The firmware zip also has the guides for the web page, languages, iPhone hotspot and full log (in Persian).
- **Saving the logo:** a write error from the internal memory that arrives a little late is now caught too, and the logo is written again.
- "Recording after a knock starts sooner" (v3.5.1) is removed: it had no effect, because the camera starts recording only once it has read the card's file list (about 6 s).

### In v3.5.1
**Parking**
- **A knock while parked is saved as a parking video.** Before, the camera sometimes took the wake-up for a normal start and saved the clip with the normal videos.
- **More sensitive knock detection.** The levels of "Impact recording when parked" now mean: High = most sensitive (a small knock wakes the camera), Medium = very sensitive, Low = the official firmware's High.
- **Recording after a knock starts sooner:** the camera no longer waits for its screen and menu to load first.

**Card space** (new "Card space" group on the web page, also on the map's settings page)
- **Emergency video share:** 5 / 10 / 16 / 25 % of the card (16 % as in the official firmware).
- **Parking video share:** shared with normal recording (as in the official firmware), or a share of its own: 5 / 10 / 20 %. With its own share, driving never overwrites parking videos.
- **Overwrite old videos when full, or keep them,** separately for emergency and parking. "Keep": no old video of that kind is ever deleted; while its share is full, new ones are saved as normal videos, so nothing goes unrecorded.
- Normal recording gets the rest of the card. Changes apply at once.

**Voice prompts and web page**
- **Camera voice prompts work** ("entering parking mode", "new parking video", button sounds); every firmware update used to turn them off. On/off switch on the web page under System settings. Map and speed-camera alerts don't depend on it.
- **Web page settings are grouped like the camera menu:** Video, Parking surveillance, Card space, ADAS, Speed cameras and police, Map and traffic, System, Logo, Restart.
- **"Emergency save" button** on the web page: does what the camera's emergency button does (keeps the current clip from its start to 30 seconds later in the Event folder).
- The official firmware's own speed-camera alert and icon no longer appear next to the map's alerts.

**Languages and logs**
- **Persian now sits where Traditional Chinese (繁體中文) was;** Turkish is Turkish again.
- **Full debug log** on the card (`MAP\logs\full`, one folder per power-on): everything the camera does, with times, for reporting problems. On by default; switch on the map's settings page and the web page. The Wi-Fi password is never written.
- Saving the power-on logo writes it again if the camera's internal memory reports a write error.

### In v2.5
- **English by default:** the first time the camera starts with this version, the menu, voice prompts, map, alerts and web page switch to English. This happens once; whatever language you pick afterwards stays, also after later updates.

### In v2.4
- **Driver assistance alerts (ADAS):** a main switch on the web page. The official firmware ships with it off, and while it is off the lane departure, forward collision and car-ahead-moved alerts do nothing, even when they show as on. The web page also shows whether the camera is calibrated; calibrate from the camera menu.
- **Telnet from the web page:** turn it on or off (for troubleshooting; off by default).
- **Parking settings on the web page** have clear names and notes: "Parking: keep the camera on all night", "Record bumps while parked" and "Bump sensitivity while driving".
- **Logo (since v2.3):** saving the logo gave `File exists` on some cameras. The logo file is now overwritten in place, and the result goes to `MAP\logs\logo.log`.

### In v2.2
- **Wi-Fi:** the camera menu, the map's settings and the web page switch Wi-Fi at once; a burst of presses applies only the last one and the menu no longer hangs. Status (switching, looking for the hotspot) in Device info and on the web page.
- **Camera settings from the web page** no longer revert after a power cycle.
- **The logo section of the web page** shows (phones kept an old copy of the page).
- **Live traffic** works again: Balad moved its tiles to the Sotoon CDN.
- **Map Builder** continues where it stopped.

### Downloads (Releases page)
| File | What it is |
|---|---|
| `70mai-A800S-map-firmware-v4.1.zip` | The firmware: `FW_DR2800.bin` and `FORCEUPD.txt`, install guide and guides |
| `70mai-A800S_voice_pack_tr_es_pt_pl_v4.0.zip` | Voices in Turkish, Spanish, Portuguese and Polish (`MAP\nav\tr`, `es`, `pt`, `pl`); not needed for English, Persian and Russian, or with a map from Map Builder |
| `iran-map-1-z5-z15.zip`, `iran-map-2-z16.zip` | Ready map of Iran with its speed cameras (11,196) |
| `russia-map-*.zip` | Ready map of Russia (cameras from OpenStreetMap) |
| `iran-navigation.zip`, `russia-navigation.zip` | Navigation files for the ready maps: `MAP\route.bin` (routes), `MAP\places.txt` (place search), `MAP\nav` (voice clips) |
| `70mai-MapBuilder-windows.zip` | Windows app that builds the map of any country |
| `70mai-A800S-official-2.2.31ww-recovery.zip` | The official 2.2.31ww firmware, for recovery and going back |

### Compared with the official firmware
| Feature | Official 2.2.31ww | This firmware |
|---|---|---|
| Recording, ADAS, parking mode, 70mai app | ✅ | ✅ unchanged |
| Offline full-screen map on the camera screen | ❌ | ✅ hold the left button |
| Map of any country | ❌ | ✅ with the Windows Map Builder |
| Offline turn-by-turn navigation with voice | ❌ | ✅ destination from the web page; Iran and Russia ready, any country with Map Builder |
| Compass screen | ❌ | ✅ |
| Speed-camera alerts | ❌ no camera database | ✅ only cameras on your road and in your direction |
| Speed-limit sign and overspeed warning | ❌ | ✅ |
| Live traffic and police reports (Iran, through a phone hotspot) | ❌ | ✅ |
| Auto zoom by speed | ❌ | ✅ |
| Map settings page on the camera | ❌ | ✅ 29 options |
| Admin page in the phone's browser | ❌ app only | ✅ status, settings, play and download videos, logs |
| Rest reminder | ❌ | ✅ |
| Persian menu and voice prompts | ❌ | ✅ in place of Traditional Chinese |
| Map, web page and voice in 7 languages | ❌ | ✅ English, Persian, Russian, Turkish, Spanish, Portuguese, Polish |
| Map and alert language apart from the menu | ❌ | ✅ any of the 7 |
| Your own power-on and power-off logo | ❌ | ✅ any picture, from the web page |
| Restart from the menu | ❌ power button only | ✅ from the map and the web page |
| Wi-Fi | AP for the app only | AP, or join a phone hotspot (STA); switch from the menu, map or web page at once |
| Forced card format when there are many non-video files | ❌ recording stops until you format | ✅ removed; the map folder is fine |
| Recording restarts after long parking | sometimes it doesn't | ✅ recording guard |
| Clock and date | set by hand or by the phone app | ✅ by themselves, from the GPS and the internet |
| Parking knock sensitivity | standard | ✅ more sensitive levels |
| Getting in after a knock woke the camera | ❌ saved as a parking video, "new parking video" prompt | ✅ goes to the normal videos, no prompt |
| Card space for emergency and parking videos | fixed: emergency 16 %, parking shares normal recording's space | ✅ adjustable; parking can have its own share; overwrite or keep old videos |
| Camera voice prompts after an update | ❌ every update turns them off | ✅ on, with a switch on the web page |
| Root telnet without a password | ⚠️ always on | ✅ off; turn on from the web page |
| `autorun_*.sh` scripts from the card root | ❌ | ✅ run at power-on |
| Settings after a firmware update | ❌ back to defaults | ✅ restored from a backup on the card |
| Diagnostic logs on the card | ❌ | ✅ `MAP\logs`, full log in `MAP\logs\full` |

### Install
1. **Firmware:** unzip it and put `FW_DR2800.bin` and `FORCEUPD.txt` in the root of the memory card. Power the camera from USB or the car socket **without pressing any button**. The update screen appears and the camera restarts by itself.
2. **Map:** unzip all the map zips of your country into the card root, so you get a `MAP` folder (`MAP\z5_0.map` … `MAP\roads.bin`). Short of space? Leave out the files of the highest zoom (e.g. `z16`).
3. **Navigation:** unzip your country's navigation zip into the card root too (`MAP\route.bin`, `MAP\places.txt`, `MAP\nav`).
4. **Turkish, Spanish, Portuguese or Polish voice:** unzip the voice pack into the card root too (`MAP\nav\tr`, `es`, `pt`, `pl`). Not needed if Map Builder made your map.
5. Turn the camera on. The map is ready about 20 seconds later.

### Feature guide

**Map and buttons**
- On the camera view, **hold the left button** (microphone icon) for about a second to open the map. Hold it again to go back.
- On the map: **2nd** button zooms in, **3rd** zooms out, **4th (OK)** opens the settings.
- Shown: position and heading, speed, clock, a red recording dot, cameras (red = speed, blue = surveillance), city and street names.
- If the screen is off, press a button once first.
- On the map, a **short press** of the left button switches map → route guidance (only with a destination) → compass.

**Navigation**
- Open the web page (see "Admin page"), tab **Navigate**. Search for a place by name, or paste a map link or coordinates (in Google Maps or another map app: share the place or copy its coordinates), and press **Go**. "Save where the car is now" keeps a place such as Home.
- The route guidance screen comes up by itself: arrow and distance of the next turn, speed, distance and time left, and the turn after it. Voice guidance follows the map language.
- Off the route, a new route is found by itself. The route ends when you arrive, when you park within 500 m of the destination, or with **Cancel route**: on the web page, or on the camera (OK on the map, then OK twice more).
- Needs `MAP\route.bin`, `MAP\places.txt` and `MAP\nav` on the card (Releases page, or Map Builder). Without `places.txt` the search is off; links and coordinates still work.

**Compass**
- Short press on the map until the compass shows: heading up, course in degrees and words, and a dot for the destination's direction.

**Smart camera alerts**
- Only cameras on your road and in your direction; a camera on a side road or the opposite carriageway stays quiet.
- The alert distance follows your speed: about 20 seconds before the camera (250-800 m), measured along the road.
- Alerts work while the map is open.

**Speed limit and overspeed**
- A round sign next to your speed, from the camera ahead or from the road's OpenStreetMap limit.
- 3 seconds above the limit (plus the tolerance): the speed box turns red and flashes and an "overspeed" voice plays.

**Live traffic and police (Iran only)**
- The camera must be on a phone hotspot (see "Wi-Fi"). Streets are coloured by traffic, closed roads are dashed, police reports are announced.
- The 70mai app can't connect in this mode. About 2 MB of data an hour.

**Map settings page** (OK on the map; up/down choose, OK change, left button back)

| Setting | What it does | Values |
|---|---|---|
| Speed camera alert | Camera alerts on or off | on / off |
| Camera alert voice | Picture only, or picture and voice | on / off |
| Alert time before camera | Seconds before you reach it | 20 / 30 / 10 / 15 s |
| Red-light and surveillance cameras | Alerts for non-speed cameras too | off / on |
| Overspeed alert | Red box and voice | on / off |
| Speed tolerance | How far over the limit before the alert | +5 / +10 / +15 / 0 km/h |
| Overspeed voice on minor roads | Voice when the limit comes only from the map | off / on |
| Police report voice | Spoken police reports | on / off |
| Police alert distance | How far ahead | 500 / 800 / 300 m |
| Cancel route | Ends the route (shows the km left) | OK twice within 5 s |
| Route voice guidance | Every route sound | on / off |
| Announce turns early | "In 500 m, turn left" before the turn | on / off |
| Route screen for a new destination | A new destination opens route guidance | on / off |
| Start zoom | Zoom when the map opens | 12-16 |
| Auto zoom by speed | below 40 km/h z16, up to 80 z15, faster z14 | on / off |
| Show cameras on the map | Camera dots | on / off |
| Live traffic | Traffic colours on the streets | on / off |
| Traffic refresh | Every N minutes | 5 / 10 / 2 min |
| Rest reminder | After N minutes of driving | 120 / 90 / 180 / off |
| Map and voice language | Like the camera menu, or a fixed language | like menu / Persian / English / Russian / Turkish / Spanish / Portuguese / Polish |
| All-night parking monitor | Power off 5 min after parking, or stay on | off / on |
| Start recording after parking | Starts recording if it didn't start by itself | on / off |
| Emergency video share | How much of the card is kept for emergency videos only | 16 / 5 / 10 / 25 % |
| Overwrite old emergency videos | When the share is full, delete the oldest, or keep them all | on / off |
| Parking video share | Shared with normal recording, or a share of its own | shared / 5 / 10 / 20 % |
| Overwrite old parking videos | With its own share: delete the oldest, or keep them all | on / off |
| Wi-Fi mode | 70mai app or hotspot internet | AP / STA (at once) |
| Full debug log | Everything the camera does, in `MAP\logs\full` | on / off |
| Restart | Closes the recording and restarts the camera | OK twice within 5 s |
| Device info | Version, GPS, Wi-Fi, traffic, cameras, memory, web page address | — |

**Admin page in your phone's browser**
- Join the camera's Wi-Fi and open `http://192.168.1.1/map/`. On a hotspot, the address is in "Device info".
- Status (speed, recording, GPS, card, Wi-Fi), all map settings, the main camera settings (with the ADAS switch, parking settings, card space and voice prompts; grouped like the camera menu), an "Emergency save" button, hotspot name and password, telnet, play and download videos, logs, logo, restart. Language: the FA / EN / RU / TR / ES / PT / PL buttons.
- No password: anyone on the camera's Wi-Fi can use it. It can't delete files.

**Rest reminder**
- After 2 hours of continuous driving (adjustable) a message and "take a break" voice, repeated every 30 minutes. A 15-minute stop counts as a break.

**Languages**
- English by default. Change the menu language in the camera settings ("Persian" sits where Traditional Chinese, 繁體中文, was). Menu, voice prompts, alerts, map and web page all follow it.
- "Map and voice language" lets you have, say, an English menu with Persian map and alerts.
- **Turkish, Spanish, Portuguese, Polish:** the map, settings page and web page are in that language. The voices (camera alerts, overspeed, police, rest reminder, route guidance) need the voice pack on the card (`MAP\nav\tr`, `es`, `pt`, `pl`; see Downloads) or a map from Map Builder; without it they are in English. The camera's own menu and voice prompts are 70mai's.
- Ukrainian uses Russian; the other menu languages (German, French, Japanese, Korean, Thai and so on) use English for the map.

**Power-on and power-off logo**
- Web page → Settings → Logo. Pick any picture; size, rotation and format are fixed for you. "Default logo" brings back the 70mai logo.

**Wi-Fi and a phone hotspot (`config.txt`)**
- Create `config.txt` in the card root:
  ```
  wifi_mode=STA
  wifi_sta_ssid=hotspot name
  wifi_sta_pass=hotspot password
  wifi_sta_band=2.4G
  ```
- The clock is set from the internet by itself on a hotspot (`wifi_sta_time_sync=0` switches it off). A time zone the camera menu doesn't have: `timezone=5:45`.
- iPhone: Personal Hotspot → turn on Maximize Compatibility. A hotspot name without spaces or symbols is safest.
- Back to the 70mai app: `wifi_mode=AP`, or from the menu / map settings.

**Advanced settings (`MAP\mapd.cfg`)**
- `key = 139` button that opens the map (103 2nd, 108 3rd), `zoom = 15`, `alert_s = 20`, `alert_min_m = 250`, `alert_max_m = 800`, `over_kmh = 5`, `over_s = 3`, `live = auto|off`, `live_refresh_s = 300`, `police_alert_m = 500`.
- Empty file `MAP\mapd_off`: map fully off. Empty file `MAP\live_off`: live traffic off.

**Memory card**
- The `MAP` folder no longer triggers a forced format. If you format from the menu yourself, `MAP` is erased too; copy it again.

**Card space for emergency and parking videos** (web page → Card space, or the map's settings)
- The official firmware keeps 16 % of the card for emergency videos, and parking videos share normal recording's space, so driving also deletes the oldest parking videos.
- "Emergency video share": 5, 10, 16 or 25 %. "Parking video share": shared with normal, or its own 5, 10 or 20 %; with its own share, driving never deletes a parking video.
- "Overwrite old ...": on = when the share is full the oldest is deleted; off = none is deleted, and while the share is full new videos are saved as normal videos.
- Normal recording gets the rest of the card. Changes apply at once.

**Parking**
- The levels of "Impact recording when parked" are more sensitive in this firmware: High = most sensitive, Medium = very sensitive, Low = the official firmware's High. More sensitive means more wake-ups (wind, trucks, a door next to you) and more battery use.
- A knock in the first 5 minutes after you switch the car off is recorded as a normal video, as in the official firmware.
- Getting in after a knock woke the camera: when the car or the camera is switched on within about 2.5 minutes, that clip goes to the normal videos and no "new parking video" prompt plays, even if you start the car within seconds.

**Map Builder (Windows)**
- Run `70mai-MapBuilder.exe` (no install). Pick a country or region, the highest zoom, the street-name language and the memory card, then "Build the map".
- It downloads the latest OpenStreetMap data, draws the map on the PC and writes it to `MAP` on the card. Speed cameras come from OpenStreetMap.
- Big countries (like Russia) work too; they take hours and tens of GB of free space on the PC. If the PC turns off part way, press "Build the map" again: finished zoom levels are kept.
- "Navigation files" (on by default) also writes `route.bin` and `places.txt`. The voice clips of all 7 languages (`MAP\nav`) are written with every map.
- "Download connections" (4 by default, up to 8): Geofabrik sends each connection only about 0.2 to 0.4 MB/s, so several at once are faster. A stopped download goes on where it was.
- "Use a downloaded file (.osm.pbf)": builds from an `.osm.pbf` you already have, also without internet. Keep the Geofabrik file name (e.g. `iran-latest.osm.pbf`) so the country is recognised.

**Settings backup**
- The camera keeps its menu settings, Wi-Fi settings, language and custom logos in `MAP\settings_backup` on the card (each change a few seconds later) and puts them back by itself after a firmware update. The backup is on that card: with another card, or after deleting `MAP`, nothing comes back.

**Recovery and going back to the official firmware**
- `70mai-A800S-official-2.2.31ww-recovery.zip` is the official 2.2.31ww firmware for recovery.
- How: save the videos you need; delete `MAP`, `config.txt` and `autorun_*.sh` from the card, because the official firmware asks to format when there are over 500 MB of non-video files (better: format the card as FAT32); put `FW_DR2800.bin` and `FORCEUPD.txt` in the card root and power the camera from USB or the car socket without pressing any button.
- It works even when the camera no longer starts: this firmware leaves the official boot loader and kernel untouched, and the card update runs before the system.
- If the menu is in Chinese afterwards (Persian used the Traditional Chinese slot), change the language in the menu.

**Logs and reporting a problem**
- `MAP\logs` on the card: `mapd_NNN.log` (map and alerts), `live_NNN.log` (traffic), `wifi.log`, `logo.log`, and the full log in `MAP\logs\full` (one folder per power-on). Send this folder with a problem report.
- Report problems here: [Issues](../../issues).

**Support:** if this project is useful to you, you can [donate in crypto](#donate).

---

<a id="fa"></a>
<div dir="rtl">

## فارسی

فریمور غیررسمی برای داشبورد کم **70mai A800S (DR2800)**، ساخته‌شده روی فریمور رسمی **2.2.31ww**. ضبط ویدیو دقیقاً مثل فریمور اصلی است؛ هر چه اضافه شده کنار آن کار می‌کند.

### ⚠️ پیش از نصب بخوانید
- فقط برای **A800S (DR2800)**. روی مدل دیگری فلش نکنید.
- این فریمور رسمی نیست. با مسئولیت خودتان نصب کنید. برای برگشت یا وقتی دوربین بالا نمی‌آید، فایل بازیابی (فریمور رسمی) را فلش کنید؛ بخش «بازیابی» را ببینید.

### تازه‌های v4.1
**ساعت و تاریخ خودکار**
- **با GPS:** حدود ۱۰ ثانیه بعد از وصل شدن پایدار GPS، ساعت و تاریخ دوربین تنظیم می‌شود و بعد از خاموش شدن هم درست می‌ماند. به اپ گوشی نیازی نیست.
- **با اینترنت:** روی هات‌اسپات گوشی، ساعت از اینترنت هم تنظیم می‌شود. این حالا پیش‌فرض روشن است؛ `wifi_sta_time_sync=0` در `config.txt` خاموشش می‌کند.
- **منطقهٔ زمانی:** در منوی دوربین انتخاب کنید؛ اگر ساعت از قبل یک ساعت جلوتر (وقت تابستانی) باشد، همان می‌ماند. اگر منطقهٔ شما در منو نیست، در `config.txt` بنویسید، مثلاً `timezone=5:45`. در ایران، دوربینی که هنوز روی GMT کارخانه است یک بار روی GMT+3:30 گذاشته می‌شود.
- بعد از تنظیم با اینترنت، دوربین دیگر در روشن شدن بعدی به UTC برنمی‌گردد؛ نام و ساعت روی ویدیوها به وقت محلی است.
- ساعت روی نقشه و زمان رسیدن در هر کشور به وقت محلی دوربین است (قبلاً همیشه وقت ایران بود).
- بار اول ممکن است ساعت چند ساعت جابه‌جا شود؛ نام ویدیوها از همان موقع با ساعت تازه است.

**پارک**
- حساسیت ضربه‌ای که انتخاب کرده‌اید بعد از بیدار شدن دوربین با ضربه هم می‌ماند. قبلاً تا رانندگی بعدی به سطح فریمور اصلی برمی‌گشت.
- ویدیوی پارکی که هنوز در حال ضبط است دیگر جابه‌جا نمی‌شود، و وقتی بعد از ضربهٔ دوم سوار می‌شوید پیام اشتباه «ویدیوی پارک تازه» پخش نمی‌شود.

**بقیه**
- لاگ کامل: گزارش تنظیم ساعت (`clock.log`) و شمارهٔ پردازه‌ها هم در آن هست.

### در v4.0
**ترکی، اسپانیایی، پرتغالی و لهستانی**
- نقشه، صفحهٔ تنظیمات نقشه، صفحهٔ راهنمای مسیر و قطب‌نما، صفحهٔ وب و پنجرهٔ Map Builder حالا به Türkçe، Español، Português (برزیل) و Polski هم هستند.
- نقشه از زبان منوی دوربین پیروی می‌کند (ترکی، اسپانیایی، پرتغالی یا لهستانی)، یا در صفحهٔ تنظیمات نقشه، «زبان نقشه و صداها» را انتخاب کنید که حالا ۸ گزینه دارد. اوکراینی روسی است؛ ژاپنی، کره‌ای، تایلندی و بقیهٔ زبان‌های منو انگلیسی.
- **صداهای این چهار زبان از بستهٔ صدا روی کارت پخش می‌شوند،** چون در خود فریمور جایشان نیست: هشدار دوربین، سرعت غیرمجاز، پلیس، یادآور استراحت و راهنمای مسیر، برای هر زبان ۵۷ فایل در `MAP\nav\tr`، `es`، `pt` و `pl`. فایل `70mai-A800S_voice_pack_tr_es_pt_pl_v4.0.zip` را در ریشهٔ کارت باز کنید. Map Builder این صداها را با هر نقشه می‌نویسد؛ پس نقشه‌ای که با آن ساخته شده بسته نمی‌خواهد.
- بدون بسته، نوشته‌ها به زبان شما می‌مانند و صدا انگلیسی است.
- با باز شدن نقشه صداها به حافظهٔ دوربین کپی می‌شوند تا کارت حافظهٔ شلوغ پیام صوتی را قطع نکند.
- صفحهٔ وب: دکمه‌های TR، ES، PT و PL کنار FA، EN و RU.
- Map Builder: نام خیابان‌ها به پرتغالی و لهستانی هم.

### در v3.9.4
**مسیریابی**
- **لغو مسیر روی خود دوربین، بدون گوشی:** OK روی نقشه یا صفحهٔ راهنمای مسیر، تنظیمات را روی «لغو مسیر» باز می‌کند؛ دو بار دیگر OK بزنید.
- **تنظیمات تازه** (دوربین و صفحهٔ وب): راهنمای صوتی مسیر روشن یا خاموش، اعلام پیچ از چند صد متر قبل («۵۰۰ متر دیگر به چپ بپیچید») روشن یا خاموش، باز شدن صفحهٔ راهنمای مسیر با مقصد تازه روشن یا خاموش.
- **پارک کردن نزدیک مقصد** (تا ۵۰۰ متر، با خاموش شدن ماشین): مسیر خودش تمام می‌شود. تا ماشین خاموش است راهنمای مسیر ساکت می‌ماند.
- راهنمای صوتی حتی وقتی کارت حافظه شلوغ است سر وقت پخش می‌شود.

**پارک**
- **سوار شدن بعد از بیدار شدن دوربین با ضربه:** پیام «ویدیوی پارک تازه» دیگر پخش نمی‌شود، حتی اگر چند ثانیه بعد ماشین را روشن کنید، و فیلم به ویدیوهای عادی می‌رود. برای پارک واقعی پیام مثل قبل دفعهٔ بعد که ماشین را روشن می‌کنید پخش می‌شود.

**بقیه**
- کارت حافظه‌ای که مدتی جواب ندهد دیگر نمی‌تواند وقتی نقشه باز است دوربین را ری‌استارت کند.
- ترافیک زنده: هر کاشی ترافیک یک بار خوانده می‌شود، نه هر ۵ ثانیه، و ترافیک قدیمی از نقشه پاک می‌شود.
- نقطهٔ قرمز ضبط (نقشه و صفحهٔ وب) هنگام ضبط ویدیوی اضطراری هم دیده می‌شود.
- انگلیسی و روسی: «ترافیک N دقیقه پیش» از چپ به راست نوشته می‌شود.
- صفحهٔ وب: دو تنظیمی که هم‌زمان ذخیره شوند هر دو می‌مانند.

### در v3.9.1
**مسیریابی (آفلاین، پیچ به پیچ)**
- **مقصد را در صفحهٔ وب بدهید** (زبانهٔ «مسیریابی»): نام شهر، روستا، محله، میدان، بیمارستان و… را جست‌وجو کنید، لینک نقشه یا مختصات را بچسبانید، یا یکی از مکان‌های ذخیره‌شده (مثلاً «خانه» که از جای فعلی خودرو ذخیره شده) یا مقصدهای اخیر را بزنید. مسیر را خود دوربین بدون اینترنت پیدا می‌کند.
- **صفحهٔ راهنمای مسیر:** فلش بزرگ پیچ بعدی و فاصله تا آن، سرعت، مسافت و زمان مانده و پیچ بعد از آن. با دادن مقصد خودش باز می‌شود و بعد از رسیدن نقشه برمی‌گردد.
- **نوع پیچ‌ها:** چپ، راست، کمی به چپ یا راست، خروجی سمت چپ یا راست بزرگراه، دوراهی، میدان با شمارهٔ خروجی، دور زدن. محدودیت‌های گردش OpenStreetMap (مثل گردش به چپ ممنوع) رعایت می‌شوند.
- **راهنمای صوتی** به فارسی، انگلیسی یا روسی (زبان نقشه)، حتی وقتی تصویر دوربین روی صفحه است.
- **اگر از مسیر بیرون بروید، مسیر تازه خودش پیدا می‌شود.** مقصد بعد از خاموش و روشن شدن دوربین می‌ماند تا برسید یا لغوش کنید.
- خط مسیر و پیچ بعدی روی نقشه هم دیده می‌شوند.
- روی کارت لازم است: `MAP\route.bin`، `MAP\places.txt` و صداهای راهنما در `MAP\nav`. برای ایران و روسیه آماده در صفحهٔ Releases است؛ برای هر کشور دیگر Map Builder می‌سازد.

**قطب‌نما**
- جهت حرکت بالای صفحه، درجه و جهت به کلمه (شمال، شمال‌شرقی و…)، و جهت مقصد در خط مستقیم.
- روی نقشه، **فشار کوتاه** دکمهٔ چپ بین نقشه ← راهنمای مسیر (وقتی مقصد دارید) ← قطب‌نما می‌چرخد. نگه داشتن آن مثل قبل به تصویر دوربین برمی‌گردد.

**پارک**
- **سوار شدن بعد از بیدار شدن دوربین با ضربه:** اگر ماشین (یا دوربین) تا حدود ۲.۵ دقیقه بعد روشن شود، فیلم سوار شدن شما به ویدیوهای عادی می‌رود و پیام «ویدیوی پارک تازه» پخش نمی‌شود.

**Map Builder**
- فایل‌های مسیریابی (مسیر، جست‌وجوی مکان، صداهای راهنما) را هم می‌سازد: گزینهٔ «فایل‌های مسیریابی»، پیش‌فرض روشن.
- دانلود با چند اتصال هم‌زمان (پیش‌فرض ۴، تا ۸)؛ از Geofabrik معمولاً ۲ تا ۳ برابر سریع‌تر.
- «استفاده از فایل دانلودشده (.osm.pbf)»: ساختن نقشه از فایلی که خودتان دارید، حتی روی کامپیوتر بدون اینترنت.

### در v3.7.2
- **روشن کردن ماشین درست بعد از بیدار شدن دوربین با ضربه** (مثلاً باز کردن در و بلافاصله استارت): قبلاً صفحه تا آخر رانندگی روی لوگو می‌ماند. حالا صفحه عادی می‌آید؛ در این حالت تصویر و ضبط حدود ۲۰ ثانیه بعد از روشن شدن شروع می‌شوند.
- **علامت و هشدار دوربین سرعتِ خود فریمور اصلی دیگر هیچ‌وقت روی صفحه نمی‌آید**؛ هشدار و علامت دوربین فقط از نقشه است.
- **ضربه در پارک:** برنامهٔ منو بعد از شروع ضبط پارک بالا می‌آید، تا ویدیوی ضربه به‌عنوان ویدیوی عادی ذخیره نشود.
- **خاموش کردن ماشین:** پیام «ورود به حالت پارک» کامل پخش می‌شود و بعدش صدای زنگ پایانی؛ دوربین حدود ۳ ثانیه دیرتر خاموش می‌شود.
- لاگ کامل: فایل تازهٔ `boot_wait.log` (در بیدار شدن با ضربه: برنامهٔ منو کی و چرا شروع شد).

### در v3.6
- **تنظیمات بعد از آپدیت فریمور می‌مانند.** هر آپدیت فریمور (رسمی هم) حافظهٔ تنظیمات دوربین را پاک می‌کند. حالا دوربین تنظیمات منو، وای‌فای، زبان و لوگوهای دلخواه را در پوشهٔ `MAP\settings_backup` روی کارت نگه می‌دارد و بعد از آپدیت خودش برمی‌گرداند. از آپدیت بعدی کار می‌کند: نصب خود v3.6 هنوز یک بار تنظیمات را به پیش‌فرض برمی‌گرداند.
- zip فریمور راهنماهای صفحهٔ وب، زبان‌ها، هات‌اسپات آیفون و لاگ کامل را هم دارد (فارسی).
- **ذخیرهٔ لوگو:** خطای نوشتن حافظهٔ داخلی که کمی دیرتر می‌رسد هم دیده می‌شود و لوگو دوباره نوشته می‌شود.
- «شروع زودتر ضبط بعد از ضربه» (v3.5.1) برداشته شد: اثری نداشت، چون دوربین تا فهرست فایل‌های کارت را نخوانده (حدود ۶ ثانیه) ضبط را شروع نمی‌کند.

### در v3.5.1
**پارک**
- **ضربه در پارک به‌عنوان ویدیوی پارک ذخیره می‌شود.** قبلاً دوربین گاهی بیدار شدن را روشن شدن عادی حساب می‌کرد و فیلم را کنار ویدیوهای عادی می‌گذاشت.
- **تشخیص ضربه حساس‌تر است.** سطح‌های «ضبط ضربه در پارک»: زیاد = حساس‌ترین (ضربهٔ کوچک هم دوربین را بیدار می‌کند)، متوسط = خیلی حساس، کم = همان «زیاد» فریمور اصلی.
- **ضبط بعد از ضربه زودتر شروع می‌شود:** دوربین دیگر منتظر بالا آمدن صفحه و منو نمی‌ماند.

**فضای کارت** (گروه تازهٔ «فضای کارت» در صفحهٔ وب، و در صفحهٔ تنظیمات نقشه)
- **سهم ویدیوی اضطراری:** ۵ / ۱۰ / ۱۶ / ۲۵ درصد کارت (۱۶ مثل فریمور اصلی).
- **سهم ویدیوی پارک:** مشترک با ضبط عادی (مثل فریمور اصلی) یا سهم جدای ۵ / ۱۰ / ۲۰ درصد. با سهم جدا، رانندگی هیچ‌وقت ویدیوی پارک را پاک نمی‌کند.
- **پاک شدن قدیمی‌ها وقتی سهم پر شد، یا نگه داشتن همه**، جدا برای اضطراری و پارک. با «نگه داشتن» هیچ ویدیوی قدیمیِ آن نوع پاک نمی‌شود؛ تا وقتی سهم پر است ویدیوهای تازه به‌عنوان ویدیوی عادی ذخیره می‌شوند و چیزی ضبط‌نشده نمی‌ماند.
- باقی کارت برای ضبط عادی است. تغییرها همان لحظه اعمال می‌شوند.

**پیام‌های صوتی و صفحهٔ وب**
- **پیام‌های صوتی دوربین کار می‌کنند** («ورود به حالت پارک»، «ویدیوی پارک تازه»، صدای دکمه‌ها)؛ قبلاً هر آپدیت خاموششان می‌کرد. کلید روشن/خاموش در صفحهٔ وب ← تنظیمات سیستم. هشدارهای نقشه و دوربین سرعت به آن وابسته نیستند.
- **تنظیمات صفحهٔ وب مثل منوی دوربین گروه‌بندی شده:** ویدیو، پایش پارک، فضای کارت، ADAS، دوربین سرعت و پلیس، نقشه و ترافیک، سیستم، لوگو، راه‌اندازی دوباره.
- **دکمهٔ «ذخیرهٔ اضطراری»** در صفحهٔ وب، همان کار دکمهٔ اضطراری دوربین: فایل در حال ضبط از ابتدایش تا ۳۰ ثانیه بعد در پوشهٔ Event نگه داشته می‌شود.
- هشدار و علامت دوربین سرعتِ خود فریمور اصلی دیگر کنار هشدارهای نقشه نمی‌آید.

**زبان و لاگ**
- **فارسی حالا جای چینی سنتی (繁體中文) است**؛ ترکی دوباره ترکی است.
- **لاگ کامل** روی کارت (`MAP\logs\full`، برای هر روشن شدن یک پوشه): هر کاری که دوربین می‌کند با زمانش، برای گزارش مشکل. پیش‌فرض روشن؛ کلیدش در تنظیمات نقشه و صفحهٔ وب. رمز وای‌فای نوشته نمی‌شود.
- اگر حافظهٔ داخلی دوربین موقع ذخیرهٔ لوگو خطای نوشتن بدهد، لوگو دوباره نوشته می‌شود.

### در v2.5
- **زبان پیش‌فرض انگلیسی:** اولین بار که دوربین با این نسخه روشن می‌شود، منو، پیام‌های صوتی، نقشه، هشدارها و صفحهٔ وب انگلیسی می‌شوند. این فقط یک بار انجام می‌شود؛ هر زبانی که بعد از آن انتخاب کنید می‌ماند، حتی بعد از به‌روزرسانی‌های بعدی.

### در v2.4
- **هشدارهای هوشمند رانندگی (ADAS):** کلید اصلی در صفحهٔ وب. در فریمور اصلی این کلید پیش‌فرض خاموش است و تا خاموش باشد، هشدار خروج از خط، نزدیکی به خودروی جلو و حرکت خودروی جلو کار نمی‌کنند، حتی اگر خودشان روشن نشان داده شوند. صفحهٔ وب نشان می‌دهد دوربین کالیبره شده یا نه؛ کالیبره کردن از منوی دوربین.
- **telnet از صفحهٔ وب** روشن و خاموش می‌شود (برای عیب‌یابی؛ پیش‌فرض خاموش).
- **تنظیمات پارک در صفحهٔ وب** اسم و توضیح روشن دارند: «پارک: دوربین تا صبح روشن بماند»، «ضبط ضربه در پارک» و «حساسیت ضربه در رانندگی».
- **لوگو (از v2.3):** ذخیرهٔ لوگو روی بعضی دوربین‌ها خطای `File exists` می‌داد. حالا فایل لوگو درجا بازنویسی می‌شود و نتیجه در `MAP\logs\logo.log` نوشته می‌شود.

### در v2.2
- **وای‌فای:** منوی دوربین، تنظیمات نقشه و صفحهٔ وب حالت وای‌فای را همان لحظه عوض می‌کنند؛ چند فشار پشت سر هم فقط آخرینش اجرا می‌شود و منو دیگر گیر نمی‌کند. وضعیت (در حال تغییر، دنبال هات‌اسپات) در «اطلاعات دستگاه» و صفحهٔ وب.
- **تنظیمات دوربین از صفحهٔ وب** دیگر با خاموش و روشن شدن برنمی‌گردند.
- **بخش لوگو در صفحهٔ وب** دیده می‌شود (گوشی نسخهٔ قدیمی صفحه را از حافظه می‌خواند).
- **ترافیک زنده** دوباره می‌آید: بلد کاشی‌ها را به CDN سوتون منتقل کرده بود.
- **سازندهٔ نقشه** بعد از قطع شدن از همان جا ادامه می‌دهد.

### دانلود (صفحهٔ Releases)
| فایل | چیست |
|---|---|
| `70mai-A800S-map-firmware-v4.1.zip` | فریمور: `FW_DR2800.bin` و `FORCEUPD.txt`، راهنمای نصب و راهنماها |
| `70mai-A800S_voice_pack_tr_es_pt_pl_v4.0.zip` | صداهای ترکی، اسپانیایی، پرتغالی و لهستانی (`MAP\nav\tr`، `es`، `pt`، `pl`)؛ برای فارسی، انگلیسی و روسی، یا با نقشهٔ Map Builder لازم نیست |
| `iran-map-1-z5-z15.zip` و `iran-map-2-z16.zip` | نقشهٔ آمادهٔ ایران و دوربین‌های کنترل سرعت (۱۱٬۱۹۶ دوربین) |
| `russia-map-*.zip` | نقشهٔ آمادهٔ روسیه (دوربین‌ها از OpenStreetMap) |
| `iran-navigation.zip` و `russia-navigation.zip` | فایل‌های مسیریابی نقشه‌های آماده: `MAP\route.bin` (مسیر)، `MAP\places.txt` (جست‌وجوی مکان)، `MAP\nav` (صداهای راهنما) |
| `70mai-MapBuilder-windows.zip` | برنامهٔ ویندوز برای ساختن نقشهٔ هر کشور |
| `70mai-A800S-official-2.2.31ww-recovery.zip` | فریمور رسمی 2.2.31ww برای بازیابی و برگشت |

### مقایسه با فریمور اصلی
| قابلیت | فریمور اصلی 2.2.31ww | این فریمور |
|---|---|---|
| ضبط ویدیو، ADAS، پایش پارک، اپ 70mai | ✅ | ✅ بدون تغییر |
| نقشهٔ آفلاین تمام‌صفحه روی صفحهٔ دوربین | ❌ | ✅ با نگه داشتن دکمهٔ چپ |
| نقشهٔ هر کشور | ❌ | ✅ با Map Builder ویندوز |
| مسیریابی آفلاین پیچ به پیچ با راهنمای صوتی | ❌ | ✅ مقصد از صفحهٔ وب؛ ایران و روسیه آماده، هر کشور با Map Builder |
| صفحهٔ قطب‌نما | ❌ | ✅ |
| هشدار دوربین کنترل سرعت | ❌ پایگاه دوربین ندارد | ✅ فقط دوربین‌های جاده و جهت خودتان |
| تابلوی سرعت مجاز و هشدار سرعت غیرمجاز | ❌ | ✅ |
| ترافیک زنده و گزارش پلیس (ایران، از راه هات‌اسپات گوشی) | ❌ | ✅ |
| زوم خودکار با سرعت | ❌ | ✅ |
| صفحهٔ تنظیمات نقشه روی دوربین | ❌ | ✅ ۲۹ گزینه |
| صفحهٔ مدیریت از مرورگر گوشی | ❌ فقط اپ | ✅ وضعیت، تنظیمات، پخش و دانلود ویدیو، لاگ |
| یادآور استراحت | ❌ | ✅ |
| زبان فارسی در منو و پیام‌های صوتی | ❌ | ✅ جای چینی سنتی |
| نقشه، صفحهٔ وب و صداها به ۷ زبان | ❌ | ✅ فارسی، انگلیسی، روسی، ترکی، اسپانیایی، پرتغالی، لهستانی |
| زبان نقشه و هشدارها جدا از منو | ❌ | ✅ هر کدام از ۷ زبان |
| لوگوی روشن و خاموش شدن دلخواه | ❌ | ✅ هر عکسی، از صفحهٔ وب |
| راه‌اندازی دوباره از منو | ❌ فقط دکمهٔ پاور | ✅ از نقشه و صفحهٔ وب |
| وای‌فای | فقط AP برای اپ | AP یا اتصال به هات‌اسپات گوشی (STA)؛ تغییر از منو، نقشه یا صفحهٔ وب همان لحظه |
| فرمت اجباری کارت وقتی فایل غیرویدیویی زیاد است | ❌ ضبط تا فرمت متوقف می‌شود | ✅ حذف شد؛ پوشهٔ نقشه مشکلی ندارد |
| شروع دوبارهٔ ضبط بعد از پارک طولانی | گاهی شروع نمی‌شود | ✅ نگهبان ضبط |
| ساعت و تاریخ | دستی یا با اپ گوشی | ✅ خودکار، از GPS و اینترنت |
| حساسیت ضربه در پارک | معمولی | ✅ سطح‌های حساس‌تر |
| سوار شدن بعد از بیدار شدن با ضربه | ❌ ویدیوی پارک و پیام «ویدیوی پارک تازه» | ✅ به ویدیوهای عادی می‌رود، بدون پیام |
| سهم کارت برای ویدیوی اضطراری و پارک | ثابت: اضطراری ۱۶٪، پارک هم‌سهم ضبط عادی | ✅ قابل تنظیم؛ سهم جدا برای پارک؛ پاک شدن یا نگه داشتن قدیمی‌ها |
| پیام‌های صوتی دوربین بعد از آپدیت | ❌ هر آپدیت خاموششان می‌کند | ✅ روشن، با کلید در صفحهٔ وب |
| telnet روت بدون رمز | ⚠️ همیشه روشن | ✅ خاموش؛ روشن کردن از صفحهٔ وب |
| اسکریپت `autorun_*.sh` از ریشهٔ کارت | ❌ | ✅ موقع روشن شدن اجرا می‌شود |
| تنظیمات بعد از آپدیت فریمور | ❌ به پیش‌فرض برمی‌گردد | ✅ از پشتیبان روی کارت برمی‌گردد |
| لاگ عیب‌یابی روی کارت | ❌ | ✅ `MAP\logs`، لاگ کامل در `MAP\logs\full` |

### نصب
1. **فریمور:** zip فریمور را باز کنید و `FW_DR2800.bin` و `FORCEUPD.txt` را در ریشهٔ کارت حافظه بگذارید. دوربین را با برق USB یا فندکی و **بدون زدن دکمه** روشن کنید. صفحهٔ به‌روزرسانی می‌آید و دوربین خودش دوباره روشن می‌شود.
2. **نقشه:** همهٔ zipهای نقشهٔ کشورتان را در ریشهٔ کارت باز کنید تا پوشهٔ `MAP` ساخته شود (`MAP\z5_0.map`، …، `MAP\roads.bin`). اگر جا کم است، فایل‌های بزرگ‌ترین زوم (مثلاً `z16`) را نگذارید.
3. **مسیریابی:** zip مسیریابی کشورتان را هم در ریشهٔ کارت باز کنید (`MAP\route.bin`، `MAP\places.txt`، `MAP\nav`).
4. **صدای ترکی، اسپانیایی، پرتغالی یا لهستانی:** بستهٔ صدا را هم در ریشهٔ کارت باز کنید (`MAP\nav\tr`، `es`، `pt`، `pl`). اگر نقشه را Map Builder ساخته، لازم نیست.
5. دوربین را روشن کنید. حدود ۲۰ ثانیه بعد نقشه آماده است.

### راهنمای قابلیت‌ها

**نقشه و دکمه‌ها**
- روی تصویر دوربین، **دکمهٔ چپ** (آیکن میکروفون) را حدود یک ثانیه نگه دارید تا نقشه بیاید. دوباره نگه دارید تا تصویر دوربین برگردد.
- روی نقشه: دکمهٔ **دوم** بزرگ‌نمایی، دکمهٔ **سوم** کوچک‌نمایی، دکمهٔ **چهارم (OK)** صفحهٔ تنظیمات.
- روی نقشه: موقعیت و جهت، سرعت، ساعت، نقطهٔ قرمز ضبط، دوربین‌ها (قرمز = سرعت، آبی = نظارتی) و اسم شهرها و خیابان‌ها.
- اگر صفحه خاموش است، اول یک بار دکمه را کوتاه بزنید.
- روی نقشه، **فشار کوتاه** دکمهٔ چپ بین نقشه ← راهنمای مسیر (فقط وقتی مقصد دارید) ← قطب‌نما می‌چرخد.

**مسیریابی**
- صفحهٔ وب را باز کنید (بخش «صفحهٔ مدیریت»)، زبانهٔ **مسیریابی**. مکان را با نامش جست‌وجو کنید، یا لینک نقشه یا مختصات را بچسبانید (در گوگل‌مپ، نشان، بلد و…: مکان را «اشتراک» یا «کپی مختصات» کنید) و **برو** را بزنید. با «ذخیرهٔ جای فعلی خودرو» مکانی مثل خانه را نگه دارید.
- صفحهٔ راهنمای مسیر خودش باز می‌شود: فلش و فاصلهٔ پیچ بعدی، سرعت، مسافت و زمان مانده و پیچ بعد از آن. راهنمای صوتی به زبان نقشه است.
- اگر از مسیر بیرون بروید، مسیر تازه خودش پیدا می‌شود. مسیر با رسیدن به مقصد، پارک کردن تا ۵۰۰ متری مقصد، یا **لغو مسیر** تمام می‌شود: در صفحهٔ وب، یا روی دوربین (OK روی نقشه و بعد دو بار دیگر OK).
- روی کارت `MAP\route.bin`، `MAP\places.txt` و `MAP\nav` لازم است (صفحهٔ Releases یا Map Builder). بدون `places.txt` جست‌وجوی نام کار نمی‌کند ولی لینک و مختصات کار می‌کنند.

**قطب‌نما**
- روی نقشه با فشار کوتاه تا قطب‌نما بیاید: جهت حرکت بالای صفحه، درجه و جهت به کلمه، و نقطهٔ جهت مقصد.

**هشدار دوربین هوشمند**
- فقط دوربین‌هایی که روی همان جاده و در جهت حرکت شما هستند. دوربین جادهٔ کناری یا لاین مخالف هشدار نمی‌دهد.
- فاصلهٔ هشدار با سرعت تنظیم می‌شود: حدود ۲۰ ثانیه پیش از رسیدن (۲۵۰ تا ۸۰۰ متر)، در طول جاده.
- هشدار فقط وقتی نقشه باز است کار می‌کند.

**سرعت مجاز و سرعت غیرمجاز**
- تابلوی گرد کنار سرعت، از محدودیت دوربین پیش رو یا از سرعت مجاز جاده در OpenStreetMap.
- اگر ۳ ثانیه بیش از حد مجاز (به‌اضافهٔ تلرانس) بروید، کادر سرعت قرمز و چشمک‌زن می‌شود و صدای «سرعت غیرمجاز» پخش می‌شود.

**ترافیک زنده و پلیس (فقط ایران)**
- دوربین باید به هات‌اسپات گوشی وصل باشد (پایین‌تر: «وای‌فای»). خیابان‌ها به رنگ ترافیک کشیده می‌شوند، جادهٔ بسته خط‌چین است و گزارش پلیس با صدا اعلام می‌شود.
- در این حالت اپ 70mai وصل نمی‌شود. مصرف اینترنت حدود ۲ مگابایت در ساعت است.

**صفحهٔ تنظیمات نقشه** (روی نقشه دکمهٔ OK؛ بالا/پایین انتخاب، OK تغییر، دکمهٔ چپ برگشت)

| تنظیم | کار | مقدارها |
|---|---|---|
| هشدار دوربین سرعت | روشن یا خاموش کردن هشدار دوربین‌ها | روشن / خاموش |
| صدای هشدار دوربین | فقط تصویر، یا تصویر و صدا | روشن / خاموش |
| زمان هشدار پیش از دوربین | چند ثانیه قبل از رسیدن | ۲۰ / ۳۰ / ۱۰ / ۱۵ ثانیه |
| دوربین چراغ قرمز و نظارتی | هشدار برای دوربین‌های غیر از سرعت | خاموش / روشن |
| هشدار سرعت غیرمجاز | کادر قرمز و صدا | روشن / خاموش |
| تلرانس سرعت | چقدر بالاتر از حد مجاز هشدار بدهد | +۵ / +۱۰ / +۱۵ / ۰ km/h |
| صدای سرعت در خیابان فرعی | صدای سرعت غیرمجاز وقتی محدودیت فقط از نقشه است | خاموش / روشن |
| صدای گزارش پلیس | اعلام صوتی گزارش پلیس | روشن / خاموش |
| فاصلهٔ هشدار پلیس | از چه فاصله‌ای | ۵۰۰ / ۸۰۰ / ۳۰۰ متر |
| لغو مسیر | مسیر را تمام می‌کند (کیلومتر مانده را نشان می‌دهد) | دو بار OK در ۵ ثانیه |
| راهنمای صوتی مسیر | همهٔ صداهای مسیر | روشن / خاموش |
| اعلام پیچ از چند صد متر قبل | «۵۰۰ متر دیگر به چپ بپیچید» پیش از پیچ | روشن / خاموش |
| باز شدن راهنمای مسیر با مقصد تازه | مقصد تازه صفحهٔ راهنمای مسیر را باز می‌کند | روشن / خاموش |
| زوم شروع | زوم نقشه موقع باز شدن | ۱۲ تا ۱۶ |
| زوم خودکار با سرعت | زیر ۴۰ km/h زوم ۱۶، تا ۸۰ زوم ۱۵، بالاتر ۱۴ | روشن / خاموش |
| نمایش دوربین‌ها روی نقشه | نقطه‌های دوربین | روشن / خاموش |
| ترافیک زنده | رنگ ترافیک روی خیابان‌ها | روشن / خاموش |
| به‌روزرسانی ترافیک | هر چند دقیقه | ۵ / ۱۰ / ۲ دقیقه |
| یادآور استراحت | بعد از چند دقیقه رانندگی پیوسته | ۱۲۰ / ۹۰ / ۱۸۰ / خاموش |
| زبان نقشه و صداها | مثل منوی دوربین، یا یک زبان ثابت | مثل منو / فارسی / English / Русский / Türkçe / Español / Português / Polski |
| پایش پارک تمام‌شب | خاموش شدن ۵ دقیقه بعد از پارک، یا تا صبح | خاموش / روشن |
| شروع ضبط بعد از پارک | اگر ضبط خودش شروع نشد، شروعش کند | روشن / خاموش |
| سهم ویدیوی اضطراری | چه مقدار از کارت فقط برای ویدیوهای اضطراری | ۱۶ / ۵ / ۱۰ / ۲۵٪ |
| پاک کردن اضطراری قدیمی | وقتی سهم پر شد قدیمی‌ترین پاک شود، یا همه بمانند | روشن / خاموش |
| سهم ویدیوی پارک | مشترک با ضبط عادی، یا سهم جدا | مشترک / ۵ / ۱۰ / ۲۰٪ |
| پاک کردن پارک قدیمی | با سهم جدا: قدیمی‌ترین پاک شود، یا همه بمانند | روشن / خاموش |
| حالت وای‌فای | اپ 70mai یا اینترنت هات‌اسپات | AP / STA (همان لحظه) |
| لاگ کامل (عیب‌یابی) | همهٔ کارهای دوربین در `MAP\logs\full` | روشن / خاموش |
| راه‌اندازی دوباره | ضبط بسته و دوربین دوباره روشن می‌شود | دو بار OK در ۵ ثانیه |
| اطلاعات دستگاه | نسخه، GPS، وای‌فای، ترافیک، دوربین‌ها، حافظه، آدرس صفحهٔ وب | — |

**صفحهٔ مدیریت از مرورگر گوشی**
- به وای‌فای دوربین وصل شوید و `http://192.168.1.1/map/` را باز کنید. در حالت هات‌اسپات، آدرس در «اطلاعات دستگاه» نوشته شده.
- وضعیت (سرعت، ضبط، GPS، کارت، وای‌فای)، همهٔ تنظیمات نقشه، تنظیمات مهم دوربین (با کلید ADAS، تنظیمات پارک، فضای کارت و پیام‌های صوتی؛ گروه‌بندی‌شده مثل منوی دوربین)، دکمهٔ «ذخیرهٔ اضطراری»، نام و رمز هات‌اسپات، telnet، پخش و دانلود ویدیوها، لاگ‌ها، لوگو، راه‌اندازی دوباره. زبان با دکمه‌های FA / EN / RU / TR / ES / PT / PL.
- رمز ورود ندارد؛ هر کس به وای‌فای دوربین وصل باشد به آن دسترسی دارد. حذف فایل ندارد.

**یادآور استراحت**
- بعد از ۲ ساعت رانندگی پیوسته (قابل تغییر) پیام و صدای «کمی استراحت کنید»، و هر ۳۰ دقیقه تکرار. ۱۵ دقیقه توقف یعنی استراحت.

**زبان‌ها**
- پیش‌فرض انگلیسی است. زبان منو را در تنظیمات دوربین عوض کنید. «فارسی» جای «چینی سنتی» (繁體中文) در فهرست است. منو، پیام‌های صوتی دوربین، هشدارها، نقشه و صفحهٔ وب همه با آن عوض می‌شوند.
- با «زبان نقشه و صداها» می‌توانید مثلاً منو را انگلیسی و نقشه و هشدارها را فارسی کنید.
- **ترکی، اسپانیایی، پرتغالی، لهستانی:** نقشه، صفحهٔ تنظیمات و صفحهٔ وب به همان زبان‌اند. صداها (هشدار دوربین، سرعت غیرمجاز، پلیس، یادآور استراحت، راهنمای مسیر) بستهٔ صدا روی کارت (`MAP\nav\tr`، `es`، `pt`، `pl`؛ بخش دانلود) یا نقشهٔ Map Builder می‌خواهند؛ بدون آن انگلیسی‌اند. منو و پیام‌های صوتی خود دوربین همان نسخهٔ 70mai است.
- اوکراینی روسی است؛ بقیهٔ زبان‌های منو (آلمانی، فرانسوی، ژاپنی، کره‌ای، تایلندی و…) برای نقشه انگلیسی‌اند.

**لوگوی روشن و خاموش شدن**
- صفحهٔ وب ← تنظیمات ← لوگو. هر عکسی از گوشی را انتخاب کنید؛ اندازه، چرخش و قالب خودکار درست می‌شود. «لوگوی پیش‌فرض» لوگوی 70mai را برمی‌گرداند.

**وای‌فای و هات‌اسپات گوشی (`config.txt`)**
- در ریشهٔ کارت فایل `config.txt` بسازید:
  ```
  wifi_mode=STA
  wifi_sta_ssid=نام هات‌اسپات
  wifi_sta_pass=رمز هات‌اسپات
  wifi_sta_band=2.4G
  ```
- روی هات‌اسپات ساعت خودش از اینترنت تنظیم می‌شود (`wifi_sta_time_sync=0` خاموشش می‌کند). منطقهٔ زمانی‌ای که در منوی دوربین نیست: `timezone=5:45`.
- آیفون: Personal Hotspot ← Maximize Compatibility روشن. اسم هات‌اسپات بهتر است بدون فاصله و علامت باشد.
- برای برگشت به اپ 70mai: `wifi_mode=AP`، یا از منو / صفحهٔ تنظیمات نقشه.

**تنظیمات پیشرفته (`MAP\mapd.cfg`)**
- `key = 139` دکمهٔ باز کردن نقشه (۱۰۳ دوم، ۱۰۸ سوم)، `zoom = 15`، `alert_s = 20`، `alert_min_m = 250`، `alert_max_m = 800`، `over_kmh = 5`، `over_s = 3`، `live = auto|off`، `live_refresh_s = 300`، `police_alert_m = 500`.
- فایل خالی `MAP\mapd_off`: نقشه کاملاً خاموش. فایل خالی `MAP\live_off`: ترافیک زنده خاموش.

**کارت حافظه**
- دوربین دیگر به‌خاطر پوشهٔ `MAP` فرمت اجباری نمی‌خواهد. اگر خودتان از منو فرمت کنید، `MAP` هم پاک می‌شود و باید دوباره کپی کنید.

**فضای کارت برای ویدیوی اضطراری و پارک** (صفحهٔ وب ← فضای کارت، یا تنظیمات نقشه)
- فریمور اصلی ۱۶٪ کارت را به ویدیوی اضطراری می‌دهد و ویدیوهای پارک با ضبط عادی هم‌سهم‌اند، پس رانندگی قدیمی‌ترین ویدیوهای پارک را هم پاک می‌کند.
- «سهم ویدیوی اضطراری»: ۵، ۱۰، ۱۶ یا ۲۵ درصد. «سهم ویدیوی پارک»: مشترک با عادی، یا سهم جدای ۵، ۱۰ یا ۲۰ درصد؛ با سهم جدا رانندگی هیچ‌وقت ویدیوی پارک را پاک نمی‌کند.
- «پاک کردن ... قدیمی»: روشن = وقتی سهم پر شد قدیمی‌ترین پاک می‌شود؛ خاموش = هیچ‌کدام پاک نمی‌شود و تا سهم پر است ویدیوهای تازه به‌عنوان ویدیوی عادی ذخیره می‌شوند.
- باقی کارت برای ضبط عادی است. تغییر همان لحظه اعمال می‌شود.

**پارک**
- سطح «ضبط ضربه در پارک» در این فریمور حساس‌تر است: زیاد = حساس‌ترین، متوسط = خیلی حساس، کم = همان «زیاد» فریمور اصلی. حساس‌تر یعنی بیدار شدن بیشتر (باد، کامیون، بستن در ماشین کناری) و مصرف بیشتر باتری.
- ضربه‌ای که در ۵ دقیقهٔ اول بعد از خاموش کردن ماشین بیاید، مثل فریمور اصلی ویدیوی عادی ضبط می‌شود.
- سوار شدن بعد از بیدار شدن دوربین با ضربه: اگر ماشین یا دوربین تا حدود ۲.۵ دقیقه بعد روشن شود، آن فیلم به ویدیوهای عادی می‌رود و پیام «ویدیوی پارک تازه» پخش نمی‌شود، حتی اگر چند ثانیه بعد ماشین را روشن کنید.

**سازندهٔ نقشه (ویندوز)**
- `70mai-MapBuilder.exe` را اجرا کنید (نصب لازم نیست). کشور یا منطقه، بیشترین زوم، زبان نام خیابان‌ها و کارت حافظه را انتخاب کنید و «ساختن نقشه» را بزنید.
- آخرین دادهٔ OpenStreetMap دانلود، نقشه روی کامپیوتر ساخته و در `MAP` کارت نوشته می‌شود. دوربین‌های سرعت از OpenStreetMap می‌آیند.
- کشورهای بزرگ (مثل روسیه) هم ساخته می‌شوند؛ چند ساعت طول می‌کشد و چند ده گیگابایت جای خالی روی کامپیوتر می‌خواهد. اگر کامپیوتر وسط کار خاموش شد، دوباره «ساختن نقشه» را بزنید: زوم‌های تمام‌شده نگه داشته می‌شوند.
- «فایل‌های مسیریابی» (پیش‌فرض روشن) `route.bin` و `places.txt` را هم می‌نویسد. صداهای هر ۷ زبان (`MAP\nav`) با هر نقشه نوشته می‌شوند.
- «اتصال‌های هم‌زمان دانلود» (پیش‌فرض ۴، تا ۸): Geofabrik به هر اتصال فقط حدود ۰.۲ تا ۰.۴ مگابایت در ثانیه می‌دهد، پس چند اتصال با هم سریع‌ترند. دانلود قطع‌شده از همان‌جا ادامه پیدا می‌کند.
- «استفاده از فایل دانلودشده (.osm.pbf)»: نقشه را از فایل `.osm.pbf` که خودتان دارید می‌سازد، حتی بدون اینترنت. نام فایل Geofabrik را نگه دارید (مثلاً `iran-latest.osm.pbf`) تا کشور شناخته شود.

**پشتیبان تنظیمات**
- دوربین تنظیمات منو، وای‌فای، زبان و لوگوهای دلخواه را در `MAP\settings_backup` روی کارت نگه می‌دارد (هر تغییر چند ثانیه بعد) و بعد از آپدیت فریمور خودش برمی‌گرداند. پشتیبان روی همان کارت است: با کارت دیگر یا بعد از پاک کردن `MAP` چیزی برنمی‌گردد.

**بازیابی و برگشت به فریمور رسمی**
- فایل `70mai-A800S-official-2.2.31ww-recovery.zip` فریمور رسمی 2.2.31ww برای بازیابی است.
- روش: ویدیوهای لازم را بردارید؛ پوشهٔ `MAP`، `config.txt` و `autorun_*.sh` را از کارت پاک کنید، چون فریمور رسمی با بیش از ۵۰۰ مگابایت فایل غیرویدیویی فرمت می‌خواهد (بهتر: کارت را FAT32 فرمت کنید)؛ `FW_DR2800.bin` و `FORCEUPD.txt` را در ریشهٔ کارت بگذارید و دوربین را با برق USB یا فندکی و بدون زدن دکمه روشن کنید.
- حتی وقتی دوربین دیگر بالا نمی‌آید هم کار می‌کند: این فریمور بوت‌لودر و کرنل رسمی را دست نمی‌زند و آپدیت از کارت پیش از سیستم اجرا می‌شود.
- اگر بعدش منو چینی شد (فارسی جای چینی سنتی بود)، زبان را از منو عوض کنید.

**لاگ و گزارش مشکل**
- `MAP\logs` روی کارت: `mapd_NNN.log` (نقشه و هشدارها)، `live_NNN.log` (ترافیک)، `wifi.log`، `logo.log`، و لاگ کامل در `MAP\logs\full` (برای هر روشن شدن یک پوشه). برای گزارش مشکل همین پوشه را بفرستید.
- گزارش مشکل: [Issues](../../issues) همین صفحه.

**حمایت:** اگر این پروژه به کارتان آمد، می‌توانید با رمزارز [حمایت کنید](#donate).

</div>

---

<a id="ru"></a>

## Русский

Неофициальная прошивка для видеорегистратора **70mai A800S (DR2800)** на основе официальной **2.2.31ww**. Запись видео такая же, как в официальной прошивке; всё новое работает рядом с ней.

### ⚠️ Прочтите перед установкой
- **Только для A800S (DR2800).** Не прошивайте другую модель.
- Прошивка неофициальная; устанавливайте на свой риск. Чтобы вернуться, или если камера больше не запускается, прошейте файл восстановления (официальная прошивка); см. «Восстановление».

### Новое в v4.1
**Часы и дата настраиваются сами**
- **По GPS:** примерно через 10 секунд устойчивого приёма GPS часы и дата камеры устанавливаются и остаются верными после выключения. Приложение на телефоне не нужно.
- **По интернету:** при подключении к точке доступа телефона часы сверяются и по интернету. Теперь это включено по умолчанию; `wifi_sta_time_sync=0` в `config.txt` отключает.
- **Часовой пояс:** выберите его в меню камеры; если часы уже идут на час вперёд (летнее время), это сохраняется. Если вашего пояса нет в меню, укажите его в `config.txt`, например `timezone=5:45`. В Иране камера с заводским GMT один раз переводится на GMT+3:30.
- После сверки по интернету камера больше не возвращается к UTC при следующем включении: имена и отметки времени видео показывают местное время.
- Часы на карте и время прибытия показывают местное время камеры в любой стране (раньше всегда было время Ирана).
- В первый раз часы могут сдвинуться на несколько часов; имена видео с этого момента идут по новому времени.

**Парковка**
- Выбранная чувствительность к ударам сохраняется и после пробуждения камеры от удара. Раньше до следующей поездки она падала до уровня официальной прошивки.
- Парковочное видео, которое ещё записывается, больше не перемещается, и при посадке после второго удара не звучит ложное сообщение «новое видео парковки».

**Другое**
- Полный журнал: в нём есть журнал часов (`clock.log`) и номера процессов.

### В v4.0
**Турецкий, испанский, португальский и польский**
- Карта, страница настроек карты, экраны маршрута и компаса, веб-страница и окно Map Builder теперь есть и на Türkçe, Español, Português (Бразилия) и Polski.
- Карта следует языку меню камеры (турецкий, испанский, португальский или польский), или выберите язык на странице настроек карты в пункте «Язык карты и голоса» — теперь в нём 8 вариантов. Украинский использует русский; японский, корейский, тайский и остальные языки меню — английский.
- **Голоса этих четырёх языков берутся из пакета голосов на карте памяти,** потому что в прошивке для них нет места: оповещения о камерах, превышение, полиция, напоминание об отдыхе и подсказки маршрута, по 57 файлов на язык в `MAP\nav\tr`, `es`, `pt` и `pl`. Распакуйте `70mai-A800S_voice_pack_tr_es_pt_pl_v4.0.zip` в корень карты памяти. Map Builder записывает эти файлы с каждой картой, так что карте из него пакет не нужен.
- Без пакета текст остаётся на вашем языке, а голос — английский.
- При открытии карты голоса копируются в память камеры, и занятая карта памяти не обрывает подсказку.
- Веб-страница: кнопки TR, ES, PT и PL рядом с FA, EN и RU.
- Map Builder: названия улиц и на португальском и польском.

### В v3.9.4
**Навигация**
- **Отмена маршрута на самой камере, без телефона:** OK на карте или на экране маршрута открывает настройки на пункте «Отменить маршрут»; нажмите OK ещё два раза.
- **Новые настройки** (камера и веб-страница): голосовые подсказки маршрута вкл/выкл, заранее о манёврах («через 500 м поверните налево») вкл/выкл, экран маршрута при новом пункте вкл/выкл.
- **Припарковались рядом с пунктом назначения** (до 500 м, машина выключена): маршрут завершается сам. Пока машина выключена, подсказки маршрута молчат.
- Голосовые подсказки звучат вовремя, даже когда карта памяти занята.

**Парковка**
- **Посадка после пробуждения камеры от удара:** сообщение «новое видео парковки» больше не звучит, даже если машину завели через несколько секунд, и ролик уходит в обычные видео. Для настоящего события на парковке сообщение звучит, как раньше, при следующем включении машины.

**Прочее**
- Карта памяти, которая на время перестала отвечать, больше не может перезапустить камеру, пока открыта карта.
- Пробки: каждый тайл пробок читается один раз, а не каждые 5 секунд, и старые пробки убираются с карты.
- Красная точка записи (карта и веб-страница) видна и во время записи экстренного видео.
- Английский и русский: «Пробки N мин назад» пишется слева направо.
- Веб-страница: две настройки, сохранённые одновременно, сохраняются обе.

### В v3.9.1
**Навигация (офлайн, с подсказками на каждом повороте)**
- **Пункт назначения задаётся на веб-странице** (вкладка «Маршрут»): поиск города, села, района, площади, больницы и т. п., вставка ссылки на карту или координат, сохранённые места (например «Дом», сохранённый там, где стоит машина) и недавние пункты. Маршрут камера строит сама, без интернета.
- **Экран ведения по маршруту:** большая стрелка следующего манёвра и расстояние до него, скорость, оставшиеся расстояние и время, и манёвр после него. Появляется сам, когда задан пункт назначения; по прибытии возвращается карта.
- **Манёвры:** налево, направо, плавно налево или направо, съезд с магистрали налево или направо, держитесь левее или правее на развилке, круговое движение с номером съезда, разворот. Запреты поворотов из OpenStreetMap соблюдаются.
- **Голосовые подсказки** на русском, английском или персидском (язык карты), даже когда на экране изображение камеры.
- **Съехали с маршрута — новый строится сам.** Пункт назначения сохраняется после выключения камеры, пока вы не приедете или не отмените его.
- Линия маршрута и следующий манёвр видны и на карте.
- На карте памяти нужны `MAP\route.bin`, `MAP\places.txt` и голосовые подсказки в `MAP\nav`: для Ирана и России готовы на странице Releases; для любой страны их делает Map Builder.

**Компас**
- Направление движения вверху, курс в градусах и словами (С, СВ и т. д.) и направление на пункт назначения по прямой.
- На карте **короткое нажатие** левой кнопки переключает карта → ведение по маршруту (если задан пункт назначения) → компас. Удержание по-прежнему возвращает изображение камеры.

**Парковка**
- **Посадка в машину после пробуждения камеры от удара:** если машина (или камера) включается в течение примерно 2,5 минут, ролик с вашей посадкой уходит в обычные видео, и сообщение «новое видео парковки» не звучит.

**Map Builder**
- Делает и файлы навигации (маршруты, поиск мест, голосовые подсказки): флажок «Файлы навигации», включён по умолчанию.
- Загрузка в несколько соединений (по умолчанию 4, до 8); с Geofabrik обычно в 2–3 раза быстрее.
- «Взять скачанный файл (.osm.pbf)»: сборка из уже скачанного файла, в том числе на компьютере без интернета.

### В v3.7.2
- **Запуск машины сразу после пробуждения камеры от удара** (например, открыли дверь и сразу завели): раньше экран до конца поездки оставался на логотипе. Теперь появляется обычный экран; в этом случае изображение и запись начинаются примерно через 20 секунд после включения.
- **Собственный знак и оповещение о камерах официальной прошивки больше никогда не показываются;** оповещения и знак камер — только от карты.
- **Удар на парковке:** программа меню запускается только после начала записи парковки, чтобы видео удара не сохранялось как обычное.
- **Выключение машины:** сообщение «переход в режим парковки» звучит полностью, затем финальный сигнал; камера выключается примерно на 3 секунды позже.
- Полный журнал: новый файл `boot_wait.log` (при пробуждении от удара: когда и почему запустилась программа меню).

### В v3.6
- **Настройки сохраняются после обновления прошивки.** Любое обновление прошивки (и официальное) стирает память настроек камеры. Теперь камера хранит настройки меню, Wi-Fi, язык и свои логотипы в `MAP\settings_backup` на карте памяти и сама возвращает их после обновления. Работает со следующего обновления: установка самой v3.6 ещё один раз сбросит настройки.
- В архиве прошивки также есть инструкции по веб-странице, языкам, точке доступа iPhone и полному журналу (на персидском).
- **Сохранение логотипа:** ошибка записи во внутреннюю память, которая приходит с небольшой задержкой, теперь тоже замечается, и логотип записывается заново.
- «Запись после удара начинается раньше» (v3.5.1) убрано: это не давало эффекта, камера начинает запись только после чтения списка файлов на карте (около 6 с).

### В v3.5.1
**Парковка**
- **Удар на стоянке сохраняется как видео парковки.** Раньше камера иногда принимала пробуждение за обычное включение и клала ролик к обычным видео.
- **Удары распознаются чувствительнее.** Уровни «Запись ударов на стоянке» теперь: Высокая = самая чувствительная (будит даже лёгкий удар), Средняя = очень чувствительная, Низкая = «Высокая» официальной прошивки.
- **Запись после удара начинается раньше:** камера больше не ждёт загрузки экрана и меню.

**Место на карте памяти** (новая группа «Место на карте» на странице управления, а также в настройках карты)
- **Доля экстренных видео:** 5 / 10 / 16 / 25 % карты (16 % как в официальной прошивке).
- **Доля видео парковки:** общая с обычной записью (как в официальной прошивке) или своя: 5 / 10 / 20 %. Со своей долей езда никогда не стирает видео парковки.
- **Стирать старые видео при заполнении или хранить их** — отдельно для экстренных и парковки. «Хранить»: старые видео этого вида не стираются; пока доля заполнена, новые сохраняются как обычные видео, так что ничего не теряется.
- Обычной записи достаётся остальная часть карты. Изменения применяются сразу.

**Голосовые сообщения и страница управления**
- **Голосовые сообщения камеры работают** («переход в режим парковки», «новое видео парковки», звуки кнопок); раньше каждое обновление их выключало. Переключатель — на странице управления в разделе «Система». Оповещения карты и о камерах скорости от него не зависят.
- **Настройки на странице управления сгруппированы как в меню камеры:** Видео, Мониторинг парковки, Место на карте, ADAS, Камеры скорости и полиция, Карта и пробки, Система, Логотип, Перезагрузка.
- **Кнопка «Экстренное сохранение»** на странице управления: то же, что экстренная кнопка камеры (текущий ролик с начала и до 30 секунд после сохраняется в папке Event).
- Собственное оповещение и значок камер скорости официальной прошивки больше не появляются рядом с оповещениями карты.

**Языки и журналы**
- **Персидский теперь стоит на месте китайского традиционного (繁體中文);** турецкий снова турецкий.
- **Полный журнал** на карте памяти (`MAP\logs\full`, папка на каждое включение): всё, что делает камера, со временем — для сообщений о проблемах. По умолчанию включён; переключатель в настройках карты и на странице управления. Пароль Wi-Fi не записывается.
- Логотип включения записывается заново, если внутренняя память камеры сообщает об ошибке записи.

### В v2.5
- **Английский по умолчанию:** при первом запуске камеры с этой версией меню, голосовые сообщения, карта, оповещения и страница управления переключаются на английский. Это происходит один раз; выбранный потом язык сохраняется, в том числе после следующих обновлений.

### В v2.4
- **Помощь водителю (ADAS):** главный переключатель на странице управления. В официальной прошивке он выключен, и пока он выключен, предупреждения о выезде из полосы, о сближении и о начале движения впереди не работают, даже если показаны включёнными. Страница также показывает, откалибрована ли камера; калибровка — в меню камеры.
- **Telnet со страницы управления:** включение и выключение (для диагностики; по умолчанию выключен).
- **Настройки парковки на странице управления** получили понятные названия и пояснения: «Парковка: камера включена всю ночь», «Запись ударов на стоянке» и «Чувствительность к ударам в движении».
- **Логотип (с v2.3):** сохранение логотипа на некоторых камерах давало `File exists`. Теперь файл логотипа перезаписывается на месте, а результат пишется в `MAP\logs\logo.log`.

### В v2.2
- **Wi-Fi:** меню камеры, настройки карты и страница управления переключают Wi-Fi сразу; из серии нажатий выполняется только последнее, меню больше не зависает. Состояние (переключение, поиск точки доступа) — в «Сведениях» и на странице.
- **Настройки камеры со страницы управления** больше не сбрасываются после выключения.
- **Раздел логотипа** на странице управления виден (телефоны держали старую копию страницы).
- **Пробки** снова работают: Balad перенёс тайлы на CDN Sotoon.
- **Map Builder** продолжает с места остановки.

### Загрузки (страница Releases)
| Файл | Что это |
|---|---|
| `70mai-A800S-map-firmware-v4.1.zip` | Прошивка: `FW_DR2800.bin` и `FORCEUPD.txt`, инструкция по установке и руководства |
| `70mai-A800S_voice_pack_tr_es_pt_pl_v4.0.zip` | Голоса на турецком, испанском, португальском и польском (`MAP\nav\tr`, `es`, `pt`, `pl`); для русского, английского и персидского, а также с картой из Map Builder не нужен |
| `iran-map-1-z5-z15.zip`, `iran-map-2-z16.zip` | Готовая карта Ирана с камерами (11 196) |
| `russia-map-*.zip` | Готовая карта России (камеры из OpenStreetMap) |
| `iran-navigation.zip`, `russia-navigation.zip` | Файлы навигации для готовых карт: `MAP\route.bin` (маршруты), `MAP\places.txt` (поиск мест), `MAP\nav` (голосовые подсказки) |
| `70mai-MapBuilder-windows.zip` | Программа для Windows: карта любой страны |
| `70mai-A800S-official-2.2.31ww-recovery.zip` | Официальная прошивка 2.2.31ww для восстановления и возврата |

### Сравнение с официальной прошивкой
| Функция | Официальная 2.2.31ww | Эта прошивка |
|---|---|---|
| Запись, ADAS, парковочный режим, приложение 70mai | ✅ | ✅ без изменений |
| Офлайн-карта на весь экран камеры | ❌ | ✅ удерживайте левую кнопку |
| Карта любой страны | ❌ | ✅ с Map Builder для Windows |
| Офлайн-навигация с голосовыми подсказками | ❌ | ✅ пункт назначения с веб-страницы; Иран и Россия готовы, любая страна через Map Builder |
| Экран компаса | ❌ | ✅ |
| Оповещения о камерах скорости | ❌ нет базы камер | ✅ только камеры на вашей дороге и в вашем направлении |
| Знак ограничения скорости и предупреждение о превышении | ❌ | ✅ |
| Пробки и сообщения о полиции (Иран, через точку доступа телефона) | ❌ | ✅ |
| Автомасштаб по скорости | ❌ | ✅ |
| Страница настроек карты на камере | ❌ | ✅ 29 настроек |
| Страница управления в браузере телефона | ❌ только приложение | ✅ состояние, настройки, просмотр и загрузка видео, журналы |
| Напоминание об отдыхе | ❌ | ✅ |
| Персидское меню и голосовые сообщения | ❌ | ✅ вместо китайского традиционного |
| Карта, веб-страница и голос на 7 языках | ❌ | ✅ русский, английский, персидский, турецкий, испанский, португальский, польский |
| Язык карты и оповещений отдельно от меню | ❌ | ✅ любой из 7 |
| Свой логотип включения и выключения | ❌ | ✅ любая картинка, со страницы управления |
| Перезагрузка из меню | ❌ только кнопкой питания | ✅ с карты и со страницы управления |
| Wi-Fi | только точка доступа для приложения | точка доступа или подключение к телефону (STA); переключение из меню, карты или страницы сразу |
| Принудительное форматирование карты при большом объёме не-видео файлов | ❌ запись стоит до форматирования | ✅ убрано; папка карты не мешает |
| Запись после долгой стоянки | иногда не начинается | ✅ страж записи |
| Часы и дата | вручную или через приложение | ✅ сами, по GPS и интернету |
| Чувствительность к ударам на стоянке | обычная | ✅ более чувствительные уровни |
| Посадка в машину после пробуждения от удара | ❌ видео парковки и сообщение «новое видео парковки» | ✅ уходит в обычные видео, без сообщения |
| Место на карте для экстренных видео и парковки | фиксировано: экстренные 16 %, парковка делит место с обычной записью | ✅ настраивается; своя доля для парковки; стирать или хранить старые видео |
| Голосовые сообщения камеры после обновления | ❌ каждое обновление их выключает | ✅ включены, переключатель на странице управления |
| Root telnet без пароля | ⚠️ всегда включён | ✅ выключен; включается со страницы управления |
| Скрипты `autorun_*.sh` из корня карты памяти | ❌ | ✅ запускаются при включении |
| Настройки после обновления прошивки | ❌ сбрасываются | ✅ возвращаются из копии на карте |
| Журналы для диагностики на карте памяти | ❌ | ✅ `MAP\logs`, полный журнал в `MAP\logs\full` |

### Установка
1. **Прошивка:** распакуйте архив и положите `FW_DR2800.bin` и `FORCEUPD.txt` в корень карты памяти. Включите камеру от USB или прикуривателя **не нажимая кнопок**. Появится экран обновления, и камера перезапустится сама.
2. **Карта:** распакуйте все архивы карты вашей страны в корень карты памяти, чтобы появилась папка `MAP` (`MAP\z5_0.map` … `MAP\roads.bin`). Мало места? Не копируйте файлы самого крупного масштаба (например, `z16`).
3. **Навигация:** распакуйте туда же архив навигации вашей страны (`MAP\route.bin`, `MAP\places.txt`, `MAP\nav`).
4. **Голос на турецком, испанском, португальском или польском:** распакуйте туда же пакет голосов (`MAP\nav\tr`, `es`, `pt`, `pl`). Не нужен, если карту сделал Map Builder.
5. Включите камеру. Карта готова примерно через 20 секунд.

### Руководство по функциям

**Карта и кнопки**
- На изображении камеры **удерживайте левую кнопку** (значок микрофона) около секунды, чтобы открыть карту. Ещё раз, чтобы вернуться.
- На карте: **2-я** кнопка приближает, **3-я** отдаляет, **4-я (OK)** открывает настройки.
- На экране: положение и направление, скорость, часы, красная точка записи, камеры (красные = скорость, синие = наблюдение), названия городов и улиц.
- Если экран погас, сначала коротко нажмите кнопку.
- На карте **короткое нажатие** левой кнопки переключает карта → ведение по маршруту (только с пунктом назначения) → компас.

**Навигация**
- Откройте веб-страницу (см. «Страница управления»), вкладка **Маршрут**. Найдите место по названию или вставьте ссылку на карту или координаты (в Google Maps, Яндекс Картах и т. п.: «Поделиться» или «Копировать координаты») и нажмите **Поехать**. «Сохранить текущее место машины» запоминает место, например Дом.
- Экран ведения по маршруту появляется сам: стрелка и расстояние следующего манёвра, скорость, оставшиеся расстояние и время и манёвр после него. Голосовые подсказки — на языке карты.
- Если съехать с маршрута, новый строится сам. Маршрут завершается по прибытии, при парковке ближе 500 м от пункта назначения или кнопкой **Отменить маршрут**: на веб-странице или на камере (OK на карте, затем ещё два раза OK).
- Нужны `MAP\route.bin`, `MAP\places.txt` и `MAP\nav` на карте памяти (страница Releases или Map Builder). Без `places.txt` поиск по названию не работает, ссылки и координаты работают.

**Компас**
- Короткими нажатиями на карте дойдите до компаса: направление движения вверху, курс в градусах и словами и точка направления на пункт назначения.

**Умные оповещения о камерах**
- Только камеры на вашей дороге и в вашем направлении; камера на соседней улице или встречной полосе молчит.
- Расстояние оповещения зависит от скорости: примерно за 20 секунд до камеры (250-800 м), по дороге.
- Оповещения работают, пока открыта карта.

**Ограничение скорости и превышение**
- Круглый знак рядом со скоростью: от камеры впереди или из ограничения дороги в OpenStreetMap.
- 3 секунды выше ограничения (плюс допуск): поле скорости мигает красным и звучит «превышение скорости».

**Пробки и полиция (только Иран)**
- Камера должна быть подключена к точке доступа телефона (см. «Wi-Fi»). Улицы окрашены по пробкам, перекрытые дороги пунктиром, сообщения о полиции озвучиваются.
- Приложение 70mai в этом режиме не подключается. Около 2 МБ трафика в час.

**Страница настроек карты** (OK на карте; вверх/вниз выбор, OK изменить, левая кнопка назад)

| Настройка | Что делает | Значения |
|---|---|---|
| Оповещение о камерах | Включить или выключить оповещения | вкл / выкл |
| Голос оповещения | Только картинка или картинка и голос | вкл / выкл |
| Время оповещения | За сколько секунд до камеры | 20 / 30 / 10 / 15 с |
| Камеры на светофорах и наблюдения | Оповещать и о них | выкл / вкл |
| Предупреждение о превышении | Красное поле и голос | вкл / выкл |
| Допуск скорости | Насколько выше ограничения | +5 / +10 / +15 / 0 км/ч |
| Голос о превышении на второстепенных дорогах | Когда ограничение только из карты | выкл / вкл |
| Голос о полиции | Озвучивать сообщения о полиции | вкл / выкл |
| Расстояние оповещения о полиции | За сколько метров | 500 / 800 / 300 м |
| Отменить маршрут | Завершает маршрут (показывает, сколько км осталось) | OK два раза за 5 с |
| Голосовые подсказки | Все звуки маршрута | вкл / выкл |
| Заранее о манёврах | «Через 500 м поверните налево» перед манёвром | вкл / выкл |
| Экран маршрута при новом пункте | Новый пункт назначения открывает экран маршрута | вкл / выкл |
| Начальный масштаб | Масштаб при открытии карты | 12-16 |
| Автомасштаб по скорости | до 40 км/ч z16, до 80 z15, быстрее z14 | вкл / выкл |
| Камеры на карте | Точки камер | вкл / выкл |
| Пробки | Цвет пробок на улицах | вкл / выкл |
| Обновление пробок | Каждые N минут | 5 / 10 / 2 мин |
| Напоминание об отдыхе | Через N минут езды | 120 / 90 / 180 / выкл |
| Язык карты и голоса | Как в меню камеры или постоянный | как в меню / персидский / английский / русский / турецкий / испанский / португальский / польский |
| Парковочный режим всю ночь | Выключение через 5 минут стоянки или работа всю ночь | выкл / вкл |
| Запуск записи после стоянки | Запускает запись, если она не началась сама | вкл / выкл |
| Доля экстренных видео | Сколько места карты только для экстренных видео | 16 / 5 / 10 / 25 % |
| Стирать старые экстренные | При заполнении стирать самые старые или хранить все | вкл / выкл |
| Доля видео парковки | Общая с обычной записью или своя | общая / 5 / 10 / 20 % |
| Стирать старые парковочные | Со своей долей: стирать самые старые или хранить все | вкл / выкл |
| Режим Wi-Fi | Приложение 70mai или интернет телефона | AP / STA (сразу) |
| Полный журнал | Всё, что делает камера, в `MAP\logs\full` | вкл / выкл |
| Перезагрузка | Закрывает запись и перезапускает камеру | OK дважды за 5 с |
| Сведения об устройстве | Версия, GPS, Wi-Fi, пробки, камеры, память, адрес страницы | — |

**Страница управления в браузере телефона**
- Подключитесь к Wi-Fi камеры и откройте `http://192.168.1.1/map/`. В режиме точки доступа телефона адрес указан в «Сведениях об устройстве».
- Состояние (скорость, запись, GPS, карта памяти, Wi-Fi), все настройки карты, основные настройки камеры (с переключателем ADAS, настройками парковки, местом на карте и голосовыми сообщениями; сгруппированы как в меню камеры), кнопка «Экстренное сохранение», имя и пароль точки доступа, telnet, просмотр и загрузка видео, журналы, логотип, перезагрузка. Язык: кнопки FA / EN / RU / TR / ES / PT / PL.
- Пароля нет: пользоваться может любой, кто подключён к Wi-Fi камеры. Удалять файлы нельзя.

**Напоминание об отдыхе**
- После 2 часов непрерывной езды (настраивается) сообщение и голос «сделайте перерыв», повтор каждые 30 минут. Остановка на 15 минут считается отдыхом.

**Языки**
- По умолчанию английский. Язык меню меняется в настройках камеры («персидский» стоит на месте китайского традиционного, 繁體中文). Меню, голосовые сообщения, оповещения, карта и страница управления следуют ему.
- «Язык карты и голоса» позволяет, например, английское меню и персидские карту и оповещения.
- **Турецкий, испанский, португальский, польский:** карта, страница настроек и веб-страница на этом языке. Голосам (оповещения о камерах, превышение, полиция, напоминание об отдыхе, подсказки маршрута) нужен пакет голосов на карте памяти (`MAP\nav\tr`, `es`, `pt`, `pl`; см. «Загрузки») или карта из Map Builder; без него они на английском. Меню и голосовые сообщения самой камеры — от 70mai.
- Украинский использует русский; остальные языки меню (немецкий, французский, японский, корейский, тайский и др.) — английский для карты.

**Логотип включения и выключения**
- Страница управления → Настройки → Логотип. Выберите любую картинку; размер, поворот и формат подгоняются сами. «Логотип по умолчанию» возвращает логотип 70mai.

**Wi-Fi и точка доступа телефона (`config.txt`)**
- Создайте `config.txt` в корне карты памяти:
  ```
  wifi_mode=STA
  wifi_sta_ssid=имя точки доступа
  wifi_sta_pass=пароль точки доступа
  wifi_sta_band=2.4G
  ```
- На точке доступа часы сверяются по интернету сами (`wifi_sta_time_sync=0` отключает). Часовой пояс, которого нет в меню камеры: `timezone=5:45`.
- iPhone: Режим модема → включите «Максимальная совместимость». Имя точки доступа лучше без пробелов и символов.
- Вернуться к приложению 70mai: `wifi_mode=AP`, или в меню / настройках карты.

**Расширенные настройки (`MAP\mapd.cfg`)**
- `key = 139` кнопка открытия карты (103 2-я, 108 3-я), `zoom = 15`, `alert_s = 20`, `alert_min_m = 250`, `alert_max_m = 800`, `over_kmh = 5`, `over_s = 3`, `live = auto|off`, `live_refresh_s = 300`, `police_alert_m = 500`.
- Пустой файл `MAP\mapd_off`: карта полностью выключена. Пустой файл `MAP\live_off`: пробки выключены.

**Карта памяти**
- Папка `MAP` больше не вызывает принудительное форматирование. Если вы сами отформатируете карту из меню, `MAP` тоже удалится; скопируйте её снова.

**Место на карте для экстренных видео и парковки** (страница управления → Место на карте, или настройки карты)
- Официальная прошивка отводит экстренным видео 16 % карты, а видео парковки делят место с обычной записью, поэтому при езде стираются и самые старые видео парковки.
- «Доля экстренных видео»: 5, 10, 16 или 25 %. «Доля видео парковки»: общая с обычной или своя 5, 10 или 20 %; со своей долей езда никогда не стирает видео парковки.
- «Стирать старые ...»: вкл = при заполнении стирается самое старое; выкл = ничего не стирается, и пока доля заполнена, новые видео сохраняются как обычные.
- Обычной записи достаётся остальное. Изменения применяются сразу.

**Парковка**
- Уровни «Запись ударов на стоянке» в этой прошивке чувствительнее: Высокая = самая чувствительная, Средняя = очень чувствительная, Низкая = «Высокая» официальной прошивки. Чем чувствительнее, тем чаще пробуждения (ветер, грузовики, дверь соседней машины) и больше расход батареи.
- Удар в первые 5 минут после выключения машины записывается как обычное видео, как в официальной прошивке.
- Посадка после пробуждения камеры от удара: если машина или камера включается в течение примерно 2,5 минут, этот ролик уходит в обычные видео и сообщение «новое видео парковки» не звучит, даже если машину завели через несколько секунд.

**Map Builder (Windows)**
- Запустите `70mai-MapBuilder.exe` (установка не нужна). Выберите страну или регион, наибольший масштаб, язык названий улиц и карту памяти, затем «Собрать карту».
- Программа загружает свежие данные OpenStreetMap, рисует карту на ПК и записывает её в `MAP` на карте памяти. Камеры скорости берутся из OpenStreetMap.
- Большие страны (например, Россия) тоже собираются; это занимает часы и десятки ГБ свободного места на ПК. Если ПК выключился посреди работы, снова нажмите «Собрать карту»: готовые масштабы сохраняются.
- «Файлы навигации» (включено по умолчанию) записывает также `route.bin` и `places.txt`. Голосовые подсказки всех 7 языков (`MAP\nav`) записываются с каждой картой.
- «Соединений для загрузки» (по умолчанию 4, до 8): Geofabrik отдаёт на одно соединение лишь около 0,2–0,4 МБ/с, поэтому несколько соединений быстрее. Прерванная загрузка продолжается с того же места.
- «Взять скачанный файл (.osm.pbf)»: собирает карту из уже скачанного `.osm.pbf`, в том числе без интернета. Сохраните имя файла Geofabrik (например `russia-latest.osm.pbf`), чтобы страна определилась.

**Копия настроек**
- Камера хранит настройки меню, Wi-Fi, язык и свои логотипы в `MAP\settings_backup` на карте памяти (каждое изменение через несколько секунд) и сама возвращает их после обновления прошивки. Копия лежит на этой карте: с другой картой или после удаления `MAP` ничего не вернётся.

**Восстановление и возврат к официальной прошивке**
- `70mai-A800S-official-2.2.31ww-recovery.zip` — официальная прошивка 2.2.31ww для восстановления.
- Как: сохраните нужные видео; удалите с карты `MAP`, `config.txt` и `autorun_*.sh`, потому что официальная прошивка требует форматирования при более чем 500 МБ не-видео файлов (лучше отформатировать карту в FAT32); положите `FW_DR2800.bin` и `FORCEUPD.txt` в корень и включите камеру от USB или прикуривателя, не нажимая кнопок.
- Работает, даже если камера больше не запускается: эта прошивка не трогает официальные загрузчик и ядро, а обновление с карты идёт до загрузки системы.
- Если после этого меню стало китайским (персидский был на месте китайского традиционного), смените язык в меню.

**Журналы и сообщение о проблеме**
- `MAP\logs` на карте памяти: `mapd_NNN.log` (карта и оповещения), `live_NNN.log` (пробки), `wifi.log`, `logo.log` и полный журнал в `MAP\logs\full` (папка на каждое включение). Пришлите эту папку вместе с описанием проблемы.
- Сообщить о проблеме: [Issues](../../issues).

**Поддержка:** если проект вам пригодился, можно [поддержать его криптовалютой](#donate).

---

<a id="donate"></a>

## Donate · حمایت · Поддержать

If this firmware or the Map Builder is useful to you, a donation helps keep it going. Thank you!
<div dir="rtl">اگر این فریمور یا سازندهٔ نقشه به کارتان آمد، حمایت شما به ادامهٔ کار کمک می‌کند. ممنون!</div>
Если прошивка или Map Builder вам пригодились, поддержка поможет развивать проект. Спасибо!

| Currency | Network | Address |
|---|---|---|
| USDT | TRON (TRC20) | `TLmPzcn57Row4WEo8MM5U898eD5Wmjosur` |
| TRX | TRON | `TLmPzcn57Row4WEo8MM5U898eD5Wmjosur` |
| TON (Gram) | TON | `UQDajG9zCNak_fytodSOqsIOT_1U-faYB3mWatu2wJBA67tT` |
| BTC | Bitcoin | `bc1qcuhkp8ymdsxrgj7yp0xz9l246yf0t395nvhxvz` |

Send USDT only on the **TRON (TRC20)** network; other networks will lose the coins.
<div dir="rtl">USDT را فقط روی شبکهٔ <b>TRON (TRC20)</b> بفرستید؛ روی شبکهٔ دیگر از دست می‌رود.</div>
USDT отправляйте только в сети **TRON (TRC20)**; в другой сети монеты будут потеряны.

---

## Credits and licences
- Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, ODbL; extracts from [Geofabrik](https://download.geofabrik.de/).
- Live traffic in Iran: [Balad](https://balad.ir/).
- Fonts: [Vazir](https://github.com/rastikerdar/vazir-font) and [Noto Sans](https://notofonts.github.io/) (SIL Open Font License).
- TLS: [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) 3.6.2 (Apache-2.0).
- Base: the official 70mai A800S firmware 2.2.31ww, with boot scripts from the [Kitchen](https://github.com/boba-nopasaran-dr2800/Kitchen) custom firmware (`config.txt`, STA Wi-Fi, autorun). 70mai is a trademark of its owner; this project is not affiliated with 70mai.
