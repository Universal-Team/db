---
author: mgeuddlyii
avatar: https://avatars.githubusercontent.com/u/188461223?v=4
categories:
- ai
color: '#72b0ba'
color_bg: '#4e7980'
created: '2026-10-23T11:01:05Z'
description: Chat client for New 3DS that talks to LLM providers directly (DeepSeek,
  Zhipu, Kimi, Qwen, Doubao). Voice input, on-console key management, .3gx plugin
  toggles. Beta.
download_filter: (cia|3dsx)
download_page: https://github.com/mgeuddlyii/3ds-ai-agent-tool/releases
downloads:
  AIConsole-0.99.11.3dsx:
    size: 5458896
    size_str: 5 MiB
    url: https://github.com/mgeuddlyii/3ds-ai-agent-tool/releases/download/v0.99.11/AIConsole-0.99.11.3dsx
  AIConsole-0.99.11.cia:
    size: 5606400
    size_str: 5 MiB
    url: https://github.com/mgeuddlyii/3ds-ai-agent-tool/releases/download/v0.99.11/AIConsole-0.99.11.cia
github: mgeuddlyii/3ds-ai-agent-tool
icon: https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/icon.png
image: https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/icon.png
image_length: 2068
layout: app
license: mit
license_name: MIT License
llm_generation: 'yes'
qr:
  AIConsole-0.99.11.cia: https://db.universal-team.net/assets/images/qr/aiconsole-0-99-11-cia.png
