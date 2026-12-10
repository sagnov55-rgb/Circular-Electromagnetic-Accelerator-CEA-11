```html
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Electromagnetic Accelerator Simulator — Closed Circular Track | Closed Circular-Track EM Acceleration Simulator</title>
<style>
:root{--bg:#0a0f1a;--bg2:#0d1424;--panel:#111a2c;--panel2:#0e1626;--line:#1e2a40;--txt:#e8eef8;--muted:#93a5bd;--copper:#e8913d;--copper2:#c96f1e;--cyan:#4cc3fa;--green:#3ddc97;--red:#ff7b72;--amber:#ffc66d}
*{box-sizing:border-box}html,body{margin:0;padding:0}
body{background:radial-gradient(1200px 800px at 70% -10%,#13203a 0%,var(--bg) 55%) fixed,var(--bg);color:var(--txt);font-family:"Segoe UI",Tahoma,"Noto Sans Arabic",Arial,sans-serif;font-size:clamp(14px,1.05vw,16px);line-height:1.55;min-height:100vh}
.num{direction:ltr;unicode-bidi:isolate;font-variant-numeric:tabular-nums;font-weight:600}
.en{font-weight:400;color:var(--muted);font-size:.78em}
.topbar{display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between;padding:14px clamp(14px,3vw,28px);border-bottom:1px solid var(--line);background:linear-gradient(180deg,#0f1930,#0c1220ee)}
.brand{display:flex;gap:14px;align-items:center;min-width:0}
.logo{width:46px;height:46px;border-radius:12px;flex:0 0 auto;display:grid;place-items:center;font-size:24px;background:linear-gradient(145deg,#2a1608,#3d2410);border:1px solid #6b4a20;color:var(--amber);box-shadow:0 0 18px #e8913d33}
.brand h1{margin:0;font-size:clamp(17px,2vw,22px)}.brand p{margin:2px 0 0;color:var(--muted);font-size:.85em}
.top-controls{display:flex;gap:12px;align-items:center;flex-wrap:wrap}
.chip{padding:6px 14px;border-radius:999px;font-weight:700;font-size:.9em;border:1px solid var(--line);background:#0d1526;white-space:nowrap}
.chip.ready{color:var(--muted)}.chip.running{color:var(--green);border-color:#1d5c43}.chip.paused{color:var(--amber);border-color:#6b4a20}.chip.done{color:var(--cyan);border-color:#1d4c63}.chip.failed{color:var(--red);border-color:#6b2f2a}
.speed{display:flex;gap:8px;align-items:center;color:var(--muted);font-size:.9em}
select{background:#0d1526;color:var(--txt);border:1px solid var(--line);border-radius:8px;padding:7px 10px;font-family:inherit;cursor:pointer}
.grid{display:grid;gap:14px;padding:14px clamp(10px,2vw,28px) 24px;grid-template-columns:repeat(6,minmax(0,1fr));max-width:1720px;margin:0 auto}
.panel{background:linear-gradient(180deg,var(--panel),var(--panel2));border:1px solid var(--line);border-radius:14px;overflow:hidden;display:flex;flex-direction:column;min-width:0}
.panel-head{display:flex;flex-wrap:wrap;align-items:baseline;gap:10px;padding:11px 16px;border-bottom:1px solid var(--line);background:#0d1526cc}
.panel-head h2{margin:0;font-size:1.02em;color:var(--copper)}.panel-head span{color:var(--muted);font-size:.8em}
.view-panel{grid-column:span 4}.controls-panel,.results-panel,.graph-panel,.coils-panel{grid-column:span 2}.model-panel{grid-column:span 6}
.view-wrap{position:relative;flex:1;min-height:clamp(300px,46vh,520px);background:#070b13}
#canvas3d{position:absolute;inset:0;width:100%;height:100%;display:block;touch-action:none}
.legend,.toggles,.hint3d{position:absolute;background:#0a111ecc;border:1px solid var(--line);border-radius:10px;font-size:.78em;color:var(--muted);backdrop-filter:blur(4px)}
.legend{bottom:10px;left:12px;display:flex;flex-direction:column;gap:5px;padding:9px 12px;pointer-events:none}.legend b{color:var(--txt)}
.dot{display:inline-block;width:10px;height:10px;border-radius:50%;margin-inline-end:6px;vertical-align:-1px}
.toggles{top:10px;left:12px;display:flex;flex-direction:column;gap:6px;padding:8px 12px;font-size:.82em}
.toggles label{display:flex;gap:7px;align-items:center;cursor:pointer;white-space:nowrap}.toggles input{accent-color:var(--copper)}
.hint3d{top:10px;right:12px;padding:7px 11px;pointer-events:none}
.controls-body{padding:12px 14px;display:flex;flex-direction:column;gap:13px;overflow-y:auto}
.run-buttons{display:grid;grid-template-columns:1fr 1fr;gap:8px}
button{font-family:inherit;font-size:.95em;font-weight:700;cursor:pointer;border-radius:10px;padding:10px 12px;border:1px solid var(--line);background:#141f36;color:var(--txt)}
button:hover:not(:disabled){filter:brightness(1.15)}button:disabled{opacity:.38;cursor:not-allowed}
button.primary{background:linear-gradient(145deg,#b0631d,#8a4a12);border-color:#e8913d66;color:#fff}
button.secondary{background:#122036;color:var(--cyan);border-color:#1d4c63}
.ctrl{display:flex;flex-direction:column;gap:6px}
.ctrl>label{display:flex;justify-content:space-between;align-items:baseline;font-weight:600;font-size:.95em}
.ctrl .val{color:var(--copper);font-size:1.05em}.ctrl small{color:var(--muted);font-size:.78em;line-height:1.4}
input[type=range]{width:100%;accent-color:var(--copper);cursor:pointer;height:22px}
details.info{border:1px solid var(--line);border-radius:10px;background:#0d1526;overflow:hidden}
details.info summary{cursor:pointer;padding:9px 12px;font-weight:700;font-size:.9em;color:var(--cyan)}
details.info .inner{padding:2px 12px 12px;font-size:.84em;color:var(--muted)}
.const-list .row{display:flex;justify-content:space-between;gap:10px;border-bottom:1px dashed #1c2739;padding:5px 0}.const-list .v{color:var(--txt);white-space:nowrap}
.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(118px,1fr));gap:8px;padding:12px}
.tile{background:#0d1526;border:1px solid var(--line);border-radius:10px;padding:9px 11px;min-width:0}
.tile .k{color:var(--muted);font-size:.72em;margin-bottom:3px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.tile .v{font-size:1.12em}.tile .v .u{color:var(--muted);font-weight:400;font-size:.7em;margin-inline-start:3px}
.tile.hot .v{color:var(--green)}.tile.copper .v{color:var(--amber)}
.note{margin:0 12px 12px;padding:8px 12px;border-radius:9px;font-size:.85em;background:#0d1526;border:1px solid var(--line);color:var(--muted);min-height:34px}
.note.ok{color:var(--green);border-color:#1d5c43}.note.warn{color:var(--red);border-color:#6b2f2a}
.graph-wrap{position:relative;flex:1;min-height:230px;padding:8px 10px 6px}#graphCanvas{width:100%;height:100%;display:block}
.graph-legend{display:flex;gap:14px;padding:0 14px 10px;color:var(--muted);font-size:.75em;flex-wrap:wrap}
.coils-list{padding:10px 12px;display:flex;flex-direction:column;gap:8px;overflow-y:auto;max-height:340px}
.coil-row{display:grid;grid-template-columns:auto 1fr 1fr auto;gap:6px 8px;align-items:center;background:#0d1526;border:1px solid var(--line);border-radius:10px;padding:8px 10px}
.coil-row.on{border-color:#e8913d88;box-shadow:0 0 12px #e8913d22}
.coil-name{font-weight:700;color:var(--copper);font-size:.9em;white-space:nowrap}.coil-name small{display:block;color:var(--muted);font-weight:400;font-size:.75em}
.coil-row label{display:flex;flex-direction:column;gap:2px;font-size:.72em;color:var(--muted)}
.coil-row input{width:100%;min-width:56px;background:#0a111e;color:var(--txt);border:1px solid var(--line);border-radius:7px;padding:5px 6px;font-family:inherit;text-align:center;direction:ltr}
.badge{padding:4px 9px;border-radius:999px;font-size:.72em;font-weight:800;direction:ltr;background:#16202f;color:var(--muted);border:1px solid var(--line)}
.badge.on{background:#3a1f08;color:var(--amber);border-color:#e8913d88}
.coil-bar{grid-column:1/-1;height:4px;border-radius:4px;background:#0a111e;overflow:hidden}
.coil-bar i{display:block;height:100%;width:0;background:linear-gradient(90deg,var(--copper2),var(--amber))}
.model-body{padding:6px 18px 16px;display:flex;flex-wrap:wrap;gap:10px 26px;font-size:.88em}
.model-body details{flex:1 1 380px;min-width:0;border:1px solid var(--line);border-radius:10px;background:#0d1526;padding:0 0 8px}
.model-body summary{cursor:pointer;padding:10px 14px;font-weight:700;color:var(--cyan)}.model-body .inner{padding:0 16px 8px;color:var(--muted)}
.eq{background:#0a111e;border:1px solid var(--line);border-radius:8px;padding:8px 12px;margin:7px 0;direction:ltr;text-align:left;font-family:"Cambria Math",Georgia,serif;color:#d8e6fa;overflow-x:auto}
.model-body ul{margin:6px 0;padding-inline-start:20px}.model-body li{margin-bottom:7px}.model-body b{color:var(--txt)}
.warn-box{border-color:#6b2f2a;background:#1a1218}.warn-box summary{color:var(--amber)}
@media (max-width:1240px){.view-panel,.controls-panel,.coils-panel{grid-column:span 6}.results-panel,.graph-panel{grid-column:span 3}}
@media (max-width:700px){.view-panel,.controls-panel,.results-panel,.graph-panel,.coils-panel{grid-column:span 6}.view-wrap{min-height:340px}.hint3d{display:none}}
</style>
</head>
<body>
<header class="topbar">
  <div class="brand"><div class="logo">⚡</div>
    <div><h1>Electromagnetic Accelerator Simulator — Closed Circular Track <span class="en">Closed Circular-Track EM Acceleration Simulator</span></h1>
    <p>Virtual Physics Laboratory: An iron ball moves around a closed vertical ring and accelerates using equally spaced copper coils — Biot–Savart + iron magnetization with saturation</p></div></div>
  <div class="top-controls"><div id="statusChip" class="chip ready">Ready</div>
    <label class="speed">Display speed <select id="selSpeed"><option value="0.25">0.25×</option><option value="0.5">0.5×</option><option value="1" selected>1×</option><option value="2">2×</option><option value="4">4×</option></select></label></div>
</header>
<main class="grid">
  <section class="panel view-panel">
    <div class="panel-head"><h2>Simulation View</h2><span>3D view — drag to rotate • scroll to zoom • right-click to pan</span></div>
    <div class="view-wrap"><canvas id="canvas3d"></canvas>
      <div class="toggles"><label><input type="checkbox" id="chkField" checked> Show magnetic field</label><label><input type="checkbox" id="chkArrows" checked> Velocity and force vectors</label></div>
      <div class="hint3d">The ball starts at the top of the ring and moves counterclockwise</div>
      <div class="legend"><span><b>Vectors:</b></span><span><span class="dot" style="background:#3ddc97"></span>Instantaneous velocity v⃗</span><span><span class="dot" style="background:#ffc66d"></span>Magnetic force F⃗ = V·M·∇|B⃗|</span><span><span class="dot" style="background:#4cc3fa"></span>Field lines around the active coil</span></div>
    </div>
  </section>
  <section class="panel controls-panel">
    <div class="panel-head"><h2>Control Panel</h2><span>Control panel</span></div>
    <div class="controls-body">
      <div class="run-buttons"><button id="btnStart" class="primary">▶ Start simulation</button><button id="btnPause" disabled>⏸ Pause</button><button id="btnResume" disabled>⏵ Resume</button><button id="btnReset">⟲ Reset</button></div>
      <div class="ctrl"><label>Number of copper coils <span class="val num" id="valCoils">8</span></label>
        <input type="range" id="rngCoils" min="1" max="12" step="1" value="8">
        <small>The coils are evenly distributed around the entire ring; spacing between consecutive coils = circumference ÷ number of coils = <b class="num" id="spacingNote"></b></small></div>
      <div class="ctrl"><label>Electric current <span class="val num" id="valCurrent">30 A</span></label>
        <input type="range" id="rngCurrent" min="1" max="60" step="1" value="30"><small id="bFieldNote"></small></div>
      <div class="ctrl"><label>Number of laps <span class="val num" id="valLaps">3</span></label>
        <input type="range" id="rngLaps" min="1" max="10" step="1" value="3"><small>The simulation ends after completing this number of full laps.</small></div>
      <div class="ctrl"><button id="btnAutoTime" class="secondary">⚙ Set sensors automatically</button>
        <small>Each coil is controlled by a position sensor: it turns on 0.10 m before the ball reaches its center and turns off 0.008 m after the center on every lap. This button restores the default values.</small></div>
      <details class="info"><summary>Fixed constants and their units</summary><div class="inner"><div class="const-list">
        <div class="row"><span>Iron ball mass m</span><span class="v num">0.264 kg</span></div>
        <div class="row"><span>Ball radius</span><span class="v num">0.020 m</span></div>
        <div class="row"><span>Turns per coil N</span><span class="v num">400</span></div>
        <div class="row"><span>Coil radius a</span><span class="v num">0.055 m</span></div>
        <div class="row"><span>Ring radius R</span><span class="v num">0.50 m</span></div>
        <div class="row"><span>Ring circumference 2πR</span><span class="v num">3.142 m</span></div>
        <div class="row"><span>Coil spacing</span><span class="v num">2πR ÷ N</span></div>
        <div class="row"><span>Gravity g</span><span class="v num">9.81 m/s²</span></div>
        <div class="row"><span>Iron saturation magnetization M<sub>s</sub></span><span class="v num">1.71×10⁶ A/m</span></div>
        <div class="row"><span>Rolling resistance coefficient C<sub>rr</sub></span><span class="v num">0.02</span></div>
        <div class="row"><span>Integration time step (RK4)</span><span class="v num">1 ms</span></div></div></div></details>
    </div>
  </section>
  <section class="panel results-panel">
    <div class="panel-head"><h2>Live Results</h2><span>Live physical results</span></div>
    <div class="tiles">
      <div class="tile hot"><div class="k">Instantaneous velocity v</div><div class="v num" id="rVel"></div></div>
      <div class="tile"><div class="k">Instantaneous acceleration a</div><div class="v num" id="rAcc"></div></div>
      <div class="tile"><div class="k">Distance traveled</div><div class="v num" id="rDist"></div></div>
      <div class="tile"><div class="k">Elapsed time t</div><div class="v num" id="rTime"></div></div>
      <div class="tile copper"><div class="k">Total time for laps</div><div class="v num" id="rTotalTime"></div></div>
      <div class="tile copper"><div class="k">Final velocity</div><div class="v num" id="rFinalVel"></div></div>
      <div class="tile hot"><div class="k">Maximum velocity v<sub>max</sub></div><div class="v num" id="rMaxVel"></div></div>
      <div class="tile"><div class="k">Kinetic energy E<sub>k</sub></div><div class="v num" id="rKE"></div></div>
      <div class="tile"><div class="k">Current lap</div><div class="v num" id="rLap"></div></div>
      <div class="tile"><div class="k">Activated coils</div><div class="v num" id="rActivated"></div></div>
      <div class="tile"><div class="k">Coils currently ON</div><div class="v num" id="rCoilStates"></div></div>
      <div class="tile"><div class="k">Position on the ring s</div><div class="v num" id="rPosition"></div></div>
    </div>
    <div class="note" id="rNote"></div>
  </section>
  <section class="panel graph-panel">
    <div class="panel-head"><h2>Live Graph</h2><span>Velocity vs. Time — Velocity vs. Time</span></div>
    <div class="graph-wrap"><canvas id="graphCanvas"></canvas></div>
    <div class="graph-legend"><span><span class="dot" style="background:#3ddc97"></span>Velocity v(t)</span><span><span class="dot" style="background:#e8913d"></span>Coil ON/OFF</span><span><span class="dot" style="background:#fff"></span>Current state</span></div>
  </section>
  <section class="panel coils-panel">
    <div class="panel-head"><h2>Coil Status</h2><span>Each coil and its position sensor status (in meters — editable)</span></div>
    <div class="coils-list" id="coilsList"></div>
  </section>
  <section class="panel model-panel"><div class="model-body">
    <details class="info" open><summary>Physical equations used</summary><div class="inner">
      <p>Magnetic field of a copper loop (exact Biot–Savart solution using elliptic integrals K, E):</p>
      <div class="eq">B<sub>z</sub> = (μ₀NI/2πR)·[K + ((a²−ρ²−z²)/((a−ρ)²+z²))·E] ; B<sub>ρ</sub> = (μ₀NI/2πR)·(z/ρ)[−K + ((a²+ρ²+z²)/((a−ρ)²+z²))·E]</div>
      <p>Ball magnetization (soft iron, no hysteresis, with saturation):</p>
      <div class="eq">M(H) = M<sub>s</sub>·tanh(χ<sub>eff</sub>·H / M<sub>s</sub>) , H = |B⃗|/μ₀ , χ<sub>eff</sub> ≈ 3</div>
      <div class="eq">F⃗ = V·M(H)·∇|B⃗| , F<sub>s</sub> = F⃗·T̂</div>
      <p>Dynamics on the ring (s increases counterclockwise, gravity is projected onto the tangent, and rolling increases the effective mass by 1+2/5):</p>
      <div class="eq">a = [F<sub>s</sub> − m·g·(T̂·ĵ) − C<sub>rr</sub>·N·sgn(v)] / (1.4·m)</div>
      <div class="eq">N = |m·v²/R + m·g·(n̂·ĵ)| + |F⃗<sub>⊥</sub>| , n̂ = direction toward the center</div>
      <p>Coil distribution: s<sub>i</sub> = (i + ½)·(2πR / N) — meaning equal spacing between every pair of consecutive coils.</p></div></details>
    <details class="info"><summary>Model assumptions and limitations</summary><div class="inner"><ul>
      <li><b>Soft iron:</b> Instantaneous magnetization without hysteresis, with uniform magnetization (ball radius ≪ coil radius).</li>
      <li><b>Rigid constraint:</b> The ball is confined between two rails (as if inside a track), so the track can also push it inward at the top.</li>
      <li><b>Sensors:</b> Each coil is activated by a position sensor only during forward motion, so it operates on every lap.</li>
      <li><b>Ideal current:</b> Square-wave; self-inductance and eddy currents are neglected. Air resistance and Earth’s magnetic field are ignored.</li>
      <li><b>Initial motion:</b> The ball starts at the top of the ring (+5 cm), falls under gravity, and then gains energy from the coils on each lap.</li></ul>
      <details class="info warn-box"><summary>Key note: Why is timing critical?</summary><div class="inner"><p>The force is derived from a single potential (F⃗ ∝ ∇|B⃗|). If a coil remains energized after the ball passes, the gained energy is returned. Try increasing “Turn off after center” for each coil to 0.10 m and observe the reduced acceleration.</p></div></details></div></details>
  </div></section>
</main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
<script>
/* physics.js — closed circular track electromagnetic accelerator (pure, no DOM) */
(function (root) {
  'use strict';
  var C = {
    g: 9.81, mu0: 4 * Math.PI * 1e-7, ballR: 0.020, rhoIron: 7870, turns: 400,
    coilRadius: 0.055, ringRadius: 0.50, chiBulk: 5000, Msat: 1.71e6, Crr: 0.02,
    dt: 0.001, tMax: 40, maxCoils: 12, vStall: 0.01, stallTime: 0.5,
    sensorLead: 0.10, sensorTrail: 0.008, laps: 3, s0: 0.05
  };
  C.ballV = (4 / 3) * Math.PI * Math.pow(C.ballR, 3);
  C.ballMass = C.rhoIron * C.ballV;
  C.effMass = C.ballMass * 1.4;
  C.chiSphere = C.chiBulk / (1 + C.chiBulk / 3);
  C.S_TOTAL = 2 * Math.PI * C.ringRadius;

  // s = 0 at the TOP of the ring; ball travels counter-clockwise (down the left side first)
  function trackFrame(s, out) {
    out = out || { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 };
    var R = C.ringRadius, th = s / R, c = Math.cos(th), sn = Math.sin(th);
    out.p[0] = -R * sn; out.p[1] = R * c; out.p[2] = 0;
    out.t[0] = -c; out.t[1] = -sn; out.t[2] = 0;
    out.kappa = 1 / R;
    return out;
  }
  function wrapS(d) {
    var L = C.S_TOTAL; d = d % L;
    if (d < -L / 2) d += L; else if (d >= L / 2) d -= L;
    return d;
  }
  // N coils spaced EXACTLY equally around the ring: pitch = circumference / N
  function coilPositions(n) {
    n = Math.max(1, Math.min(C.maxCoils, Math.round(n)));
    var pitch = C.S_TOTAL / n, arr = [];
    for (var i = 0; i < n; i++) arr.push((i + 0.5) * pitch);
    return arr;
  }
  // position-sensor trigger: coil is ON from `lead` before its centre until `trail` after it (forward motion only)
  function isActive(co, s, v) {
    if (v < 0) return false;
    var d = wrapS(s - co.s);
    return d >= -co.lead && d <= co.trail;
  }

  function ellipKE(m) {
    var c = 1, mp = 1, sK = 1, sE = 1, t;
    for (var n = 1; n < 80; n++) {
      var r = (2 * n - 1) / (2 * n); c *= r * r; mp *= m; t = c * mp;
      if (t < 1e-18) break;
      sK += t; sE += t / (1 - 2 * n);
    }
    var h = Math.PI / 2; return [h * sK, h * sE];
  }
  function coilField(coil, Kf, p, out) {
    var rx = p[0] - coil.c[0], ry = p[1] - coil.c[1], rz = p[2] - coil.c[2], t = coil.t;
    var z = rx * t[0] + ry * t[1] + rz * t[2];
    var qx = rx - z * t[0], qy = ry - z * t[1], qz = rz - z * t[2];
    var rho2 = qx * qx + qy * qy + qz * qz, rho = Math.sqrt(rho2), a = C.coilRadius;
    var ap = a + rho, am2 = (a - rho) * (a - rho) + z * z, Rp2 = ap * ap + z * z;
    if (am2 < 1e-12) am2 = 1e-12;
    var R = Math.sqrt(Rp2), m = 4 * a * rho / Rp2; if (m > 0.999999) m = 0.999999;
    var KE = ellipKE(m), K = KE[0], E = KE[1], pref = Kf / R;
    var Bz = pref * (K + ((a * a - rho2 - z * z) / am2) * E);
    var tx = t[0] * Bz, ty = t[1] * Bz, tz = t[2] * Bz;
    if (rho > 1e-9) {
      var Br = Kf * (z / (rho * R)) * (-K + ((a * a + rho2 + z * z) / am2) * E), f = Br / rho;
      tx += qx * f; ty += qy * f; tz += qz * f;
    }
    out[0] = tx; out[1] = ty; out[2] = tz;
    return Math.sqrt(tx * tx + ty * ty + tz * tz);
  }
  function totalField(coils, I, p, tmp) {
    var bx = 0, by = 0, bz = 0, Kf = C.mu0 * C.turns * I / (2 * Math.PI);
    for (var i = 0; i < coils.length; i++) {
      var co = coils[i];
      if (!co._act || I <= 0) continue;
      coilField(co, Kf, p, tmp); bx += tmp[0]; by += tmp[1]; bz += tmp[2];
    }
    tmp[0] = bx; tmp[1] = by; tmp[2] = bz;
    return Math.sqrt(bx * bx + by * by + bz * bz);
  }
  function magnetization(B) { return C.Msat * Math.tanh(C.chiSphere * B / (C.mu0 * C.Msat)); }

  var _fr = { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 };
  // F = V·M(H)·∇|B| ; state = {s, v}
  function magneticForce(state, coils, I, h) {
    h = h || 0.001;
    trackFrame(state.s, _fr);
    var p = _fr.p, bp = [0, 0, 0], i;
    for (i = 0; i < coils.length; i++) coils[i]._act = isActive(coils[i], state.s, state.v || 0);
    var Bmag = totalField(coils, I, p, bp), M = magnetization(Bmag), Vb = C.ballV, gx, gy, gz, b;
    p[0] += h; gx = totalField(coils, I, p, bp); p[0] -= 2 * h; b = totalField(coils, I, p, bp); gx = (gx - b) / (2 * h); p[0] += h;
    p[1] += h; gy = totalField(coils, I, p, bp); p[1] -= 2 * h; b = totalField(coils, I, p, bp); gy = (gy - b) / (2 * h); p[1] += h;
    p[2] += h; gz = totalField(coils, I, p, bp); p[2] -= 2 * h; b = totalField(coils, I, p, bp); gz = (gz - b) / (2 * h); p[2] += h;
    var Fx = Vb * M * gx, Fy = Vb * M * gy, Fz = Vb * M * gz, tt = _fr.t;
    var Fs = Fx * tt[0] + Fy * tt[1] + Fz * tt[2];
    var px = Fx - Fs * tt[0], py = Fy - Fs * tt[1], pz = Fz - Fs * tt[2];
    return { F: [Fx, Fy, Fz], Fs: Fs, Fperp: Math.sqrt(px * px + py * py + pz * pz), Bmag: Bmag, M: M };
  }

  function acceleration(s, v, params, fr) {
    fr = fr || trackFrame(s, { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 });
    var m = C.ballMass, g = params.g !== undefined ? params.g : C.g, crr = params.Crr !== undefined ? params.Crr : C.Crr;
    var Fg = -m * g * fr.t[1], Fmag = 0, Fperp = 0;
    if (!params.noMag) { var mf = magneticForce({ s: s, v: v }, params.coils, params.I); Fmag = mf.Fs; Fperp = mf.Fperp; }
    // reaction of the track (ball is held between rails): inward normal n = -p/R
    var ny = -fr.p[1] / C.ringRadius;
    var N = Math.abs(m * v * v * fr.kappa + m * g * ny) + Fperp;
    var Ff = -crr * N * Math.tanh(v / 0.002);
    return (Fmag + Fg + Ff) / C.effMass;
  }
  function rk4Step(st, params, dt) {
    var T = function () { return { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 }; };
    var k1v = acceleration(st.s, st.v, params, trackFrame(st.s, T())), k1s = st.v;
    var s2 = st.s + 0.5 * dt * k1s, v2 = st.v + 0.5 * dt * k1v, k2v = acceleration(s2, v2, params, trackFrame(s2, T())), k2s = v2;
    var s3 = st.s + 0.5 * dt * k2s, v3 = st.v + 0.5 * dt * k2v, k3v = acceleration(s3, v3, params, trackFrame(s3, T())), k3s = v3;
    var s4 = st.s + dt * k3s, v4 = st.v + dt * k3v, k4v = acceleration(s4, v4, params, trackFrame(s4, T())), k4s = v4;
    st.s += dt * (k1s + 2 * k2s + 2 * k3s + k4s) / 6;
    st.v += dt * (k1v + 2 * k2v + 2 * k3v + k4v) / 6;
    st.a = k1v; return st;
  }

  function makeCoils(n) {
    var fr = { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 };
    return coilPositions(n).map(function (s) {
      trackFrame(s, fr);
      return { s: s, c: fr.p.slice(), t: fr.t.slice(), lead: C.sensorLead, trail: C.sensorTrail, _act: false };
    });
  }
  function runHeadless(params, opts) {
    opts = opts || {};
    var st = { s: C.s0, v: 0, a: 0 }, t = 0, vMax = 0, stall = 0, ended = null, lapT = [], lap = 0, target = C.laps * C.S_TOTAL;
    while (!ended) {
      rk4Step(st, params, C.dt); t += C.dt;
      if (st.v > vMax) vMax = st.v;
      if (Math.abs(st.v) < C.vStall) stall += C.dt; else stall = 0;
      while (st.s >= (lap + 1) * C.S_TOTAL - C.s0 && lap < C.laps) { lap++; lapT.push({ t: t, v: st.v }); }
      if (st.s >= target) ended = 'completed';
      else if (st.s <= -0.25) ended = 'returned';
      else if (stall > C.stallTime) ended = 'stalled';
      else if (t > C.tMax) ended = 'timeout';
    }
    return { reason: ended, completed: ended === 'completed', t: t, v: st.v, vMax: vMax, s: st.s, lapT: lapT };
  }
  function autoTiming(n) {
    var a = []; for (var i = 0; i < n; i++) a.push({ lead: C.sensorLead, trail: C.sensorTrail }); return { timings: a };
  }
  var API = { C: C, trackFrame: trackFrame, wrapS: wrapS, coilPositions: coilPositions, isActive: isActive, ellipKE: ellipKE,
    coilField: coilField, totalField: totalField, magnetization: magnetization, magneticForce: magneticForce,
    acceleration: acceleration, rk4Step: rk4Step, makeCoils: makeCoils, runHeadless: runHeadless, autoTiming: autoTiming };
  if (typeof module !== 'undefined' && module.exports) module.exports = API; else root.PHYS = API;
})(typeof window !== 'undefined' ? window : globalThis);

</script>
<script>
(function () {
  'use strict';
  var P = window.PHYS, C = P.C;
  function $(id) { return document.getElementById(id); }
  var el = {}; ['canvas3d','statusChip','selSpeed','chkField','chkArrows','btnStart','btnPause','btnResume','btnReset','rngCoils','valCoils','rngCurrent','valCurrent','bFieldNote','btnAutoTime','coilsList','rVel','rAcc','rDist','rTime','rTotalTime','rFinalVel','rMaxVel','rKE','rLap','rActivated','rCoilStates','rPosition','rNote','graphCanvas','rngLaps','valLaps','spacingNote'].forEach(function (k) { el[k] = $(k); });
  function fmt(x, d) { return (x === null || x === undefined || isNaN(x)) ? '—' : Number(x).toFixed(d === undefined ? 2 : d); }
  function setTile(n, v, u) { n.innerHTML = v + '<span class="u">' + u + '</span>'; }

  var params = { nCoils: 8, I: 30 }, coils = [], samples = [], events = [], state = 'ready', simSpeed = 1, showField = true, showArrows = true;
  function newRun() { return { s: C.s0, v: 0, a: 0, t: 0, odo: 0, vMax: 0, stall: 0, completed: false, reason: null, tTotal: null, vFinal: null, spin: 0 }; }
  var run = newRun();

  // ---------------- 3D scene ----------------
  var renderer, scene, camera, controls, ballMesh, ballMat, velArrow, forceArrow, coilRoot, copperMat, sceneOK = false;
  var viewWrap = el.canvas3d.parentElement;
  function initScene() {
    try { renderer = new THREE.WebGLRenderer({ canvas: el.canvas3d, antialias: true }); }
    catch (e) { viewWrap.innerHTML = '<div style="padding:30px;color:#ff7b72">Unable to start WebGL — the 3D interface is unavailable, but the other panels are still working.</div>'; return; }
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    sceneOK = true;
    scene = new THREE.Scene(); scene.background = new THREE.Color(0x070b13);
    camera = new THREE.PerspectiveCamera(45, 1, 0.05, 60); camera.position.set(0.9, 0.55, 2.0);
    controls = new THREE.OrbitControls(camera, renderer.domElement);
    controls.target.set(0, 0, 0); controls.enableDamping = true; controls.dampingFactor = 0.08; controls.minDistance = 0.35; controls.maxDistance = 12; controls.update();
    scene.add(new THREE.HemisphereLight(0x93a7cc, 0x0b0f18, 0.85));
    var d1 = new THREE.DirectionalLight(0xffffff, 0.85); d1.position.set(2.5, 3.5, 2.5); scene.add(d1);
    var d2 = new THREE.DirectionalLight(0x7fa8ff, 0.3); d2.position.set(-2.5, 1.2, -2); scene.add(d2);
    var grid = new THREE.GridHelper(5, 25, 0x1c2942, 0x121b2c); grid.position.y = -0.76; scene.add(grid);
    var base = new THREE.Mesh(new THREE.BoxGeometry(1.6, 0.05, 0.9), new THREE.MeshStandardMaterial({ color: 0x151f30, metalness: 0.4, roughness: 0.7 }));
    base.position.set(0, -0.735, 0); scene.add(base);
    var standMat = new THREE.MeshStandardMaterial({ color: 0x2a3550, metalness: 0.7, roughness: 0.5 });
    [[-0.5, 0], [0.5, 0], [0, -0.5]].forEach(function (pt) {
      var top = pt[1] - 0.03, h = top + 0.71;
      var leg = new THREE.Mesh(new THREE.CylinderGeometry(0.022, 0.03, h, 12), standMat); leg.position.set(pt[0], -0.71 + h / 2, 0); scene.add(leg);
      var foot = new THREE.Mesh(new THREE.CylinderGeometry(0.05, 0.06, 0.02, 16), standMat); foot.position.set(pt[0], -0.72, 0); scene.add(foot);
    });
    // closed circular rails + ties
    var railMat = new THREE.MeshStandardMaterial({ color: 0x9aa5b5, metalness: 0.9, roughness: 0.35 });
    var tieMat = new THREE.MeshStandardMaterial({ color: 0x3a2c1c, metalness: 0.3, roughness: 0.8 });
    var NPTS = 240, ptsL = [], ptsR = [], fr = { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 };
    for (var i = 0; i < NPTS; i++) {
      P.trackFrame(i / NPTS * C.S_TOTAL, fr);
      ptsL.push(new THREE.Vector3(fr.p[0], fr.p[1], -0.022)); ptsR.push(new THREE.Vector3(fr.p[0], fr.p[1], 0.022));
    }
    [ptsL, ptsR].forEach(function (pts) {
      scene.add(new THREE.Mesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(pts, true), 360, 0.0075, 10, true), railMat));
    });
    var tieGeo = new THREE.BoxGeometry(0.016, 0.011, 0.068);
    for (var s = 0.02; s < C.S_TOTAL; s += 0.12) {
      P.trackFrame(s, fr);
      var T = new THREE.Vector3(fr.t[0], fr.t[1], 0), n = new THREE.Vector3(-fr.t[1], fr.t[0], 0);
      var tie = new THREE.Mesh(tieGeo, tieMat); tie.position.set(fr.p[0], fr.p[1], 0);
      tie.quaternion.setFromRotationMatrix(new THREE.Matrix4().makeBasis(T, n, new THREE.Vector3(0, 0, 1))); scene.add(tie);
    }
    ballMat = new THREE.MeshStandardMaterial({ color: 0xbfc8d4, metalness: 0.9, roughness: 0.28, emissive: new THREE.Color(0) });
    ballMesh = new THREE.Mesh(new THREE.SphereGeometry(C.ballR, 48, 32), ballMat); scene.add(ballMesh);
    velArrow = new THREE.ArrowHelper(new THREE.Vector3(0, -1, 0), new THREE.Vector3(), 0.2, 0x3ddc97, 0.05, 0.028);
    forceArrow = new THREE.ArrowHelper(new THREE.Vector3(1, 0, 0), new THREE.Vector3(), 0.2, 0xffc66d, 0.05, 0.028);
    scene.add(velArrow); scene.add(forceArrow);
    function onResize() { var w = viewWrap.clientWidth, h = viewWrap.clientHeight; if (w < 2 || h < 2) return; renderer.setSize(w, h, false); camera.aspect = w / h; camera.updateProjectionMatrix(); }
    if (window.ResizeObserver) new ResizeObserver(onResize).observe(viewWrap);
    window.addEventListener('resize', onResize); onResize();
  }
  function makeLabel(text) {
    var cv = document.createElement('canvas'); cv.width = 128; cv.height = 64; var ctx = cv.getContext('2d');
    ctx.fillStyle = 'rgba(10,17,30,0.85)'; ctx.fillRect(2, 2, 124, 60); ctx.strokeStyle = '#e8913d'; ctx.lineWidth = 3; ctx.strokeRect(2, 2, 124, 60);
    ctx.fillStyle = '#ffc66d'; ctx.font = 'bold 34px Arial'; ctx.textAlign = 'center'; ctx.textBaseline = 'middle'; ctx.fillText(text, 64, 34);
    var spr = new THREE.Sprite(new THREE.SpriteMaterial({ map: new THREE.CanvasTexture(cv), transparent: true, depthWrite: false }));
    spr.scale.set(0.085, 0.0425, 1); return spr;
  }

  // ---------------- coils ----------------
  function buildCoils(n, keep) {
    var old = coils, fr = { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 };
    coils = P.coilPositions(n).map(function (s, i) {
      P.trackFrame(s, fr); var prev = (keep && old[i]) ? old[i] : null;
      return { s: s, c: fr.p.slice(), t: fr.t.slice(), lead: prev ? prev.lead : C.sensorLead, trail: prev ? prev.trail : C.sensorTrail, _act: false, fired: false };
    });
    if (sceneOK) {
      if (coilRoot) { coilRoot.traverse(function (o) { if (o.geometry) o.geometry.dispose(); }); scene.remove(coilRoot); }
      coilRoot = new THREE.Group();
      copperMat = copperMat || new THREE.MeshStandardMaterial({ color: 0xc98544, metalness: 0.85, roughness: 0.38, emissive: new THREE.Color(0xff9a3c), emissiveIntensity: 0 });
      var ringGeo = [0.032, 0.052, 0.072, 0.092].map(function (r) { return new THREE.TorusGeometry(r, 0.005, 8, 56); });
      var ringMat = new THREE.MeshBasicMaterial({ color: 0x4cc3fa, transparent: true, opacity: 0, depthWrite: false, side: THREE.DoubleSide });
      coils.forEach(function (co, i) {
        var g = new THREE.Group(); g.position.set(co.c[0], co.c[1], co.c[2]);
        g.quaternion.setFromUnitVectors(new THREE.Vector3(0, 0, 1), new THREE.Vector3(co.t[0], co.t[1], co.t[2]));
        co.mat = copperMat.clone();
        [-0.009, 0, 0.009].forEach(function (dz) { var tor = new THREE.Mesh(new THREE.TorusGeometry(0.055, 0.0105, 12, 48), co.mat); tor.position.z = dz; g.add(tor); });
        var rings = new THREE.Group(); ringGeo.forEach(function (geo) { rings.add(new THREE.Mesh(geo, ringMat.clone())); });
        rings.add(new THREE.ArrowHelper(new THREE.Vector3(0, 0, 1), new THREE.Vector3(0, 0, 0.02), 0.16, 0x4cc3fa, 0.045, 0.026));
        rings.visible = false; g.add(rings); co.rings = rings;
        co.light = new THREE.PointLight(0xffa050, 0, 0.75, 2); g.add(co.light);
        var lbl = makeLabel('C' + (i + 1)); lbl.position.set(0, 0, 0.105); g.add(lbl);
        coilRoot.add(g);
      });
      scene.add(coilRoot);
    }
    buildCoilRows();
  }
  function buildCoilRows() {
    el.coilsList.innerHTML = '';
    coils.forEach(function (co, i) {
      var row = document.createElement('div'); row.className = 'coil-row';
      row.innerHTML = '<div class="coil-name">C' + (i + 1) + '<small class="num">s = ' + co.s.toFixed(3) + ' m</small></div>' +
        '<label>Turn on before center<input type="number" class="t-in" step="0.005" min="0.02" max="0.2"></label>' +
        '<label>Turn off after center<input type="number" class="t-out" step="0.002" min="-0.05" max="0.1"></label>' +
        '<span class="badge">OFF</span><div class="coil-bar"><i></i></div>';
      el.coilsList.appendChild(row);
      co.row = row; co.inEl = row.querySelector('.t-in'); co.outEl = row.querySelector('.t-out'); co.badge = row.querySelector('.badge'); co.bar = row.querySelector('.coil-bar i');
      co.inEl.addEventListener('change', function () { var v = parseFloat(co.inEl.value); co.lead = isNaN(v) ? C.sensorLead : Math.max(0.02, Math.min(0.2, v)); syncInputs(); });
      co.outEl.addEventListener('change', function () { var v = parseFloat(co.outEl.value); co.trail = isNaN(v) ? C.sensorTrail : Math.max(-0.05, Math.min(0.1, v)); syncInputs(); });
    });
    syncInputs();
  }
  function syncInputs() { coils.forEach(function (co) { co.inEl.value = co.lead.toFixed(3); co.outEl.value = co.trail.toFixed(3); }); }
  function coilActive(co) { return P.isActive(co, run.s, run.v); }

  // ---------------- physics loop ----------------
  var DT = C.dt, acc = 0, lastNow = performance.now(), lastSpin = 0, zAxis = new THREE.Vector3(0, 0, 1), frameFr = { p: [0, 0, 0], t: [0, 0, 0], kappa: 0 }, stickyNote = null;
  function stepPhysics() {
    var prev = coils.map(coilActive), vPrev = run.v;
    P.rk4Step(run, { I: params.I, coils: coils }, DT);
    run.t += DT; run.spin += run.v / C.ballR * DT; run.odo += Math.abs((vPrev + run.v) / 2) * DT;
    if (Math.abs(run.v) > run.vMax) run.vMax = Math.abs(run.v);
    if (Math.abs(run.v) < C.vStall) run.stall += DT; else run.stall = 0;
    if ((Math.round(run.t / DT) & 1) === 0) samples.push({ t: run.t, v: run.v });
    for (var i = 0; i < coils.length; i++) { var on = coilActive(coils[i]); if (on) coils[i].fired = true; if (on !== prev[i]) events.push({ t: run.t, on: on }); }
    var target = C.laps * C.S_TOTAL;
    if (run.s >= target) { run.s = target; run.completed = true; run.tTotal = run.t; run.vFinal = run.v; endRun(); }
    else if (run.s <= -0.25) { run.reason = 'returned'; endRun(); }
    else if (run.stall > C.stallTime) { run.reason = 'stalled'; endRun(); }
    else if (run.t > C.tMax) { run.reason = 'timeout'; endRun(); }
  }
  function endRun() { state = 'ended'; acc = 0; updateButtons(); }
  function doReset() {
    run = newRun(); samples = []; events = []; acc = 0; lastSpin = 0; stickyNote = null; state = 'ready';
    coils.forEach(function (c) { c.fired = false; c._act = false; });
    if (ballMesh) ballMesh.rotation.set(0, 0, 0);
    updateButtons(); updatePanels(); drawGraph();
  }

  function syncScene() {
    var mf = P.magneticForce({ s: run.s, v: run.v }, coils, params.I);
    if (!sceneOK) return;
    P.trackFrame(run.s, frameFr);
    ballMesh.position.set(frameFr.p[0], frameFr.p[1], 0);
    var dSpin = run.spin - lastSpin; lastSpin = run.spin; if (dSpin) ballMesh.rotateOnWorldAxis(zAxis, -dSpin);
    var k = Math.min(1, mf.Bmag / 0.15); ballMat.emissive.setRGB(0.08 * k, 0.16 * k, 0.34 * k);
    var T = new THREE.Vector3(frameFr.t[0], frameFr.t[1], 0), bp = ballMesh.position;
    if (showArrows && Math.abs(run.v) > 0.02) {
      var vd = T.clone().multiplyScalar(run.v >= 0 ? 1 : -1);
      velArrow.position.copy(bp).addScaledVector(vd, 0.035); velArrow.setDirection(vd); velArrow.setLength(Math.min(0.5, 0.09 + 0.02 * Math.abs(run.v)), 0.05, 0.028); velArrow.visible = true;
    } else velArrow.visible = false;
    var F = mf.F, Fm = Math.sqrt(F[0] * F[0] + F[1] * F[1] + F[2] * F[2]);
    if (showArrows && Fm > 0.15) {
      var fd = new THREE.Vector3(F[0] / Fm, F[1] / Fm, F[2] / Fm);
      forceArrow.position.copy(bp).addScaledVector(fd, 0.035); forceArrow.setDirection(fd); forceArrow.setLength(Math.min(0.55, 0.05 + 0.022 * Fm), 0.05, 0.028); forceArrow.visible = true;
    } else forceArrow.visible = false;
    var pulse = 0.78 + 0.22 * Math.sin(9 * run.t);
    coils.forEach(function (co) {
      var on = coilActive(co);
      co.mat.emissiveIntensity = on ? 0.95 * (0.35 + params.I / 60) * pulse : 0;
      co.rings.visible = on && showField;
      if (co.rings.visible) { var op = Math.min(0.75, (0.18 + params.I / 60) * 0.85 * pulse); co.rings.children.forEach(function (ch) { if (ch.isMesh) ch.material.opacity = op; }); }
      co.light.intensity = on ? 1.7 * (0.4 + params.I / 60) * pulse : 0;
      co.row.classList.toggle('on', on);
      if (on) { co.badge.textContent = 'ON'; co.badge.classList.add('on'); co.bar.style.width = Math.round(100 * (0.6 + 0.4 * pulse)) + '%'; }
      else { co.badge.textContent = 'OFF'; co.badge.classList.remove('on'); co.bar.style.width = Math.round(100 * Math.max(0, 1 - Math.abs(P.wrapS(run.s - co.s)) / 0.25)) + '%'; }
    });
  }

  // ---------------- panels ----------------
  function setChip(t, c) { el.statusChip.textContent = t; el.statusChip.className = 'chip ' + c; }
  function setSticky(text, cls) { stickyNote = { text: text, cls: cls || 'note', until: performance.now() + 4500 }; }
  function updatePanels() {
    setTile(el.rVel, fmt(run.v, 3), 'm/s'); setTile(el.rAcc, fmt(run.a, 2), 'm/s²'); setTile(el.rDist, fmt(run.odo, 2), 'm'); setTile(el.rTime, fmt(run.t, 2), 's');
    setTile(el.rTotalTime, run.completed ? fmt(run.tTotal, 2) : '—', 's'); setTile(el.rFinalVel, run.completed ? fmt(run.vFinal, 2) : '—', 'm/s');
    setTile(el.rMaxVel, fmt(run.vMax, 2), 'm/s'); setTile(el.rKE, fmt(0.5 * C.effMass * run.v * run.v, 2), 'J');
    var lap = Math.min(C.laps, Math.max(1, Math.floor(run.s / C.S_TOTAL) + 1));
    el.rLap.textContent = lap + ' / ' + C.laps;
    el.rActivated.textContent = coils.filter(function (c) { return c.fired; }).length + ' / ' + coils.length;
    el.rCoilStates.textContent = coils.filter(coilActive).length;
    var sw = ((run.s % C.S_TOTAL) + C.S_TOTAL) % C.S_TOTAL;
    el.rPosition.innerHTML = fmt(sw, 3) + '<span class="u">m</span>';
    var note = el.rNote;
    if (stickyNote && performance.now() < stickyNote.until) { note.textContent = stickyNote.text; note.className = stickyNote.cls; }
    else if (state === 'ready') { note.textContent = 'Simulation ready — press “Start simulation”. The ball starts at the top of the ring.'; note.className = 'note'; }
    else if (state === 'running') { note.textContent = 'Simulation running — positive velocity values indicate counterclockwise motion (the normal direction of travel).'; note.className = 'note'; }
    else if (state === 'paused') { note.textContent = 'Paused — press “Resume” to continue the calculation.'; note.className = 'note'; }
    else if (run.completed) { note.textContent = 'The ball completed ' + C.laps + ' laps ✓ — total time: ' + fmt(run.tTotal, 2) + ' s and velocity at the end of the last lap: ' + fmt(run.vFinal, 2) + ' m/s.'; note.className = 'note ok'; }
    else {
      var why = { returned: 'The ball moved backward and did not pass the top.', stalled: 'The ball nearly stopped — insufficient driving force (increase the current or the number of coils).', timeout: 'The maximum time elapsed (' + C.tMax + ' s) without completing the laps — the ball is probably oscillating at the bottom of the ring because it does not have enough energy to reach the top.' }[run.reason] || 'The laps were not completed.';
      note.textContent = 'Laps not completed: ' + why; note.className = 'note warn';
    }
    if (state === 'ready') setChip('Ready', 'ready'); else if (state === 'running') setChip('Running', 'running'); else if (state === 'paused') setChip('Paused', 'paused');
    else if (run.completed) setChip('Laps completed ✓', 'done'); else setChip('Not completed', 'failed');
  }
  function updateButtons() {
    el.btnStart.disabled = (state === 'running' || state === 'paused'); el.btnPause.disabled = (state !== 'running'); el.btnResume.disabled = (state !== 'paused');
  }

  // ---------------- graph ----------------
  function niceStep(range, target) { var raw = range / Math.max(1, target), mag = Math.pow(10, Math.floor(Math.log10(Math.max(1e-9, raw)))), nm = raw / mag; return (nm < 1.5 ? 1 : nm < 3.5 ? 2 : nm < 7.5 ? 5 : 10) * mag; }
  function drawGraph() {
    var cv = el.graphCanvas, wrap = cv.parentElement, w = wrap.clientWidth, h = wrap.clientHeight; if (w < 30 || h < 30) return;
    var dpr = Math.min(window.devicePixelRatio || 1, 2);
    if (cv.width !== Math.round(w * dpr) || cv.height !== Math.round(h * dpr)) { cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr); }
    var ctx = cv.getContext('2d'); ctx.setTransform(dpr, 0, 0, dpr, 0, 0); ctx.clearRect(0, 0, w, h);
    var L = 46, Rp = 12, T0 = 14, B = 30, pw = w - L - Rp, ph = h - T0 - B; if (pw < 10 || ph < 10) return;
    var tMax = Math.max(4, run.t * 1.06), vHi = 0.5, vLo = 0, i;
    for (i = 0; i < samples.length; i++) { if (samples[i].v > vHi) vHi = samples[i].v; if (samples[i].v < vLo) vLo = samples[i].v; }
    vHi *= 1.15; if (vLo < 0) vLo *= 1.15; if (vLo > -0.05) vLo = 0;
    function X(t) { return L + t / tMax * pw; } function Y(v) { return T0 + (1 - (v - vLo) / (vHi - vLo)) * ph; }
    ctx.font = '10px Arial'; var vs = niceStep(vHi - vLo, 5), ts = niceStep(tMax, 6);
    ctx.strokeStyle = '#16202f'; ctx.fillStyle = '#7f92ab'; ctx.lineWidth = 1; ctx.textAlign = 'right'; ctx.textBaseline = 'middle';
    for (var vv = Math.ceil(vLo / vs) * vs; vv <= vHi + 1e-9; vv += vs) { var y = Y(vv); ctx.beginPath(); ctx.moveTo(L, y); ctx.lineTo(w - Rp, y); ctx.stroke(); ctx.fillText(Number(vv.toFixed(3)).toString(), L - 5, y); }
    ctx.textAlign = 'center'; ctx.textBaseline = 'top';
    for (var tt = 0; tt <= tMax + 1e-9; tt += ts) { var x = X(tt); ctx.beginPath(); ctx.moveTo(x, T0); ctx.lineTo(x, h - B); ctx.stroke(); ctx.fillText(Number(tt.toFixed(3)).toString(), x, h - B + 5); }
    ctx.strokeStyle = '#2b3a57'; ctx.beginPath(); ctx.moveTo(L, T0); ctx.lineTo(L, h - B); ctx.lineTo(w - Rp, h - B); ctx.stroke();
    ctx.fillStyle = '#93a5bd'; ctx.textAlign = 'left'; ctx.textBaseline = 'top'; ctx.fillText('v (m/s)', L + 4, T0 - 2); ctx.textAlign = 'right'; ctx.fillText('Time t (s)', w - Rp - 2, h - B - 14);
    var nm = Math.min(events.length, 80);
    for (var e = 0; e < nm; e++) { var ev = events[events.length - nm + e]; ctx.strokeStyle = ev.on ? 'rgba(232,145,61,0.5)' : 'rgba(255,123,114,0.45)'; ctx.setLineDash([3, 3]); ctx.beginPath(); ctx.moveTo(X(ev.t), T0 + 2); ctx.lineTo(X(ev.t), h - B - 1); ctx.stroke(); ctx.setLineDash([]); }
    if (samples.length > 1) {
      var stride = Math.max(1, Math.ceil(samples.length / (pw * 1.5))); ctx.strokeStyle = '#3ddc97'; ctx.lineWidth = 2; ctx.beginPath(); var st = false;
      for (var j = 0; j < samples.length; j += stride) { var px = X(samples[j].t), py = Y(samples[j].v); if (!st) { ctx.moveTo(px, py); st = true; } else ctx.lineTo(px, py); }
      var ls = samples[samples.length - 1]; ctx.lineTo(X(ls.t), Y(ls.v)); ctx.stroke();
    }
    if (state !== 'ready') { ctx.fillStyle = '#fff'; ctx.beginPath(); ctx.arc(X(run.t), Y(run.v), 3.6, 0, Math.PI * 2); ctx.fill(); }
  }

  // ---------------- UI ----------------
  function updateSpacing() { el.spacingNote.textContent = (C.S_TOTAL / params.nCoils).toFixed(4) + ' m'; }
  function updateBNote() {
    var Bc = C.mu0 * C.turns * params.I / (2 * C.coilRadius);
    el.bFieldNote.innerHTML = 'B₀ at the coil center ≈ <b class="num">' + Bc.toFixed(3) + ' T</b> (pulse power ≈ ' + (params.I * params.I * 2.7).toFixed(0) + ' W during operation).';
  }
  el.btnStart.addEventListener('click', function () { if (state === 'ended') doReset(); state = 'running'; acc = 0; lastNow = performance.now(); updateButtons(); updatePanels(); });
  el.btnPause.addEventListener('click', function () { if (state === 'running') { state = 'paused'; updateButtons(); updatePanels(); } });
  el.btnResume.addEventListener('click', function () { if (state === 'paused') { state = 'running'; lastNow = performance.now(); acc = 0; updateButtons(); updatePanels(); } });
  el.btnReset.addEventListener('click', doReset);
  el.selSpeed.addEventListener('change', function () { simSpeed = parseFloat(el.selSpeed.value); });
  el.rngCoils.addEventListener('input', function () {
    var n = parseInt(el.rngCoils.value, 10); if (n === params.nCoils) return;
    params.nCoils = n; el.valCoils.textContent = n; buildCoils(n, true); updateSpacing(); doReset();
    setSticky('Distributed ' + n + ' coils evenly around the ring — spacing between consecutive coils: ' + (C.S_TOTAL / n).toFixed(3) + ' m.');
  });
  el.rngCurrent.addEventListener('input', function () { params.I = parseFloat(el.rngCurrent.value); el.valCurrent.textContent = params.I + ' A'; updateBNote(); });
  el.rngLaps.addEventListener('input', function () { C.laps = parseInt(el.rngLaps.value, 10); el.valLaps.textContent = C.laps; doReset(); });
  el.btnAutoTime.addEventListener('click', function () {
    coils.forEach(function (co) { co.lead = C.sensorLead; co.trail = C.sensorTrail; }); syncInputs(); doReset();
    setSticky('Sensors restored to default values: turn on 0.10 m before the center and turn off 0.008 m after it.', 'note ok');
  });
  el.chkField.addEventListener('change', function () { showField = el.chkField.checked; });
  el.chkArrows.addEventListener('change', function () { showArrows = el.chkArrows.checked; });

  function frame(now) {
    requestAnimationFrame(frame);
    var realDt = Math.min(0.1, (now - lastNow) / 1000); lastNow = now;
    if (state === 'running') {
      acc += realDt * simSpeed; var steps = Math.floor(acc / DT);
      if (steps > 300) { steps = 300; acc = 300 * DT; } else acc -= steps * DT;
      for (var k = 0; k < steps && state === 'running'; k++) stepPhysics();
    }
    syncScene(); updatePanels(); drawGraph();
    if (sceneOK) { controls.update(); renderer.render(scene, camera); }
  }
  initScene(); buildCoils(params.nCoils, false); updateSpacing(); updateBNote(); updateButtons(); updatePanels();
  requestAnimationFrame(function (t0) { lastNow = t0; requestAnimationFrame(frame); });
})();

</script>
</body>
</html>
```