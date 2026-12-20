---
author: David Abejón
avatar: https://avatars.githubusercontent.com/u/71383097?v=4
categories:
- app
- media
color: '#3eae6e'
color_bg: '#2d8051'
created: '2026-01-09T17:03:05Z'
description: Native Spotify client for Nintendo 3DS
download_page: https://github.com/davidabejon/3DSpotify/releases
downloads:
  3DSpotify.3dsx:
    size: 943244
    size_str: 921 KiB
    url: https://github.com/davidabejon/3DSpotify/releases/download/v1.3.1/3DSpotify.3dsx
  3DSpotify.cia:
    size: 984000
    size_str: 960 KiB
    url: https://github.com/davidabejon/3DSpotify/releases/download/v1.3.1/3DSpotify.cia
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
screenshots:
- description: Playing
  url: https://db.universal-team.net/assets/images/screenshots/3dspotify/playing.png
- description: Search
  url: https://db.universal-team.net/assets/images/screenshots/3dspotify/search.png
source: https://github.com/davidabejon/3DSpotify
stars: 10
systems:
- 3DS
title: 3DSpotify
unique_ids:
- '0xF2A9F'
update_notes: '<h2 dir="auto">What''s Changed</h2>

  <h3 dir="auto">Changes</h3>

  <ul dir="auto">

  <li><strong>The audio key error now explains what''s going on.</strong> Accounts
  affected by Spotify''s audio key restriction used to see "Audio key refused (0x0001)"
  on every song. The Playing screen now says in plain words that Spotify withholds
  the keys from some accounts, that it isn''t a problem with your console or installation,
  and that a remote control mode for every account is on the way. It doesn''t make
  those songs play: see the known issue below. Available in English and Spanish. Addresses
  <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7092516719"
  data-permission-text="Title is private" data-url="https://github.com/davidabejon/3DSpotify/issues/53"
  data-hovercard-type="issue" data-hovercard-url="/davidabejon/3DSpotify/issues/53/hovercard"
  href="https://github.com/davidabejon/3DSpotify/issues/53">#53</a> in <a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7100200802" data-permission-text="Title
  is private" data-url="https://github.com/davidabejon/3DSpotify/issues/54" data-hovercard-type="pull_request"
  data-hovercard-url="/davidabejon/3DSpotify/pull/54/hovercard" href="https://github.com/davidabejon/3DSpotify/pull/54">#54</a>.</li>

  </ul>

  <h3 dir="auto"><g-emoji class="g-emoji" alias="warning">⚠️</g-emoji> Known issue
  (still)</h3>

  <p dir="auto">Some accounts still can''t play audio because of an audio key restriction
  on Spotify''s side (<a href="https://github.com/librespot-org/librespot/issues/1649"
  data-hovercard-type="issue" data-hovercard-url="/librespot-org/librespot/issues/1649/hovercard">librespot#1649</a>).
  The app can''t fix this. A future version will let 3DSpotify act as a remote control
  for your Spotify session on another device, and that will work with every account.</p>

  <p dir="auto"><strong>Full Changelog</strong>: <a href="https://github.com/davidabejon/3DSpotify/compare/v1.3...v1.3.1">v1.3...v1.3.1</a></p>'
updated: '2026-12-18T10:59:26Z'
version: v1.3.1
version_title: 3DSpotify v1.3.1
website: https://davidabejon.github.io/3DSpotify/
---
**3DSpotify** is an unofficial Spotify client for the Nintendo 3DS that plays music **on the console itself**. Download songs and playlists and listen to them on the go with headphones and the console closed. (downloaded songs are encrypted as Spotify's guidelines, no plain ogg/mp3 files are stored, we do not support piracy)

**Spotify Premium** is required.

Note: due to a change on Spotify's side, some newer Premium accounts can't play audio. Check the README before installing.

More details: https://github.com/davidabejon/3DSpotify/blob/main/README.md