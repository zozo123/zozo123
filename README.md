# Yossi Eliaz

**Principal Engineer, AI Systems&nbsp;· [Incredibuild](https://incredibuild.com/)**&nbsp;· PhD&nbsp;Physics&nbsp;· HIT&nbsp;Senior&nbsp;Lecturer

Hi, I’m Yossi. Glad you’re here. I trained in physics and now build AI systems. I measure inference performance, check code with tests and proofs, and contribute to open source.

### Agents can check their work. They can't approve it.

Agents propose and verify changes. Tests report pass or fail. A snapshot freezes the files. A sandbox enforces limits. A human decides what ships. Only the version that passed the tests and received human approval can merge.

[Collected Works](https://zozo123.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=NL1ZyOgAAAAJ) · [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/admission-stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/admission-stack-bright.svg">
  <img src="assets/admission-stack-bright.svg" alt="Five jobs: the agent proposes and verifies changes, tests report pass or fail, a snapshot freezes the files, a sandbox enforces limits, and a human decides. The agent can't approve its own change.">
</picture>

<a name="selected-systems--production-proof"></a>

## Selected work

| Role | What it does | Status |
| --- | --- | --- |
| SANDBOX | **[Apache Airflow `SandboxToolset`](https://github.com/apache/airflow/pull/68847)** runs shell and file tools outside Airflow workers via [Islo](https://github.com/apache/airflow/pull/71672), [Boat](https://github.com/apache/airflow/pull/71725), [OpenSandbox](https://github.com/apache/airflow/pull/71676) and [OpenShell](https://github.com/apache/airflow/pull/73961). | **Merged upstream** · [22 Airflow PRs](UPSTREAM.md#apacheairflow--22-merged) |
| SANDBOX | **[sandboxed-shell](https://github.com/zozo123/sandboxed-shell)** runs only shell commands in OpenShell on a project copy (CoCo CLI and Claude Code). | CoCo CLI plugin **merged upstream** ([coco-skills #130](https://github.com/Snowflake-Labs/coco-skills/pull/130)) · [Snowflake guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/) |
| SANDBOX | **[Apache Spark external UDF dispatch](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232)** runs workers from Spark specs without loading user classes in Spark’s JVM. | **Landed upstream** · committed by a Databricks maintainer |
| SANDBOX | **[Omnigent](https://github.com/omnigent-ai/omnigent)**: added the Islo sandbox provider; fixed bubblewrap helper lifetime and the exit status for expired Databricks logins. | **Merged upstream** · [#42](https://github.com/omnigent-ai/omnigent/pull/42) · [#10058](https://github.com/omnigent-ai/omnigent/pull/10058) · [#10845](https://github.com/omnigent-ai/omnigent/pull/10845) |
| SNAPSHOT | **[ForgeFS](https://github.com/zozo123/forgefs)** freezes session files, tracks content with BLAKE3, rejects stale check-ins and preserves both sides of conflicts. | **Pre-1.0** Rust CLI ([v0.4.0](https://github.com/zozo123/forgefs/tree/v0.4.0)); tested for process crashes, not power loss; not POSIX/FUSE |
| CHECK | **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)**: 6 Linux & eBPF tasks with CBMC proofs, model checking and in-kernel tests. In v1.0 QA, checks accepted correct answers and rejected wrong ones. | **Open suite** · [QA report](https://github.com/zozo123/deltaos-gym/blob/main/qa/reports/release-report.json) · [live site](https://zozo123.github.io/deltaos-gym/); unsigned per-reward receipts |
| HUMAN · CHECK | **[CrystalFab](https://github.com/zozo123/crystalfab)** (formerly SWFactory): Humans approve the goal and plan, then decide whether to merge after tests and independent review. | **Alpha, zero-install**: paste one prompt, your harness brings it in; scripted approvals, no model calls; receipts digest-bound but unsigned · [site](https://zozo123.github.io/crystalfab/) |

**Build tools**

- **[Bazel](UPSTREAM.md#bazelbuildbazel--7-landed-via-copybara)**: deterministic `bazel-distfile.tar` ordering, remote-build Merkle tree buffer, review labels after checking all pages. **Landed via Copybara**, 7 PRs ([f4f4888](https://github.com/bazelbuild/bazel/commit/f4f488825e40319f242ff84a50704c59966a4d34), [a7c4e98](https://github.com/bazelbuild/bazel/commit/a7c4e98c00c26cdb7461662a961fc161c87b0fce), [d97111e](https://github.com/bazelbuild/bazel/commit/d97111e4712b104c726fb66f7963434cb0457fcc)).
- **[Wasted Cycles](https://github.com/zozo123/wasted-cycles)** measures build, test and CI waits in Codex, Claude Code and Cursor traces; **[Cache Is King](https://github.com/zozo123/cache-is-king)** tracks BuildKit layer invalidation and Linux reloads of evicted pages. **Pre-1.0** Go CLIs ([v0.6.1](https://github.com/zozo123/wasted-cycles/releases/tag/v0.6.1), [v0.1.0](https://github.com/zozo123/cache-is-king/releases/tag/v0.1.0)).

<sub>*Copybara*: imported, PR closed without merge. *Open suite*: reproducible public tests. *Pre-1.0*: interfaces may change. *Alpha*: scripted demo.</sub>

## Upstream open source

I’ve landed [170+ PRs across 40 external repositories](UPSTREAM.md), including 22 in Apache Airflow and 66 in Crabbox.

**Merged December 14, 2026:** [vLLM #73889](https://github.com/vllm-project/vllm/pull/73889) bitmask-stride crash fix (formal hunt); [Magnitude #526](https://github.com/magnitudedev/magnitude/pull/526) inference admission limit.

**Open, not merged (December 14, 2026):** [vLLM](https://github.com/vllm-project/vllm) 6 awaiting review ([#73863](https://github.com/vllm-project/vllm/pull/73863), [#73878](https://github.com/vllm-project/vllm/pull/73878), [#73883](https://github.com/vllm-project/vllm/pull/73883), [#73886](https://github.com/vllm-project/vllm/pull/73886), [#73943](https://github.com/vllm-project/vllm/pull/73943), [#73944](https://github.com/vllm-project/vllm/pull/73944)); [Magnitude](https://github.com/magnitudedev/magnitude) 1 open ([#528](https://github.com/magnitudedev/magnitude/pull/528)).

Published: [receipt-kit](https://github.com/zozo123/receipt-kit), [agent-isolation-scoreboard](https://github.com/zozo123/agent-isolation-scoreboard) (method only).

CPU microbenchmarks only; no GPU, time-to-first-token or serving-throughput gains claimed.

<sub>Excluded: open PRs and the maintainer’s [Spark commit](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232). A merge doesn’t imply human review or inclusion on `main` ([counting notes](UPSTREAM.md#counting-convention)).</sub>

## Papers

**How to check an agent’s work**

- **[Evidence-Aware MapReduce for Forkable Compute](https://arxiv.org/abs/2607.09689)** · arXiv:2607.09689, 2026. Rejects overlapping `evidence_ids` to prevent double counting across branches sharing prompts, code and history. [Explorer](https://zozo123.github.io/boltzmann-mapreduce/#explorer) · [Code](https://github.com/zozo123/boltzmann-mapreduce)
- **[Speculative Sandboxes for Agentic Development](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/acceptance-aware-forkable-compute.pdf)** · Cambridge SRG companion, Oct 2026. Finite-world model separates cost from starting conditions, accuracy and permission. Equations audited; runtime gains unmeasured. [Math audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes)
- **[Evidence Frontiers](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/physics-guided/evidence-frontiers.pdf)** · Cambridge SRG follow-up, Oct 2026. Separates what agents try privately from what a controller can verify. Theory and [equation audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes/physics-guided).
- **[Your Agent Escaped Without Escaping the Sandbox](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf)** · Zenity Summit companion, Oct 2026. A scripted agent changes test results by editing trusted files, not tests. Replay: keys, folders, network access and results. [Deck & lab](https://github.com/zozo123/nyc-talk)

**Computational science, genomics & physics**

- **[A unique malignant cell type per patient tumor encoded in each cancer cell transcriptome](https://doi.org/10.1016/j.isci.2026.115139)** · *iScience* 2026. Coauthor: methodology and computational analyses across 14 cancer types.
- **[CaXML](https://onlinelibrary.wiley.com/doi/10.1002/pro.70023)** · *Protein Science* 2025. Coauthor: structural and topological ML for calcium-binding proteins.
- **[Continuation Geometry Resolves Apparent Branch Splitting in Unequal-Mass Three-Body Orbits](https://github.com/zozo123/threebody-closing-the-open)** · Letter in progress with Ori Chamo. 60-digit Floquet stability over the Li–Li–Liao catalog; completeness not claimed.

**2018–2023: 9 peer-reviewed papers, a preprint and a PhD dissertation**

- Genome architecture ([*Nat. Commun.* 2023](https://www.nature.com/articles/s41467-023-38429-1), [2021](https://www.nature.com/articles/s41467-021-21366-2))
- CRISPR screens & off-targets ([*Commun. Biol.* 2021](https://www.nature.com/articles/s42003-021-01929-1), [*Bioinform. Adv.* 2023](https://academic.oup.com/bioinformaticsadvances/article/3/1/vbad138/7295524))
- Actomyosin networks ([*PNAS* 2020](https://www.pnas.org/doi/10.1073/pnas.1922494117), [*Phys. Rev. E* 2020](https://pubmed.ncbi.nlm.nih.gov/33466104/), [*J. Phys. Chem. B* 2021](https://pubs.acs.org/doi/10.1021/acs.jpcb.1c04792))
- Protein folding ([*Phys. Rev. E* 2018](https://pubmed.ncbi.nlm.nih.gov/29776093/))
- PD-L1 drug response ([*Sci. Rep.* 2019](https://www.nature.com/articles/s41598-019-51537-7))
- [ENCODE pipelines](https://doi.org/10.1101/2023.04.04.535623) (preprint, 2023) · [PhD dissertation](https://search.proquest.com/openview/04865b477093cbcba3aecd4d02eb4dab/1?pq-origsite=gscholar&cbl=18750&diss=y) (University of Houston, 2020)

## Talks & teaching

**2026:** [LLMday NYC](https://llmday.com/2026-nyc-q4/)&nbsp;· [Zenity AI Agent Security Summit](https://github.com/zozo123/nyc-talk)&nbsp;· [Cambridge SRG Seminar](https://www.cst.cam.ac.uk/seminars/list/273181)&nbsp;· [Airflow Summit](https://www.youtube.com/watch?v=54Cfk91HNp8)&nbsp;· [Airflow Town Hall](https://zozo123.github.io/airflow-sandbox-townhall/) → [titles, slides & recordings](https://zozo123.github.io/#talks)

Senior Lecturer at Holon Institute of Technology (HIT), teaching [Engineering of Advanced Software Solutions](https://eass-part-a-2026-x.github.io/lecture-notes/). Computational genomics and physical biology research with Baylor College of Medicine, Rice University and Harvard Medical School.

[CV (PDF)](https://yossieliaz.netlify.app/cv/Yossi-Eliaz-CV.pdf)&nbsp;· [Professional site](https://yossieliaz.netlify.app/)&nbsp;· [Research index](https://yossieliaz.netlify.app/research/)&nbsp;· [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/)

<details><summary>agent mode — strict</summary>

yossi eliaz, principal engineer, ai systems at incredibuild. phd in physics. senior lecturer at hit.<br>
focus: inference performance, formal verification, upstream open source.<br>
rule: merge(v) iff pass(v) + human approved(v); same version.

human: sets rules, approves or rejects v.<br>
check: tests v, reports pass or fail.<br>
snapshot: freezes files as seen by agent.<br>
sandbox: isolates code, enforces limits.<br>
agent: proposes and verifies changes, cannot approve.

airflow: sandboxtoolset merged<br>
sandboxed-shell: coco cli plugin merged<br>
spark udf dispatch: landed upstream<br>
omnigent: merged<br>
forgefs: pre-1.0<br>
deltaos gym: open suite<br>
crystalfab: alpha, zero-install, scripted approvals, no model calls<br>
receipt-kit: published, claimed vs measured<br>
agent-isolation-scoreboard: published, method only<br>
vllm: #73889 merged; 6 prs open, awaiting review (2026-12-14)<br>
magnitude: #526 merged; 1 pr open (2026-12-14)

human: https://yossieliaz.netlify.app/<br>
agent: https://yossieliaz.netlify.app/?mode=agent<br>
text: https://yossieliaz.netlify.app/agent.txt<br>
index: https://yossieliaz.netlify.app/llms.txt

</details>
