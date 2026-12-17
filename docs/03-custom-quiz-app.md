# 03 — Custom Live Weekend Quiz App (Mentimeter Replacement)

> **Phase:** Phase 1 (Workstream #3) | **Complexity:** High  
> **Why Custom-Built:** Off-the-shelf quiz tools (Mentimeter, Kahoot) lack Seerah-specific question types (chronological timelines, historical map pinpointing, incident-to-lesson matching, timestamped video reference cards) and impose steep per-participant seat costs during global weekend spikes.

## 1. Core User Modes

1. **Live Weekend Session Mode (Host-Led):**
   - Players join via **QR code or 6-character room code** in any mobile or desktop browser — **zero app install or mandatory account creation** required.
   - Synchronized host screen (ideal for YouTube Live, Zoom, or classroom/masjid projection) and player view with low-latency countdown timers and real-time leaderboards.
2. **Self-Paced Replay Mode (Archive):**
   - Immediately after the weekend live session ends, the quiz transitions to permanent replay mode linked from the Web Resource Hub (`docs/04-web-and-mobile-apps.md`) so late learners, classrooms, and different time zones can still play.
3. **Classroom / Masjid Host Mode (Phase 2 extension):**
   - Allows teachers or local masjid coordinators to spin up a private room using any scholar-approved official quiz deck.

## 2. Custom Seerah Question Patterns

Beyond standard multiple choice, the app must support interactive templates tailored to Seerah learning:

| Pattern | Mechanic | Learning Goal |
| :--- | :--- | :--- |
| **Chronological Timeline Ordering** | Drag/tap 3–5 historical events into the correct sequence | Reinforce Seerah chronology |
| **Interactive Map Pinpointing** | Tap a location on a clean historical Arabian Peninsula / Makkah / Madinah map | Build historical geography awareness |
| **Incident-to-Lesson Matching** | Pair historical events with the prophetic teaching or Qur'anic lesson | Connect history to everyday character |
| **Scenario-Based Youth Polls** | Present a modern student dilemma; discuss prophetic guidance (unscored or reflection-scored) | Practical application for youth |
| **Audio / Calligraphy Clues** | Play a short recitation/audio hint or reveal Arabic calligraphy progressively | Multi-sensory engagement |
| **Instant Reference Cards** | Displayed right after each answer reveal with verified source citation + **deep link to the exact YouTube episode timestamp** | Turn every wrong or right answer into verified learning |

## 3. Functional Requirements

### Player Experience
- Mobile-first responsive web app (works smoothly on budget Android phones and 3G/4G connections).
- Lightweight nickname entry with built-in profanity/inappropriate-name filter (or optional friendly preset Islamic/virtue nicknames for younger students).
- Multi-language UI and RTL support (Arabic, Urdu, etc.) aligned with launch languages.
- Accessible color contrast, readable typography, and keyboard navigation.

### Host & Moderator Console
- Slide-style session controller: Lobby → Question → Lock Answers → Reveal Distribution & Reference Card → Leaderboard → Final Podium.
- Pause/resume timer, skip question, and emergency kick/mute inappropriate nicknames.
- Export anonymized session analytics (participation count, hardest questions, average accuracy) to improve future episodes.

### Content & Scholar Approval CMS
- Structured quiz bank format (JSON/YAML or admin UI) tied to Episode IDs.
- Mandatory **`scholar-approved` status flag** — unapproved drafts cannot be scheduled for public live sessions.

## 4. Non-Functional & Architecture Requirements

- **Scalability & Spike Handling:** Designed for bursty weekend concurrency (e.g., 500 → 10,000+ concurrent players per room) with minimal idle cost during weekdays (serverless / auto-scaling WebSockets or SSE + Redis pub/sub).
- **Resilience:** Automatic client reconnection if a player's mobile network drops mid-question; server-authoritative timers to prevent client clock tampering.
- **Privacy & Child Safety:** No personal data collection (no email, phone, or location tracking) required for anonymous youth participants; zero third-party ad trackers.
- **Open-Source Stack (Proposed, open to engineering review):**
  - Frontend: TypeScript + Next.js / React (PWA-ready) + Tailwind CSS.
  - Real-time Backend: Node.js / Go / Elixir WebSocket service or managed real-time engine + PostgreSQL + Redis.

## 5. Open Decisions

- [ ] **Weekend Timing:** Run one unified global live slot, or multiple regional slots (e.g., IST, GMT, EST) with regional + global leaderboards?
- [ ] **Target Launch Concurrency:** Initial load-testing target (e.g., 1,000 vs. 10,000 concurrent players)?
- [ ] **Hosting Ownership:** Confirm cloud provider account owner and monthly budget cap for weekend autoscaling.