recent_releases: 1
release_is_git: false
source: https://github.com/mgeuddlyii/3ds-ai-agent-tool
stars: 1
systems:
- 3DS
title: 3DS AI Agent Tool
unique_ids:
- '0xA1C01'
update_notes: "<p align=\"center\" dir=\"auto\">\n  <a target=\"_blank\" rel=\"noopener\
  \ noreferrer nofollow\" href=\"https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/docs/media/chat.gif\"\
  ><img src=\"https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/docs/media/chat.gif\"\
  \ width=\"420\" data-animated-image=\"\" style=\"max-width: 100%;\"></a><br>\n \
  \ <sub>Streaming reply on real hardware — the table is drawn as a real grid, the\
  \ code block gets its own panel.</sub>\n</p>\n<p align=\"center\" dir=\"auto\">\n\
  \  <a target=\"_blank\" rel=\"noopener noreferrer nofollow\" href=\"https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/docs/media/confirm.gif\"\
  ><img src=\"https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/docs/media/confirm.gif\"\
  \ width=\"330\" data-animated-image=\"\" style=\"max-width: 100%;\"></a>\n  <a target=\"\
  _blank\" rel=\"noopener noreferrer nofollow\" href=\"https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/docs/media/ime.gif\"\
  ><img src=\"https://raw.githubusercontent.com/mgeuddlyii/3ds-ai-agent-tool/main/docs/media/ime.gif\"\
  \ width=\"330\" data-animated-image=\"\" style=\"max-width: 100%;\"></a><br>\n \
  \ <sub>Left: an action request waits for A — the screen shows the resolved path\
  \ and the exact content to be written. Right: pinyin keyboard with per-key feedback.</sub>\n\
  </p>\n<blockquote>\n<h3 dir=\"auto\">This is a beta</h3>\n<p dir=\"auto\">Back up\
  \ your SD card before installing.</p>\n</blockquote>\n<p dir=\"auto\"><strong>Design:\
  \ acrac</strong> · <strong>Built by: DeepSeek V4.1-Flash</strong></p>\n<hr>\n<h2\
  \ dir=\"auto\">Download</h2>\n<markdown-accessiblity-table><table role=\"table\"\
  >\n<thead>\n<tr>\n<th>File</th>\n<th>What it is</th>\n</tr>\n</thead>\n<tbody>\n\
  <tr>\n<td><strong><code class=\"notranslate\">AIConsole-0.99.11-pack.zip</code></strong></td>\n\
  <td>Recommended. Both binaries + install notes + verification tools</td>\n</tr>\n\
  <tr>\n<td><strong><code class=\"notranslate\">AIConsole-0.99.11.3dsx</code></strong></td>\n\
  <td>Drop into <code class=\"notranslate\">3ds/</code>, launch from the Homebrew\
  \ Launcher</td>\n</tr>\n<tr>\n<td><strong><code class=\"notranslate\">AIConsole-0.99.11.cia</code></strong></td>\n\
  <td>Install to the HOME menu via FBI (sigpatches needed); <strong>includes the manual</strong></td>\n\
  </tr>\n</tbody>\n</table></markdown-accessiblity-table>\n<h2 dir=\"auto\">What changed</h2>\n\
  <h3 dir=\"auto\">Replies can finally show tables and code</h3>\n<p dir=\"auto\"\
  >The whole message used to be one string fed to the line breaker — a Markdown<br>\n\
  table came out as a row of pipes, and code looked exactly like prose. The more<br>\n\
  carefully the model drew a table, the more it looked like garbage.</p>\n<ul dir=\"\
  auto\">\n<li><strong>Tables</strong> are now drawn as a real grid: header band,\
  \ cell borders, column<br>\nwidths fitted to content (up to 5 columns, then it falls\
  \ back to text)</li>\n<li><strong>Code blocks</strong> get their own background\
  \ plus a left accent bar, and long<br>\nlines wrap instead of being cut off</li>\n\
  </ul>\n<h3 dir=\"auto\">Context</h3>\n<ul dir=\"auto\">\n<li><strong>Message limit\
  \ 8 -&gt; 48.</strong> The UI said \"12 turns\" while <em>both</em> the history<br>\n\
  collector and the request builder were capped at 8 — that is why it forgot<br>\n\
  what you said two questions ago</li>\n<li><strong>The ring now measures the model's\
  \ real context window</strong> — <code class=\"notranslate\">~19K / 262K (7%)</code>\
  \ — instead of our internal 40KB buffer. Providers we have no published<br>\nwindow\
  \ for fall back to the buffer</li>\n<li><strong>One-tap compress</strong> in the\
  \ same popup: the oldest messages leave the next<br>\nrequest, screen history is\
  \ kept, last 8 always stay so it can still follow<br>\nthe conversation</li>\n</ul>\n\
  <h3 dir=\"auto\">System manual (HOME \"?\")</h3>\n<p dir=\"auto\">Now ships in <strong>Chinese\
  \ / Traditional Chinese / English</strong>, picked by the system<br>\nlanguage.\
  \ Until now it was the <em>Japanese racing-game manual</em> from the sample we<br>\n\
  borrowed — every page was instructions for a game, not for this app.</p>\n<h3 dir=\"\
  auto\">Fixed</h3>\n<ul dir=\"auto\">\n<li><strong>Viewport stuck at the top.</strong>\
  \ <code class=\"notranslate\">scroll_to_newest()</code> set the offset to <code\
  \ class=\"notranslate\">0</code><br>\ninstead of \"bottom\", and the clamp only\
  \ ever moved it up — so as soon as the<br>\ncontent passed one screen, the newest\
  \ reply stayed permanently off-screen.<br>\nThis is the real reason generated tables\
  \ appeared to be missing</li>\n<li><strong>Replies split into two bubbles.</strong>\
  \ The 512-byte chunk limit was a leftover<br>\nfrom the old per-message scrolling\
  \ era; a 593-byte reply was cut into 512+81,<br>\nthe first ending mid-sentence,\
  \ and the tail never entered context. Raised to<br>\n1023 (the display limit)</li>\n\
  <li>UI polish: brighter accent, buttons got a bottom edge so they read as physical</li>\n\
  </ul>\n<h2 dir=\"auto\">Known limitations</h2>\n<ul dir=\"auto\">\n<li>software\
  \ rendering; the UI is not smooth yet</li>\n<li>the HTML viewer handles a subset\
  \ only (no JS/CSS)</li>\n<li>config format may change between betas</li>\n<li>a\
  \ few corners of the English UI are still Chinese-only</li>\n<li>stereoscopic 3D\
  \ and the plugin backends are not done</li>\n<li><strong>no offline mode yet</strong>\
  \ — an on-device model for game guides is in progress<br>\nbut not in this build</li>\n\
  </ul>\n<h2 dir=\"auto\">Verification</h2>\n<p dir=\"auto\"><code class=\"notranslate\"\
  >MANIFEST.txt</code> inside the pack has a sha256 for every file. The <code class=\"\
  notranslate\">.cia</code> embeds a<br>\n1,540,096-byte manual in three languages\
  \ (verified byte-for-byte).</p>\n<p dir=\"auto\"><strong>Unofficial homebrew. Not\
  \ affiliated with Nintendo. Modding carries risk —<br>\nback up your SD card first.</strong></p>"
updated: '2026-12-10T10:42:59Z'
version: v0.99.11
version_title: v0.99.11 — beta
---
