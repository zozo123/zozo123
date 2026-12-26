# Upstream open-source contributions

I’ve contributed **150+ merged open-source PRs** to external projects. The examples below separate merged pull requests from imports and open proposals. [How I count PRs](#counting-convention)

## Merged pull requests

- **Apache Airflow** — [SandboxToolset](https://github.com/apache/airflow/pull/68847) lets agents run shell commands and work with files outside Airflow workers. I added [Boat](https://github.com/apache/airflow/pull/71725), [OpenSandbox](https://github.com/apache/airflow/pull/71676) and [OpenShell](https://github.com/apache/airflow/pull/73961) backends. I also worked on [reusing dependencies in CI](https://github.com/apache/airflow/pull/74466) and [Databricks Genie](https://github.com/apache/airflow/pull/76157).
- **Snowflake** — I added [sandboxed-shell to coco-skills](https://github.com/Snowflake-Labs/coco-skills/pull/130). It runs CoCo CLI shell commands in an OpenShell sandbox on a copy of the project. I also wrote the [Snowflake guide](https://www.snowflake.com/en/developers/guides/coco-sandboxed-shell-with-openshell/).
- **Crabbox** — I added a [Google Cloud Run provider](https://github.com/openclaw/crabbox/pull/1160), let providers [keep a lease active](https://github.com/openclaw/crabbox/pull/1707) and added [a limit on parallel jobs](https://github.com/openclaw/crabbox/pull/2935).
- **vLLM** — I fixed a [structured output crash](https://github.com/vllm-project/vllm/pull/73889). When the worker skipped draft verification, it expected fewer rows in the bitmask than the engine sent.
- **Magnitude** — I [limited concurrent inference requests](https://github.com/magnitudedev/magnitude/pull/526) so a busy server can reject excess requests.
- **Omnigent** — I fixed the [bubblewrap helper lifetime](https://github.com/omnigent-ai/omnigent/pull/10058) so the helper stays alive across requests. The CLI now [returns a nonzero exit status for expired Databricks logins](https://github.com/omnigent-ai/omnigent/pull/10845).
- **Nushell** — I fixed a [deadlock in parallel commands](https://github.com/nushell/nushell/pull/18999) and changed [which dependencies CI caches](https://github.com/nushell/nushell/pull/19452).
- **SQLFluff** — I fixed checks for [Databricks field names](https://github.com/sqlfluff/sqlfluff/pull/7735) and [Snowflake sequences](https://github.com/sqlfluff/sqlfluff/pull/7724).

## Other upstream changes

These changes are in the upstream projects but do not count as merged PRs.

- **Apache Spark** — A maintainer [committed my patch for SPARK-59886](https://github.com/apache/spark/commit/56da062b59f8ae58faa81554c76de49937d2d232). Spark uses a worker specification to start external user-defined functions without loading user classes into Spark’s Java process.
- **Bazel** — I made the [distribution archive reproducible](https://github.com/bazelbuild/bazel/pull/30365), [reused a buffer for remote builds](https://github.com/bazelbuild/bazel/pull/31993) and [checked every page of reviews before labeling a PR](https://github.com/bazelbuild/bazel/pull/30359). Bazel uses Copybara to import changes and closes the original PRs without marking them merged.

## Open pull requests

Open as of December 26, 2026. These proposals are not in the merged count.

- **OpenShell** — Add example profiles for [Snowflake](https://github.com/ai-openshell/openshell/pull/6832) and [Salesforce](https://github.com/ai-openshell/openshell/pull/6895), and [handle compressed request bodies](https://github.com/ai-openshell/openshell/pull/6831).
- **Salesforce sf-skills** — [Run the Salesforce CLI in OpenShell](https://github.com/forcedotcom/sf-skills/pull/458) while the gateway holds the access token.
- **Apache Spark** — [Package the worker dispatcher](https://github.com/apache/spark/pull/59230) for external user-defined functions.
- **vLLM** — Changes to [block hashing](https://github.com/vllm-project/vllm/pull/73863), [shared cache lookups](https://github.com/vllm-project/vllm/pull/73878), [multimodal prompts](https://github.com/vllm-project/vllm/pull/73883), [structured output](https://github.com/vllm-project/vllm/pull/73886), [request statistics](https://github.com/vllm-project/vllm/pull/73943) and [cache eviction](https://github.com/vllm-project/vllm/pull/73944).
- **Magnitude** — [Skip repeated cache scans](https://github.com/magnitudedev/magnitude/pull/528) when the scheduler has not added an entry.

## Pull requests by repository

<details>
<summary>Selected merged PRs and Bazel imports</summary>

### openclaw/crabbox

- [#2992: docs: fix stale README facts and smooth the local quick start](https://github.com/openclaw/crabbox/pull/2992)
- [#2935: feat(shard): cap parallel shards with --concurrency](https://github.com/openclaw/crabbox/pull/2935)
- [#2303: provider(ascii-box): support the Boat rebrand end to end](https://github.com/openclaw/crabbox/pull/2303)
- [#2292: fix(external): reclaim abandoned Windows slug reservation locks](https://github.com/openclaw/crabbox/pull/2292)
- [#1707: feat: let delegated providers keep a lease alive](https://github.com/openclaw/crabbox/pull/1707)
- [#2275: docs: redesign README with task-first structure and SVG banner](https://github.com/openclaw/crabbox/pull/2275)
- [#2274: docs: document coordinator runtimes in agent guidance](https://github.com/openclaw/crabbox/pull/2274)
- [#1911: feat: publish Crabbox sandbox quickstart for skills.sh](https://github.com/openclaw/crabbox/pull/1911)
- [#1189: docs: clarify use cases, costs, and runtime boundaries](https://github.com/openclaw/crabbox/pull/1189)
- [#1174: docs: add pi coding agent to the Agent Skills compatibility catalog](https://github.com/openclaw/crabbox/pull/1174)
- [#1162: fix(cp): prefer secluded rsync args for resolved SSH copies](https://github.com/openclaw/crabbox/pull/1162)
- [#1160: feat: add Google Cloud Run sandbox provider](https://github.com/openclaw/crabbox/pull/1160)
- [#1158: fix(auth): bind OAuth and sessions to immutable identity](https://github.com/openclaw/crabbox/pull/1158)
- [#1155: feat: publish integrations and Crabbox Agent Skill discovery](https://github.com/openclaw/crabbox/pull/1155)
- [#1142: feat(zed): add Crabbox provider-layer extension](https://github.com/openclaw/crabbox/pull/1142)
- [#1136: feat(cli): improve editor handoffs for agents and humans](https://github.com/openclaw/crabbox/pull/1136)
- [#1141: fix(docs): make all sidebar counts reflect content pages](https://github.com/openclaw/crabbox/pull/1141)
- [#1083: feat: add Herdr plugin](https://github.com/openclaw/crabbox/pull/1083)
- [#1062: docs: add Features capability explorer](https://github.com/openclaw/crabbox/pull/1062)
- [#1051: docs: make providers first-class in the docs experience](https://github.com/openclaw/crabbox/pull/1051)
- [#458: feat: add Orgo provider](https://github.com/openclaw/crabbox/pull/458)
- [#986: feat(provider): add Unikraft Cloud service provider](https://github.com/openclaw/crabbox/pull/986)
- [#1021: docs: add hermetic agent evidence pattern](https://github.com/openclaw/crabbox/pull/1021)
- [#1019: feat: add sync-plan json output](https://github.com/openclaw/crabbox/pull/1019)
- [#1018: fix: keep crabbox runtime state out of sync](https://github.com/openclaw/crabbox/pull/1018)
- [#1004: feat(provider): add CubeSandbox provider](https://github.com/openclaw/crabbox/pull/1004)
- [#980: fix: declare archive-sync feature for daytona provider](https://github.com/openclaw/crabbox/pull/980)
- [#981: ci: add hermetic end-to-end connector smoke workflow](https://github.com/openclaw/crabbox/pull/981)
- [#978: docs: fix coordinator API methods, backend-kind labels, and cli command map](https://github.com/openclaw/crabbox/pull/978)
- [#345: docs: add Slurm academic sandbox plan and adapter](https://github.com/openclaw/crabbox/pull/345)
- [#346: docs: add Station profiles security roadmap](https://github.com/openclaw/crabbox/pull/346)
- [#326: feat: add marketplace credits gateway skeleton](https://github.com/openclaw/crabbox/pull/326)
- [#531: \[codex\] add FastAPI Cloud service-control provider](https://github.com/openclaw/crabbox/pull/531)
- [#352: feat(cloudflare): advertise FeatureRunSession + return run-session handle](https://github.com/openclaw/crabbox/pull/352)
- [#238: feat: add Windows Sandbox provider](https://github.com/openclaw/crabbox/pull/238)
- [#220: feat: add smolvm provider (Smol Machines / smolfleet)](https://github.com/openclaw/crabbox/pull/220)
- [#148: feat: add freestyle.sh delegated-run provider](https://github.com/openclaw/crabbox/pull/148)
- [#236: feat(provider): add OpenComputer sandbox provider (REST API)](https://github.com/openclaw/crabbox/pull/236)
- [#226: Require evidence artifacts for run proofs](https://github.com/openclaw/crabbox/pull/226)
- [#203: fix: restrict lease metadata writes](https://github.com/openclaw/crabbox/pull/203)
- [#195: \[codex\] docs: use reliable release badge](https://github.com/openclaw/crabbox/pull/195)
- [#192: feat: add apple-container local development provider](https://github.com/openclaw/crabbox/pull/192)
- [#191: docs: scope README Release badge to push events](https://github.com/openclaw/crabbox/pull/191)
- [#157: feat: add ASCII Box provider](https://github.com/openclaw/crabbox/pull/157)
- [#129: feat: introduce pond (peer discovery + bridge + ssh-mesh)](https://github.com/openclaw/crabbox/pull/129)
- [#177: Add Azure Dynamic Sessions provider](https://github.com/openclaw/crabbox/pull/177)
- [#173: feat(init): detect repo checks during onboarding](https://github.com/openclaw/crabbox/pull/173)
- [#132: feat(wandb): native gRPC sandbox provider](https://github.com/openclaw/crabbox/pull/132)
- [#133: feat: add runpod provider](https://github.com/openclaw/crabbox/pull/133)
- [#119: feat: add railway sandbox provider](https://github.com/openclaw/crabbox/pull/119)
- [#72: Add Actions-first failure capsules](https://github.com/openclaw/crabbox/pull/72)
- [#85: feat: add Modal delegated-run provider](https://github.com/openclaw/crabbox/pull/85)
- [#74: feat: add Tensorlake delegated-run provider](https://github.com/openclaw/crabbox/pull/74)
- [#41: Add E2B provider](https://github.com/openclaw/crabbox/pull/41)
- [#32: fix: reject daytona resource override flags](https://github.com/openclaw/crabbox/pull/32)

### apache/airflow

- [#76157: Add a resumable deferrable Databricks Genie operator](https://github.com/apache/airflow/pull/76157)
- [#76156: Databricks: add Delta table version producer for externally written tables](https://github.com/apache/airflow/pull/76156)
- [#74173: Reuse snapshots for CI images within a run](https://github.com/apache/airflow/pull/74173)
- [#74311: Run dependency explanations separately from main AMD canaries](https://github.com/apache/airflow/pull/74311)
- [#74466: Reuse locked CI dependencies across workspace source changes](https://github.com/apache/airflow/pull/74466)
- [#73961: Add OpenShell backend for sandbox tools](https://github.com/apache/airflow/pull/73961)
- [#71725: Add Boat backend for sandbox tools](https://github.com/apache/airflow/pull/71725)
- [#74504: Require dns+nft egress mode for OpenSandbox network policies](https://github.com/apache/airflow/pull/74504)
- [#74191: Notify downstream Dags when COPY INTO writes a Unity (Databricks) table](https://github.com/apache/airflow/pull/74191)
- [#74172: Fail provider DB test jobs when their tests fail](https://github.com/apache/airflow/pull/74172)
- [#74055: Run only the tests that import a changed test helper](https://github.com/apache/airflow/pull/74055)
- [#74076: Shrink the CI image by skipping unused Rust docs and the Go archive](https://github.com/apache/airflow/pull/74076)
- [#74052: Stop wiping the uv cache before every CI image build](https://github.com/apache/airflow/pull/74052)
- [#73997: Restore CI images from zstd-compressed stashes](https://github.com/apache/airflow/pull/73997)
- [#71676: Add OpenSandbox backend for sandbox tools](https://github.com/apache/airflow/pull/71676)
- [#73184: Optimize CI disk cleanup](https://github.com/apache/airflow/pull/73184)
- [#73182: Republish repaired prek caches and keep unrelated host caches](https://github.com/apache/airflow/pull/73182)
- [#73183: Optimize UI and Playwright dependency caching](https://github.com/apache/airflow/pull/73183)
- [#73185: Run migration tests once per backend instead of in every core test shard](https://github.com/apache/airflow/pull/73185)
- [#68847: Add SandboxToolset for sandboxed agent shell and file access](https://github.com/apache/airflow/pull/68847)
- [#70096: Validate common AI tool-call arguments to enable pydantic-ai retries](https://github.com/apache/airflow/pull/70096)

### vllm-project/vllm

- [#73889: Match the bitmask stride to the worker for structured output](https://github.com/vllm-project/vllm/pull/73889)

### magnitudedev/magnitude

- [#526: Limit concurrent inference requests and reject excess load](https://github.com/magnitudedev/magnitude/pull/526)

### sqlfluff/sqlfluff

- [#7731: feat: Add option for non-zero exit on large_file_skip](https://github.com/sqlfluff/sqlfluff/pull/7731)
- [#7735: fix(databricks): RF03 should not flag STRUCT function aliases](https://github.com/sqlfluff/sqlfluff/pull/7735)
- [#7729: fix(LT09): Consistent single/multi target newline behavior](https://github.com/sqlfluff/sqlfluff/pull/7729)
- [#7726: refactor(oracle): Move keywords to separate file](https://github.com/sqlfluff/sqlfluff/pull/7726)
- [#7732: fix(databricks): Allow _metadata column references](https://github.com/sqlfluff/sqlfluff/pull/7732)
- [#7738: fix(LT02): Don't force FROM/VALUES separation when values are inline](https://github.com/sqlfluff/sqlfluff/pull/7738)
- [#7728: fix(sparksql): Add regression tests for struct field access alignment (#6913)](https://github.com/sqlfluff/sqlfluff/pull/7728)
- [#7727: fix: Apply warning-level fixes even when no errors present](https://github.com/sqlfluff/sqlfluff/pull/7727)
- [#7725: fix(greenplum): Add support for CREATE/DROP EXTERNAL TABLE](https://github.com/sqlfluff/sqlfluff/pull/7725)
- [#7724: fix(snowflake): Exclude NEXTVAL/CURRVAL sequences from references.from checks](https://github.com/sqlfluff/sqlfluff/pull/7724)
- [#7717: feat(starrocks): Add support for ARRAY, MAP, and STRUCT types](https://github.com/sqlfluff/sqlfluff/pull/7717)
- [#7718: fix(snowflake): Support multiple statements in EXCEPTION WHEN handlers](https://github.com/sqlfluff/sqlfluff/pull/7718)
- [#7694: \[codex\] Fix DuckDB double-quoted struct keys](https://github.com/sqlfluff/sqlfluff/pull/7694)

### balena-os/balena-engine

- [#61: balena additional naming fixes ](https://github.com/balena-os/balena-engine/pull/61)
- [#53: Updated github hooks for balena](https://github.com/balena-os/balena-engine/pull/53)
- [#50: updated the mock of xfer to pass unit test](https://github.com/balena-os/balena-engine/pull/50)
- [#49: Adjusting makefile for balena](https://github.com/balena-os/balena-engine/pull/49)
- [#36: Fixing integration tests](https://github.com/balena-os/balena-engine/pull/36)
- [#22: Fixed runc version](https://github.com/balena-os/balena-engine/pull/22)
- [#21: integration: Skip plugin tests](https://github.com/balena-os/balena-engine/pull/21)
- [#18: Stabilized and adjusted tests for rce-docker 17.06](https://github.com/balena-os/balena-engine/pull/18)
- [#6: Changed rce target name](https://github.com/balena-os/balena-engine/pull/6)
- [#5: renamed rce target to rce-docker](https://github.com/balena-os/balena-engine/pull/5)
- [#3: Boxed docker 17.03 and reduced bin size](https://github.com/balena-os/balena-engine/pull/3)

### bazelbuild/bazel (Copybara imports)

- [#31993: Reuse a scratch buffer for Merkle tree directory digests under BlobPolicy.DISCARD](https://github.com/bazelbuild/bazel/pull/31993) (landed as [`a7c4e98`](https://github.com/bazelbuild/bazel/commit/a7c4e98c00c26cdb7461662a961fc161c87b0fce))
- [#30359: Paginate PR reviews fetch in Community Review Labeler](https://github.com/bazelbuild/bazel/pull/30359) (landed as [`d97111e`](https://github.com/bazelbuild/bazel/commit/d97111e4712b104c726fb66f7963434cb0457fcc))
- [#30363: Parse certificate notAfter locale-independently in SSL monitor](https://github.com/bazelbuild/bazel/pull/30363) (landed as [`8fd0d51`](https://github.com/bazelbuild/bazel/commit/8fd0d516040a20c8b1e0dcca9e6236a25cdb3b79))
- [#30364: Ignore COMMENTED reviews when labeling community-reviewed PRs](https://github.com/bazelbuild/bazel/pull/30364) (landed as [`0377200`](https://github.com/bazelbuild/bazel/commit/0377200ebaefdd4e2d91e5eb25f383c1a5f867d8))
- [#30358: Skip SSL tracking-issue step on pull_request runs](https://github.com/bazelbuild/bazel/pull/30358) (landed as [`1db045a`](https://github.com/bazelbuild/bazel/commit/1db045a41ac2248126f3e2883545242909fb595c))
- [#30360: Fix BAZEL_DOC_TRIGGER_TOKEN scope comment to name bazel-docs](https://github.com/bazelbuild/bazel/pull/30360) (landed as [`2b30505`](https://github.com/bazelbuild/bazel/commit/2b30505ca61c5ed425311a3411753f157c49dc13))
- [#30365: Make bazel-distfile.tar reproducible and fail loudly on unknown inputs](https://github.com/bazelbuild/bazel/pull/30365) (landed as [`f4f4888`](https://github.com/bazelbuild/bazel/commit/f4f488825e40319f242ff84a50704c59966a4d34))

### nushell/nushell

- [#19453: CI: run Fmt and Clippy in a parallel lint job](https://github.com/nushell/nushell/pull/19453)
- [#19452: CI: cache dependency crates only, not workspace members](https://github.com/nushell/nushell/pull/19452)
- [#19451: tests: shorten background job sleeps that stall macOS CI](https://github.com/nushell/nushell/pull/19451)
- [#19450: tests: shorten idle waits that stall the CI Test step](https://github.com/nushell/nushell/pull/19450)
- [#19445: CI: remove redundant checks before Clippy](https://github.com/nushell/nushell/pull/19445)
- [#18999: Fix par-each deadlock when chaining same-size thread pools](https://github.com/nushell/nushell/pull/18999)
- [#18810: Test Incredibuild self-hosted runner in CI](https://github.com/nushell/nushell/pull/18810)

### aidenlab/straw

- [#41: Updated pypi version](https://github.com/aidenlab/straw/pull/41)
- [#40: Updated pypi version](https://github.com/aidenlab/straw/pull/40)
- [#29: hic-straw: published the PyPi lib](https://github.com/aidenlab/straw/pull/29)
- [#28: Straw: Allowed loading the python module to MATLAB](https://github.com/aidenlab/straw/pull/28)
- [#27: Block map adapting for Python3](https://github.com/aidenlab/straw/pull/27)

### omnigent-ai/omnigent

- [#14751: Update the wcmatch dependency to 11.2](https://github.com/omnigent-ai/omnigent/pull/14751)
- [#10845: fix(claude-sdk): exit non-zero when the apiKeyHelper mints no token](https://github.com/omnigent-ai/omnigent/pull/10845)
- [#10843: test(e2e): make the exported-base-url Databricks e2e hermetic (into #10069)](https://github.com/omnigent-ai/omnigent/pull/10843) (merged into the branch for [#10069](https://github.com/omnigent-ai/omnigent/pull/10069), not `main`)
- [#10058: fix(os-env): spawn the bwrap helper from a thread that outlives requests](https://github.com/omnigent-ai/omnigent/pull/10058)

### openclaw/openclaw

- [#63840: fix(slack): preserve thread context for Agents & Assistants DM root messages](https://github.com/openclaw/openclaw/pull/63840)
- [#74254: fix(docker): require single primary key before Docker apt GPG pin](https://github.com/openclaw/openclaw/pull/74254)
- [#61777: fix(ssrf): disable HTTP/2 for pinned dispatchers (undici 8.0)](https://github.com/openclaw/openclaw/pull/61777)
- [#61776: fix(ollama): resolve per-provider baseUrl in createStreamFn](https://github.com/openclaw/openclaw/pull/61776)

### balena-io-modules/network-manager

- [#37: Added support to retrieve wifi ssid from environment ](https://github.com/balena-io-modules/network-manager/pull/37)
- [#22: Added a netwrok manager status function](https://github.com/balena-io-modules/network-manager/pull/22)

### balena-os/balena-libnetwork

- [#3: proxy: renamed docker-proxy to balena-proxy](https://github.com/balena-os/balena-libnetwork/pull/3)
- [#2: Enabled remote to support network create -d](https://github.com/balena-os/balena-libnetwork/pull/2)

### elie222/rakazo

- [#3623: Share dependency and cache setup across PR jobs](https://github.com/elie222/rakazo/pull/3623)
- [#3573: ci: start Web E2E with the first jobs and merge its reports without installing](https://github.com/elie222/rakazo/pull/3573)

### zed-industries/zed

- [#66360: remote: Accept shell-quoted ssh executable in SSH command lines](https://github.com/zed-industries/zed/pull/66360)
- [#60968: Improve sccache cache reuse](https://github.com/zed-industries/zed/pull/60968)

### axios/axios

- [#10806: fix(fetch): preserve abort reasons in fetch adapter](https://github.com/axios/axios/pull/10806)

### balena-os/balena-raspberrypi

- [#130: rpi: set always overcommit policy on](https://github.com/balena-os/balena-raspberrypi/pull/130)

### balena-os/balena-supervisor

- [#319: Makefile: removed the deprecated force flag](https://github.com/balena-os/balena-supervisor/pull/319)

### Chat2AnyLLM/awesome-repo-configs

- [#310: Add zozo123/ariflow-swfactory skill repo](https://github.com/Chat2AnyLLM/awesome-repo-configs/pull/310)

### davidliwei/awesome-CRISPR

- [#19: Added CRISPR-SURF to list](https://github.com/davidliwei/awesome-CRISPR/pull/19)

### fivetran/great_expectations

- [#11920: \[DOCS\] Fix typos in the Run a Validation Definition guide](https://github.com/fivetran/great_expectations/pull/11920)

### fredrikloch/hugo-uno

- [#28: Update README.md](https://github.com/fredrikloch/hugo-uno/pull/28)

### fungiboletus/bktree-javascript

- [#1: LICENSE](https://github.com/fungiboletus/bktree-javascript/pull/1)

### hussius/tabnet_fork

- [#4: Update README.md](https://github.com/hussius/tabnet_fork/pull/4)

### jghoman/awesome-apache-airflow

- [#135: Add SWFactory to Libraries, Hooks, Utilities](https://github.com/jghoman/awesome-apache-airflow/pull/135)

### kmayerb/tcrdist3

- [#58: Added a missing argument when calling _synthesize_vj_matched_background](https://github.com/kmayerb/tcrdist3/pull/58)

### lammps/lammps

- [#838: Tools/Matlab: Allow to read LAMMPS output fields](https://github.com/lammps/lammps/pull/838)

### networkx/networkx

- [#5104: vertex-cover: Added support for self-loop edges and improved performance](https://github.com/networkx/networkx/pull/5104)

### nrgene/simppl

- [#7: Update setup.py](https://github.com/nrgene/simppl/pull/7)

### open-goat/pequalnp-proofs

- [#64797: L-meta-60325](https://github.com/open-goat/pequalnp-proofs/pull/64797) (a Lean proof file; accepted by the repository's automated checker and merged by its intake bot, with no human review)

### pydantic/monty

- [#147: handle i64::MIN division overflow in //, %, and divmod()](https://github.com/pydantic/monty/pull/147)

### segmentio/aws-okta

- [#304: Added Ubuntu 2020 (Focal) to Makefile.release](https://github.com/segmentio/aws-okta/pull/304)

### sheindyfr/CoronAlerts

- [#1: Update README.md](https://github.com/sheindyfr/CoronAlerts/pull/1)

### Snowflake-Labs/coco-skills

- [#139: Link the Snowflake guide from the sandboxed-shell README](https://github.com/Snowflake-Labs/coco-skills/pull/139)
- [#130: feat(sandboxed-shell): run CoCo shell commands in an OpenShell sandbox](https://github.com/Snowflake-Labs/coco-skills/pull/130)

### Snowflake-Labs/sfquickstarts

- [#3737: Add guide: Run CoCo CLI shell commands in an OpenShell sandbox](https://github.com/Snowflake-Labs/sfquickstarts/pull/3737)

### sokrypton/ColabFold

- [#153: Update README.md](https://github.com/sokrypton/ColabFold/pull/153)

### SuperInstance/quilt

- [#6: ci: run workflows on Incredibuild runners](https://github.com/SuperInstance/quilt/pull/6)

### twistlock/authz

- [#10: AuthZ: Added .gitignore and make gofmt satisfied](https://github.com/twistlock/authz/pull/10)

### vitessio/vitess

- [#1627: Added go report card](https://github.com/vitessio/vitess/pull/1627)

</details>

## Counting convention

I count public pull requests I authored that GitHub marks as merged. I exclude my own repositories, employer and course repositories, open PRs, and changes imported through other routes. The list above is a selection.

I merged some of my early balena and straw PRs myself. A merge does not always mean human review or inclusion on the default branch. For example, a bot merged [this Lean proof](https://github.com/open-goat/pequalnp-proofs/pull/64797) after automated checks, and [Omnigent #10843](https://github.com/omnigent-ai/omnigent/pull/10843) went into another PR’s branch.

[Public projects](PROJECTS.md) · [Profile](README.md)
