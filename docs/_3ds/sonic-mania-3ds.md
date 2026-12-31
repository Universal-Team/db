---
author: tinaut1986
avatar: https://avatars.githubusercontent.com/u/2151921?v=4
categories:
- game-port
color: '#989e7f'
color_bg: '#7b8066'
created: '2026-10-22T08:52:15Z'
description: Sonic Mania port drawn by the 3DS GPU, aimed at running well on Old 3DS
  and 2DS as well as New 3DS
download_filter: ^sonic-mania-3ds-v[0-9.]+\.cia$
download_page: https://github.com/tinaut1986/RSDKv5-Decompilation/releases
downloads:
  sonic-mania-3ds-v0.5.19.cia:
    size: 3442624
    size_str: 3 MiB
    url: https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.19/sonic-mania-3ds-v0.5.19.cia
github: tinaut1986/RSDKv5-Decompilation
icon: https://raw.githubusercontent.com/tinaut1986/RSDKv5-Decompilation/main/3ds/48x48.png
image: https://raw.githubusercontent.com/tinaut1986/RSDKv5-Decompilation/main/3ds/banner.png
image_length: 61351
layout: app
license: other
license_name: Other
llm_generation: 'yes'
preinstall_message: Requires Data.rsdk from your own copy of Sonic Mania in sdmc:/3ds/Sonic
  Mania 3DS/.
qr:
  sonic-mania-3ds-v0.5.19.cia: https://db.universal-team.net/assets/images/qr/sonic-mania-3ds-v0-5-19-cia.png
