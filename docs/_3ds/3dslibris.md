---
author: Rigle
avatar: https://avatars.githubusercontent.com/u/8595185?v=4
categories:
- app
- media
color: '#bfa387'
color_bg: '#806d5a'
created: '2026-03-12T11:06:40Z'
description: An ebook and manga reader for Nintendo 3DS
download_page: https://github.com/RigleGit/3dslibris/releases
downloads:
  3dslibris-debug.3dsx:
    size: 16275920
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.2/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14672832
    size_str: 13 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.2/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5298918
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.2/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 69012178
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.2/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16530320
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.2/3dslibris.3dsx
  3dslibris.cia:
    size: 14914496
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.2/3dslibris.cia
github: RigleGit/3dslibris
icon: https://raw.githubusercontent.com/RigleGit/3dslibris/refs/heads/main/assets/release/icon-32x32.png
image: https://raw.githubusercontent.com/RigleGit/3dslibris/refs/heads/main/assets/release/banner.png
image_length: 48063
layout: app
license: other
license_name: Other
llm_generation: 'yes'
qr:
  3dslibris-debug.cia: https://db.universal-team.net/assets/images/qr/3dslibris-debug-cia.png
  3dslibris.cia: https://db.universal-team.net/assets/images/qr/3dslibris-cia.png
screenshots:
- description: Menu
  url: https://db.universal-team.net/assets/images/screenshots/3dslibris/menu.png
- description: Reading
  url: https://db.universal-team.net/assets/images/screenshots/3dslibris/reading.png
source: https://github.com/RigleGit/3dslibris
stars: 212
systems:
- 3DS
title: 3dslibris
unique_ids:
- '0x3D51B'
update_notes: '<h2 dir="auto">3dslibris 4.1.2</h2>

  <p dir="auto">Old 3DS owners get faster page turns and screen dimming that works.</p>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li>Old 3DS: page turns in EPUB, MOBI, FB2 and other text books take less than half
  the time. PDF and CBZ are as slow as before.</li>

  <li>Old 3DS: <code class="notranslate">dim screens</code> now dims the screens.
  It had done nothing since it was added in 4.1.0.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/196" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/196/hovercard">#196</a>: if your
  brightness is already at its lowest, dimming darkens the picture.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/200" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/200/hovercard">#200</a>: removed
  the memory check where the reported crash happened. We couldn''t reproduce the crash,
  so tell us if you still get it.</li>

  <li>EPUB: lines starting with a subscript or superscript no longer overlap the line
  above, and small subscripts and superscripts are easier to read in some books. Books
  you''ve already opened may need a font size change to show this.</li>

  </ul>

  <h3 dir="auto">Downloads</h3>

  <ul dir="auto">

  <li><code class="notranslate">3dslibris.cia</code> or <code class="notranslate">3dslibris.3dsx</code>
  for normal use.</li>

  <li><code class="notranslate">3dslibris-sdmc.zip</code>: runtime files for Homebrew
  Launcher installs; use with the <code class="notranslate">.3dsx</code> download.</li>

  <li>Debug builds (<code class="notranslate">3dslibris-debug.cia</code> / <code class="notranslate">3dslibris-debug.3dsx</code>)
  and <code class="notranslate">3dslibris-source.tar.gz</code> are also included.</li>

  </ul>

  <p dir="auto">Thanks to everyone trying the builds and reporting issues. You can
  support the project with a ⭐ on GitHub or <a href="https://ko-fi.com/rigle" rel="nofollow">a
  coffee</a>.</p>'
updated: '2026-12-16T17:20:02Z'
version: v4.1.2
version_title: v4.1.2
---
### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>3dslibris.3dsx</summary>
<ol>
<li>Download <code>3dslibris.3dsx</code> to <code>/3ds/3dslibris.3dsx</code> on your SD card</li>
<li>Download <code>3dslibris-sdmc.zip</code></li>
<li>Extract <code>/3ds</code> from the zip to <code>/3ds</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>3dslibris.cia</summary>
<ol>
<li>Download <code>3dslibris.cia</code> to <code>/cias/3dslibris.cia</code> on your SD card</li>
<li>Download <code>3dslibris-sdmc.zip</code></li>
<li>Extract <code>/3ds</code> from the zip to <code>/3ds</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/3dslibris.cia</code> using FBI or GodMode9</li>
</ol>
</details>

