# 05 — Immersive Tech: AR / WebAR, VR 360° & MR / XR

> **Phase:** Phase 3 (Workstreams #9, #10 & #11)  
> **Strict Adab Requirement:** All 3D scenes, historical landscapes, and spatial reconstructions must strictly enforce **zero depiction of human faces or likenesses** of the Prophet (peace be upon him) or the Companions (`docs/01-scholarly-guidelines.md`). Focus on architecture, geography, routes, calligraphy, light, and historical artifacts.

## 1. Workstream #9 — AR / WebAR Interactive Books & Cards *(Medium–High Complexity)*

Bridges physical print kits (`docs/07-offline-community-kits.md`) with digital engagement without forcing families to install heavy native apps:

- **Zero-Install WebAR:** Scan a QR code on a printed map, poster, or flashcard; the mobile browser camera recognizes the printed marker and overlays interactive 3D content (e.g., WebXR / 8th Wall / MindAR / Three.js / Model Viewer).
- **Starter AR Experiences:**
  - *Hijrah Route Map:* Point camera at a printed Arabian Peninsula map to animate the journey from Makkah to Madinah with clickable milestones and audio narration.
  - *Historical Architecture Cards:* Lift-up 3D cutaway models of early Masjid an-Nabawi, Quba Mosque, or Makkah valley topography.
  - *Calligraphy & Lesson Flashcards:* Reveal pronunciation, translation, and short reflection audio.
- **Performance Target:** Each WebAR scene asset bundle kept under `5–10 MB` (GLB/glTF with Draco compression) so it loads reliably on mid-range smartphones.

## 2. Workstream #10 — VR 360° Historical Tours *(High Complexity)*

Immersive, historically researched 360° environments playable on standalone VR headsets (Meta Quest), low-cost smartphone VR viewers (Cardboard), and standard desktop/mobile browsers (pan-and-look fallback):

- **Priority Historical Reconstructions:**
  1. Early Makkah & Surroundings (Ka'bah precinct topography, Mount Safa & Marwah, Jabal an-Noor / Cave Hira).
  2. Journey & Arrival in Madinah (Quba & early Masjid an-Nabawi architecture).
  3. Key Historical Landscapes (Badr valley terrain, Mount Uhud topography, Trench perimeter — focusing on geography and strategic lessons).
- **Guided Narration & Hotspots:** Interactive info pins tied to scholar-verified descriptions and audio tracks in launch languages.
- **Historical Accuracy Disclaimer:** Every 3D reconstruction must pass scholarly & historical-geography review and display a respectful note clarifying that architectural details are educational reconstructions based on classical textual descriptions.

## 3. Workstream #11 — MR / XR Classroom & Exhibition Models *(Very High Complexity)*

Designed for Islamic schools, community exhibitions, Ramadan/Seerah fairs, and mosque open houses:

- **Tabletop Spatial Models:** Multi-user Mixed Reality walkthroughs where students walk around a virtual 3D tabletop scale model of historic Madinah or Makkah valleys using MR headsets or tablet pass-through AR.
- **Kiosk & Offline Readiness:** Must run fully offline on local venue hardware (no reliance on unstable exhibition Wi-Fi) with simple presenter controls to advance guided chapters.

## 4. Shared 3D Asset Pipeline

- Author modular, open-format 3D assets (`glTF 2.0 / .glb`, PBR textures) in **Blender** so the exact same historically reviewed models can be reused across YouTube 3D maps (Phase 1), WebAR cards, VR 360° tours, and MR tabletop exhibits.
- Maintain a versioned asset manifest with historical source notes and scholar sign-off metadata.

## 5. Open Decisions

- [ ] Select open-source WebAR tracking library (e.g., MindAR + Three.js vs. AR.js vs. commercial SDK).
- [ ] Identify historical-geography consultants alongside the Scholar Review Panel to validate terrain and early architectural models.
- [ ] Pick a single **pilot scene** (recommended: *Hijrah Route WebAR Map* or *Early Masjid an-Nabawi 3D Model*) before scaling to full VR/MR production.
