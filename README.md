# Geo-Analytics Drilldown Application (Flutter)

A scalable Flutter-based hierarchical geo-visualization platform that enables seamless drill-down navigation from **World → Region → Country → State → City**, with synchronized analytical dashboards for structured data exploration and decision support.

---

## 📌 Overview

This application is designed to provide an intuitive and structured geographic data exploration experience. Users begin at a global view and progressively drill down into more detailed geographic levels through single-tap interactions.

Each map level dynamically replaces the previous one while updating a contextual analytics panel in real time.

The system is built to handle real-world GeoJSON datasets, support API-based JSON data integration, and maintain stable rendering across heterogeneous spatial data sources.

---

##  Application Architecture

### Fixed Two-Section Layout

The app operates on a single screen with a consistent layout:

### Top 2/3 – Map View
- Displays a complete, non-scrollable geographic map
- Automatically fits the entire selected region inside the viewport
- Supports hierarchical drill-down navigation
- Handles Polygon and MultiPolygon geometries

### 📊 Bottom 1/3 – Data Panel
- Scrollable analytical dashboard
- Displays contextual metrics, summaries, and charts
- Updates dynamically based on selected geographic region
- Supports bar charts, line charts, and categorical summaries

---

##  Hierarchical Drilldown Flow

### Level 0 – World View
- Displays continents or primary global regions
- Data panel shows global-level statistics

### Level 1 – Region View
- Selecting a region replaces the world map with country boundaries
- Dashboard updates with region-level analytics

### Level 2 – Country View
- Selecting a country loads state/province boundaries
- Data panel displays detailed country statistics

### Level 3 – State View
- Selecting a state loads district/city boundaries (if available)
- Dashboard updates with localized analytics

### Graceful Termination
- Drill-down stops automatically if deeper geographic data is unavailable

---

## Getting Started

> Ensure Flutter SDK is installed  
> https://docs.flutter.dev/get-started/install

---

## 1️⃣ Install Dependencies

From the root directory:

```bash
flutter pub get
