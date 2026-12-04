# Milestones

| Milestone | Scope | State | Review |
| --- | --- | --- | --- |
| M1 | Rust recorder extraction, consumer cutover, recorded-play launchers and player-cemetery publication | Implementation delivered; awaiting owner-selected independent review | [Package](docs/milestones/M1.md), [prompt](docs/review/M1-PROMPT.md), [canonical issue #2](https://github.com/diegoami/angband-recorder/issues/2) |

The v0.1.0 release was published before this review. It is an immutable delivery
ref, not evidence of milestone acceptance. M1 has no independent verdict or
acceptance tag yet. The owner launches the reviewer separately and decides
acceptance after findings/corrections are recorded on issue #2.

The branch-tree container, rolling save points, in-game enable/menu/branching,
portable slim recordings and broader platform qualification remain future work.
No next milestone starts automatically.

## Owner-requested incident support, 2026-11-15

The owner explicitly requested rolling save points and quick turn inspection
after Parametrized-Borg#350. This standalone implementation/PR covers optional
native save retention and CLI viewing only. It does not accept M1, publish an
acceptance tag, open the full branch-tree/menu batch, or authorize consumers
to bypass tagged release pins. The owner retains milestone review/release
sequencing; the implementation supplies tests and a concrete review input.
