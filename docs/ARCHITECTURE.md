# GeoAlerta Bolivia — Architecture & Database Design

## Architecture Overview
- **Precomputed Satellite Pipeline (Google Earth Engine)**: Evaluates national 5 km × 5 km alluvial river corridors using Sentinel-2 optical composites (2022 vs. 2026), Sentinel-1 VV SAR radar, MERIT Hydro (`HAND < 35 m`), JRC Global Surface Water, and ESA WorldCover urban exclusion. Exports lightweight GeoJSON & WebP layers served statically from `public/brand/`.
- **Frontend (`src/`)**: React + TypeScript + Tailwind CSS + Leaflet 2D/3D cartographic viewer supporting independent layer toggles, citizen reporting wizard, institutional records, and offline demo provider.
- **Backend (`backend/`)**: FastAPI + PostgreSQL (`001_init.sql`) implementing JWT authentication with token revocation (`revoked_tokens`), bcrypt password hashing, failed-login lockout, Fernet contact encryption, and RBAC routes.

## Environment Variables (`backend/.env`, ignored by Git)
- `DATABASE_URL`: PostgreSQL connection string (`postgresql+psycopg://...`)
- `JWT_SECRET`: High-entropy signing secret (minimum 32 characters)
- `CONTACT_ENCRYPTION_KEY`: Fernet key for encrypting reporter contact metadata
- `CORS_ORIGINS`: Allowed frontend origins
