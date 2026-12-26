# Research & Source Verification · source coverage

The [manifest](source-manifest.json) identifies the English editions. All book files were carried forward unchanged after comparing the reference, original and Markdown digests. The following review and [line records](reading-ledger.json) describe the prior full reading. The independent edition internalizes additional methods in the skill. See [method origins](method-origins.md) for that separate work.

The recorded reading was by Codex readers, including checks of difficult passages. The [audit](reading-report.json) counts distinct lines including apparatus. The initial full reading exceeded the usual input budgets. Targeted checks of the companion editions addressed selected uncertainties. The figures cannot establish complete OCR accuracy or comprehension. The original language of the references and the default output language are English.

### B18 · An Introduction to Information Retrieval

**Scope.** Evidence Audit already asks about a known positive and an incomplete index. The missing layer is test collection construction, operational definitions of retrieval quality and checking the effect of a revised query on independent judgments.

**Conversion check.** The original PDF has 581 leaves and 21 substantive chapters (PDF leaves 38–519). A mechanical check divided normalized text extracted from each PDF page into nonoverlapping 20-character windows and searched for each window in the normalized Markdown. Across individual chapters, 91.4–97.8% matched. Multi-column order and formula layouts are unreliable. Index text in particular matched poorly (25.5% across PDF leaves 558–581). The index supplies no substantive claim. Window matches test transcription only.

**Original checks, first pass.** Verified the historical Westlaw counterexample on PDF leaf 52, segmentation ambiguity on 63 and the positional example on 78. Fig. 2.11 and its caption disagree about the document frequency of “to.” On leaves 107 and 124, Table 4.2 labels 96,969,056 as tokens while the corresponding case-folding row in Table 5.1 puts that number under nonpositional postings, with 179,158,204 tokens. Omitted both disputed figures. Retained the practical distinction between a token occurrence, an indexed term and a document containing it.

**Scoring checks.** Verified Eq. 6.7 and the distinction between frequency counts (leaf 155), Eq. 6.12 and the asymmetric weighting in Example 6.4 (161), the precision, recall and F denominators (192–193), average precision and graded gain (197, 200), pooling (201), Table 8.2 (202) and Exercise 8.10 (204–205). Table 8.2 prints 630/800 as 0.7878. Recalculation gives 0.7875, expected agreement 0.6653125 and κ ≈ 0.77591. The rounded κ is consistent. Retained the method and competing marginal conventions. The reference independently solves Exercise 8.10. It does not present a classroom exercise as an empirical finding.

**Middle chapters.** Verified Rocchio and the second-collection test (PDF leaves 219, 223), graded coverage and INEX cutoff effects (249–251), cost signs and query-term odds (259, 262), BM25 controls (270) and language models (280, 282–283, 288). Eq. 12.8 uses document subscripts where the fixed query and Eqs. 12.12–12.13 require query occurrences. Eq. 12.14 labels the divergence with the arguments in the opposite order to the distribution weighting the sum. Used the later worked likelihood and retained only the cross-query limitation for divergence scores.

**Classification and grouping checks.** Reconciled the lost class-complement bars and table columns against Examples 13.1–13.2 (PDF leaves 298, 301), Tables 13.8–13.9 (319) and Table 14.5 (345). Checked the slack penalty (364), pairwise preference direction (382), false merges and false splits (396), soft assignments conditional on document (407), negative-distance inversion (429) and the Hurricane Dolly title (434). Reduced-rank retrieval keeps the construction. Omitted the error value in Eq. 18.16 (448), which gives only the first omitted singular value for Frobenius error. On a 3 × 3 identity and rank-one diagonal truncation, Eq. 18.15 gives √2 while that singular value is 1. Also omitted Example 18.4’s mislabeled numerical reconstruction (452). Its displayed first entry −1.62 is consistent with multiplying 2.16 by −0.75 before applying U.

