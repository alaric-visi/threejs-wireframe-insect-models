# Three.js Wireframe Arthropod Models (Aether Collection)

A collection of **7 self-contained, zero-build, procedurally generated 3D wireframe arthropod visualizations** (5 insects and 2 arachnids) built with **Three.js r128**. Every specimen is authored as a single standalone HTML file with no external mesh assets, textures, or build pipeline—all anatomical structures (compound eye ommatidia, wing venation, hair/bristle fields, articulated limb chains, mouthparts, and micro-environments) are synthesized mathematically at runtime from deterministic seeded primitives.

---

## Specimen Overview

| Specimen | File | Taxonomy | Lines | Cycle | Environment | Signature Technical Features |
| :--- | :--- | :--- | ---: | ---: | :--- | :--- |
| **Bumble Bee** | [`bumblebee.html`](./bumblebee.html) | Insecta · Hymenoptera | 810 | 18 s | Free hover | 1,000-facet Fibonacci eyes, corbicula + swelling pollen load, hooked fore/hind wings w/ hamuli & motion-blur ghosts, retractable barbed sting |
| **Butterfly** | [`butterfly.html`](./butterfly.html) | Insecta · Lepidoptera | 825 | 20 s | Flight / perch | Vertex-colored concentric scale contours, closed discal-cell venation, torus eyespots & lunules, dynamic per-frame unrolling proboscis |
| **Fly** | [`fly.html`](./fly.html) | Insecta · Diptera* | 922 | 20 s | Free hover | 1,100-facet eyes, sponging labellum w/ pseudotracheae, 4 veined iridescent wings w/ buzz-gated motion-blur ghosts, foreleg grooming cycle |
| **Locust** | [`locust.html`](./locust.html) | Insecta · Orthoptera | 983 | 16 s | Scrolling soil & grass | 16-step bisection IK, parabolic leap w/ scrolling terrain, herringbone hind femora, dynamic accordion-pleated hindwing fans, tympanum |
| **Mosquito** | [`mosquito.html`](./mosquito.html) | Insecta · Diptera | 837 | 18 s | Free hover | Plumose whorl antennae, sliding serrated stylets, antiphase halteres, blood-meal abdominal swelling, Gaussian evasive flight jinks |
| **Scorpion** | [`scorpion.html`](./scorpion.html) | Arachnida · Scorpiones | 827 | 16 s | Rippled desert sand & rocks | 16-step bisection IK, 7-tergite mesosoma, ventral pectines, 6-joint tail w/ stepped-tube hooked aculeus & venom bead, threat strike |
| **Spider** | [`spider.html`](./spider.html) | Arachnida · Araneae | 908 | 18 s | Dew-beaded orb/sheet web | 16-step bisection IK, 8 eyes w/ icosahedral lenses, 6 spinnerets w/ real-time quadratic-Bézier dragline, coiled male embolus, threat display |

> \*Note on taxonomy: The repository title refers informally to "insects"; scientifically, **Scorpion** and **Spider** belong to class **Arachnida** (8 legs, 2 tagmata, chelicerae/pedipalps). Also, `fly.html` is built with **four wings** (forewings + hindwings) and no halteres, whereas true Diptera have two wings plus halteres (as modelled in `mosquito.html`). So it is a stylised fly rather than a strict dipteran.

---

## Shared Technical Architecture

All seven files share a cohesive procedural graphics engine and visual language:

### 1. Dual-Canvas Layered Rendering & Theme Synchronization
- **Background Layer (`#bgCanvas`, `z-index: 1`)**: A 2D `<canvas>` tiled into `8 × 8 px` cells (`pixelSize = 8`). Each cell advances its brightness at a randomized rate (`0.001..0.004`) and wraps at `0.4`, indexing into a 49-step precomputed dark-cyan LUT (`RAMP_STEPS = 48`, `rgb(floor(b*10), floor(b*30), floor(b*50))`). To keep CPU overhead low, it redraws on every alternate frame (`(bgFrame++ & 1) === 0`).
- **3D WebGL Layer (`#animationCanvas`, `z-index: 2`)**: `THREE.WebGLRenderer({ antialias: true, alpha: true })` with device pixel ratio clamped to `Math.min(window.devicePixelRatio, 2)`.
- **Color Palette (`colors`)**:
  - `primary`: `0x4db8d4` (cyan)
  - `mid`: `0x2a7f99` (deep teal)
  - `dark1`: `0x0d2a3a` (dark slate; `0xcccccc` in light mode)
  - `dark3`: `0x000000` (scene background; `0xffffff` in light mode)
  - `light`: `0xaee8f5` (ice-cyan highlights)
