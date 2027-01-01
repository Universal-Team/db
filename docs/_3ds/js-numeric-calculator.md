---
author: Jaludex
avatar: https://avatars.githubusercontent.com/u/53153684?v=4
categories:
- tool
color: '#2b5f6e'
color_bg: '#2b5f6e'
created: '2026-12-04T04:50:19Z'
description: Scientific calculator, interactive Desmos-style grapher, and numerical
  methods suite for Nintendo 3DS
download_page: https://github.com/Jaludex/3ds-Jnumcalc/releases
downloads:
  3ds-Jnumcalc-1.1.0-3ds.3dsx:
    size: 419948
    size_str: 410 KiB
    url: https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.1.0/3ds-Jnumcalc-1.1.0-3ds.3dsx
  3ds-Jnumcalc-1.1.0-3ds.cia:
    size: 456128
    size_str: 445 KiB
    url: https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.1.0/3ds-Jnumcalc-1.1.0-3ds.cia
  3ds-Jnumcalc-1.1.0-fbi-qr.png:
    size: 700
    size_str: 700 Bytes
    url: https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.1.0/3ds-Jnumcalc-1.1.0-fbi-qr.png
  SHA256SUMS.txt:
    size: 283
    size_str: 283 Bytes
    url: https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.1.0/SHA256SUMS.txt
github: Jaludex/3ds-Jnumcalc
icon: https://raw.githubusercontent.com/Jaludex/3ds-Jnumcalc/main/assets/icon.png
image: https://raw.githubusercontent.com/Jaludex/3ds-Jnumcalc/main/assets/banner.png
image_length: 9316
layout: app
license: mit
license_name: MIT License
llm_generation: minor
qr:
  3ds-Jnumcalc-1.1.0-3ds.cia: https://db.universal-team.net/assets/images/qr/3ds-jnumcalc-1-1-0-3ds-cia.png
recent_releases: 0
release_is_git: false
source: https://github.com/Jaludex/3ds-Jnumcalc
stars: 2
systems:
- 3DS
title: J's Numeric Calculator
unique_ids:
- '0xF4A1C'
update_notes: '<h3 dir="auto">Added</h3>

  <ul dir="auto">

  <li>GeoGebra-style <strong>3D Surface Grapher</strong> (<code class="notranslate">3D</code>)
  powered by <code class="notranslate">citro3d</code> and a custom PICA200 vertex
  shader (<code class="notranslate">shaders/surface3d.v.pica</code>), supporting up
  to 2 simultaneous <code class="notranslate">z = f(x, y)</code> surfaces, live <code
  class="notranslate">a</code>/<code class="notranslate">b</code>/<code class="notranslate">c</code>
  sliders with two-tier LOD, height-gradient coloring, discontinuity triangle culling,
  <code class="notranslate">Both</code>/<code class="notranslate">Solid</code>/<code
  class="notranslate">Wire</code> render modes, coordinate axes, <code class="notranslate">z
  = 0</code> reference grid, bounding box, and <code class="notranslate">(x, y, z)</code>
  Trace probe.</li>

  <li>Bottom-screen 3D touch controls (<code class="notranslate">Drag: Orbit / Pan
  XY</code>, <code class="notranslate">Origin (0,0)</code> center button, and <code
  class="notranslate">x</code>/<code class="notranslate">y</code>/<code class="notranslate">a</code>/<code
  class="notranslate">b</code>/<code class="notranslate">c</code> quick-bar keypad)
  plus calibrated stereoscopic 3D depth support.</li>

  <li>Host unit test suite <code class="notranslate">tests/test_grapher3d.cpp</code>
  (<code class="notranslate">9</code> test suites total) and a 7-page built-in Help
  &amp; Credits viewer.</li>

  <li>Self-hosted FBI QR code PNG auto-generated and embedded into GitHub Release
  notes (<code class="notranslate">.github/workflows/release.yml</code>).</li>

  </ul>

  <h3 dir="auto">Changed</h3>

  <ul dir="auto">

  <li>Modularized <code class="notranslate">src/3ds/</code> frontend by screen (<code
  class="notranslate">ui_common</code>, <code class="notranslate">renderer3d</code>,
  <code class="notranslate">screen_*</code>), deduplicated UI helpers/scratch buffers,
  and injected <code class="notranslate">JNUMCALC_VERSION</code> from <code class="notranslate">CMakeLists.txt</code>.</li>

  <li>Extracted shared CIA toolchain installation script (<code class="notranslate">scripts/install-cia-tools.sh</code>)
  for both CI and Release workflows.</li>

  </ul>

  <h3 dir="auto">Fixed</h3>

  <ul dir="auto">

  <li>Calibrated stereoscopic 3D focal plane, IOD scaling, and backdrop contrast to
  eliminate ghosting on physical Nintendo 3DS hardware.</li>

  <li>Built <code class="notranslate">bannertool</code> and <code class="notranslate">makerom</code>
  from source in CI containers for GLIBC compatibility and hardened the <code class="notranslate">devkitPro</code>
  <code class="notranslate">pkg-config</code> check.</li>

  </ul>

  <h2 dir="auto">Install via FBI (QR Code)</h2>

  <p dir="auto">Scan this QR code in <strong>FBI</strong> (<code class="notranslate">Remote
  Install</code> -&gt; <code class="notranslate">Scan QR Code</code>) to install <code
  class="notranslate">3ds-Jnumcalc-1.1.0-3ds.cia</code> directly on your Nintendo
  3DS:</p>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer" href="https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.1.0/3ds-Jnumcalc-1.1.0-fbi-qr.png"><img
  src="https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.1.0/3ds-Jnumcalc-1.1.0-fbi-qr.png"
  alt="FBI QR Code" style="max-width: 100%;"></a></p>'
updated: '2026-12-22T05:18:05Z'
version: v1.1.0
version_title: v1.1.0
---
Nintendo 3DS homebrew application written in C++20 and `citro2d` for scientific calculation, interactive graphing, and numerical methods on dual-screen hardware:

- **Scientific Calculator (`CALC`):** 7x5 touch keypad with `2nd` layer, `logb(base, x)`, `Ans`, `RAD/DEG` angle modes, scrollable history, and one-tap `S<=>D` exact fraction/decimal toggle.
- **Interactive Grapher (`GRAPH`):** Desmos-inspired 2D plotting on the top screen (`400x240`) with up to 4 simultaneous functions (`f1..f4`), live `a`/`b`/`c` sliders, touch/Circle Pad pan & zoom, discontinuity detection, and `Trace` cursor.
- **Numerical Methods Suite (`NUM`):**
  - **Roots:** Bisection, Fixed-Point, Newton-Raphson, Secant (iteration table + graph overlay).
  - **Interpolation & Curve Fitting:** Lagrange, Newton divided differences, natural cubic splines, and polynomial least squares (`R^2`, `RMSE`).
  - **Differentiation & Integration:** Trapezoidal, Simpson 1/3 & 3/8, Romberg, and Gauss-Legendre quadrature (shaded area + tangent overlay).
  - **Linear Systems (`2x2..5x5`):** Gaussian elimination with partial pivoting, LU (`PA = LU`), Jacobi, and Gauss-Seidel.
  - **ODEs (`y' = f(x, y)`):** Euler, Heun (RK2), and Runge-Kutta 4 (RK4) with trajectory plot and step table.
- **Help & Credits (`?`):** 6-page built-in reference covering controls, syntax, method parameters, and credits.