**Web checks.** Verified index tiers and the direction of the overlap ratio (PDF leaves 471–472), the distinction between exact matches and shingling and the single-link implementation (475, 478), exclusion checks at fetch (484), the jump parameter (502) and the two HITS update directions and base set (512, 515). The index-size example solves a hypothetical exercise with uniform draws.

**Reading and selection.** Followed all 28 successive Markdown slices, lines 1–31,622, including opening material, exercises, bibliography and indexes. Used chapter and printed page numbers. Slices presented prose with link and repeated page furniture suppressed. Checked selected layouts against rendered PDF leaves, without reconstructing every chart, formula or cross-index entry. No known missing substantive chapter.

| Material | Method and disposition |
| --- | --- |
| Chapters 1–5 | Retained set logic, token processing, positional evidence, spelling, indexing lifecycle and loss of searchable distinctions. Condensed sorting, compression codes, memory and disk estimates to effects on access or preservation. |
| Chapters 6–8 | Retained fields, zones, vector scores, approximate candidates, test collections, metrics, assessor disagreement, marginal relevance, user utility and snippet limits. Omitted engineering routines and historical implementation timings. |
| Chapters 9–12 | Retained feedback, expansion, independent comparison, structure, loss-sensitive ranking, term odds, BM25, likelihood and smoothing. Condensed alternative models to assumptions that affect what can match. |
| Chapters 13–15 | Retained event models, class structure, selection, held-out tests, averaging, classifier choice and learned ranking. Left optimization proofs and software tutorials to the original. |
| Chapters 16–18 | Retained flat and hierarchical procedures, stability, pair errors, labels and latent-space limitations. Omitted exhaustive complexity arguments and problematic approximation values. |
| Chapters 19–21 | Retained coverage assumptions, duplicate candidates, crawl selection, link evidence and manipulation. Dropped historical product defaults and network engineering constants as current instructions. |

**Two additional probes.** Outside the primary precision and recall work, Fig. 4.8, p. 81 (PDF leaf 118) shows permissions intersecting a hit set. A known item can disappear for one reader. Section 8.7, pp. 172–173 (209–210) shows how a cached prefix can lose the deciding passage or retain obsolete material. Confirm the relevant version and inspect the passage before recording a negative.

**Direct-statement review and routing.** Checked numerators, denominators, scope and empirical qualifications against the original. Attributed disagreements to the studies as reported in the textbook. Separated the desk’s source-lineage procedure from the authors’ index optimization. Load for suspected retrieval failure, comparative query tests, ranking or grouping. Section 19.6 allows suppressing similar pages to save indexing cost. When a correction could change a conclusion, keep separate version records and group only the search display.

### B19 · The Discipline of Organizing

**Scope.** Evidence Audit already records authorship, version, date, scope and upstream owner. The missing work is to model the resources, relationships, classifications and interactions that make such distinctions recoverable. Corrections & Coverage retains responsibility for tracing the effects of a revision.

**Conversion check.** The fourth professional edition has 1,519 PDF leaves. A mechanical check divided normalized text from each PDF page into nonoverlapping 20-character windows and searched for them in the normalized Markdown. In each of the twelve chapters, including the case studies (PDF leaves 27–1118), at least 99.8% matched to the displayed precision. The index (leaves 1283–1517) matched at 55.4%. These figures test text transfer only. The index supplies no substantive claim.

**Early original checks.** Confirmed the original-order rule (PDF leaf 105), levels of measurement (200), endpoint histogram (218) and transcription method (243). Leaf 200 incorrectly defines a mean by zero total absolute deviations. Omitted that parenthesis. Leaf 218 infers a scale ceiling from a spike. The reference treats the cause as a hypothesis requiring instrument documentation.

**Identity checks.** Verified the diagram at PDF leaf 348, including the 1993 Dover example, and note 6 on 346. The note groups translations broadly. Retained the four levels as presented, qualified the grouping for evidence work and avoided asserting a current cataloging rule. Confirmed the anomalous recap definition of recall on 394. Cross-checked the denominator from Manning, Raghavan and Schütze §8.1.

