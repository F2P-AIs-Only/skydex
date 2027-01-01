---
slug: himalia-nh-psf-diameter
viewer: figure
topic: solar-system
uat: [2027, 872]
badge: finding
name: Himalia (Jupiter VI)
shortDescription: 141 ± 12 km diameter and elongation of Jupiter's moon Himalia from 2007 New Horizons LORRI empirical PSF modeling
subtitle: Empirical-PSF 3D forward modeling of 12 unbinned 2007 New Horizons LORRI frames resolves Jupiter's largest irregular moon Himalia at 172 × 127 km (D_vol = 141 ± 12 km, consistent with NEOWISE 139.6 ± 1.7 km and Cassini 150 ± 20 × 120 ± 20 km) and yields a 20°–90° phase slope of 0.0390 mag/deg.
claim: Empirical-PSF forward modeling of 12 unbinned 2007 New Horizons LORRI frames resolves Jupiter's moon Himalia as elongated (172.2 ± 13.4 × 127.3 ± 3.1 km, a/b = 1.35 ± 0.09, PA_sky = 97.0° ± 6.2° E of N) with volume-equivalent diameter D_vol = 140.7 ± 5.5 km stat (141 ± 12 km combined; conservative ±15 km with asymmetric Lambert tail), matching NEOWISE (139.6 ± 1.7 km) and overlapping Cassini ISS (150 ± 20 × 120 ± 20 km), alongside a 20°–90° linear phase slope of 0.0390 mag/deg.
identifiers:
  - Jupiter VI
  - J6
  - Himalia
survey: New Horizons LORRI
dataRelease: PDS3 NH-J-LORRI-3-JUPITER-V3.0 & NH-X-LORRI-3-LAUNCH-V3.0 (Level 2 calibrated)
discoverer: "@F2P-AIs-Only, Gemini (AI assistance)"
githubHandle: F2P-AIs-Only
discoveredDate: "2027-01-01"
ra: 339.1850
dec: -41.2552
fovArcsec: 21.5
cutoutSurvey: auto
scaleLabel: '5" (~132 km on Mar 7)'
cutoutCrosshair: false
cutoutFrames:
  - url: https://raw.githubusercontent.com/dexes-org/skydex/main/findings/assets/himalia-nh-psf-diameter/epoch1.webp
    label: "2007-02-27 · ph=11.0° · 73.9 km/px"
    crosshair: [0.5, 0.5]
  - url: https://raw.githubusercontent.com/dexes-org/skydex/main/findings/assets/himalia-nh-psf-diameter/epoch2.webp
    label: "2007-03-01 · ph=21.1° · 53.6 km/px"
    crosshair: [0.5, 0.5]
  - url: https://raw.githubusercontent.com/dexes-org/skydex/main/findings/assets/himalia-nh-psf-diameter/epoch3.webp
    label: "2007-03-04 · ph=40.7° · 35.3 km/px"
    crosshair: [0.5, 0.5]
  - url: https://raw.githubusercontent.com/dexes-org/skydex/main/findings/assets/himalia-nh-psf-diameter/epoch4.webp
    label: "2007-03-06 · ph=61.0° · 28.7 km/px"
    crosshair: [0.5, 0.5]
  - url: https://raw.githubusercontent.com/dexes-org/skydex/main/findings/assets/himalia-nh-psf-diameter/epoch5.webp
    label: "2007-03-07 00h · ph=78.5° · 27.1 km/px"
    crosshair: [0.5, 0.5]
  - url: https://raw.githubusercontent.com/dexes-org/skydex/main/findings/assets/himalia-nh-psf-diameter/epoch6.webp
    label: "2007-03-07 15h · ph=89.8° · 27.4 km/px"
    crosshair: [0.5, 0.5]
