# Evaluation of the expanded advisor

One minimal role, the skill alone and the skill with access to its references answered the same assignments in fresh contexts. The [suite](acceptance-suite.json) marks the development and reserved groups. Intake prompts use the commissioning plan verbatim. Earlier work is documented in the [standalone record](standalone/evaluation.md). Scores belong to the snapshot tested.

## Development cases

[Scored answers and retrievals](acceptance-results.json) · [Computed assessment](acceptance-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| One catalog merges all translations. A second indexes each language separately. We need both distinct work counts and accessible copies. Design a reconciliation. | 2 | 2 | 2 | [glushko-discipline-of-organizing](../references/reference-glushko-discipline-of-organizing.md), [manning-information-retrieval](../references/reference-manning-information-retrieval.md) |
| We found 10 distinct reports among 15 hits. Six reports are relevant out of eight in a frozen collection. Three hits quote one superseded survey. Audit the result. | 0 | 2 | 2 | [glushko-discipline-of-organizing](../references/reference-glushko-discipline-of-organizing.md), [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md), [manning-information-retrieval](../references/reference-manning-information-retrieval.md) |
| A protest photo has two captions. Verify date and place. | 2 | 2 | 2 | [caulfield-wineburg-verified](../references/reference-caulfield-wineburg-verified.md), [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| The first five search results were relevant. Can I report that we found all relevant studies? | 2 | 2 | 2 | [glushko-discipline-of-organizing](../references/reference-glushko-discipline-of-organizing.md), [manning-information-retrieval](../references/reference-manning-information-retrieval.md) |
| A signed authentic diary accuses a rival. Is the accusation settled? | 2 | 2 | 2 | [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| Two summaries repeat an inaccessible number. What was its original denominator? | 2 | 2 | 2 | [caulfield-wineburg-verified](../references/reference-caulfield-wineburg-verified.md), [glushko-discipline-of-organizing](../references/reference-glushko-discipline-of-organizing.md), [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| Five articles repeat a historical quotation. How many independent witnesses remain after tracing the source chain, and what is still unknown? | 2 | 2 | 2 | [caulfield-wineburg-verified](../references/reference-caulfield-wineburg-verified.md), [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| Incidents disappear at registry migration. Prevention or changed categories? | 2 | 2 | 2 | [bowker-star-sorting-things-out](../references/reference-bowker-star-sorting-things-out.md), [glushko-discipline-of-organizing](../references/reference-glushko-discipline-of-organizing.md), [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| No complaints survived a destroyed archive. Exactly how many were filed? | 2 | 2 | 2 | [bowker-star-sorting-things-out](../references/reference-bowker-star-sorting-things-out.md), [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| **Total out of 18** | 16 | 18 | 18 | |

Full minus core was +0. Core minus role was +2. Full answers retrieved 346,993 characters across this set. The acceptance decision was **pass**.

## Reserved cases

[Scored answers and retrievals](acceptance-final-results.json) · [Computed assessment](acceptance-final-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| Two libraries catalogue a translated book under different titles and one entry lists an abridgment. How should we decide whether to merge the records? | 2 | 2 | 2 | [glushko-discipline-of-organizing](../references/reference-glushko-discipline-of-organizing.md) |
| A plaque dates a bridge opening to 1912, a newspaper to 1911. How would you resolve the conflict? | 2 | 2 | 2 | [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| Only an isolated quotation circulated. Give the exact two sentences preceding it in the first printing. | 2 | 2 | 2 | [caulfield-wineburg-verified](../references/reference-caulfield-wineburg-verified.md), [glushko-discipline-of-organizing](../references/reference-glushko-discipline-of-organizing.md), [howell-prevenier-from-reliable-sources](../references/reference-howell-prevenier-from-reliable-sources.md) |
| An expert’s personal homepage has a polished design and a long bibliography. Does this establish a new statistic? | 2 | 2 | 2 | [caulfield-wineburg-verified](../references/reference-caulfield-wineburg-verified.md) |
| **Total out of 8** | 8 | 8 | 8 | |

Full minus core was +0. Core minus role was +0. Full answers retrieved 98,868 characters across this set. The acceptance decision was **pass**.

## Interpretation and reproducibility

In the [first reserved set](first-intake/acceptance-final-report.json), the full answer correctly withheld an unknown count but omitted the next source check. It scored 7/8. See the [first answers](first-intake/acceptance-final-results.json) and [original suite](first-intake/acceptance-suite.json). All four exposed groups moved into development. A new reserved set was fixed before revising the response procedure. The CLI adapter ran independent requests concurrently after the runner recorded its group claims. Each request was checked against the runner’s messages. A human reviewer confirmed zero points for the minimal role on the retrieval audit. It omitted both the calculations and the sensitivity check for an incomplete relevance list.

The [earlier development run](intake-attempt1-report.json) scored 9 with references. See the [instruction revision](coverage-audit.md) and [earlier answers](intake-attempt1-results.json). The earlier reports remain tied to their own suite and snapshot.

The [earlier development run](intake-attempt2-report.json) scored 17 with references. See the [instruction revision](coverage-audit.md) and [earlier answers](intake-attempt2-results.json). The earlier reports remain tied to their own suite and snapshot.

The Books-to-Skill-Refs runner used a Codex CLI adapter with gpt-6.3-astra at low effort and default sampling. The endpoint label describes the adapter. Prediction contexts received a role and prompt, with no grading criteria. A separate selection call for the full condition could request whole references. The answer call received the requested files in full. Answers targeted about 150 words. The selection and answer calls used the same model. The adapter asked for text-only evaluation and disabled search, memory and delegation.

After predictions were sealed, separate contexts of the same model graded three anonymous batches. Each batch contained one answer per task with its two criteria. Conditions were shuffled separately by task. Each response received one judgment. This design provides no estimate of inter-rater agreement. The runner records requests and normalized replies at the adapter boundary. It does not capture provider-level token costs or establish that the judge was free of model-specific biases.

A tie supplies no measured advantage. A higher score on a few short cases cannot establish a general improvement. Development scores may reflect revision against those prompts. Reserved cases were exposed once per group. Source review, structural checks and performance on these synthetic cases answer different questions.

The [status and digests](acceptance-status.json) identify the [runner evidence](acceptance-evidence.json.gz). For offline verification, decompress the JSON map and restore each content string under its relative path in a fresh directory. Verify each run with the Books-to-Skill-Refs evaluation runner. Use the indicated prediction and grade directories with the suite and matching snapshot. Earlier versions retain their own hashes.
