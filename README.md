# EcoSync: NASA Space Apps Geospatial Climate Intelligence

[![Year Built](https://img.shields.io/badge/Year%20Built-2025-blue.svg)](#)


Environmental monitoring and planetary data visualization platform developed for the NASA Space Apps Challenge using the MERN stack, Deck.gl geospatial layers, and the NASA POWER API.

```
+-----------------------------------------------------------------------------------------+
|                                    Client Dashboard                                     |
|                                                                                         |
|   +---------------------------------------------------------------------------------+   |
|   | React 18 Single-Page Application (Vite, Tailwind CSS, Lucide Icons)             |   |
|   | Deck.gl Geospatial WebGL Layers, Heatmaps, Hexagonal Terrain Overlays           |   |
|   +----------------------------------------|----------------------------------------+   |
+--------------------------------------------|--------------------------------------------+
                                             |
                                             v
+-----------------------------------------------------------------------------------------+
|                                  Express.js REST API                                    |
|                                                                                         |
|   +-----------------------------------+   +-----------------------------------------+   |
|   | NASA POWER API Ingestion Service  |   | Geospatial Query Engine                 |   |
|   | Solar irradiance, temperature,    |   | GeoJSON boundary slicing,               |   |
|   | precipitation, wind vectors       |   | coordinate bounding boxes               |   |
|   +-----------------+-----------------+   +--------------------+--------------------+   |
|                     |                                          |                        |
|                     +---------------------+--------------------+                        |
|                                           |                                             |
|                                           v                                             |
|   +---------------------------------------------------------------------------------+   |
|   | MongoDB Storage Tier: Station caches, user bookmarks, environmental alerts      |   |
|   +---------------------------------------------------------------------------------+   |
+-----------------------------------------------------------------------------------------+
```

## System Architecture

EcoSync delivers real-time climate situational awareness by fusing satellite telemetry with interactive WebGL visualization. Designed for environmental researchers, agricultural planners, and municipal analysts, the system maps localized weather variables across interactive global coordinate grids.

### Platform Modules

1. NASA POWER API Integration: Fetches daily, monthly, and climatological data parameters directly from NASA Earth Science research satellites, including surface solar irradiance, atmospheric pressure, relative humidity, and thermal variance.

2. Deck.gl WebGL Visualization: Renders high-density planetary datasets using GPU-accelerated Scatterplot, Heatmap, and Hexagon layers capable of handling 100,000+ spatial data points at 60 frames per second.

3. Node.js & Express REST Backend: Aggregates remote satellite responses, normalizes geographic coordinate matrices, and maintains caching policies to minimize satellite API rate consumption.

4. MongoDB Document Store: Persists regional climate monitoring bookmarks, sensor station metadata, and user preference profiles.

## Technical Specifications

| Parameter | Specification |
|---|---|
| Year Built | 2025 |
| Frontend Framework | React 18, Vite, Deck.gl, Mapbox GL JS |
| Backend Runtime | Node.js (v18+) with Express.js |
| Database Engine | MongoDB Community Server / MongoDB Atlas |
| Primary Data Source | NASA POWER (Prediction Of Worldwide Energy Resources) API |
| Coordinate System | WGS84 Geographic Coordinate System |

## Local Installation

```bash
git clone https://github.com/mianjunaid1223/EcoSync.git
cd EcoSync

# Install and start backend
cd server
npm install
npm run dev

# In a separate terminal, install and start frontend
cd ../client
npm install
npm run dev
```