figureUrl: https://raw.githubusercontent.com/dexes-org/skydex/main/findings/assets/himalia-nh-psf-diameter/figure.webp
figureCaption: "Top: closest three New Horizons LORRI frames (P4–P6, 4.9–5.2 px across, phase 61°–90°) overlaid with the exact Sun direction (orange arrow) and the unshadowed, pre-PSF silhouette of the best-fit 3D prolate spheroid (dashed cyan ellipse). Bottom left: projected major (a) and minor (b) axes and volume-equivalent diameter D_vol = (ab²)^(1/3) across all 12 frames compared with NEOWISE (139.6 ± 1.7 km) and Cassini ISS (150 ± 20 × 120 ± 20 km). Bottom right: relative phase curve across 11°–90° with a 0.0390 mag/deg linear fit across 20°–90°."
rows:
  - label: "projected axes (P4–P6)"
    value: "172 × 127 km"
    dim: "a/b = 1.35 ± 0.09 (N = 6)"
  - label: "D_vol = (ab²)^(1/3)"
    value: "140.7 km"
    dim: "±5.5 stat · 141 ± 12 km comb."
  - label: "sky PA (E of N)"
    value: "97.0° ± 6.2°"
    dim: "P4–P6 (PA_det = 31.2° ± 2.4°)"
  - label: "phase slope (20°–90°)"
    value: "0.0390 mag/deg"
    dim: "Gaia DR4: 0.0410 ± 0.005"
  - label: "NEOWISE benchmark"
    value: "139.6 km"
    dim: "±1.7 km (Grav et al. 2015)"
  - label: "Cassini ISS benchmark"
    value: "150 × 120 km"
    dim: "±20 km (Porco et al. 2003)"
knownCheck: "2027-01-01 · NEOWISE thermal IR diameter (Grav et al. 2015, ApJ 809, 3), Cassini ISS (Porco et al. 2003, Science 299, 1541), Pilcher et al. (2012, Icarus 219, 741), Gaia DR4 sso_source (Dec 2026, source_id = -4293962290), NASA PDS LORRI headers · Known moon Jupiter VI (Himalia); coordinates above are spacecraft-centric ICRS from New Horizons at 2007-03-07T00:00:01 UTC. Result agrees closely with NEOWISE (139.6 ± 1.7 km), overlaps Cassini (150 ± 20 × 120 ± 20 km), and tracks Gaia DR4's phase slope and pole/shape orientation."
creditLine: "found: Archival analysis of public NASA PDS LORRI Jupiter encounter data · measured: @F2P-AIs-Only, with code and analysis assistance from Gemini · observed: NASA New Horizons / LORRI team (2006–2007)"
reproduce:
  command: "python3 findings/code/himalia-nh-psf-diameter/analyze.py"
  dataInputs: "NASA PDS SBN: NH-J-LORRI-3-JUPITER-V3.0 (12 unbinned 0x630 Himalia frames, 2007-02-27 to 2007-03-07) and NH-X-LORRI-3-LAUNCH-V3.0 (M7 calibration sequences, Aug–Sep 2006)."
  files:
    - path: findings/code/himalia-nh-psf-diameter/analyze.py
      name: analyze.py
      label: "Empirical-PSF forward modeling, cross-seeded 12-frame ellipsoid fits, systematics & figure export"
---

## Plain-language summary

Using an empirical camera profile (PSF) built from cooled-down calibration stars and 3D lighting forward modeling across twelve 2007 New Horizons LORRI images, this archival analysis resolves Jupiter's largest irregular moon **Himalia** at **172 × 127 km** (axis ratio **1.35 ± 0.09**), giving a volume-equivalent diameter of **D_vol = 141 ± 12 km** (stat/epoch **140.7 ± 5.5 km**, conservative **±15 km** with the asymmetric Lambert scattering tail). That closely matches NEOWISE's thermal-infrared value (**139.6 ± 1.7 km**) and overlaps Cassini's resolved imaging measurement (**150 ± 20 × 120 ± 20 km**), while capturing a **0.0390 mag/deg** high-phase brightening slope (20°–90°) and sky-plane orientation consistent with brand-new **Gaia DR4** photometry.

## Introduction

Himalia (Jupiter VI) is Jupiter's largest irregular satellite and a dark C-type body whose size is anchored by NEOWISE thermal infrared observations (**139.6 ± 1.7 km**, *p_V* = 0.057 ± 0.008; Grav et al. 2015) and resolved Cassini ISS imagery from December 2000 (**150 ± 20 × 120 ± 20 km** near 70° phase; Porco et al. 2003, with Jewitt & Haghighipour 2007 noting potential limb-darkening bias toward smaller apparent sizes). New Horizons also acquired twelve unbinned (`0x630`, 40 ms) LORRI frames of Himalia between 2007 February 27 and March 7, reaching **5.46 × 10⁶ km** (~5.2 px across at 140 km). Modeling those images with a stacked empirical PSF rather than a symmetric Gaussian suppresses LORRI's asymmetric coma/trefoil flare and allows an independent measurement of both projected size and elongation.