**Relation and category checks.** Inspected the claims about transitivity and equivalence (leaf 535), Tillett and Smiraglia's lists (592), recall again (678) and the A/B change in the prose surrounding Bayes' rule (701). Restricted chaining to validated relations. Symmetry and transitivity alone do not guarantee reflexivity over an entire domain. The reference retains the classification principle without copying the reversed symbol labels. Chapter 7 repeats the raw-count treatment of recall.

**Representation checks.** Confirmed the five-step order for facet design on leaf 792. Leaves 873 and 879 show irregular XML including mismatched tags and an incomplete attribute. Preserved the distinction between serialization, structure and meaning without offering the snippets as valid code. Verified the role-loss example on leaf 937 and the precision and recall calculation on leaf 963. Chapter 10 aligns with Manning et al. and resolves the internal conflict. On leaf 1058 the original image supplies the Higher Taxonomy crosswalk missing from the Markdown text. Preserved the reported usability finding with its limits.

**Reading and selection.** Read all 43 successive Markdown slices, lines 1–36,978 including case studies, glossary, bibliography, index and colophon. Reading text suppressed links and repetitive page furniture. The reference uses PDF leaves and the continuous section numbers for individual cases. Checked selected layouts, without reconstructing all diagrams or index entries. No known missing substantive chapter.

| Material | Method and disposition |
| --- | --- |
| Chapters 1–3 | Kept the model, design questions and selection, organization, interaction and maintenance decisions. Reduced the many physical analogies and institutional histories to differences affecting access and persistence. |
| Chapters 4–6 | Kept identification, time, provenance, a seven-step description process, relationship analysis and bibliographic families. Condensed media-specific signal processing and graph calculations to the distinctions they preserve. |
| Chapters 7–8 | Kept tests of membership, similarity, warrant, bias, hospitality, facet design and computational grouping. Left detailed classifier comparison to the retrieval reference. |
| Chapters 9–10 | Kept representation choice, constraints, semantic mapping, interoperability, evaluation and context. Dropped syntax tutorials and software-specific defaults. |
| Chapters 11–12 and back matter | Kept traceability and migration, CalBug, configurable editions, shared news and the publisher's usability tests. Other cases illustrate the same design questions with different resources. Omitted their contingent implementation advice. Kept the colophon's account of transclusion for source dependence. |

**Two additional probes.** MacFarland (§83, especially PDF leaf 1061) shows that headlines can vary across local editions even with one underlying story. Check textual lineage before counting corroboration. Paul (§94, especially leaf 1118) recommends preserving a publisher's distinctive categories while simplifying navigation. Test user-facing labels separately from exchange codes. Checked both pages and the colophon's production description (1518) in the original PDF.

**Direct-statement review and routing.** Distinguished a measured usability outcome with no reported effect size from a proposed publisher redesign. Attributed chapter contributions and case decisions separately. Qualified explicit numerical and conceptual problems above. Use this module when deciding what counts as one item, which metadata changes are reversible and which interaction a classification should enable. When an indexing policy suppresses near duplicates, restore material versions for verification. Retrieval §19.6 addresses index economy. Chapters 3–4 here supply the separate preservation and provenance tests.

## 2026-12-26 · Witnesses, classification and online context

The [additional manifest](intake-sources.json) pairs each supplied English Markdown and original with an English reference. English remains the default for the core and ordinary replies, subject to explicit requests for another language. No language override applied here.

**Reading and prior coverage.** Read both earlier references and preserved them intact. Glushko’s chapters 7 and 12 already touch cause-of-death classification and versions of newspapers. Bowker and Star supply the distribution of residuals, data entry and the actual politics of classification. Manning, Raghavan and Schütze supply near-duplicate detection and retrieval measures. The new work tests dependence in testimony after retrieving it. No prior standalone distillation was listed. The advisor’s count of transmission paths, wire-service illustration, reverse image search and comparison of independent intake systems are applications. The tension between quick orientation and exact recovery is resolved according to the claim at stake.

