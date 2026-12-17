# 06 — Verified AI Seerah Assistant (RAG)

> **Phase:** Phase 3 (Workstream #12) | **Complexity:** High  
> **Core Principle:** Zero hallucination tolerance on religious/historical claims. The assistant is strictly a **citation-backed Retrieval-Augmented Generation (RAG) study companion**, never a mufti or unconstrained general chatbot.

## 1. Purpose & Target Channels

Help students, teachers, parents, and curious learners ask natural-language questions about the Seerah and receive concise, age-appropriate answers grounded **exclusively** in scholar-approved texts and project episodes.

- **Deployment Channels:**
  - Embedded widget on the **Web Resource Hub** (`docs/04-web-and-mobile-apps.md`).
  - Optional messaging integrations (WhatsApp / Telegram bot) for low-bandwidth global accessibility.
  - Companion tab inside the **Mobile App** (online mode).

## 2. Strict RAG Guardrails & Anti-Hallucination Rules

1. **Closed Knowledge Corpus Only:** The model may retrieve and synthesize **only** from the curated, scholar-approved vector/document index (approved Seerah books, verified hadith references, and approved project episode transcripts). Open-web guessing or parametric-memory invention is disallowed.
2. **Mandatory Inline Citations:** Every factual statement must link to its exact source (Book title, chapter/page, Hadith collection + number/grading, and/or YouTube episode + timestamp).
3. **Graceful Refusal / Abstention:** If the retrieval confidence is below threshold or the question falls outside the approved corpus, the assistant must clearly say:
   > *"I could not find a verified answer to this in our scholar-approved Seerah sources. Please consult a qualified scholar or explore the related topics below."*
4. **Out-of-Scope Boundaries:**
   - **No Fatwas / Personal Fiqh Rulings:** Redirect legal/jurisprudential questions politely to qualified scholars.
   - **No Sectarian Debate or Polemics:** Stick calmly to consensus Seerah facts and respectfully note documented historical differences only when present in the approved corpus.
   - **Child-Safe Tone:** Age-appropriate, empathetic, and respectful wording at all times.

## 3. Approved Source List (Initial Corpus Blueprint)

*(Final canonical editions and translations require formal sign-off from the Scholar Review Committee — see `docs/01-scholarly-guidelines.md`.)*

- **Project-Owned Verified Content:**
  - All `scholar-approved` YouTube documentary transcripts and timestamped chapter summaries.
  - Verified Weekend Quiz reference cards and study guides.
- **External Approved Texts (Subject to Copyright / Open-License Clearance):**
  - Authenticated Qur'an translations for verses linked to Seerah events.
  - Verified *Sahih al-Bukhari* and *Sahih Muslim* Seerah-related narrations.
  - Scholar-vetted classical and modern Seerah references cleared for indexing.

## 4. Technical & Evaluation Architecture

- **Ingestion Pipeline:** Chunk documents by semantic section/narration with rich metadata (`source_title`, `author`, `citation_id`, `grading`, `era`, `language`, `scholar_approved_version`, `youtube_url_timestamp`).
- **Retrieval & Verification:** Hybrid search (BM25 keyword + dense embeddings) + reranker + strict citation-grounding verifier before returning output to the user.
- **Automated Red-Team & Evaluation Suite:**
  - Maintain a golden test set curated by scholars (100+ real student questions, edge-case historical differences, fabricated-narration traps, and fatwa-bait prompts).
  - Block any prompt/model update if citation accuracy drops or unsupported claims appear.
- **Human Escalation Loop:** Every response includes a **"Flag for Scholar Review"** button that logs the prompt, retrieved chunks, and answer for human auditing.

## 5. Open Decisions

- [ ] Confirm copyright/licensing permissions for any third-party Seerah books added to the RAG index.
- [ ] Decide hosting/inference model strategy (open-weights self-hosted vs. commercial API with zero-data-retention) and per-month cost ceiling.
- [ ] Approve the minimum **Golden Evaluation Benchmark** required before public launch.