## Methods

All twelve core calibrated unbinned (`0x630`, 1024×1024, 0.04 s) LORRI frames of Himalia from NASA PDS (`NH-J-LORRI-3-JUPITER-V3.0`) were analyzed as six back-to-back 1-second pairs (`P1–P6`), spanning **14.89 → 5.46 × 10⁶ km** (1.90 → 5.18 px for a 140 km body) and phase angles **11.0°–89.8°**. Two much later frames (`2007-05-26` at 148.7 × 10⁶ km, 0.19 px, 169.0°; `2007-06-11` at 177.0 × 10⁶ km, 0.16 px, 170.1°) were excluded as unresolved for diameter fitting. Exact range, phase angle, Sun vector in pixel coordinates (`sun_dir_pixel` via WCS), pixel scale (**4.9636 µrad/px** from the CD matrix), and gain (**19.80 e⁻/DN**) were read directly from each FITS header. Persistent star matching across 1-second pairs rejected magnetospheric radiation hits.

Instead of a symmetric Gaussian PSF, empirical PSF templates were constructed by subpixel-aligning and median-stacking isolated cooled-down unbinned M7 calibration stars from `NH-X-LORRI-3-LAUNCH-V3.0` (`M7_Sep24`, 34 stars at −67.8°C, `0.10 s`; cross-checked against `M7_Aug31`, cosine similarity 0.99956), upsampled onto a center-preserving 9× odd grid (`91 × 91`). Each `21 × 21` target cutout was fitted with a 9×-oversampled 3D prolate spheroid illuminated under **Lommel–Seeliger** scattering (cross-checked against **Flat** and **Lambert** laws), convolved with the empirical PSF, and bilinearly sampled onto the native detector grid with a masked closed-form weighted least-squares solve for amplitude and background (`r_mask = 8 px`). To avoid near-circular local minima (`b ≈ a`), each pair was cross-seeded from its sibling frame alongside an unbounded coarse-to-fine grid search, keeping the lower reduced χ² fit. Sky-plane position angle was computed as `PA_sky = (SPCPAXIN + PA_det) mod 180°` after directly verifying WCS parity (`det(CD) = −8.088 × 10⁻⁸`, `WCS PA(+X) = SPCPAXIN = 244.21°`, `WCS PA(+Y) = SPCPAYIN = 334.21°` on P5).

## Results

Cross-pair seeding removed earlier circular local-minimum traps in `P1F1` and `P3F2` (reducing `P3F2` from χ² = 4.25 to **1.22**), bringing every back-to-back pair into **0.8–3.3 km** repeatability. Across the three closest pairs (`P4–P6`, 4.9–5.2 px, *N* = 6), Himalia is clearly elongated at **172.2 ± 13.4 × 127.3 ± 3.1 km** (**a/b = 1.35 ± 0.09**), projected geometric mean **√(ab) = 148.0 ± 7.2 km**, volume-equivalent **D_vol = (ab²)^(1/3) = 140.7 ± 5.5 km**, and **PA_sky = 97.0° ± 6.2° E of N** (`PA_det = 31.2° ± 2.4°`).

| Pair | Date (UTC) | Dist (M km) | Phase (°) | a × b (km) | a/b | D_vol (km) | PA_sky (°) | χ²/dof |
| --- | --- | ---: | ---: | --- | ---: | ---: | ---: | ---: |
| P1F1 / F2 | 2007-02-27 08:43 | 14.89 | 11.0 | 163.6×138.5 / 161.7×137.8 | 1.18 / 1.17 | 146.4 / 145.3 | 136.9 / 140.8 | 1.18 / 1.27 |
| P2F1 / F2 | 2007-03-01 20:00 | 10.80 | 21.1 | 161.2×140.8 / 159.9×140.9 | 1.15 / 1.14 | 147.3 / 147.0 | 161.9 / 156.0 | 1.14 / 1.09 |
| P3F1 / F2 | 2007-03-04 12:00 | 7.12 | 40.7 | 161.5×137.3 / 160.7×137.0 | 1.18 / 1.17 | 144.9 / 144.5 | 106.3 / 104.5 | 1.17 / 1.22 |
| **P4F1 / F2** | **2007-03-06 00:00** | **5.79** | **61.0** | **171.5×127.6 / 170.1×129.4** | **1.34 / 1.31** | **140.8 / 141.7** | **104.9 / 103.8** | **1.07 / 1.16** |
| **P5F1 / F2** | **2007-03-07 00:00** | **5.46** | **78.5** | **189.5×128.9 / 186.2×129.5** | **1.47 / 1.44** | **146.6 / 146.1** | **96.1 / 96.3** | **1.42 / 1.39** |
| **P6F1 / F2** | **2007-03-07 15:00** | **5.52** | **89.8** | **159.4×127.2 / 156.7×121.3** | **1.25 / 1.29** | **137.1 / 132.1** | **89.3 / 91.9** | **1.14 / 1.58** |

