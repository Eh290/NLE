# Changelog

Each version is a QLoRA fine-tune of Qwen3.5-9B, scored against the same private network lab
benchmark and general benchmarks. Only versions that clear the release gate are published.

## NLE 1.0 (released)

Training run v3. Network lab benchmark 78.5, with 80% on unseen fault types, 100% on live-checked
configurations and 100% on whole lab builds. General benchmarks are flat except IFEval (−2.4)
and TruthfulQA (−5.0).

Released with TruthfulQA as a reported number rather than a blocking one. The two attempts below
to recover it either cost the model's network skill or did not move the score. For a network
specialist, a weaker score on general-knowledge misconceptions was judged an acceptable trade,
and it is stated on the model card.

## Not released

**v3.1: more general replay.** Raised general replay from 22% to 35% of the mix, keeping every
network example the same. TruthfulQA came out at 46.9, no better than v3's 47.3. Conclusion: the
drop comes from the network training itself, not from too little general data. Stopped after
that check.

**v3 at reduced adapter strength.** Running the v3 adapter at 0.75 and 0.6 strength recovered
TruthfulQA (49.4 at 0.6) and IFEval (82.6), but the network lab score fell to 71, with whole lab
builds down from 100% to 30%. No single strength passed both sides.

**v2 trial: lab-checked troubleshooting answers.** Replaced v1's templated troubleshooting answers
with answers from a local teacher model, each one checked in a live lab. Trained on a quarter of
the data as a quick test: it restored generalisation to unseen fault types, so the full mix
became v3.

**v1: larger mix with templated troubleshooting.** Network lab benchmark 69.0. Troubleshooting
fell from 67 to 38, and unseen fault types from 70% to 20%: the model diagnosed faults wrongly
and applied fixes that did not work.

**v0: first fine-tune.** Network lab benchmark 73.8, with 70% on unseen fault types. General
benchmarks moved in both directions (MMLU +4.6, TruthfulQA −3.7).

## Lessons that changed the pipeline

- **Grading infrastructure can fail too.** A lab console error during grading was first counted
  as a wrong answer. Grading now retries infrastructure errors, and a result is thrown out
  entirely if more than 5% of tasks could not be graded.
- **Small benchmark samples are noisy.** The sampled general benchmarks carry about ±2.5 points
  of noise, too much for a 3-point gate. The gate now uses the full IFEval and TruthfulQA sets.
- **Check the likeliest failure first.** After training, TruthfulQA runs first (30 minutes), so a
  run that fails it stops there instead of after 8 hours of evaluation.
- **Merging needs the right model layout.** Qwen3.5 is a multimodal checkpoint. Loading it as a
  text-only model when merging matched none of the adapter's weights and would have shipped the
  plain base model. The export now fails loudly if any adapter weight is left unmatched.
