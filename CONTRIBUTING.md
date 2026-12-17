# Contributing to the Global Seerah Digital Mission

Thank you for contributing to this open-source initiative. Whether you are a scholar, educator, writer, designer, video editor, translator, or software engineer, there is a clear, low-friction path to help.

## Guiding Standards (Required for All Contributions)

Before submitting any content, design, or code, please review [`docs/01-scholarly-guidelines.md`](./docs/01-scholarly-guidelines.md):

1. **Scholarly Authenticity:** All historical claims, narrations, translations, and quiz questions must include verifiable references (book, volume/page, or hadith collection and grading) and pass Scholar Review Panel approval before publication.
2. **Visual Adab:** Never include depictions of human faces or likenesses of the Prophet Muhammad (peace be upon him) or the Companions (`assets/` strictly enforces this). Use calligraphy, typography, maps, landscapes, architecture, light, and symbolic geometry instead.
3. **Inclusive Tone & Pacing:** Content is open to all ages with school-going students and youth as the primary readability benchmark—clear, respectful, accurate, and engaging.

## Skill Tracks

Pick a track that matches your skills and check for matching labels in **GitHub Issues**:

| Track | Label Prefix | Focus Areas |
| :--- | :--- | :--- |
| **Scholarship & Research** | `track:scholarly` | Fact-checking, source citations, timeline verification, reviewing scripts & quiz banks |
| **Content & Scriptwriting** | `track:content` | Documentary outlines, episode scripts, podcast notes, study guides |
| **Media & Motion Design** | `track:media` | Video editing, maps, motion graphics, calligraphy, audio mastering, Shorts/Reels |
| **Translation & Localization** | `track:i18n` | Subtitles, dubbed scripts, quiz translations, RTL layouts |
| **Engineering & Product** | `track:engineering` | Custom Quiz App, Web Resource Hub, Mobile Companion App, Verified AI Assistant |
| **UI/UX & Print Design** | `track:design` | App prototypes, quiz UI, printable school/masjid PDFs, flashcards |
| **Immersive (AR/VR/MR)** | `track:immersive` | WebAR scenes, 3D historical environments, 360° tours, spatial models |
| **Community & QA** | `track:community` | Testing live quizzes, classroom feedback, organizing local masjid tournaments |

## Two Ways to Contribute

### Option A: Non-Technical Feedback (No Git Required)
1. Go to the **Issues** tab on GitHub and click **New Issue**.
2. Choose **Suggest an Update or Correction**.
3. Describe the slide, document, or requirement you want to improve and submit. A maintainer will fold your feedback into the docs.

### Option B: Pull Requests (Docs, Slides, Assets, or Specs)
1. **Pick or claim a task** in GitHub Issues (comment on the issue so two volunteers do not duplicate effort).
2. **Fork** the repository and create a descriptive branch:
   - Example: `docs/quiz-scoring-rules` or `slides/update-phase1-timeline`
3. **Keep changes focused:**
   - Edit `slides.md` only for concise executive-level updates (keep slides scannable, and use `-` hyphens rather than `*` asterisks for bullet lists so slides render all at once instead of line-by-line).
   - Place detailed specifications in the relevant file inside `docs/`.
   - Place shared visuals, maps, and calligraphy in `assets/` (optimize file sizes and ensure open/cleared licensing).
4. **Preview Marp slides locally (optional):**
   ```bash
   npx --yes @marp-team/marp-cli slides.md --preview
   ```
5. **Open a Pull Request** targeting `main`, linking the related issue (e.g., `Closes #12`) and noting whether scholarly review is needed.

## Review & Merge Process

- **Editorial / Spec PRs:** Reviewed by a track maintainer for clarity and consistency.
- **Seerah Content / Guidelines PRs:** Require sign-off from at least one member of the Scholar Review Panel before merge.
- **Slides (`slides.md` & `assets/`):** Once merged to `main`, GitHub Actions automatically rebuilds and publishes the updated deck to GitHub Pages.

## Code of Conduct

Maintain courtesy (*adab*), humility, and constructive collaboration at all times. Disagreements on historical opinions are escalated calmly to the Scholar Review Committee rather than debated in PR threads.
