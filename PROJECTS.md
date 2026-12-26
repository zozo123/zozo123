# Public projects and repositories

**Inventory verified: December 25, 2026.** This index covers selected public projects. I list [upstream contributions](UPSTREAM.md) separately.

[Tools](#tools-runtimes-and-integrations) · [Research](#computational-science-research-and-evaluations) · [Sandbox demos](#sandbox-experiments-and-agent-demonstrations) · [Writing and teaching](#writing-talks-and-teaching) · [Other projects](#other-public-projects-and-interactive-experiments) · [Archives and forks](#archives-and-forks)

## December highlights

- **[boat-factory](https://github.com/zozo123/boat-factory)** — A command-line tool (CLI) written in Blood using [CrystalFab](https://github.com/zozo123/crystalfab). It creates a patch in one sandbox, tests it in another and leaves approval to a person. *“Boat factory is your low-maintenance, affordable BFF”*
- **[breaking-models](https://github.com/zozo123/breaking-models)** — Slides and demos for the Breaking Models talk [Your AI Agent Said the Tests Passed. They Never Ran.](https://zozo123.github.io/breaking-models/) The demos check for missing tests, changed tests and results from an older version of the code.
- **[maze-factory](https://github.com/zozo123/maze-factory)** — Rattle optimization results for [maze-eval](https://github.com/vincentkoc/maze-eval). The rebuilt solver passed all 88,209 route checks. It took 42.8% less time than the Rattle baseline in [paired runs on the same machine](https://github.com/zozo123/maze-factory/blob/main/artifacts/campaign_report.json).

## Tools, runtimes and integrations

- **[forgefs](https://github.com/zozo123/forgefs)** — Rust tool for saving workspace snapshots and keeping both sides of conflicting edits. Version 0.4.0 is not a POSIX filesystem.
- **[deltaos-gym](https://github.com/zozo123/deltaos-gym)** — Six Linux and eBPF tasks with automated grading. Each result records the proof, model check or test the grader used.
- **[crystalfab](https://github.com/zozo123/crystalfab)** — Formerly SWFactory. This alpha tool takes a GitHub issue through planning, tests and review. A person approves the plan and decides whether to merge. The [local demo](https://zozo123.github.io/crystalfab/) uses scripted approvals and makes no model calls.
- **[cache-is-king](https://github.com/zozo123/cache-is-king)** — Go CLI for checking which BuildKit layers can be reused and which pages Linux had to reload from disk.
- **[wasted-cycles](https://github.com/zozo123/wasted-cycles)** — Measures time spent waiting for builds and tests in coding sessions and GitHub Actions.
- **[sandboxed-shell](https://github.com/zozo123/sandboxed-shell)** — Sends only the shell commands from Snowflake CoCo CLI and Claude Code to OpenShell. They run on a copy of the project. [CoCo plugin](https://github.com/Snowflake-Labs/coco-skills/tree/main/plugins/sandboxed-shell) · [Snowflake guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/)
- **[sf-sandboxed-shell](https://github.com/zozo123/sf-sandboxed-shell)** — Runs the Salesforce CLI in OpenShell. The gateway holds the token, but other programs in the sandbox can still make requests to the configured host. [Salesforce sf-skills proposal](https://github.com/forcedotcom/sf-skills/pull/458)
- **[shirudo-codex-poc](https://github.com/zozo123/shirudo-codex-poc)** — Tests npm releases with Codex, a temporary registry and a change to Shirudo policy on Boat.
- **[ibrowse-mcp](https://github.com/zozo123/ibrowse-mcp)** — Read-only server that records a timeline of activity from an existing Chrome or Chromium session.
- **[airflow-provider-sandbox](https://github.com/zozo123/airflow-provider-sandbox)** — Experimental Airflow provider for running tasks in sandboxes. Separate from [SandboxToolset in Apache Airflow](https://github.com/apache/airflow/pull/68847).
- **[pydantic-ai-boat](https://github.com/zozo123/pydantic-ai-boat)** — Community extension for running commands and working with files in Boat sandboxes from Pydantic AI.
- **[rust-rover-plugin-crabbox](https://github.com/zozo123/rust-rover-plugin-crabbox)** — Kotlin plugin for running Cargo builds and tests through Crabbox from RustRover.
- **[sandbox-transform-for-apache-kafka-connect](https://github.com/zozo123/sandbox-transform-for-apache-kafka-connect)** — Experimental Kafka Connect extension that runs transformations in WebAssembly or Docker Sandboxes. Independent of Apache Kafka.
- **[eass-auto-grader](https://github.com/zozo123/eass-auto-grader)** — Helps instructors grade repositories and flag similar submissions for review.
- **[zozoBrain](https://github.com/zozo123/zozoBrain)** — A small decision network with hand-written weights. It checks the edit history each time it loads and abstains when no preference is set.

## Computational science, research and evaluations

- **[receipt-kit](https://github.com/zozo123/receipt-kit)** — Compares a benchmark claim with measurements you provide and saves the comparison as Markdown and JSON. It does not collect the measurements.
- **[agent-isolation-scoreboard](https://github.com/zozo123/agent-isolation-scoreboard)** — A draft method for testing how well tools isolate agent activity. No scores published yet.
- **[boltzmann-mapreduce](https://github.com/zozo123/boltzmann-mapreduce)** — Combines results across branches and checks for repeated evidence IDs. It cannot detect every dependency between results. [Preprint](https://arxiv.org/abs/2607.09689) · [PDF](https://zozo123.github.io/boltzmann-mapreduce/evidence-aware-reduction.pdf)
- **[threebody-closing-the-open](https://github.com/zozo123/threebody-closing-the-open)** — Code and draft paper on the stability of three-body orbits: *Continuation Geometry Resolves Apparent Branch Splitting in Unequal-Mass Three-Body Orbits*.
- **[gemma-to-jev](https://github.com/zozo123/gemma-to-jev)** — Rust prototype for getting structured decisions from Gemma 3. Includes local measurements and examples of how decisions can influence each other.
- **[fly-fruit-fly](https://github.com/zozo123/fly-fruit-fly)** — SuperFly uses a model of fruit-fly neural connections to control a simulated fly. The demo shows a successful flight. Five of ten test flights succeeded.
- **[t2t-vs-grch38](https://github.com/zozo123/t2t-vs-grch38)** — Compares the sequence composition of two human reference genomes, T2T-CHM13 and GRCh38. It uses a rule to find CpG-rich regions, not existing CpG island annotations.
- **[genomics-sandboxes](https://github.com/zozo123/genomics-sandboxes)** — Splits a 24-chromosome analysis into parallel tasks that start from a shared snapshot, then collects the results.
- **[open-physics-problems](https://github.com/zozo123/open-physics-problems)** — A list of open questions, grouped by how they might be tested and where an agent might help.
- **[GULI-SET](https://github.com/zozo123/GULI-SET)** — A synthetic benchmark for spotting related evidence presented as independent. The baseline scores are simulated.
- **[protein-lab](https://github.com/zozo123/protein-lab)** — Demo of how to generate, load and view peptide structures in an Omnigent workflow.
- **[sol-exec-bench](https://github.com/zozo123/sol-exec-bench)** — A proposed benchmark for GPU kernels. No results yet.

## Sandbox experiments and agent demonstrations

- **[hermetic-agents-demo](https://github.com/zozo123/hermetic-agents-demo)** — Offline demo with separate scripts for writing code, testing it and checking the answer against a hidden reference.
- **[env-rosetta](https://github.com/zozo123/env-rosetta)** — A Wordle exercise for comparing four reinforcement learning frameworks. The transcripts are scripted.
- **[env-rosetta-page](https://github.com/zozo123/env-rosetta-page)** — Companion page for the Wordle demos.
- **[repo2rlenv-crabbox-demo](https://github.com/zozo123/repo2rlenv-crabbox-demo)** — Demo page for a sandboxed Repo2RLEnv scoring experiment; upstream PR was closed unmerged.
- **[odysseus-crabbox-demo](https://github.com/zozo123/odysseus-crabbox-demo)** — An Odysseus workspace running in a disposable Crabbox sandbox.
- **[inferoa-demo](https://github.com/zozo123/inferoa-demo)** — Simulates token costs in a browser and shows records from separate vLLM runs in sandboxes.
- **[inferoa-receipts](https://github.com/zozo123/inferoa-receipts)** — An example of an agent fixing a test failure caused by a missing time zone.
- **[gx-sandbox-demo](https://github.com/zozo123/gx-sandbox-demo)** — Minimal Great Expectations validation example with an intentionally failing check.
- **[unity-loop](https://github.com/zozo123/unity-loop)** — Prototype in which Claude proposes and scores variations of a CSS scene running in a sandbox.
- **[unity-loop-page](https://github.com/zozo123/unity-loop-page)** — Landing page for the Unity scene-variant proof of concept.
- **[pokeloop](https://github.com/zozo123/pokeloop)** — A Pokémon Crystal-style viewer for comparing prompts. The public demo uses scripted playback.
- **[agentic-airbyte](https://github.com/zozo123/agentic-airbyte)** — A Python worker processed 50,000 rows. The full Crabbox and Airbyte workflow is still a proposal.
- **[bazel-monty](https://github.com/zozo123/bazel-monty)** — Bazel 9 and Pydantic Monty demo comparing local builds with and without a populated cache.
- **[wolfram-fb0](https://github.com/zozo123/wolfram-fb0)** — Three attempts to implement Rule 30 in assembly with a local model. None produced the correct result.
- **[rust-china-conf](https://github.com/zozo123/rust-china-conf)** — Rust robotics demo that simulates what happens when sensor readings go stale.
- **[unkernel-llmasm-demos](https://github.com/zozo123/unkernel-llmasm-demos)** — Five recordings of Linux sandboxes running in WebAssembly and llm.asm running inference in x86-64 assembly. Includes commands and results from a stress test on Boat.

## Writing, talks and teaching

- **[zozo123](https://github.com/zozo123/zozo123)** — This GitHub profile, project index and record of upstream contributions.
- **[zozo123.github.io](https://github.com/zozo123/zozo123.github.io)** — Source for [Collected Works](https://zozo123.github.io/), my articles and interactive demos.
- **[sandboxes-why-how-when](https://github.com/zozo123/sandboxes-why-how-when)** — Interactive guide to choosing where to isolate code written by agents.
- **[sandbox-landscape](https://github.com/zozo123/sandbox-landscape)** — Comparison of sandbox tools and their trade-offs, including prices from May 2026.
- **[gha-cache-field-guide](https://github.com/zozo123/gha-cache-field-guide)** — Field guide contrasting GitHub Actions, BuildKit and other cache mechanisms.
- **[the-living-layer](https://github.com/zozo123/the-living-layer)** — Essay and early prototype on keeping state across sandbox runs.
- **[loop-coming-apart](https://github.com/zozo123/loop-coming-apart)** — Essay on how coding agents use disposable environments during development.
- **[how-stackoverflow-taught-ai](https://github.com/zozo123/how-stackoverflow-taught-ai)** — Sourced interactive article about Stack Overflow data and AI coding models.
- **[databases-in-the-ai-era](https://github.com/zozo123/databases-in-the-ai-era)** — Essays and AI-drafted database course material; the proposed course has not yet been taught.
- **[microservices-to-microcells](https://github.com/zozo123/microservices-to-microcells)** — A proposal for splitting long-running workflows into isolated tasks.
- **[intel-story](https://github.com/zozo123/intel-story)** — Opinion infographic on Intel strategic decisions and execution.
- **[airflow-sandbox-townhall](https://github.com/zozo123/airflow-sandbox-townhall)** — Slides for the July 2026 Apache Airflow virtual town hall on ephemeral task sandboxes.
- **[nyc-talk](https://github.com/zozo123/nyc-talk)** — Slides, [paper](https://github.com/zozo123/nyc-talk/blob/main/paper/paper.pdf) and a scripted demo of how test results can change without escaping a sandbox.
- **[cam-talk-london-26](https://github.com/zozo123/cam-talk-london-26)** — Cambridge seminar slides, [Speculative Sandboxes](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/acceptance-aware-forkable-compute.pdf) and [Evidence Frontiers](https://github.com/zozo123/cam-talk-london-26/blob/main/speculative-sandboxes/physics-guided/evidence-frontiers.pdf), with code to check the equations.
- **[llmday-2026-show-visuals](https://github.com/zozo123/llmday-2026-show-visuals)** — Presentation materials for LLMday NYC 2026.
- **[free-intelligence](https://github.com/zozo123/free-intelligence)** — Film and essay about model answers versus agent harnesses, plus a Cline CLI wrapper.
- **[stochastic-cpu](https://github.com/zozo123/stochastic-cpu)** — Opinion essay about cloud infrastructure, cache hierarchy and AI-agent economics.
- **[rust-it-up](https://github.com/zozo123/rust-it-up)** — Example scorecard for migrating to Rust. The scanner is simulated and the estimates are unaudited.

## Other public projects and interactive experiments

- **[peter-gt-your-org](https://github.com/zozo123/peter-gt-your-org)** — Playful Next.js comparison of GitHub organization activity in a made-up 'Peter' unit.
- **[has-steipete-hit-1m-github-ytd](https://github.com/zozo123/has-steipete-hit-1m-github-ytd)** — Unofficial tracker of a public account's GitHub contribution activity.
- **[market-making-sandbox](https://github.com/zozo123/market-making-sandbox)** — Interactive market-microstructure explainer with 13 browser-based simulations.
- **[microprice-sandbox](https://github.com/zozo123/microprice-sandbox)** — A simulation of the Avellaneda–Stoikov market-making model using synthetic data.
- **[kalpi-map](https://github.com/zozo123/kalpi-map)** — Hebrew polling-station and per-station results map for the 26th Knesset.
- **[milyon](https://github.com/zozo123/milyon)** — Hebrew demo of a service for responding to sales leads. It is not a commercial offer.
- **[port-folio-momo](https://github.com/zozo123/port-folio-momo)** — Public HTML repository; no description was provided in GitHub metadata.
- **[radar-0-to-60-undergrad-cs](https://github.com/zozo123/radar-0-to-60-undergrad-cs)** — A four-part introduction to processing radar signals in Python.

## Archives and forks

### Archived originals

- [QC-IL](https://github.com/zozo123/QC-IL)
- [cpython-module](https://github.com/zozo123/cpython-module)
- [demo-eleven-labs](https://github.com/zozo123/demo-eleven-labs)
- [docker-k8s-tf-helm](https://github.com/zozo123/docker-k8s-tf-helm)
- [docker-without-swarm](https://github.com/zozo123/docker-without-swarm)
- [mirca-paper-scripts](https://github.com/zozo123/mirca-paper-scripts)
- [spark-udf-sbx](https://github.com/zozo123/spark-udf-sbx)
- [test-pi-harness-polymarket](https://github.com/zozo123/test-pi-harness-polymarket)
- [verilog_final_project](https://github.com/zozo123/verilog_final_project)
- [xor-fractal-fb0](https://github.com/zozo123/xor-fractal-fb0)

### Forks

These are copies of other projects. My [upstream contributions](UPSTREAM.md) are listed separately.

<details>
<summary>Active forks</summary>

- [AlgorithmVisualizer](https://github.com/zozo123/AlgorithmVisualizer)
- [BehiSecc-awesome-claude-skills](https://github.com/zozo123/BehiSecc-awesome-claude-skills)
- [Chat2AnyLLM-awesome-repo-configs](https://github.com/zozo123/Chat2AnyLLM-awesome-repo-configs)
- [ComposioHQ-awesome-claude-skills](https://github.com/zozo123/ComposioHQ-awesome-claude-skills)
- [Craft](https://github.com/zozo123/Craft)
- [Ezeafk-awesome-agent-skills](https://github.com/zozo123/Ezeafk-awesome-agent-skills)
- [FreeCAD](https://github.com/zozo123/FreeCAD)
- [GetBindu-awesome-claude-code-and-skills](https://github.com/zozo123/GetBindu-awesome-claude-code-and-skills)
- [Nim](https://github.com/zozo123/Nim)
- [OndselSolver](https://github.com/zozo123/OndselSolver)
- [airflow](https://github.com/zozo123/airflow)
- [awesome-temporal](https://github.com/zozo123/awesome-temporal)
- [bazel](https://github.com/zozo123/bazel)
- [cargo](https://github.com/zozo123/cargo)
- [coco-skills](https://github.com/zozo123/coco-skills)
- [composio](https://github.com/zozo123/composio)
- [composio-community-awesome-codex-skills](https://github.com/zozo123/composio-community-awesome-codex-skills)
- [crabbox](https://github.com/zozo123/crabbox)
- [itgoyo-awesome-agent-skills](https://github.com/zozo123/itgoyo-awesome-agent-skills)
- [jamesmurdza-awesome-ai-devtools](https://github.com/zozo123/jamesmurdza-awesome-ai-devtools)
- [jghoman-awesome-apache-airflow](https://github.com/zozo123/jghoman-awesome-apache-airflow)
- [karanb192-awesome-claude-skills](https://github.com/zozo123/karanb192-awesome-claude-skills)
- [kodustech-awesome-agent-skills](https://github.com/zozo123/kodustech-awesome-agent-skills)
- [magnitude](https://github.com/zozo123/magnitude)
- [mecatl](https://github.com/zozo123/mecatl)
- [numpy](https://github.com/zozo123/numpy)
- [nushell](https://github.com/zozo123/nushell)
- [omarchy](https://github.com/zozo123/omarchy)
- [omnigent](https://github.com/zozo123/omnigent)
- [openclaw](https://github.com/zozo123/openclaw)
- [openshell](https://github.com/zozo123/openshell)
- [pequalnp-proofs](https://github.com/zozo123/pequalnp-proofs)
- [pydantic-ai](https://github.com/zozo123/pydantic-ai)
- [rakazo](https://github.com/zozo123/rakazo)
- [sandbox-sdk](https://github.com/zozo123/sandbox-sdk)
- [sf-skills](https://github.com/zozo123/sf-skills)
- [sfquickstarts](https://github.com/zozo123/sfquickstarts)
- [skillmatic-ai-awesome-agent-skills](https://github.com/zozo123/skillmatic-ai-awesome-agent-skills)
- [spark](https://github.com/zozo123/spark)
- [sun.day](https://github.com/zozo123/sun.day)
- [the-super-tiny-compiler](https://github.com/zozo123/the-super-tiny-compiler)
- [transforms-for-apache-kafka-connect](https://github.com/zozo123/transforms-for-apache-kafka-connect)
- [truefoundry-awesome-skills-registry](https://github.com/zozo123/truefoundry-awesome-skills-registry)
- [vllm](https://github.com/zozo123/vllm)
- [zed](https://github.com/zozo123/zed)

</details>

<details>
<summary>Archived forks</summary>

- [AFINES](https://github.com/zozo123/AFINES)
- [AgentENV-1](https://github.com/zozo123/AgentENV-1)
- [ClickHouse](https://github.com/zozo123/ClickHouse)
- [ColabFold](https://github.com/zozo123/ColabFold)
- [CoronAlerts](https://github.com/zozo123/CoronAlerts)
- [Diffusion-Matlab-Code](https://github.com/zozo123/Diffusion-Matlab-Code)
- [EigenVector](https://github.com/zozo123/EigenVector)
- [EuroPython2011_HighPerformanceComputing](https://github.com/zozo123/EuroPython2011_HighPerformanceComputing)
- [FARM-Intro](https://github.com/zozo123/FARM-Intro)
- [FFmpeg](https://github.com/zozo123/FFmpeg)
- [Flye](https://github.com/zozo123/Flye)
- [HiCSampler](https://github.com/zozo123/HiCSampler)
- [IBMQuantumChallenge2020](https://github.com/zozo123/IBMQuantumChallenge2020)
- [Latex-based-business-plan-template](https://github.com/zozo123/Latex-based-business-plan-template)
- [NodeBB](https://github.com/zozo123/NodeBB)
- [OpenAPI-Specification](https://github.com/zozo123/OpenAPI-Specification)
- [OpenCoder-llm](https://github.com/zozo123/OpenCoder-llm)
- [OpenFermion](https://github.com/zozo123/OpenFermion)
- [POSSUM](https://github.com/zozo123/POSSUM)
- [Programming-iOS-Book-Examples](https://github.com/zozo123/Programming-iOS-Book-Examples)
- [Repo2RLEnv](https://github.com/zozo123/Repo2RLEnv)
- [SpringerDownloader](https://github.com/zozo123/SpringerDownloader)
- [TADbit](https://github.com/zozo123/TADbit)
- [agent-skills](https://github.com/zozo123/agent-skills)
- [agentbox](https://github.com/zozo123/agentbox)
- [agnt](https://github.com/zozo123/agnt)
- [android_kernel_samsung_degas](https://github.com/zozo123/android_kernel_samsung_degas)
- [angular](https://github.com/zozo123/angular)
- [annyang](https://github.com/zozo123/annyang)
- [ansible](https://github.com/zozo123/ansible)
- [asi-django-example-project](https://github.com/zozo123/asi-django-example-project)
- [avo](https://github.com/zozo123/avo)
- [awesome-CRISPR](https://github.com/zozo123/awesome-CRISPR)
- [awesome-deep-learning-papers](https://github.com/zozo123/awesome-deep-learning-papers)
- [awesome-machine-learning](https://github.com/zozo123/awesome-machine-learning)
- [awesome-tensorflow](https://github.com/zozo123/awesome-tensorflow)
- [aws-okta](https://github.com/zozo123/aws-okta)
- [awsemmd](https://github.com/zozo123/awsemmd)
- [axios](https://github.com/zozo123/axios)
- [balena](https://github.com/zozo123/balena)
- [benchmarks](https://github.com/zozo123/benchmarks)
- [binnavi](https://github.com/zozo123/binnavi)
- [bitcoin](https://github.com/zozo123/bitcoin)
- [bktree-javascript](https://github.com/zozo123/bktree-javascript)
- [blogless](https://github.com/zozo123/blogless)
- [bootstrap](https://github.com/zozo123/bootstrap)
- [boxroom](https://github.com/zozo123/boxroom)
- [buildbot](https://github.com/zozo123/buildbot)
- [buzz](https://github.com/zozo123/buzz)
- [camel](https://github.com/zozo123/camel)
- [celery](https://github.com/zozo123/celery)
- [chip-seq-pipeline](https://github.com/zozo123/chip-seq-pipeline)
- [claude-plugins-official](https://github.com/zozo123/claude-plugins-official)
- [codex](https://github.com/zozo123/codex)
- [cognee](https://github.com/zozo123/cognee)
- [computesdk](https://github.com/zozo123/computesdk)
- [conductor](https://github.com/zozo123/conductor)
- [coursera-android](https://github.com/zozo123/coursera-android)
- [cs344](https://github.com/zozo123/cs344)
- [cuckoo](https://github.com/zozo123/cuckoo)
- [cvxopt](https://github.com/zozo123/cvxopt)
- [data-science](https://github.com/zozo123/data-science)
- [dbt-core](https://github.com/zozo123/dbt-core)
- [deepagents](https://github.com/zozo123/deepagents)
- [docker](https://github.com/zozo123/docker)
- [docker-ce](https://github.com/zozo123/docker-ce)
- [docker-cli](https://github.com/zozo123/docker-cli)
- [docker-py](https://github.com/zozo123/docker-py)
- [docs](https://github.com/zozo123/docs)
- [duckdb](https://github.com/zozo123/duckdb)
- [element-web](https://github.com/zozo123/element-web)
- [ethereum-alarm-clock](https://github.com/zozo123/ethereum-alarm-clock)
- [eve](https://github.com/zozo123/eve)
- [extensions](https://github.com/zozo123/extensions)
- [flipt](https://github.com/zozo123/flipt)
- [flue](https://github.com/zozo123/flue)
- [folly](https://github.com/zozo123/folly)
- [fuzzywuzzy](https://github.com/zozo123/fuzzywuzzy)
- [go-ethereum](https://github.com/zozo123/go-ethereum)
- [godepgraph](https://github.com/zozo123/godepgraph)
- [godot](https://github.com/zozo123/godot)
- [great_expectations](https://github.com/zozo123/great_expectations)
- [gym](https://github.com/zozo123/gym)
- [harbor](https://github.com/zozo123/harbor)
- [hermes-agent](https://github.com/zozo123/hermes-agent)
- [homebrew](https://github.com/zozo123/homebrew)
- [hugo-theme-blueberry-detox](https://github.com/zozo123/hugo-theme-blueberry-detox)
- [hugo-uno](https://github.com/zozo123/hugo-uno)
- [ibrute](https://github.com/zozo123/ibrute)
- [igv-jupyter](https://github.com/zozo123/igv-jupyter)
- [kinomajs](https://github.com/zozo123/kinomajs)
- [kubernetes](https://github.com/zozo123/kubernetes)
- [lamellipodium](https://github.com/zozo123/lamellipodium)
- [lammps](https://github.com/zozo123/lammps)
- [libfreenect](https://github.com/zozo123/libfreenect)
- [librsync-go](https://github.com/zozo123/librsync-go)
- [linux](https://github.com/zozo123/linux)
- [llama.cpp](https://github.com/zozo123/llama.cpp)
- [llvm-project](https://github.com/zozo123/llvm-project)
- [lmctfy](https://github.com/zozo123/lmctfy)
- [loopy](https://github.com/zozo123/loopy)
- [mathgen](https://github.com/zozo123/mathgen)
- [matplotlib](https://github.com/zozo123/matplotlib)
- [mininet](https://github.com/zozo123/mininet)
- [mistral-vibe](https://github.com/zozo123/mistral-vibe)
- [mojombo.github.io](https://github.com/zozo123/mojombo.github.io)
- [mongo](https://github.com/zozo123/mongo)
- [monty](https://github.com/zozo123/monty)
- [n8n](https://github.com/zozo123/n8n)
- [nanoclaw](https://github.com/zozo123/nanoclaw)
- [navidrome](https://github.com/zozo123/navidrome)
- [netdata](https://github.com/zozo123/netdata)
- [netlify-example](https://github.com/zozo123/netlify-example)
- [networkx](https://github.com/zozo123/networkx)
- [node-capstone](https://github.com/zozo123/node-capstone)
- [nvidia-docker](https://github.com/zozo123/nvidia-docker)
- [objectbox-java](https://github.com/zozo123/objectbox-java)
- [odysseus](https://github.com/zozo123/odysseus)
- [opencv](https://github.com/zozo123/opencv)
- [openlibrary](https://github.com/zozo123/openlibrary)
- [orioledb](https://github.com/zozo123/orioledb)
- [osqa](https://github.com/zozo123/osqa)
- [ov_ftdi](https://github.com/zozo123/ov_ftdi)
- [panopticon](https://github.com/zozo123/panopticon)
- [parallellocalypse-client](https://github.com/zozo123/parallellocalypse-client)
- [parallellocalypse-hub](https://github.com/zozo123/parallellocalypse-hub)
- [phoenix](https://github.com/zozo123/phoenix)
- [prefect](https://github.com/zozo123/prefect)
- [pulpino](https://github.com/zozo123/pulpino)
- [pydantic-ai-harness](https://github.com/zozo123/pydantic-ai-harness)
- [qira](https://github.com/zozo123/qira)
- [qrush.github.com](https://github.com/zozo123/qrush.github.com)
- [quilt](https://github.com/zozo123/quilt)
- [rapids-single-cell-examples](https://github.com/zozo123/rapids-single-cell-examples)
- [red](https://github.com/zozo123/red)
- [ruflo](https://github.com/zozo123/ruflo)
- [runc](https://github.com/zozo123/runc)
- [rust](https://github.com/zozo123/rust)
- [saleor-platform](https://github.com/zozo123/saleor-platform)
- [samples](https://github.com/zozo123/samples)
- [scriptcase-docker](https://github.com/zozo123/scriptcase-docker)
- [spec](https://github.com/zozo123/spec)
- [sqlfluff](https://github.com/zozo123/sqlfluff)
- [sqlmap](https://github.com/zozo123/sqlmap)
- [sslstrip](https://github.com/zozo123/sslstrip)
- [straw](https://github.com/zozo123/straw)
- [subsurface](https://github.com/zozo123/subsurface)
- [swarm](https://github.com/zozo123/swarm)
- [tabnet_fork](https://github.com/zozo123/tabnet_fork)
- [tcrdist3](https://github.com/zozo123/tcrdist3)
- [teleport](https://github.com/zozo123/teleport)
- [tensorflow](https://github.com/zozo123/tensorflow)
- [theZoo](https://github.com/zozo123/theZoo)
- [transformers](https://github.com/zozo123/transformers)
- [tutanota](https://github.com/zozo123/tutanota)
- [typeahead.js](https://github.com/zozo123/typeahead.js)
- [vcell-solvers](https://github.com/zozo123/vcell-solvers)
- [vitess](https://github.com/zozo123/vitess)
- [vuls](https://github.com/zozo123/vuls)
- [wikidump](https://github.com/zozo123/wikidump)
- [yochze.github.com](https://github.com/zozo123/yochze.github.com)

</details>

[Profile](README.md) · [Personal website](https://yossieliaz.netlify.app/) · [Upstream contributions](UPSTREAM.md)
