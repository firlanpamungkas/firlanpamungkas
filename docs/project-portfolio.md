# Selected Project Portfolio

This page documents selected projects maintained by Firlan Pamungkas. All five repositories listed here are private; the descriptions below summarize the current repository documentation and do not imply public source-code availability.

## VoiceMatic

**Category:** AI audio / creator tools  
**Repository:** Private  
**Status:** UI prototype

A voice-production workspace concept for YouTubers and content creators.

Current prototype areas:
- Dashboard and script editor.
- Voice settings and audio-library screens.
- Project-library interface backed by mock data.

**Technology:** React, TypeScript, Vite, Lucide React.

**Current limitation:** The repository documentation identifies the app as a UI prototype. AI provider integration, audio generation, persistent storage, and secure bring-your-own-key handling are not implemented yet.

## Firlan Anti-Slop

**Category:** AI quality framework / agent skills  
**Repository:** Private  
**Status:** Framework and evaluation tooling in active development

An Indonesian-first quality framework and set of agent skills for improving writing, marketing copy, interface design, accessibility, responsive layouts, code, and reference-based implementation.

Core components:
- Anti-Slop Quality Framework (ASQF) 1.1.0, with a taxonomy of 14 observable quality patterns and eight quality dimensions.
- Domain-specific skills for copywriting, UI, accessibility, responsive design, code, and visual-reference implementation.
- Evaluation fixtures, blind-calibration documentation, and multi-evaluator comparison tooling.

**Technology:** Agent Skills, Codex plugin manifest, Python test tooling, JSON evaluation fixtures.

**Validation boundary:** The repository documents a preliminary single-evaluator calibration result. Its multi-evaluator tooling prepares and compares independent evaluations; it does not call external models or manufacture independent evaluator results. Independent validation remains a separate requirement.

## Remotion Engine

**Category:** Video automation / content production  
**Repository:** Private  
**Status:** Automated rendering workflow

A reusable video-production engine for short trivia videos, built around structured video specifications and automated rendering.

Current documented capabilities:
- Portrait and landscape compositions at 30 FPS, with a 60-second target duration.
- Topic-driven scenes, motion, and responsive layouts.
- Silent, uploaded-audio, and Gemini TTS voice-over modes.
- Sentence-level subtitle timing.
- Video-specification checks, TypeScript validation, FFmpeg/FFprobe checks, and GitHub Actions artifacts.

**Technology:** Remotion, React, TypeScript, Node.js, FFmpeg, Gemini Developer API, GitHub Actions.

**Current limitation:** Subtitle timing is sentence-level, not word-level forced alignment. Generated narration assets are produced in the workflow runner and are not committed back to the repository.

## Quote Carousel Engine

**Category:** Editorial automation / social content  
**Repository:** Private  
**Status:** Six-slide rendering pipeline

An automated editorial pipeline for producing the *Quote Pagi Bermakna* carousel.

Each edition is structured into six slides:
1. Editorial cover.
2. Subject profile.
3. Historical context and source.
4. Interpretation and takeaway.
5. Practical application.
6. Closing call to action and attribution.

The documented output is six separate PNG files at 1080 × 1350, accompanied by a render report and ZIP archive. The pipeline prioritizes repository-local image assets and supports external image URLs as a fallback.

**Technology:** Node.js, Playwright, Sharp, Archiver, GitHub Actions.

## Promkes Information Navigator

**Category:** Public-health information / PWA  
**Repository:** Private  
**Status:** Active development; PR #14 is open and not yet merged

A mobile-first Progressive Web App for publishing reviewed, source-linked health-promotion materials and managing the editorial workflow.

The current implementation includes:
- Public catalog with search, category and target-group filters, material detail pages, supporting media, and linked references.
- Staff login, invitation/password setup, recovery flow, and protected admin workspace.
- Admin modules for health materials, categories, target groups, references, staff, profile, and activity logs.
- Four roles: Super Admin, Admin Promkes, Penanggung Jawab Program, and Editor/Petugas.
- Supabase Auth, PostgreSQL Row Level Security, workflow triggers, review history, and audit logging.

**Technology:** React 19, TypeScript, Vite, Tailwind CSS v4, Supabase, PWA tooling.

**Pending PR #14:** Role-based editing of other staff members' draft/revision materials and restore of archived materials to `revision_required`, followed by a new review cycle. These changes are not part of `main` until merged.

**Deployment dependency:** The admin workspace calls a Supabase Edge Function named `manage-staff`; its source is not present in the repository tree reviewed. It must be maintained and deployed separately.

Do not use the application to store patient-identifiable information or medical records.

---

## Portfolio and source access

These repositories are private. Their names and summaries are shown here for portfolio context only; visitors cannot inspect their source code without repository access.

Project status and capabilities should be updated as implementation changes. Before making any repository public, review its source, commit history, dependencies, configuration, secrets, sample data, licensing, and third-party assets.
