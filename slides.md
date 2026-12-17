---
marp: true
theme: default
paginate: true
size: 16:9
math: false
header: Global Seerah Digital Mission — Project Walkthrough
footer: Open-Source Initiative | Living Document (v2.1)
style: |
  section {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: #f8faf9;
    color: #1c2b26;
    padding: 48px 56px;
    font-size: 24px;
    line-height: 1.45;
  }
  h1 {
    color: #0f4c3a;
    font-size: 46px;
    margin-bottom: 12px;
  }
  h2 {
    color: #0f4c3a;
    border-bottom: 3px solid #c9a227;
    padding-bottom: 8px;
    margin-bottom: 24px;
    font-size: 34px;
  }
  strong {
    color: #0f4c3a;
  }
  table {
    width: 100%;
    font-size: 17px;
    border-collapse: collapse;
    margin-top: 12px;
  }
  th {
    background-color: #0f4c3a;
    color: #ffffff;
    padding: 10px 12px;
    text-align: left;
  }
  td {
    border-bottom: 1px solid #d5dfd9;
    padding: 9px 12px;
    vertical-align: top;
  }
  tr:nth-child(even) td {
    background-color: #eef3f0;
  }
  section.matrix table {
    font-size: 15px;
    line-height: 1.38;
  }
  section.matrix th,
  section.matrix td {
    padding: 8px 10px;
  }
  section.matrix blockquote {
    font-size: 16px;
    padding: 10px 16px;
    margin-top: 16px;
  }
  section.lead {
    background: linear-gradient(135deg, #0b3a2c 0%, #145a44 100%);
    color: #f5f7f6;
    justify-content: center;
  }
  section.lead h1 {
    color: #f5d472;
    font-size: 54px;
  }
  section.lead strong {
    color: #f5d472;
  }
  section.lead::after {
    color: #cfe0d8;
  }
  blockquote {
    border-left: 5px solid #c9a227;
    background: #eef3f0;
    padding: 14px 20px;
    margin: 18px 0;
    font-size: 21px;
  }
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _footer: "" -->

# Global Seerah Digital Mission
### An Open-Source, Interactive Ecosystem to Share the Life & Teachings of Prophet Muhammad (peace be upon him)

**Audience:** Open to all ages (Youth & Students as primary benchmark)  
**Model:** Global Volunteer-Driven | Living Requirements Deck

---

## 1. The Big Picture & Core Pillars

- **Core Mission:** Present the authentic Seerah worldwide in modern, engaging formats for learners who may not read traditional books.
- **Target Audience:** **No age restriction** — designed primarily with school-going students and youth in mind for pacing and interactivity.
- **Build Model:** **Open-source, skill-based global volunteers** contributing code, scripts, visuals, translations, and scholarly review.

> **Two Non-Negotiable Rules**  
> 1. **Scholarly Authenticity:** Every narration requires scholar approval and verified source references.  
> 2. **Visual Respect (Adab):** Zero depiction of human faces or likenesses of the Prophet (peace be upon him) or the Companions.

---

## 2. Master Overview (All 12 Workstreams)

| # | Deliverable | Category | Primary Mode | Complexity | Phase |
| :- | :--- | :--- | :--- | :--- | :--- |
| 1 | **YouTube Documentary Channel** (2×1-hr/wk) | Content | Online Streaming | Medium–High | Phase 1 |
| 2 | **Daily Short-Form Clips** (Reels/Shorts) | Content | Online Social | Low | Phase 1 |
| 3 | **Custom Live Weekend Quiz App** | App | Live Browser + Replay | High | Phase 1 |
| 4 | **Open-Source Volunteer Hub** | Ops | Web Portal (GitHub) | Low–Medium | Phase 1 |
| 5 | **Audio Series / Podcast** | Content | Online + Offline | Low | Phase 2 |
| 6 | **Web Resource Hub & Library** | Platform | Website | Medium | Phase 2 |
| 7 | **Gamified Mobile Companion App** | App | iOS / Android | High | Phase 2 |
| 8 | **Offline School & Masjid Kits** | Outreach | Print / PDF | Low | Phase 2 |
| 9 | **AR / WebAR Interactive Books & Cards** | Immersive | Print + Mobile Camera | Medium–High | Phase 3 |
| 10 | **VR 360° Historical Tours** | Immersive | Headset / Mobile VR | High | Phase 3 |
| 11 | **MR / XR Classroom Models** | Immersive | On-Site Spatial | Very High | Phase 3 |
| 12 | **Verified AI Seerah Assistant** | Support | Web / Messaging Bot | High | Phase 3 |

---

## 3. Phase 1: Core Content & Operations

- **YouTube Documentary Channel (2 × 1-hour videos/week)**
  - *Skills:* Researchers, scholars, scriptwriters, voiceover, motion graphics, editors.
  - *Tools & Hosting:* DaVinci Resolve / After Effects, Audacity; hosted free on YouTube.
- **Daily Short-Form Clips (Reels, Shorts, WhatsApp Status)**
  - *Skills & Tools:* Social editors using CapCut/Canva; extracted directly from main episodes.
- **Open-Source Volunteer & Project Hub**
  - *Purpose:* Central board where global volunteers pick small skill-tagged tasks.
  - *Tools & Hosting:* GitHub + Issues + Discord/Slack (free/low-cost).

---

## 4. Phase 1: Custom Live Quiz App (Mentimeter Replacement)

Built in-house because off-the-shelf quiz templates lack Seerah-focused question formats.

- **Live Weekend Mode:** Join via QR/room code on any phone (zero install needed) with synchronized host view and real-time leaderboards.
- **Custom Question Patterns:**
  - Chronological timeline ordering & interactive map pinpointing
  - Incident-to-lesson matching & scenario-based youth polls
  - Audio/calligraphy clues + instant **reference cards** linking to exact video timestamps
- **Skills & Hosting:** UI/UX, frontend, backend/real-time devs, QA; scalable cloud hosting for weekend traffic spikes. (**Complexity: High**)

---

## 5. Phase 2: Reach, Reuse & Community Kits

- **Audio Series / Podcast** *(Low complexity)*
  - Repurposes YouTube audio for Spotify, Apple Podcasts, and YouTube Music.
- **Web Resource Hub & Digital Library** *(Medium complexity)*
  - Searchable summaries, episode timestamps, past quiz replays, and multi-language files.
- **Gamified Mobile Companion App** *(High complexity)*
  - Daily streaks, badges, chronological puzzles, and offline packs for weak internet regions.
- **Offline School & Masjid Kits** *(Low complexity)*
  - Printable quiz booklets, lesson guides, and local tournament sheets.

---

## 6. Phase 3: Immersive Tech & Verified AI

- **AR / WebAR Interactive Books & Cards** *(Medium–High)*
  - Point a phone camera at printed maps or flashcards to launch 3D routes and audio—no heavy app download needed.
- **VR 360° Historical Tours** *(High)*
  - Virtual reconstructions of Makkah, Madinah, Cave Hira, and Masjid an-Nabawi.
- **MR / XR Classroom & Exhibition Models** *(Very High)*
  - Tabletop 3D spatial models for schools, mosques, and live exhibitions.
- **Verified AI Seerah Assistant** *(High)*
  - Web/WhatsApp chatbot restricted strictly to **scholar-approved sources**, always citing book and hadith references.

---

<!-- _class: matrix -->

## 7. Skills, Tools, License & Cost — Content Category

| Deliverable | Skills Needed | Tools & Hosting | Open-Source / License | Estimated Cost |
| :--- | :--- | :--- | :--- | :--- |
| **YouTube Documentary Channel** *(Phase 1)* | Scholars, researchers, scriptwriters, voiceover, motion graphics, video editors, translators | DaVinci Resolve / Kdenlive, Blender, Audacity, Inkscape; YouTube hosting | Open-source (Audacity GPL, Blender GPL, Kdenlive GPL) + Freeware (DaVinci Free); optional Adobe CC | **$0/mo** (free tools) to **$30–$100/mo** (cloud storage, stock maps/audio) |
| **Daily Short-Form Clips** *(Phase 1)* | Social video editors, subtitle reviewers, community managers | CapCut / Kdenlive, Canva Nonprofit, Whisper captions; YouTube, IG, WhatsApp | Open-source (Whisper MIT, Kdenlive GPL) + Freemium / Canva Free for Nonprofits | **$0/mo** (nonprofit/free tiers) to **$15–$30/mo** (optional scheduling) |
| **Audio Series / Podcast** *(Phase 2)* | Audio editor, show-notes & chapter coordinator | Audacity / Reaper; Spotify for Creators, Castopod, or Cloudflare R2 RSS | Open-source (Audacity GPL, Castopod AGPL) or free podcast syndication | **$0/mo** (free RSS / R2 tier) to **$15–$25/mo** (managed RSS host) |

> **Content Category Estimate:** **$0–$155/mo** total (assuming volunteer production; scales cleanly with free/open-source media tools).

---

<!-- _class: matrix -->

## 8. Skills, Tools, License & Cost — Ops, Platform & Outreach

| Category & Deliverable | Skills Needed | Tools & Hosting | Open-Source / License | Estimated Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Ops:** Volunteer & Project Hub *(Phase 1)* | Project coordinator, GitHub maintainer, community moderators | GitHub (Repos, Issues, Projects, Actions, Pages), Discord or Matrix/Element | Free for Public Open-Source (GitHub, Discord) or Self-Hosted OSS (Matrix Apache-2.0) | **$0/mo** + **$12–$20/yr** (custom domain) |
| **Platform:** Web Resource Hub & Library *(Phase 2)* | UI/UX designer, frontend devs, i18n/RTL specialists, content editors | Next.js / Astro, Tailwind CSS, Pagefind / Meilisearch; Cloudflare Pages or Vercel | 100% Open-Source web stack (MIT / Apache-2.0); free/nonprofit CDN hosting | **$0–$25/mo** (CDN, search hosting & domain) |
| **Outreach:** Offline School & Masjid Kits *(Phase 2)* | Educators, print/graphic designers, calligraphers, translators | Inkscape, Scribus, Typst, Figma / Canva Nonprofit; downloadable PDFs on Web Hub | Open-source design tools (GPL / Apache-2.0); kits under **CC BY-NC-SA 4.0** | **$0/mo** digital publishing *(local printing funded by schools/masajid)* |

> **Ops, Platform & Outreach Estimate:** **$0–$25/mo** + domain (entirely open-source and low-overhead).

---

<!-- _class: matrix -->

## 9. Skills, Tools, License & Cost — Apps & AI Support

| Category & Deliverable | Skills Needed | Tools & Hosting | Open-Source / License | Estimated Cost |
| :--- | :--- | :--- | :--- | :--- |
| **App:** Custom Live Weekend Quiz App *(Phase 1)* | UI/UX, React/Next.js frontend, Node/Go real-time backend, DevOps, QA | Next.js, Tailwind, WebSockets/Socket.IO, PostgreSQL, Redis; Fly.io / Railway / AWS | 100% Open-Source codebase (MIT / Apache-2.0); pay-as-you-go cloud hosting | **$30–$150/mo** *(autoscaled for weekend live spikes)* |
| **App:** Gamified Mobile Companion App *(Phase 2)* | Flutter / React Native devs, UI/UX, backend API dev, QA testers | Flutter or React Native, SQLite (offline packs), Supabase/PostgreSQL, FCM push | Open-Source SDK (Flutter BSD / RN MIT); proprietary App Store / Play accounts | **$124 setup** ($99/yr Apple + $25 Google) + **$25–$80/mo** backend |
| **Support:** Verified AI Seerah Assistant *(Phase 3)* | AI/ML & RAG engineer, backend dev, scholar red-team evaluators | Python/FastAPI, PostgreSQL+pgvector / Qdrant, LLM API or self-hosted OSS model, WhatsApp Cloud API | Open-Source RAG pipeline (MIT / Apache-2.0); usage-based LLM / messaging fees | **$50–$300/mo** *(varies by user query volume & WhatsApp traffic)* |

> **Apps & AI Support Estimate:** **$105–$530/mo** + **$124** initial store setup (primary recurring infrastructure cost).

---

<!-- _class: matrix -->

## 10. Skills, Tools, License & Cost — Immersive Category

| Deliverable | Skills Needed | Tools & Hosting | Open-Source / License | Estimated Cost |
| :--- | :--- | :--- | :--- | :--- |
| **AR / WebAR Interactive Books & Cards** *(Phase 3)* | 3D modelers, WebGL/Three.js devs, print & marker designers, historical reviewers | Blender, Three.js, MindAR / AR.js, Google Model-Viewer; static CDN hosting | 100% Open-Source (Blender GPL, Three.js MIT, MindAR MIT) — no costly commercial AR SDK | **$0–$30/mo** *(CDN bandwidth for 3D GLB models)* |
| **VR 360° Historical Tours** *(Phase 3)* | 3D environment artists, historical-geography advisors, Godot/WebXR devs, audio designers | Blender, Godot XR or A-Frame/WebXR (or Unity); Meta Quest / Cardboard / Browser | Open-Source (Blender GPL, Godot MIT, A-Frame MIT) or Freemium (Unity Personal) | **$300–$1,000** one-time (test VR headsets) + **$20–$50/mo** CDN |
| **MR / XR Classroom & Exhibition Models** *(Phase 3)* | Spatial XR engineers, 3D artists, exhibition UX & on-site hardware ops | Blender, Godot XR / Unity + OpenXR, offline venue kiosk PC/tablets/headsets | Open-Source core (OpenXR Apache-2.0, Godot MIT, Blender GPL); proprietary hardware | **$1,500–$5,000+** one-time (exhibition headsets/tablets); **$0/mo** offline |

> **Overall Project Estimate (Volunteer Build):** **Phase 1:** ~$30–$280/mo | **Phase 2:** +$40–$130/mo | **Phase 3:** +$70–$380/mo + hardware kits.

---

## 11. Weekly Operating Rhythm

1. **Research & Script** — Volunteers draft episode & quiz bank; Scholar Panel approves.
2. **Produce & Translate** — Record audio, build maps/graphics, add subtitles, cut Shorts.
3. **Publish (2×/Week)** — Two 1-hour YouTube documentaries go live with chapter markers.
4. **Weekend Live Quiz** — Interactive global/regional session on the Custom Quiz App.
5. **Archive & Reuse** — Quiz moves to replay mode; audio feeds podcast; PDFs join the hub.

---

## 12. Key Decisions Needed to Lock Down Phase 1

1. **Launch Languages:** Which 2–4 languages must be ready on Day 1?
2. **Weekend Quiz Timing:** One global time slot, or regional slots (e.g., IST, GMT, EST)?
3. **Video Pace Check:** Launch with two 1-hour episodes/week immediately, or ramp up gradually as volunteer teams form?
4. **Scholarly Authority:** Who chairs the final Scholar Review Committee for historical differences?
5. **Domain & Hosting Ownership:** Who owns official accounts and covers cloud hosting costs for live weekend quiz spikes?

---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _footer: "" -->

# Next Step: Review & Contribute
All deep requirements live inside the `docs/` folder.  
Small tasks are tagged by skill under **GitHub Issues**.
