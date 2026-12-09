# NLE

NLE is a small open model for network engineering work. It writes Cisco IOS-XE configurations,
builds Cisco Modeling Labs (CML) topologies, reads show-command output and troubleshoots faults.

The point of the project is how its training data is made. Every configuration and
troubleshooting answer was tested in a live network lab before it was allowed into training:
build the lab, break it, apply the answer, and keep the answer only if the lab works again.

**Model files and full results:** https://huggingface.co/a290/NLE-1.0

| | Qwen3.5-9B | NLE 1.0 |
|---|---:|---:|
| Network lab benchmark (200 tasks) | 44.5 | 78.5 |
| Unseen fault types fixed in a live lab | 55% | 80% |
| Configurations that pass live lab checks | 46.7% | 100% |

## How the training data is made

1. **Scenarios.** A generator writes lab scenarios: a topology, the intended configuration, and
   the checks that prove it works (adjacencies up, routes present, pings succeed).
2. **Verify.** Each scenario is booted in CML on IOS-XE devices. Scenarios whose checks fail are
   dropped. The configurations of the ones that pass become configuration training data.
3. **Break.** Faults are injected into verified labs: wrong network statements, mismatched
   timers, missing VLANs and so on. A fault is kept only if the checks then fail.
4. **Fix.** A local teacher model proposes several fixes for each fault from the
   show-command evidence. Each fix is applied in the live lab, and only fixes that make the
   checks pass again are kept.
5. **Mix.** The verified data is combined with lab YAML, virl2 automation scripts, show-command
   reading drills and general replay data, so the model keeps its general skills.
6. **Gate.** A trained model is only released if it clears all three:
   - at least 75 on the network lab benchmark;
   - at least 70% on fault types that never appeared in training;
   - no core general benchmark more than 3 points below the base model.

## Running it

See the model page for files and settings. In short, with llama.cpp:

```bash
llama-server -m nle-1.0-Q4_K_M.gguf --jinja -c 16384 --temp 0 \
  --chat-template-kwargs '{"enable_thinking": false}'
```

## Versions

See [CHANGELOG.md](CHANGELOG.md), including the versions that did not make it and why.

## Licence

Apache-2.0. Cisco, IOS-XE, NX-OS, IOS-XR and Cisco Modeling Labs are trademarks of Cisco Systems,
Inc. This project is independent and is not affiliated with or endorsed by Cisco.
