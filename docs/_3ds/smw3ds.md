---
author: VibeMonkey999
avatar: https://avatars.githubusercontent.com/u/361647132?v=4
categories:
- game-port
color: '#3b3252'
color_bg: '#3b3252'
created: '2026-11-26T17:38:04Z'
description: Native 3DS port of Super Mario World
download_filter: ^smw3ds\.(3dsx|cia)$
download_page: https://github.com/VibeMonkey999/smw3ds/releases
downloads:
  smw3ds.3dsx:
    size: 2398440
    size_str: 2 MiB
    url: https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.1/smw3ds.3dsx
  smw3ds.cia:
    size: 1721280
    size_str: 1 MiB
    url: https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.1/smw3ds.cia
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
recent_releases: 0
release_is_git: false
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
stars: 21
systems:
- 3DS
title: smw3ds
unique_ids:
- '0xF53D0'
update_notes: '<p dir="auto">A small fix to 1.2.0''s tall widescreen view.</p>

  <h3 dir="auto">Fixed</h3>

  <ul dir="auto">

  <li>Widescreen: the bonus game (after 100 bonus stars) no longer shows missing tiles
  at<br>

  the top of the screen. Its room was made for the SNES''s 224 lines, so like the
  castle<br>

  and ghost house entrance scenes it keeps them, with black bars above and below.</li>

  </ul>

  <h3 dir="auto">Known issues</h3>

  <ul dir="auto">

  <li>The known issues of 1.1.0 still apply (see its section in CHANGELOG.md).</li>

  </ul>

  <p dir="auto"><strong>Download:</strong> <code class="notranslate">smw3ds-1.2.1.zip</code>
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

  <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.1/smw3ds-cia-qr.png"><img
  src="https://github.com/VibeMonkey999/smw3ds/releases/download/v1.2.1/smw3ds-cia-qr.png"
  alt="QR code: smw3ds.cia" style="max-width: 100%;"></a></p>'
updated: '2026-12-24T11:51:27Z'
version: v1.2.1
version_title: smw3ds 1.2.1
---
A native port of Super Mario World to the Nintendo 3DS, built on [snesrev/smw](https://github.com/snesrev/smw), a C reimplementation of the SNES game. It is not an emulator: the game runs as native ARM code and the 3DS GPU draws the picture.

**Nothing from the game is included.** You need your own Super Mario World (USA) ROM anywhere on the SD card (.sfc or .smc); on the first start the ROM picker finds it and the console builds the game data from it.

- Full speed on Old and New 3DS / 2DS
- Original, Stretched and Widescreen display modes
- Stereoscopic 3D for all gameplay
- Play as Mario or Luigi
- Bottom-screen menu: options, button remapping, save states, cheats
- Many Lunar Magic ROM hacks can be picked and played
