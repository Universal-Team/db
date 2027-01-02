---
author: Rodrigo Iglesias
avatar: https://avatars.githubusercontent.com/u/8595185?v=4
categories:
- media
color: '#bfa387'
color_bg: '#806d5a'
created: '2026-03-12T11:06:40Z'
description: An ebook and manga reader for Nintendo 3DS
download_page: https://github.com/RigleGit/3dslibris/releases
downloads:
  3dslibris-debug.3dsx:
    size: 16262164
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.2/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14676928
    size_str: 13 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.2/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5328592
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.2/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 68943122
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.2/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16539508
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.2/3dslibris.3dsx
  3dslibris.cia:
    size: 14926784
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.2.2/3dslibris.cia
github: RigleGit/3dslibris
icon: https://raw.githubusercontent.com/RigleGit/3dslibris/refs/heads/main/assets/release/icon-32x32.png
image: https://raw.githubusercontent.com/RigleGit/3dslibris/refs/heads/main/assets/release/banner.png
image_length: 48063
layout: app
license: GPL 2.0 or later, AGPL 3.0 or later
llm_generation: 'yes'
qr:
  3dslibris-debug.cia: https://db.universal-team.net/assets/images/qr/3dslibris-debug-cia.png
  3dslibris.cia: https://db.universal-team.net/assets/images/qr/3dslibris-cia.png
recent_releases: 4
release_is_git: false
screenshots:
- description: Menu
  url: https://db.universal-team.net/assets/images/screenshots/3dslibris/menu.png
- description: Reading
  url: https://db.universal-team.net/assets/images/screenshots/3dslibris/reading.png
source: https://github.com/RigleGit/3dslibris
stars: 218
systems:
- 3DS
title: 3dslibris
unique_ids:
- '0x3D51B'
- '0x3D51C'
update_notes: '<h2 dir="auto">3dslibris 4.2.2</h2>

  <p dir="auto">Fixes for chapter lists that opened the wrong page, jumps that were
  not saved, and text that was cut off or hidden.</p>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li>Jumps from the index, the bookmark list or <code class="notranslate">go to page</code>
  are saved, even if you change the font and cancel.</li>

  <li>Updating from 2.6.4 or older keeps the page, bookmarks and settings of every
  book. If an earlier update lost them, they come back for the books you have not
  opened since.</li>

  <li>Word, Markdown, ODT and MOBI: choosing a chapter no longer opens the book''s
  own list of contents.</li>

  <li>EPUB: parts are listed before their chapters, and entries that were missing
  or repeated in the index now appear.</li>

  <li>EPUB: text and bold that some styles hid by mistake are shown.</li>

  <li>EPUB: separator lines no longer cross out the text above them.</li>

  <li>EPUB: some books were prepared again every time.</li>

  <li>Long lines of preformatted text continue on the next line instead of being cut
  off.</li>

  <li>Markdown: letters are no longer cut off at the right edge, and bold and italics
  continue on the next page.</li>

  <li>Hebrew and Arabic: text keeps its direction after a full-page picture and in
  preformatted text.</li>

  <li>Justified lines with note numbers reach the margin.</li>

  <li>TXT, RTF and MOBI: stray control characters no longer break lines or styles.</li>

  <li>The index opens on the chapter you are reading, even when its entries are out
  of order.</li>

  <li>The time remaining no longer counts a jump as a page you read.</li>

  <li><code class="notranslate">clear cache</code> inside a folder also refreshes
  the books outside it.</li>

  <li>The <code class="notranslate">back</code> button shows its arrow instead of
  the settings gear.</li>

  <li>EPUB, FB2 and MOBI books are prepared again the first time you open them after
  updating.</li>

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
updated: '2026-12-28T14:21:12Z'
version: v4.2.2
version_title: v4.2.2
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

<details class="alert alert-secondary"><summary>3dslibris-debug.3dsx</summary>
<ol>
<li>Download <code>3dslibris-debug.3dsx</code> to <code>/3ds/3dslibris-debug.3dsx</code> on your SD card</li>
<li>Download <code>3dslibris-sdmc.zip</code></li>
<li>Extract <code>/3ds</code> from the zip to <code>/3ds</code> on your SD card</li>
</ol>
</details>

<details class="alert alert-secondary"><summary>3dslibris-debug.cia</summary>
<ol>
<li>Download <code>3dslibris-debug.cia</code> to <code>/cias/3dslibris-debug.cia</code> on your SD card</li>
<li>Download <code>3dslibris-sdmc.zip</code></li>
<li>Extract <code>/3ds</code> from the zip to <code>/3ds</code> on your SD card</li>
<li>Insert your SD card back into your 3DS and turn it on</li>
<li>Install and delete <code>/cias/3dslibris-debug.cia</code> using FBI or GodMode9</li>
</ol>
</details>

