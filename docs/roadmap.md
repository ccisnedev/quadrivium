# Roadmap

Packages are created only when a milestone needs them, so nothing empty gets published.

## v0.1 — Contract

Packages: `quadrivium_core`, `quadrivium_flutter`

- [ ] Item format: versioned JSON schema with migrations
- [ ] Type registry with the contract `schema / state / update / score / split`
- [ ] `score` works the same on the client and on a Dart server
- [ ] `split`: the client gets an answerless item, so the answer cannot be read from it
- [ ] 3–5 evaluable types (choice, numeric input, ordering, matching, categorizing)
- [ ] Flutter renderer and view registry

## v0.2 — Finance and generation

Packages: `quadrivium_finance`, `quadrivium_tools`

- [ ] First domain plugin, covering credit, interest, cash flow and savings
- [ ] `generate(template, seed)` and `solve`
- [ ] CLI: batch validation, golden set, AI generation checked by `solve`

## v0.3 — Motion and engagement

Packages: `quadrivium_anim`, `quadrivium_game`

- [ ] Animation state machine in pure Dart, plus a Lottie player (SVG → Lottie)
- [ ] Streaks, XP, leagues and achievements, with server-side validation and calendar days in the user's time zone

## v0.4 — Simulation

Package: `quadrivium_sim`

- [ ] Time-stepped simulation where time is an input to a pure function
- [ ] Exploratory items, which have no right answer
- [ ] First simulation: running a small business

## Backlog

- `quadrivium_math` and `quadrivium_music` plugins
- Accessibility audit and low-end device budget
- Publishing to pub.dev
