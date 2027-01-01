---
author: Ankush Singh
avatar: https://avatars.githubusercontent.com/u/50258860?v=4
categories:
- utility
color: '#cceeee'
color_bg: '#6d8080'
created: '2026-08-30T18:15:19Z'
description: Download files straight onto your Nintendo 3DS from a URL or QR code
download_filter: .(cia|3dsx)$
download_page: https://github.com/ankushKun/3dsDL/releases
downloads:
  3dsDL.3dsx:
    size: 4208880
    size_str: 4 MiB
    url: https://github.com/ankushKun/3dsDL/releases/download/v0.10.1/3dsDL.3dsx
  3dsDL.cia:
    size: 3130304
    size_str: 2 MiB
    url: https://github.com/ankushKun/3dsDL/releases/download/v0.10.1/3dsDL.cia
github: ankushKun/3dsDL
icon: https://raw.githubusercontent.com/ankushKun/3dsDL/main/resources/icon-3dsdl.png
image: https://raw.githubusercontent.com/ankushKun/3dsDL/main/resources/banner-3dsdl.png
image_length: 17478
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
qr:
  3dsDL.cia: https://db.universal-team.net/assets/images/qr/3dsdl-cia.png
recent_releases: 0
release_is_git: false
source: https://github.com/ankushKun/3dsDL
stars: 323
systems:
- 3DS
title: 3dsDL
unique_ids:
- '0x3D5D1'
update_notes: '<p dir="auto"><strong>Updating:</strong> open <strong>Settings &gt;
  Updates</strong> in 3dsDL and it installs this in place. To install fresh, scan
  the QR code on <strong><a href="https://ankush.one/3dsDL/" rel="nofollow">ankush.one/3dsDL</a></strong>
  with FBI''s <strong>Remote Install &gt; Scan QR Code</strong>, or download <code
  class="notranslate">3dsDL.cia</code> / <code class="notranslate">3dsDL.3dsx</code>
  below.</p>

  <h2 dir="auto">What''s new</h2>

  <h3 dir="auto">Installs</h3>

  <ul dir="auto">

  <li>Installs can be stopped again, direct installs included. Two can''t be: reinstalling
  3dsDL itself, and an install after Replace removed the installed version, as stopping
  either would leave no software at all.</li>

  <li>Stopping something in a batch (the queue, Files'' Install All, or CIAs sent
  from the page) asks <strong>Keep Going</strong>, <strong>Skip This One</strong>
  or <strong>Stop All</strong>. Skip This One moves on to the next one, and a skipped
  download stays in the queue.</li>

  <li>System apps and applets, such as a replacement keyboard, can be installed from
  Files after a red warning with <strong>Install Anyway</strong>. Only a newer version
  goes in, and a system title is never removed. Firmware, system modules, system data
  and the HOME Menu are still refused.</li>

  </ul>

  <h3 dir="auto">Receive and 3ds.local</h3>

  <ul dir="auto">

  <li>Download a folder, or several selected files and folders, as one ZIP (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6377950696" data-permission-text="Title
  is private" data-url="https://github.com/ankushKun/3dsDL/issues/44" data-hovercard-type="issue"
  data-hovercard-url="/ankushKun/3dsDL/issues/44/hovercard" href="https://github.com/ankushKun/3dsDL/issues/44">#44</a>).</li>

  <li>The page''s downloads go out side by side, so a big one no longer holds up the
  page or another download (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="6554621565" data-permission-text="Title is private" data-url="https://github.com/ankushKun/3dsDL/issues/51"
  data-hovercard-type="issue" data-hovercard-url="/ankushKun/3dsDL/issues/51/hovercard"
  href="https://github.com/ankushKun/3dsDL/issues/51">#51</a>).</li>

  <li>A folder dragged onto the page keeps its empty folders. <code class="notranslate">.DS_Store</code>,
  <code class="notranslate">Thumbs.db</code> and <code class="notranslate">desktop.ini</code>
  inside it stay behind. The Upload Folder button still can''t send empty folders,
  because browsers never tell a page about them, so drag the folder instead.</li>

  <li>Files the browser can''t read are counted in a message instead of quietly left
  out.</li>

  </ul>

  <h3 dir="auto">Titles and Files</h3>

  <ul dir="auto">

  <li>Titles starts with a Homebrew row while there are <code class="notranslate">.3dsx</code>
  apps, and <strong>R</strong> opens the Homebrew list: the apps in <code class="notranslate">/3ds/</code>
  and its folders, with their names and icons. Each one has Start, Show in Files and
  Delete (<a class="issue-link js-issue-link" data-error-text="Failed to load title"
  data-id="6133918540" data-permission-text="Title is private" data-url="https://github.com/ankushKun/3dsDL/issues/30"
  data-hovercard-type="issue" data-hovercard-url="/ankushKun/3dsDL/issues/30/hovercard"
  href="https://github.com/ankushKun/3dsDL/issues/30">#30</a>).</li>

  <li>The path above Files'' list is made of parts to tap to go up. A long path folds
  its middle into "...", which lists the folders inside (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="6134024664" data-permission-text="Title
  is private" data-url="https://github.com/ankushKun/3dsDL/issues/31" data-hovercard-type="issue"
  data-hovercard-url="/ankushKun/3dsDL/issues/31/hovercard" href="https://github.com/ankushKun/3dsDL/issues/31">#31</a>).</li>

  </ul>

  <h3 dir="auto">Downloads</h3>

  <ul dir="auto">

  <li>On start-up, 3dsDL deletes leftover part files that no History entry can resume.
  A crash or power cut leaves them behind, hidden, taking up space.</li>

  </ul>

  <h2 dir="auto">Thanks</h2>

  <ul dir="auto">

  <li><a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/fuu90/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/fuu90">@fuu90</a>
  (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6133918540"
  data-permission-text="Title is private" data-url="https://github.com/ankushKun/3dsDL/issues/30"
  data-hovercard-type="issue" data-hovercard-url="/ankushKun/3dsDL/issues/30/hovercard"
  href="https://github.com/ankushKun/3dsDL/issues/30">#30</a>, <a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6134024664" data-permission-text="Title
  is private" data-url="https://github.com/ankushKun/3dsDL/issues/31" data-hovercard-type="issue"
  data-hovercard-url="/ankushKun/3dsDL/issues/31/hovercard" href="https://github.com/ankushKun/3dsDL/issues/31">#31</a>),
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/SebastianNeiswanger/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/SebastianNeiswanger">@SebastianNeiswanger</a>
  (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6377950696"
  data-permission-text="Title is private" data-url="https://github.com/ankushKun/3dsDL/issues/44"
  data-hovercard-type="issue" data-hovercard-url="/ankushKun/3dsDL/issues/44/hovercard"
  href="https://github.com/ankushKun/3dsDL/issues/44">#44</a>) and <a class="user-mention
  notranslate" data-hovercard-type="user" data-hovercard-url="/users/RedLightningStudios/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/RedLightningStudios">@RedLightningStudios</a>
  (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6554621565"
  data-permission-text="Title is private" data-url="https://github.com/ankushKun/3dsDL/issues/51"
  data-hovercard-type="issue" data-hovercard-url="/ankushKun/3dsDL/issues/51/hovercard"
  href="https://github.com/ankushKun/3dsDL/issues/51">#51</a>) for the requests and
  reports.</li>

  <li>The tester who wrote in about empty folders going missing from uploads.</li>

  </ul>

  <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/ankushKun/3dsDL/compare/v0.10.0...v0.10.1"><tt>v0.10.0...v0.10.1</tt></a></p>'
updated: '2026-12-16T09:38:18Z'
version: v0.10.1
version_title: 3dsDL v0.10.1
website: https://ankush.one/3dsDL
---
3dsDL puts files on the SD card while the console stays on, with no card reader and no computer. Scan a QR code, type a link or send one from your phone, and it saves the file, installs it if it's a CIA, and lets you manage what's on the card. It's built to replace FBI, which is no longer maintained, and it looks and feels like the console's own system software.

It grew out of [Multidownload](https://github.com/hax0kartik/Multidownload) by hax0kartik, and follows FBI's install sequence, seed handling and remote install protocol.

## Features

- **Downloads:** verified HTTPS, split across up to four connections when the server allows it, with resume after a dropped connection, Google Drive links that skip Drive's virus-scan page, and a queue for scanning many QR codes in a row.
- **Installs:** CIAs and Azahar's compressed `.zcia` files with their seeds, streamed straight into the install service when the SD card is too full to keep a copy. A batch carries on past a CIA that fails and names what went wrong at the end.
- **Receive:** links from a phone on the same Wi-Fi, from websites (after asking) and from FBI's `servefiles.py`, `sendurls.py` and Boop.
- **SD card from a browser:** a Finder-style page to upload, download, move, copy and delete files, edit them in a code editor, and install uploaded CIAs, with no FTP app. Also answers at `http://3ds.local/`, and Always Allow remembers a browser so it isn't asked again.
- **Files:** a file manager with favourites, options sheets, a picture viewer, a text editor, a hex view and SHA-256 checks.
- **Archives:** extracts ZIP, 7z, RAR and tar files, refusing paths that would leave the folder.
- **Titles:** one list of installed software, each game with its update, DLC, tickets and extra data, and a page to launch it, back up its saves, export its ticket or delete it. What's left of software that's gone sits at the end.
- **Saves:** save data and extra data backup, restore and browsing, compatible with Checkpoint's backups.
- **Lid closed:** downloads, installs and transfers keep going with the lid shut, and the notification LED shows amber for a question, blue while working, then green or red for how it went.
- **Updates:** updates itself from GitHub releases, checking each download against its SHA-256 checksum.
- **Crash reports:** a session log and a crash report on the SD card, ready to attach to a bug report.

See the [guide](https://github.com/ankushKun/3dsDL/blob/main/docs/USAGE.md) for how each part works, the controls and the settings.