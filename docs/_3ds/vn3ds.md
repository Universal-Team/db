---
author: Pedro8b
avatar: https://avatars.githubusercontent.com/u/75921899?v=4
categories:
- app
- utility
- media
color: '#4e6497'
color_bg: '#425480'
created: '2026-10-07T18:42:51Z'
description: 'Visual novel player for Nintendo 3DS: plays VNDS novels from DS, PS
  Vita (incl. Higurashi) and Android ports, with stereoscopic 3D.'
download_page: https://github.com/Pedro8b/VN3DS/releases
downloads:
  VN3DS.3dsx:
    size: 2090168
    size_str: 1 MiB
    url: https://github.com/Pedro8b/VN3DS/releases/download/v1.0.0/VN3DS.3dsx
  VN3DS.cia:
    size: 2253760
    size_str: 2 MiB
    url: https://github.com/Pedro8b/VN3DS/releases/download/v1.0.0/VN3DS.cia
github: Pedro8b/VN3DS
icon: https://raw.githubusercontent.com/Pedro8b/VN3DS/main/icon.png
image: https://raw.githubusercontent.com/Pedro8b/VN3DS/main/cia/banner.png
image_length: 6923
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
qr:
  VN3DS.cia: https://db.universal-team.net/assets/images/qr/vn3ds-cia.png
source: https://github.com/Pedro8b/VN3DS
stars: 4
systems:
- 3DS
title: VN3DS
unique_ids:
- '0xF7D53'
update_notes: '<p dir="auto">First public release of <strong>VN3DS</strong>, a visual
  novel player for Nintendo 3DS that plays VNDS novels from the DS, PS Vita and Android
  ports without converting them.</p>

  <h3 dir="auto">Downloads</h3>

  <ul dir="auto">

  <li><strong><code class="notranslate">VN3DS.cia</code></strong>: install with FBI;
  it appears on the HOME Menu.</li>

  <li><strong><code class="notranslate">VN3DS.3dsx</code></strong>: copy to <code
  class="notranslate">sdmc:/3ds/</code> and run from the Homebrew Launcher.</li>

  </ul>

  <p dir="auto">Put novels in <code class="notranslate">sdmc:/vnds/novels/</code>.
  Sound needs <code class="notranslate">sdmc:/3ds/dspfirm.cdc</code> (run <a href="https://github.com/zoogie/DSP1">DSP1</a>
  once).</p>

  <h3 dir="auto">Features</h3>

  <ul dir="auto">

  <li>Classic VNDS, Vita and Higurashi‑Vita folders, a whole novel in one <code class="notranslate">.zip</code>,
  and <code class="notranslate">.legArchive</code> files are all detected automatically.
  <code class="notranslate">vn3ds.ini</code> covers anything unusual.</li>

  <li>Plays Ogg Vorbis, MP3, AAC/M4A (incl. HE‑AAC), WavPack, WAV and FLAC. Files
  are matched by name even when the extension in the script is wrong.</li>

  <li>Loads PNG, JPEG, BMP, GIF, TGA and PSD at any resolution, with Fit, Zoom or
  Stretch.</li>

  <li>Stereoscopic 3D, four screen layouts (including a standard ADV text box over
  the picture), and an option that stands sprites on the bottom edge of the picture.
  Each novel keeps its own value for that option, stored in its saves.</li>

  <li>Runs Higurashi‑Vita scripts on an embedded Lua 5.1, with chapters and TIPS.</li>

  <li>30 save slots plus quick save and autosave, and a novel reopens at its last
  save. Saves can be loaded by DS VNDS.</li>

  <li>Skip goes line by line and speeds up the longer R is held. Auto mode and a text
  backlog are included, and Ren''Py‑converted scripts are tidied up when shown.</li>

  </ul>

  <p dir="auto">Runs on Old 3DS / 2DS and New 3DS / 2DS XL.</p>

  <hr>

  <p dir="auto"><strong>RU:</strong> первый публичный релиз. Описание на русском в
  <a href="https://github.com/Pedro8b/VN3DS/blob/main/README.ru.md">README.ru.md</a>.</p>'
updated: '2026-10-07T18:49:42Z'
version: v1.0.0
version_title: VN3DS v1.0.0
---
VNDS player for 3ds. Working 3D and flexible settings. Supports original vnds and vita vnds games.
Games are installed in /vnds/novels/