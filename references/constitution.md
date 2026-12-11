# Constitution & Non-Negotiable Red Lines

Distilled from upstream `AGENTS.md` in `lean-cn-law`. Never violate any rule below.

## 1. Statutory Fidelity & Academic Honesty
- **Verbatim Official Text**: Never fabricate, edit, or silently paraphrase PRC laws, administrative regulations, or judicial interpretations. Every quotation must match the official corpus verbatim and cite the statute title, article/paragraph/item number, and effective/repeal date.
- **Three-Way Normative Classification** (never misclassify judicial discretion as a defect):
  1. `legislativeDefect`: Technical drafting flaws, non-monotonic arithmetic cliffs, or logical deadlocks.
  2. `interpretiveGap`: Normative gaps or split interpretations awaiting judicial/administrative clarification.
  3. `constructiveLeave`: Intentional legislative discretion, policy thresholds, or asymmetric design.
- **Open Texture Boundary**: Terms like "情节严重", "合理期限", "公序良俗" must remain external inputs (`OpenTextureTag` / three-valued `FactStatus`: `established` / `negated` / `undetermined`), never collapsed into hardcoded booleans.

## 2. Pure Lean 4 Kernel Iron Rules
- **Zero Compromises**: Strictly forbid `sorry`, `admit`, `native_decide`, custom `axiom`, and global `set_option maxRecDepth` workarounds.
- **Zero External Dependencies**: Pure Lean 4 (`v4.36.0` per `lean-toolchain`), zero Mathlib.
- **Full Axiom Audit**: Every public `theorem` must be registered in `CnLaw/AxiomAudit.lean` and depend strictly on `{propext, Classical.choice, Quot.sound}`.
- **Exact Arithmetic**: Model currency in integer cents (`Nat`/`Int`) and shares/ratios as positive-denominator rationals. Prove universal boundary and defensive `none`/`Option` theorems rather than single-point examples alone.

## 3. Single Source of Truth & Archive Purity
- **Never Hand-Edit Generated Files**:
  - `CnLaw/Generated/*.lean`
  - `reports/skeleton_audit.json`
  - `results/*`
  - `site/research/*.html` and generated `site/docs/*.html` (except handwritten `about-lean.html`)
  - `<!-- contributors:start --> ... <!-- contributors:end -->` in `README.md` / `README_EN.md`
- **Immutable Historical Snapshots**: Never alter published phase archives (e.g., `v0.1` / `v0.2` research reports). Put Phase 3 updates inside `<!-- phase:v0.3 -->` sections.

## 4. Collaboration & Engineering Hygiene
- Do not hijack or merge `Draft` PRs.
- Keep formalization/engineering PRs separate from `site/public/` popular-science reports.
- Enforce **UTF-8 (no BOM)** and **LF (`\n`)** line endings across the entire repository.
- Never use `git add -A` or `git add .`; always stage explicit file paths.
