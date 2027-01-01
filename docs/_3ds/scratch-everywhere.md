---
author: NateXS
avatar: https://avatars.githubusercontent.com/u/230057427?v=4
categories:
- emulator
- utility
color: '#a47494'
color_bg: '#805a73'
created: '2025-05-01T16:11:42Z'
description: Play Scratch games on your 3DS!
download_filter: (\.3dsx|\.cia|\.nds)
download_page: https://github.com/ScratchEverywhere/ScratchEverywhere/releases
downloads:
  scratch-3ds.3dsx:
    size: 11996380
    size_str: 11 MiB
    url: https://github.com/ScratchEverywhere/ScratchEverywhere/releases/download/2.0-alpha.1/scratch-3ds.3dsx
  scratch-3ds.cia:
    size: 9581504
    size_str: 9 MiB
    url: https://github.com/ScratchEverywhere/ScratchEverywhere/releases/download/2.0-alpha.1/scratch-3ds.cia
  scratch-ds.nds:
    size: 7574016
    size_str: 7 MiB
    url: https://github.com/ScratchEverywhere/ScratchEverywhere/releases/download/2.0-alpha.1/scratch-ds.nds
github: ScratchEverywhere/ScratchEverywhere
icon: https://github.com/ScratchEverywhere/ScratchEverywhere/raw/refs/heads/main/gfx/icon.png
image: https://github.com/ScratchEverywhere/ScratchEverywhere/raw/refs/heads/main/gfx/3ds/banner.png
image_length: 40269
layout: app
license: lgpl-3.0
license_name: GNU Lesser General Public License v3.0
llm_generation: unknown
qr:
  scratch-3ds.cia: https://db.universal-team.net/assets/images/qr/scratch-3ds-cia.png
  scratch-ds.nds: https://db.universal-team.net/assets/images/qr/scratch-ds-nds.png