- **Iframe Theme Sync (`syncTheme`)**: Inspects `window.parent.document.documentElement.classList.contains('dark')` and attaches a `MutationObserver` on `['class']` to mirror host light/dark mode toggles. *(Note: when opened directly in a standalone browser tab rather than inside a dark-classed host document, `window.parent === window`, so `classList.contains('dark')` evaluates to `false` and switches the canvas background to `#ffffff`.)*

### 2. Deterministic Procedural Generation & Material Caching
- **Seeded PRNG**: Every file initializes `mulberry32(20261128)` so stochastic hair fields, wing crossveins, granules, pebbles, web spokes, and dew drops are bit-for-bit reproducible across reloads.
- **Material Caching**: Because `THREE.MeshBasicMaterial({ wireframe: true })` and `THREE.LineBasicMaterial` are unlit, materials are memoized in `matCache` (keyed by hex color) and `lineCache` (keyed by `color:opacity`), with `scorpion.html` adding `pointCache` for `PointsMaterial`.

### 3. Procedural Geometry Toolkit
- **Quadratic Bézier Lathed Segments (`limb`)**: Every limb, antenna, abdomen, and tail segment is generated via `THREE.LatheGeometry` from 9 samples of a scalar quadratic Bézier radius profile `qb(r0, rm, r1, u) = (1-u)²·r0 + 2u(1-u)·rm + u²·r1`, rotated `-π/2` about Z so segments extend along local `+X`.
- **Articulated Chains (`buildChain`)**: Constructs nested `THREE.Group` hierarchies where joint `i` is positioned at `x = defs[i-1].len` of joint `i-1`, pitches via `rotation.z`, and optionally carries spherical knuckles (`SphereGeometry(r, 8, 6)`), randomized hairs (`limbHairs`), ordered ventral/dorsal spines, torus rings, carinae, or custom `extra(joint, def)` attachments.
- **Coordinate & Spoke Convention**: All models face `+Z` (head anterior), `+Y` dorsal, `±X` lateral. Radial leg/appendage attachment yaw is computed by `yawFor(side, fanAngle) = side > 0 ? fanAngle - π/2 : -(π/2 + fanAngle)`.
- **Analytical Ellipsoid Projection**: `ellRay(R, d)` intersects a ray `d` with ellipsoid radii `R`; `ellNormal(R, p)` computes the exact outward gradient normal; `ellLine` / `surfLine` projects polylines onto lifted shells (`1.01–1.015×`); `hairField` rejection-samples `randUnit()` against anatomical masks to distribute oriented setae.
- **Fibonacci-Lattice Compound Eyes**: Used across all 5 insects—generates `N` golden-angle points (`golden = π(3 - √5)`) on the unit sphere, culls to the outward eye cap (`n·out >= threshold`), projects onto the eye ellipsoid, constructs a tangent basis `(t1, t2)`, and emits hexagonal ommatidium outlines of radius `sqrt(4π·avgR² / N) * 0.56`.
- **1-DOF Bisection Ground IK (`solveFemur`)**: Used by the three grounded models (`locust.html`, `scorpion.html`, `spider.html`). Performs 16 iterations of binary search over femur pitch angle `a[2]` using analytical 2D forward kinematics (`footReach`) to plant each tarsus tip onto `GROUND_Y` / `WEB_Y`, compensating for body heave and pitch in real time.

### 4. Responsive Camera & Inertial Pointer Control
- **Responsive Framing**: `updateCamera()` sets FOV by viewport width (`w < 480 ? 55 : w < 768 ? 50 : 45`) and computes `camDist` from `tan(fov / 2)` and aspect ratio so the entire specimen fits portrait and landscape viewports without clipping.
- **Pointer Interaction**: Unified `pointerdown`/`pointermove`/`pointerup`/`pointercancel` handlers drive horizontal spin velocity (`spinVel = dx * 0.006`, damped by `0.95`/frame) and elevation pitch (`dy * 0.004`, clamped per model and eased back toward default elevation by `0.97`/frame).

---

## Detailed Specimen Analysis

---

### 1. Bumble Bee — [`bumblebee.html`](./bumblebee.html)

![Bumble Bee wireframe model](screenshots/bumblebee.png)

- **Title**: `Aether — Bumble Bee` · **Length**: 810 lines · **Cycle**: 18 s
- **Camera**: `camEl = 0.3`, `camDist ∈ [4.8, 10]`, `lookAt(0, -0.05, 0)`, auto-spin `0.0003 rad/ms`, pitch clamp `[-0.4, 0.6]`

