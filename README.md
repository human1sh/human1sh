# Himanshu Abhay Bhisikar

**Physicist · Earth Observation · Radar & Spectral Sensing · Scientific ML · Sensor Integrity**  
BS-MS Physics (IISER Pune) · ex-IIA, IUCAA & IIT Indore · Geospatial & EO Consultant (Municipal Corporation · India, Oct 2026 – Present).  
I formulate sensing problems from the physics, test them without spatial or temporal leakage, quantify uncertainty, and release reproducible code. Open to **Applied Scientist** and **Research Scientist** roles across Bengaluru, Pune, Mumbai, Hyderabad, and Delhi-NCR.

[Portfolio](https://human1sh.github.io/?ref=github) · [CV (PDF)](https://human1sh.github.io/assets/Himanshu_Bhisikar_CV.pdf?v=20261228c) · [LinkedIn](https://www.linkedin.com/in/human1sh/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=XubJ6pIAAAAJ) · [Hugging Face](https://huggingface.co/human1sh)

> **Recovering physical information from complex satellite & sensor measurements.**  
> *Optical EO & GeoFMs · SAR/InSAR · Hyperspectral Imaging · Scientific ML · Sensor Cal/Val*

---

## 01 · Earth Observation & Geospatial Intelligence
*Calibrate · Adapt · Monitor — optical GeoFMs, geometry, and L-band InSAR.*

| Project | Problem | Key Evidence | Provenance |
|---|---|---|---|
| [**VISTAR** ★](https://human1sh.github.io/projects/vistar/?ref=github) | VHR sensor physics, non-integer `PAN↔MX` alignment & unrolled Bayesian pansharpening (`Cartosat-2E/3`) | MTF/ringing, Wiener TDI destripe (`1.53× → 1.11×`, `0.0000%` drift), `2.67:1/3.93:1` boresight; C2E `ERGAS 7.755` / `Q2n 0.917`; `0.024%` 0-shot C3 drift (`GLP Q2n 0.825`); `~1,508 ha` Kurnool PV audit; `177 KB` ONNX (`21.3 ms`) | Real ISRO EO + CI (`14/14`) |
| [**SHVAAS**](https://human1sh.github.io/projects/shvaas/?ref=github) | Live NASA–ISRO NISAR L-band InSAR vs. MintPy 1.6.4 & coherence change | `<25 MB` HTTP Range vs. `55+ GB`; `−39.3%` RMS Langtang, `+7.9%` Joshimath, `+6.9%` Delhi; `UNR/NGL` GNSS audit; `LISS-4` cueing (`91.0%` saved); C++17 Kalman `34.2×–149.3×` | Real NISAR · GNSS Audit |

## 02 · Radar, Spectral & Maritime Intelligence
*Detect · Unmix · Triage — maritime SAR and airborne hyperspectral.*

| Project | Problem | Key Evidence | Provenance |
|---|---|---|---|
| [**RADAR-HSI** ★](https://human1sh.github.io/projects/radar-hsi/?ref=github) | Dual-pol SAR maritime detection, AIS triage & tip-and-cue | `xView3-SAR` 5-swath F1 `0.549` (`n=293`, `0.92 FA/100 km²`); `EOS-04` + `LISS-4` (`99.0%` area saved); `350K`-track SQLite (`174.8K/s`); C++17 CFAR (`89.7×`) | External GT + Prototype |
| [**VARNA**](https://human1sh.github.io/projects/varna/?ref=github) | Hyperspectral unmixing & detection under shadow | 14 US `ABU/HYDICE` scenes (RX AUC `0.9633`, CEM `Pd@1% 0.654`, `8×` cut `0.9117`); Indian `AVIRIS-NG` VNIR+SWIR `ELMM` (RMSE `0.0107`, SAM `2.89°`, `88.5%` shadow MAE↓, `2.64×` C++17) | Real US GT + Synth. Shadow |

## 03 · Scientific ML & Sensor Integrity
*Model · Evaluate · Verify — OOD SciML, Cal/Val, and geolocation QA.*

| Project | Problem | Key Evidence | Provenance |
|---|---|---|---|
| [**TRINETRA** ★](https://human1sh.github.io/projects/trinetra/?ref=github) | Space-to-ground air-quality SciML (`4.68M` CPCB hours) | Matched OOD: `HistGBR` MAE `29.99` vs. `PINN` `31.37`; Hard-Mono `0.00%` wind violations; `90%` conformal bands; `29.5 KB` INT8 ONNX (`0.326 ms`) | Real External GT |
| [**DISHA**](https://human1sh.github.io/projects/disha/?ref=github) | Sovereign ISRO EO Cal/Val, geolocation QA & PNT core | `LISS-3` drift QA (`0.000` FPR, `0.902–0.994` AUC); 2D `CartoDEM` ortho/jitter (`0/1,080` HMI); Indian `RINEX` VTEC (`95.2 TECU`); `53.0 µs` streaming QA; `comma2k19` `0.803 m` RMSE; `7.8 kHz` C++17 | Real ISRO + Injected Fault |

*★ Domain flagship · Unclassified research prototypes and evaluations.*

---

## Archive, Technical Notes & Publications
- **Archive & Foundations:** [LUMEN](https://human1sh.github.io/projects/lumen/?ref=github) · [NETRA](https://human1sh.github.io/projects/netra/?ref=github) · [KINETIC](https://human1sh.github.io/projects/kinetic/?ref=github) · [AUTO-GASP](https://human1sh.github.io/projects/auto-gasp/?ref=github) · [create_UVIT_PSF](https://human1sh.github.io/projects/create-uvit-psf/?ref=github) · [DRISHTI](https://human1sh.github.io/projects/drishti/?ref=github) · [CELL-PINN](https://human1sh.github.io/projects/cell-pinn/?ref=github) · [GUARD](https://human1sh.github.io/projects/guard/?ref=github) · [Gray-Immunity-model](https://human1sh.github.io/projects/gray-immunity-model/?ref=github)
- **Technical Notes:** [14 BS/MS-level derivations](https://human1sh.github.io/notes/?ref=github) covering PSF modelling, Bayesian priors, Kalman filtering, and spatial geometry.
- **Published:** *Epidemiology: Gray immunity model gives qualitatively different predictions*, **Journal of Biosciences** 49, Article 10 (2024) · [DOI](https://doi.org/10.1007/s12038-023-00382-y)
- **Under review (First author):** *A search for compact massive and passive galaxies in the local universe*, submitted to **The Astronomical Journal**
- **Core stack:** Python, PyTorch, JAX, C++17, pybind11, ONNX Runtime, GDAL/Rasterio, HDF5, SQLite WAL, Astropy, Docker, FastAPI, Linux
