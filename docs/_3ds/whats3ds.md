---
author: KaykCaputo
avatar: https://avatars.githubusercontent.com/u/49660516?v=4
categories:
- chat
color: '#9dea73'
color_bg: '#56803f'
created: '2026-11-29T01:59:22Z'
description: A native WhatsApp client for the Nintendo 3DS. Less smartphone time,
  without losing touch.
download_page: https://github.com/KaykCaputo/Whats3DS/releases
downloads:
  whats3ds-fbi-qr.png:
    size: 925
    size_str: 925 Bytes
    url: https://github.com/KaykCaputo/Whats3DS/releases/download/v0.3.0/whats3ds-fbi-qr.png
  whats3ds.3dsx:
    size: 40785784
    size_str: 38 MiB
    url: https://github.com/KaykCaputo/Whats3DS/releases/download/v0.3.0/whats3ds.3dsx
  whats3ds.cia:
    size: 41227200
    size_str: 39 MiB
    url: https://github.com/KaykCaputo/Whats3DS/releases/download/v0.3.0/whats3ds.cia
github: KaykCaputo/Whats3DS
icon: https://raw.githubusercontent.com/KaykCaputo/Whats3DS/master/assets/icon.png
image: https://raw.githubusercontent.com/KaykCaputo/Whats3DS/master/assets/home-menu-banner.png
image_length: 7032
layout: app
license: mpl-2.0
license_name: Mozilla Public License 2.0
llm_generation: minor
qr:
  whats3ds.cia: https://db.universal-team.net/assets/images/qr/whats3ds-cia.png
