# Formalization Recipe & Batch Pipeline Guidelines

## Path A: 5-Step Single-Statute / Deep Topic Recipe

1. **Ingest Official Corpus**
   - Register the statute's official source URL, `norm_level`, local relative path (forward slashes, no symlinks), and effective date in `scripts/fetch_corpus.py` (or `scripts/civil_source_specs.json`).
   - Run `python scripts/fetch_corpus.py` to fetch text and lock SHA-256 fingerprints (`corpus/manifest.json` & `expected_text_sha256`).
2. **Generate Structural Skeleton**
   - Add the module mapping in `scripts/build_skeleton.py` (`MODULE_NAMES`).
   - Run `python scripts/build_skeleton.py` to generate article-continuity checks, open-texture tags, and chunked `allRefsOk_append` cross-reference proofs (64 items per chunk, zero `maxRecDepth` hacks).
3. **Write Semantic Models & Boundary Proofs**
   - Create or extend `CnLaw/Semantics/<LawName>.lean`.
   - Use exact integer/rational arithmetic.
   - Where competing legal readings or supporting regulations exist, model them explicitly with `CnLaw/Kernel/Interpretation.lean` rather than asserting a single literal reading as an unconditional defect.
   - When proving a defect, also model and prove a candidate amendment patch theorem showing both that the defect is eliminated and that normal cases experience zero regression.
4. **Register Audit & Structured Findings**
   - Import the new module in `CnLaw.lean`, `Main.lean`, and `CnLaw/AxiomAudit.lean`.
   - Add every explicit public `theorem` (full canonical name) to `CnLaw/AxiomAudit.lean`.
   - Register machine-proven defects in `SEMANTIC_FAULTS` inside `scripts/build_skeleton.py` and re-run `python scripts/build_skeleton.py`.
5. **Sync Bilingual Docs & Verify**
   - Update `docs/findings-for-public.md`, `docs/amendment-proposals.md`, `docs/legal-mapping.md` (and their `docs/en/` counterparts) under the `<!-- phase:v0.3 -->` section.
   - Run `python scripts/build_site.py` and the full verification checklist.

## Path B: Phase 3 Batch Pipeline Rules (`M3.1–M3.5`)

1. **Sharded Incremental Builds**: Shard generated Lean skeletons by legal sector at ~100–120 articles per file with 64-article proof chunks so Lake builds stay fast as corpus scales from 3,000 to 30,000+ articles.
2. **Layer 1 Deterministic Scanning (Zero LLM)**: Catalog reconciliation (`scripts/statute_catalog.py`), cross-law reference checks, repealed-article detection, explicit definition extraction (`scripts/extract_definitions.py`), and hierarchy checks must be 100% deterministic and offline-reproducible.
3. **Layer 2 `Norm` IR Fail-Closed Gates**: Batch LLM extractions (`schema: cnlaw.norm.v1`) must record `model`, `prompt`, `as_of`, `source`, `refs`, `kind`, `who`, `what`, `quote`, and `external_facts`, and pass `scripts/norm_batch.py` verifying:
   - target path exists in Layer 1 skeleton,
   - `quote` matches official text verbatim at the exact node,
   - every referenced target exists and is valid `as_of` the query date.
4. **Layer 3 Case Calibration Boundary**: Guiding cases and anonymized judgments are used strictly to calibrate overly rigid modeling assumptions and document split judicial practice—never for automated case scoring.
