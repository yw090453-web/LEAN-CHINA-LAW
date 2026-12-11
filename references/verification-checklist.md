# Verification Checklist & PR Gate

## Required Commands Before Any Commit or PR

Run sequentially from the repository root (do **not** run parallel `lake build` processes):

```sh
python scripts/build_skeleton.py --check
python scripts/build_site.py --check
python scripts/sync_contributors.py --check
python scripts/verify.py
```

If Z3 boundary search (`scripts/search_boundaries.py`) was modified:

```sh
python -m pip install -r scripts/search-requirements.txt
python scripts/search_boundaries.py --check
lake build
```

If `Norm` IR batch fixtures were modified:

```sh
python3 scripts/norm_batch.py scripts/tests/fixtures/norm_candidates.jsonl
```

## What `scripts/verify.py` Checks (8 Stages)
1. Full-file and official-text SHA-256 verification of current & historical corpora against `corpus/manifest.json` and `fetch_corpus.SPECS`.
2. Unit tests in `scripts/tests/`.
3. Offline sync checks (`build_skeleton.py --check`, `sync_contributors.py --check`).
4. Corpus fetch & partial-repeal regression tests (`scripts/test_*.py`).
5. Lexer-aware Lean source scan asserting zero `sorry`, `admit`, `native_decide`, or custom `axiom`.
6. Explicit Lake compilation of every module under `CnLaw/`, `CnLaw.lean`, and `Main.lean`.
7. `scripts/lean_inventory.lean` verification matching every explicit public `theorem` against `CnLaw/AxiomAudit.lean` and `SEMANTIC_FAULTS`, plus `lake exe cnlaw-audit`.
8. `lake env lean CnLaw/AxiomAudit.lean` asserting all audited declarations depend solely on `{propext, Classical.choice, Quot.sound}` (zero `sorryAx`, zero `Lean.ofReduceBool`).

## Platform & Formatting Pitfalls
- **Windows / WSL**: Lean toolchain lives in WSL (`~/.elan/bin`); always invoke `python scripts/verify.py` rather than spawning concurrent Lake commands.
- **Line Endings**: Every tracked file must be UTF-8 (no BOM) with LF (`\n`). CRLF breaks `--check` and `lean-toolchain`.
- **GFM HTML Blocks**: Leave at least one blank line after raw HTML blocks (`<table>...</table>` / `<!-- contributors:end -->`) in Markdown files.

## Pre-PR Self-Check
- [ ] Only explicit paths staged (`git add <file1> <file2> ...`; never `git add -A` / `git add .`).
- [ ] No hand edits inside generated files or archived Phase 1/2 snapshots.
- [ ] No `site/public/` popular-science files mixed into a formalization/engineering PR.
- [ ] PR description states target articles, official source URLs, concrete arithmetic/logic witness, theorem names, and verification results.
