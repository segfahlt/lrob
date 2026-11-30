# LROB — Lexical Rehabilitation for Overworked Bastards

A personal-first vocabulary training and longitudinal lexical-performance experiment, open to anyone who enjoys words. Not a medical assessment or diagnostic tool.

## Goals
- Make retrieval practice enjoyable, short and repeatable.
- Measure accuracy, spelling, response latency, retention and adaptation separately.
- Compare contextual sentence completion with isolated definitions.
- Preserve raw observations and reproducible experimental conditions.
- Keep personal data private; no public leaderboards or telemetry.

## Architecture
Rust/WASM Leptos CSR frontend built with Trunk, Cloudflare Pages, IndexedDB for local-first storage, optional authenticated Rust Worker + D1 sync. Anonymous play requires no account. Private sync is initially single-owner via Cloudflare Access; validate Access JWT issuer, audience, signature and expiry on every API request. No runtime LLM required. Curated versioned word banks ship with the app. GitHub Actions builds and tests.

## Documentation
- [Game specification](docs/GAME.md)
- [Experimental protocol](docs/PROTOCOL.md)
- [Architecture and data](docs/ARCHITECTURE.md)
- [Implementation roadmap](docs/ROADMAP.md)
- [H8 experiment](https://github.com/segfahlt/lrob/issues/1)

## Status
Specification stage. No deployed application yet. Personal pilot records are intentionally excluded from this public repository.
