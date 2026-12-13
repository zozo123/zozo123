# Yossi Eliaz

**Principal Engineer, AI Systems&nbsp;· [Incredibuild](https://incredibuild.com/)**&nbsp;· PhD&nbsp;Physics&nbsp;· HIT&nbsp;Senior&nbsp;Lecturer

### AI agent sandboxes, pinned workspaces, and proofs: evidence a coding agent can't write

[Collected Works](https://zozo123.github.io/)&nbsp;· [CrystalFab (alpha)](https://github.com/zozo123/crystalfab)&nbsp;· [Google Scholar](https://scholar.google.com/citations?user=NL1ZyOgAAAAJ)

> **The admission-control layer for agentic software.** When agents make code free, the scarce input is evidence the agent could not have written. I build the layers that produce that evidence, make it cheaper, or keep the agent's hands off it — disposable AI agent sandboxes for where code runs, pinned workspaces for what it read, graders it cannot edit for what counts as passing, human promotion for what lands.
>
> **Agents can't grade their own homework.** Invariant: writer&nbsp;≠&nbsp;host · writer&nbsp;≠&nbsp;memory · writer&nbsp;≠&nbsp;verdict.

[Systems & evidence](#selected-systems--evidence)&nbsp;· [Open upstream optimization](#recent-upstream-optimization-open-not-merged)&nbsp;· [Papers & preprints](#papers-preprints--manuscripts)&nbsp;· [Upstream OSS (174)](#upstream-open-source-contributions)&nbsp;· [Science & benchmarks](#benchmarks-prototypes--science)&nbsp;· [Talks & teaching](#talks-2026--teaching)

**Conceptual map, not an integrated runtime.** Each example below addresses a different part of that review.

```text
+---------------------------------------------------------------------------+
| HUMAN            approves intent and decides whether to merge             |
+---------------------------------------------------------------------------+
| VERDICT          CrystalFab gate (alpha) . DeltaOS Gym proofs and tests   |
| writer!=verdict  Evidence-Aware MapReduce: reject repeated evidence IDs   |
+---------------------------------------------------------------------------+
| MEMORY           ForgeFS: pin snapshots, refuse check-in on stale reads   |
| writer!=memory                                                            |
+---------------------------------------------------------------------------+
| HOST             Airflow SandboxToolset . sandboxed-shell (OpenShell)     |
| writer!=host                                                              |
+---------------------------------------------------------------------------+
| WRITER           coding agent: Claude Code, Codex, Cursor, CoCo CLI, ...  |
+---------------------------------------------------------------------------+
  related: build & CI waits (Bazel, Wasted Cycles, Cache Is King)
           inference work (vLLM, Magnitude: open PRs, not merged)
```

---

<a name="selected-systems--production-proof"></a>

## Selected systems & evidence

**Maturity legend:** **Merged upstream**: PR marked merged · **Landed via Copybara**: code imported, PR closed without a merge · **Open PR**: not merged · **Open suite**: public grader with reproducible results · **Pre-1.0**: tagged release, interfaces may change · **Alpha**: experimental workflow with a scripted demo.

| Job | Project | What it does | Maturity · evidence |
| --- | --- | --- | --- |
| **Run agent-generated code off the worker** | **[Apache Airflow `SandboxToolset`](https://github.com/apache/airflow/pull/68847)** | Shell/file tools run generated agent code outside Airflow worker processes; [Islo](https://github.com/apache/airflow/pull/71672), [Boat](https://github.com/apache/airflow/pull/71725), [OpenSandbox](https://github.com/apache/airflow/pull/71676), and [OpenShell](https://github.com/apache/airflow/pull/73961) backends | **Merged upstream** ([22 Airflow PRs](UPSTREAM.md#apacheairflow--22-merged)) |
| **Isolate an agent's shell commands** | **[sandboxed-shell](https://github.com/zozo123/sandboxed-shell)** | Plugin hook routes each agent shell call (Snowflake CoCo CLI, Claude Code) to an OpenShell sandbox working on a copy of the checkout; only the shell tool is routed | CoCo CLI plugin **merged upstream** in Snowflake Labs ([coco-skills #130](https://github.com/Snowflake-Labs/coco-skills/pull/130)) · [Snowflake guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/) |
| **Reject check-ins based on stale files** | **[ForgeFS](https://github.com/zozo123/forgefs)** | BLAKE3 content-addressed workspaces: snapshot-pinned sessions, check-in refused on stale reads, conflict-preserving forks | **Pre-1.0** Rust CLI ([`v0.4.0`](https://github.com/zozo123/forgefs/tree/v0.4.0)), tested against process crashes, not power loss; not POSIX/FUSE |
| **Reproduce build archives and check review labels** | **[Bazel](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** | Deterministic `bazel-distfile.tar` ordering, remote-execution Merkle scratch buffer, paginated fail-closed review labeling | **Landed via Copybara** (7 PRs) ([`f4f4888`](https://github.com/bazelbuild/bazel/commit/f4f488825e40319f242ff84a50704c59966a4d34), [`a7c4e98`](https://github.com/bazelbuild/bazel/commit/a7c4e98c00c26cdb7461662a961fc161c87b0fce), [`d97111e`](https://github.com/bazelbuild/bazel/commit/d97111e4712b104c726fb66f7963434cb0457fcc)) |
| **Grade agent work with proofs and kernel tests** | **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)** | 6 Linux & eBPF agent tasks (Harbor format) with task-specific checks including CBMC proofs, model checking, and in-kernel tests. In [v1.0 QA](https://github.com/zozo123/deltaos-gym/blob/main/qa/reports/release-report.json), graders accepted `0/71` wrong candidates and `85/85` runs of correct solutions | **Open suite** ([live site](https://zozo123.github.io/deltaos-gym/), unsigned per-reward receipts) |
| **Find where agents and CI sit waiting** | **[Wasted Cycles](https://github.com/zozo123/wasted-cycles)** & **[Cache Is King](https://github.com/zozo123/cache-is-king)** | Wasted Cycles measures build, test & CI waits in Codex, Claude Code and Cursor traces. Cache Is King profiles BuildKit layer invalidation and Linux page-cache refaults. | **Pre-1.0** Go CLIs ([`v0.6.1`](https://github.com/zozo123/wasted-cycles/releases/tag/v0.6.1), [`v0.1.0`](https://github.com/zozo123/cache-is-king/releases/tag/v0.1.0)), local traces & kernel counters |
| **Review evidence before merging an agent's PR** | **[CrystalFab](https://github.com/zozo123/crystalfab)** (formerly [SWFactory](https://github.com/zozo123/ariflow-swfactory)) | In the approval-gated workflow, a human approves intent and plan, the harness runs tests and non-author review, and a human decides whether to merge. Keep your flow. Keep your harness. Just add CrystalFab. Parallel sandbox forks are experimental. | **Alpha**: local demo uses scripted approvals and no model calls. Receipts are digest-bound but unsigned. Modal and OpenShell adapters are planned, not shipped. [Run modes](https://github.com/zozo123/crystalfab/blob/main/docs/guide.md#choose-a-run) · [site](https://zozo123.github.io/crystalfab/) · [methodology](https://zozo123.github.io/liquid-software-factory/) · [physics](https://zozo123.github.io/physics-of-software-factories/) |

### Recent upstream optimization (open, not merged)

Seven PRs opened December 12, 2026 against [vLLM](https://github.com/vllm-project/vllm) and the [Magnitude](https://github.com/magnitudedev/magnitude) local inference engine. **All seven were open and unmerged as of December 12, 2026.** The speedups below are CPU microbenchmarks reported in the PRs, not end-to-end inference gains.

| PR | Change | Result reported in the PR |
| --- | --- | --- |
| [vLLM #73863](https://github.com/vllm-project/vllm/pull/73863) | Snapshot block-hash extra keys and unpack token ids in the request block hasher | **33% less time** for plain prefix-cache hashing (4,096 tokens) |
| [vLLM #73878](https://github.com/vllm-project/vllm/pull/73878) | Amortize shared-prefix cache lookups across sibling requests | **23.8×** lookup (batch 256, 32K shared prefix); 0.97× cold |
| [vLLM #73883](https://github.com/vllm-project/vllm/pull/73883) | Multimodal: stop rescanning the prompt for every placeholder | **146×** (Phi-4, 64 images, direct token match); 1.41× text fallback; ≈1× single image |
| [vLLM #73886](https://github.com/vllm-project/vllm/pull/73886) | Structured output: skip reasoning-end rescans when the delta cannot close | **36×** reported for a synthetic mixed-marker scheduler step; 1.00× DeepSeek-R1 control |
| [vLLM #73889](https://github.com/vllm-project/vllm/pull/73889) | Bugfix: match the structured-output bitmask stride to the worker on P/D prefill | Correctness fix (1 line); no performance claim |
| [Magnitude #526](https://github.com/magnitudedev/magnitude/pull/526) | Admission control: bound concurrent inference requests, shed excess load as retryable `503 overloaded` before bodies are read | Caps buffered bodies at 16 × 32 MiB; unit-tested |
| [Magnitude #528](https://github.com/magnitudedev/magnitude/pull/528) | Scheduler: skip prefix-cache rescans while no entry was inserted | Removes redundant rescans; no benchmark claimed |

Results depend on prefix sharing, marker count, and host. No GPU, time-to-first-token, or serving-throughput gain is claimed.

**Not claimed:** no integrated runtime across these repos, no POSIX filesystem in ForgeFS, no model-calling factory in CrystalFab alpha, and no merged status for the seven open PRs above.

---

## Papers, preprints & manuscripts

### Forkable compute, sandboxes & agent verification

| Paper | Venue / Date | Core idea & scope | Artifacts |
| --- | --- | --- | --- |
| **Evidence-Aware MapReduce for Forkable Compute** | `arXiv:2607.09689` · 2026 | Snapshot-forked branches share prompts, repos, and ancestors, so naive pooling mistakes repetition for agreement. Associative inverse-information (Gaussian/Wald) pooling with strict `evidence_ids` overlap refusal, fork lineage, and a residual Δ (Cochran's *Q* in the scalar case). | [arXiv](https://arxiv.org/abs/2607.09689)&nbsp;· [PDF](https://arxiv.org/pdf/2607.09689)&nbsp;· [Explorer](https://zozo123.github.io/boltzmann-mapreduce/#explorer)&nbsp;· [Code](https://github.com/zozo123/boltzmann-mapreduce) |
| **Speculative Sandboxes for Agentic Development: When to Fork, What to Verify, and When to Stop** | Cambridge SRG companion · Oct 2026 | Hard state/fidelity/authority admission gates kept separate from speculative economics; correlated-success chain rules and controller-authenticated receipts. Finite-world model with audited equations; runtime gains unmeasured. | [5-page PDF](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/acceptance-aware-forkable-compute.pdf) · [Math Audit & Ref](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes) |
| **Evidence Frontiers: Physics-Guided Speculative Sandboxes for Agentic Development** | Cambridge SRG follow-up · Oct 2026 | Private *execution frontier* vs. controller-owned *trusted evidence frontier*; value-of-information scheduling and paired comparisons, where shared randomness helps comparison but weakens independence claims. Theory + equation audit. | [4-page PDF](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/physics-guided/evidence-frontiers.pdf) · [Equation Audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes/physics-guided) |
| **Your Agent Escaped Without Escaping the Sandbox** | Zenity Summit companion · Oct 2026 | Replayable scripted-agent study (bubblewrap, mounts, loopback HTTP) of four sandbox doors (*key, folder, wire, verdict*): workspace edits can invert a read-only checker unless truth lives outside. | [Paper PDF](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf)&nbsp;· [Deck & Lab](https://github.com/zozo123/nyc-talk) |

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

**174 landed upstream PRs across 40 external repositories**: [167 merged authored PRs](https://github.com/search?type=pullrequests&q=author%3Azozo123+is%3Apr+is%3Amerged+-user%3Azozo123+-user%3Aislo-labs+-user%3AIncredibuild-RND+-user%3AEASS-PART-A-2026-X+-user%3AEASS-HIT-PART-B+-user%3AEASS-HIT-PART-A-2024-CLASS-V+-user%3AQuBind) + [7 Bazel PRs landed via Copybara](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara); 139 in 2026; verified December 9, 2026.

[Airflow 22](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [Crabbox 66](https://github.com/openclaw/crabbox/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [SQLFluff 13](https://github.com/sqlfluff/sqlfluff/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [balena-engine 11](https://github.com/balena-os/balena-engine/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [Bazel 7](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)&nbsp;· [Nushell 7](https://github.com/nushell/nushell/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [straw 5](https://github.com/aidenlab/straw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [OpenClaw 4](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [Omnigent 4](https://github.com/omnigent-ai/omnigent/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· [Snowflake Labs 2](https://github.com/search?type=pullrequests&q=author%3Azozo123+is%3Apr+is%3Amerged+org%3ASnowflake-Labs)&nbsp;· [Zed 2](https://github.com/zed-industries/zed/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)&nbsp;· 31 more in 28 repositories → **[Full ledger, 12 open PRs at the snapshot & counting methodology](UPSTREAM.md)**

The ledger excludes open PRs from the landed count. The [seven vLLM/Magnitude submissions](#recent-upstream-optimization-open-not-merged) came after the December 9 snapshot. A merge does not necessarily mean human review or inclusion on `main` (see [counting notes](UPSTREAM.md#counting-convention)).

<details>
<summary>Selected upstream work: sandboxing, build systems, Databricks, Snowflake & data platforms</summary>

- **Airflow CI:** zstd [image stashes](https://github.com/apache/airflow/pull/73997) and [snapshots](https://github.com/apache/airflow/pull/74173). **Snowflake Labs:** [CoCo CLI guide PR](https://github.com/Snowflake-Labs/sfquickstarts/pull/3737).
- **Crabbox & OpenClaw:** delegated sandbox providers, [lease heartbeats](https://github.com/openclaw/crabbox/pull/1707), [identity binding](https://github.com/openclaw/crabbox/pull/1158), [bounded shards](https://github.com/openclaw/crabbox/pull/2935), [HTTP/2 pinned dispatch](https://github.com/openclaw/openclaw/pull/61777), [Docker apt key pinning](https://github.com/openclaw/openclaw/pull/74254).
- **Bazel imports:** [Merkle buffer](https://github.com/bazelbuild/bazel/pull/31993), [review labeler](https://github.com/bazelbuild/bazel/pull/30359), [reproducible distfile](https://github.com/bazelbuild/bazel/pull/30365), [locale-safe SSL monitor](https://github.com/bazelbuild/bazel/pull/30363).
- **Databricks:** Airflow [Unity Catalog `COPY INTO` events](https://github.com/apache/airflow/pull/74191), [Delta Lake table version producer](https://github.com/apache/airflow/pull/76156), [deferrable Genie operator](https://github.com/apache/airflow/pull/76157); SQLFluff [`STRUCT`](https://github.com/sqlfluff/sqlfluff/pull/7735), [`_metadata`](https://github.com/sqlfluff/sqlfluff/pull/7732), [SparkSQL](https://github.com/sqlfluff/sqlfluff/pull/7728); Omnigent [expired-login handling](https://github.com/omnigent-ai/omnigent/pull/10845) and [`bwrap` helper lifetime](https://github.com/omnigent-ai/omnigent/pull/10058).
- **Tooling & genomics:** Nushell parallel lint, crate caching and `par-each` deadlock fix; Zed `sccache` and SSH quoting; [Monty integer overflow](https://github.com/pydantic/monty/pull/147); balena-engine Docker/runc builds; straw Hi-C packaging.
- **Outside the PR count:** [Apache Spark UDF dispatch commit](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232) landed via a maintainer. Separate project: [Islo observability demo](https://github.com/zozo123/islo-observability-demo) (Datadog, Metaplane, Databricks & Airflow).

</details>

---

## Benchmarks, prototypes & science

Empirical measurements are listed separately from scoped prototypes and scripted simulations ([all 75 active original projects](PROJECTS.md)):

- **Empirical compute, genomics & an open-problem catalog:** **[Reference Broadcast by VM Snapshot](https://github.com/zozo123/genomics-sandboxes)** (24-chromosome GRCh38 scatter-gather via CoW snapshot/fork; [live receipts](https://zozo123.github.io/genomics-sandboxes/)) · **[T2T vs GRCh38](https://zozo123.github.io/t2t-vs-grch38/)** (per-chromosome composition & CpG-rule windows) · **[Open Physics Problems](https://zozo123.github.io/open-physics-problems/)** (112 tagged open problems & sprint protocol).
- **Research prototypes & deterministic benchmarks:** **[Gemma System One](https://github.com/zozo123/gemma-to-jev)** (Rust/Candle typed-decision inference with documented semantic-isolation caveat) · **[SuperFly](https://github.com/zozo123/fly-fruit-fly)** (connectome-wired RNN flight controller, `5/10` test flights) · **[GULI-SET](https://github.com/zozo123/GULI-SET)** (synthetic deterministic benchmark for evidence laundering; shipped scores are calibration and sanity baselines, not blind LLM results) · **[Meta-harness on Islo](https://github.com/zozo123/meta-harness-on-islo)** (deterministic 5-task scripted simulation; not an LLM benchmark) · **[zozoBrain](https://github.com/zozo123/zozoBrain)** (hand-written 2,499-parameter decision network with verified edit history).

---

## Talks (2026) & teaching

**Talks:** [LLMday NYC](https://llmday.com/2026-nyc-q4/)&nbsp;· [Zenity AI Agent Security Summit](https://github.com/zozo123/nyc-talk)&nbsp;· [Cambridge SRG Seminar](https://www.cst.cam.ac.uk/seminars/list/273181) ([repo](https://github.com/zozo123/cam-talk-london-26))&nbsp;· [Airflow Summit](https://www.youtube.com/watch?v=54Cfk91HNp8) ([slides](https://airflowsummit.org/slides/2026/graphs-of-ai-coding.pdf))&nbsp;· [Airflow Town Hall](https://zozo123.github.io/airflow-sandbox-townhall/) ([video](https://www.youtube.com/watch?v=cznc1tFYnMI)) → [titles, slides & recordings](https://zozo123.github.io/#talks)

Computational genomics and physical biology research with Baylor College of Medicine, Rice University, and Harvard Medical School; Senior Lecturer at Holon Institute of Technology (HIT), teaching [Engineering of Advanced Software Solutions (EASS)](https://eass-part-a-2026-x.github.io/lecture-notes/).

[Full writing & talks archive](https://zozo123.github.io/) · [All 75 active projects](PROJECTS.md) · [All 174 landed upstream PRs](UPSTREAM.md) · [Research index](https://yossieliaz.netlify.app/research/) · [CV (PDF)](https://yossieliaz.netlify.app/cv/Yossi-Eliaz-CV.pdf) · [Professional site](https://yossieliaz.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/)
