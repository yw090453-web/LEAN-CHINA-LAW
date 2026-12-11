# Criminal Law, Criminal Procedure & Electronic Data Forensics Reference

This reference integrates PRC **Criminal Law (刑法)**, **Criminal Procedure Law (刑事诉讼法)**, **Electronic Data Forensics Rules (电子数据取证规则)**, and related judicial interpretations & technical standards into the `LEAN-CHINA-LAW` formalization workflow.

> **Statutory Fidelity Reminder**: All citations below record verified titles, document numbers (发文字号), effective dates, and structural anchors. Before formalizing any article in Lean 4, always fetch and SHA-256-lock the verbatim official text via `scripts/fetch_corpus.py`. Never confuse drafts (征求意见稿) with in-force norms.

---

## 1. Normative Hierarchy & Verified Corpus Inventory

| Norm Level (效力位阶) | Official Title | Document No. / Version | Effective Date | Key Scope & Articles |
|---|---|---|---|---|
| **法律 (Statute)** | 《中华人民共和国刑法》 | 含《刑法修正案（十二）》（2023-12-29 通过） | 2024-03-01（修正案十二） | 总则（`lean-cn-law` 已入库 103 条）；分则涉数据/网络犯罪：第 253 条之一、第 285 条、第 286 条、第 286 条之一、第 287 条、第 287 条之一、第 287 条之二 |
| **法律 (Statute)** | 《中华人民共和国刑事诉讼法》 | 2018 年修正 | 2018-10-26 | 第 50 条第（八）项（电子数据列为法定证据种类）、非法证据排除（第 56–60 条）、技术侦查措施（第 150–154 条） |
| **法律 (Statute)** | 《中华人民共和国网络安全法》 / 《数据安全法》 / 《个人信息保护法》 / 《电子签名法》 | 现行有效版本 | 2017 / 2021 / 2021 / 2019 修正 | 网络运营者安全义务、数据分类分级、个人信息合法性基础与电子签名效力 |
| **司法解释 (Judicial Interpretation)** | 《最高人民法院关于适用〈中华人民共和国刑事诉讼法〉的解释》 | **法释〔2021〕1号** | 2021-03-01 | 第四章第七节 **第 110–114 条**：电子数据真实性、完整性、合法性审查、程序瑕疵补正与实质排除 |
| **司法解释 (Judicial Interpretation)** | 《最高人民法院关于互联网法院审理案件若干问题的规定》 | **法释〔2018〕16号** | 2018-09-07 | 第 11 条：首次司法确认电子签名、可信时间戳、哈希值校验、区块链存证效力 |
| **司法解释 (Judicial Interpretation)** | 《最高人民法院关于民事诉讼证据的若干规定》 | **法释〔2019〕19号** | 2020-05-01 | 电子数据范围、完整性审查与第三方/区块链存证在全国民事诉讼中的统一审查规则 |
| **司法规范性文件 (Joint Judicial Norm)** | 《关于办理刑事案件收集提取和审查判断电子数据若干问题的规定》 | **法发〔2016〕22号**（两高一部，共 30 条） | 2016-10-01 | 刑事电子数据定义、收集提取、冻结、移送、检查检验与审查判断纲领性规定 |
| **司法规范性文件 (Joint Judicial Norm)** | 《关于办理信息网络犯罪案件适用刑事诉讼程序若干问题的意见》 | **法发〔2022〕23号**（两高一部） | 2022-08-30 | 信息网络犯罪跨地域取证、数据电文形式提供电子数据完整性、电子签名/数字水印/哈希值核验 |
| **检察规范性文件 (Procuratorial Norm)** | 《人民检察院办理网络犯罪案件规定》 | 最高检（2021 年 1 月印发） | 2021-01 | 网络犯罪全链条办理与电子数据收集、提取、保全、固定审查要求 |
| **部门规范性文件 (MPS Forensics Rule)** | 《公安机关办理刑事案件电子数据取证规则》 | **公通字〔2018〕41号**（共 61 条） | 2019-02-01 | 公安机关一线刑事电子数据扣押封存、现场提取、网络在线提取、远程勘验、冻结与电子数据检查规程 *(注：公安部于 2026 年 5 月发布《公安机关电子数据取证规则（征求意见稿）》，拟扩及刑事与行政案件，须作为草案独立对照，不得混同现行法)* |

---

## 2. Technical Standards for Electronic Data Forensics (法庭科学标准闭环)

Technical standards are **recommended standards** (推荐性标准), lower in legal hierarchy than statutes and judicial interpretations, but referenced by **法释〔2021〕1号第 112 条第（一）项** ("取证方法是否符合相关技术标准"):

1. **国家标准（GB/T，2023 年统一由“电子物证”更名为“电子数据”）**
   - `GB/T 29360-2023`《法庭科学电子数据恢复检验规程》（代替 2012 版）
   - `GB/T 29361-2023`《法庭科学电子数据文件一致性检验规程》（哈希值与特征一致性比对）
   - `GB/T 29362-2023`《法庭科学电子数据搜索检验规程》（代替 2012 版）