recent_releases: 1
release_is_git: false
source: https://github.com/KaykCaputo/Whats3DS
stars: 40
systems:
- 3DS
title: Whats3DS
unique_ids:
- '0xF37D2'
update_notes: '<p dir="auto"><strong>December 30 rebuild</strong> — Whats3DS checks
  for updates at startup again, even when your phone is already linked.</p>

  <p dir="auto">If you installed the first 0.3.0 build, scan the FBI QR code below
  again or replace the 3DSX on your SD card. The version number is still 0.3.0, so
  the updater won''t offer this rebuild automatically. You can keep your linked session.</p>

  <p dir="auto">The CIA and 3DSX were rebuilt from <a href="https://github.com/KaykCaputo/Whats3DS/commit/5c3e3e4b59d00df11b23f937c1384a76e14073b5">5c3e3e4</a>.
  The v0.3.0 tag points to the original build.</p>

  <ul dir="auto">

  <li>Press <strong>Right</strong> to reply to a message. Choose a larger font in
  Settings.</li>

  <li>Press <strong>Y</strong> on a video to download and verify the MP4. Use the
  touch screen to seek, adjust the volume or save a copy. Demanding videos may play
  as a sequence of keyframes or as audio only.</li>

  <li>Browse saved chats while Whats3DS reconnects. After you link the same account
  again, Whats3DS looks for up to 30 days of local history.</li>

  <li>Choose when to request HOME Menu notifications and a green LED flash. Lid-closed
  delivery keeps the console awake. Delivery pauses when the system suspends Whats3DS.</li>

  </ul>

  <h2 dir="auto">Changes</h2>

  <ul dir="auto">

  <li>add support for nintendo 3ds sound recordings (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/acaf1e9e9841c924d77bb8474ea778c21100b730/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/acaf1e9e9841c924d77bb8474ea778c21100b730"><tt>acaf1e9</tt></a>)</li>

  <li>show video previews and durations in chats (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/240aa55b1f497dc12951d8edc8419e8d3c5360f8/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/240aa55b1f497dc12951d8edc8419e8d3c5360f8"><tt>240aa55</tt></a>)</li>

  <li>verify video downloads and keep saved copies separate on sd (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/3b832b13f503426c7f7e447b828affbdfb9fc985/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/3b832b13f503426c7f7e447b828affbdfb9fc985"><tt>3b832b1</tt></a>)</li>

  <li>decode h.264 and aac within the old 3ds memory budget (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/02b1774c1148caff4aa77800ef291cee18ae41ad/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/02b1774c1148caff4aa77800ef291cee18ae41ad"><tt>02b1774</tt></a>)</li>

  <li>connect the video viewer and free memory for chats (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/c4097c34022c6a5c54e000cf94d3f0e5c974ffac/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/c4097c34022c6a5c54e000cf94d3f0e5c974ffac"><tt>c4097c3</tt></a>)</li>

  <li>open saved chats while reconnecting and limit media memory use (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/feb03e49279cdd1c7ed12bc8e80b5ebd806d9085/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/feb03e49279cdd1c7ed12bc8e80b5ebd806d9085"><tt>feb03e4</tt></a>)</li>

  <li>reply with the d-pad and show archived chats, group names and notifications
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/01022b6b1f4318eaf0dcec1c30fb49bc988a7031/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/01022b6b1f4318eaf0dcec1c30fb49bc988a7031"><tt>01022b6</tt></a>)</li>

  <li>handle revoked devices separately and recover retained history for verified
  aliases (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/203a005a1fcdbb39597f975900e797823763e5ff/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/203a005a1fcdbb39597f975900e797823763e5ff"><tt>203a005</tt></a>)</li>

  <li>reconcile delayed lid mappings and keep the newest pin or unpin atomically (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/c98f000f1637b7d75b06ddb01346ef19b3410fb4/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/c98f000f1637b7d75b06ddb01346ef19b3410fb4"><tt>c98f000</tt></a>)</li>

  <li>diagnose video failures and allow sd export above playback limits (<a class="commit-link"
  data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/de7227732750cedfd353c0031530be55882c2bc1/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/de7227732750cedfd353c0031530be55882c2bc1"><tt>de72277</tt></a>)</li>

  <li>resume transport after apt suspension and defer idle work with the lid closed
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/e85da0f119f664a19e951f36791243a678d985a1/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/e85da0f119f664a19e951f36791243a678d985a1"><tt>e85da0f</tt></a>)</li>

  <li>check history progress per chat and bound retries for unchanged anchors (<a
  class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/0d4e7db222fb6220b66a3e4a69389c1918607ebe/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/0d4e7db222fb6220b66a3e4a69389c1918607ebe"><tt>0d4e7db</tt></a>)</li>

  <li>refresh committed live messages ahead of background sync and time the delivery
  path (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/1672e1f3ef2c3aae3f63391f2ee5d7f133be8934/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/1672e1f3ef2c3aae3f63391f2ee5d7f133be8934"><tt>1672e1f</tt></a>)</li>

  <li>add configurable font size (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/599f62349d2b81ff36c6ad352d75b7d422aed5bb/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/599f62349d2b81ff36c6ad352d75b7d422aed5bb"><tt>599f623</tt></a>)</li>

  <li>read cached thumbnails directly into the inactive view on low memory systems
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/46ed570160b94e7ab128cdbc40b34f45a058d7b1/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/46ed570160b94e7ab128cdbc40b34f45a058d7b1"><tt>46ed570</tt></a>)</li>

  <li>check the verified mp4 instead of rejecting video metadata and support retries
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/6745a85125ff67f7eb95d7e432f6625158bd8bd5/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/6745a85125ff67f7eb95d7e432f6625158bd8bd5"><tt>6745a85</tt></a>)</li>

  <li>serialize transport retries and group native notifications after sqlite commits
  (<a class="commit-link" data-hovercard-type="commit" data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/d555bfb02ffa260f4af0f03267dd11d420100505/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/d555bfb02ffa260f4af0f03267dd11d420100505"><tt>d555bfb</tt></a>)</li>

  <li>release whats3ds v0.3.0 (<a class="commit-link" data-hovercard-type="commit"
  data-hovercard-url="https://github.com/KaykCaputo/Whats3DS/commit/f1dbb3927fbb12eeb3dd3e96bf4159fc427f1636/hovercard"
  href="https://github.com/KaykCaputo/Whats3DS/commit/f1dbb3927fbb12eeb3dd3e96bf4159fc427f1636"><tt>f1dbb39</tt></a>)</li>

  </ul>

  <h2 dir="auto">Install or update with FBI</h2>

  <p dir="auto">Open <strong>FBI → Remote Install → Scan QR Code</strong> and scan
  the code below.</p>

  <p dir="auto">This QR code always installs the latest stable release.</p>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://raw.githubusercontent.com/KaykCaputo/Whats3DS/master/assets/whats3ds-fbi-qr.png"><img
  src="https://raw.githubusercontent.com/KaykCaputo/Whats3DS/master/assets/whats3ds-fbi-qr.png"
  alt="FBI installation QR code" style="max-width: 100%;"></a></p>

  <p dir="auto"><a href="https://github.com/KaykCaputo/Whats3DS/releases/latest/download/whats3ds.cia">Download
  the latest CIA</a></p>

  <p dir="auto"><a href="https://github.com/KaykCaputo/Whats3DS/compare/v0.2.3...v0.3.0">Full
  changelog</a></p>'
updated: '2026-12-30T15:01:19Z'
version: v0.3.0
version_title: v0.3.0
---
