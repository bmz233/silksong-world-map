# Hollow Knight: Silksong — Pharloom Live WebGL2 World Map
# 《空洞骑士：丝之歌》纺络王国实机 Shader 全地图

An offline-capable, zero-server **WebGL2** interactive full-world map of Pharloom built directly from *Hollow Knight: Silksong* scene assets, with real-time shader lighting/LUTs, 4-tier real-time-aligned LODs, Act II / Act III world switching, 29 marker categories, and toggleable in-world NPC / Mob / Boss / Flea models.

🔗 **Live Preview (GitHub Pages)**: https://bmz233.github.io/silksong-world-map/

## Features
- **Live WebGL2 Shader Renderer (`H ≤ 190u`)**: Authentic scene lighting, RGB LUT color grading, atmospheric particles, animated loops (`H ≤ 48u`), and seamless multi-room Dijkstra alignment.
- **4-Tier LOD Pyramid (`LOD 0` → `LOD 3`)**: Ultra-sharp per-room plates down to Silksong-style hand-drawn cartography map (`LOD 3`), all synchronized to Act II / Act III.
- **Act II / Act III Switcher**: Switches between intact Act II and Black Thread / destroyed Act III rooms, thumbnails, cartography map, region labels, doorways, and markers.
- **29 Marker Categories**: Locations, Collectibles, Equipment, Items, Bosses, Characters, Quests, and Other — packed into a single 6×5 UV sprite-sheet atlas with official Chinese & English localization.
- **In-World Model Toggles**: Independent toggles for **NPCs**, **Mobs** (including wave gauntlets), **Bosses**, and **Lost Fleas** across both the mainland and all sub-maps.
- **Bilingual UI**: One-click switch between Simplified Chinese (`中文`) and English (`EN`).
