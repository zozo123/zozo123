# Yossi Eliaz

**Principal Engineer, AI Systems&nbsp;· [Incredibuild](https://incredibuild.com/)**&nbsp;· PhD&nbsp;Physics&nbsp;· HIT&nbsp;Senior&nbsp;Lecturer

[incredibuild.com](https://incredibuild.com/) · [islo.dev](https://islo.dev/) · [Collected Works](https://zozo123.github.io/) · [Factories & Observatory](https://zozo123.github.io/#factories) · [Professional Site](https://yossieliaz.netlify.app/) · [Google Scholar](https://scholar.google.com/citations?user=NL1ZyOgAAAAJ) · [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/)

[Systems & Proof](#selected-systems--production-proof)&nbsp;· [Papers & Preprints](#papers-preprints--manuscripts)&nbsp;· [Upstream OSS (174)](#upstream-open-source-contributions)&nbsp;· [Science & Benchmarks](#benchmarks-prototypes--science)&nbsp;· [Talks & Teaching](#talks-2026--teaching)

> **Thesis:** When coding and research agents generate changes faster than humans can review them, the bottleneck moves from token generation to **trustworthy execution** — containing side effects, preventing stale workspace reads, cutting CI and build wait time, and separating execution fan-out from independent statistical or formal verification.

---

## Selected systems & production proof

| Layer | Project | Mechanism & verified scope | Status / evidence |
| --- | --- | --- | --- |
| **Execution isolation** | **[Apache Airflow `SandboxToolset`](https://github.com/apache/airflow/pull/68847)** | Shell/file tools run generated agent code outside worker processes + Islo, Boat, OpenSandbox, and OpenShell backends | **Merged upstream** ([22 Airflow PRs](UPSTREAM.md#apacheairflow--22-merged)) |
| **Agent shell containment** | **[sandboxed-shell](https://github.com/zozo123/sandboxed-shell)** | Plugin hook routes each agent shell call (Snowflake CoCo CLI, Claude Code) to an OpenShell sandbox working on a copy of the checkout; only the shell tool is routed | **Merged in Snowflake Labs** ([coco-skills #130](https://github.com/Snowflake-Labs/coco-skills/pull/130)) · [Snowflake guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/) |
| **Workspace concurrency** | **[ForgeFS](https://github.com/zozo123/forgefs)** | BLAKE3 content-addressed workspaces: snapshot-pinned sessions, check-in refusal on stale reads, and conflict-preserving forks | **Pre-1.0 Rust CLI (`v0.4.0`)**, crash-tested durability; not POSIX/FUSE |
| **Build & review integrity** | **[Bazel](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** | Deterministic `bazel-distfile.tar` ordering, remote-execution Merkle scratch buffer, paginated fail-closed review labeling | **7 landed via Copybara** ([`f4f4888`](https://github.com/bazelbuild/bazel/commit/f4f488825e40319f242ff84a50704c59966a4d34), [`a7c4e98`](https://github.com/bazelbuild/bazel/commit/a7c4e98c00c26cdb7461662a961fc161c87b0fce), [`d97111e`](https://github.com/bazelbuild/bazel/commit/d97111e4712b104c726fb66f7963434cb0457fcc)) |
| **Formal & kernel grading** | **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)** | 6 Linux & eBPF agent tasks (Harbor format) graded by CBMC proofs, model checking, and in-kernel tests (accepted: `0/71` wrong, `85/85` correct runs) | **Open suite** ([live site](https://zozo123.github.io/deltaos-gym/), per-reward receipts) |
| **Agent & CI wait profiling** | **[Wasted Cycles](https://github.com/zozo123/wasted-cycles)** & **[Cache Is King](https://github.com/zozo123/cache-is-king)** | Local Go profilers exposing build, test & CI waits in Codex/Claude/Cursor agent traces, BuildKit layer invalidation, and Linux page-cache refaults | **Go CLIs (`v0.6.1`, `v0.1.0`)**, local traces & kernel counters |
| **Approval-gated workflows** | **[SWFactory](https://github.com/zozo123/ariflow-swfactory)** | Issue-to-reviewed-PR orchestration that keeps approved intent, test results, and review evidence with each change | **Alpha** (local replay, no model calls; [run modes](https://github.com/zozo123/ariflow-swfactory#choose-a-run) · [methodology](https://zozo123.github.io/liquid-software-factory/) · [physics](https://zozo123.github.io/physics-of-software-factories/)) |

---

## Papers, preprints & manuscripts

### Forkable compute, sandboxes & agent verification

| Paper | Venue / Date | Core idea & scope | Artifacts |
| --- | --- | --- | --- |
| **Evidence-Aware MapReduce for Forkable Compute** | `arXiv:2607.09689` · 2026 | Snapshot-forked branches share prompts, repos, and ancestors, so naive pooling mistakes repetition for agreement. Introduces a reduction contract over standard, associative inverse-information (Gaussian/Wald) pooling: strict `evidence_ids` overlap refusal, fork lineage, and a residual Δ (Cochran's *Q* in the scalar case). | [arXiv](https://arxiv.org/abs/2607.09689)&nbsp;· [PDF](https://arxiv.org/pdf/2607.09689)&nbsp;· [Explorer](https://zozo123.github.io/boltzmann-mapreduce/#explorer)&nbsp;· [Code](https://github.com/zozo123/boltzmann-mapreduce) |
| **Speculative Sandboxes for Agentic Development: When to Fork, What to Verify, and When to Stop** | Cambridge SRG companion · Oct 2026 | Separates hard state/fidelity/authority admission gates from speculative economics, correlated-success conditional chain rules, and controller-authenticated receipts. Finite-world model & audited equations; runtime gains unmeasured. | [5-page PDF](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/acceptance-aware-forkable-compute.pdf) · [Math Audit & Ref](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes) |
| **Evidence Frontiers: Physics-Guided Speculative Sandboxes for Agentic Development** | Cambridge SRG follow-up · Oct 2026 | Decouples a private *execution frontier* from a controller-owned *trusted evidence frontier*, connecting committor/value-of-information scheduling and paired common-random-number designs, where correlation helps causal comparisons but hurts independent-evidence claims. Theoretical design + equation audit. | [4-page PDF](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/physics-guided/evidence-frontiers.pdf) · [Equation Audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes/physics-guided) |
| **Your Agent Escaped Without Escaping the Sandbox** | Zenity Summit companion · Oct 2026 | Replayable scripted-agent bubblewrap/mount/loopback-HTTP controller study across the four sandbox doors (*key, folder, wire, verdict*) showing how workspace edits can invert a read-only checker unless truth lives outside. | [Paper PDF](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf)&nbsp;· [Deck & Lab](https://github.com/zozo123/nyc-talk) |

### Computational science, genomics & physics

| Manuscript / publication | Venue | Focus & role | Record |
| --- | --- | --- | --- |
| **A unique malignant cell type per patient tumor encoded in each cancer cell transcriptome** | *iScience* · 2026 | Coauthor (methodology & computational analyses across 14 cancer types) | [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13010111/) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/41884004/) · [DOI](https://doi.org/10.1016/j.isci.2026.115139) |
| **CaXML: Chemistry-informed machine learning explains mutual changes between protein conformations and calcium ions…** | *Protein Science*&nbsp;· 2025 | Coauthor; structural and topological ML for calcium-binding proteins | [Wiley](https://onlinelibrary.wiley.com/doi/10.1002/pro.70023) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/39865355/) |
| **Continuation Geometry Resolves Apparent Branch Splitting in Unequal-Mass Three-Body Orbits** | Letter manuscript (WIP, with Ori Chamo) | 60-digit Floquet stability (+1 & Krein Hamiltonian–Hopf) and continuation over the Li–Li–Liao catalog ([arXiv:2007.10184](https://arxiv.org/abs/2007.10184)); completeness not claimed | [Code & LaTeX](https://github.com/zozo123/threebody-closing-the-open) |

<details>
<summary>Earlier publications (2018–2023): 9 peer-reviewed papers, 1 preprint & PhD dissertation</summary>

- **Chromatin alternates between A and B compartments at kilobase scale for subgenic organization** — *Nature Communications* (2023) · [Nature](https://www.nature.com/articles/s41467-023-38429-1) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/37280210/)
- **The ENCODE uniform analysis pipelines** — *bioRxiv / Research Square* (2023) · [bioRxiv](https://doi.org/10.1101/2023.04.04.535623) · [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10371165/)
- **OffRisk: a Docker image for annotating CRISPR off-target sites in the human genome** — *Bioinformatics Advances* (2023) · [Oxford Academic](https://academic.oup.com/bioinformaticsadvances/article/3/1/vbad138/7295524) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/37840905/)
- **CTCF loss has limited effects on global genome architecture in Drosophila despite critical regulatory functions** — *Nature Communications* (2021) · [Nature](https://www.nature.com/articles/s41467-021-21366-2) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/33579945/)
- **A genome-scale CRISPR Cas9 dropout screen identifies synthetically lethal targets in SRC-3 inhibited cancer cells** — *Communications Biology* (2021) · [Nature](https://www.nature.com/articles/s42003-021-01929-1) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/33767353/)
- **Forecasting Avalanches in Branched Actomyosin Networks with Network Science and Machine Learning** — *Journal of Physical Chemistry B* (2021) · [ACS](https://pubs.acs.org/doi/10.1021/acs.jpcb.1c04792)
- **The role of the Arp2/3 complex in shaping the dynamics and structures of branched actomyosin networks** — *PNAS* (2020) · [PNAS](https://www.pnas.org/doi/10.1073/pnas.1922494117) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/32354995/)
- **Insights from graph theory on the morphologies of actomyosin networks with multilinkers** — *Physical Review E* (2020) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/33466104/)
- **Drug-induced PD-L1 expression and cell stress response in breast cancer cells can be balanced by drug combination** — *Scientific Reports* (2019) · [Nature](https://www.nature.com/articles/s41598-019-51537-7) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/31641154/)
- **Impact of hydrodynamic interactions on protein folding rates depends on temperature** — *Physical Review E* (2018) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/29776093/)
- **Physics of Self-assembly in Complex Matter** — PhD Dissertation, University of Houston (2020) · [ProQuest](https://search.proquest.com/openview/04865b477093cbcba3aecd4d02eb4dab/1?pq-origsite=gscholar&cbl=18750&diss=y)

</details>

---

## Upstream open-source contributions

**167 merged authored PRs** via [GitHub search](https://github.com/search?type=pullrequests&q=author%3Azozo123+is%3Apr+is%3Amerged+-user%3Azozo123+-user%3Aislo-labs+-user%3AIncredibuild-RND+-user%3AEASS-PART-A-2026-X+-user%3AEASS-HIT-PART-B+-user%3AEASS-HIT-PART-A-2024-CLASS-V+-user%3AQuBind), plus **[7 Bazel PRs](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** landed through Copybara (**174 landed total** across **40 external repositories**; **139 in 2026** — verified December 9, 2026). [Full ledger, 12 open PRs, and counting methodology](UPSTREAM.md).

| Ecosystem | Landed | Representative contributions |
| --- | ---: | --- |
| **[apache/airflow](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** | 22 | [`SandboxToolset` (#68847)](https://github.com/apache/airflow/pull/68847), [Islo](https://github.com/apache/airflow/pull/71672) / [Boat](https://github.com/apache/airflow/pull/71725) / [OpenSandbox](https://github.com/apache/airflow/pull/71676) / [OpenShell](https://github.com/apache/airflow/pull/73961) backends, zstd CI stashes & snapshots ([#73997](https://github.com/apache/airflow/pull/73997), [#74173](https://github.com/apache/airflow/pull/74173)), Databricks Unity `COPY INTO` ([#74191](https://github.com/apache/airflow/pull/74191)), Delta table producer ([#76156](https://github.com/apache/airflow/pull/76156)), deferrable Genie ([#76157](https://github.com/apache/airflow/pull/76157)) |
| **[openclaw/crabbox](https://github.com/openclaw/crabbox/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** & **[openclaw](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** | 70 (66,4) | Delegated sandbox providers, [lease heartbeats (#1707)](https://github.com/openclaw/crabbox/pull/1707), [identity binding (#1158)](https://github.com/openclaw/crabbox/pull/1158), [bounded shards (#2935)](https://github.com/openclaw/crabbox/pull/2935), [HTTP/2 pinned-dispatch SSRF fix (#61777)](https://github.com/openclaw/openclaw/pull/61777), [Docker apt key pinning (#74254)](https://github.com/openclaw/openclaw/pull/74254) |
| **[bazelbuild/bazel](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** | 7 | [Merkle digest scratch buffer (#31993)](https://github.com/bazelbuild/bazel/pull/31993), [fail-closed paginated review labeler (#30359)](https://github.com/bazelbuild/bazel/pull/30359), [reproducible distfile (#30365)](https://github.com/bazelbuild/bazel/pull/30365), [locale-safe SSL monitor (#30363)](https://github.com/bazelbuild/bazel/pull/30363) |
| **[Snowflake-Labs](https://github.com/search?type=pullrequests&q=author%3Azozo123+is%3Apr+is%3Amerged+org%3ASnowflake-Labs)** | 2 (1,1) | [`sandboxed-shell` plugin for CoCo CLI (#130)](https://github.com/Snowflake-Labs/coco-skills/pull/130): agent shell commands run in an OpenShell sandbox; [published Snowflake guide (#3737)](https://github.com/Snowflake-Labs/sfquickstarts/pull/3737) |
| **[nushell/nushell](https://github.com/nushell/nushell/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[omnigent](https://github.com/omnigent-ai/omnigent/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[zed](https://github.com/zed-industries/zed/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[monty](https://github.com/pydantic/monty/pull/147)** | 14 (7,4,2,1) | Parallel `fmt`/Clippy CI, crate-only caching, `par-each` deadlock fix; Databricks expired-login exit status ([#10845](https://github.com/omnigent-ai/omnigent/pull/10845)), `bwrap` helper lifetime ([#10058](https://github.com/omnigent-ai/omnigent/pull/10058)); `sccache` path normalization & SSH quoting |
| **[sqlfluff](https://github.com/sqlfluff/sqlfluff/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[balena-engine](https://github.com/balena-os/balena-engine/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[straw](https://github.com/aidenlab/straw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[27 others](UPSTREAM.md)** | 59 (13,11,5,30) | Databricks SQL rules (`STRUCT` [#7735](https://github.com/sqlfluff/sqlfluff/pull/7735), `_metadata` [#7732](https://github.com/sqlfluff/sqlfluff/pull/7732)) & SparkSQL ([#7728](https://github.com/sqlfluff/sqlfluff/pull/7728)); Docker/runc builds; Hi-C genomics packaging; authored [Apache Spark UDF dispatch commit](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232) |

**Databricks, Snowflake & data-platform ecosystem:** Landed integrations span **Unity Catalog** (`COPY INTO` dataset events, [Airflow #74191](https://github.com/apache/airflow/pull/74191)), **Delta Lake** ([table version producer #76156](https://github.com/apache/airflow/pull/76156)), **Databricks Genie** ([resumable deferrable operator #76157](https://github.com/apache/airflow/pull/76157)), **SQLFluff** Databricks/SparkSQL grammar & rules ([#7735](https://github.com/sqlfluff/sqlfluff/pull/7735), [#7732](https://github.com/sqlfluff/sqlfluff/pull/7732), [#7728](https://github.com/sqlfluff/sqlfluff/pull/7728)), **Omnigent** Databricks expired-login handling ([#10845](https://github.com/omnigent-ai/omnigent/pull/10845)), **Apache Spark** controlled UDF dispatch ([`56da062`](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232)), and the **Snowflake** CoCo CLI sandboxed shell ([plugin #130](https://github.com/Snowflake-Labs/coco-skills/pull/130), [guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/)), alongside [islo-observability-demo](https://github.com/zozo123/islo-observability-demo) (Datadog, Metaplane, Databricks & Airflow) and open Spark UDF / Databricks SDK patches in the [ledger](UPSTREAM.md).

---

## Benchmarks, prototypes & science

Empirical measurements are listed separately from scoped prototypes and scripted simulations ([all 75 active original projects](PROJECTS.md)):

- **Empirical compute, genomics & an open-problem catalog:** **[Reference Broadcast by VM Snapshot](https://github.com/zozo123/genomics-sandboxes)** (24-chromosome GRCh38 scatter-gather via CoW snapshot/fork; [live receipts](https://zozo123.github.io/genomics-sandboxes/)) · **[T2T vs GRCh38](https://zozo123.github.io/t2t-vs-grch38/)** (per-chromosome composition & CpG-rule windows) · **[Open Physics Problems](https://zozo123.github.io/open-physics-problems/)** (112 tagged open problems & sprint protocol).
- **Research prototypes & deterministic benchmarks:** **[Gemma System One](https://github.com/zozo123/gemma-to-jev)** (Rust/Candle typed-decision inference with documented semantic-isolation caveat) · **[SuperFly](https://github.com/zozo123/fly-fruit-fly)** (connectome-wired RNN flight controller, `5/10` test flights) · **[GULI-SET](https://github.com/zozo123/GULI-SET)** (synthetic deterministic benchmark for evidence laundering; shipped scores are calibration and sanity baselines, not blind LLM results) · **[Meta-harness on Islo](https://github.com/zozo123/meta-harness-on-islo)** (deterministic 5-task scripted simulation; not an LLM benchmark) · **[zozoBrain](https://github.com/zozo123/zozoBrain)** (hand-written 2,499-parameter decision network with verified edit history).

---

## Talks (2026) & teaching

| Talk | Venue | Focus & materials |
| --- | --- | --- |
| **The Sandbox Is the Agent Runtime: What Breaks When Execution Becomes Disposable** | LLMday NYC · Oct 2026 | Lessons from thousands of disposable environments ([event page](https://llmday.com/2026-nyc-q4/)) |
| **Your Agent Escaped Without Escaping the Sandbox** | Zenity AI Agent Security Summit · Oct 2026 | Four doors: key, folder, wire, verdict ([paper PDF](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf), [repo](https://github.com/zozo123/nyc-talk)) |
| **Forkable Sandboxes: The Runtime Layer for AI Software Factories** | Cambridge SRG Seminar&nbsp;· Oct 2026 | Forkable isolated environments, receipts & companion papers ([talks.cam](https://www.cst.cam.ac.uk/seminars/list/273181), [repo](https://github.com/zozo123/cam-talk-london-26)) |
| **Graphs of AI Coding: Orchestrating Agentic MapReduce with Airflow's New Sandboxes** | Airflow Summit · Sep&nbsp;2026 | Refactoring codebase DAGs across sandboxes ([recording](https://www.youtube.com/watch?v=54Cfk91HNp8), [slides](https://airflowsummit.org/slides/2026/graphs-of-ai-coding.pdf)) |
| **New Sandbox Provider for Ephemeral Task Isolation** | Airflow Town Hall · Jul&nbsp;2026 | One ephemeral microVM per task attempt ([materials](https://zozo123.github.io/airflow-sandbox-townhall/), [video](https://www.youtube.com/watch?v=cznc1tFYnMI)) |

Computational genomics and physical biology research with Baylor College of Medicine, Rice University, and Harvard Medical School; Senior Lecturer at Holon Institute of Technology (HIT), teaching [Engineering of Advanced Software Solutions (EASS)](https://eass-part-a-2026-x.github.io/lecture-notes/).

[Full writing & talks archive](https://zozo123.github.io/) · [All 75 active projects](PROJECTS.md) · [All 174 landed upstream PRs](UPSTREAM.md) · [Research index](https://yossieliaz.netlify.app/research/) · [CV (PDF)](https://yossieliaz.netlify.app/cv/Yossi-Eliaz-CV.pdf)
