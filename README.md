# GeoAlerta Bolivia — Geospatial Alluvial Mining & Environmental Alert Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Frontend: React + TypeScript + Vite](https://img.shields.io/badge/Frontend-React%20%7C%20TypeScript%20%7C%20Leaflet-61DAFB.svg)]()
[![Backend: FastAPI + PostgreSQL](https://img.shields.io/badge/Backend-FastAPI%20%7C%20PostgreSQL-009688.svg)]()
[![Remote Sensing: Google Earth Engine](https://img.shields.io/badge/Remote%20Sensing-Sentinel--1%20%26%20Sentinel--2-4285F4.svg)]()

**GeoAlerta Bolivia** is a full-stack geospatial monitoring and environmental prioritization web platform built for the **Gold4Good Hackathon 2026 (Challenge 04 — ORO-4.2)**. It combines precomputed multi-sensor satellite analysis (**Sentinel-2 optical**, **Sentinel-1 SAR radar**, **MERIT Hydro**, **JRC Global Surface Water**, and **ESA WorldCover**) with an interactive **Leaflet 2D/3D** web viewer and a **FastAPI + PostgreSQL** backend for citizen reports, administrative records, and territorial alerts.

---

## Precomputed Multi-Sensor Satellite Overlays (Included Pilot Assets)

| Sentinel-2 Optical Composite (2022 Baseline) | Sentinel-2 Optical Composite (2026) |
| :---: | :---: |
| ![Sentinel-2 2022](public/brand/piloto/s2_2022.webp) | ![Sentinel-2 2026](public/brand/piloto/s2_2026.webp) |

| Water Turbidity Index (`NDTI 2026`) | All-Weather Radar Anomalies (`Sentinel-1 VV SAR`) |
| :---: | :---: |
| ![NDTI Turbidity](public/brand/piloto/ndti_2026.webp) | ![Sentinel-1 SAR](public/brand/piloto/s1_vv_2026.webp) |

---

## System Architecture

```mermaid
flowchart LR
  GEE["Google Earth Engine\n(Sentinel-1 SAR + Sentinel-2 + MERIT Hydro)"] -->|5 km x 5 km National Grid| STATIC["Lightweight GeoJSON & WebP\n(public/brand/)"]
  STATIC --> UI["React + TypeScript + Leaflet 2D/3D\n(Layer Controls, Alerts, Citizen Wizard)"]
  UI <-->|REST API + JWT| API["FastAPI + PostgreSQL\n(Auth, RBAC, Fernet Encryption, Audit)"]
```

---

## Satellite Prioritization Methodology (ORO-4.2)

Evaluated nationally across Bolivia (`[-69.65, -22.90, -57.45, -9.68]`) on a $5\text{ km} \times 5\text{ km}$ grid (`EPSG:3857`):

1. **Fluvial Corridor & Urban Masking**: Restricts detection to alluvial corridors (`MERIT Hydro HAND < 35 m` and `JRC max_extent` within 300 m) while excluding urban areas (`ESA WorldCover != 50`).
2. **Multitemporal Optical Analysis (`COPERNICUS/S2_SR_HARMONIZED`)**: Dry-season median composites (2022 vs. 2026), cloud/shadow masking via `SCL`, bare-soil mining footprint (`NDVI < 0.30`, `BSI > 0.02`, `MNDWI < 0.05`), and water turbidity ($\text{NDTI} = (B_4 - B_3)/(B_4 + B_3)$).
3. **All-Weather SAR Radar (`COPERNICUS/S1_GRD`)**: `IW` mode `VV`-polarized radar detections (`VV > -9 dB`) over muddy riverbeds/water under cloud cover.
4. **Composite Priority Score (`0–100`)**: Combines persistent area, new expansion (2022→2026), turbidity, and SAR density into the top-120 national priority polygons.

---

## Local Development

```bash
# Frontend (React + Vite + TypeScript)
npm install
npm run dev
npm test
npm run build

# Backend (FastAPI + PostgreSQL — configure backend/.env with DATABASE_URL, JWT_SECRET, CONTACT_ENCRYPTION_KEY)
cd backend
pip install -r requirements.txt -r requirements-dev.txt
uvicorn main:app --reload
pytest
```

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for backend schema and environment configuration details.

---

## Credits & License

Built collaboratively during **Gold4Good Hackathon 2026** (originally developed alongside team repository [`deiivid-88/geoalerta-bolivia`](https://github.com/deiivid-88/geoalerta-bolivia)). Licensed under the [MIT License](LICENSE).
