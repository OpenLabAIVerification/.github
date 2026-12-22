# OLAV: Open Lab for AI Verification

**English** | [简体中文](https://github.com/OpenLabAIVerification/.github/blob/main/profile/README.zh-CN.md)

Open source work on checking what AI systems and AI compute actually did. People from several teams publish benchmarks, experiments, prototypes and attacks here, with the evidence behind each result and the results that did not work.

AI capability is measured in public, on shared benchmarks. Whether a third party can check how a model or a data centre was used mostly is not. We want verification to make visible progress too: checks that get cheaper, faster and harder to fool, measured where anyone can inspect the method.

**Join the conversation on [Discord](https://discord.gg/yk6SH6EU8n)**: questions, results, community calls and livestreams.

## Projects

### Benchmarks

| Repository | Question | Where it stands |
|---|---|---|
| [inference-proofs](https://github.com/OpenLabAIVerification/inference-proofs) | What does it cost to prove that a reply came from a committed model, and what does each proof establish? | Release v1.0 at [inferenceproofs.ai](https://www.inferenceproofs.ai): FlashProve on Llama 4 Maverick, SASH zk-inference-prover on Llama 3.1 8B and DeepProve on GPT-2, next to vLLM serving, on NVIDIA H200. No two systems share a model yet, so none is ranked. Every number is at tier `reported`. |
| [workload-detectors](https://github.com/OpenLabAIVerification/workload-detectors) | Given the work declared on known AI compute, how well can a detector tell that undeclared work also ran, and what is the cheapest way to hide it? | Scaffold |

### Experiments

| Repository | Question | Where it stands |
|---|---|---|
| [poc-memory-exhaustion](https://github.com/OpenLabAIVerification/poc-memory-exhaustion) | Can a verifier tell that an accelerator's memory is full of the workload it was told about? | Timed challenges on one H100, run at 1 GiB and 10 GiB. They separate implementations by latency; a bound on occupied memory is still open. |
| [PoE_experiments](https://github.com/OpenLabAIVerification/PoE_experiments) | The same question, with the served model's own weights as the challenged memory, rotated so that a compressed copy is costly to rebuild | Rotation cost, detectability and timed challenges measured on one H100 with Qwen3 8B and 32B. Open questions listed. |
| [poc-provable-friendly-llm-design](https://github.com/OpenLabAIVerification/poc-provable-friendly-llm-design) | Can an LLM's nonlinear functions become piecewise polynomials without losing quality, and is the result easier to prove? | Closed for now. No accuracy change detected on Gemma 4 12B or Qwen3.6-35B-A3B. On Qwen, lookup tables did as well and need about 2.9 times fewer lookups, by estimate. No proof generated yet. |
| [poc-proof-useful-work](https://github.com/OpenLabAIVerification/poc-proof-useful-work) | What do Pearl's proof of useful work prover and verifier cost on one H100? | Experiment proposed, with an open problem on the hardness of Pearl's quantized low-rank noise |
| [poc-economic-setback](https://github.com/OpenLabAIVerification/poc-economic-setback) | Do compute governance mechanisms cost an evader more than a legitimate user? | Scaffold |

### Prototypes and designs

| Repository | Question | Where it stands |
|---|---|---|
| [hallmark](https://github.com/OpenLabAIVerification/hallmark) | Can a safety decision be proved on the same activations the model used? | Working: zkProbe runs a classifier inside a FlashProve inference proof. Proofs so far are on synthetic examples. |
| [open-co-audit](https://github.com/OpenLabAIVerification/open-co-audit) | How could parties to an agreement pacing frontier AI classify the workloads in each other's compute facilities? | A design paper, also on [LessWrong](https://www.lesswrong.com/posts/yvLqD5BrxhwZ473gQ/open-co-audit), open for critique. No code yet. |

### Red teaming

| Repository | Question | Where it stands |
|---|---|---|
| [redteam-pouw](https://github.com/OpenLabAIVerification/redteam-pouw) | What do proof of useful work and exhaustion schemes guarantee, and what is the cheapest way to break them? | First review in progress: Pearl cuPOW |
| [redteam](https://github.com/OpenLabAIVerification/redteam) | Can agents find what breaks a verification design before anyone relies on it? | Scaffold |

### Shared

- [knowledge-base](https://github.com/OpenLabAIVerification/knowledge-base): what each experiment found, failures included, and the map of claims, research tracks and open problems. Start at the [index](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/index.md).
- [lab](https://github.com/OpenLabAIVerification/lab): the knowledge base and the repositories rendered as one map you can browse. First build, at [lab-xi-eight.vercel.app](https://lab-xi-eight.vercel.app/).
- [autoresearch](https://github.com/OpenLabAIVerification/autoresearch): agent loops that run experiments under a fixed budget and draft findings for people to review. Scaffold. Proposals for challenges are [open](https://github.com/OpenLabAIVerification/autoresearch/discussions/1).
- [skills](https://github.com/OpenLabAIVerification/skills): agent skills for verification work, and a curated list of outside ones.

## How we work

- A project states its claim, its adversary and what would count as success before any code. [Start a project](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/workflows/start-a-project.md).
- Every result becomes a finding in the knowledge base, with the commit and command behind it, including what failed. [Report a finding](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/workflows/report-a-finding.md).
- Findings are plain Markdown that people and coding agents both read and write. Most repositories carry an `AGENTS.md`.
- Methods are public. Inference Proofs keeps its rules in [STANDARD.md](https://github.com/OpenLabAIVerification/inference-proofs/blob/main/STANDARD.md), and a change to what is measured changes that file in the same pull request.
- The default licence is Apache-2.0 for code and CC BY 4.0 for specifications, data, results and notes.

## Governance

A light consortium, convened by Lucid Computing, which also sponsors benchmark compute. The organisation is not owned by any one team's product. Rules for how teams decide together will be written with the teams that join.

## Get involved

- Everyone: [join the Discord](https://discord.gg/yk6SH6EU8n), say hi in #introductions and ask anything in #ask-anything. No question is too basic.
- Research teams: bring an experiment. [Open an issue](https://github.com/OpenLabAIVerification/knowledge-base/issues) with the question, the approach and your GitHub handle, and we create the repository.
- Prover teams: get a row on Inference Proofs. The [adapter guide](https://github.com/OpenLabAIVerification/inference-proofs/blob/main/systems/README.md) covers it.
- Cryptographers and security researchers: attack a mechanism. Claim cards, negative controls and each project's adversary section are where review matters most. Breaks in other teams' systems go to them privately first.
- Engineers with a GPU: rerun a result. If it holds within the stated spread, the finding is marked reproduced, with your setup and handle ([how](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/workflows/report-a-finding.md)).
- Anyone with an empirical claim that verification relies on: [propose an autoresearch challenge](https://github.com/OpenLabAIVerification/autoresearch/discussions/1).
- Policy and AI safety readers: tell us what you would need to know before relying on one of these proofs. Start with the [Learn pages](https://www.inferenceproofs.ai/learn).