#### Anatomical & Procedural Construction
- **Head (`R_HEAD = (0.24, 0.25, 0.19)`)**:
  - **Compound Eyes (`R_EYE = (0.09, 0.2, 0.13)`)**: `N = 1000` Fibonacci lattice facets over outward cap (`n·out >= 0.05`).
  - **Ocelli & Face**: 3 dorsal simple eyes with oriented `surfaceRing` sockets, elliptical clypeus outline, 420 dark facial hairs (`n.y < 0.6`) and 160 pale crown tuft hairs (`n.y >= 0.6`).
  - **Geniculate (Elbowed) Antennae**: 12 segments—long scape (`len 0.22`, `angle 1.05`), sharply hinged pedicel elbow (`len 0.05`, `angle -1.55`), and 10 banded flagellomeres (`len 0.052`).
  - **Mouthparts**: Labrum, paired toothed mandibles (4 teeth each), folding **proboscis** (8-joint chain: galea/prementum sheath + 6 hairy glossa segments + spoon-like **flabellum** tip), flanked by paired 2-segment labial palps.
- **Thorax (`R = (0.4, 0.42, 0.44)`)**:
  - Scutum and scutellum ridges beneath three density-banded `hairField` coats mimicking bumble bee coloration: pale anterior collar (900 hairs, `z > 0.32`), dark central band (1,100 hairs), pale posterior band (550 hairs, `z <= -0.5`). Paired tegulae over wing bases.
- **Abdomen (6 articulated segments)**:
  - Lathed tergite segments (`radii = [0.33, 0.42, 0.44, 0.4, 0.3, 0.16]`) with overlapping `TorusGeometry` rims, color-banded pile (`BANDS`), and bilateral flank spiracles.
  - **Retractable Sting**: Housed inside segment 6—tapered lancet (`len 0.2`), 6 pairs of backward-facing barbs, and paired sheath lobes.
- **Legs (3 pairs, 9 segments each)**:
  - Coxa, trochanter, femur, tibia, basitarsus, and 4 tarsomeres ending in paired `QuadraticBezierCurve3` `TubeGeometry` claws and a central **arolium** pad.
  - **Hind Leg Specializations**: Flattened hind tibia (**corbicula** / pollen basket) with 26 ordered curved fringe bristles and a faceted `IcosahedronGeometry(0.075, 2)` **pollen load** whose scale grows dynamically during foraging; hind basitarsus carries 10 pollen-comb spines; fore basitarsus includes an antenna-cleaner notch ring.
- **Wings (4 wings: coupled fore + hind pairs)**:
  - Indexed `28 × 7` wireframe membrane (`opacity 0.14`, iridescence lerping `light ↔ primary`), `TubeGeometry` costa, and anatomically accurate basal hymenopteran venation (Sc+R, marginal cell, 3 submarginal crossveins, hatched pterostigma, M, Cu, anal) plus 160 outer-membrane microtrichia.
  - **Hamuli**: 14 tiny bent hooks along each hindwing's leading edge (`u = 0.42..0.58`) coupling forewing and hindwing into a single beating surface.
  - **Motion-Blur Ghosts**: 2 simplified ghost clones per wing lagged by `k * 10 ms` (`k = 1, 2`) at opacities `[0.06, 0.28]` and `[0.03, 0.14]`.

#### Behavioral State Machine (18 s)
- **Hover (default)**: Deep vertical bob (`sin(0.0022t) * 0.08`), continuous coupled wingbeat at `0.06 rad/ms` with pitch rotation `0.45 * cos(ph)`, abdominal respiratory pumping (`sin(0.005t - i*0.5)`).
- **Forage (`3.5–10.5 s`)**: Nose dips (`+0.1 rad`), proboscis unfolds (`+1.15 rad`) and laps (`sin(0.012t)`), forelegs reach forward (`+0.35 rad`), and hind-leg pollen loads swell smoothly (`load` window `4–17.8 s`).
- **Alert (`12.0–15.6 s`)**: Body shudders in roll, mandibles flare (`+0.35 rad`), abdomen curls ventrally, and the barbed sting slides out (`+0.14` units with jitter).

---

### 2. Butterfly — [`butterfly.html`](./butterfly.html)

![Butterfly wireframe model](screenshots/butterfly.png)

- **Title**: `Aether — Butterfly` · **Length**: 825 lines · **Cycle**: 20 s
- **Camera**: `camEl = 0.42`, `camDist ∈ [5, 11]`, dynamic framing during perch (`d *= 1 + perch * 0.12`, `y += perch * 0.5`, `lookAt(0, 0.25 + perch * 0.75, 0)`), pitch clamp `[-0.4, 0.7]`

