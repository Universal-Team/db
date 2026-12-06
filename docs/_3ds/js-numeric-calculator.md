---
author: Jaludex
avatar: https://avatars.githubusercontent.com/u/53153684?v=4
categories:
- app
color: '#2b5f6e'
color_bg: '#2b5f6e'
created: '2026-12-04T04:50:19Z'
description: Scientific calculator, interactive Desmos-style grapher, and numerical
  methods suite for Nintendo 3DS
download_page: https://github.com/Jaludex/3ds-Jnumcalc/releases
downloads:
  3ds-Jnumcalc-1.0.0-3ds.3dsx:
    size: 340224
    size_str: 332 KiB
    url: https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.0.0/3ds-Jnumcalc-1.0.0-3ds.3dsx
  3ds-Jnumcalc-1.0.0-3ds.cia:
    size: 432064
    size_str: 421 KiB
    url: https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.0.0/3ds-Jnumcalc-1.0.0-3ds.cia
  SHA256SUMS.txt:
    size: 187
    size_str: 187 Bytes
    url: https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.0.0/SHA256SUMS.txt
github: Jaludex/3ds-Jnumcalc
icon: https://raw.githubusercontent.com/Jaludex/3ds-Jnumcalc/main/assets/icon.png
image: https://raw.githubusercontent.com/Jaludex/3ds-Jnumcalc/main/assets/banner.png
image_length: 9316
layout: app
license: mit
license_name: MIT License
llm_generation: minor
qr:
  3ds-Jnumcalc-1.0.0-3ds.cia: https://db.universal-team.net/assets/images/qr/3ds-jnumcalc-1-0-0-3ds-cia.png
source: https://github.com/Jaludex/3ds-Jnumcalc
stars: 0
systems:
- 3DS
title: J's Numeric Calculator
unique_ids:
- '0xF4A1C'
update_notes: '<h3 dir="auto">Added</h3>

  <ul dir="auto">

  <li>Portable <code class="notranslate">double</code>-precision C++20 expression
  compiler and evaluator (<code class="notranslate">-fno-exceptions -fno-rtti</code>)
  supporting scientific functions, <code class="notranslate">logb(base, x)</code>,
  implicit multiplication, constants (<code class="notranslate">pi</code>, <code class="notranslate">e</code>),
  <code class="notranslate">Ans</code>, and degree/radian angle modes.</li>

  <li>Dual-screen <strong>Scientific Calculator</strong> mode (<code class="notranslate">CALC</code>)
  with 7x5 touch keypad, <code class="notranslate">2nd</code> function layer, scrollable
  history, cursor editor, and <code class="notranslate">S&lt;=&gt;D</code> exact fraction/decimal
  toggle.</li>

  <li>Desmos-inspired <strong>Interactive Grapher</strong> mode (<code class="notranslate">GRAPH</code>)
  supporting up to 4 simultaneous functions (<code class="notranslate">f1..f4</code>),
  live <code class="notranslate">a</code>/<code class="notranslate">b</code>/<code
  class="notranslate">c</code> parameter sliders, touch/Circle Pad pan &amp; zoom,
  discontinuity detection, and <code class="notranslate">Trace</code> cursor.</li>

  <li><strong>Numerical Methods Suite</strong> (<code class="notranslate">NUM</code>)
  with 5 interactive modules:

  <ul dir="auto">

  <li>Root finding: Bisection, Fixed-Point, Newton-Raphson, and Secant (iteration
  table + graph overlay).</li>

  <li>Interpolation &amp; curve fitting: Lagrange, Newton divided differences, natural
  cubic splines, and polynomial least squares (<code class="notranslate">R^2</code>,
  <code class="notranslate">RMSE</code>).</li>

  <li>Numerical differentiation &amp; integration: Trapezoidal, Simpson 1/3, Simpson
  3/8, Romberg, and Gauss-Legendre quadrature (area shading + tangent overlay).</li>

  <li>Linear systems (<code class="notranslate">2x2..5x5</code>): Gaussian elimination
  with partial pivoting, LU (<code class="notranslate">PA = LU</code>), Jacobi, and
  Gauss-Seidel.</li>

  <li>Ordinary differential equations (<code class="notranslate">y'' = f(x, y)</code>):
  Euler, Heun (RK2), and Runge-Kutta 4 (RK4) with trajectory plotting and step table.</li>

  </ul>

  </li>

  <li>Paginated <strong>Help &amp; Credits</strong> viewer (<code class="notranslate">?</code>)
  covering controls, syntax, root-finding parameters, and project credits.</li>

  <li>Custom Nintendo 3DS icon, Home Menu banner/audio (<code class="notranslate">assets/</code>),
  <code class="notranslate">meta/cia.rsf</code>, <code class="notranslate">.cia</code>
  packaging alongside <code class="notranslate">.3dsx</code>, and automated CI/Release
  GitHub workflows.</li>

  </ul>

  <h3 dir="auto">Install with FBI (QR Code)</h3>

  <p dir="auto">Scan this QR code in <strong>FBI → Remote Install → Scan QR Code</strong>:</p>

  <p dir="auto"><a target="_blank" rel="noopener noreferrer nofollow" href="https://camo.githubusercontent.com/6b4ea1aa8c3ef2e6c3cdbaad6577a5270ddb3ec269fc5785d6bd99e9d3a4b369/68747470733a2f2f6170692e71727365727665722e636f6d2f76312f6372656174652d71722d636f64652f3f73697a653d3232307832323026646174613d68747470733a2f2f6769746875622e636f6d2f4a616c756465782f3364732d4a6e756d63616c632f72656c65617365732f646f776e6c6f61642f76312e302e302f3364732d4a6e756d63616c632d312e302e302d3364732e636961"><img
  src="https://camo.githubusercontent.com/6b4ea1aa8c3ef2e6c3cdbaad6577a5270ddb3ec269fc5785d6bd99e9d3a4b369/68747470733a2f2f6170692e71727365727665722e636f6d2f76312f6372656174652d71722d636f64652f3f73697a653d3232307832323026646174613d68747470733a2f2f6769746875622e636f6d2f4a616c756465782f3364732d4a6e756d63616c632f72656c65617365732f646f776e6c6f61642f76312e302e302f3364732d4a6e756d63616c632d312e302e302d3364732e636961"
  alt="FBI QR Code" data-canonical-src="https://api.qrserver.com/v1/create-qr-code/?size=220x220&amp;data=https://github.com/Jaludex/3ds-Jnumcalc/releases/download/v1.0.0/3ds-Jnumcalc-1.0.0-3ds.cia"
  style="max-width: 100%;"></a></p>'
updated: '2026-12-06T06:39:39Z'
version: v1.0.0
version_title: v1.0.0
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