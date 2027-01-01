---
author: tinaut1986
avatar: https://avatars.githubusercontent.com/u/2151921?v=4
categories:
- game-port
color: '#315552'
color_bg: '#315552'
created: '2026-09-30T14:23:24Z'
description: 'Native 3DS port of Super Metroid: 60 fps, stereoscopic 3D and widescreen'
download_filter: ^sm-3ds\.(cia|3dsx)$
download_page: https://github.com/tinaut1986/sm-3ds/releases
downloads:
  sm-3ds.3dsx:
    size: 3938352
    size_str: 3 MiB
    url: https://github.com/tinaut1986/sm-3ds/releases/download/v1.0.14/sm-3ds.3dsx
  sm-3ds.cia:
    size: 3204032
    size_str: 3 MiB
    url: https://github.com/tinaut1986/sm-3ds/releases/download/v1.0.14/sm-3ds.cia
github: tinaut1986/sm-3ds
icon: https://raw.githubusercontent.com/tinaut1986/sm-3ds/main/resources/icon.png
image: https://raw.githubusercontent.com/tinaut1986/sm-3ds/main/resources/banner.png
image_length: 72138
layout: app
license: mit
license_name: MIT License
llm_generation: 'yes'
preinstall_message: Requires your own Super Metroid SNES ROM (Japan/USA; PAL and patched
  ROMs are rejected) in sdmc:/3ds/Super Metroid 3DS/.
qr:
  sm-3ds.cia: https://db.universal-team.net/assets/images/qr/sm-3ds-cia.png
recent_releases: 1
release_is_git: false
screenshots:
- description: Bottom items tracker
  url: https://db.universal-team.net/assets/images/screenshots/super-metroid-3ds/bottom-items-tracker.png
- description: Bottom map
  url: https://db.universal-team.net/assets/images/screenshots/super-metroid-3ds/bottom-map.png
- description: Bottom status
  url: https://db.universal-team.net/assets/images/screenshots/super-metroid-3ds/bottom-status.png
- description: Gameplay wide
  url: https://db.universal-team.net/assets/images/screenshots/super-metroid-3ds/gameplay-wide.png
- description: Titlescreen
  url: https://db.universal-team.net/assets/images/screenshots/super-metroid-3ds/titlescreen.png
