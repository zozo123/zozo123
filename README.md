# Yossi Eliaz

**Principal Engineer, AI Systems · [Incredibuild](https://incredibuild.com/)** &nbsp;·&nbsp; PhD Physics · HIT Senior Lecturer

[incredibuild.com](https://incredibuild.com/) · [islo.dev](https://islo.dev/) · [Collected Works](https://zozo123.github.io/) · [Factories & Observatory](https://zozo123.github.io/#factories) · [Professional Site](https://yossieliaz.netlify.app/) · [Google Scholar](https://scholar.google.com/citations?user=NL1ZyOgAAAAJ) · [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/)

[Systems & Proof](#selected-systems--production-proof) · [Papers & Preprints](#papers-preprints--manuscripts) · [Upstream OSS (171)](#upstream-open-source-contributions) · [Science & Benchmarks](#benchmarks-prototypes--science) · [Talks & Teaching](#talks-2026--teaching)

> **Thesis:** When coding and research agents generate changes faster than humans can review them, the bottleneck moves from token generation to **trustworthy execution** — containing side effects, preventing stale workspace reads, cutting CI and build wait time, and separating execution fan-out from independent statistical or formal verification.

---

## Selected systems & production proof

| Layer | Project | Mechanism & verified scope | Status / evidence |
| --- | --- | --- | --- |
| **Execution isolation** | **[Apache Airflow `SandboxToolset`](https://github.com/apache/airflow/pull/68847)** | Shell/file tools run generated agent code outside worker processes + Islo, Boat, OpenSandbox, and OpenShell backends | **Merged upstream** ([22 Airflow PRs](UPSTREAM.md#apacheairflow--22-merged)) |
| **Workspace concurrency** | **[ForgeFS](https://github.com/zozo123/forgefs)** | BLAKE3 content-addressed workspaces: snapshot-pinned sessions, check-in refusal on stale reads, and conflict-preserving forks | **Pre-1.0 Rust CLI (`v0.4.0`)**, tested durability; not POSIX/FUSE |
| **Build & review integrity** | **[Bazel](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** | Deterministic `bazel-distfile.tar` ordering, remote-execution Merkle scratch buffer, paginated fail-closed review labeling | **7 landed via Copybara** (`f4f4888`, `d97111e`, `a7c4e98`) |
| **Formal & kernel grading** | **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)** | 6 Linux & eBPF agent tasks (Harbor format) graded by CBMC proofs, model checking, and Linux kernel verifier (`0/71` wrong accepted; `85/85` valid) | **Open suite** ([live site](https://zozo123.github.io/deltaos-gym/), per-reward receipts) |
| **Agent & CI wait profiling** | **[Wasted Cycles](https://github.com/zozo123/wasted-cycles)** & **[Cache Is King](https://github.com/zozo123/cache-is-king)** | Local Go profilers exposing Codex/Claude/Cursor CI stalls, BuildKit layer invalidation, and Linux page-cache refaults | **Go CLIs (`v0.1.0`)**, local traces & telemetry |
| **Approval-gated workflows** | **[SWFactory](https://github.com/zozo123/ariflow-swfactory)** | Issue-to-reviewed-PR orchestration preserving approved intent, tests, and repair ledger | **Alpha** (offline replay; [run modes](https://github.com/zozo123/ariflow-swfactory#choose-a-run) · [methodology & physics](https://zozo123.github.io/liquid-software-factory/)) |

---

## Papers, preprints & manuscripts

### Forkable compute, sandboxes & agent verification

| Paper | Venue / Date | Core idea & scope | Artifacts |
| --- | --- | --- | --- |
| **Evidence-Aware MapReduce for Forkable Compute: Separating Execution Fan-Out from Independent Evidence** | `arXiv:2607.09689` · 2026 | Snapshot-forked branches share prompts, repos, and ancestors, so naive pooling mistakes repetition for agreement. Introduces associative inverse-information Gaussian/Wald reduction, strict `evidence_ids` overlap refusal, fork lineage, and Cochran's $Q$ residual $\Delta$. | [arXiv](https://arxiv.org/abs/2607.09689) · [PDF](https://zozo123.github.io/boltzmann-mapreduce/evidence-aware-reduction.pdf) · [Explorer](https://zozo123.github.io/boltzmann-mapreduce/#explorer) · [Code](https://github.com/zozo123/boltzmann-mapreduce) |
| **Speculative Sandboxes for Agentic Development: When to Fork, What to Verify, and When to Stop** | Cambridge SRG companion · Oct 2026 | Separates hard state/fidelity/authority admission gates from speculative economics, correlated-success conditional chain rules, and controller-authenticated receipts (`acceptance-aware-forkable-compute.pdf`). Finite-world model & audited equations; runtime gains unmeasured. | [5-page PDF](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/acceptance-aware-forkable-compute.pdf) · [Math Audit & Ref](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes) |
| **Evidence Frontiers: Physics-Guided Speculative Sandboxes for Agentic Development** | Cambridge SRG follow-up · Oct 2026 | Decouples a private *execution frontier* from a controller-owned *trusted evidence frontier*, connecting committor/VOI scheduling and paired CRN designs while preventing adaptive selection bias (`evidence-frontiers.pdf`). Theoretical design + equation audit. | [4-page PDF](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/physics-guided/evidence-frontiers.pdf) · [Equation Audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes/physics-guided) |
| **Your Agent Escaped Without Escaping the Sandbox** | Zenity NYC · Oct 2026 | Written paper & replayable bubblewrap/mount/loopback-HTTP controller study across the four sandbox doors (*key, folder, wire, verdict*) showing how workspace edits can invert a read-only checker unless truth lives outside. | [Paper PDF](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf) · [Deck & Lab](https://github.com/zozo123/nyc-talk) |

### Computational science, genomics & physics

| Manuscript / publication | Venue | Focus & role | Record |
| --- | --- | --- | --- |
| **A unique malignant cell type per patient tumor encoded in each cancer cell transcriptome** | *iScience* · 2026 | Coauthor (methodology & computational analyses across 14 cancer types) | [PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC13010111/) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/41884004/) · [DOI](https://doi.org/10.1016/j.isci.2026.115139) |
| **CaXML: Chemistry-informed machine learning explains mutual changes between protein conformations and calcium ions** | *Protein Science* · 2025 | Coauthor; structural and topological ML for calcium-binding proteins | [Wiley](https://onlinelibrary.wiley.com/doi/10.1002/pro.70023) · [PubMed](https://pubmed.ncbi.nlm.nih.gov/39865355/) |
| **Continuation Geometry Resolves Apparent Branch Splitting in Unequal-Mass Three-Body Orbits** | Letter manuscript (WIP, with Ori Chamo) | 60-digit Floquet stability (+1 & Krein Hamiltonian–Hopf) and continuation over the Li–Li–Liao catalog (`arXiv:2007.10184`) with explicit completeness bounds | [Code & LaTeX](https://github.com/zozo123/threebody-closing-the-open) |

<details>
<summary>Earlier peer-reviewed publications (2018–2023) & PhD dissertation — 11 works</summary>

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

**164 merged authored PRs** via [GitHub search](https://github.com/search?type=pullrequests&q=author%3Azozo123+is%3Apr+is%3Amerged+-user%3Azozo123+-user%3Aislo-labs+-user%3AIncredibuild-RND+-user%3AEASS-PART-A-2026-X+-user%3AEASS-HIT-PART-B+-user%3AEASS-HIT-PART-A-2024-CLASS-V+-user%3AQuBind), plus **[7 Bazel PRs](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** landed through Copybara (**171 landed total** across **37 external repositories**; **136 in 2026** — verified November 28, 2026). [Full ledger, 13 open PRs, and counting methodology](UPSTREAM.md).

| Ecosystem | Landed | Representative contributions |
| --- | ---: | --- |
| **[apache/airflow](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** | 22 | [`SandboxToolset` (#68847)](https://github.com/apache/airflow/pull/68847), [Islo](https://github.com/apache/airflow/pull/71672) / [Boat](https://github.com/apache/airflow/pull/71725) / [OpenSandbox](https://github.com/apache/airflow/pull/71676) / [OpenShell](https://github.com/apache/airflow/pull/73961) backends, zstd CI stashes & snapshots ([#73997](https://github.com/apache/airflow/pull/73997), [#74173](https://github.com/apache/airflow/pull/74173)), Databricks Unity `COPY INTO` ([#74191](https://github.com/apache/airflow/pull/74191)), Delta table producer ([#76156](https://github.com/apache/airflow/pull/76156)), deferrable Genie ([#76157](https://github.com/apache/airflow/pull/76157)) |
| **[openclaw/crabbox](https://github.com/openclaw/crabbox/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** & **[openclaw](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** | 70 (66,4) | Delegated sandbox providers, [lease heartbeats (#1707)](https://github.com/openclaw/crabbox/pull/1707), [identity binding (#1158)](https://github.com/openclaw/crabbox/pull/1158), [bounded shards (#2935)](https://github.com/openclaw/crabbox/pull/2935), [HTTP/2 pinned-dispatch SSRF fix (#61777)](https://github.com/openclaw/openclaw/pull/61777), [Docker apt key pinning (#74254)](https://github.com/openclaw/openclaw/pull/74254) |
| **[bazelbuild/bazel](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** | 7 | [Merkle digest scratch buffer (#31993)](https://github.com/bazelbuild/bazel/pull/31993), [fail-closed paginated review labeler (#30359)](https://github.com/bazelbuild/bazel/pull/30359), [reproducible distfile (#30365)](https://github.com/bazelbuild/bazel/pull/30365), [locale-safe SSL monitor (#30363)](https://github.com/bazelbuild/bazel/pull/30363) |
| **[nushell/nushell](https://github.com/nushell/nushell/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[omnigent](https://github.com/omnigent-ai/omnigent/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[zed](https://github.com/zed-industries/zed/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[monty](https://github.com/pydantic/monty/pull/147)** | 14 (7,4,2,1) | Parallel `fmt`/Clippy CI, crate-only caching, `par-each` deadlock fix; Databricks hermetic e2e ([#10843](https://github.com/omnigent-ai/omnigent/pull/10843)), `bwrap` helper lifetime (`#10058`); `sccache` path normalization & SSH quoting |
| **[sqlfluff](https://github.com/sqlfluff/sqlfluff/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[balena-engine](https://github.com/balena-os/balena-engine/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[straw](https://github.com/aidenlab/straw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[27 others](UPSTREAM.md)** | 58 (13,11,5,29) | Databricks SQL rules (`STRUCT` [#7735](https://github.com/sqlfluff/sqlfluff/pull/7735), `_metadata` [#7732](https://github.com/sqlfluff/sqlfluff/pull/7732)) & SparkSQL ([#7728](https://github.com/sqlfluff/sqlfluff/pull/7728)); Docker/runc builds; Hi-C genomics packaging; authored [Apache Spark UDF dispatch commit](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232) |

**Databricks & data-platform ecosystem:** Landed integrations span **Unity Catalog** (`COPY INTO` dataset events, [Airflow #74191](https://github.com/apache/airflow/pull/74191)), **Delta Lake** ([table version producer #76156](https://github.com/apache/airflow/pull/76156)), **Databricks Genie** ([resumable deferrable operator #76157](https://github.com/apache/airflow/pull/76157)), **SQLFluff** Databricks/SparkSQL grammar & rules ([#7735](https://github.com/sqlfluff/sqlfluff/pull/7735), [#7732](https://github.com/sqlfluff/sqlfluff/pull/7732), [#7728](https://github.com/sqlfluff/sqlfluff/pull/7728)), **Omnigent** hermetic Databricks testing ([#10843](https://github.com/omnigent-ai/omnigent/pull/10843)), and **Apache Spark** controlled UDF dispatch ([`56da062`](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232)), alongside [islo-observability-demo](https://github.com/zozo123/islo-observability-demo) (Datadog, Metaplane, Databricks & Airflow) and open Spark UDF / Databricks SDK patches in the [catalog](UPSTREAM.md).

---

## Benchmarks, prototypes & science

To keep evidence clear, experiments below explicitly distinguish empirical measurements from scoped prototypes and scripted simulations ([all 73 active original projects](PROJECTS.md)):

- **Empirical compute & genomics:** **[Reference Broadcast by VM Snapshot](https://github.com/zozo123/genomics-sandboxes)** (24-chromosome GRCh38 scatter-gather via CoW snapshot/fork; [live receipts](https://zozo123.github.io/genomics-sandboxes/)) · **[T2T vs GRCh38](https://zozo123.github.io/t2t-vs-grch38/)** (per-chromosome composition & CpG-rule windows) · **[Open Physics Problems](https://zozo123.github.io/open-physics-problems/)** (112 tagged open problems & sprint protocol).
- **Research prototypes & deterministic benchmarks:** **[Gemma System One](https://github.com/zozo123/gemma-to-jev)** (Rust/Candle typed-decision inference with documented semantic-isolation caveat) · **[SuperFly](https://github.com/zozo123/fly-fruit-fly)** (connectome-wired RNN flight controller, `5/10` test flights) · **[GULI-SET](https://github.com/zozo123/GULI-SET)** (synthetic deterministic benchmark for evidence laundering; calibration only) · **[Meta-harness on Islo](https://github.com/zozo123/meta-harness-on-islo)** (deterministic 5-task scripted simulation; not an LLM benchmark) · **[zozoBrain](https://github.com/zozo123/zozoBrain)** (hand-written 2,499-parameter decision network with verified edit history).

---

## Talks (2026) & teaching

| Talk | Venue | Focus & materials |
| --- | --- | --- |
| **The Sandbox Is the Agent Runtime** | LLMday NYC · Oct 2026 | Lessons from thousands of disposable environments ([event page](https://llmday.com/2026-nyc-q4/)) |
| **Your Agent Escaped Without Escaping the Sandbox** | Zenity AI Agent Security Summit · Oct 2026 | Four doors: key, folder, wire, verdict ([paper PDF](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf), [repo](https://github.com/zozo123/nyc-talk)) |
| **Forkable Sandboxes: The Runtime Layer for AI Software Factories** | Cambridge SRG Seminar · Oct 2026 | Copy-on-write branching, receipts & companion papers ([talks.cam](https://www.cst.cam.ac.uk/seminars/list/273181), [repo](https://github.com/zozo123/cam-talk-london-26)) |
| **Graphs of AI Coding: Agentic MapReduce with Airflow's New Sandboxes** | Airflow Summit · Sep 2026 | Refactoring codebase DAGs across sandboxes ([recording](https://www.youtube.com/watch?v=54Cfk91HNp8), [slides](https://airflowsummit.org/slides/2026/graphs-of-ai-coding.pdf)) |
| **A Sandbox Provider for Apache Airflow** | Airflow Town Hall · Jul 2026 | One ephemeral microVM per task attempt ([materials](https://zozo123.github.io/airflow-sandbox-townhall/), [video](https://www.youtube.com/watch?v=cznc1tFYnMI)) |

Computational genomics and physical biology research with Baylor College of Medicine, Rice University, and Harvard Medical School; Senior Lecturer teaching [EASS at HIT](https://eass-part-a-2026-x.github.io/lecture-notes/).

[Full writing & talks archive](https://zozo123.github.io/) · [All 73 active projects](PROJECTS.md) · [All 171 landed upstream PRs](UPSTREAM.md) · [Research index](https://yossieliaz.netlify.app/research/) · [CV (PDF)](https://yossieliaz.netlify.app/cv/Yossi-Eliaz-CV.pdf)
