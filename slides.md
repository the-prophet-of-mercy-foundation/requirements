---
marp: true
theme: default
paginate: true
size: 16:9
math: false
header: Global Seerah Digital Mission — Project Walkthrough
footer: Open-Source Initiative | Living Document (v2.2)
style: |
  section {
    font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    background-color: #f8faf9;
    color: #1c2b26;
    padding: 44px 52px;
    font-size: 23px;
    line-height: 1.42;
  }
  h1 {
    color: #0f4c3a;
    font-size: 46px;
    margin-bottom: 12px;
  }
  h2 {
    color: #0f4c3a;
    border-bottom: 3px solid #c9a227;
    padding-bottom: 6px;
    margin-bottom: 18px;
    font-size: 32px;
  }
  strong {
    color: #0f4c3a;
  }
  table {
    width: 100%;
    font-size: 16.5px;
    border-collapse: collapse;
    margin-top: 10px;
  }
  th {
    background-color: #0f4c3a;
    color: #ffffff;
    padding: 9px 11px;
    text-align: left;
  }
  td {
    border-bottom: 1px solid #d5dfd9;
    padding: 8px 11px;
    vertical-align: top;
  }
  tr:nth-child(even) td {
    background-color: #eef3f0;
  }
  section.compact {
    font-size: 19px;
    line-height: 1.35;
  }
  section.compact table {
    font-size: 14px;
    line-height: 1.32;
    margin-top: 8px;
  }
  section.compact th,
  section.compact td {
    padding: 7px 9px;
  }
  section.compact blockquote {
    font-size: 15px;
    padding: 8px 14px;
    margin-top: 12px;
    margin-bottom: 0;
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
    font-size: 20px;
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

<!-- _class: compact -->

## 3. Phase 1: Core Content & Operations

| Deliverable & Scope | Skills Needed | Tools & Hosting | Open-Source / License | Est. Cost |
| :--- | :--- | :--- | :--- | :--- |
| **YouTube Documentary Channel** *(Content)*<br>2 × 1-hr episodes/wk with chapter markers, maps & subtitles | Scholars, researchers, scriptwriters, voiceover, motion graphics, editors, translators | DaVinci Resolve / Kdenlive, Blender, Audacity, Inkscape; YouTube (free hosting) | Open-Source (Audacity, Blender, Kdenlive GPL) + Freeware (DaVinci Free) | **$0/mo** (free tools) to **$30–$100/mo** (storage/assets) |
| **Daily Short-Form Clips** *(Content)*<br>Reels, Shorts & WhatsApp Status cut from main episodes | Social video editors, subtitle reviewers, community managers | CapCut / Kdenlive, Canva Nonprofit, Whisper captions; YouTube, IG, WhatsApp | Open-Source (Whisper MIT, Kdenlive GPL) + Canva Free for Nonprofits | **$0/mo** (nonprofit/free) to **$15–$30/mo** (optional tools) |
| **Volunteer & Project Hub** *(Ops)*<br>Skill-tagged task board & community coordination | Project coordinator, GitHub maintainer, community moderators | GitHub (Repos, Issues, Actions, Pages), Discord or Matrix/Element | Free for Public OSS (GitHub, Discord) or Self-Hosted OSS (Matrix Apache-2.0) | **$0/mo** + **$12–$20/yr** (domain) |

> **Phase 1 Content & Ops Subtotal:** **$0–$130/mo** (volunteer-produced using open-source & nonprofit tool tiers).

---

<!-- _class: compact -->

## 4. Phase 1: Custom Live Quiz App (Mentimeter Replacement)

Built in-house because off-the-shelf quiz tools lack Seerah-focused question formats and charge high per-seat fees.

- **Live Weekend Mode:** Join via QR/room code on any phone (zero install) with synchronized host view, real-time leaderboards, and permanent self-paced replay mode.
- **Custom Question Patterns:** Chronological timeline ordering, interactive historical map pinpointing, incident-to-lesson matching, youth scenario polls, audio/calligraphy clues, and instant **reference cards** linked to exact video timestamps.

| Category & Deliverable | Skills Needed | Tools & Hosting | Open-Source / License | Est. Cost |
| :--- | :--- | :--- | :--- | :--- |
| **App:** Custom Live Weekend Quiz App *(Complexity: High)* | UI/UX designer, React/Next.js frontend, Node/Go real-time backend, DevOps, QA testers | Next.js, Tailwind CSS, WebSockets / Socket.IO, PostgreSQL, Redis; Fly.io / Railway / AWS | **100% Open-Source** codebase (MIT / Apache-2.0); pay-as-you-go cloud hosting | **$30–$150/mo** *(autoscaled for weekend traffic spikes)* |

---

<!-- _class: compact -->

## 5. Phase 2: Reach, Reuse & Community Kits

| Deliverable & Scope | Skills Needed | Tools & Hosting | Open-Source / License | Est. Cost |
| :--- | :--- | :--- | :--- | :--- |
| **Audio Series / Podcast** *(Content · Low)*<br>Repurposes YouTube audio for Spotify, Apple & YT Music | Audio editor, show-notes & chapter coordinator | Audacity / Reaper; Spotify for Creators, Castopod, or Cloudflare R2 RSS | Open-Source (Audacity GPL, Castopod AGPL) / Free RSS syndication | **$0/mo** to **$15–$25/mo** (managed RSS host) |
| **Web Resource Hub & Library** *(Platform · Med)*<br>Searchable notes, timestamps, quiz replays & i18n | UI/UX, frontend devs, i18n/RTL specialists, content editors | Next.js / Astro, Tailwind, Pagefind / Meilisearch; Cloudflare Pages / Vercel | **100% Open-Source** web stack (MIT / Apache-2.0) + free/nonprofit CDN | **$0–$25/mo** (CDN, search & domain) |
| **Gamified Mobile Companion App** *(App · High)*<br>Streaks, badges, puzzles & offline packs (iOS/Android) | Flutter / React Native devs, UI/UX, backend API dev, QA | Flutter or React Native, SQLite (offline), Supabase / PostgreSQL, FCM | Open-Source SDK (Flutter BSD / RN MIT); proprietary app store accounts | **$124 setup** ($99/yr Apple + $25 Google) + **$25–$80/mo** |
| **Offline School & Masjid Kits** *(Outreach · Low)*<br>Printable quiz booklets, lesson guides & tournaments | Educators, print designers, calligraphers, translators | Inkscape, Scribus, Typst, Figma / Canva Nonprofit; free PDFs on Web Hub | Open-Source tools (GPL / Apache-2.0); kits under **CC BY-NC-SA 4.0** | **$0/mo** digital *(local printing funded locally)* |

> **Phase 2 Incremental Estimate:** **+$25–$130/mo** + **$124** initial mobile app store registration.

---

<!-- _class: compact -->

## 6. Phase 3: Immersive Tech & Verified AI

| Deliverable & Scope | Skills Needed | Tools & Hosting | Open-Source / License | Est. Cost |
| :--- | :--- | :--- | :--- | :--- |
| **AR / WebAR Books & Cards** *(Immersive · Med–High)*<br>Camera-triggered 3D routes & audio on printed maps/cards | 3D modelers, WebGL/Three.js devs, print & marker designers | Blender, Three.js, MindAR / AR.js, Model-Viewer; static CDN hosting | **100% Open-Source** (Blender GPL, Three.js MIT, MindAR MIT) | **$0–$30/mo** *(CDN for 3D GLB assets)* |
| **VR 360° Historical Tours** *(Immersive · High)*<br>Makkah, Madinah, Cave Hira & Masjid an-Nabawi tours | 3D artists, historical-geography advisors, Godot/WebXR devs | Blender, Godot XR or A-Frame / WebXR (or Unity); Quest / Cardboard / Web | Open-Source (Blender GPL, Godot MIT, A-Frame MIT) or Unity Personal | **$300–$1,000** one-time (test headsets) + **$20–$50/mo** CDN |
| **MR / XR Classroom Models** *(Immersive · Very High)*<br>Tabletop 3D spatial models for schools & exhibitions | Spatial XR engineers, 3D artists, exhibition UX & hardware ops | Blender, Godot XR / Unity + OpenXR; offline local venue PC/tablets/headsets | Open-Source core (OpenXR Apache-2.0, Godot MIT); proprietary hardware | **$1,500–$5,000+** one-time (exhibition gear); **$0/mo** offline |
| **Verified AI Seerah Assistant** *(Support · High)*<br>Web/WhatsApp RAG bot restricted to scholar-approved texts | AI/ML & RAG engineer, backend dev, scholar red-team QA | Python/FastAPI, pgvector / Qdrant, LLM API or OSS model, WhatsApp API | Open-Source RAG stack (MIT / Apache-2.0); usage-based LLM / messaging | **$50–$300/mo** *(scales with query & WhatsApp volume)* |

> **Phase 3 Incremental Estimate:** **+$70–$380/mo** + optional one-time VR/MR exhibition hardware kits.

---

## 7. Weekly Operating Rhythm

1. **Research & Script** — Volunteers draft episode & quiz bank; Scholar Panel approves.
2. **Produce & Translate** — Record audio, build maps/graphics, add subtitles, cut Shorts.
3. **Publish (2×/Week)** — Two 1-hour YouTube documentaries go live with chapter markers.
4. **Weekend Live Quiz** — Interactive global/regional session on the Custom Quiz App.
5. **Archive & Reuse** — Quiz moves to replay mode; audio feeds podcast; PDFs join the hub.

---

## 8. Key Decisions Needed to Lock Down Phase 1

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
