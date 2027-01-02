---
author: SecondaryLifer
avatar: https://avatars.githubusercontent.com/u/342609230?v=4
categories:
- game-port
color: '#5c4653'
color_bg: '#5c4653'
created: '2026-10-14T16:42:45Z'
description: Native Nintendo 3DS port of Paper Mario (N64), built from the decompilation.
  Bring your own ROM.
download_filter: ^StarHaven\.(cia|3dsx)$
download_page: https://github.com/SecondaryLifer/StarHaven/releases
downloads:
  StarHaven.3dsx:
    size: 14938160
    size_str: 14 MiB
    url: https://github.com/SecondaryLifer/StarHaven/releases/download/v1.4.1/StarHaven.3dsx
  StarHaven.cia:
    size: 10924992
    size_str: 10 MiB
    url: https://github.com/SecondaryLifer/StarHaven/releases/download/v1.4.1/StarHaven.cia
github: SecondaryLifer/StarHaven
icon: https://raw.githubusercontent.com/SecondaryLifer/StarHaven/main/port/3ds/cia/icon.png
image: https://raw.githubusercontent.com/SecondaryLifer/StarHaven/main/port/3ds/cia/banner.png
image_length: 26482
layout: app
license: All Rights Reserved
llm_generation: 'yes'
preinstall_message: After installing, put your own Paper Mario ROM (EU or US, .z64/.n64/.v64)
  on the SD card as sd:/3ds/StarHaven/baserom.z64. Full speed on New 3DS / New 2DS
  XL; the original 3DS/2DS runs it slowly and needs the CIA.
qr:
  StarHaven.cia: https://db.universal-team.net/assets/images/qr/starhaven-cia.png
recent_releases: 0
release_is_git: false
source: https://github.com/SecondaryLifer/StarHaven
stars: 152
systems:
- 3DS
title: Star Haven
unique_ids:
- '0x92B99'
update_notes: '<p dir="auto"><strong>Fixes</strong></p>

  <ul dir="auto">

  <li><strong>HOME button on the original 3DS and 2DS:</strong> pressing HOME during
  the game could crash the whole console. The CIA now starts in the same 64 MB memory
  mode as retail games, so the HOME Menu has its usual memory again (it had 28 MB
  instead of 44 MB, and a theme or a notification could run it out). The game''s sound
  engine also rests while the HOME Menu is open or the console sleeps. New 3DS family:
  no change.</li>

  </ul>

  <p dir="auto">If HOME still crashes for you on 1.4.1, please post in the Discord
  with your console model, and whether a Luma3DS crash screen appears (a photo helps).</p>

  <p dir="auto"><strong>You need your own Paper Mario ROM (EU, US or iQue).</strong>
  Put it on the SD card in <code class="notranslate">/3ds/StarHaven/</code> (any file
  name; <code class="notranslate">.z64</code>, <code class="notranslate">.n64</code>
  and <code class="notranslate">.v64</code> all work). Star Haven contains no game
  data.</p>

  <ul dir="auto">

  <li>

  <p dir="auto"><code class="notranslate">StarHaven.cia</code>: install with FBI,
  or scan this with FBI → Remote Install → Scan QR Code:</p>

  <a target="_blank" rel="noopener noreferrer nofollow" href="https://raw.githubusercontent.com/SecondaryLifer/StarHaven/main/port/3ds/docs/screenshots/install-qr.png"><img
  src="https://raw.githubusercontent.com/SecondaryLifer/StarHaven/main/port/3ds/docs/screenshots/install-qr.png"
  width="180" alt="QR code for StarHaven.cia" style="max-width: 100%;"></a>

  </li>

  <li>

  <p dir="auto"><code class="notranslate">StarHaven.3dsx</code>: for the Homebrew
  Launcher (New 3DS family)</p>

  </li>

  </ul>

  <p dir="auto">Runs on every 3DS: 60 fps on the New 3DS family; on the original 3DS
  and 2DS (CIA) about 20-30 fps depending on the area.</p>

  <p dir="auto">Coming from 1.0.0 or 1.0.1? 1.0.2 changed the title ID, so delete
  the old Star Haven icon after installing (FBI → Titles, or System Settings → Data
  Management). Saves are kept.</p>

  <p dir="auto">Full instructions: <a href="port/3ds/RELEASE_README.md">port/3ds/RELEASE_README.md</a></p>

  <p dir="auto"><strong>Join the Star Haven 3DS Discord:</strong> <a href="https://discord.gg/TN5K4PmHCT"
  rel="nofollow">https://discord.gg/TN5K4PmHCT</a> for help, news and bug reports.</p>'
updated: '2026-12-06T15:38:00Z'
version: v1.4.1
version_title: Star Haven 1.4.1
---
Native Nintendo 3DS port of Paper Mario (N64), built from the decompilation. Not an emulator.

- EU and US versions in one package
- 60 fps, fast-forward, faster text
- Touch bottom screen: stats, map, party, items, battle menus
- Original / Fill / Wide screen, 3D, remappable buttons
- Optional randomizer, chosen when you start a new file

Contains no game data: you need your own ROM.