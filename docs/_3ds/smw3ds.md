---
author: VibeMonkey999
avatar: https://avatars.githubusercontent.com/u/361647132?v=4
categories:
- game
color: '#3b3252'
color_bg: '#3b3252'
created: '2026-11-26T17:38:04Z'
description: Native 3DS port of Super Mario World
download_filter: ^smw3ds\.(3dsx|cia)$
download_page: https://github.com/VibeMonkey999/smw3ds/releases
downloads:
  smw3ds.3dsx:
    size: 2398336
    size_str: 2 MiB
    url: https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.0/smw3ds.3dsx
  smw3ds.cia:
    size: 1721280
    size_str: 1 MiB
    url: https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.0/smw3ds.cia
github: VibeMonkey999/smw3ds
icon: https://raw.githubusercontent.com/VibeMonkey999/smw3ds/main/docs/images/icon.png
image: https://raw.githubusercontent.com/VibeMonkey999/smw3ds/main/docs/images/banner.png
image_length: 1783
layout: app
license: other
license_name: Other
llm_generation: 'yes'
qr:
  smw3ds.cia: https://db.universal-team.net/assets/images/qr/smw3ds-cia.png
screenshots:
- description: Main map
  url: https://db.universal-team.net/assets/images/screenshots/smw3ds/main-map.png
- description: Overworld menu
  url: https://db.universal-team.net/assets/images/screenshots/smw3ds/overworld-menu.png
- description: Title screen
  url: https://db.universal-team.net/assets/images/screenshots/smw3ds/title-screen.png
- description: Yoshis island 2 luigi
  url: https://db.universal-team.net/assets/images/screenshots/smw3ds/yoshis-island-2-luigi.png
source: https://github.com/VibeMonkey999/smw3ds
stars: 12
systems:
- 3DS
title: smw3ds
unique_ids:
- '0xF53D0'
update_notes: '<p dir="auto">The headline of this release is the <strong>tall widescreen
  view</strong>: in the <em>Widescreen</em> display<br>

  mode the game now fills all 240 lines of the top screen, not only its width. It
  also<br>

  unlocks the debug features Nintendo left in the game.</p>

  <h3 dir="auto">Added</h3>

  <ul dir="auto">

  <li><strong>Widescreen fills the whole screen.</strong> Levels show 8 more lines
  of the game above and<br>

  below, still pixel for pixel (no more black bars at the top and bottom), with the<br>

  status bar at the top of the screen as on a TV. The overworld, the title screen
  (demo,<br>

  file and player select) and rooms that stay 256 wide (entrances, Yoshi''s House,
  bonus<br>

  rooms, the bosses'' rooms) fill the 240 lines too; castle and ghost house entrance<br>

  scenes stay as they were. Works in 3D.</li>

  <li><strong>DEBUG MODE</strong> cheat (CHEATS page): the debug code Nintendo left
  in the game, which the<br>

  retail ROM skips. In a level, hold L and press A to step through always-full cape<br>

  flight and free movement (d-pad, Y faster, invincible); paused, SELECT exits any
  level<br>

  as beaten (with B: the secret exit); map tiles can be left in any direction;<br>

  SELECT+Up cycles the power-up; SELECT on the map changes Yoshi''s colour; L+R replays
  a<br>

  castle cutscene (L+R+Up: the next one); the timer running out doesn''t kill. These
  are<br>

  the debug features that are switched on in Nintendo''s localization prototype of
  the<br>

  game. The <strong>DEBUG CONTROLS</strong> row under it lists the controls for where
  you are on the<br>

  bottom screen while playing.</li>

  </ul>

  <h3 dir="auto">Fixed</h3>

  <ul dir="auto">

  <li>Widescreen: falling spikes (Roy''s Castle, Vanilla and Valley Fortress), Rip
  Van Fish,<br>

  Chucks, jumping Piranha Plants and pipe Lakitus react at the same distance as on
  a SNES<br>

  (some reacted too early with the wider view).</li>

  <li>Widescreen: enemies that had to wait for a free sprite slot (Cheese Bridge Area''s
  saws,<br>

  Forest of Illusion 2) no longer appear inside the screen.</li>

  <li>Widescreen: walking from Yoshi''s Island onto the main map no longer makes Mario''s<br>

  portrait in the map border disappear for a moment.</li>

  <li>3D: a status bar piece''s edges no longer show as a black line next to TIME
  (Iggy''s<br>

  Castle, right eye).</li>

  <li>Hacks: two of the game''s own routines were wrongly detected as patched by a
  hack in<br>

  every ROM; hacks that edited the dragon coin routine run their own code there again.</li>

  </ul>

  <h3 dir="auto">Known issues</h3>

  <ul dir="auto">

  <li>The known issues of 1.1.0 still apply (see its section in CHANGELOG.md).</li>

  </ul>

  <p dir="auto"><strong>Download:</strong> <code class="notranslate">smw3ds-1.2.0.zip</code>
  has the files in their SD card folders plus a README.txt: <code class="notranslate">3ds/smw3ds/smw3ds.3dsx</code>
  for the Homebrew Launcher, <code class="notranslate">cias/smw3ds.cia</code> to install
  with FBI (either is enough). The build holds nothing from the game: you need your
  own Super Mario World (USA) ROM on the SD card, picked in the game''s ROM picker
  on the first start. <code class="notranslate">SHA256SUMS</code> lists the files''
  SHA-256.</p>

  <p dir="auto"><strong>Install with FBI:</strong> on a 3DS with custom firmware and
  an internet connection, open FBI → Remote Install → Scan QR Code and scan the code
  below: FBI downloads this release''s <code class="notranslate">smw3ds.cia</code>
  and installs it. You still need your own ROM on the SD card.</p>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.0/smw3ds-cia-qr.png"><img
  src="https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.0/smw3ds-cia-qr.png"
  alt="QR code: smw3ds.cia" style="max-width: 100%;"></a></p>'
updated: '2026-12-13T10:46:42Z'
version: v1.2.0
version_title: smw3ds 1.2.0
---
A native port of Super Mario World to the Nintendo 3DS, built on [snesrev/smw](https://github.com/snesrev/smw), a C reimplementation of the SNES game. It is not an emulator: the game runs as native ARM code and the 3DS GPU draws the picture.

**Nothing from the game is included.** You need your own Super Mario World (USA) ROM anywhere on the SD card (.sfc or .smc); on the first start the ROM picker finds it and the console builds the game data from it.

- Full speed on Old and New 3DS / 2DS
- Original, Stretched and Widescreen display modes
- Stereoscopic 3D for all gameplay
- Play as Mario or Luigi
- Bottom-screen menu: options, button remapping, save states, cheats
- Many Lunar Magic ROM hacks can be picked and played
