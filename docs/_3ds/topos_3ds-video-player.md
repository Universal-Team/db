---
author: mockmodular
avatar: https://avatars.githubusercontent.com/u/85780766?v=4
categories:
- app
- media
color: '#425254'
color_bg: '#425254'
created: '2026-04-08T13:03:39Z'
description: ' topos — True SBS 3D (and normal 2D) Video Player for 3DS | RGB888,
  MVD Hardware Decode, Smooth & Clean '
download_filter: (3dsx|cia)
download_page: https://github.com/mockmodular/topos_3ds-video-player/releases
downloads:
  topos.cia:
    size: 9978816
    size_str: 9 MiB
    url: https://github.com/mockmodular/topos_3ds-video-player/releases/download/0.12.3.6/topos.cia
github: mockmodular/topos_3ds-video-player
icon: https://raw.githubusercontent.com/mockmodular/topos_3ds-video-player/main/resource/icon.png
image: https://raw.githubusercontent.com/mockmodular/topos_3ds-video-player/main/resource/icon.png
layout: app
license: gpl-3.0
license_name: GNU General Public License v3.0
llm_generation: 'yes'
qr:
  topos.cia: https://db.universal-team.net/assets/images/qr/topos-cia.png
source: https://github.com/mockmodular/topos_3ds-video-player
stars: 27
systems:
- 3DS
title: topos_3ds-video-player
update_notes: '<h1 dir="auto">0.12.3.6</h1>

  <h2 dir="auto">End of video: the last frames are shown again</h2>

  <ul dir="auto">

  <li>Software decoding (MPEG-2, H.264 and others with B-frames): at the end of a
  file, the decoder still held the last frames it keeps back for reordering, and they
  were never shown. MPEG-2 lost the last frame and H.264 the last two. At the end
  of the file the decoder is now flushed, and those frames are shown in order.</li>

  <li>Playback ended as soon as no decoded frame was waiting. Frames already converted
  to a texture but not yet on screen (up to 3) were skipped. Playback now ends only
  after every frame has been shown.</li>

  </ul>

  <h2 dir="auto">Stability fixes</h2>

  <ul dir="auto">

  <li>Stopping playback or exiting: if a thread''s message queue was full, the stop
  request could be lost. The player then either waited forever or went on freeing
  resources while threads were still running. Stop requests and their replies are
  now retried until delivered. The player waits for each thread properly and no longer
  stops waiting after the first 100 ms timeout.</li>

  <li>A stop request that arrived while the audio thread was handling a seek was thrown
  away together with the stale audio. It is now kept.</li>

  <li>Seeking near the end of a file: an end-of-file report from a read that started
  before the seek was kept after the seek. Refill was then blocked, and playback could
  stop. It is now ignored.</li>

  <li>Seeking forward in audio-only files took about 5 seconds and discarded the audio
  read in the meantime. The seek is now complete as soon as the decoded audio reaches
  the target, and playback resumes there.</li>

  <li>Files with several audio tracks: one unsupported track used to silence the whole
  file. Unsupported tracks are now skipped and shown as "Unsupported format". If the
  selected track cannot be played, the first playable track is used. The saved track
  preference is not changed.</li>

  <li>A failed video packet preparation was overwritten by the result of the next
  step, so decoding went on anyway. The packet is now dropped.</li>

  </ul>

  <h2 dir="auto">A/V sync and color conversion</h2>

  <ul dir="auto">

  <li>The audio clock now uses the end time of the audio queued to the speaker. Before,
  it used the start time, which made the clock one audio packet late (about 21 to
  26 ms).</li>

  <li>The video delay is now measured for the frame about to be shown, at the moment
  it appears on screen (one display refresh later). It used to be measured for the
  frame already on screen.</li>

  <li>Y2R hardware color conversion (single-call paths): the completion event is obtained
  before the conversion starts. On any failure the transfer is stopped before buffers
  are freed or reused.</li>

  </ul>

  <h2 dir="auto">Simplified</h2>

  <ul dir="auto">

  <li><strong>One video track only.</strong> The first real video stream is played.
  Video files that also contain cover art were opened as two video tracks: the cover
  was shown to the right eye, hardware H.264 decoding (New 3DS) was turned off, and
  playback could stall. These files now play like any other video, including with
  hardware decoding.</li>

  <li><strong>Cover art is no longer shown, for any file.</strong> This covers MP3/FLAC/M4A
  album art and MP4/MKV/MKA covers. Audio files with cover art play as audio only,
  and cover images are not read at all.</li>

  <li><strong>The texture ring has 4 slots instead of 6.</strong> Texture memory drops
  by a third (800×240: from 6 MB to 4 MB). Up to 3 converted frames can wait for display
  instead of 5, so there is less room to absorb a slow frame.</li>

  <li>Closing the lid works as before: the system sleeps, and playback continues when
  the lid is opened. There is no headphone detection. A per-frame sleep setting that
  never had any effect was removed.</li>

  </ul>

  <h2 dir="auto">Notes for testing</h2>

  <ul dir="auto">

  <li>Old 3DS: please check that 800×240 SBS MPEG-2 at 24 fps still plays smoothly
  with 4 texture slots.</li>

  <li>The end of a video: the last frame should appear, and playback should end normally.</li>

  <li>Audio files with cover art (MP3, M4A) should play as audio, and seeking should
  work.</li>

  <li>Seek close to the end of a file, and stop playback while paused.</li>

  </ul>

  <h2 dir="auto">Validation</h2>

  <ul dir="auto">

  <li>Built with devkitARM using the project''s full warning set: 0 errors and 0 warnings.
  With logging enabled: 0 errors and 1 existing warning.</li>

  <li>End-of-file flush: the decoder code from the source was run on a host with FFmpeg
  on the bundled samples. MPEG-2 showed 3614 of 3614 frames (was 3613) and H.264 showed
  3018 of 3018 (was 3016), all in order.</li>

  <li>Stream selection: the demuxer code from the source was run on MP3, FLAC, M4A
  and MKA files with cover art and on MP4/MKV videos with cover art. The cover was
  never selected or read, and seeks landed at the right position.</li>

  <li><strong>On-device validation of this build is still pending.</strong></li>

  </ul>

  <h2 dir="auto">Download</h2>

  <ul dir="auto">

  <li><code class="notranslate">topos.cia</code></li>

  </ul>'
updated: '2026-12-15T19:21:51Z'
version: 0.12.3.6
version_title: topos 0.12.3.6
wiki: https://github.com/mockmodular/topos_3ds-video-player/wiki
---