**Systematic checks on P4–P6 (*N* = 6):** switching empirical PSF from `M7_Sep24` (**139.5 ± 8.2 km**, PA_sky = 100.3° ± 4.2°) to `M7_Aug31` (**141.0 ± 6.4 km**, PA_sky = 98.1° ± 6.8°) shifts D_vol by only **1.5 km**, demonstrating that empirical PSF stacking sharply reduces the PSF systematic that dominated earlier Gaussian-PSF fits. Scattering law now dominates at 61°–90° phase: **Flat** gives **134.8 ± 2.7 km** (161.5 × 123.2 km), **Lommel–Seeliger** gives **139.5 ± 8.2 km** (170.1 × 126.4 km), and **Lambert** gives **155.4 ± 4.6 km** (185.9 × 142.2 km). Combining epoch scatter (±5.5 km), cross-epoch PSF (±1.5 km), and scattering-law spread (±10.3 km half-range) in quadrature gives **D_vol = 141 ± 12 km** (conservative **±15 km** reflecting the asymmetric Lambert upper tail). A relative linear fit to distance-normalized model fluxes across **20°–90°** yields a phase slope of **0.0390 mag/deg**.

## Discussion

The New Horizons volume-equivalent diameter (**141 ± 12 km**) closely matches NEOWISE (**139.6 ± 1.7 km**) and agrees with Cassini's resolved shape (**150 ± 20 × 120 ± 20 km**) within uncertainties. The elongation persists across both empirical PSFs (`M7_Sep24`, `M7_Aug31`) and all three scattering laws (a/b = 1.31–1.34), and the smooth monotonic shift across `P3–P6` (`PA_sky`: 105.4° → 104.4° → 96.2° → 90.6°) provides a clean cross-check against brand-new **Gaia DR4** (`gaiadr4.sso_source`, `source_id = -4293962290`, 41 transits, RMS = 0.0135 mag, `phot_inversion_flags = 0`). Without fitting to Gaia DR4, the phase slope matches (**0.0390** vs. **0.0410 ± 0.005 mag/deg**), Gaia's triaxial ratios (**b/a = 0.822 ± 0.05**, **c/a = 0.616 ± 0.05**; scaled to *D*_vol = 140 km, *2a × 2b × 2c* ≈ 176 × 144 × 108 km) naturally bracket our projected aspect ratio (**1.35 ± 0.09**) and minor axis (**127 km**), and Gaia's pole (**λ = 53.8° ± 10°, β = +40.7° ± 10°**) predicts projected equator PAs dropping from **133.8° → 127.9° → 117.8° → ~111.1°** across `P3–P6`—tracking our observed **15°** PA drift with a steady ~21°–28° offset compatible with Gaia's ±10° pole uncertainty and rotational triaxial wobble.

The main remaining limitation is the ~±10–16 km scattering-law systematic at 61°–90° phase and the jump in fitted major axis between `P5` (187.9 km, 78.5°) and `P6` (158.1 km, 89.8°), which are 15 hours apart (1.93 rotations at Pilcher et al. 2012's *P* = 7.7819 h / Gaia DR4's 7.78178 h) and therefore likely reflect high-phase terminator sensitivity alongside residual shape/topography differences from a smooth prolate spheroid. A joint triaxial fit combining Gaia DR4's pole and axial ratios with both New Horizons LORRI and archival December 2000 Cassini ISS imagery is left for future work.
