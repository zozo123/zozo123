# Yossi Eliaz

**Principal Engineer, AI Systems** at [Incredibuild](https://incredibuild.com/)

I build sandboxes (isolated environments) so AI coding agents (programs that write code) can run and prove their work: [Airflow](https://github.com/apache/airflow/pull/68847), [vLLM](https://github.com/zozo123/inferoa-demo), [Snowflake/OpenShell](https://github.com/zozo123/sandboxed-shell) and [Crabbox](https://github.com/openclaw/crabbox).

Senior Lecturer at Holon Institute of Technology (HIT), with a PhD from the University of Houston.

[Personal website](https://yossieliaz.netlify.app/) · [CV](https://yossieliaz.netlify.app/cv/Yossi-Eliaz-CV.pdf) · [Collected Works](https://zozo123.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=NL1ZyOgAAAAJ) · [LinkedIn](https://www.linkedin.com/in/yossi-eliaz/)

<a name="selected-systems--production-proof"></a>

## Selected work

- **[boat-factory](https://github.com/zozo123/boat-factory)** writes and tests code changes in separate sandboxes. [v12.3.0](https://github.com/zozo123/boat-factory/releases/tag/v12.3.0) passed 14 of 15 real bug-fix tasks from 7 open-source Python repos, 14 on the first try, using 58 sandboxes. Install with `brew install zozo123/tap/boatfactory` or `npx boatfactory`; see the [website](https://zozo123.github.io/boat-factory/). *“Boat factory is your low-maintenance, affordable BFF”*
- **[maze-factory](https://github.com/zozo123/maze-factory)** tests faster versions of a maze solver; on [maze-eval](https://github.com/vincentkoc/maze-eval), the best version took about 43% less time than the original and passed all 88,209 route checks.
- **[DeltaOS Gym](https://github.com/zozo123/deltaos-gym)** grades six programming tasks for Linux and eBPF (small programs that run inside the Linux kernel, the core of the operating system), using proofs and tests. [Demo](https://zozo123.github.io/deltaos-gym/)
- **[ForgeFS](https://github.com/zozo123/forgefs)** saves snapshots (copies of files at a given moment) and keeps both versions when edits conflict; [v0.4.0](https://github.com/zozo123/forgefs/tree/v0.4.0) was tested for process crashes, not power loss.

[More projects, demos and talks](PROJECTS.md)

## How I check a code change

Before a change can merge, a person must approve the exact snapshot that passed the recorded tests.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/admission-stack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/admission-stack-bright.svg">
  <img src="assets/admission-stack-bright.svg" alt="Five jobs: the agent proposes and verifies changes, tests report pass or fail, a snapshot freezes the files, a sandbox enforces limits, and a human decides. The agent can't approve its own change.">
</picture>

## Upstream open source

[150+ merged open-source PRs](UPSTREAM.md) (PR: a proposed code change) · [How I count pull requests](UPSTREAM.md#counting-convention)

| Project | Merged changes |
| --- | --- |
| Apache Airflow (schedules workflows) | [SandboxToolset](https://github.com/apache/airflow/pull/68847) runs commands and file operations outside Airflow workers, with my additions for [Boat](https://github.com/apache/airflow/pull/71725), [OpenSandbox](https://github.com/apache/airflow/pull/71676) and [OpenShell](https://github.com/apache/airflow/pull/73961) sandboxes. |
| Snowflake (cloud data platform) | My [sandboxed-shell plugin](https://github.com/Snowflake-Labs/coco-skills/pull/130) lets Snowflake's command-line tool run terminal commands on a copy of a project ([Snowflake guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/)). |
| Crabbox (runs remote builds and tests) | I added support for [Google Cloud Run](https://github.com/openclaw/crabbox/pull/1160) and a [limit on parallel jobs](https://github.com/openclaw/crabbox/pull/2935). |
| vLLM (serves AI models) | I fixed a [crash](https://github.com/vllm-project/vllm/pull/73889) when vLLM generated text in a fixed output format. |
| Magnitude | I [limited simultaneous AI requests](https://github.com/magnitudedev/magnitude/pull/526) so a busy server can reject excess work. |
| Omnigent | I kept the [bubblewrap helper](https://github.com/omnigent-ai/omnigent/pull/10058), which creates Linux sandboxes, alive across requests and fixed [exit codes for expired Databricks logins](https://github.com/omnigent-ai/omnigent/pull/10845). |

**Also adopted:** [Apache Spark (data processing): running user-defined functions in external workers](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232) · [Bazel (build tool): build archives](https://github.com/bazelbuild/bazel/pull/30365) · [Bazel: review labels](https://github.com/bazelbuild/bazel/pull/30359) ([not included in the PR count](UPSTREAM.md#other-upstream-changes))

**[Open proposals](UPSTREAM.md#open-pull-requests):** [Snowflake profile for OpenShell](https://github.com/ai-openshell/openshell/pull/6832) · [Salesforce command-line tool in OpenShell](https://github.com/forcedotcom/sf-skills/pull/458)

## Papers

- [Evidence-Aware MapReduce for Forkable Compute](https://arxiv.org/abs/2607.09689), 2026: avoids counting the same result twice across branches of a split computation. [Explorer](https://zozo123.github.io/boltzmann-mapreduce/#explorer) · [Code](https://github.com/zozo123/boltzmann-mapreduce)
- [Speculative Sandboxes for Agentic Development](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/acceptance-aware-forkable-compute.pdf), 2026: models how starting conditions, accuracy and permissions affect cost, not runtime. [Math audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes)
- [Evidence Frontiers](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/physics-guided/evidence-frontiers.pdf), 2026: separates what agents try privately from what a controller can verify. [Equation audit](https://github.com/zozo123/cam-talk-london-26/tree/main/speculative-sandboxes/physics-guided)
- [Your Agent Escaped Without Escaping the Sandbox](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf), 2026: shows a scripted agent changing test results by editing files the tests trust. [Slides & lab](https://github.com/zozo123/nyc-talk)

<details>
<summary>Other papers and dissertation</summary>

- [A unique malignant cell type per patient tumor encoded in each cancer cell transcriptome](https://doi.org/10.1016/j.isci.2026.115139) · *iScience* 2026; I helped design and analyze gene activity data from 14 cancer types.
- [CaXML](https://onlinelibrary.wiley.com/doi/10.1002/pro.70023) · *Protein Science* 2025. Machine learning models for calcium-binding proteins.
- [Continuation Geometry Resolves Apparent Branch Splitting in Unequal-Mass Three-Body Orbits](https://github.com/zozo123/threebody-closing-the-open) · Work in progress with Ori Chamo on orbit stability.
- **2018–2023:** Genome architecture ([*Nat. Commun.* 2023](https://www.nature.com/articles/s41467-023-38429-1), [2021](https://www.nature.com/articles/s41467-021-21366-2)) · CRISPR screens & off-targets ([*Commun. Biol.* 2021](https://www.nature.com/articles/s42003-021-01929-1), [*Bioinform. Adv.* 2023](https://academic.oup.com/bioinformaticsadvances/article/3/1/vbad138/7295524)) · Actomyosin networks ([*PNAS* 2020](https://www.pnas.org/doi/10.1073/pnas.1922494117), [*Phys. Rev. E* 2020](https://pubmed.ncbi.nlm.nih.gov/33466104/), [*J. Phys. Chem. B* 2021](https://pubs.acs.org/doi/10.1021/acs.jpcb.1c04792))
- Protein folding ([*Phys. Rev. E* 2018](https://pubmed.ncbi.nlm.nih.gov/29776093/)) · PD-L1 drug response ([*Sci. Rep.* 2019](https://www.nature.com/articles/s41598-019-51537-7)) · [ENCODE pipelines](https://doi.org/10.1101/2023.04.04.535623) (preprint, 2023) · [Dissertation](https://search.proquest.com/openview/04865b477093cbcba3aecd4d02eb4dab/1?pq-origsite=gscholar&cbl=18750&diss=y) (University of Houston, 2020)

[Research index](https://yossieliaz.netlify.app/research/)

</details>

## Talks

**2026:** [Breaking Models](https://github.com/zozo123/breaking-models) ([slides](https://zozo123.github.io/breaking-models/)) · [LLMday NYC](https://llmday.com/2026-nyc-q4/) · [Zenity AI Agent Security Summit](https://github.com/zozo123/nyc-talk) · [Cambridge SRG Seminar](https://www.cst.cam.ac.uk/seminars/list/273181) · [Airflow Summit](https://www.youtube.com/watch?v=54Cfk91HNp8) · [Airflow Town Hall](https://zozo123.github.io/airflow-sandbox-townhall/) · [All slides & recordings](https://zozo123.github.io/#talks)

I teach [Engineering of Advanced Software Solutions](https://eass-part-a-2026-x.github.io/lecture-notes/) at HIT; my research includes work with Baylor College of Medicine, Rice University and Harvard Medical School. · [Text profile](https://yossieliaz.netlify.app/agent.txt)
