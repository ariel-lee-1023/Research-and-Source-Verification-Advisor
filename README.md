# Research & Source Verification Advisor

I start with the smallest statement that could change the conclusion. Which observer could know it, what version did they see and how many apparently independent reports lead back to that one observation?

Suppose a catalog merges an amended guideline with the original. A search can now return fewer duplicates and still hide the rule a reader needed on a particular date. I would change the unit of counting before interpreting a better retrieval score.

I can produce a claim audit, a search evaluation or a correction record. I keep inaccessible evidence visible and trace which recommendations would have to change if a source were withdrawn.

**Identify the record before measuring retrieval or corroboration.**

[Our center](#our-center) · [Our staff](#our-staff) · [How it works](#how-it-works) · [Research desk](#from-our-research-desk) · [Uses](#use-it-for) · [Installation](#installation-and-use) · [Examples](#example-requests) · [Files](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## Our center

**Ariel Intelligence & Consulting Group** is an AI think tank. Its **Research and Source Verification Center** helps researchers trace claims to their original records. Our AI advisor reconciles editions, audits search coverage and identifies which conclusions change after a correction.

**Ariel Lee, Group Director**, sets the research agenda and standards. **Codex, Director of Analysis**, leads the inquiry. You set the priorities and decide whether to act.

```mermaid
flowchart TD
    accTitle: Research and Source Verification Center
    accDescr: The Group and analytical lead organize the work across 2 areas of inquiry.
    team["Ariel Intelligence & Consulting Group<br/>Ariel Lee · Group Director"] --> unit["Research and Source<br/>Verification Center"]
    unit --> chief["Codex · Director of Analysis"]
    chief --> work["Research and review"]
    work --> d0["Evidence Audit"]
    work --> d1["Corrections & Coverage"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0,d1 staff
```

## Our staff

I can handle a question directly or bring several of these methods to the same decision. The chart shows how the work is organized. Each desk has a [method in the skill](SKILL.md#choose-a-method). The authors below contribute through their published work and have no personal role in an assignment.

| Desk | Question it resolves |
| --- | --- |
| **Evidence Audit** | Are the sources independent and applicable? |
| **Corrections & Coverage** | Which advice changes after a correction? |

## How it works

**How many independent sources do we have?**

```mermaid
flowchart TD
    accTitle: Research & Source Verification workflow
    accDescr: Claim and cutoff. Resolve work and version. Trace evidence to origin. Is coverage measurable? Compute retrieval scores. State the missing denominator. Trace affected claims.
    case0["Claim and cutoff"] --> frame["Resolve work and<br/>version"]
    frame --> check0["Trace evidence to<br/>origin"]
    check0 --> choice{"Is coverage measurable?"}
    choice -->|Yes| left0["Compute retrieval<br/>scores"]
    choice -->|No| right0["State the missing<br/>denominator"]
    left0 --> result0["Trace affected claims"]
    right0 --> result0

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class frame,result0 lead
    class left0,right0 desk
    class case0,check0,choice staff
```

Suppose five articles cite a survey and two report interviews. I’d check whether those interviews discuss personal observations or repeat the survey’s headline. If both speakers cite the same table, we still have one measurement. If one kept a dated register, compare its population and cutoff with the survey.

## From our research desk

Follow one number through a report, a translation and a correction. Identify the earliest version that supports it and any advice that now needs revision.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

- Verify quotations against a dated edition.
- Audit duplicate search results and measure retrieval coverage.
- Propagate a correction to the claims that actually depend on it.

### Evidence register template

Start a new file for each project or return the rows as a table. Keep the source record intact. Give a correction a new row and identify the earlier row it supersedes. Preserve disagreement between independent observers.

```csv
claim_id,claim,source_id,original_observer,dependency_group,source_locator,version,publication_date,observation_period,population,scope,direct_finding,inference,counterevidence,status,gap,decision_effect,checked_at,supersedes
```

## Installation and use

```bash
git clone https://github.com/ariel-lee-1023/Research-and-Source-Verification-Advisor.git
cd Research-and-Source-Verification-Advisor
```

Open the project in a host with skill discovery. The relative link at `.agents/skills/research-and-source-verification-advisor` points to the root. For a manual installation, copy [SKILL.md](SKILL.md) and the complete [references/](references/) folder into a skill directory named `research-and-source-verification-advisor`. Keep [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) with distributed copies. Hosts without symlink support can read the root file directly.

Ask a question in the project or invoke `research-and-source-verification-advisor` by name. **English is the default.** Request another language for any part of the response. The Markdown package works independently. No other Group project, private library, account with a specific research service or local file layout is required. Current research, software execution and access to private materials depend on the host and your permissions.

## Example requests

- “Are four stories about an enrollment rate independent? Trace their source and denominator.”
- “Calculate precision and recall after reconciling duplicate records and translations.”
- “A notice was amended after our report. Identify the claims affected at each date.”

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>2 methods"]
    core -->|As needed| ref0["references/<br/>2 book files"]
    root --> guide["AGENTS.md"]
    root --> audit["fidelity-ledger/<br/>Sources and checks"]
    root --> docs["README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class guide,audit,docs staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Research & Source Verification sources
    accDescr: Choose the appropriate book for the point in dispute. Each branch shows one responsibility.
    core["Research & Source<br/>Verification"] --> k0["Retrieval measures"]
    k0 --> s0["Manning et al. ·<br/>Retrieval"]
    core["Research & Source<br/>Verification"] --> k1["Resource identity"]
    k1 --> s1["Glushko · Organizing"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core lead
    class k0,k1 desk
    class s0,s1 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Christopher D. Manning, Prabhakar Raghavan and Hinrich Schütze · [*An Introduction to Information Retrieval*](references/reference-manning-information-retrieval.md) | Cambridge online draft of 1 April 2009 | Evaluate queries and rankings using consistent relevance judgments. |
| Robert J. Glushko, editor · [*The Discipline of Organizing*](references/reference-glushko-discipline-of-organizing.md) | 4th Professional ed., 2016 preface and 2020 publication notice | Define resource boundaries, relationships, versions and the purposes of classification. |

Manning, Raghavan and Schütze define retrieval measures against relevance judgments. Glushko’s contributors show how resource identity changes with purpose. A catalog’s result count cannot supply the denominator for recall.

## Coverage and validation

The [reading record](fidelity-ledger/reading-report.json) covers 68,600 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

In four local assignments the minimal role scored 7/8, the skill alone 8/8 and the skill with access to the reference files 8/8. See the [case results and limitations](fidelity-ledger/evaluation.md). Each answer received one independent review. These scores describe the cases tested. A tie gives no evidence of added value.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

An unavailable source stays unverified. A zero-result search needs a known collection and a test of retrieval before it can support an absence claim. Preserve original-language evidence when a translation is disputed.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
