---
author: Pedro8b
avatar: https://avatars.githubusercontent.com/u/75921899?v=4
categories:
- media
color: '#4e6497'
color_bg: '#425480'
created: '2026-10-07T18:42:51Z'
description: 'Visual novel player for Nintendo 3DS: plays VNDS novels from DS, PS
  Vita (incl. Higurashi) and Android ports, with stereoscopic 3D.'
download_page: https://github.com/Pedro8b/VN3DS/releases
downloads:
  VN3DS.3dsx:
    size: 2930532
    size_str: 2 MiB
    url: https://github.com/Pedro8b/VN3DS/releases/download/v1.1.0/VN3DS.3dsx
  VN3DS.cia:
    size: 3089344
    size_str: 2 MiB
    url: https://github.com/Pedro8b/VN3DS/releases/download/v1.1.0/VN3DS.cia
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
recent_releases: 1
release_is_git: false
source: https://github.com/Pedro8b/VN3DS
stars: 4
systems:
- 3DS
title: VN3DS
unique_ids:
- '0xF7D53'
update_notes: '<p dir="auto">VN3DS 1.1.0 can import <strong>Ren''Py games</strong>
  on the console itself and play <strong>videos</strong>.</p>

  <h3 dir="auto">Downloads</h3>

  <ul dir="auto">

  <li><strong><code class="notranslate">VN3DS.cia</code></strong>: install with FBI,
  over 1.0.0 if you have it; it appears on the HOME Menu.</li>

  <li><strong><code class="notranslate">VN3DS.3dsx</code></strong>: copy to <code
  class="notranslate">sdmc:/3ds/</code> (replace the old file) and run from the Homebrew
  Launcher.</li>

  </ul>

  <p dir="auto">Put novels in <code class="notranslate">sdmc:/vnds/novels/</code>.
  Sound needs <code class="notranslate">sdmc:/3ds/dspfirm.cdc</code> (run <a href="https://github.com/zoogie/DSP1">DSP1</a>
  once).</p>

  <h3 dir="auto">New</h3>

  <ul dir="auto">

  <li><strong>Ren''Py import.</strong> Copy an unpacked Ren''Py game to the novels
  folder and pick it in the list. It is converted once and then opens like any other
  novel. Dialogue, sprites, backgrounds, music, sounds, voice, menus, variables, simple
  Python and screens with buttons carry over. Complex Python, minigames, layered images
  and Live2D don''t; <code class="notranslate">renpy_import.txt</code> in the converted
  folder lists what was skipped or simplified. <a href="https://github.com/Pedro8b/VN3DS/blob/main/README.md#-renpy-games">How
  to import</a></li>

  <li><strong>Videos.</strong> WebM videos of a Ren''Py game can be kept as videos,
  turned into still frames, or skipped. Full conversion is slow on the console: a
  game with 33 seconds of 1080p video took about 20 minutes on an Old 3DS. The PC
  converter <a href="https://github.com/Pedro8b/VN3DS/blob/main/tools/rpy2vnds/README.md"><code
  class="notranslate">tools/rpy2vnds</code></a> is much faster (build it from source).</li>

  <li><strong>Choices in Higurashi scripts</strong> (<code class="notranslate">Select</code>).
  They are stored in saves, so loading keeps the branch you picked.</li>

  <li><strong>Ogg Opus</strong> sound and <strong>WebP</strong> pictures.</li>

  <li><code class="notranslate">video</code> and <code class="notranslate">beep</code>
  (voice beeps) commands for VNDS scripts.</li>

  </ul>

  <h3 dir="auto">Fixed</h3>

  <ul dir="auto">

  <li>Zipped novels no longer run out of memory when switching between long songs.</li>

  <li>Pictures taller or wider than 1024 pixels keep their proportions.</li>

  </ul>

  <p dir="auto">Ren''Py import and video were tested on an Old 3DS, not yet on other
  models. If a game doesn''t convert well, open an <a href="https://github.com/Pedro8b/VN3DS/issues">issue</a>
  and attach its <code class="notranslate">renpy_import.txt</code>.</p>

  <hr>

  <p dir="auto"><strong>RU:</strong> VN3DS 1.1.0 умеет импортировать <strong>игры
  на Ren''Py</strong> прямо на консоли и показывать <strong>видео</strong>.</p>

  <ul dir="auto">

  <li><strong>Импорт Ren''Py.</strong> Скопируй распакованную игру в папку новелл
  и выбери её в списке: она один раз сконвертируется и дальше открывается как обычная
  новелла. Сложный Python, мини-игры, layered images и Live2D не переносятся. <a href="https://github.com/Pedro8b/VN3DS/blob/main/README.ru.md#-%D0%B8%D0%B3%D1%80%D1%8B-%D0%BD%D0%B0-renpy">Как
  импортировать</a></li>

  <li><strong>Видео</strong> из Ren''Py-игр (WebM): целиком, кадрами или без них.
  Полная конвертация на консоли долгая: 33 секунды 1080p на Old 3DS заняли около 20
  минут.</li>

  <li><strong>Выборы в скриптах Higurashi</strong> (<code class="notranslate">Select</code>),
  они сохраняются вместе с игрой.</li>

  <li>Звук <strong>Ogg Opus</strong>, картинки <strong>WebP</strong>, команды <code
  class="notranslate">video</code> и <code class="notranslate">beep</code> для скриптов
  VNDS.</li>

  <li>Исправлено: новеллам в zip теперь хватает памяти при смене длинных треков; картинки
  больше 1024 пикселей не искажаются.</li>

  </ul>

  <p dir="auto">Импорт и видео проверены на Old 3DS, на других моделях пока нет. <code
  class="notranslate">VN3DS.cia</code> ставится поверх 1.0.0.</p>'
updated: '2026-12-26T12:16:50Z'
version: v1.1.0
version_title: VN3DS v1.1.0
---
VNDS player for 3ds. Working 3D and flexible settings. Supports original vnds and vita vnds games.
Games are installed in /vnds/novels/