source: https://github.com/tinaut1986/RSDKv5-Decompilation
stars: 59
systems:
- 3DS
title: Sonic Mania 3DS
unique_ids:
- '0x5A230'
update_notes: '<p dir="auto"><strong>Platforms:</strong> 3DS + PS Vita</p>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.19/QR-v0.5.19.png"><img
  src="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.19/QR-v0.5.19.png"
  alt="QR code for the v0.5.19 CIA" style="max-width: 100%;"></a></p>


  <h2 dir="auto">What''s new</h2>

  <ul dir="auto">

  <li>Both: two-player online in the new ONLINE tab, races or co-op, by xxlplay37:
  same Wi-Fi, the internet with a room code, or local wireless between 3DS consoles.
  A 3DS and a Vita can play together. Both players need this version and the same
  Data.rsdk. It''s new and has only had short tests, above all over the internet:
  please tell us how it goes.</li>

  <li>3DS: smoother on the first 3DS and 2DS. Mixing the sound no longer stops the
  game for up to 10 ms, Green Hill''s background costs much less to draw, and the
  menus repeat fewer frames.</li>

  <li>3DS: fixed one cause of stutter while the FPS counter still says 60: after some
  loads the game ran slightly out of step with the screen.</li>

  <li>3DS: the menus have depth with the 3D slider up.</li>

  <li>Both: with EXTRAS &gt; IMMORTAL on, the invincibility music ends when it should,
  and jumping to another stage stops the last one''s music.</li>

  <li>Both: jumping to another stage during a video no longer leaves the picture frozen.</li>

  </ul>


  <h2 dir="auto">Downloads</h2>

  <ul dir="auto">

  <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.19/sonic-mania-3ds-v0.5.19.cia">sonic-mania-3ds-v0.5.19.cia</a>:
  Nintendo 3DS, install with FBI</li>

  <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.19/sonic-mania-3ds-video-converter-v0.5.19.zip">sonic-mania-3ds-video-converter-v0.5.19.zip</a>:<br>

  the PC tool that converts the game''s videos so they play smoothly on an Old 3DS.
  Unzip it and<br>

  double-click <code class="notranslate">convert-videos.bat</code> (Windows) or run
  <code class="notranslate">convert-videos.sh</code> (Linux, macOS); see the README.</li>

  <li><a href="https://github.com/tinaut1986/RSDKv5-Decompilation/releases/download/v0.5.19/sonic-mania-vita-v0.5.19.vpk">sonic-mania-vita-v0.5.19.vpk</a>:
  PS Vita, install with VitaShell</li>

  </ul>

  <p dir="auto">Based on <a href="https://github.com/SaturnSH2x2/RSDKv5-Decompilation">SaturnSH2x2''s
  3DS port</a> of the<br>

  <a href="https://github.com/RSDKModding/RSDKv5-Decompilation">RSDKv5 decompilation</a>.<br>

  The game data is not included: put <code class="notranslate">Data.rsdk</code> from
  your own copy of Sonic Mania in<br>

  <code class="notranslate">sdmc:/3ds/Sonic Mania 3DS/</code> (3DS) or <code class="notranslate">ux0:data/SonicMania/</code>
  (Vita), see the README.</p>

  <h2 dir="auto">Changelog</h2>

  <ul dir="auto">

  <li>3DS: the ONLINE tab follows the link by itself (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/6cf8313dcbccfdffa3a4165f7f1ea07da8fdfac6/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/6cf8313dcbccfdffa3a4165f7f1ea07da8fdfac6"><tt>6cf8313</tt></a>)</li>

  <li>Release notes for v0.5.19, and what has been tried of the netplay (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/3be689e0d2d65b429662d4ae8288e9d6316daa4b/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/3be689e0d2d65b429662d4ae8288e9d6316daa4b"><tt>3be689e</tt></a>)</li>

  <li>IMMORTAL: the invincibility music ends; a jump to a scene stops the sound (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/1379069afe3aa7346659c54f95b9d93a709ee79c/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/1379069afe3aa7346659c54f95b9d93a709ee79c"><tt>1379069</tt></a>)</li>

  <li>3DS: the sound mixer no longer stops the game for 10 ms (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7229994699" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/RSDKv5-Decompilation/issues/44/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44">#44</a>) (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/890a03756d0f35a29200e190ef02afaba41d5323/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/890a03756d0f35a29200e190ef02afaba41d5323"><tt>890a037</tt></a>)</li>

  <li>3DS: parallax backgrounds drawn by way of the wave texture (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7229994699" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/RSDKv5-Decompilation/issues/44/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44">#44</a>) (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/025a204d52dac34dca732cfd0c335c4d1de4e0e6/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/025a204d52dac34dca732cfd0c335c4d1de4e0e6"><tt>025a204</tt></a>)</li>

  <li>3DS: less CPU work for the second eye, and for the FPS counter (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/83727816f1afb26628cf75503e57aa8cd0aecc9c/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/83727816f1afb26628cf75503e57aa8cd0aecc9c"><tt>8372781</tt></a>)</li>

  <li>3DS: the menus have depth (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/81694b0c6e69e8d97857e9b508731a22b26dd247/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/81694b0c6e69e8d97857e9b508731a22b26dd247"><tt>81694b0</tt></a>)</li>

  <li>3DS: masked inks judge only the sprites that hold the mask colour (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/fff0579875adf582b8d013636d2b0bd085a7e6e0/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/fff0579875adf582b8d013636d2b0bd085a7e6e0"><tt>fff0579</tt></a>)</li>

  <li>3DS: one eye drawn for both when a picture has no depth (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7229994699" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/RSDKv5-Decompilation/issues/44/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44">#44</a>) (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/97e5b9d127c7b7542f2a84fa37d6a12b7a706e57/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/97e5b9d127c7b7542f2a84fa37d6a12b7a706e57"><tt>97e5b9d</tt></a>)</li>

  <li>Vita: SHOW FPS gives the logic and render times too, as the 3DS (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/ef4e7c3154201972faceec3fddf455834a5a9fc5/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/ef4e7c3154201972faceec3fddf455834a5a9fc5"><tt>ef4e7c3</tt></a>)</li>

  <li>ONLINE tab: the room code''s keypad on the Vita as the 3DS''s, titles readable
  on yellow (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/953345bf770fd9baa65f5eb0cad0291a7faf5b64/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/953345bf770fd9baa65f5eb0cad0291a7faf5b64"><tt>953345b</tt></a>)</li>

  <li>Vita: INTERNET in the ONLINE tab (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/c5e017321e3e3df461271f23e9136f9e8ed9b892/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/c5e017321e3e3df461271f23e9136f9e8ed9b892"><tt>c5e0173</tt></a>)</li>

  <li>A jump to a scene ends the video or image on the screen (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/f63518beb301a3d141514c52a1743d1472ad9349/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/f63518beb301a3d141514c52a1743d1472ad9349"><tt>f63518b</tt></a>)</li>

  <li>Netplay tests: no empty core dump in the repository (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/25b8dc16a3ae03f8899ae8dc184c42df615e5edc/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/25b8dc16a3ae03f8899ae8dc184c42df615e5edc"><tt>25b8dc1</tt></a>)</li>

  <li>Netplay tests: orders for the Special and bonus stages, never in a stable build
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/cf1c4fa8c94ce7324eb961b9c7633f5b364b532b/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/cf1c4fa8c94ce7324eb961b9c7633f5b364b532b"><tt>cf1c4fa</tt></a>)</li>

  <li>Netplay tests: an order that ends the act on both consoles (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/c8e2eae583a4b74bd684f2fb7cdddab4a6203b3c/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/c8e2eae583a4b74bd684f2fb7cdddab4a6203b3c"><tt>c8e2eae</tt></a>)</li>

  <li>Netplay: nothing worked out for the other player''s screen that is only drawn
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/c4df44a75ff28944754bc6c83068037c85a6edf8/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/c4df44a75ff28944754bc6c83068037c85a6edf8"><tt>c4df44a</tt></a>)</li>

  <li>3DS: a palette cycle checks a tile''s colours by a bit mask (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/21aa7880c47831c863f2a23ce57e5550b4b9da02/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/21aa7880c47831c863f2a23ce57e5550b4b9da02"><tt>21aa788</tt></a>)</li>

  <li>3DS: tiles converted two texels at a time (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/6ea8d8082169172e59e74738c704eefd49e59c8a/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/6ea8d8082169172e59e74738c704eefd49e59c8a"><tt>6ea8d80</tt></a>)</li>

  <li>Press Garden: the paper rollers'' lines worked out once (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/95cdf1e6daa0cb79aa1bb2a7de4f217f5d682370/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/95cdf1e6daa0cb79aa1bb2a7de4f217f5d682370"><tt>95cdf1e</tt></a>)</li>

  <li>Netplay: the PS Vita joins, and steady pictures on the 3DS (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/be405f23a0d1b47720a52cd7fbedd91a815f073d/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/be405f23a0d1b47720a52cd7fbedd91a815f073d"><tt>be405f2</tt></a>)</li>

  <li>3DS: two-player netplay over local wireless, Wi-Fi and the internet (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/a832bc0a9c2db03b35b02d55e59795f7106541c3/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/a832bc0a9c2db03b35b02d55e59795f7106541c3"><tt>a832bc0</tt></a>)</li>

  <li>Release notes for 3ds-v0.5.18 (beta) (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/face0a56321c39b089e39303911f5400a1a111aa/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/face0a56321c39b089e39303911f5400a1a111aa"><tt>face0a5</tt></a>)</li>

  <li>Betas: no perf CSV unless asked for (SITE SET csv 1) (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/3ebd7ad7dd335fb3c983921b3123bb3a899113ef/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/3ebd7ad7dd335fb3c983921b3123bb3a899113ef"><tt>3ebd7ad</tt></a>)</li>

  <li>3DS: fewer repeated pictures when moving through the menus (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7229994699" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/RSDKv5-Decompilation/issues/44/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44">#44</a>) (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/df9e0d1b8b8a37d1122be1a9d3d497dea38e4685/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/df9e0d1b8b8a37d1122be1a9d3d497dea38e4685"><tt>df9e0d1</tt></a>)</li>

  <li>3DS: keep the frames in step with the screen''s refresh (<a class="issue-link
  js-issue-link" data-error-text="Failed to load title" data-id="7229994699" data-permission-text="Title
  is private" data-url="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44"
  data-hovercard-type="issue" data-hovercard-url="/tinaut1986/RSDKv5-Decompilation/issues/44/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/issues/44">#44</a>) (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/8bf35bb42628618f2d69b1a95bd2fbf451ce84e6/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/8bf35bb42628618f2d69b1a95bd2fbf451ce84e6"><tt>8bf35bb</tt></a>)</li>

  <li>Dev tools: SITE EVAR, and GOTO''s n-th entity (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/4514ebb6df837ce4f9c1ad2a8d3efdf870f4869f/hovercard"
  href="https://github.com/tinaut1986/RSDKv5-Decompilation/commit/4514ebb6df837ce4f9c1ad2a8d3efdf870f4869f"><tt>4514ebb</tt></a>)</li>

  </ul>'
updated: '2026-12-28T17:48:31Z'
version: v0.5.19
version_title: Sonic Mania 3DS + PS Vita v0.5.19
---