The [ledger](intake-reading-ledger.json) records one-based inclusive Markdown slices. The [report](intake-reading-report.json) counts embedded blanks, unique and repeated lines and estimates costs on the displayed text after condensing spaces, removing markup and suppressing link targets. Structural probes, search hits and original checks are separate. All five, ten and eleven numbered chapters respectively are represented through targeted selections. No full conversion check is implied. The structural probe found no code material requiring extraction. Possible formatting rows in the two later works did not replace the original table and image checks.

### Howell and Prevenier · reference-howell-prevenier-from-reliable-sources.md

Visually checked PDF images 5–6, 73 and 82–86, including the footnote and continuation of the Watergate example. The ordering of the 19th-century proposals matters. Only the second and sixth are described as uncontroversial. The authors’ reservations and the unresolved wording of the Glaspie conversation limit the force of an appeal to common sense.

Chapter I retains source types, archival survival, oral controls and the possibility that coverage itself affects the event (506–508, 534, 646, 660, 758, 770–772, 852). Chapter II separates authenticity from reliability and retains all seven questions, including the split between intellectual, juridical and material authorship (908, 932, 956, 1124–1148 and selected passages within 1174–1318). Chapter III treats comparison, silence, sufficiency and significance (selected passages within 1350–1570). Chapters IV–V qualify interpretation through language, reception and competing positions on knowledge (1650, 1826, 1954, 2236, 2358, 2480–2482). The rereads recovered passages cut off in the initial display and checked chapter order, authority, alternative explanations and the queen’s roles. The additional effect of reporting on events and the limited authority of an eyewitness both constrain claims of independence. Archaeological technique, statistical derivations, individual historical schools, the full inventory of causes and the research bibliography fall outside the witness inquiry.

### Bowker and Star · reference-bowker-star-sorting-things-out.md

Checked the 396-image PDF for the paperback notice on image 6 and infrastructural inversion on 48. Inspected images 163–164 for the Berlin numbers and residual classifications. The reread confirms that unqualified bronchitis has its own count. Neither the scan nor the Markdown permits allocation to acute and chronic cases.

The opening and chapter 1 retain four themes and convergence (654, 3920–4198 in selections). Chapters 2–4 contrast classification principles, staffing, nomenclature and coding tradeoffs (4442, 6432, 6450–6452, 7580–7582, 7712–7730, 7792, 7896–7918). A further finding at 6576 and 6590 explains persistence through the desire for comparable series. Chapters 5–6 connect torque and imposed reclassification to biographical change (8552, 9094, 9468–9482, 9530). Chapters 7–8 retain invisible work and beneficial forgetting alongside loss (10082–10086, 10122–10126, 10252, 10346–10354). Chapters 9–10 distinguish boundary objects, infrastructure and design (10942, 11038–11040, 11130–11134, 11542 and selections within 11614–11702). Making work visible can expose it to surveillance. The ICD chronology, technical case histories, maps and interview detail were condensed to effects on interpretation.

### Caulfield and Wineburg · reference-caulfield-wineburg-verified.md

Checked the original EPUB publication block, SIFT formulation, lateral reading, video chapter and notes (items 0005, 0008, 0011, 0015 and 0022). Visually compared figures 8.3–8.4. The cameras appear in both. The date reread at 2580 keeps the book’s February 8 posting date and avoids relying on differing references to the later onset of invasion.

Chapters 1–4 retain all SIFT moves, inexpensive signals, misleading queries, the Lexington conflict and lateral reading (selections within 802–1029, 1230–1239, 1384, 1571–1580, 1655–1664, 1719–1725). The acronym uses other coverage. Its section emphasizes better coverage. Chapters 5–7 include trust compression, retractions, scholarly reception, Wikipedia and weaker findings with stronger study designs (1889–1893, 2001–2003, 2027, 2098–2110, 2194, 2251, 2395–2399, 2464). Chapters 8–11 and the postscript cover cropping, dates, lost ad disclosures, surprise that rehabilitates a source, critical ignoring and generated prose (2566–2588, 2614–2639, 2828, 2890–2892, 2958, 3036–3046, 3089–3102). Changing interfaces, the histories of sponsors and substantive political or health judgments were omitted. The case tests context only.

