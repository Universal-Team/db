---
author: Just-a-Spider
avatar: https://avatars.githubusercontent.com/u/120763283?v=4
categories:
- utility
color: '#3b3b3a'
color_bg: '#3b3b3a'
created: '2025-02-10T01:38:42Z'
description: Turn your Nintendo 3DS into a secondary PC hardware monitor, macro pad,
  and virtual gamepad controller.
download_page: https://github.com/Just-a-Spider/SysMon/releases
downloads:
  SHA256SUMS.txt:
    size: 559
    size_str: 559 Bytes
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/SHA256SUMS.txt
  sysmon-3ds.3dsx:
    size: 4517568
    size_str: 4 MiB
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/sysmon-3ds.3dsx
  sysmon-3ds.cia:
    size: 4580288
    size_str: 4 MiB
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/sysmon-3ds.cia
  sysmon-server-0.3.6-1_amd64.deb:
    size: 4339288
    size_str: 4 MiB
    url: https://github.com/Just-a-Spider/SysMon/releases/download/v0.3.6/sysmon-server-0.3.6-1_amd64.deb
github: Just-a-Spider/SysMon
icon: https://raw.githubusercontent.com/Just-a-Spider/SysMon/refs/heads/main/sysmon-3ds/icon.png
image: https://raw.githubusercontent.com/Just-a-Spider/SysMon/refs/heads/main/sysmon-3ds/banner.png
image_length: 14209
layout: app
license: mit
license_name: MIT License
llm_generation: 'yes'
qr:
  sysmon-3ds.cia: https://db.universal-team.net/assets/images/qr/sysmon-3ds-cia.png
screenshots:
- description: Sysmon
  url: https://db.universal-team.net/assets/images/screenshots/sysmon/sysmon.png
source: https://github.com/Just-a-Spider/SysMon
stars: 6
systems:
- 3DS
title: SysMon
unique_ids:
- '0x1337'
update_notes: '<h2 dir="auto">What''s New in v0.3.6</h2>

  <h3 dir="auto">Linux Compatibility &amp; Stability</h3>

  <ul dir="auto">

  <li><strong>Better Linux distro support:</strong> Fixed missing system tray dependencies
  in <code class="notranslate">.deb</code>, <code class="notranslate">.rpm</code>,
  and Arch packages, and verified installation across Debian 13 (Trixie), Ubuntu 24.04,
  Fedora, and Arch Linux.</li>

  <li><strong>No more crashes without a system tray:</strong> <code class="notranslate">sysmon-server</code>
  now runs cleanly in headless mode or desktop environments without a system tray
  (such as Q4OS / Trinity) instead of crashing on startup.</li>

  <li><strong>Virtual controller without <code class="notranslate">sudo</code>:</strong>
  Installing the <code class="notranslate">.deb</code> package now automatically configures
  <code class="notranslate">/dev/uinput</code> permissions.</li>

  <li><strong>Improved Linux hardware sensors:</strong> Added support for open-source
  NVIDIA (<code class="notranslate">nouveau</code>) GPU sensors and improved CPU package
  temperature detection.</li>

  </ul>

  <h3 dir="auto">Visual Refresh (3DS &amp; Web)</h3>

  <ul dir="auto">

  <li><strong>New SYSMON / KUMO theme:</strong> Added the new SYSMON color theme to
  the 3DS app and redesigned the web dashboard &amp; configuration interface to match.</li>

  <li><strong>Updated 3DS branding:</strong> Refreshed the 3DS app icon and banner.</li>

  </ul>

  <p dir="auto"><strong>Full Changelog</strong>: <a class="commit-link" href="https://github.com/Just-a-Spider/SysMon/compare/v0.3.5...v0.3.6"><tt>v0.3.5...v0.3.6</tt></a></p>'
updated: '2026-12-17T02:21:18Z'
version: v0.3.6
version_title: v0.3.6
wiki: https://github.com/Just-a-Spider/SysMon/wiki
---
**Note: This application requires sysmon-server running on a Linux PC.**

SysMon connects a Nintendo 3DS to a Linux PC over local Wi-Fi to display system telemetry and provide remote input controls.

### Features
* **Telemetry:** Displays PC CPU usage, CPU/GPU temperatures, clock frequencies, fan speeds, free RAM, uptime, and weather.
* **Gamepad Controller (CTRL):** Low-latency UDP controller mapped to the Linux uinput virtual gamepad driver.
* **Macro Deck (MACRO):** Triggers custom commands, shell scripts, and keyboard shortcuts via touch buttons or 3DS buttons (A/B/X/Y).
* **Audio Level Mixer (LEVEL):** Adjusts volume and mute states for active audio applications via PulseAudio or PipeWire.
* **Media Controls (MEDIA):** Controls playback (play, pause, skip) and displays track metadata via MPRIS.
* **Process Manager (KILL):** Displays high-CPU processes and allows terminating unresponsive applications.
* **Focus Timer (POMO):** Built-in Pomodoro timer.
* **Settings (SET):** Supports multiple server profiles, theme switching, and audio feedback.

### Setup
1. Download and run `sysmon-server` on your Linux PC (`cargo build --release` or install the RPM package).
2. Open the SET tab in SysMon on your 3DS and enter your PC IP address and port (default: 7341).
3. For gamepad functionality, ensure your Linux user account has write access to `/dev/uinput`.

Source code and server downloads are available at the [GitHub Repository](https://github.com/Just-a-Spider/SysMon).