#### Anatomical & Procedural Construction
- **Wings (4 broad swallowtail-style wings)**:
  - **Outlines**: Scalloped forewing (`160` spaced points via cubic/quadratic Béziers) and tailed hindwing (`150` points with an elongated M3 swallowtail lobe).
  - **Scale Pattern Grid**: 30 concentric scaled contour rings + radial scale lines with per-vertex colors computed by `wingPattern(fore, s, x, y)` (dark wing base, postdiscal pale band, dark submarginal band, cyan margin).
  - **Venation**: Closed discal cell (upper, lower, discocellular) + radiating `CatmullRomCurve3` veins (`R1–R5`, `M1–M3`, `Cu1–Cu2`, `2A` on forewing; `Sc+R1`, `Rs`, `M1–M3`, `Cu1–Cu2`, `2A` on hindwing) snapped exactly to the nearest margin vertex, plus a `TubeGeometry` costa.
  - **Ornamentation**: Pale **marginal lunules** drawn between adjacent vein endpoints, a **checkered cilia fringe** (vertex-colored alternating `light`/`mid`), 4 concentric-torus **eyespots** per side (4 tori + circular pupil + crescent specular highlight), and 90 basal wing hairs + 40 tegulae scale tufts per side.
- **Head (`R_HEAD = (0.11, 0.11, 0.1)`)**:
  - **Compound Eyes (`R_EYE = (0.075, 0.09, 0.085)`)**: `N = 700` Fibonacci lattice facets.
  - **Clubbed Antennae**: 24 alternating-color segments (`len 0.034`) swelling into a distal club across segments 18–23.
  - **Dynamic Coiled Proboscis**: `PROB_N = 70` vertices (`PROB_LEN = 0.75`) shared across two offset `THREE.Line` instances (representing the two interlocked galeae). Recomputed in-place every frame via curvature integration (`th -= coil * (0.03 + i * 0.0042)`) to unroll smoothly from a tight watch-spring spiral into an undulating nectar probe.
  - **Labial Palps**: Paired 3-segment hairy upturned palps flanking the proboscis.
- **Thorax & Abdomen**:
  - Thorax (`R = (0.14, 0.14, 0.22)`) with 760 dorsal/ventral hairs and paired **patagia** collar lappets.
  - 7-segment slender abdomen (`len 0.16`, `r = 0.075..0.045`) with intersegmental rings, pale lateral scale stripes, 40 hairs/segment, and paired terminal claspers.
- **Legs (3 pairs, 9 segments each)**:
  - Slender legs with tibial/tarsal spines and paired Bézier claws that interpolate between `LEG_TUCK` (aerodynamic flight posture) and `LEG_PERCH` (gripping stance).

#### Behavioral State Machine (20 s)
- **Flapping Flight (`0–6.4 s`, `9.0–12.0 s`)**: Slow, deep sinusoidal wingbeat (`beat = 0.0055t`, forewing amplitude `0.85 rad`, hindwing lagged `-0.35 rad`), coupled vertical lift bob, forward downstroke sweep, wing pitch twist, and counter-flexing abdomen.
- **Glide (`6.4–9.0 s`)**: Wings lock at `+0.32 rad` dihedral with subtle thermal shimmer.
- **Perch & Bask (`12.0–19.6 s`)**: Camera lifts to frame the closed upright wings (`1.48 rad`) which slowly bask open and shut (`sin²(0.0011t)`), legs extend to `LEG_PERCH`, and between `13.5–18.5 s` (`probe`) the proboscis uncoils (`coil = 1 - probe * 0.92`) and probes.

---

### 3. Fly — [`fly.html`](./fly.html)

![Fly wireframe model](screenshots/fly.png)

- **Title**: `Aether — Fly` · **Length**: 922 lines · **Cycle**: 20 s
- **Camera**: `camEl = 0.38`, `camDist ∈ [4.8, 10]`, `lookAt(0, -0.05, 0)`, pitch clamp `[-0.4, 0.6]`

#### Anatomical & Procedural Construction
- **Head (`R_HEAD = (0.17, 0.18, 0.15)`)**:
  - **Compound Eyes (`R_EYE = (0.13, 0.165, 0.145)`)**: Highest facet count in the collection at **`N = 1100`** Fibonacci ommatidia per eye.
  - **Sutures & Ocelli**: Frontal suture, ptilinal arc, clypeus loop, 3 dorsal ocelli with `surfaceRing` sockets, 10 vertical bristles, and 160 hairs.
  - **Antennae**: 18 segments (scape, banded pedicel, 16 flagellomeres).
  - **Sponging Proboscis**: 3-joint articulated chain (rostrum, banded haustellum, labellum) terminating in **2 sponge lobes**, each ribbed with **9 pseudotracheae** channels, flanked by paired 2-segment maxillary palps.
- **Thorax (4 distinct sub-structures)**:
  - Separate prothorax, main mesothorax (`R = (0.28, 0.3, 0.34)`), dorsal scutellum (with 4 marginal bristles), metathorax, and ventral sternal plate.
  - Mesothorax features median, transverse, and notopleural sutures, paired dorsal vittae stripes, **20 macrochaetae** in 4 longitudinal rows, 420 hairs, and paired thoracic spiracles.