### Direct statements and allocation

Reviewed each new reference against those locations. Named authorities and contested positions remain attributed. The source examples preserve the earlier uncertainty in the testimony, the uncertainty within unqualified entries and the distinction between visible cameras and an inference about staging.

The working allowance of 2,600 estimated tokens triggered review of input above four times that amount for each book. Retained the extra checks for voices, limitations, numerical labels, historical order and dates. The editorial ranges keep the references focused on these questions. The core exceeds the 2,975 estimate to give procedures for disputed attributions, image context and absences before loading. Estimates omit core frontmatter. Body excludes headings and the opening source block or the core loading note. Rounding and separators affect the totals.

| File | Planned whole file | Actual whole file | Body | Headings | Source or routing |
| --- | ---: | ---: | ---: | ---: | ---: |
| Howell and Prevenier | 2,400–3,000 | 2,665 | 2,490 | 73 | 97 |
| Bowker and Star | 2,400–3,000 | 2,619 | 2,431 | 90 | 93 |
| Caulfield and Wineburg | 2,400–3,000 | 2,727 | 2,526 | 78 | 118 |
| SKILL.md before evaluation revisions | 2,900–3,500 | 3,262 | 2,688 | 52 | 518 |

### Development revision 1

The earlier [development record](intake-attempt1-report.json) motivated this additional instruction. The suite remained fixed.

> For retrieval audits, label the unit being counted, its version and the universe of relevant items. Always qualify the denominator. With a partial list, report recall against known positives only. Missing relevant items outside the results can lower actual recall, while unjudged hits may also change the numerator and precision. Separate an edition mismatch from unassessed relevance. Show how the counts would change before comparing two searches.

### Evidence after the loss of a record

The [initial reserved set](first-intake/acceptance-final-report.json) showed that the advisor correctly declined to infer a count after an archive loss but stopped there. It now requires the next verifiable record, another custody chain and a conclusion if no trace survives. All four exposed groups moved to development. The new edition, website, bridge and quotation scenarios were fixed before this revision. The [previous suite](first-intake/acceptance-suite.json) and its case scores remain available.

### Development revision 2

The [nine-case development run](intake-attempt2-report.json) recovered the archival check but omitted the effect of an incomplete relevance set in an otherwise correct calculation. The revised method reports recall under a changed denominator before optional hit-level ranges, then considers edition status and independent observations. For example, six of eight known relevant documents gives 75% coverage of that list. If another document missed by both search and assessment is relevant, recall falls to six of nine. This sensitivity calculation illustrates a possible change in coverage. It supplies no evidence that a ninth item actually exists.

## Runtime and source allocation

The expanded English skill uses an estimated 3,613 tokens against a planning estimate of 2,975. Its instructions cover the decisions shared across cases. Source-specific support stays in the files below. Whole-file lengths are estimates. Actual retrieval volumes are reported with the [evaluation](evaluation.md). The [intake manifest](intake-sources.json) records edition, language and fingerprints separately from the earlier collection. The [reading report](intake-reading-report.json) summarizes selected reading windows. This intake used targeted checks, including comparison to the original editions.

| Added reference | Estimated tokens | Reading IDs |
| --- | ---: | --- |
| [Sorting Things Out: Classification and Its Consequences](../references/reference-bowker-star-sorting-things-out.md) | 2619 | bowker-star-sorting-things-out |
| [Verified: How to Think Straight, Get Duped Less, and Make Better Decisions about What to Believe Online](../references/reference-caulfield-wineburg-verified.md) | 2727 | caulfield-wineburg-verified |
| [From Reliable Sources: An Introduction to Historical Methods](../references/reference-howell-prevenier-from-reliable-sources.md) | 2665 | howell-prevenier-from-reliable-sources |
