---
author: KirovAir
avatar: https://avatars.githubusercontent.com/u/1339200?v=4
categories:
- utility
color: '#76558e'
color_bg: '#6a4c80'
created: '2019-09-18T13:32:06Z'
description: Automatically download box art/covers for TWiLightMenu++ and Pico Launcher,
  straight onto your SD card.
download_filter: \.nds$
download_page: https://github.com/KirovAir/TwilightBoxart/releases
downloads:
  TwilightBoxart-DS-DSi.nds:
    size: 2654720
    size_str: 2 MiB
    url: https://github.com/KirovAir/TwilightBoxart/releases/download/2.4.0/TwilightBoxart-DS-DSi.nds
github: KirovAir/TwilightBoxart
icon: https://raw.githubusercontent.com/KirovAir/TwilightBoxart/master/docs/unistore-icon.png
image: https://raw.githubusercontent.com/KirovAir/TwilightBoxart/master/docs/unistore-banner.png
image_length: 62176
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: minor
qr:
  TwilightBoxart-DS-DSi.nds: https://db.universal-team.net/assets/images/qr/twilightboxart-ds-dsi-nds.png
recent_releases: 0
release_is_git: false
source: https://github.com/KirovAir/TwilightBoxart
stars: 232
systems:
- DS
title: TwilightBoxart
update_notes: '<h3 dir="auto">What''s new</h3>

  <ul dir="auto">

  <li><strong>AKMenu-Next support.</strong> Pick it as the launcher in the browser,
  desktop or DS/DSi app and<br>

  covers land in <code class="notranslate">_nds/covers_name/</code> as the BMPs it
  reads, named after the ROM without its<br>

  extension. Cards with AKMenu-Next installed are recognised automatically. Thanks
  to<br>

  <a href="https://github.com/tasken">@tasken</a> for the PR.</li>

  <li><strong><code class="notranslate">.ndz</code> dumps are scanned now.</strong>
  TWiLightMenu++ and AKMenu-Next both launch them. They have<br>

  no readable header, so they match by file name.</li>

  <li><strong>Clearer launcher settings.</strong> Pico Launcher and AKMenu-Next show
  the fixed cover size and mark<br>

  borders as unavailable instead of silently ignoring them.</li>

  </ul>

  <p dir="auto">Nothing changes for existing cards or clients: the art URLs, cache
  keys and cover formats for<br>

  TWiLightMenu++ and Pico Launcher are exactly what they were.</p>

  <h3 dir="auto">How to run it</h3>

  <markdown-accessiblity-table><table role="table">

  <thead>

  <tr>

  <th>Client</th>

  <th>How</th>

  </tr>

  </thead>

  <tbody>

  <tr>

  <td><strong>Browser</strong></td>

  <td>Open <a href="https://twilightboxart.com" rel="nofollow">https://twilightboxart.com</a>
  and press scan. Nothing to install.</td>

  </tr>

  <tr>

  <td><strong>Desktop</strong></td>

  <td>Download the build for your platform from the assets below and run it.</td>

  </tr>

  <tr>

  <td><strong>DS/DSi</strong></td>

  <td>Copy <code class="notranslate">TwilightBoxart-DS-DSi.nds</code> to your card.
  Launch it from TWiLightMenu++ on a DSi (DSi mode), or from a flashcart on a DS or
  DS Lite.</td>

  </tr>

  <tr>

  <td><strong>Self-hosted</strong></td>

  <td><code class="notranslate">docker compose up -d</code> with the compose file
  from the README.</td>

  </tr>

  </tbody>

  </table></markdown-accessiblity-table>'
updated: '2026-10-15T05:13:49Z'
version: 2.4.0
version_title: TwilightBoxart 2.4
---
TwilightBoxart fills your launcher's box art folder from the console itself. TwilightMenu++ and DSPico are currently supported.
Connect to WiFi and it scans your card and downloads the right cover at the size your launcher
needs. Anything already on the card is left alone.

It works on a DSi over WPA2, and on an original DS or DS Lite with a flashcart over open or WEP WiFi.

## Box art for 27 systems
Supports DS, DSi and GBA, plus everything else a Nintendo DS can play that is supported: Gameboy, SNES, NES, Mega Drive, PC Engine, WonderSwan, Neo Geo Pocket, the Atari consoles and more.