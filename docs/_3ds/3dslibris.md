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
    size: 16234836
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.0/3dslibris-debug.3dsx
  3dslibris-debug.cia:
    size: 14648256
    size_str: 13 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.0/3dslibris-debug.cia
  3dslibris-sdmc.zip:
    size: 5298918
    size_str: 5 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.0/3dslibris-sdmc.zip
  3dslibris-source.tar.gz:
    size: 68916080
    size_str: 65 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.0/3dslibris-source.tar.gz
  3dslibris.3dsx:
    size: 16474356
    size_str: 15 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.0/3dslibris.3dsx
  3dslibris.cia:
    size: 14877632
    size_str: 14 MiB
    url: https://github.com/RigleGit/3dslibris/releases/download/v4.0.0/3dslibris.cia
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
update_notes: '<h2 dir="auto">3dslibris 4.0.0</h2>

  <p dir="auto">This is a really big release! The main changes:</p>

  <ul dir="auto">

  <li><strong>Faster everywhere.</strong> Page turns are about 10× faster, books open
  in less time the first time, and changing the font size takes a fraction of what
  it did. Books in Chinese, Japanese or Korean gain the most.</li>

  <li><strong>Works well on a nearly full SD card.</strong> On a full card the reader
  used to freeze for seconds at a time while saving. It now reuses its own files instead
  of asking the card for new space, and warns you when the card is almost full.</li>

  <li><strong>Better text.</strong> Words are hyphenated in seven languages, justified
  lines no longer have big gaps, and a paragraph never leaves a single line alone
  at the top or bottom of a screen.</li>

  <li><strong>Footnotes in a popup</strong> on the other screen, and X takes you back
  after following a link.</li>

  <li><strong>Reading statistics</strong>: time spent on each book, progress in the
  library and finished books marked with a check.</li>

  <li><strong>New formats</strong>: Word (<code class="notranslate">.docx</code>),
  Kindle <code class="notranslate">.azw3</code>, <code class="notranslate">.prc</code>
  and <code class="notranslate">.azw</code>, zipped FictionBook (<code class="notranslate">.fbz</code>,
  <code class="notranslate">.fb2.zip</code>) and DjVu scans. Links inside MOBI and
  AZW3 books can be followed.</li>

  </ul>

  <h3 dir="auto">How much faster</h3>

  <p dir="auto">Measured on a real New 3DS XL with an almost full SD card (1.7 GB
  free of 64 GB), before and after the fixes in this release:</p>

  <markdown-accessiblity-table><table role="table">

  <thead>

  <tr>

  <th></th>

  <th>Before</th>

  <th>Now</th>

  <th></th>

  </tr>

  </thead>

  <tbody>

  <tr>

  <td>First page of a Japanese book</td>

  <td>16.6 s</td>

  <td>0.9 s</td>

  <td>95% less</td>

  </tr>

  <tr>

  <td>Opening a comic (CBZ)</td>

  <td>11.6 s</td>

  <td>1.2 s</td>

  <td>90% less</td>

  </tr>

  <tr>

  <td>Opening a PDF</td>

  <td>10.6 s</td>

  <td>1.5 s</td>

  <td>86% less</td>

  </tr>

  <tr>

  <td>Opening a Word document</td>

  <td>5.5 s</td>

  <td>0.7 s</td>

  <td>87% less</td>

  </tr>

  <tr>

  <td>Changing the font size, EPUB with 346 pictures</td>

  <td>25.4 s</td>

  <td>6.4 s</td>

  <td>75% less</td>

  </tr>

  <tr>

  <td>Longest freeze while changing the font size</td>

  <td>8.7 s</td>

  <td>0.45 s</td>

  <td>95% less</td>

  </tr>

  <tr>

  <td>Reading the size of 346 pictures in an EPUB</td>

  <td>6.4 s</td>

  <td>0.5 s</td>

  <td>93% less</td>

  </tr>

  <tr>

  <td>Reading a 720 KB picture in an EPUB</td>

  <td>0.73 s</td>

  <td>0.16 s</td>

  <td>78% less</td>

  </tr>

  <tr>

  <td>Turning a comic page</td>

  <td>0.7 s</td>

  <td>0.4 s</td>

  <td>43% less</td>

  </tr>

  </tbody>

  </table></markdown-accessiblity-table>

  <p dir="auto">Measured in Azahar (emulator) set up as a New 3DS, on the same books
  before and after the update:</p>

  <markdown-accessiblity-table><table role="table">

  <thead>

  <tr>

  <th></th>

  <th>Before</th>

  <th>Now</th>

  <th></th>

  </tr>

  </thead>

  <tbody>

  <tr>

  <td>Turning to the next page while reading</td>

  <td>46 ms</td>

  <td>5 ms</td>

  <td>about 10× faster</td>

  </tr>

  <tr>

  <td>Slowest page turn in a long novel</td>

  <td>559 ms</td>

  <td>47 ms</td>

  <td>about 12× faster</td>

  </tr>

  <tr>

  <td>Opening a Japanese book (204 chapters) for the first time</td>

  <td>22.7 s</td>

  <td>5.0 s</td>

  <td>78% less</td>

  </tr>

  <tr>

  <td>Opening a long English novel for the first time</td>

  <td>21.8 s</td>

  <td>15.5 s</td>

  <td>29% less</td>

  </tr>

  <tr>

  <td>Opening a short EPUB for the first time</td>

  <td>6.1 s</td>

  <td>2.7 s</td>

  <td>56% less</td>

  </tr>

  <tr>

  <td>Changing the font size, Japanese book</td>

  <td>15.1 s</td>

  <td>4.8 s</td>

  <td>68% less</td>

  </tr>

  <tr>

  <td>Changing the font size, long novel</td>

  <td>22.0 s</td>

  <td>13.8 s</td>

  <td>37% less</td>

  </tr>

  <tr>

  <td>Turning a PDF page (average / slowest)</td>

  <td>384 / 576 ms</td>

  <td>342 / 416 ms</td>

  <td>11% / 28% less</td>

  </tr>

  </tbody>

  </table></markdown-accessiblity-table>

  <p dir="auto">Emulator seconds differ from a real console, but the differences between
  before and after are similar. Holding a button to turn many pages in a row is as
  fast as before.</p>

  <h3 dir="auto">Reading</h3>

  <ul dir="auto">

  <li>Justified text hyphenates long words at the end of a line, following the book''s
  language: English (US and UK), Spanish, French, German, Italian, Portuguese and
  Catalan. Soft hyphens in the book are used too. It can be turned off in the settings.</li>

  <li>Justified lines no longer stretch the spaces between words without limit; a
  line that would need very wide gaps stays aligned to the left.</li>

  <li>A paragraph keeps at least two lines together at the bottom or top of a screen.</li>

  <li>Light text on dark themes (Dark, True Dark, Dark Sepia) looks fuller. Light
  themes look the same.</li>

  <li>Footnotes open in a popup on the other screen.</li>

  <li>After following a link or jumping to a chapter, X takes you back. The status
  bar shows "X:back" while there is somewhere to go back to.</li>

  <li>Reading statistics are on the last page of the general settings. The library
  shows how far you are in each book and marks finished books with a check. In the
  book information, X marks a book as finished or not finished.</li>

  </ul>

  <h3 dir="auto">Speed</h3>

  <ul dir="auto">

  <li>While you read, the next page is prepared in the background: on New 3DS the
  whole page is drawn in advance, on Old 3DS the letters it needs.</li>

  <li>Fonts for Chinese, Japanese, Korean, Arabic and Hebrew are read from the SD
  card in large blocks and kept in memory, instead of a little for every new character.</li>

  <li>EPUB books open faster, most of all books split into many small chapters. Picture
  sizes are read in one pass over the file, and large pictures, covers and Word documents
  read the archive in large blocks.</li>

  <li>Comic pages (<code class="notranslate">.cbz</code>) read the archive in large
  blocks: reading a page from the file went from 320 to 55 ms.</li>

  <li>Changing the font size lays out only the pages again. The book''s structure,
  styles and picture sizes are kept, also after you cancel a change with B.</li>

  <li>On New 3DS the reader fonts are kept in memory instead of being read from the
  SD card letter by letter.</li>

  <li>Word documents open with the progress screen, and B cancels.</li>

  <li>Each book is laid out again the first time you open it after updating. Reading
  progress and bookmarks are kept.</li>

  </ul>

  <h3 dir="auto">Nearly full SD card</h3>

  <ul dir="auto">

  <li>Settings and reading statistics are saved only when something changed, and rewritten
  in place instead of as new files.</li>

  <li>When the card is low on space or writes slowly, a new page cache reuses an old
  cache file instead of asking the card for new space. Saving a cache went from 8.7
  s to 0.12 s on a full card.</li>

  <li>When the card is almost full or writes slowly, the library shows a notice on
  the bottom screen. Tap it or press A to close it; if your last book was about to
  reopen, it opens after that.</li>

  </ul>

  <h3 dir="auto">New formats</h3>

  <ul dir="auto">

  <li>Word documents (<code class="notranslate">.docx</code>) open as reflowable books.
  Headings become chapters, lists and tables are shown as text, deleted tracked changes
  are hidden, and bold, italic, underline and strikethrough are kept. Footnotes and
  endnotes are collected in a "Notes" section with links to and from the text. JPEG
  and PNG pictures are shown. Title and author appear in the library.</li>

  <li><code class="notranslate">.azw3</code> books (Kindle KF8, calibre''s default)
  open with text, chapters, pictures and cover. Books with both MOBI and KF8 parts
  still open through the MOBI part.</li>

  <li><code class="notranslate">.prc</code> and <code class="notranslate">.azw</code>
  books open like MOBI books.</li>

  <li>Zipped FictionBook files (<code class="notranslate">.fbz</code>, <code class="notranslate">.fb2.zip</code>)
  open directly, with cover, title and author in the library.</li>

  <li>DjVu scans (<code class="notranslate">.djvu</code>, <code class="notranslate">.djv</code>)
  open in the manga viewer with zoom, pan and saved progress. Only single-file DjVu
  documents are supported. Pages are decoded at screen size when you turn to them,
  so they take a little longer than CBZ pages.</li>

  <li>Links in MOBI and AZW3 books (footnotes, "see chapter" references, contents
  pages) work like EPUB links: hold Y to highlight a link, press A to follow it.</li>

  <li>A Kindle book with DRM shows "password-protected or encrypted book". DRM-protected
  books cannot be opened.</li>

  </ul>

  <h3 dir="auto">Fixes</h3>

  <ul dir="auto">

  <li>MOBI: chapters that start in the middle of a long paragraph open on the right
  page; the chapter menu jumps straight away in books reopened from saved pages; chapters
  with a precise table of contents open on their own page; Amazon books list sub-chapters
  under the right chapter; links and the chapter menu also work when the book''s position
  map is a few bytes short; inline pictures are found more reliably. MOBI books are
  repaginated once after updating, keeping progress and bookmarks.</li>

  <li>MOBI covers: books without images are no longer searched for a cover, the search
  reads only the start of each section, a book without a cover is remembered, and
  covers are searched again once after updating.</li>

  <li>PDF: covers of pages larger than A4 are generated at the right size instead
  of failing or closing the app, covers look smoother, and encrypted or too complex
  PDFs are remembered as "no cover". PDF and XPS pages turn a little faster.</li>

  <li>CBZ covers made from progressive JPEGs are generated faster. The README has
  a new "Reading Manga and Comics" section on baseline vs progressive JPEG pages.</li>

  <li>EPUB: a space after small text, italics or another inline style is no longer
  lost at some font sizes ("XVII el" showed as "XVIIel"), and chapters ending with
  unclosed tags keep their last page and their chapter menu entry.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/192" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/192/hovercard">#192</a>: in Chinese,
  Japanese and Korean text, a character that does not fit at the end of a line moves
  to the next line instead of being cut off. Plain text files no longer get an extra
  blank line there.</li>

  <li><a href="https://github.com/RigleGit/3dslibris/issues/191" data-hovercard-type="issue"
  data-hovercard-url="/RigleGit/3dslibris/issues/191/hovercard">#191</a>: pressing
  near the hinge of a New 3DS no longer moves PDF and manga pages. The C-Stick and
  Circle Pad ignore small movements, and panning still reaches full speed.</li>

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
updated: '2026-12-09T16:56:43Z'
version: v4.0.0
version_title: v4.0.0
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

