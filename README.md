# Open Skies: real places for Nuclear Option

Map files for the Open Skies series of real-world maps for Nuclear Option. Every map here was built with
**[Open Skies](https://github.com/metasprojects/open-skies)**, our free, open-source (MIT) map maker: pick a place
on Earth and it builds the terrain, coastline, roads, towns, forests and airbases from open data. Make your own.

<!-- nevada-map:start -->
**New: Nevada Test Ranges** is in the Mod Manager: tick it there, or [download the map directly](https://github.com/metasprojects/open-skies-releases/releases/download/nevada-test-ranges-v1.0.0/nevada-test-ranges.zip) (1.08 GB).
Then subscribe to its [missions on the Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3855994474).
<!-- nevada-map:end -->

**Nuclear Option 0.35:** every map here works on game 0.35 with **NOCustomMaps 1.5.0 or newer** (1.5.1 is the latest). NOCustomMaps 1.4.2 and older
load no custom maps on 0.35. Get [NOCustomMaps 1.5.1](https://github.com/metasprojects/NOCustomMaps/releases/tag/v1.5.1-meta.1)
(put `NOCustomMaps.dll` in `BepInEx/plugins/NOCustomMaps/`, replacing the old one), or press Install mods in the
[Open Skies app](https://github.com/metasprojects/open-skies) 0.2.2, which updates it for you. The maps themselves
are unchanged: no new download.

**Easiest install: the Nuclear Option Mod Manager (NOMM).** Tick NOCustomMaps and the map. Manual install: unzip the
map's `.nomapz` into `BepInEx/plugins/NOCustomMaps/maps/` (NOCustomMaps 1.5.0 or newer on game 0.35).

**Missions:** each map has four (free flight, a strike, a main battle, PvP escalation); Nevada Test Ranges has fifteen ([Steam Workshop collection](https://steamcommunity.com/sharedfiles/filedetails/?id=3855994474)). Subscribe to them on the
Steam Workshop (each map's release links them), or download the map's
`<map>-missions.zip` from its release and unzip it into `%USERPROFILE%\AppData\LocalLow\Shockfront\NuclearOption\Missions\`.

| Map | Release tag | Map file | Size | Missions | Registers as |
|---|---|---|---|---|---|
| Taiwan Strait | `taiwanstrait-v0.1.0` | `taiwanstrait.zip` | 0.88 GB | `taiwanstrait-missions.zip` | `cm.taiwanstrait.b73da2c1` |
| Korean Peninsula | `korea-v0.1.0` | `korea.zip` | 1.86 GB | `korea-missions.zip` | `cm.korea.ba8a8f17` |
| Falkland Islands | `falklands-v0.1.0` | `falklands.zip` | 0.53 GB | `falklands-missions.zip` | `cm.falklands.ad716ba9` |
| Strait of Hormuz | `hormuz-v0.1.0` | `hormuz.zip` | 1.05 GB | `hormuz-missions.zip` | `cm.hormuz.2aea5ea8` |
| Lofoten and Narvik | `lofoten-v0.1.0` | `lofoten.zip` | 1.29 GB | `lofoten-missions.zip` | `cm.lofoten.07bb8877` |
| **Nevada Test Ranges** (new) | `nevada-test-ranges-v1.0.0` | [`nevada-test-ranges.zip`](https://github.com/metasprojects/open-skies-releases/releases/download/nevada-test-ranges-v1.0.0/nevada-test-ranges.zip) | 1.08 GB | `nevada-test-ranges-missions.zip` (15 missions) | `cm.nevada-test-ranges.c4461658` |

The host and every player need the same version of a map.

## Map won't install or won't load?
- **The Mod Manager download stops or never finishes.** These maps are big (0.5 to 1.9 GB), and NOMM can run out of
  memory or time on large downloads ([NOMM issue #48](https://github.com/Combat787/NOMM/issues/48)). Download the
  map's zip from its release in your browser instead, and unzip the `.nomapz` into
  `BepInEx/plugins/NOCustomMaps/maps/` in your Nuclear Option folder. Keep NOCustomMaps installed through NOMM.
- **The game says the map is not installed.** On game 0.35 you need NOCustomMaps 1.5.0 or newer (1.4.2 loads no maps
  on 0.35, and versions before 1.4.2 don't see `.nomapz` files) and the map itself: subscribing to a Workshop
  mission doesn't download its map.
- **Check that it loaded.** Start the game once, then open `BepInEx/LogOutput.log`. It should have a line like
  `korea.nomapz -> cm.korea.ba8a8f17`. No line means NOCustomMaps didn't find the map. No `BepInEx` folder at all
  means BepInEx isn't installed (NOMM installs it).
- **Other custom maps fail too?** Then the problem is the mod setup rather than one map: reinstall BepInEx and
  NOCustomMaps from NOMM.
- **Still stuck?** [Open an issue](https://github.com/metasprojects/open-skies-releases/issues) and attach your
  `BepInEx/LogOutput.log`.

## Credits and licences
Maps by **Meta**. Loaded by NOCustomMaps (MIT).
Free, and may not be sold. Data: Copernicus WorldDEM-30 (© DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH
2014-2018, provided under COPERNICUS by the European Union and ESA; all rights reserved), ESA WorldCover 2021
(CC BY 4.0), © OpenStreetMap contributors and Overture Maps Foundation (ODbL: the OSM-derived layers of any map are
available on request, open an issue), World Bank / IMF ship traffic (CC BY 4.0), NOAA ETOPO 2022 and Terrain Tiles
on AWS (sea floor), OurAirports (public domain). Full notices: `DATA-CREDITS.md`. None of these organisations
endorse these maps.

This project is an unofficial community modification and is not affiliated with, sponsored by, or endorsed by
Shockfront Studios Pty Ltd. Nuclear Option and Shockfront Studios are trademarks or registered trademarks of
Shockfront Studios Pty Ltd.
