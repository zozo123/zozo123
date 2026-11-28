# Yossi Eliaz

**Principal Engineer, AI Systems · [Incredibuild](https://incredibuild.com/)**

[incredibuild.com](https://incredibuild.com/) · [islo.dev](https://islo.dev/) · [Writing & experiments](https://zozo123.github.io/) · [Professional site](https://yossieliaz.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/) · [Google Scholar](https://scholar.google.com/citations?user=NL1ZyOgAAAAJ)

*Secure agent execution · workspace concurrency · CI/build performance · computational science*

When AI agents write and run code at scale, the bottleneck shifts from token generation to **trustworthy execution**: containing untrusted commands, preventing stale reads across parallel workers, cutting build/CI wait time, and refusing unverified results. My public work focuses on those layers across upstream open-source contributions, standalone systems tooling, and computational research.

## Selected work — start here

| Layer | Project | Mechanism & what it establishes | Status / evidence |
| --- | --- | --- | --- |
| Execution isolation | **[Apache Airflow `SandboxToolset`](https://github.com/apache/airflow/pull/68847)** | Shell/file tools execute agent code in disposable sandboxes outside worker processes (`#68847` + backends) | **Merged upstream** ([22 Airflow PRs](UPSTREAM.md#apacheairflow--22-merged)) |
| Workspace concurrency | **[ForgeFS](https://github.com/zozo123/forgefs)** | BLAKE3 workspace store: snapshot-pinned sessions, read-dependency check-in refusal, conflict-preserving forks | **Pre-1.0 CLI (`v0.4.0`)**, tested durability; not POSIX/FUSE |
| Reproducible builds & review | **[Bazel](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** | Deterministic `bazel-distfile.tar` ordering, Merkle digest scratch buffer, paginated fail-closed review labeling | **7 landed via Copybara** (`f4f4888`, `d97111e`, `a7c4e98`) |
| Agent & CI wait profiling | **[Wasted Cycles](https://github.com/zozo123/wasted-cycles)** & **[Cache Is King](https://github.com/zozo123/cache-is-king)** | Local Go profilers for Codex/Claude/Cursor CI & build stalls, BuildKit reuse, and Linux page-cache refaults | **Go CLIs (`v0.1.0`)**, local traces & telemetry |
| Verified kernel/eBPF tasks | **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)** | Linux & eBPF coding tasks (Harbor format) graded by CBMC proofs, model checking, and in-kernel tests | **Open benchmark suite** with per-reward receipts |
| Approval-gated workflow | **[SWFactory](https://github.com/zozo123/ariflow-swfactory)** | Airflow-orchestrated issue-to-PR pipeline preserving approved intent, checks, and repair debt | **Alpha** (offline fixture replay; [run modes](https://github.com/zozo123/ariflow-swfactory#choose-a-run)) |
| Computational science | **[Tumor Cell Identity (`iScience`)](https://doi.org/10.1016/j.isci.2026.115139)** & **[`boltzmann-mapreduce`](https://github.com/zozo123/boltzmann-mapreduce)** | Patient-specific malignancy across 14 cancer types; evidence-aware reducer with tracked lineage | **Peer-reviewed paper** (`iScience 2026`) & **[arXiv:2607.09689](https://arxiv.org/abs/2607.09689)** |

## Upstream open-source contributions

**164 merged authored PRs** via [GitHub search](https://github.com/search?type=pullrequests&q=author%3Azozo123+is%3Apr+is%3Amerged+-user%3Azozo123+-user:islo-labs+-user%3AIncredibuild-RND+-user%3AEASS-PART-A-2026-X+-user%3AEASS-HIT-PART-B+-user%3AEASS-HIT-PART-A-2024-CLASS-V+-user%3AQuBind), plus **[7 Bazel PRs](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** landed through Copybara (**171 landed total** across **37 external repositories**; **136 in 2026** — verified November 28, 2026). [Full catalog, open PRs, and counting methodology](UPSTREAM.md).

- **[Apache Airflow — 22 merged PRs](https://github.com/apache/airflow/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged):** [`SandboxToolset`](https://github.com/apache/airflow/pull/68847) and backends ([Islo](https://github.com/apache/airflow/pull/71672), [Boat](https://github.com/apache/airflow/pull/71725), [OpenSandbox](https://github.com/apache/airflow/pull/71676), [OpenShell](https://github.com/apache/airflow/pull/73961)); CI image/dependency speedups ([#73997](https://github.com/apache/airflow/pull/73997), [#74173](https://github.com/apache/airflow/pull/74173), [#74466](https://github.com/apache/airflow/pull/74466)); Databricks Unity table/Genie operators ([#74191](https://github.com/apache/airflow/pull/74191), [#76156](https://github.com/apache/airflow/pull/76156), [#76157](https://github.com/apache/airflow/pull/76157)).
- **[OpenClaw Crabbox — 66 merged PRs](https://github.com/openclaw/crabbox/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged) & [OpenClaw core — 4](https://github.com/openclaw/openclaw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged):** Delegated sandbox providers, [lease heartbeats](https://github.com/openclaw/crabbox/pull/1707), [identity binding](https://github.com/openclaw/crabbox/pull/1158), [bounded shards](https://github.com/openclaw/crabbox/pull/2935), [HTTP/2 pinned-dispatch SSRF fix](https://github.com/openclaw/openclaw/pull/61777), and [Docker apt key pinning](https://github.com/openclaw/openclaw/pull/74254).
- **Build tools, shells & runtimes:** **[Bazel — 7 landed](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)** · **[Nushell — 7 merged](https://github.com/nushell/nushell/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** (parallel `fmt`/Clippy CI, crate-only caching, test sleep fixes, deadlock fix) · **[Omnigent — 4 merged](https://github.com/omnigent-ai/omnigent/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[Zed — 2 merged](https://github.com/zed-industries/zed/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** (`sccache` path normalization, SSH quoting) · **[Pydantic Monty](https://github.com/pydantic/monty/pull/147)** · **[Apache Spark authored commit](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232)** (UDF worker dispatch, outside the PR total).
- **Data, SQL & earlier systems:** **[SQLFluff (13)](https://github.com/sqlfluff/sqlfluff/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[balena-engine (11)](https://github.com/balena-os/balena-engine/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[straw (5)](https://github.com/aidenlab/straw/pulls?q=is%3Apr+author%3Azozo123+is%3Amerged)** · **[axios](https://github.com/axios/axios/pull/10806)** · **[networkx](https://github.com/networkx/networkx/pull/5104)**.

## Original tools, prototypes, and science

To keep evidence clear, repositories below distinguish **working tools & proofs** from **scoped prototypes and scripted simulations** ([complete 73-project index](PROJECTS.md)):

- **Systems & CLI tools:** **[ForgeFS](https://github.com/zozo123/forgefs)** (`v0.4.0` Rust workspace store) · **[Wasted Cycles](https://github.com/zozo123/wasted-cycles)** (Go CI/agent stall profiler) · **[Cache Is King](https://github.com/zozo123/cache-is-king)** (Go BuildKit/page-cache CLI) · **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)** (CBMC/in-kernel Linux/eBPF agent tasks) · **[SWFactory](https://github.com/zozo123/ariflow-swfactory)** (alpha Airflow + gates).
- **Scoped prototypes & simulations:** **[Gemma System One](https://github.com/zozo123/gemma-to-jev)** (Rust/Candle local typed-decision inference with documented semantic-isolation caveat) · **[Meta-harness on Islo](https://github.com/zozo123/meta-harness-on-islo)** (deterministic five-task scripted simulation + Islo stub, not an LLM benchmark) · **[GULI-SET](https://github.com/zozo123/GULI-SET)** (synthetic deterministic correlation-neglect benchmark).
- **Computational science:** **[Evidence-Aware MapReduce](https://arxiv.org/abs/2607.09689)** ([implementation](https://github.com/zozo123/boltzmann-mapreduce)) · **[Three-Body Orbit Atlas](https://github.com/zozo123/threebody-closing-the-open)** (continuation & Floquet stability, WIP) · **[SuperFly](https://github.com/zozo123/fly-fruit-fly)** (connectome RNN flight controller) · **[T2T vs GRCh38](https://zozo123.github.io/t2t-vs-grch38/)** (chromosome-level sequence-composition audit).

## Talks, teaching & research (2026)

- **[Airflow Summit](https://airflowsummit.org/sessions/2026/graphs-of-ai-coding/)** — *Graphs of AI Coding*: modeling codebase refactors as sandboxed map/reduce DAGs ([recording](https://www.youtube.com/watch?v=54Cfk91HNp8), [slides](https://airflowsummit.org/slides/2026/graphs-of-ai-coding.pdf)).
- **[Cambridge Systems Research Group](https://www.cst.cam.ac.uk/seminars/list/273181)** — *Forkable Sandboxes*: copy-on-write branching and verification boundaries for AI software factories ([repo](https://github.com/zozo123/cam-talk-london-26)).
- **[Zenity AI Agent Security Summit NYC](https://github.com/zozo123/nyc-talk)** — *Your Agent Escaped Without Escaping the Sandbox*: leaked credentials, shared mounts, egress, and unverified verdicts.
- **[LLMday NYC](https://llmday.com/2026-nyc-q4/)** — *The Sandbox Is the Agent Runtime: What Breaks When Execution Becomes Disposable*.
- **[Airflow Town Hall](https://zozo123.github.io/airflow-sandbox-townhall/)** — *A Sandbox Provider for Apache Airflow* ([recording](https://www.youtube.com/watch?v=cznc1tFYnMI)).

Computational genomics and physical biology research with Baylor College of Medicine, Rice University, and Harvard Medical School; Senior Lecturer teaching [EASS at HIT](https://eass-part-a-2026-x.github.io/lecture-notes/).

[Full 2026 writing & talks archive (zozo123.github.io)](https://zozo123.github.io/) · [All 73 active projects](PROJECTS.md) · [All 171 landed upstream PRs](UPSTREAM.md) · [CV (PDF)](https://yossieliaz.netlify.app/cv/Yossi-Eliaz-CV.pdf)
