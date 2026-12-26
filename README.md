# Yossi Eliaz

**Principal Engineer, AI Systems** at [Incredibuild](https://incredibuild.com/)

I work on [Apache Airflow sandboxes](https://github.com/apache/airflow/pull/68847), [vLLM sandboxes](https://github.com/zozo123/inferoa-demo) and [Crabbox](https://github.com/openclaw/crabbox). I built [sandboxed-shell](https://github.com/zozo123/sandboxed-shell) so Snowflake’s command-line tool, CoCo CLI, can run shell commands in OpenShell.

I’m a Senior Lecturer at Holon Institute of Technology (HIT). I have a PhD from the University of Houston.

[Personal website](https://yossieliaz.netlify.app/) · [Collected Works](https://zozo123.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=NL1ZyOgAAAAJ) · [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/)

## How I check a code change

A sandbox gives the code an isolated place to run. I record which tests ran and keep a snapshot of the files they checked. Before a change can merge, a person must approve the exact version that passed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/admission-stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/admission-stack-bright.svg">
  <img src="assets/admission-stack-bright.svg" alt="Five jobs: the agent proposes and verifies changes, tests report pass or fail, a snapshot freezes the files, a sandbox enforces limits, and a human decides. The agent can't approve its own change.">
</picture>

**Breaking Models talk:** [Your AI Agent Said the Tests Passed. They Never Ran.](https://github.com/zozo123/breaking-models) · [Slides](https://zozo123.github.io/breaking-models/)

<a name="selected-systems--production-proof"></a>

## Selected work

- **[boat-factory](https://github.com/zozo123/boat-factory)** is a CLI written in Blood using [CrystalFab](https://github.com/zozo123/crystalfab). It uses separate sandboxes for writing and testing a patch. *“Boat factory is your low-maintenance, affordable BFF”*
- **[maze-factory](https://github.com/zozo123/maze-factory)** tests optimizations to a maze solver written in Rattle. On [maze-eval](https://github.com/vincentkoc/maze-eval), the best solver took about 43% less time than the Rattle baseline and passed all 88,209 route checks.
- **[ForgeFS](https://github.com/zozo123/forgefs)** saves snapshots of working files and keeps both versions of a file when edits conflict. [Version 0.4.0](https://github.com/zozo123/forgefs/tree/v0.4.0) was tested for process crashes, not power loss.
- **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)** grades six Linux and eBPF programming tasks using proofs, model checks and tests in the Linux kernel. [QA report](https://github.com/zozo123/deltaos-gym/blob/main/qa/reports/release-report.json) · [Demo](https://zozo123.github.io/deltaos-gym/)
- **[Wasted Cycles](https://github.com/zozo123/wasted-cycles)** measures how long coding tools wait for builds and tests. **[Cache Is King](https://github.com/zozo123/cache-is-king)** shows which Docker build steps ran again and which data Linux had to reload from disk.

[More projects, demos and talks](PROJECTS.md)

## Upstream open source

[150+ merged open-source PRs](UPSTREAM.md) · [How I count pull requests](UPSTREAM.md#counting-convention)

| Project | Merged changes |
| --- | --- |
| Apache Airflow | [SandboxToolset](https://github.com/apache/airflow/pull/68847) runs shell commands and file operations outside Airflow workers. I added backends for [Boat](https://github.com/apache/airflow/pull/71725), [OpenSandbox](https://github.com/apache/airflow/pull/71676) and [OpenShell](https://github.com/apache/airflow/pull/73961). |
| Snowflake | The [sandboxed-shell plugin in coco-skills](https://github.com/Snowflake-Labs/coco-skills/pull/130) runs shell commands on a copy of the project. [Snowflake guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/) |
| Crabbox | I added the [Google Cloud Run provider](https://github.com/openclaw/crabbox/pull/1160) and a [limit on parallel jobs](https://github.com/openclaw/crabbox/pull/2935). |
| vLLM | I fixed a [crash in structured output](https://github.com/vllm-project/vllm/pull/73889) by making the engine and worker agree on the number of mask rows per request. |
| Magnitude | I [limited concurrent inference requests](https://github.com/magnitudedev/magnitude/pull/526) so the server can reject excess work when busy. |
| Omnigent | I kept the [bubblewrap helper](https://github.com/omnigent-ai/omnigent/pull/10058) alive across requests and fixed the [exit status for expired Databricks logins](https://github.com/omnigent-ai/omnigent/pull/10845). |

**Other contributions:** An Apache Spark maintainer committed [my patch for running user-defined functions in external workers](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232). Bazel imported my changes to [build archives](https://github.com/bazelbuild/bazel/pull/30365) and [review labels](https://github.com/bazelbuild/bazel/pull/30359) through Copybara. [These changes are outside the PR count.](UPSTREAM.md#other-upstream-changes)

**[Open proposals](UPSTREAM.md#open-pull-requests):** I proposed a [Snowflake profile for OpenShell](https://github.com/ai-openshell/openshell/pull/6832) and a way to run the Salesforce CLI in OpenShell through [Salesforce sf-skills](https://github.com/forcedotcom/sf-skills/pull/458).

## Papers

**How to check an agent’s work**

- **[Evidence-Aware MapReduce for Forkable Compute](https://arxiv.org/abs/2607.09689)** · arXiv:2607.09689, 2026. Uses evidence IDs to avoid counting the same result twice across branches. [Explorer](https://zozo123.github.io/boltzmann-mapreduce/#explorer) · [Code](https://github.com/zozo123/boltzmann-mapreduce)
- **[Speculative Sandboxes for Agentic Development](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/acceptance-aware-forkable-compute.pdf)** · Cambridge SRG companion, Oct 2026. Models how starting conditions, accuracy and permissions affect cost. The model does not measure runtime. [Math audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes)
- **[Evidence Frontiers](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/physics-guided/evidence-frontiers.pdf)** · Cambridge SRG follow-up, Oct 2026. Separates what agents try privately from what a controller can verify. [Equation audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes/physics-guided).
- **[Your Agent Escaped Without Escaping the Sandbox](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf)** · Zenity Summit companion, Oct 2026. A scripted agent changes test results by editing trusted files, not tests. [Deck & lab](https://github.com/zozo123/nyc-talk)

**Computational science, genomics & physics**

- **[A unique malignant cell type per patient tumor encoded in each cancer cell transcriptome](https://doi.org/10.1016/j.isci.2026.115139)** · *iScience* 2026. I helped design the methods and analyze data across 14 cancer types.
- **[CaXML](https://onlinelibrary.wiley.com/doi/10.1002/pro.70023)** · *Protein Science* 2025. I worked on machine learning models for calcium-binding proteins.
- **[Continuation Geometry Resolves Apparent Branch Splitting in Unequal-Mass Three-Body Orbits](https://github.com/zozo123/threebody-closing-the-open)** · Work in progress with Ori Chamo on the stability of orbits in the Li–Li–Liao catalog.

**Earlier papers and dissertation (2018–2023)**

- Genome architecture ([*Nat. Commun.* 2023](https://www.nature.com/articles/s41467-023-38429-1), [2021](https://www.nature.com/articles/s41467-021-21366-2))
- CRISPR screens & off-targets ([*Commun. Biol.* 2021](https://www.nature.com/articles/s42003-021-01929-1), [*Bioinform. Adv.* 2023](https://academic.oup.com/bioinformaticsadvances/article/3/1/vbad138/7295524))
- Actomyosin networks ([*PNAS* 2020](https://www.pnas.org/doi/10.1073/pnas.1922494117), [*Phys. Rev. E* 2020](https://pubmed.ncbi.nlm.nih.gov/33466104/), [*J. Phys. Chem. B* 2021](https://pubs.acs.org/doi/10.1021/acs.jpcb.1c04792))
- Protein folding ([*Phys. Rev. E* 2018](https://pubmed.ncbi.nlm.nih.gov/29776093/))
- PD-L1 drug response ([*Sci. Rep.* 2019](https://www.nature.com/articles/s41598-019-51537-7))
- [ENCODE pipelines](https://doi.org/10.1101/2023.04.04.535623) (preprint, 2023) · [Dissertation](https://search.proquest.com/openview/04865b477093cbcba3aecd4d02eb4dab/1?pq-origsite=gscholar&cbl=18750&diss=y) (University of Houston, 2020)

## Talks & teaching

**2026:** [Breaking Models](https://github.com/zozo123/breaking-models) · [LLMday NYC](https://llmday.com/2026-nyc-q4/) · [Zenity AI Agent Security Summit](https://github.com/zozo123/nyc-talk) · [Cambridge SRG Seminar](https://www.cst.cam.ac.uk/seminars/list/273181) · [Airflow Summit](https://www.youtube.com/watch?v=54Cfk91HNp8) · [Airflow Town Hall](https://zozo123.github.io/airflow-sandbox-townhall/) · [Slides & recordings](https://zozo123.github.io/#talks)

I teach [Engineering of Advanced Software Solutions](https://eass-part-a-2026-x.github.io/lecture-notes/) at HIT. My research in computational genomics and physical biology includes work with Baylor College of Medicine, Rice University and Harvard Medical School.

[CV (PDF)](https://yossieliaz.netlify.app/cv/Yossi-Eliaz-CV.pdf) · [Research index](https://yossieliaz.netlify.app/research/) · [Text profile](https://yossieliaz.netlify.app/agent.txt)
