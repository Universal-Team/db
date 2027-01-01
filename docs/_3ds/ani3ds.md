---
author: affemitwaffe091
avatar: https://avatars.githubusercontent.com/u/222526329?v=4
categories:
- media
color: '#534976'
color_bg: '#534976'
created: '2026-11-28T23:48:00Z'
description: a web scraper app for the new 3ds and new 2ds that allows you to stream
  anime directly on the console
download_page: https://github.com/affemitwaffe091/ani3ds/releases
downloads:
  SHA256SUMS.txt:
    size: 77
    size_str: 77 Bytes
    url: https://github.com/affemitwaffe091/ani3ds/releases/download/v0.4.0/SHA256SUMS.txt
  ani3ds.cia:
    size: 2929600
    size_str: 2 MiB
    url: https://github.com/affemitwaffe091/ani3ds/releases/download/v0.4.0/ani3ds.cia
github: affemitwaffe091/ani3ds
icon: https://raw.githubusercontent.com/affemitwaffe091/ani3ds/main/3ds/icon.png
image: https://raw.githubusercontent.com/affemitwaffe091/ani3ds/main/3ds/banner.png
image_length: 4782
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
qr:
  ani3ds.cia: https://db.universal-team.net/assets/images/qr/ani3ds-cia.png
recent_releases: 0
release_is_git: false
source: https://github.com/affemitwaffe091/ani3ds
stars: 26
systems:
- 3DS
title: ani3ds
unique_ids:
- '0xA3D51'
update_notes: '<h1 dir="auto">Changelog</h1>

  <h2 dir="auto">0.4.0</h2>

  <h3 dir="auto">Offline downloads and download manager</h3>

  <ul dir="auto">

  <li>Download a selected episode or queue all remaining episodes with confirmation.
  Browse while downloads run, and manage queued and saved episodes in the Downloads
  tab.</li>

  <li>Persistent queue and pause state; pause, resume, retry and cancel individual
  entries, with progress, byte count and smoothed transfer speed. Episode pages mark
  queued and saved episodes.</li>

  <li>Independent 480p/720p download quality; 1–9 parallel transfers (four by default),
  with Normal and Eco CPU modes.</li>

  <li>Resumable finite, unencrypted HLS downloads, including muxed and split audio/video,
  with compatibility for supported AAC and fMP4 resources. Other supported streams
  use lossless MP4 remuxing; the fallback does not resume partial MP4 files.</li>

  <li>Packed DL5 storage: one media file for muxed TS streams or one video and one
  audio file for split TS streams. A dedicated SD writer and bounded RAM buffers reduce
  file creation, directory operations and SD contention. Byte-range playlists retain
  playback order and seeking without re-encoding.</li>

  <li>Compact checksummed journal recovers committed packed segments after interruption.
  Existing file-based caches use a manifest-bound resume index, batched directory
  checks and bounded-size folders. Old saved MP4 and DL1–DL4 files remain supported.</li>

  <li>Safely verify cached samples when signed stream URLs change; restart an incompatible
  manifest instead of mixing media.</li>

  <li>Automatic recovery from packed write/close failures: ten-second countdown, up
  to three retries, and detailed operation/errno logging. HTTP 429 segment responses
  stop transfers and honor a known Retry-After up to five minutes; otherwise the queue
  pauses for manual intervention. Site-level 429 errors also pause the queue when
  reported.</li>

  <li>Download-specific socket tuning, larger socket pool with fallback, and reduced
  redundant filesystem checks. Actual speeds vary by provider, network and card.</li>

  <li>Continue downloads with the lid closed while Ani3DS stays in the foreground.
  Both backlights switch off; normal sleep resumes at completion. Optional green notification
  LED pulses every 2.5 seconds with the lid closed until reopened (one pulse with
  the lid open). Low battery protection; both options are configurable.</li>

  <li>Offline playback through the same hardware player, including subtitles, saved
  positions, AniSkip timings, seeking and next consecutive downloaded episode. Saved
  library sorted by title/language/episode. Downloads pause before playback and resume
  while browsing.</li>

  </ul>

  <h3 dir="auto">Playback and controls</h3>

  <ul dir="auto">

  <li>Improved MVD output ownership and ring-buffer handling; avoid unnecessary frame
  copies and filter only shrinking display axes to reduce rendering overhead.</li>

  <li>Handle verified trailing zero padding in H.264 Annex B packets after partial
  decoder consumption; improve decoder startup handling.</li>

  <li>Improve source selection: a mirror with only over-limit video no longer prevents
  a compatible sibling from being tried.</li>

  <li>New graphical touch player: timeline preview and seek, pause/resume, stop, ten-second
  jumps, next episode, subtitle toggle/size/position, volume and 400/800-pixel controls.</li>

  <li>Restore saved playback position with resume prompts and prefer unfinished episodes
  in navigation. Preserve the classic button-driven player.</li>

  <li>Shared system-font UTF-8 subtitle rendering with improved wrapping, region-dependent
  character coverage and three vertical placements. Unsupported glyphs use a fallback
  character.</li>

  <li>AniSkip opening/ending markers and optional automatic skipping, using episode-specific
  MyAnimeList metadata and runtime checks. Preference is saved; skipping is off by
  default.</li>

  <li>Display actual source resolution, frame rate, buffer status and battery percentage
  in the graphical player. Keep 480p as the default quality.</li>

  </ul>

  <h3 dir="auto">Interface and maintenance</h3>

  <ul dir="auto">

  <li>Home checks once per launch for a newer GitHub release using a low-priority
  header-only request. No automatic installation.</li>

  <li>Restore the X-button subtitle scan shortcut; downloading is touch-only on the
  episode page to avoid accidental bulk queueing.</li>

  <li>Additional regression coverage for rendering, H.264 padding, subtitle layout,
  touch controls, source selection, AniSkip, download storage, rate calculation, power
  management, recovery and update checks.</li>

  <li>Updated build dependencies, FFmpeg MP4 muxing/AAC bitstream support and documentation.</li>

  </ul>

  <h3 dir="auto">Installation and testing</h3>

  <p dir="auto">Install the CIA over the existing installation on a New 3DS or New
  2DS XL. Existing settings and history are retained.</p>'
updated: '2026-12-12T22:26:13Z'
version: v0.4.0
version_title: Ani3DS 0.4.0
---
a web scraper app for the new 3ds and new 2ds that allows you to stream anime directly on the console by fetching it from a website based of ani-cli, o3ds and o2ds not supported as they dont have a mvd