- **Abdomen (10 segments + cerci)**:
  - 10 tapering segments (`len 0.27`) with intersegmental rings, 16 posterior setae/segment, dorsal median line, paired dorsal spots, lateral spiracles (segments 0–7), pleural folds, and paired **12-segment cerci** filaments.
- **Legs (3 pairs, 9 segments each)**:
  - Heavy chaetotaxy (34 femoral + 28 tibial hairs, ventral & dorsal spines, paired tibial apical spurs).
  - **Pretarsus (`addFoot`)**: Paired curved claws, paired **pulvilli** adhesive pads, and a central **empodium** bristle.
- **Wings (4 veined wings + buzz-gated motion blur)**:
  - Forewings (`len 1.85`) and hindwings (`len 1.55`, with Gaussian anal lobe), tegulae sclerites, `30 × 7` iridescent membrane (`light ↔ primary`), 9 longitudinal veins, stochastic crossveins (50% retention), 8-line hatched pterostigma, and `TubeGeometry` costa.
  - 2 motion-blur ghost clones per wing lagged by `k * 14 ms` whose opacities scale dynamically with `buzz` (`> 0.02`).

#### Behavioral State Machine (20 s)
- **Idle Tread**: Alternating tripod leg motion (`L1 R2 L3` vs `R1 L2 R3`), scanning head, periodic proboscis dabbing (`sin¹⁰(0.0011t)`), abdominal breathing, and independent cerci waving.
- **Foreleg Grooming (`7.0–12.0 s`)**: Head dips (`+0.28 rad`), proboscis dabs rapidly (`sin(0.012t)`), and the forelegs sweep inward (`-0.45 rad`) to rub together in antiphase (`sin(0.018t + sidePhase)`).
- **Wing-Buzz Warm-Up (`14.0–18.8 s`)**: Body lifts (`+0.14`), shudders in roll, wings sweep forward (`1 - buzz * 0.85`) and beat rapidly (`0.055 rad/ms`) with ghost trails fading in, while legs tuck and hindlegs sweep back.

---

### 4. Locust — [`locust.html`](./locust.html)

![Locust wireframe model](screenshots/locust.png)

- **Title**: `Aether — Locust` · **Length**: 983 lines (largest file) · **Cycle**: 16 s
- **Camera**: `camEl = 0.4`, `camDist ∈ [5.2, 11]`, dynamic vertical tracking during leaps (`camY += h * 0.4`, `lookAt(0, 0.05 + h * 0.6, 0)`), pitch clamp `[-0.35, 0.6]`

#### Anatomical & Procedural Construction
- **Scrolling Environment (`GROUND_Y = -0.52`)**:
  - Circularly faded (`GR = 4.2`) sinusoidal soil ripples, **90 wind-swaying 6-segment grass blades**, and **500 grit points** that wrap seamlessly across a `TILE = 8.4` domain as the locust leaps forward (`JUMP_D = 2.4` per cycle).
- **Head (`R_HEAD = (0.2, 0.28, 0.22)`)**:
  - Hypognathous vertical head with `N = 800` Fibonacci compound eyes, frontal ridge, clypeal suture, fastigium, lateral facial keels, 3 ocelli, and 21-segment filiform antennae.
  - **Chewing Mouthparts**: Labrum, paired mandibles with **4 serrated teeth** each, 5-segment maxillary palps, and 3-segment labial palps.
- **Thorax**:
  - **Pronotum Saddle**: Custom `14 × 22` parametric wireframe hood spanning `[-2.2, 2.2] rad` with a flared posterior lip, `TubeGeometry` median crest, paired lateral carinae, and **3 transverse sulci**, over underlying prothorax and pterothorax ellipsoids with spiracles.
- **Abdomen (9 segments + tympanum + ovipositor)**:
  - 9 segments curling slightly upward at the tip, with dorsal keel, tergite/sternite seams, and spiracles on segments 1–7.
  - **Tympanum**: Bilateral oval auditory organs (torus frame + circular drum membrane) on abdominal segment 1.
  - **Terminalia**: Short paired cerci and **4 hooked ovipositor valves** (2 dorsal, 2 ventral, 2-segment chains).
- **Legs (3 pairs, 7 segments each)**:
  - Fore & mid walking legs carry tibial spines, **euplantulae** tarsal pads, curved claws, and an **arolium** pad.
  - **Saltatorial (Jumping) Hind Legs**: Massive femur (`len 0.98`, `radial 14`) etched with **14 herringbone muscle chevrons** on both flanks, dorsal/ventral keels, and paired knee lobes; `1.0`-unit tibia bearing **2 rows of 10 dorsal spines** and apical spurs.
