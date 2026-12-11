# Phase 3 Roadmap & 15 Legal Domain Tracks

Use this guide together with upstream `docs/STATUS.md` and `docs/ROADMAP.md` to select a high-value, non-overlapping contribution.

## Phase 3 Milestones (`v0.3–v0.7`)

- **M3.1 (v0.3) — Bulk Corpus & Sharded Builds**
  - Bulk corpus importer & catalog reconciliation adapter against `lexifina/china-law` and the NPC in-force law catalog.
  - Sharded Lake builds (~100–120 articles/file, 64-item proof chunks) scaling cleanly to 30,000+ articles.
- **M3.2 (v0.4) — Zero-LLM Whole-Corpus Static Audit**
  - Cross-law reference graph & obsolete citation scanner (e.g., lingering references to repealed Contract/Property/Guarantee Law or pre-2023 Company Law numbers).
  - Explicit statutory definition extractor (`scripts/extract_definitions.py`) & homonym/circular-definition checks.
  - Full hierarchy & partial-repeal temporal window scanning linked with the Legislation Law (120 articles).
  - Bidirectional `results/` interoperability with `lexifina/lean-us-law` `SCHEMA.md`.
- **M3.3 (v0.5) — `Norm` IR Batch Compiler & Anti-Hallucination Gates**
  - Typed normative primitives (`Norm` / `Coverage`) and 7-class soundness theory (`sound_iff_no_fault`).
  - Fail-closed batch reading pipeline (`scripts/norm_batch.py`) benchmarked against the Phase 2 gold standard (~1,800 hand-verified articles).
- **M3.4 (v0.6) — Automated Logic Screening, Z3 Batch Search & Legislative Archaeology**
  - Chinese logic screener filtering false positives against exceptions and judicial interpretations.
  - Z3 batch counterexample search on tax/deadline/threshold rules + Git-history legislative archaeology.
- **M3.5 (v0.7) — Funnel Deep Proofs, Legal Review & Case Calibration**
  - Departmental & local rule pilots (e.g., Shanghai disability employment fund `#223`, compulsory traffic insurance share reservation `#230`).
  - Deep Lean 4 semantic models, amendment patch proofs, and guiding-case calibration.

## 15 Domain Tracks for Layer 3 Deep Verification

1. **宪法、国家机构与立法法** — Hierarchy partial orders, legislative authorization & ultra vires checks.
2. **民事主体、人格与家庭** — Guardianship order, special kinship succession, limitation vs. exclusion periods.
3. **公司治理与市场退出** — Shareholder/class voting thresholds, liquidation priority conservation, draft bankruptcy comparison.
4. **市场交易与消费金融** — Super-priority security interests, liquidated damages vs. deposit election, competing claims.
5. **知识产权保护** — Patent/trademark/copyright acquisition, renewal, expiration timelines across amendments.
6. **劳动与社会保障** — Seniority/social-security step functions, severance vs. damages transitions, arbitration deadlines.
7. **财税与公共预算** — Z3 monotonicity scans on tax tables, preferential policy transitions, late fees & recovery periods.
8. **金融监管与反垄断** — Merger-filing thresholds, financial approval exemptions, overlapping regulatory duties.
9. **行政执法与行政救济** — Mandatory reconsideration prerequisites, filing/reconsideration deadlines, double-jeopardy boundaries.
10. **土地、资源与生态环境** — Permitting hierarchy/jurisdiction, historical article traceability into the Ecological Environment Code.
11. **数据安全与数字治理** — PIPL lawful bases, consent exceptions, cross-border transfer prerequisites.
12. **公共安全与医药健康** — Multi-party statutory reporting chains & deadlines, administrative-civil liability overlap.
13. **刑法与刑事司法程序** — Criminal responsibility age tiers, combined sentencing (Arts. 69–71), limitation interruption & retroactivity.
14. **民事程序与多元解纷** — Exclusive vs. agreed jurisdiction precedence, appeal/retrial deadlines, conflict-of-laws rules.
15. **地方实施与跨地区比较** — Cross-province implementation comparison against upper-level authorization on fixed dates/facts.