recent_releases: 1
release_is_git: false
source: https://github.com/ScratchEverywhere/ScratchEverywhere
stars: 556
systems:
- 3DS
title: Scratch Everywhere!
unique_ids:
- '0x2143'
update_notes: '<h2 dir="auto">UI</h2>

  <p dir="auto">We''ve completely redone the UI from the ground up! (only took us
  a year...)</p>

  <p dir="auto">Some new things include:</p>

  <ul dir="auto">

  <li>Recently Played projects on the main menu</li>

  <li>Built-in news and update detection</li>

  <li>Projects now have thumbnails</li>

  <li>You can now organize, search, and filter projects</li>

  <li>Improved keyboard controls</li>

  <li>Improved text input semantics</li>

  <li>Global project settings</li>

  <li>Unpacking progress</li>

  <li>Downloading projects from within the app</li>

  <li>Sidebar pause menu (so you can see the project behind)</li>

  <li>Seasonal splashes and music</li>

  <li>Touch controls</li>

  <li>Just generally better looking UI</li>

  </ul>

  <h2 dir="auto">New Ports</h2>

  <ul dir="auto">

  <li>Flatland (Minecraft Server), by <a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/gradylink/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/gradylink">@gradylink</a>
  (expect more info within a month or<br>

  two)</li>

  <li>Playdate, by <a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/gradylink/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/gradylink">@gradylink</a></li>

  <li>Ubuntu Touch, by <a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/Dogo6647/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/Dogo6647">@Dogo6647</a></li>

  <li>Xbox 360, by <a class="user-mention notranslate" data-hovercard-type="user"
  data-hovercard-url="/users/MikeDev101/hovercard" data-octo-click="hovercard-link-click"
  data-octo-dimensions="link_type:self" href="https://github.com/MikeDev101">@MikeDev101</a></li>

  </ul>

  <h2 dir="auto">Runtime</h2>

  <ul dir="auto">

  <li>Cache more info in the bytecode cache, allowing for faster project loading<br>

  times</li>

  <li>Too many parity issues to list here, countless projects that previously would<br>

  not work correctly should work now</li>

  <li>Added the missing blocks from the Scratch Addons Debugger addon</li>

  </ul>

  <h3 dir="auto">JIT</h3>

  <p dir="auto">This release comes with yet another new runtime that''s even faster
  thanks to<br>

  compiling directly to native code; it runs at about 1.1x the speed of TurboWarp<br>

  at the moment; expect even more speed optimizations in the future. JIT currently<br>

  supports:</p>

  <ul dir="auto">

  <li>GameCube (off by default)</li>

  <li>Wii</li>

  <li>Wii U</li>

  <li>3DS</li>

  <li>Switch</li>

  <li>PSP (off by default, may crash)</li>

  <li>Vita</li>

  <li>PS4</li>

  <li>webOS</li>

  <li>Ubuntu Touch</li>

  <li>Original Xbox</li>

  <li>Xbox 360</li>

  <li>Playdate (off by default)</li>

  <li>PC</li>

  <li>Libretro</li>

  <li>WASM</li>

  </ul>

  <h3 dir="auto">Extensions</h3>

  <p dir="auto">After countless requests, we''ve finally added support for JS (TurboWarp)<br>

  extensions! Sadly they have 2 major limitations: they can''t use the DOM, and<br>

  they can''t use (much of) <code class="notranslate">scratch-render</code>. This
  means extensions like Pen+ or<br>

  Simple3D do not and may not work in the future. There are some future plans to<br>

  implement some patched extensions, but don''t expect that until around Release<br>

  2.1.</p>

  <h2 dir="auto">Networking</h2>

  <p dir="auto">Rewrote an entirely new networking system from the ground up, thanks
  to this,<br>

  these platforms have gained download (for downloading projects, and the<br>

  translate and TTS extensions) and cloud variable support:</p>

  <ul dir="auto">

  <li>Wii</li>

  <li>Switch</li>

  <li>PSP</li>

  <li>Vita</li>

  <li>PS4</li>

  <li>webOS</li>

  <li>Ubuntu Touch</li>

  <li>Original Xbox</li>

  <li>Xbox 360</li>

  </ul>

  <h2 dir="auto">Replays and Savestates</h2>

  <p dir="auto">We''ve added all new replay and savestate systems for saving and recording<br>

  progress in projects!</p>

  <h2 dir="auto">Memory Tracking</h2>

  <p dir="auto">Added a system for tracking the amount of memory used by SE!; this
  is used to<br>

  automatically free up memory when possible and warn you when you''re running out.</p>

  <h2 dir="auto">Rendering</h2>

  <p dir="auto">Greatly improved performance with nearly all of our renderers and
  fixed several<br>

  blending issues on renderers supporting shaders (OpenGL Core, Metal, D3D9, and<br>

  GX2).</p>

  <ul dir="auto">

  <li>Added support for <code class="notranslate">mix-blend-mode</code> in SVGs</li>

  <li>Added image compression support: significantly reduces RAM usage at the cost<br>

  of color accuracy, you can control the intensity of this with the "Image<br>

  Quality" setting</li>

  <li>Added an option for toggling SVG resizing ("Accurate SVGs")</li>

  </ul>

  <h2 dir="auto">3DS</h2>

  <ul dir="auto">

  <li>Fixed RomFS not being loaded properly in CIA builds</li>

  <li>Fixed "touching sprite" not working correctly when Accurate Collision is<br>

  enabled</li>

  <li>Added a 3D banner</li>

  <li>Fixed a major collision-related memory leak that could cause crashes in some<br>

  cases</li>

  <li>Increased the amount of RAM allocated to SE!</li>

  <li>Use VRAM for images when available; this should slightly improve rendering<br>

  speed and save ~6MB of memory</li>

  </ul>

  <h2 dir="auto">WASM</h2>

  <ul dir="auto">

  <li>Fixed uploaded projects not running</li>

  <li>Improved performance and memory a ton</li>

  </ul>

  <h2 dir="auto">PC</h2>

  <ul dir="auto">

  <li>Add Discord Rich Presence integration</li>

  <li>Added proper macOS <code class="notranslate">.App</code> packaging and a <code
  class="notranslate">.dmg</code> installer (still not<br>

  dev-signed; though, you need to approve the app from System Settings)</li>

  <li>Added a native Metal renderer for macOS, just generally better compatibility<br>

  and performance</li>

  <li>The window title now matches the project, and the titlebar is now purple on<br>

  Windows</li>

  </ul>

  <h2 dir="auto">Miscellaneous</h2>

  <ul dir="auto">

  <li>Added support for TurboWarp''s interpolation setting</li>

  <li>Added support for TurboWarp embedded custom fonts in SVGs</li>

  <li>Added in-memory audio caching for faster sound loading</li>

  <li>Translations can now fallback to other languages (e.g., <code class="notranslate">es_es</code>
  -&gt; <code class="notranslate">es_419</code>)<br>

  if a string is missing</li>

  <li>Improved the speed of unpacking projects (and made unpacking projects the<br>

  default)</li>

  <li>Switched to KonTalk for local TTS due to legal issues with DectalkMini<br>

  (KonTalk is generally better anyway)</li>

  <li>Switched to yyjson for JSON parsing, allowing for faster project loading times</li>

  <li>Fixed project settings sometimes not being loaded correctly for unpacked<br>

  projects</li>

  <li>Added support for loading default mappings from the Scratch Addons Gamepad<br>

  addon</li>

  <li>Added a built-in overlay system for debugging; this replaces the old<br>

  <code class="notranslate">Show FPS</code> setting</li>

  <li>Added input sampling, which reduces the amount of missed inputs</li>

  </ul>

  <p dir="auto">As always a thanks to the people who helped with the development of
  this<br>

  release: <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/NateXS/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/NateXS">@NateXS</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/gradylink/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/gradylink">@gradylink</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/MikeDev101/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/MikeDev101">@MikeDev101</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Dogo6647/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Dogo6647">@Dogo6647</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/NishiOwO/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/NishiOwO">@NishiOwO</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Br0tcraft/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Br0tcraft">@Br0tcraft</a>,<br>

  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/PwLDev/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/PwLDev">@PwLDev</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/matu6968/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/matu6968">@matu6968</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/samuelvenable/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/samuelvenable">@samuelvenable</a>,
  and <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Starlii10/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Starlii10">@Starlii10</a></p>

  <p dir="auto">Translations in this release were brought to you by: <a class="user-mention
  notranslate" data-hovercard-type="user" data-hovercard-url="/users/Br0tcraft/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Br0tcraft">@Br0tcraft</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/Dogo6647/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/Dogo6647">@Dogo6647</a>,<br>

  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/PwLDev/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/PwLDev">@PwLDev</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/NishiOwO/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/NishiOwO">@NishiOwO</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/matu6968/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/matu6968">@matu6968</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/helloITI/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/helloITI">@helloITI</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/luarpri/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/luarpri">@luarpri</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/DevelopCMD/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/DevelopCMD">@DevelopCMD</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/doggywatty/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/doggywatty">@doggywatty</a>,<br>

  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/francthe3dsnerd/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/francthe3dsnerd">@francthe3dsnerd</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/MicroChelik123/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/MicroChelik123">@MicroChelik123</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/vernacular7/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/vernacular7">@vernacular7</a>,
  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/fridayfunkgaming291-cloud/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/fridayfunkgaming291-cloud">@fridayfunkgaming291-cloud</a>,<br>

  <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/gumyberlol/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/gumyberlol">@gumyberlol</a>,
  and <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/jude-2009/hovercard"
  data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/jude-2009">@jude-2009</a></p>'
updated: '2026-12-27T19:44:43Z'
version: 2.0-alpha.1
version_title: Release 2.0 Alpha 1
---
A custom Scratch runtime that allows you to run Scratch 3 projects on your 3DS!