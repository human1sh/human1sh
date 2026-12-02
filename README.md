# Himanshu Abhay Bhisikar

**Scientific ML & Multi-Sensor Computer Vision Researcher** · BS-MS Physics ([IISER Pune](https://www.iiserpune.ac.in/)) · Ex-[IIA Bengaluru](https://www.iiap.res.in/), [IUCAA Pune](https://www.iucaa.in/), [IIT Indore](https://www.iiti.ac.in/)

[![Portfolio](https://img.shields.io/badge/Portfolio-human1sh.github.io-1a43b0?style=flat-square)](https://human1sh.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-human1sh-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/human1sh/)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-H.A._Bhisikar-4285F4?style=flat-square&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?hl=en&user=XubJ6pIAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--9477--1057-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-9477-1057)

I build multi-sensor computer vision and physics-constrained ML pipelines whose outputs stay physically trustworthy in production. After 4+ years working with space-telescope data—where sharpening an image while corrupting its flux breaks the measurement—I carry that discipline into **Earth observation, maritime defence, energy digital twins, and autonomous perception**.

---

## Flagship Repositories (Real Data · Leak-Free Validation · Productionized)

| Project | Domain | Architecture & Physics | Verified Highlights |
| :--- | :--- | :--- | :--- |
| **[RADAR-HSI](https://github.com/human1sh/RADAR-HSI)** | Maritime Defence & EO | ISRO EOS-04 Dual-Pol SAR + EOS-06 10-band VNIR, `DualPolVesselCNN`, Bragg Gate, `MaritimeSpectralTransformer` | Mumbai (`3,255 km²`) + zero-shot Andaman (`2,474 km²`); **100% precision**, **0.9685 ROC-AUC**, `16/16` pytest |
| **[CELL-PINN](https://github.com/human1sh/CELL-PINN)** | Energy & Aerospace Digital Twin | Arrhenius + two-mechanism SEI/LAM backbone + autograd monotonicity penalty (NASA Ames PCoE 18650 fleet) | **~4× lower 80% EOL error** vs HistGBR, **0.00%** unseen-cell violations, **4.81× C++17 ONNX** speedup (`0.101 ms`), Docker + FastAPI + CI |
| **[DRISHTI](https://github.com/human1sh/DRISHTI)** | Space & 3D Autonomy | Lommel-Seeliger photometry + Shape-from-Shading + 64.7K solar-frame U-Net + slope-constrained A* (Chandrayaan-2 OHRC) | **+31.2% Crater F1** under 81% shadows, **3.5% ECE**, **46–68%** A* hazard cut at **31 FPS** ONNX CPU |
| **[VISTAR](https://github.com/human1sh/VISTAR)** | Societal EO & Detection | 2D FFT co-registration (56 m fix) + leak-free YOLOv8n vs NDWI/NDVI (ISRO Cartosat-3 MX 1.1 m) | **1.62× AP@50**, **4.1× fewer false alarms**, audited **281 Indian ponds** via ONNX |
| **[KINETIC](https://github.com/human1sh/KINETIC)** | Computational Imaging | Physics-unrolled Tri-Band (GALEX + SDSS) SPADE super-res with Poisson KL & flux-conservation losses | **36.17 dB** Wald PSNR, **0.366%** global flux error, D4 uncertainty, **141.8 ms** INT8 ONNX |

### Astrophysics & Scientific Open Source
- **[AUTO-GASP](https://github.com/human1sh/AUTO-GASP):** Batch `SExtractor` + `GALFIT` 2D PSF-convolved Sérsic decomposition pipeline (backing first-author *The Astronomical Journal* manuscript under review).
- **[create_UVIT_PSF](https://github.com/human1sh/create_UVIT_PSF):** Automated Gaia DR3 field-star PSF modeling for AstroSat/UVIT and DECaLS homogenization.
- **[Gray-Immunity-model](https://github.com/human1sh/Gray-Immunity-model):** Vectorized stochastic simulator backing *Journal of Biosciences* 49:10 (2024).

---

## Core Stack
- **Languages:** Python, C/C++17, Bash, SQL / TAP-ADQL, Fortran
- **CV & Scientific ML:** PyTorch, JAX, TensorFlow, scikit-learn, OpenCV, scikit-image, YOLOv8, PINNs, Transformers, Uncertainty Quantification
- **EO & Astronomy:** GDAL, Rasterio, GeoPandas, Astropy, photutils, SExtractor, GALFIT, FAST++, EAZY
- **Production & CI:** ONNX Runtime (C++17 / FP32 / INT8), Docker, FastAPI, GitHub Actions CI, pytest, Linux

---

**Portfolio:** [human1sh.github.io](https://human1sh.github.io/) · **Email:** [himanshubhisikar@gmail.com](mailto:himanshubhisikar@gmail.com)
