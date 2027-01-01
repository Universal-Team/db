---
author: Kris The Dog
avatar: https://avatars.githubusercontent.com/u/124262493?v=4
categories:
- tool
color: '#bebb9d'
color_bg: '#807d69'
created: '2026-12-26T03:46:46Z'
description: Fork of 3ds linux kernel with wifi support
download_filter: ^3ds-linux-wifi.zip$
download_page: https://github.com/KrisTheDog/3ds-linux-wifi/releases
downloads:
  3ds-linux-wifi.zip:
    size: 18905722
    size_str: 18 MiB
    url: https://github.com/KrisTheDog/3ds-linux-wifi/releases/download/v1.0.0/3ds-linux-wifi.zip
github: KrisTheDog/3ds-linux-wifi
icon: https://db.universal-team.net/assets/images/icons/linux-with-wifi.png
image: https://db.universal-team.net/assets/images/icons/linux-with-wifi.png
image_length: 4707
layout: app
license: gpl-2.0
license_name: GNU General Public License v2.0
llm_generation: 'yes'
preinstall_message: before first boot launch godmode, press home button, go to lua
  scripts and select WifiFirmwareForLinux
recent_releases: 1
release_is_git: false
source: https://github.com/KrisTheDog/3ds-linux-wifi
stars: 1
systems:
- 3DS
title: Linux with wifi
update_notes: '<h1 dir="auto">3DS Linux with Wi-Fi 1.0.0</h1>

  <p dir="auto">First release: a small Linux for the New 3DS that boots from files
  on the SD card,<br>

  with working Wi-Fi.</p>

  <p dir="auto"><strong>Install:</strong> extract the zip to the root of your SD card,
  run<br>

  <code class="notranslate">gm9/luascripts/WifiFirmwareForLinux.lua</code> once in
  GodMode9 (copies the Wi-Fi<br>

  firmware from your console), then boot <code class="notranslate">luma/payloads/firm_linux_loader.firm</code>.<br>

  Full instructions: <a href="https://github.com/KrisTheDog/3ds-linux-wifi#readme">README</a>.</p>

  <h3 dir="auto">Features</h3>

  <ul dir="auto">

  <li>Wi-Fi (Atheros AR6014G, 2.4 GHz, open/WPA/WPA2-Personal): <code class="notranslate">wifi-connect</code>,
  <code class="notranslate">wifi-scan</code>, <code class="notranslate">wifi-status</code>,
  <code class="notranslate">wifi-debug</code></li>

  <li>Touch keyboard on the bottom screen (Shift/Ctrl/Alt latching, F-keys, key repeat)</li>

  <li>Programs: mc, nano, lynx, git, curl, ssh/scp + optional SSH server, hyfetch,
  BusyBox</li>

  <li>Settings in <code class="notranslate">linux/config.txt</code> (SD read-write,
  SSH, time zone, ...)</li>

  <li>GodMode9 script that dumps and converts the Wi-Fi firmware on the console</li>

  </ul>

  <h3 dir="auto">Known limitations</h3>

  <ul dir="auto">

  <li>Tested on New 3DS only; Old 3DS untested.</li>

  <li>Single CPU core by default (all-core device trees in <code class="notranslate">linux/smp/</code>
  are experimental).</li>

  <li>SD card writing is experimental and off by default (<code class="notranslate">SD_RW=1</code>).</li>

  <li>No sound, GPU acceleration or sleep mode.</li>

  </ul>

  <p dir="auto">The Wi-Fi firmware is not included. Dump it yourself with the gm9
  script</p>

  <p dir="auto"><strong>Assets:</strong> <code class="notranslate">3ds-linux-wifi.zip</code>
  (SD card contents), <code class="notranslate">SHA256SUMS</code>.</p>'
updated: '2026-12-26T03:48:10Z'
version: v1.0.0
version_title: 3DS Linux with Wi-Fi 1.0.0
---
Only has been tested on new 3ds old 3ds build might release later. Fork of the linux for 3ds that includes wifi support and setup gm9 script to extract and convert your wifi firmware to be usable in linux (no pc needed) also includes some statically linked binaries like hyfetch mc git curl lynx and also starts ssh server on boot (if SSH=1 in config.txt)

### Installation instructions

<div class="alert alert-info">These installation instructions have been automatically generated based on Universal-Updater's installation scripts</div>
<details class="alert alert-secondary"><summary>InstallLinux</summary>
<ol>
<li>Download <code>3ds-linux-wifi.zip</code></li>
<li>Extract everything from the zip to the root of your SD card</li>
</ol>
</details>

