# Implementation roadmap

## M0 — Specification
- [x] Product scope, protocol, game rules, architecture
- [ ] Review acceptance thresholds, privacy policy and license
- [ ] Confirm Cloudflare deployment configuration

## M1 — Playable local-first MVP
- [ ] Cargo workspace, Leptos/Trunk skeleton, mobile-friendly UI
- [ ] Versioned curated seed bank (target 200 reviewed items; multiple cloze variants)
- [ ] Five-question rounds, feedback, skip, adaptive practice and review queue
- [ ] Instrument monotonic timestamps and input/focus events
- [ ] IndexedDB persistence, session conditions, JSON/CSV export/import
- [ ] Core unit tests, browser smoke tests, build and Pages deployment
Acceptance: anonymous user completes round on desktop/mobile; refresh retains history; exported timing and exact-match scoring are reproducible; no data leaves browser.

## M2 — EXPLAIN ANALYZE
- [ ] Fixed evaluation blocks, frozen holdout and deterministic seed
- [ ] H8 prompt comparison (issue #1), retention and audio conditions
- [ ] Accuracy/latency distributions, p90, skip, exposure strata, adaptation plots
Acceptance: compare matched conditions and export all underlying data; show limitations and sample size.

## M3 — Private cross-device sync
- [ ] Rust Worker, D1 migrations, authenticated owner-only API
- [ ] Idempotent outbox, download cursor, conflict detection and deletion
- [ ] Access configuration, security tests, two-device sync test
Acceptance: owner history resumes on second device; unauthenticated requests denied; anonymous users remain local-only; no public personal telemetry.

## M4 — Optional enhancements
- [ ] Offline app shell/PWA
- [ ] Larger curated banks, optional offline LLM authoring pipeline with human review
- [ ] Optional semantic adjudication workflow; no runtime model dependency
- [ ] Evaluate general-user account model only if needed

Do not expand scope into a clinical instrument, social network, or complex AI platform. Prioritize a usable daily game and valid raw observations. No personal pilot data committed to public GitHub.
