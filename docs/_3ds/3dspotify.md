---
author: David Abejón
avatar: https://avatars.githubusercontent.com/u/71383097?v=4
categories:
- media
color: '#3eae6e'
color_bg: '#2d8051'
created: '2026-01-09T17:03:05Z'
description: Native Spotify client for Nintendo 3DS
download_page: https://github.com/davidabejon/3DSpotify/releases
downloads:
  3DSpotify.3dsx:
    size: 982848
    size_str: 959 KiB
    url: https://github.com/davidabejon/3DSpotify/releases/download/v1.5.0/3DSpotify.3dsx
  3DSpotify.cia:
    size: 1012672
    size_str: 988 KiB
    url: https://github.com/davidabejon/3DSpotify/releases/download/v1.5.0/3DSpotify.cia
github: davidabejon/3DSpotify
icon: https://raw.githubusercontent.com/davidabejon/3DSpotify/refs/heads/main/assets/icon.png
image: https://raw.githubusercontent.com/davidabejon/3DSpotify/refs/heads/main/assets/banner.png
image_length: 23664
layout: app
license: apache-2.0
license_name: Apache License 2.0
llm_generation: 'yes'
qr:
  3DSpotify.cia: https://db.universal-team.net/assets/images/qr/3dspotify-cia.png
recent_releases: 2
release_is_git: false
screenshots:
- description: Playing
  url: https://db.universal-team.net/assets/images/screenshots/3dspotify/playing.png
- description: Search
  url: https://db.universal-team.net/assets/images/screenshots/3dspotify/search.png
