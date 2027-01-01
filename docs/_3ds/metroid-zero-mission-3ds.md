---
author: tinaut1986
avatar: https://avatars.githubusercontent.com/u/2151921?v=4
categories:
- game-port
color: '#40565d'
color_bg: '#40565d'
created: '2026-08-16T20:07:59Z'
description: 'Native 3DS port of Metroid: Zero Mission from the decompilation: 60
  fps, stereoscopic 3D, widescreen and a touch bottom screen'
download_filter: ^mzm-3ds-v[0-9.]+\.cia$
download_page: https://github.com/tinaut1986/mzm/releases
downloads:
  mzm-3ds-v0.9.2.cia:
    size: 3605440
    size_str: 3 MiB
    url: https://github.com/tinaut1986/mzm/releases/download/v0.9.2/mzm-3ds-v0.9.2.cia
github: tinaut1986/mzm
icon: https://raw.githubusercontent.com/tinaut1986/mzm/main/platform/3ds/assets/icon-48.png
image: https://raw.githubusercontent.com/tinaut1986/mzm/main/platform/3ds/assets/banner.png
image_length: 62197
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
preinstall_message: 'Requires a legally obtained Metroid: Zero Mission GBA ROM (EUR,
  USA or JAP) in sdmc:/3ds/Metroid Zero Mission 3DS/.'
qr:
  mzm-3ds-v0.9.2.cia: https://db.universal-team.net/assets/images/qr/mzm-3ds-v0-9-2-cia.png
recent_releases: 0
screenshots:
- description: Bottom map
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/bottom-map.png
- description: Bottom status
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/bottom-status.png
- description: Title wide
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/title-wide.png
- description: Top gameplay bezel
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/top-gameplay-bezel.png
- description: Top gameplay wide
  url: https://db.universal-team.net/assets/images/screenshots/metroid-zero-mission-3ds/top-gameplay-wide.png
