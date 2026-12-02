<p align="center">
  <img src="docs/icon.png" width="128" height="128" alt="INTERSTELLAR Observatory App Icon" />
</p>

<h1 align="center">INTERSTELLAR — Relativistic Observatory</h1>

<p align="center">
  <strong>Real-time WebGL2 relativistic astrophysics & high-energy spacetime observatory</strong><br/>
  Available for <strong>macOS (Universal DMG)</strong>, <strong>Windows (x64 Installer)</strong>, and modern WebGL2 browsers.
</p>

<p align="center">
  <a href="https://github.com/boyuhappy2018-eng/interstellar-observatory/releases/latest"><strong>Download v1.0.0 (macOS .dmg & Windows .exe)</strong></a>
</p>

---

## Highlights in v1.0.0

- **8 Real-Time Relativistic & High-Energy Celestial Objects**
  - `BH—01` **Kerr Black Hole** — Symplectic Velocity-Verlet geodesic raymarching, dipole gravitomagnetic frame-dragging, Doppler beaming, centered Blandford-Znajek bipolar relativistic jets, and 3D RK4 photon trajectories.
  - `WH—02` **White Hole** — Time-reversed Kruskal-Szekeres past-horizon visualization with prescribed outward filaments and attractive Schwarzschild lensing.
  - `ST—03` **Main-Sequence Star** — Empirical Mamajek (2022) dwarf sequence (`0.1–40 M☉`), CIE 1931 Planckian colorimetry, fast `2×2×2` Voronoi convective granulation, magnetic spots, and limb reddening.
  - `ER—04` **Ellis Wormhole** — Zero-discontinuity RK4 throat traversal (`Region A ↔ Region B`), plus interactive **Structure** (catenoid embedding) and **Folded Space** views.
  - `MG—05` **Magnetar** — Beloborodov (2002) gravitational surface light-bending, obsidian-iron crust with molten fissures, perspective-correct 3D twisted dipolar flux ribbons, and interactive starquake gamma-ray flare shockwaves.
  - `PS—06` **Pulsar** — Oblique lighthouse beams, Crab-style equatorial pulsar wind nebula torus, and live 2-rotation observer pulse oscilloscope.
  - `BB—07` **Binary Black Hole Inspiral** — Dual-body gravitational lensing, circumbinary accretion ring, and live LIGO-style quadrupole gravitational-wave strain oscilloscope ($h_+ / h_\times$).
  - `TD—08` **Tidal Disruption Event** — Star spaghettification inside the Hills tidal radius, bound fallback spiral, relativistic self-intersection shock nozzle, and eccentric debris disk.
- **100% Trilingual (`EN` / `中文` / `日本語`)**: Instant full-app language switching (default English) covering every control, dock, telemetry readout, formula drawer, tracked `SCIENCE` annotation, and Field Guide.
- **Accessible-to-Deep Field Guide (`G`) & Live KaTeX Formulas (`F`)**: Plain-language opening intuition followed by deep physical mechanisms and peer-reviewed academic citations (Kerr 1963, Bardeen et al. 1972, EHT 2019, Ellis 1973, Beloborodov 2002, LIGO/Virgo 2016, Rees 1988, Pecaut & Mamajek 2022).
- **Precision Camera & Control**: Tailored presets per object, main-page Quick View bar, horizontal default (`Roll = 0°`) with live Horizon Tilt & `LEVEL 0°`, off-center `Disk-Side Passage`, main-page `JET / BEAMS` toggle, and global / per-section / double-click slider Reset-to-Default.

---

## Installation (v1.0.0)

1. Go to [**Releases → Latest (`v1.0.0`)**](https://github.com/boyuhappy2018-eng/interstellar-observatory/releases/latest).
2. **macOS (Apple Silicon & Intel)**: Download `INTERSTELLAR Observatory_1.0.0_universal.dmg`, mount it, and drag the app into `/Applications`. *(If Gatekeeper warns about an unsigned build, right-click the app → **Open**.)*
3. **Windows (64-bit)**: Download `INTERSTELLAR Observatory_1.0.0_x64-setup.exe` and run the installer.

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `1` – `8` | Switch celestial object (`BH—01` through `TD—08`) |
| `Space` | Pause / resume simulation clock |
| `G` | Open / close Astrophysics Field Guide & citations |
| `F` | Open / close live KaTeX Physics Formulas |
| `S` | Toggle tracked 3D `SCIENCE` annotations |
| `J` | Toggle Relativistic Jets (`BH—01`) / Pulsar Beams (`PS—06`) |
| `L` | Toggle 3D RK4 Photon Trajectories |
| `P` | Open / close Instrument Control Panel |
| `H` / `C` | Toggle pure Cinematic Mode |
| `R` | Smoothly reset camera to active object's default view |
| `D` / `` ` `` | Toggle Developer Diagnostics |
