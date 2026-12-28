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
    size: 16300880
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.1/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14697408
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.1/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5328592
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.1/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 68941839
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.1/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16594012
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.1/3dslibris.3dsx
  3dslibris.cia:
    size: 14963648
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.1/3dslibris.cia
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
update_notes: '<h2 dir="auto">3dslibris 4.2.1</h2>

  <p dir="auto">Fixes for missing text, Arabic and Hebrew books, and pictures that
  covered the text above them.</p>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li>Words could go missing on very full pages, mostly with a small font.</li>

  <li>Arabic and Hebrew: words, numbers and punctuation keep their order when a line
  mixes languages or styles, and links and email addresses no longer disappear.</li>

  <li>Pictures no longer cover the bottom of the letters above them.</li>

  <li>Centered, right-aligned and justified lines with two letter sizes are placed
  correctly.</li>

  <li>EPUB: text inside many nested blocks no longer changes the style of the text
  around it.</li>

  <li>Word: <code class="notranslate">A</code> opens pictures in the image viewer,
  and a heading that only holds a picture no longer centers the text after it.</li>

  <li>RTF: some files lost paragraph breaks or had words split in two.</li>

  <li>ODT: comments and deleted text no longer appear in the book.</li>

  <li>TXT: a few damaged characters no longer break every accent in the file.</li>

  <li>MOBI: some damaged books could freeze or close the reader.</li>

  <li>Fonts with embedded bitmaps are drawn correctly. Fonts made only of bitmaps
  can''t be used.</li>

  <li>The last book you read opens again at startup, even after moving between folders.</li>

  <li>The library shows the page of the book you were reading.</li>

  <li>Jumping to the last page no longer marks a book as finished.</li>

  <li>After changing the font, the index, bookmarks, search or <code class="notranslate">go
  to page</code> open on the first try.</li>

  <li>Opening settings from a picture no longer leaves the reader stuck selecting
  links.</li>

  <li>Books are prepared again the first time you open them after updating.</li>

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
updated: '2026-12-28T02:39:47Z'
version: v4.2.1
version_title: v4.2.1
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

