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
    size: 16304556
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.0/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14701504
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.0/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5328592
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.0/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 68918575
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.0/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16594972
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.0/3dslibris.3dsx
  3dslibris.cia:
    size: 14963648
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.0/3dslibris.cia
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
stars: 216
systems:
- 3DS
title: 3dslibris
unique_ids:
- '0x3D51B'
update_notes: '<h2 dir="auto">3dslibris 4.2.0</h2>

  <p dir="auto">Word documents now look much closer to the original, and many problems
  with chapter lists, notes and pictures are fixed.</p>

  <h3 dir="auto">New</h3>

  <ul dir="auto">

  <li>Word: <code class="notranslate">.docm</code>, <code class="notranslate">.dotx</code>
  and <code class="notranslate">.dotm</code> files open too.</li>

  <li>Word: lists show their real numbers, letters and nesting (<code class="notranslate">1.1.</code>,
  <code class="notranslate">(ii)</code>, <code class="notranslate">B)</code>), and
  numbered headings show their number in the index.</li>

  <li>Word and ODT: paragraphs follow the alignment set in the document, and the <code
  class="notranslate">text alignment</code>, <code class="notranslate">hyphenation</code>
  and paragraph spacing settings now work.</li>

  <li>Markdown: headings appear in the index.</li>

  <li><code class="notranslate">X</code> also takes you back after jumping between
  bookmarks.</li>

  </ul>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li>Word: text around bold or italic words, pictures and text boxes no longer goes
  missing.</li>

  <li>Word: the footnote popup shows the whole note, each table row is on one line,
  pictures use the size set in the document, and page breaks are respected.</li>

  <li>Word: the index lists only real headings and opens the right page. Some Word
  Online files that didn''t open now do.</li>

  <li>EPUB: some books showed made-up entries or only part of their chapter list.</li>

  <li>EPUB: some books failed to open, or were prepared again every time.</li>

  <li>FB2: note links work.</li>

  <li>MOBI: chapters and links could open the wrong page, and some pictures were missing.</li>

  <li>The last lines of a page could disappear, mostly on the first page of MOBI,
  ODT and text files, or next to a tall picture.</li>

  <li>The note popup shows the whole note when it continues on the next page.</li>

  <li>Pictures no longer cover text or get squeezed flat, and aligned text respects
  the margins of its paragraph.</li>

  <li>Changing the font or spacing no longer moves your page and bookmarks in the
  books you had closed.</li>

  <li>Switching between two books no longer prepares them again each time, unless
  the SD card is almost full.</li>

  <li>When a book can''t be opened, the reader tells you why.</li>

  <li>Comics keep the zoom after pressing HOME or reopening them, the chapter keys
  work, and pages with CMYK pictures show the right colors.</li>

  <li>The help screen had <code class="notranslate">A</code> and <code class="notranslate">B</code>,
  and the PDF chapter arrows, swapped.</li>

  <li>Settings: tapping near the edge of a row no longer activates the one next to
  it.</li>

  <li>Library: footer buttons are no longer cut off inside folders.</li>

  <li>Books are repaginated the first time you open them after updating. Your saved
  position and bookmarks may be a few pages off.</li>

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
updated: '2026-12-27T14:05:17Z'
version: v4.2.0
version_title: v4.2.0
wiki: https://github.com/RigleGit/3dslibris/wiki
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

