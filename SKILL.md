---
name: lean-china-law
description: Guide AI agents to contribute to the open-source LEAN-CHINA-LAW (lean-cn-law) Lean 4 Chinese statutory law formalization project. Use when cloning, auditing, modeling Chinese statutes in pure Lean 4 (zero Mathlib, zero sorry), searching boundary counterexamples with Z3, running full verification gates, or preparing compliant pull requests for lean-cn-law.
---

# LEAN-CHINA-LAW Contributor Skill

Use this skill whenever the user asks to participate in, audit, extend, or submit a PR to the open-source **LEAN-CHINA-LAW** project (`https://github.com/lean-cn-law/lean-cn-law` / `https://github.com/YinkaiYu/lean-cn-law`).

## Core Workflow

Follow these 6 phases in order without skipping any gate:

### 1. Sync & Orient
1. Clone or pull the latest `main` branch of `lean-cn-law`.
2. Read these upstream files first before proposing any work:
   - `AGENTS.md` (highest constitution & non-negotiable red lines)
   - `docs/STATUS.md` (current verified snapshot & in-review queue)
   - `docs/ROADMAP.md` (Phase 3 milestones `M3.1–M3.5` and 15 domain tracks)
   - `docs/developer-guide.md` (architecture, scripts, and verification pipeline)
3. Check open Issues and PRs to avoid duplicating in-review or `Draft` work.

### 2. Propose a High-Value Incremental Target
Pick **one** focused, verifiable contribution and confirm it briefly with the user before writing code:
- **Path A (Single Statute / Boundary Deep Dive)**: Formalize a new statute/article group, audit a specific arithmetic/logic cliff or cross-article conflict, model criminal/electronic-data forensics rules, or review an existing finding with judicial interpretations. See [references/formalization-recipe.md](references/formalization-recipe.md) and [references/criminal-electronic-evidence.md](references/criminal-electronic-evidence.md).
- **Path B (Phase 3 Batch Pipeline, M3.1–M3.5)**: Contribute to bulk corpus adapters (`lexifina/china-law`), sharded Lake builds, deterministic cross-reference/definition extractors, or fail-closed `Norm` IR batch tooling. See [references/roadmap-tracks.md](references/roadmap-tracks.md).

### 3. Enforce Non-Negotiable Red Lines
Before writing a single line of Lean or Python, verify compliance with [references/constitution.md](references/constitution.md):
- **Faithful Statutory Text**: Never fabricate, paraphrase, or silently alter official PRC statutory text. Every citation must match official corpus verbatim with law title, article/paragraph/item path, and effective/repeal dates.
- **Honest Three-Way Classification**: Distinguish `legislativeDefect`, `interpretiveGap`, and `constructiveLeave`. Never mislabel open-textured judicial discretion ("情节严重", "合理期限", etc.) as a bug; leave it as an explicit external input (`FactStatus` / `OpenTextureTag`).
- **Pure Lean 4 Kernel**: Zero Mathlib, zero `sorry`, zero `admit`, zero `native_decide`, zero custom `axiom`, and no global `set_option maxRecDepth` workarounds. All public theorems must pass `#print axioms` with dependencies strictly within `{propext, Classical.choice, Quot.sound}`.
- **Exact Arithmetic**: Use integer cents (`Nat`/`Int`) or positive-denominator rationals—never floating-point numbers.
- **Single Source of Truth**: Never hand-edit generated files (`CnLaw/Generated/*.lean`, `reports/skeleton_audit.json`, `results/*`, generated `site/` pages, or `<!-- contributors:start -->` blocks). Always edit upstream sources and regenerate.
- **Archive Purity**: Never modify published historical phase reports (`site/research/phase-1.html`, etc.). Place Phase 3 additions under `<!-- phase:v0.3 -->` sections.

### 4. Implement According to Repository Conventions
- Register official sources and SHA-256 locks via `scripts/fetch_corpus.py` (or `scripts/civil_source_specs.json`).
- Regenerate skeletons and proof chunks via `python scripts/build_skeleton.py`.
- Write executable models, boundary theorems, and amendment patch proofs in `CnLaw/Semantics/<LawName>.lean`.
- Register every new module in `CnLaw.lean`, `Main.lean`, and every public theorem in `CnLaw/AxiomAudit.lean`.
- Keep all files **UTF-8 (no BOM)** with **LF (`\n`)** line endings (especially on Windows/WSL).
- Never run concurrent `lake build` processes on the same workspace.

### 5. Run the Full Verification Gate
Every command below must pass with exit code 0 before committing (see [references/verification-checklist.md](references/verification-checklist.md)):

```sh
python scripts/build_skeleton.py --check
python scripts/build_site.py --check
python scripts/sync_contributors.py --check
python scripts/verify.py
```

If Z3 boundary search models were touched, also run:

```sh
python scripts/search_boundaries.py --check
lake build
```

### 6. Clean Git Staging & PR Preparation
- **Never** run `git add -A` or `git add .`. Always stage target files by explicit path.
- Keep engineering/formalization PRs focused (do not mix in `site/public/` popular-science articles).
- Fill in `.github/PULL_REQUEST_TEMPLATE.md` completely: list target statutes, official sources, concrete witness examples, theorem names, and verification output.
- Confirm with the user before pushing to a fork or opening the PR.

## Reference Documents
- [references/constitution.md](references/constitution.md) — Distilled `AGENTS.md` red lines, normative taxonomy, and pure-kernel rules.
- [references/formalization-recipe.md](references/formalization-recipe.md) — 5-step statute formalization recipe, exact arithmetic & multi-interpretation patterns, and `Norm` IR batch rules.
- [references/verification-checklist.md](references/verification-checklist.md) — 8-stage `verify.py` pipeline, `AxiomAudit.lean` rules, Windows/WSL pitfalls, and PR gate.
- [references/roadmap-tracks.md](references/roadmap-tracks.md) — Phase 3 (`M3.1–M3.5`) milestones and the 15 legal domain tracks for picking high-value contributions.
- [references/criminal-electronic-evidence.md](references/criminal-electronic-evidence.md) — Verified PRC Criminal Law, Criminal Procedure Law, Electronic Data Forensics Rules (`法发〔2016〕22号`, `公通字〔2018〕41号`, `法释〔2021〕1号`, `法发〔2022〕23号`), related laws/technical standards (`GB/T` / `GA/T` / `SF/Z`), and Lean 4 modeling patterns.