- **Wings (Tegmina + Accordion-Pleated Hindwing Fans)**:
  - **Tegmina (forewings, `len 1.95`)**: `34 × 6` leathery wireframe grid (`opacity 0.35`), 6 longitudinal veins, dense reticulate crossveins (85% retention), 9 torus maculation spots, and `TubeGeometry` costa.
  - **Hindwing Fans**: `FAN_N = 16` radial ribs × `FAN_S = 10` segments + 7 concentric crossvein arcs + 24 anterior cross-braces. Vertex positions are **rebuilt every frame** from `open ∈ [0, 1]`, introducing alternating accordion pleat offsets `(i % 2 ? 1 : -1) * (1 - oi) * 0.03 * f` when folded.

#### Behavioral State Machine (16 s)
- **Stridulation (`3.6–6.0 s`)**: Hind femora rasp rapidly against the tegmina (`sin(0.055t) * 0.09`).
- **Wing Flick (`6.8 s`)**: Brief Gaussian `bump` tegmina twitch.
- **Crouch & Cock (`8.8–10.6 s`)**: Body drops `-0.11`, pitches forward `-0.12 rad`, hind tibiae cock tighter (`-0.15 rad`), while 16-step `solveFemur` IK keeps all 6 tarsi pinned to the ground.
- **Launch & Parabolic Leap (`10.6–12.0 s`)**: Hind tibiae snap open (`+1.9 rad`), body launches along `h = 4s(1 - s)` (peak height `1.0`), ground scrolls by `s * 2.4`, legs blend from IK to `AIR_FRONT`/`AIR_HIND`, tegmina and pleated hindwing fans unfurl and beat (`0.07 rad/ms`).
- **Landing Impact (`12.1 s`)**: Gaussian compression (`-0.08`) and nose pitch (`+0.06 rad`) as IK re-engages.

---

### 5. Mosquito — [`mosquito.html`](./mosquito.html)

![Mosquito wireframe model](screenshots/mosquito.png)

- **Title**: `Aether — Mosquito` · **Length**: 837 lines · **Cycle**: 18 s
- **Camera**: `camEl = 0.32`, `camDist ∈ [4.8, 10]`, `lookAt(0, 0, 0)`, pitch clamp `[-0.4, 0.6]`

