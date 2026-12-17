# 04 — Web Resource Hub, Podcast & Gamified Mobile App

> **Phase:** Phase 2 (Workstreams #5, #6 & #7)  
> **Goal:** Maximize reuse of Phase 1 content across audio, web search, and daily habit-forming mobile learning—including offline support for weak-internet regions.

## 1. Workstream #5 — Audio Series / Podcast *(Low Complexity)*

- **Source Reuse:** Mastered audio extracted directly from the YouTube documentary episodes (`docs/02-youtube-and-shorts.md`) with light intro/outro bumpers adapted for listeners without visuals.
- **Distribution:** Single RSS feed syndicated to Spotify, Apple Podcasts, YouTube Music, Pocket Casts, and direct MP3 downloads on the Web Resource Hub.
- **Metadata:** Show notes mirror YouTube chapter markers, source citations, and links to the episode's replay quiz.

## 2. Workstream #6 — Web Resource Hub & Digital Library *(Medium Complexity)*

A fast, static-first / SEO-friendly website acting as the canonical home for all project outputs:

- **Episode & Chapter Explorer:** Browse chronologically (Makkah Era, Hijrah, Madinah Era, Prophetic Character) or search by topic, Companion, location, or verse/hadith reference.
- **Timestamped Study Summaries:** Concise bullet notes, downloadable PDF handouts, and clickable timestamps jumping straight to YouTube moments.
- **Quiz Replay Archive:** Direct browser embeds/links to every past weekend quiz in self-paced replay mode.
- **Multi-Language Switcher:** Clean URL structure (`/en/`, `/ar/`, `/ur/`, etc.) with full RTL layout support.
- **Community Downloads:** One-click access to Offline School & Masjid Kits (`docs/07-offline-community-kits.md`).

## 3. Workstream #7 — Gamified Mobile Companion App *(High Complexity)*

Designed for iOS and Android (recommended cross-platform stack such as **Flutter** or **React Native**) to build daily micro-learning habits for students and families:

### Core Features
- **Daily 5-Minute Seerah Path:** Bite-sized daily story cards, audio clips, and 3-question check-ins.
- **Gamification Done Respectfully:**
  - Learning streaks, milestone badges (e.g., *Makkah Explorer*, *Hijrah Cartographer*, *Akhlaq Builder*), and chronological puzzle unlocks.
  - Emphasize personal growth and knowledge mastery rather than addictive dark patterns.
- **Offline Content Packs:** Downloadable episode summaries, audio, flashcards, and quizzes per season so learners in low-connectivity regions can study completely offline.
- **Quiz Integration:** Native notification reminders for Weekend Live Quizzes and seamless launch into live/replay sessions.
- **Family & Classroom Friendly:** Optional local profiles without requiring invasive accounts; zero ads, zero in-app purchases.

## 4. Shared Content API / Single Source of Truth

To avoid maintaining duplicate data across YouTube descriptions, the Quiz App, the Web Hub, and the Mobile App:

- Maintain a unified **Seerah Content Schema** (Episodes, Chapters, Timeline Events, Locations, Source Citations, Quiz Decks, Translations).
- All apps consume the same scholar-approved structured dataset (versioned JSON/API feeds).

## 5. Open Decisions

- [ ] Choose cross-platform mobile framework (**Flutter** vs. **React Native** vs. **PWA first**).
- [ ] Decide whether optional user accounts (for cross-device streak sync) are introduced in Phase 2 or kept strictly local-first.
- [ ] Select podcast hosting provider (free/open RSS vs. managed host).