2. **公共安全行业标准（GA/T）**
   - `GA/T 756-2021`《法庭科学电子数据收集提取技术规范》（代替 2008 版）
   - `GA/T 754-2008` / `GA/T 755-2008`（存储介质复制工具与写保护设备检测规范）
   - `GA/T 1174-2014`（现场获取通用方法）、`GA/T 1977-2022`（内存数据提取）、`GA/T 1981-2022`（故障机械硬盘提取固定）
3. **司法鉴定行业标准（SF/Z、SF/T）**
   - `SF/Z JD0400001-2014`《电子数据司法鉴定通用实施规范》及移动终端提取 `SF/T` 系列标准

---

## 3. Core Criminal & Forensics Rules for Lean 4 Modeling

### A. Substantive Criminal Law (刑法涉计算机与数据犯罪)
- **Art. 285** (侵入/非法获取数据/非法控制/提供侵入工具): Distinguish protected domains (国家事务、国防建设、尖端科学技术) vs. general computer information systems; keep "情节严重" / "情节特别严重" as explicit threshold/open-texture inputs linked to judicial interpretations.
- **Art. 286 & Art. 286-1** (破坏计算机信息系统罪 / 拒不履行信息网络安全管理义务罪): Model the mandatory administrative prerequisite in Art. 286-1 ("经监管部门责令采取改正措施而拒不改正" → causal result).
- **Art. 287-1 & Art. 287-2** (非法利用信息网络罪 / 帮助信息网络犯罪活动罪): Model knowledge ("明知"), technical/payment support categories, and statutory sentencing tiers while keeping factual findings as `FactStatus`.

### B. Electronic Data Admissibility State Machine (法释〔2021〕1号第 110–114 条)
When formalizing criminal electronic data review in `CnLaw/Semantics/`, model the four-valued admissibility outcome cleanly:
1. **Rigid Procedural Checks (第 110–112 条)**:
   - Investigator count `>= 2` (`二名以上侦查/调查人员`).
   - Original storage medium transferred **OR** valid statutory exception (无法封存 / 不便移动 / 依法保管处理返还) **AND** written explanation of reason, extraction process, and storage location.
   - Integrity verification (`哈希值校验` / `封存状态` / `全程录像` / `备份比对` / `冻结后访问日志`).
   - Documentation & signatures (`笔录、清单` + `侦查人员、持有人/提供人、见证人签名盖章` or documented reason).
   - Strict approval prerequisite when technical investigation measures (`技术侦查措施`) are used.
2. **Curable Procedural Defects (第 113 条 — `curableDefect`)**:
   - Unsealed transfer, missing signatures/stamps on records/lists, unclear category/format description, or other procedural defects → admissible **iff** cured (`补正`) or reasonably explained (`合理解释`); otherwise excluded.
3. **Substantive Exclusion (第 114 条 — `excluded`)**:
   - Tampering, forgery, inability to verify authenticity, or unverified additions/deletions/modifications materially affecting authenticity → **strictly barred** from serving as basis for judgment (`不得作为定案的根据`).
4. **Open-Texture Guardrail**:
   - Terms such as "合理解释", "严重影响真实性", "情节严重", "符合条件的人员担任见证人" must be modeled as explicit `FactStatus` / `OpenTextureTag` external inputs—never hardcoded as machine-decided booleans.

---

## 4. High-Value Contribution Ideas for `lean-cn-law`

1. **Electronic Evidence Admissibility Kernel (`CnLaw/Semantics/ElectronicEvidence.lean`)**: Formalize **刑诉法第 50 条** + **法释〔2021〕1号第 110–114 条** + **法发〔2016〕22号** into a unified state machine proving:
   - substantive exclusion (Art. 114) dominates curable defects (Art. 113),
   - single-officer extraction (`officers < 2`) fails Art. 112 legality,
   - missing original medium without documented exception + location fails Art. 110/113 completeness.
2. **Cross-Norm Alignment & Hierarchy Audit**: Map cross-references between **公通字〔2018〕41号** (61 articles), **法发〔2016〕22号** (30 articles), **法发〔2022〕23号**, and **刑诉法** using `CnLaw/Kernel/Organization.lean` & `Legislation` hierarchy rules.
3. **Legislative Pre-Flight on the 2026 Draft**: Compare in-force **公通字〔2018〕41号** against the May 2026 MPS draft (`《公安机关电子数据取证规则（征求意见稿）》`, expanding to administrative + criminal cases) to test procedural boundary shifts between criminal and administrative evidence conversion (`行刑衔接`).
4. **Criminal Cybercrime Threshold & Sentencing Boundary Verification**: Extend `lean-cn-law`'s existing Criminal Law General Part (103 articles) toward Special Part Arts. 285–287-2, checking concurrence (`想象竞合` / `法条竞合`) and sentencing tier boundaries with Z3 + Lean 4.