source: https://github.com/davidabejon/3DSpotify
stars: 11
systems:
- 3DS
title: 3DSpotify
unique_ids:
- '0xF2A9F'
update_notes: '<h2 dir="auto">What''s Changed</h2>

  <h3 dir="auto">New features</h3>

  <ul dir="auto">

  <li><strong>Pick up where you left off</strong>: the app now keeps the queue, the
  position in the song, the volume and the tab when you close it. Press <strong>A</strong>
  to carry on. <strong>Settings → General → Tab on start</strong> has a new <strong>Last
  used</strong> option. (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="7342518613" data-permission-text="Title is private" data-url="https://github.com/davidabejon/3DSpotify/issues/84"
  data-hovercard-type="pull_request" data-hovercard-url="/davidabejon/3DSpotify/pull/84/hovercard"
  href="https://github.com/davidabejon/3DSpotify/pull/84">#84</a>)</li>

  <li><strong>Play a random song from a playlist</strong> with the new shuffle button
  next to the download one. It also turns shuffle on. (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="7342518613" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/84" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/84/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/84">#84</a>)</li>

  <li><strong>Full albums</strong>: albums are no longer cut off at 24 songs, either
  on their page or in the queue. (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="7342518613" data-permission-text="Title is private" data-url="https://github.com/davidabejon/3DSpotify/issues/84"
  data-hovercard-type="pull_request" data-hovercard-url="/davidabejon/3DSpotify/pull/84/hovercard"
  href="https://github.com/davidabejon/3DSpotify/pull/84">#84</a>)</li>

  <li><strong>The song playing is highlighted</strong> in albums, playlists and search
  results. (<a class="issue-link js-issue-link" data-error-text="Failed to load title"
  data-id="7342518613" data-permission-text="Title is private" data-url="https://github.com/davidabejon/3DSpotify/issues/84"
  data-hovercard-type="pull_request" data-hovercard-url="/davidabejon/3DSpotify/pull/84/hovercard"
  href="https://github.com/davidabejon/3DSpotify/pull/84">#84</a>)</li>

  <li><strong>Better playback controls</strong> (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="7342518613" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/84" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/84/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/84">#84</a>):

  <ul dir="auto">

  <li><strong>Previous</strong> starts the song over if it is more than 3 seconds
  in, once the track has fully loaded.</li>

  <li>You can skip while a song loads or after it fails.</li>

  <li>Online, a song that fails is skipped on its own. It stops after three failures
  in a row.</li>

  <li>Unplugging the headphones pauses the music.</li>

  <li><strong>B</strong> on the Playing tab goes back to the tab you came from.</li>

  </ul>

  </li>

  </ul>

  <h3 dir="auto">Improvements</h3>

  <ul dir="auto">

  <li><strong>Smoother audio</strong>: sound is now decoded on its own thread, so
  a busy interface no longer cuts it. (<a class="issue-link js-issue-link" data-error-text="Failed
  to load title" data-id="7365313211" data-permission-text="Title is private" data-url="https://github.com/davidabejon/3DSpotify/issues/85"
  data-hovercard-type="pull_request" data-hovercard-url="/davidabejon/3DSpotify/pull/85/hovercard"
  href="https://github.com/davidabejon/3DSpotify/pull/85">#85</a>)</li>

  <li><strong>New 3DS</strong>: the <code class="notranslate">.3dsx</code> now runs
  at 804 MHz, like the <code class="notranslate">.cia</code>. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7340701887" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/83" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/83/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/83">#83</a>)</li>

  <li><strong>START</strong> asks for a second press before closing the app. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7340055211" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/82" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/82/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/82">#82</a>)</li>

  </ul>

  <h3 dir="auto">Fixes</h3>

  <ul dir="auto">

  <li>Long sessions no longer need a reconnect after about an hour. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7340701887" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/83" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/83/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/83">#83</a>)</li>

  <li>If the Wi-Fi drops, the app goes offline without freezing on a download in progress:
  downloaded music keeps playing and the download waits for the connection. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7340701887" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/83" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/83/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/83">#83</a>)</li>

  <li>A power off while the settings were being saved no longer loses the pairing.
  (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7340055211"
  data-permission-text="Title is private" data-url="https://github.com/davidabejon/3DSpotify/issues/82"
  data-hovercard-type="pull_request" data-hovercard-url="/davidabejon/3DSpotify/pull/82/hovercard"
  href="https://github.com/davidabejon/3DSpotify/pull/82">#82</a>)</li>

  <li>Downloads are safer: a damaged or unsaved download index no longer gets your
  files deleted, and the app tells you about it. (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="7340055211" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/82" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/82/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/82">#82</a>)</li>

  <li>Long tracks at High quality now play, at a lower quality when they don''t fit
  in memory. (<a class="issue-link js-issue-link" data-error-text="Failed to load
  title" data-id="7340055211" data-permission-text="Title is private" data-url="https://github.com/davidabejon/3DSpotify/issues/82"
  data-hovercard-type="pull_request" data-hovercard-url="/davidabejon/3DSpotify/pull/82/hovercard"
  href="https://github.com/davidabejon/3DSpotify/pull/82">#82</a>)</li>

  <li>Fixed problems that could affect connecting to Spotify. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7340055211" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/82" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/82/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/82">#82</a>)</li>

  <li>The search keyboard no longer restricts what you can type. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7340055211" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/82" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/82/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/82">#82</a>)</li>

  <li>The Circle Pad no longer skips songs while you scroll lyrics. (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7340055211" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/82" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/82/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/82">#82</a>)</li>

  </ul>

  <h3 dir="auto"><g-emoji class="g-emoji" alias="warning">⚠️</g-emoji> Known issue</h3>

  <p dir="auto">Some accounts still can''t play audio because of an audio key restriction
  on Spotify''s side (<a href="https://github.com/librespot-org/librespot/issues/1649"
  data-hovercard-type="issue" data-hovercard-url="/librespot-org/librespot/issues/1649/hovercard">librespot#1649</a>).
  The app can''t fix this. A future version will let 3DSpotify act as a remote control
  for your Spotify session on another device, and that will work with every account.</p>

  <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/davidabejon/3DSpotify/compare/v1.4.0...v1.5.0"><tt>v1.4.0...v1.5.0</tt></a></p>'
updated: '2026-12-29T21:12:53Z'
version: v1.5.0
version_title: 3DSpotify v1.5.0
website: https://davidabejon.github.io/3DSpotify/
---
**3DSpotify** is an unofficial Spotify client for the Nintendo 3DS that plays music **on the console itself**. Download songs and playlists and listen to them on the go with headphones and the console closed. (downloaded songs are encrypted as Spotify's guidelines, no plain ogg/mp3 files are stored, we do not support piracy)

**Spotify Premium** is required.

Note: due to a change on Spotify's side, some newer Premium accounts can't play audio. Check the README before installing.

More details: https://github.com/davidabejon/3DSpotify/blob/main/README.md