#### Anatomical & Procedural Construction
- **Head (`R_HEAD = (0.13, 0.13, 0.12)`)**:
  - **Compound Eyes (`R_EYE = (0.1, 0.13, 0.12)`)**: `N = 950` Fibonacci lattice facets; no ocelli.
  - **Plumose Antennae**: Enlarged bulbous pedicel (**Johnston's organ**) + 13 flagellomeres, each ringed by a whorl of **18 radiating hairs** tapering from `0.15` to `0.054`.
  - **Piercing-Sucking Proboscis**: 6-segment labium sheath (`total len 1.14`, pale median band, twin **labella** lobes) concealing a **retractable stylet bundle** (central labrum + paired maxillae, each carrying **6 backward-angled saw-tooth serrations**), flanked by paired 5-segment maxillary palps.
- **Thorax (`R = (0.21, 0.27, 0.3)`)**:
  - Arched scutum adorned with an *Aedes*-style dorsal **lyre scale motif**, median stripe, 32 acrostichal/dorsocentral bristles in 4 rows, 260 hairs, **trilobed scutellum** (3 lobes × 3 bristles), postnotum, and thoracic spiracles.
- **Abdomen (8 segments)**:
  - Slender 8-segment chain (`len 0.3`) with intersegmental rings, pale basal scale bands, 34 flat recumbent scales and 14 posterior fringe setae per segment, lateral spiracles, and paired terminal cerci paddles.
- **Legs (3 pairs, 9 slender segments each)**:
  - Elongated femora (`0.58`), tibiae (`0.64`), and 5 banded tarsomeres ending in simple curved claws. Hind legs (`pair === 2`) adopt the characteristic elevated mosquito resting posture (`raised: true`).
- **True Dipteran Flight Apparatus (2 wings + 2 halteres)**:
  - **Narrow Scaled Wings (`len 2.0`, `wid 0.42`)**: `30 × 5` iridescent membrane, dipteran venation (Sc, R1, forked R2+3, R4+5, forked M1+2/M3+4, CuA, anal + 3 crossveins `r`, `r-m`, `m-cu`), bilateral angled **vein scales** every `0.028` along every vein, dense **trailing-edge fringe scales**, `TubeGeometry` costa, and 2 constant-opacity motion-blur ghost clones lagged by `k * 9 ms`.
  - **Halteres**: Paired drumstick gyroscopic balance organs (stalk + capitellum knob) mounted behind the wing roots.

#### Behavioral State Machine (18 s)
- **Continuous Hover & Antiphase Halteres**: High-frequency wingbeat (`0.07 rad/ms`) with halteres oscillating in exact antiphase (`0.25 - 0.7 * sin(0.07t)`), jittery dual-harmonic vertical bob, and slowly undulating raised hind legs.
- **Air-Probing (`4.5–11.0 s`)**: Head and body pitch forward, the labium sheath bows across joints 2–4, and the serrated stylet bundle thrusts outward (`+0.26` units) in a pulsing cycle (`sin(0.009t)`).
- **Blood-Meal Swelling (`6.0–17.5 s`)**: Abdomen swells radially in a sinusoidal bell curve peaking mid-abdomen (`+0.32 * sin(π(i+0.5)/8)`), elongates `+4%`, and droops slightly before subsiding.
- **Evasive Jinks (`13.1 s`, `13.7 s`, `14.5 s`)**: Three sharp Gaussian lateral darts (`body.position.x = jink * 0.35`) coupled with roll banking (`-jink * 0.35`), trailing leg yaw, and asymmetric wing stroke amplitudes.

---

### 6. Scorpion — [`scorpion.html`](./scorpion.html)

![Scorpion wireframe model](screenshots/scorpion.png)

- **Title**: `Aether — Scorpion` · **Length**: 827 lines · **Cycle**: 16 s
- **Camera**: `camEl = 0.5`, `camDist ∈ [5.2, 10.5]`, `lookAt(0, 0.15, 0)`, pitch clamp `[-0.4, 0.55]`

#### Anatomical & Procedural Construction
- **Desert Floor (`GROUND_Y = -0.3`)**:
  - Rippled circular sand grid (`R = 3.4`, vertex-colored radial fade), **34 flattened `IcosahedronGeometry` rocks/pebbles** (5 large, 29 small), and **500 sand grain `Points`**.
- **Prosoma / Carapace (`R_PRO = (0.48, 0.2, 0.56)`)**:
  - Ellipsoidal carapace with median furrow, posterior rim, bilateral superciliary keels, lateral and diagonal carinae, and **160 dorsal granules**.
  - **8 Eyes**: 2 median eyes mounted on a central ocular tubercle with oriented `surfaceRing` sockets, plus 6 lateral eyes (3 per anterolateral corner). Ventral sternum and genital operculum.
- **Chelicerae & Pedipalps (Chelae / Pincers)**:
  - Paired small 3-part chelicerae (`basal + fixed finger + movable finger`) at the anterior margin.
  - Massive 4-segment pedipalp arms (trochanter, femur, patella, flattened **manus** with `sy = 0.72`) adorned with longitudinal **carinae**, granules, and sensory **trichobothria**, terminating in paired 2-segment toothed pincer fingers (17 ordered cutting-edge denticles per finger).
- **Mesosoma (7 tergites + 7 sternites + pectines)**:
  - Soft pleural underbody with wavy lateral folds, 7 overlapping dorsal tergite plates (each with posterior rim, 3 keels, and 26 granules), 7 ventral sternites with book-lung stigmata on plates 3–6, and paired **ventral pectines** (comb-like sensory organs with 14 teeth each).
- **Metasoma (Tail) & Telson (Stinger)**:
  - 5 heavy cylindrical metasomal segments (`lens = [0.26..0.38]`, `radial 12`) each bearing 8 granular carinae, basal torus rings, and hairs, curled forward over the back.
  - **Telson**: Lathed venom vesicle (`radial 14`, 6 gland ridges, subaculear tubercle) tapering into a hooked **aculeus** built from 6 stepped `TubeGeometry` segments along a `CatmullRomCurve3` + a `ConeGeometry` needle tip + a glowing **venom bead** `Points` particle.
- **Walking Legs (4 pairs = 8 legs, 7 segments each)**:
  - Coxa, trochanter, femur, patella, tibia, basitarsus, and tarsus with carinae, trichobothria, ordered ventral spines, paired curved claws, and pedal spurs.

#### Behavioral State Machine (16 s)
- **Prowl / Alternating Tetrapod Gait**: Pulsing walk intensity (`gait`) drives an alternating tetrapod gait with metachronal wave (`phase = ... + pi * 0.35`, `0.0032 rad/ms`); 16-step `solveFemur` IK keeps planted tarsi locked to `GROUND_Y`. Pedipalp pincers execute an asymmetric slow-open / rapid-snap-shut cycle while chelicerae nibble and pectines sweep the sand.
- **Threat Display (`9.0–14.6 s`)**: Walking halts, body rears up (`+0.09`), hind legs brace back, pedipalps spread wide with claws held open (`0.85`), and the venom bead brightens to full opacity.
- **Cock & Venom Strike (`10.6–12.1 s`)**: Tail cocks back (`10.6–11.8 s`), then delivers a sharp Gaussian forward jab (`strike` peaking at `11.95 s`, width `0.14 s`) snapping the telson forward `+0.55 rad`.

---

### 7. Spider — [`spider.html`](./spider.html)

![Spider wireframe model](screenshots/spider.png)

- **Title**: `Aether — Spider` · **Length**: 908 lines · **Cycle**: 18 s
- **Camera**: `camEl = 0.62`, `camDist ∈ [4.2, 8]`, `lookAt(0, -0.15, 0)`, slower auto-spin `0.00018 rad/ms`, pitch clamp `[-0.45, 0.55]`

#### Anatomical & Procedural Construction
- **Dew-Beaded Sheet/Orb Web (`WEB_Y = -0.62`) & Real-Time Dragline**:
  - 30 jittered radial spokes (`R = 2.35`), outer frame, sagging catenary capture spiral (`pitch = 0.068`), 4 concentric hub rings, 6 ascending anchor lines, and twinkling dewdrop `Points` placed on 22% of spiral midpoints.
  - **Dynamic Dragline**: A 25-vertex `THREE.Line` recomputed every frame as a sagging quadratic Bézier curve from the live world-space position of the right posterior spinneret (`draglineTip`) to `DRAG_END = (0.2, -0.62, -2.05)`.
- **Cephalothorax / Prosoma (`R_CEPH = (0.456, 0.336, 0.538)`)**:
  - Ellipsoidal carapace with an `OctahedronGeometry` **fovea**, 12 radial striae, cervical groove, 48-point marginal band, `TubeGeometry` dorsal ridge, 280 swept setae, ventral sternum, and labium.
  - **8 Eyes in 2 Rows**: `AME` (largest, `r = 0.056`), `ALE`, `PME`, `PLE`—each constructed from a spherical eyeball, an `IcosahedronGeometry` anterior lens, and an oriented `surfaceRing` socket, framed by 9 ocular bristles.
- **Pedicel & Abdomen / Opisthosoma (`R_ABD = (0.634, 0.547, 0.878)`)**:
  - `TubeGeometry` pedicel waist with 2 torus rings acting as the abdominal pivot (`abdPivot`).
  - Abdomen shell (`36 × 26`) with 7 stacked dorsal **folium chevrons**, wavy folium outlines, closed cardiac mark, 3 pairs of **sigilla** muscle dimples, ventral epigastric furrow, paired oval **book-lung slits**, 750 short setae, and 70 long dorsal bristles.
  - **6 Spinnerets (3 pairs)**: 2-segment anterior, 1-segment median, and 2-segment posterior pairs mounted postero-ventrally.
- **Chelicerae, Fangs & Male Pedipalps**:
  - Paired chelicerae with basal bosses and inward-folding tapered fangs.
  - Paired 6-segment pedipalps ending in a swollen **cymbium**, spherical **palpal bulb**, and a 41-point, 2-turn helical **coiled embolus**.
- **Walking Legs (4 pairs = 8 legs, 7 segments each)**:
  - Proportional lengths (`Leg I = 1.18×`, `IV = 1.10×`, `II = 1.02×`, `III = 0.92×`): coxa, trochanter, femur, patella, tibia, metatarsus, and tarsus with annulation rings, ventral/dorsal spines, trichobothria, dense **scopula** adhesive hair pads, **3 curved claws** (2 lateral + 1 smaller median), and 12-hair claw tufts.

#### Behavioral State Machine (18 s)
- **Web Treading**: Alternating tetrapod gait (`L1 R2 L3 R4` vs `R1 L2 R3 L4`) with 16-step `solveFemur` IK planting tarsi on `WEB_Y`, subtle vertical web bounce, abdominal breathing (`sin(0.0021t)`), pedicel sway, twitching spinnerets, out-of-phase eye glints, and twinkling dew.
- **Threat Display (`12.0–16.8 s`)**: Cephalothorax rears back (`-0.12 rad`), front legs (Pair I) hoist high (`+0.62` with oscillating sway) and uncurl while Pair II lifts slightly, fangs unfold outward (`-0.65 rad`), and the pedipalps drum rapidly in antiphase (`sin(0.022t)`).

---

## Running Locally

Because each file is a standalone HTML document loading Three.js `r128` from `cdnjs`, no build step or package installation is required.

1. Serve the repository over HTTP (or open any `.html` file directly in a WebGL-capable browser):
   ```bash
   python3 -m http.server 8000
   ```
2. Navigate to `http://localhost:8000/bumblebee.html` (or any of the 7 files).
3. **Dark Mode Note**: The models are styled for a dark backdrop (`#000000`) and automatically mirror `class="dark"` on a parent document's `<html>` element when embedded in an `<iframe>`. When opened directly as a top-level page, `syncTheme()` defaults to a white background unless `class="dark"` is present on `<html>`.
4. **Controls**:
   - **Drag horizontally** to spin the specimen with rotational inertia.
   - **Drag vertically** to tilt camera elevation (smoothly springs back on release).