source: https://github.com/tinaut1986/mzm
stars: 76
systems:
- 3DS
title: Metroid Zero Mission 3DS
unique_ids:
- '0x1986'
update_notes: '

  <h2 dir="auto">What''s new</h2>

  <ul dir="auto">

  <li>Switch abilities on and off: press SELECT on an item in the pause status screen,
  or hold it for half a second in the STATUS tab of the second screen. Items stay
  collected.</li>

  <li>New CLASSIC theme for the second screen, in the style of the game''s own menus.
  Choose it in the OPTIONS tab; MODERN is still the default.</li>

  <li>WIDE: the empty blocks at the border of some rooms are filled in, and Samus''s
  death is centred.</li>

  <li>PS Vita: the scaling filters work, and the HUD is right in PIXEL PERFECT 1:1.</li>

  <li>PS Vita: fixed the console name and the language of the notifications.</li>

  </ul>


  <h2 dir="auto">Downloads</h2>

  <h3 dir="auto">3DS</h3>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/tinaut1986/mzm/releases/download/v0.9.2/QR-v0.9.2.png"><img
  src="https://github.com/tinaut1986/mzm/releases/download/v0.9.2/QR-v0.9.2.png" alt="QR
  code for the v0.9.2 CIA" style="max-width: 100%;"></a></p>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/mzm/releases/download/v0.9.2/mzm-3ds-v0.9.2.cia">mzm-3ds-v0.9.2.cia</a></li>

  </ul>

  <p dir="auto">Install the CIA. No <code class="notranslate">.3dsx</code> is published:
  a 3dsx cannot<br>

  declare its own memory budget, so it inherits whatever the<br>

  Homebrew Launcher host has left -- not enough for the 8MB<br>

  ROM buffer plus the GPU buffers this port reserves. The CIA<br>

  asks for 64MB of its own (see cia/mzm3ds.rsf).</p>

  <h3 dir="auto">Wii U</h3>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/mzm/releases/download/v0.9.2/mzm-wiiu-v0.9.2.wuhb">mzm-wiiu-v0.9.2.wuhb</a></li>

  </ul>

  <p dir="auto">Copy it to <code class="notranslate">sd:/wiiu/apps/mzm/mzm-wiiu.wuhb</code>
  (Aroma), next to the ROM<br>

  (<code class="notranslate">mzm_eu.gba</code>, <code class="notranslate">mzm_us.gba</code>,
  <code class="notranslate">mzm_jp.gba</code> or <code class="notranslate">mzm.gba</code>).
  Later versions update themselves from the game.</p>

  <h3 dir="auto">PS Vita</h3>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/mzm/releases/download/v0.9.2/mzm-vita-v0.9.2.vpk">mzm-vita-v0.9.2.vpk</a></li>

  </ul>

  <p dir="auto">Install the VPK with VitaShell and put the ROM in <code class="notranslate">ux0:data/mzm/</code><br>

  (<code class="notranslate">mzm_eu.gba</code>, <code class="notranslate">mzm_us.gba</code>,
  <code class="notranslate">mzm_jp.gba</code> or <code class="notranslate">mzm.gba</code>).
  Later versions download from the game; with HENkaku''s<br>

  "Enable unsafe homebrew" on they install themselves, otherwise install<br>

  <code class="notranslate">ux0:data/mzm/update/mzm-vita.vpk</code> with VitaShell.</p>

  <h2 dir="auto">Changelog</h2>

  <ul dir="auto">

  <li>Bottom screen: CLASSIC theme, the look of the game''s pause screens (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/4dbf86dc364f2ed27914bce2352073888c0e7a0f/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/4dbf86dc364f2ed27914bce2352073888c0e7a0f"><tt>4dbf86d</tt></a>)</li>

  <li>feat(pc): PIXEL PERFECT X2 and X1; Samus''s death centred in WIDE (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/5d876f727a211750ba423f5d0f5c762ad99162dc/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/5d876f727a211750ba423f5d0f5c762ad99162dc"><tt>5d876f7</tt></a>)</li>

  <li>feat(pc): save states, RetroAchievements and updates on Linux / Steam Deck (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/af6cf38add926de4cee9d76196eb55a36b5da829/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/af6cf38add926de4cee9d76196eb55a36b5da829"><tt>af6cf38</tt></a>)</li>

  <li>PC: the options overlay, the button mapping and mzm-pc.ini (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/6f43711b0b57aab6fda311ae12a4457f4078b843/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/6f43711b0b57aab6fda311ae12a4457f4078b843"><tt>6f43711</tt></a>)</li>

  <li>Steam Deck: add the game to Steam with library art (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/58ecb6510c4bda202858f424a188a8ce872391f1/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/58ecb6510c4bda202858f424a188a8ce872391f1"><tt>58ecb65</tt></a>)</li>

  <li>PC: Ridley in space''s WIDE ship ghost, no WIDE margins while the PPU draws
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/03bea652814dd1ccf2a5dd31be3b5b133c1c8452/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/03bea652814dd1ccf2a5dd31be3b5b133c1c8452"><tt>03bea65</tt></a>)</li>

  <li>PC: a Steam Deck folder (launcher + the i386 libraries SteamOS lacks) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/63e0a48e5159635224e1e0a067950cabe69398a8/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/63e0a48e5159635224e1e0a067950cabe69398a8"><tt>63e0a48</tt></a>)</li>

  <li>docs: the PC''s GPU renderer checked on a Steam Deck (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/ae9afd32bbcd771753e32e23793464ffc6fa55aa/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/ae9afd32bbcd771753e32e23793464ffc6fa55aa"><tt>ae9afd3</tt></a>)</li>

  <li>PC: GPU renderer through OpenGL 3.3, with the WIDE view (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/a4cf8c7bc1bf85ba00b5f78d7fee8c1dfbd8b7a7/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/a4cf8c7bc1bf85ba00b5f78d7fee8c1dfbd8b7a7"><tt>a4cf8c7</tt></a>)</li>

  <li>WIDE: fill a room''s empty border blocks from the next block in (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/11562e8456128752a808201263c5d0b911fb4e76/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/11562e8456128752a808201263c5d0b911fb4e76"><tt>11562e8</tt></a>)</li>

  <li>Vita: PIXEL PERFECT 1:1 draws the HUD and banners at X2 only in WIDE / WIDE
  + AI (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/b58a110dd8862f3af8e4fc4f4559b79b6e7a3acf/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/b58a110dd8862f3af8e4fc4f4559b79b6e7a3acf"><tt>b58a110</tt></a>)</li>

  <li>fix: Vita scaling filters, ORIGINAL 1:1 HUD line, console name, toast language,
  punctuation (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/8df668d9af9dccbc22a91966efaa90be3e474690/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/8df668d9af9dccbc22a91966efaa90be3e474690"><tt>8df668d</tt></a>)</li>

  <li>docs: PS Vita screenshots in the README (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/mzm/commit/8abc8fb1f526743923e6a641f8ba92ba67b7d6da/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/8abc8fb1f526743923e6a641f8ba92ba67b7d6da"><tt>8abc8fb</tt></a>)</li>

  <li>feat: switch collected abilities on and off (pause SELECT, STATUS long press)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/mzm/commit/2c9d206c96b6a7995e26045bc1251fe103c8fe66/hovercard"
  href="https://github.com/tinaut1986/mzm/commit/2c9d206c96b6a7995e26045bc1251fe103c8fe66"><tt>2c9d206</tt></a>)</li>

  </ul>

  <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/tinaut1986/mzm/compare/v0.9.1...v0.9.2"><tt>v0.9.1...v0.9.2</tt></a></p>'
updated: '2026-12-23T23:18:08Z'
version: v0.9.2
version_title: Release v0.9.2 (3DS + Wii U + PS Vita)
---
