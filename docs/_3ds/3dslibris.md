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
    size: 16275116
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.1/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14672832
    size_str: 13 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.1/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5298918
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.1/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 69000451
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.1/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16528560
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.1/3dslibris.3dsx
  3dslibris.cia:
    size: 14910400
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.1/3dslibris.cia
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
update_notes: '<h2 dir="auto">3dslibris 4.1.1</h2>

  <p dir="auto">A maintenance release: your settings and reading progress are safer
  if the settings file gets damaged, paragraphs keep their spacing at the bottom of
  the screen, and several smaller fixes across formats and the library.</p>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li>If the settings file is damaged (for example after the console loses power while
  saving), 3dslibris now loads the previous copy instead of keeping only part of it.
  Before, closing the app could push the good copy out of the way and lose your reading
  positions and bookmarks. If both copies are damaged, they are kept as <code class="notranslate">3dslibris.xml.corrupt</code>
  and <code class="notranslate">3dslibris.xml.bak.corrupt</code> and the app starts
  with default settings.</li>

  <li>Custom book and font folders set in <code class="notranslate">3dslibris.xml</code>
  (<code class="notranslate">&lt;books path&gt;</code> and <code class="notranslate">&lt;font
  path&gt;</code>) are kept when the settings are saved again.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/198" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/198/hovercard">#198</a>: with paragraph
  spacing on, a paragraph near the bottom of the screen no longer loses the gap above
  it. It moves to the next screen with its spacing instead.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/198" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/198/hovercard">#198</a>: EPUBs split
  into many small files (common in Calibre conversions) no longer leave the bottom
  screen empty before an illustration. The illustration now uses that free screen,
  and chapters listed in the table of contents still begin on a new page. In turned-right
  reading, chapter title illustrations in those books no longer leave the first screen
  empty.</li>

  <li>Changing handedness while a book is open now repaginates it. Before, the old
  pages were reused and text at the end of some screens could be cut off.</li>

  <li>EPUB: turning hyphenation off now always removes hyphens. A cached copy of a
  hyphenated book could be reused with the option off.</li>

  <li>Markdown: text like <code class="notranslate">3*4=12</code>, <code class="notranslate">version_final_2</code>
  or a Windows path inside <code class="notranslate">code</code> is shown as written
  instead of losing characters or turning italic.</li>

  <li>RTF: accented and special characters (such as <code class="notranslate">ñ</code>)
  are no longer dropped or doubled, and font names from the document header no longer
  appear before the text.</li>

  <li>Library search and preload no longer stall on folders with many files that are
  not books, such as a folder of photos.</li>

  <li>If a screen fails to turn back on after dimming or switching off, the app tries
  again instead of leaving it dark.</li>

  <li>PDF and CBZ: leaving the book while moving the page with the Circle Pad no longer
  draws an extra page after the library or settings opens.</li>

  <li>Reading statistics: a save that failed when you went back to the library is
  retried later, and the progress percentage is updated when a book is repaginated.</li>

  <li>Sorting the library by title or author uses the details already prepared for
  FB2, MOBI, CBZ and DOCX books, not only EPUB and PDF.</li>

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
updated: '2026-12-14T15:21:07Z'
version: v4.1.1
version_title: v4.1.1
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

