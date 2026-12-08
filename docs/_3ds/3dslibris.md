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
    size: 14742164
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v3.2.3/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 13456320
    size_str: 12 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v3.2.3/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5021452
    size_str: 4 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v3.2.3/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 67657321
    size_str: 64 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v3.2.3/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 14953884
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v3.2.3/3dslibris.3dsx
  3dslibris.cia:
    size: 13657024
    size_str: 13 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v3.2.3/3dslibris.cia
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
stars: 206
systems:
- 3DS
title: 3dslibris
unique_ids:
- '0x3D51B'
update_notes: '<h2 dir="auto">3dslibris 3.2.3</h2>

  <p dir="auto">This update fixes EPUB text that shrank after footnote references,
  ruby annotations and some tables. EPUB books can also show their own text colours
  now, and blacked-out words look like the publisher intended.</p>

  <a target="_blank" rel="noopener noreferrer" href="https://github.com/user-attachments/assets/32535751-ab17-4c45-943e-a5d87c61a012"><img
  width="600" alt="side_by_side" src="https://github.com/user-attachments/assets/32535751-ab17-4c45-943e-a5d87c61a012"
  style="max-width: 100%;"></a>

  <h3 dir="auto">Fixes and improvements</h3>

  <ul dir="auto">

  <li><a href="https://github.com/RigleGit/3dslibris/issues/189" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/189/hovercard">#189</a>: a footnote
  reference styled as a smaller superscript or subscript no longer shrinks the rest
  of the paragraph. The text after it keeps the body size and stays justified.</li>

  <li>Text after ruby annotations (for example Japanese furigana) goes back to the
  normal size. It used to stay at the small annotation size.</li>

  <li>A table that crosses a page break no longer picks up a smaller font size from
  an earlier paragraph.</li>

  <li>EPUB books show the text colours from their stylesheets and <code class="notranslate">style</code>
  attributes, so a word in purple or a paragraph in teal looks that way on the 3DS
  too.</li>

  <li>Backgrounds on inline text (<code class="notranslate">span</code>, <code class="notranslate">a</code>,
  <code class="notranslate">em</code> and so on) are drawn. Words the publisher blacked
  out appear as a solid bar, and you no longer read the "xxxx" placeholder underneath.
  In dark mode the bar uses the text colour so you can still see it.</li>

  <li>Strikethrough, underline and overline set in a stylesheet class now work. They
  used to work only in inline styles, or when the class name happened to contain a
  word like "strike".</li>

  <li>EPUB and FB2 books are repaginated the first time you open them after updating.
  Reading progress, bookmarks and preferences are kept.</li>

  </ul>

  <h3 dir="auto">Colour limits</h3>

  <ul dir="auto">

  <li>If a colour is too close to the page background of your theme, the reader uses
  the normal text colour. That covers white text on a white page and near-black text
  in dark mode. A pale highlight on a light page is not drawn for the same reason.</li>

  <li>Colours can be written as <code class="notranslate">#rgb</code>, <code class="notranslate">#rrggbb</code>
  (with or without alpha), <code class="notranslate">rgb()</code>, <code class="notranslate">rgba()</code>
  or about 30 common names such as <code class="notranslate">red</code>, <code class="notranslate">teal</code>
  or <code class="notranslate">navy</code>. <code class="notranslate">hsl()</code>
  and less common names like <code class="notranslate">rebeccapurple</code> are ignored,
  and that text keeps the normal colour.</li>

  <li>Backgrounds are only drawn on inline text. Whole paragraphs and boxes keep the
  page background, and borders are not drawn yet.</li>

  <li>The 3DS screen has fewer colours than a phone or computer, so some shades look
  slightly different.</li>

  <li>Colours only apply to EPUB books.</li>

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
updated: '2026-11-29T12:53:03Z'
version: v3.2.3
version_title: v3.2.3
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

