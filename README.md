# 🧭 Darb Hail ( درب حائل ) - Desert Navigation Companion

**Darb Hail** is a production-ready, field-tested Flutter application designed specifically for desert explorers and off-road enthusiasts in Saudi Arabia. Starting from the Hail region, it serves as a reliable tactical tool for navigating the open desert, finding local POIs (water wells, valleys, camps), and ensuring safety without relying on cellular networks.

## 🌟 Key Features

*   **🗺️ True Offline Maps:** Powered by `flutter_map_tile_caching` (FMTC). Download predefined regions (like the Northern Region) or draw custom areas. Includes a robust **Download Queue** with pause/resume and background support.
*   **🚙 Field Navigation Dashboard:** A distraction-free driving mode featuring a dynamic compass arrow (Green/Red deviation), massive speed and ETA readouts, and Heading-Up map rotation.
*   **📍 High-Density Local Data:** Renders 3,827+ Saudi villages, towns, and local landmarks using optimized Viewport Culling to maintain 60fps. Features custom Stroke-Text typography for maximum readability over terrain.
*   **🛡️ Safety First:** "Save Car Location" feature with quick-return bearing, "Immersion Mode" (4-second long press) to hide all UI, and Trip Recording with GPX import/export.
*   **🕌 Qibla Dashboard:** A dedicated, scrollable Qibla screen with a high-precision compass dial, speed, and elevation metrics.
*   **🚗 Android Auto Ready:** Includes a MethodChannel bridge for displaying top local landmarks on car head units.

## 🛠️ Tech Stack & Architecture

*   **Framework:** Flutter (Dart)
*   **Map Engine:** `flutter_map` (Raster Tiles) + `latlong2`
*   **Offline Caching:** `flutter_map_tile_caching` (FMTC) + ObjectBox
*   **Local Storage:** SQLite (`sqflite`) + `shared_preferences`
*   **Routing:** OSRM (for paved roads) + Direct Bearing (for off-road "Sida")
*   **Location & Sensors:** `geolocator`, `flutter_compass`, `sensors_plus`