source: https://github.com/tinaut1986/sm-3ds
stars: 76
systems:
- 3DS
title: Super Metroid 3DS
unique_ids:
- '0x7E8E5'
update_notes: '<p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/tinaut1986/sm-3ds/releases/download/v1.0.14/QR-v1.0.14.png"><img
  src="https://github.com/tinaut1986/sm-3ds/releases/download/v1.0.14/QR-v1.0.14.png"
  alt="QR code for the v1.0.14 CIA" style="max-width: 100%;"></a></p>


  <h2 dir="auto">What''s new</h2>

  <ul dir="auto">

  <li>RetroAchievements: the achievement list is now downloaded compressed (about
  17 KB instead of 92 KB). This should fix the "Invalid JSON" error on consoles where
  the download was always cut at the same point.</li>

  <li>An achievement list that arrives incomplete is now detected and downloaded again.</li>

  <li>The battery on the bottom screen shows its charge in percent, with electricity
  running through it while it charges.</li>

  <li>Old 3DS and 2DS: no more small hitch each time the clock, the Wi-Fi signal or
  the battery on the bottom screen changes.</li>

  <li>Author and project page at the end of OPTIONS.</li>

  </ul>


  <h2 dir="auto">Downloads</h2>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/sm-3ds/releases/download/v1.0.14/sm-3ds.cia">sm-3ds.cia</a>:
  install it with FBI (or scan the QR code).</li>

  <li><a href="https://github.com/tinaut1986/sm-3ds/releases/download/v1.0.14/sm-3ds.3dsx">sm-3ds.3dsx</a>:
  for the Homebrew Launcher, copy it to <code class="notranslate">/3ds/</code> on
  the SD card (it replaces the old one).</li>

  </ul>

  <p dir="auto">The ROM is not included. Supply your own Super Metroid (Japan, USA)<br>

  ROM, see the README.</p>

  <h2 dir="auto">Changelog</h2>

  <ul dir="auto">

  <li>docs: release notes for v1.0.14, as approved (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/59be283cceb6414f6810494ad0eea67b238021cf/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/59be283cceb6414f6810494ad0eea67b238021cf"><tt>59be283</tt></a>)</li>

  <li>docs: release notes for v1.0.14 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/dade48defb4365b2cf8511b589edf9541c6f53f6/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/dade48defb4365b2cf8511b589edf9541c6f53f6"><tt>dade48d</tt></a>)</li>

  <li>feat: RetroAchievements answers are downloaded compressed (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/f8b7e3eff383a915bddb10df697a3a913e4f536b/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/f8b7e3eff383a915bddb10df697a3a913e4f536b"><tt>f8b7e3e</tt></a>)</li>

  <li>feat(ui): author credit in the publisher and at the end of OPTIONS (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/f301463153811f1a17a80619ef0a0dbd230ea3f2/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/f301463153811f1a17a80619ef0a0dbd230ea3f2"><tt>f301463</tt></a>)</li>

  <li>perf(ui): the clock, Wi-Fi bars and battery repaint their own corner (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/d8fb7ccad6f22f60329d769d4a0b7f5fd0092e07/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/d8fb7ccad6f22f60329d769d4a0b7f5fd0092e07"><tt>d8fb7cc</tt></a>)</li>

  <li>feat(ui): the battery in percent, with electricity while it charges (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/8199b6d83a891a67a74b06bd2836d69d1caac958/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/8199b6d83a891a67a74b06bd2836d69d1caac958"><tt>8199b6d</tt></a>)</li>

  <li>docs(plan): fix/ra-cut-downloads checked on the New 3DS and merged (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/bd1959b37fbf0752b77dcc71dfba7252d1f51af9/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/bd1959b37fbf0752b77dcc71dfba7252d1f51af9"><tt>bd1959b</tt></a>)</li>

  <li>fix: a RetroAchievements download cut half way is a failed transfer (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/f637c79fbdc4529a4d8f3be0c525e5d4605f6b3d/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/f637c79fbdc4529a4d8f3be0c525e5d4605f6b3d"><tt>f637c79</tt></a>)</li>

  <li>docs(release-notes): v1.0.13 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/a798b9b9bf8ddbc4137f1ebd310b96a36cb4a2f8/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/a798b9b9bf8ddbc4137f1ebd310b96a36cb4a2f8"><tt>a798b9b</tt></a>)</li>

  <li>feat(ui): choosing a tab in the CONTROLS window switches to that scheme (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/dcba3b8188ad87d5709c8c4a6420cc49760b79bb/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/dcba3b8188ad87d5709c8c4a6420cc49760b79bb"><tt>dcba3b8</tt></a>)</li>

  <li>docs(release-notes): v1.0.12 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/191a3a7736dab5a367bf23b1cbd5943f7db6a288/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/191a3a7736dab5a367bf23b1cbd5943f7db6a288"><tt>191a3a7</tt></a>)</li>

  <li>docs(plan): CLASSIC look and MSU-1 merged into release/v1.0.12, what is left
  to check (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/cc8dd27424bf51b48cee869683bc9040045d7558/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/cc8dd27424bf51b48cee869683bc9040045d7558"><tt>cc8dd27</tt></a>)</li>

  <li>fix(ui): CLASSIC STATUS: Samus''s wireframe whole, its lines where the game
  has them (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/40cf8c5a279828962338b60b93916ebd09da939f/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/40cf8c5a279828962338b60b93916ebd09da939f"><tt>40cf8c5</tt></a>)</li>

  <li>docs(plan): CLASSIC look and MSU-1 checked together on a 2DS (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/fd69d7294f6b876d231a952c7caeff50d0fbb4b8/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/fd69d7294f6b876d231a952c7caeff50d0fbb4b8"><tt>fd69d72</tt></a>)</li>

  <li>MSU-1 music: a pack''s songs from the SD card (P4.27) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/2d54593c8c7f683f8a91782d8215731414b03588/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/2d54593c8c7f683f8a91782d8215731414b03588"><tt>2d54593</tt></a>)</li>

  <li>feat(ui): CLASSIC look for the bottom screen (OPTIONS -&gt; THEME) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/3ca693f29d77eee897b18b09fa30d04852e2f2e4/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/3ca693f29d77eee897b18b09fa30d04852e2f2e4"><tt>3ca693f</tt></a>)</li>

  <li>docs(release-notes): v1.0.11 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/f3311c6c0f22dcf3b69ae9623859e983968c9b70/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/f3311c6c0f22dcf3b69ae9623859e983968c9b70"><tt>f3311c6</tt></a>)</li>

  <li>fix(heavy): Speed Booster jump matched to the heavier gravity (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/87e969e6884f47a91d5f9c6a39e9e169af932adf/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/87e969e6884f47a91d5f9c6a39e9e169af932adf"><tt>87e969e</tt></a>)</li>

  <li>docs(plan): v1.0.10 is the stable, release/v1.0.11 the line (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/c61f7abc1b7e3e759af930a7cde660a0f88cba67/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/c61f7abc1b7e3e759af930a7cde660a0f88cba67"><tt>c61f7ab</tt></a>)</li>

  <li>docs(release-notes): v1.0.10, only what the player sees (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/b7a15e3c08a0d0da9ea805c6a02225055eb74404/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/b7a15e3c08a0d0da9ea805c6a02225055eb74404"><tt>b7a15e3</tt></a>)</li>

  <li>docs(release-notes): v1.0.10 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/0b0e67348b04722262a7af68a4e023d11de90b94/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/0b0e67348b04722262a7af68a4e023d11de90b94"><tt>0b0e673</tt></a>)</li>

  <li>test: WIDE hashes after the lean slide (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="6522784061" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/76" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/76/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/76">#76</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/4d1b2e4c276ec2d0e3f040f605306d5fe9a5eb92/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/4d1b2e4c276ec2d0e3f040f605306d5fe9a5eb92"><tt>4d1b2e4</tt></a>)</li>

  <li>fix(wide): slide the lean sideways instead of jumping (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6522784061" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/76" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/76/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/76">#76</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/043fd32ef062dd587e60a707b20829968fc29cf8/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/043fd32ef062dd587e60a707b20829968fc29cf8"><tt>043fd32</tt></a>)</li>

  <li>chore: build the CIA from Git Bash and from devkitPro''s shell without OS (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/4945c292f8ca6dddd920758619beddc951c0a8ab/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/4945c292f8ca6dddd920758619beddc951c0a8ab"><tt>4945c29</tt></a>)</li>

  <li>chore: build the CIA on Windows with a makerom that keeps the minor version
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/df9e773709a55f12dc04993f3ea39c5984ed9f71/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/df9e773709a55f12dc04993f3ea39c5984ed9f71"><tt>df9e773</tt></a>)</li>

  <li>docs(plan): v1.0.9 is the stable, release/v1.0.10 the line (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/d61bee51e203043d689dc279927e632dfdd58265/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/d61bee51e203043d689dc279927e632dfdd58265"><tt>d61bee5</tt></a>)</li>

  <li>docs: release notes for v1.0.9, the 990D fix in PLAN (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/16a0fff577df581bef56c51ff875b5b538874bef/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/16a0fff577df581bef56c51ff875b5b538874bef"><tt>16a0fff</tt></a>)</li>

  <li>fix(3d): two black rock blocks of room 990D on PLAY (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="6410674711" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/74" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/74/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/74">#74</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/bb6640c843ff750fc437aaf3dd3ca80b847f3dc2/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/bb6640c843ff750fc437aaf3dd3ca80b847f3dc2"><tt>bb6640c</tt></a>)</li>

  <li>docs(plan): v1.0.8 is the stable, release/v1.0.9 the line (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/28711d92ea10569308f444d777c79a6022150cc2/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/28711d92ea10569308f444d777c79a6022150cc2"><tt>28711d9</tt></a>)</li>

  <li>docs: release notes for v1.0.8 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/43c45645aa4708c67b8d81e4d5957d399d7755c9/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/43c45645aa4708c67b8d81e4d5957d399d7755c9"><tt>43c4564</tt></a>)</li>

  <li>fix(wide): the game over screen centred, not at the fight''s last lean (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6398889042" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/72" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/72/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/72">#72</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/1f903d928fb454f1f7165a81dcc565f114846d9b/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/1f903d928fb454f1f7165a81dcc565f114846d9b"><tt>1f903d9</tt></a>)</li>

  <li>docs(plan): the Mother Brain fixes merged into release/v1.0.8 (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/0a8e8d54cda3f80d7c5e7669c72693283d1248be/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/0a8e8d54cda3f80d7c5e7669c72693283d1248be"><tt>0a8e8d5</tt></a>)</li>

  <li>fix(wide): the game over screen after dying to Mother Brain clipped again (<a
  class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6398889042"
  data-permission-text="Title is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/72"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/sm-3ds/issues/72/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/issues/72">#72</a>) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/444d179707413b82703744c82c381fada058774d/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/444d179707413b82703744c82c381fada058774d"><tt>444d179</tt></a>)</li>

  <li>fix(wide): a boss''s BG2 body after loading a state in the fight (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6398889042" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/72" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/72/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/72">#72</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/bf4c9a2abb368b0433c33fe365c4d723c63ff7c9/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/bf4c9a2abb368b0433c33fe365c4d723c63ff7c9"><tt>bf4c9a2</tt></a>)</li>

  <li>test: wide-pipebug-leaving''s WRAM with the warp''s room-music fallback (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/c57cbea937769048f41df59390a83f357fdc3397/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/c57cbea937769048f41df59390a83f357fdc3397"><tt>c57cbea</tt></a>)</li>

  <li>fix(wide): Mother Brain''s rainbow beam opens out into the margins as a cone
  (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6398889042"
  data-permission-text="Title is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/72"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/sm-3ds/issues/72/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/issues/72">#72</a>) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/53998b4af070fbeb4e226105208326a734381044/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/53998b4af070fbeb4e226105208326a734381044"><tt>53998b4</tt></a>)</li>

  <li>test: audio-rooms'' hash with the warp''s room-music fallback (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/2c6a7d57eb3e488e507e6d48a441ea488e9ef496/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/2c6a7d57eb3e488e507e6d48a441ea488e9ef496"><tt>2c6a7d5</tt></a>)</li>

  <li>fix(warp): the room-music fallback outside the SM_WARP_DEBUG block (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/4dd9a869d3000a3ba1fdcd29ce4cb14981b3b7ce/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/4dd9a869d3000a3ba1fdcd29ce4cb14981b3b7ce"><tt>4dd9a86</tt></a>)</li>

  <li>fix(warp): a room with no music bank takes the door''s room''s (Mother Brain)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/05a61a7b066809f2657945c2aad7e5413b2d2f65/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/05a61a7b066809f2657945c2aad7e5413b2d2f65"><tt>05a61a7</tt></a>)</li>

  <li>docs(plan): v1.0.7 is the stable, release/v1.0.8 the line (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/1ee70d644fff5c2a4258ed184aa67879d0bdddab/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/1ee70d644fff5c2a4258ed184aa67879d0bdddab"><tt>1ee70d6</tt></a>)</li>

  <li>docs: v1.0.7''s notes list only what is new since v1.0.6 (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/c873746b69a5473177272825338a2881a61316eb/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/c873746b69a5473177272825338a2881a61316eb"><tt>c873746</tt></a>)</li>

  <li>docs: release notes for v1.0.7, the merged branches in PLAN (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/a7fa3db2d12760e66cbb905e50185ca704061b22/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/a7fa3db2d12760e66cbb905e50185ca704061b22"><tt>a7fa3db</tt></a>)</li>

  <li>feat(redux): the REDUX window, every change in four tabs (P4.26) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/6b68a778c0f88caa56ba0196312646a63d46a784/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/6b68a778c0f88caa56ba0196312646a63d46a784"><tt>6b68a77</tt></a>)</li>

  <li>feat(redux): power bombs, Screw Attack and the X-ray, third batch of REDUX (P4.26)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/ec9986c6f6cf5a29714fad6fd22403a1708e93e2/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/ec9986c6f6cf5a29714fad6fd22403a1708e93e2"><tt>ec9986c</tt></a>)</li>

  <li>wip3 (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/db57b347cd5ad99667850e8c1df518edaccfaa2d/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/db57b347cd5ad99667850e8c1df518edaccfaa2d"><tt>db57b34</tt></a>)</li>

  <li>wip2 (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/6311cccb40fe409bd982c591904b71d701b6aa81/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/6311cccb40fe409bd982c591904b71d701b6aa81"><tt>6311ccc</tt></a>)</li>

  <li>wip (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/e01aa15e5d42ad698d533d92b1d1de643905d974/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/e01aa15e5d42ad698d533d92b1d1de643905d974"><tt>e01aa15</tt></a>)</li>

  <li>feat(redux): Redux''s moves, second batch of REDUX (P4.26) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/68ec298c1f36c0375e7a4cab7e9b6d8a02525e52/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/68ec298c1f36c0375e7a4cab7e9b6d8a02525e52"><tt>68ec298</tt></a>)</li>

  <li>fix(wide,3d): the X-ray scope''s rows above the HUD and its cone in 3D (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6366609702" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/69" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/69/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/69">#69</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/bd5362392565d8b26066babfa6a35003bd1c45cf/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/bd5362392565d8b26066babfa6a35003bd1c45cf"><tt>bd53623</tt></a>)</li>

  <li>fix(wide): the room under the HUD as the rest of it, the X-ray cone through
  it (<a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6366609702"
  data-permission-text="Title is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/69"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/sm-3ds/issues/69/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/issues/69">#69</a>) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/9b349f77cc847b4cbf0c9a95054ed2e7116add06/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/9b349f77cc847b4cbf0c9a95054ed2e7116add06"><tt>9b349f7</tt></a>)</li>

  <li>fix(wide): BG2 after the X-ray scope from the game''s own copy (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6366609702" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/69" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/69/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/69">#69</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/ce407bcaefdecb66c6e7f1d5f34eb44ca4b4ec81/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/ce407bcaefdecb66c6e7f1d5f34eb44ca4b4ec81"><tt>ce407bc</tt></a>)</li>

  <li>feat: OPTIONS -&gt; PLAY -&gt; REDUX, Super Metroid Redux''s changes to the
  game, first batch (P4.26) (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/8a3f68e0abd9c07064b93f0016d57e12460c311e/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/8a3f68e0abd9c07064b93f0016d57e12460c311e"><tt>8a3f68e</tt></a>)</li>

  <li>feat(play): OPTIONS -&gt; PLAY -&gt; AUTO SPACE JUMP (<a class="issue-link js-issue-link"
  data-error-text="Failed to load title" data-id="6398923431" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/73" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/73/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/73">#73</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/9d0845ab2922252b35e1a1ac15104df4da97685c/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/9d0845ab2922252b35e1a1ac15104df4da97685c"><tt>9d0845a</tt></a>)</li>

  <li>test(air-spin): HEAVY PHYSICS'' Hi-Jump jump and wall jump at 8.4000 (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6266788937" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/65" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/65/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/65">#65</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/71f13728059ddf9b3ca39fadd324e9e6166baee5/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/71f13728059ddf9b3ca39fadd324e9e6166baee5"><tt>71f1372</tt></a>)</li>

  <li>feat(heavy): Hi-Jump as high as the original''s, Redux''s liquids (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6266788937" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/65" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/65/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/65">#65</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/e895db05d45250c75b4a90c8ce0da4400e0f0cc1/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/e895db05d45250c75b4a90c8ce0da4400e0f0cc1"><tt>e895db0</tt></a>)</li>

  <li>fix(equip): Screw Attack reachable going down the suits column (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="6398879515" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/sm-3ds/issues/71" data-hovercard-type="issue"
  data-hovercard-url="/tinaut1986/sm-3ds/issues/71/hovercard" href="https://github.com/tinaut1986/sm-3ds/issues/71">#71</a>)
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/7540093df9a52c8f583db7f1c732ea59c5cef8d8/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/7540093df9a52c8f583db7f1c732ea59c5cef8d8"><tt>7540093</tt></a>)</li>

  <li>ci: install jq before the Discord announcement (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/880786d57a0eafeb6b1b92250509a6bb5177a2a5/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/880786d57a0eafeb6b1b92250509a6bb5177a2a5"><tt>880786d</tt></a>)</li>

  <li>docs(plan): release line after the beta v1.0.6 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/sm-3ds/commit/78698f52f900930654a03d2660aac37c50b1e101/hovercard"
  href="https://github.com/tinaut1986/sm-3ds/commit/78698f52f900930654a03d2660aac37c50b1e101"><tt>78698f5</tt></a>)</li>

  </ul>

  <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/tinaut1986/sm-3ds/compare/v1.0.6...v1.0.14"><tt>v1.0.6...v1.0.14</tt></a></p>'
updated: '2026-12-29T08:46:13Z'
version: v1.0.14
version_title: Release v1.0.14
---
