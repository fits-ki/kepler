# kepler — Repo LLM-Wiki Schema

Dieses Projekt-Wiki folgt dem zentralen FiTS-KI Repo-LLM-Wiki-Standard (Karpathy LLM-Wiki + OKF v0.2, OpenViking-ready): `~/.agents/rules/repo-wiki-schema.md`.

## Schichten

- [raw/](raw/README.md) — **Layer 1:** Unveränderliche Rohquellen (read-only; Evidence, Archive, Assets, Snapshots).
- [wiki/index.md](wiki/index.md) — **Layer 2:** LLM-gepflegtes Wiki (L0-Katalog + Kategorie-`index.md` L1 + Detailseiten L2).
- [wiki/log.md](wiki/log.md) — Chronologisches Append-Only-Protokoll (`Ingest` / `Update` / `Lint`).
- `.wiki/specs/` — Feature-Specs für Software Factory (`to-spec` / `to-factory`).

## Lint (deterministisch, ohne LLM-Tokens)

```bash
python3 ~/.agents/scripts/wiki_lint.py .
```
