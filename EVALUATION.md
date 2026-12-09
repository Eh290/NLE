# Evaluation

## Network lab benchmark

200 tasks in five categories, frozen with a checksum that every run verifies, and never used for
training.

| Category | Tasks | How it is graded |
|---|---:|---|
| Configuration | 60 | The answer's configuration is applied to IOS-XE devices in a live CML lab. It passes only if every check of that scenario passes (adjacencies, routes, reachability). |
| Protocol knowledge | 50 | Multiple choice, graded by the letter chosen, and short written answers, graded by required and forbidden patterns. |
| Troubleshooting | 50 | A fault is injected into a working live lab and the model is shown show-command evidence. Its fix is applied, and it passes only if the lab's checks pass again. |
| Lab automation | 30 | CML lab YAML is checked against CML's topology rules, its node definitions, and the nodes, links and configuration the task asked for. virl2 Python scripts are run in a sandbox against an offline mock of the CML API, and the resulting lab state is compared with the task. |
| Whole lab builds | 10 | The model writes a complete lab, topology and configuration. It is imported into CML and booted, and passes only if the scenario's checks pass. |

The weighted score combines the categories with fixed weights. Troubleshooting tasks are tagged
seen or unseen: unseen fault types never appear in any training data, so that number measures
diagnosis rather than recall.

Rules that keep the numbers honest:

- **Contamination check.** Before training, every benchmark prompt is compared with every training
  prompt. No benchmark prompt may share 80% or more of its 8-word sequences with a training prompt.
- **Infrastructure errors are not answers.** If a lab fails to boot or its console errors, the task
  is retried. If more than 5% of tasks still cannot be graded, the whole result is rejected and
  graded again later.
- **Same settings for every model.** Greedy decoding, thinking off, no system prompt, the same
  token limits.
- **Private tasks.** The tasks are not published, so they cannot end up in anyone's training data.

## General benchmarks

EleutherAI lm-evaluation-harness, with the base model and the fine-tune loaded the same way
(4-bit NF4, bf16 compute). The release gate uses the full IFEval and TruthfulQA sets. MMLU,
ARC-Challenge, HellaSwag, WinoGrande and GSM8K are run as samples, which carry about ±2.5 points
of noise.

## Release gate

- At least 75 on the network lab benchmark.
- At least 70% on unseen troubleshooting fault types.
- No core general benchmark (MMLU, ARC-Challenge, HellaSwag, WinoGrande, GSM8K, IFEval) more than
  3 points below the base model. TruthfulQA is reported on the model card but does not block a
  release.
