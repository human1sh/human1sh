# Himanshu Abhay Bhisikar

**Physicist working across Earth observation, sensor intelligence, and Scientific ML.**  
BS-MS Physics (IISER Pune) · ex-IIA, IUCAA, IIT Indore · Geospatial & EO Consultant (Municipal Corporation · India).  
I formulate sensing problems from the physics, test them without spatial or temporal leakage, quantify uncertainty, and release reproducible code. Open to **Applied Scientist** and **Research Scientist** roles.

[Portfolio](https://human1sh.github.io/) · [CV](https://human1sh.github.io/assets/Himanshu_Bhisikar_CV.pdf?v=20261222) · [LinkedIn](https://www.linkedin.com/in/human1sh/) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=XubJ6pIAAAAJ) · [Hugging Face](https://huggingface.co/human1sh)

> **One foundation. Two mission worlds.**  
> *Remote Sensing · Signal Processing · Physical Modelling · Inverse Problems · Scientific ML*

---

## 01 · Civilian Applications
*Measure · Monitor · Manage — water, deformation, urban light, and air quality.*

| Project | Problem | Key Evidence | Status |
|---|---|---|---|
| [**VISTAR** ★](https://human1sh.github.io/projects/vistar/) | Cartosat-3 water-asset audit + free ISRO LISS-3 / EOS-04 scaling | Fixes 56 m RPC drift (AP@50 `0.1058 → 0.3834`, 44 test ponds); 3-city LISS-3 coverage | Real EO + Self-Audit |
| [**SHVAAS** ★](https://human1sh.github.io/projects/shvaas/) | NISAR L-band InSAR atmospheric delay & coherence change | `−39.3%` RMS vs MintPy on Langtang; `+7.9%` Joshimath, `+6.9%` Delhi (terrain-dependent) | Real NISAR · No GNSS |
| [**LUMEN**](https://human1sh.github.io/projects/lumen/) | Radiance-conserving night-time light cascade (`460 → 24 → 4.8 m`) | `0.000013%` block flux error, `39.1×` road contrast, `6,755` QField segments | Proxy · No 4.8 m GT |
| [**TRINETRA**](https://human1sh.github.io/projects/trinetra/) | Space-to-ground air-quality inference (`4.68M` CPCB hours) | Matched OOD: HistGBR MAE `29.99` beats PINN `31.37`; Hard-Mono PINN `0.00%` violations | Real External GT |

---

## 02 · Defence & Security
*Detect · Interpret · Protect — maritime SAR, spectral intelligence, terrain siting, and resilient PNT.*

| Project | Problem | Key Evidence | Status |
|---|---|---|---|
| [**RADAR-HSI** ★](https://human1sh.github.io/projects/radar-hsi/) | Dual-pol SAR maritime detection & AIS triage | xView3 5-swath F1 `0.549` (`n=293`, `0.92 FA/100 km²`); single-swath F1 `0.450` | External GT |
| [**VARNA** ★](https://human1sh.github.io/projects/varna/) | Hyperspectral target detection & shadow robustness | 14 US scenes: RX AUC `0.9633` (`Pd@1% 0.454`), CEM `0.8814` (`0.654`); `8×` band cut `0.9117`; shadow drop `−0.003` vs `−0.238` | Real US GT + Synthetic Shadow |
| [**NETRA**](https://human1sh.github.io/projects/netra/) | Terrain-aware radar & LWIR sensor siting (`CartoDEM 30 m`) | Ladakh `47.5%`, Arunachal `23.8%` (greedy ties SA `+0.00 pp`); Vizag `59.7%`, Jaisalmer `97.9%` | Real DEM · Sim. Coverage |
| [**DISHA**](https://human1sh.github.io/projects/disha/) | Spoofing-resistant GNSS + IMU navigation | Real `comma2k19`: `1.71 m` clean RMSE (`0.000` FPR); 4-axis CUSUM catches step (`100% TPR`); slow ramp blind spot | Real Replay + Injected Fault |

*★ Featured research · Unclassified research prototypes and simulators.*

---

## Supporting Foundations & Publications
- **Foundations:** [CELL-PINN](https://human1sh.github.io/projects/cell-pinn/) · [DRISHTI](https://human1sh.github.io/projects/drishti/) · [KINETIC](https://human1sh.github.io/projects/kinetic/) · [AUTO-GASP](https://human1sh.github.io/projects/auto-gasp/) · [create_UVIT_PSF](https://human1sh.github.io/projects/create-uvit-psf/) · [Gray-Immunity-model](https://human1sh.github.io/projects/gray-immunity-model/)
- **Published:** *Epidemiology: Gray immunity model gives qualitatively different predictions*, **Journal of Biosciences** 49, Article 10 (2024) · [DOI](https://doi.org/10.1007/s12038-023-00382-y)
- **Under review (First author):** *A search for compact massive and passive galaxies in the local universe*, submitted to **The Astronomical Journal**
- **Core stack:** Python, PyTorch, JAX, C++17, pybind11, ONNX Runtime, GDAL/Rasterio, Astropy, Docker, FastAPI
