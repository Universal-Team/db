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
    size: 16248912
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.1/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14656448
    size_str: 13 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.1/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5298918
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.1/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 68939496
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.1/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16493664
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.1/3dslibris.3dsx
  3dslibris.cia:
    size: 14889920
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.1/3dslibris.cia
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
stars: 210
systems:
- 3DS
title: 3dslibris
unique_ids:
- '0x3D51B'
update_notes: '<h2 dir="auto">3dslibris 4.0.1</h2>

  <p dir="auto">You can now keep folders inside folders in your library, and it''s
  easier to give a folder its own icon. Both were requested in <a href="https://github.com/RigleGit/3dslibris/issues/193"
  data-hovercard-type="issue" data-hovercard-url="/RigleGit/3dslibris/issues/193/hovercard">#193</a>.
  It also fixes justified text and wide margins in vertical mode.</p>

  <h3 dir="auto">Subfolders</h3>

  <ul dir="auto">

  <li>Folders inside folders show up in the library, up to 16 levels deep. A folder
  appears only if there is at least one book somewhere inside it.</li>

  <li><code class="notranslate">B</code>, <code class="notranslate">START</code> and
  the back button go up one folder at a time, with the folder you just left selected.</li>

  <li>Search covers subfolders too. From the main library it looks through everything;
  inside a folder, it looks in that folder and the ones below it.</li>

  <li>"Preload book data" prepares the books and covers in every subfolder.</li>

  </ul>

  <h3 dir="auto">Folder icons</h3>

  <ul dir="auto">

  <li>Put any <code class="notranslate">.ico</code> file in a folder and the library
  uses it as the icon.</li>

  <li>A picture named <code class="notranslate">folder</code>, <code class="notranslate">cover</code>
  or <code class="notranslate">icon</code> works as well, for example <code class="notranslate">icon.png</code>.
  It can be JPG, PNG, GIF or ICO.</li>

  <li>Pictures named after the folder still work and come first, whether they are
  inside the folder or next to it.</li>

  </ul>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li><a href="https://github.com/RigleGit/3dslibris/issues/195" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/195/hovercard">#195</a>: justified
  paragraphs no longer leave ragged lines in the middle in vertical mode. Every line
  except the last reaches the right edge.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/195" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/195/hovercard">#195</a>: books converted
  with Calibre no longer squeeze the text into a narrow column. Publisher margins
  now take at most a tenth of the screen on each side.</li>

  <li>Books are repaginated the first time you open them after updating. Reading progress
  and bookmarks are kept.</li>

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
updated: '2026-12-11T23:39:30Z'
version: v4.0.1
version_title: v4.0.1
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

