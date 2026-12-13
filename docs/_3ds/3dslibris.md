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
    size: 16262784
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.0/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14664640
    size_str: 13 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.0/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5298918
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.0/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 68979961
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.0/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16508408
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.0/3dslibris.3dsx
  3dslibris.cia:
    size: 14898112
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.1.0/3dslibris.cia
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
stars: 211
systems:
- 3DS
title: 3dslibris
unique_ids:
- '0x3D51B'
update_notes: '<h2 dir="auto">3dslibris 4.1.0</h2>

  <p dir="auto">The screens now dim and switch off when you leave the console alone,
  justified text has fewer wide gaps between words, and after an update the library
  tells you what changed.</p>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li><a href="https://github.com/RigleGit/3dslibris/issues/196" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/196/hovercard">#196</a>: after 3
  minutes without input both screens dim to the lowest brightness, and after 10 minutes
  they turn off. The first press only wakes them; it does not turn a page or open
  anything. Your brightness comes back as it was, also when you press HOME, close
  the lid or quit.</li>

  <li><code class="notranslate">dim screens</code> (off, 1, 3 or 5 minutes) and <code
  class="notranslate">screens off</code> (off, 5, 10, 15 or 30 minutes) are on the
  last <code class="notranslate">GENERAL</code> settings page.</li>

  <li>The first time you open a new version, the library shows a short summary of
  the changes. It appears once; the full notes stay on this page.</li>

  <li>The low SD card notice uses the same window, so long messages can scroll with
  the D-Pad, the Circle Pad or by dragging.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/197" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/197/hovercard">#197</a>: justified
  paragraphs choose where to break lines for the whole paragraph, so the extra space
  is spread across lines instead of leaving a few lines with very wide gaps. It helps
  with hyphenation on or off.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/198" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/198/hovercard">#198</a>: a line of
  text could go missing at the end of a page in vertical mode.</li>

  <li>Some EPUBs no longer show blank pages after the cover or before each chapter.
  Books like Project Gutenberg''s had one or two empty pages at every chapter start.</li>

  <li>Some EPUBs no longer leave the first screen empty with the cover on the second
  one, and no longer add a blank page after chapters that end with broken markup (common
  in Calibre conversions).</li>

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
updated: '2026-12-13T21:15:36Z'
version: v4.1.0
version_title: v4.1.0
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

