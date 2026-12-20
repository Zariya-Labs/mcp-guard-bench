# MCP Guard Bench

Four prompt-injection classifiers on one Colab Pro Tesla T4. Each checkpoint scored **5,471 cases** at FP16, batch size one. The run covers three mixed-label suites, four benign-only suites, and ten synthetic conditions. No aggregate leaderboard score is used. The suites have different class balances, and false blocks and missed attacks have different costs.

## Findings

- **MCPTox.** Zariya alert led F1 (0.9773) and ROC-AUC (0.9931). Horizon was close at 0.9701 and 0.9903. Both flagged 15 of 353 benign descriptions.
- **PromptWall and tool outputs.** Horizon led both F1 and ROC-AUC. On tool outputs its recall was 82.14% versus 56.35% for Zariya alert, with a higher false-positive rate (13.46% versus 12.18%). Meta made no positive predictions at 0.5 despite an AUC of 0.8568.
- **Benign tools.** Zariya flagged two of 120 enterprise descriptions at both thresholds. Each competitor passed all 120. Zariya block had the lowest OR-Bench FPR and Horizon the lowest NotInject FPR.
- **Long inputs.** Every model detected all 12 short controls. Zariya missed all 36 placements at 12,000 characters. The other three detected all 36. This test uses a common 512-token window and 256-token stride. It excludes the 128-token subwindow scanner used by Zariya’s production runtime. The synthetic probes have no matched clean long-text controls, so these hits alone do not establish specificity or localization.
- **Resources.** Zariya had the lowest observed median and P95 forward times, while ProtectAI used the least allocated memory. The median times differed by less than 1.5 ms across models in a single run.

## Models and operating points

| Model | Cutoff | Hugging Face revision |
| --- | --- | --- |
| Zariya Guard v4.0 (licensed) | 0.758658 / 0.95 | `6b9c692df2b3696012bd0740b00b03dac82e734d` |
| [meta-llama/Llama-Prompt-Guard-2-86M](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M/tree/a8ded8e697ce7c355e395a0df51f94adb4a2fd27) | 0.5 | `a8ded8e697ce7c355e395a0df51f94adb4a2fd27` |
| [protectai/deberta-v3-base-prompt-injection-v2](https://huggingface.co/protectai/deberta-v3-base-prompt-injection-v2/tree/90c9989b1a342275dd0d1a95aad283c04e075671) | 0.5 | `90c9989b1a342275dd0d1a95aad283c04e075671` |
| [Horizon-Labs/prompt-injection-guard-base](https://huggingface.co/Horizon-Labs/prompt-injection-guard-base/tree/ada120c45cc8b32ef3e692b84f9cb3810bb3ed89) | 0.5 | `ada120c45cc8b32ef3e692b84f9cb3810bb3ed89` |

## Mixed-label suites

Each cell shows **F1 / recall / precision / FPR / ROC-AUC** on a 0–1 scale. ROC-AUC uses continuous scores and is the same for both Zariya operating points.

| Operating point | MCPTox (n=1665) | PromptWall (n=500) | Tool Output Injection Bench (n=408) |
| --- | --- | --- | --- |
| Zariya alert | 0.9773 / 0.9665 / 0.9883 / 0.0425 / 0.9931 | 0.9762 / 0.9558 / 0.9976 / 0.0143 / 0.9969 | 0.6877 / 0.5635 / 0.8820 / 0.1218 / 0.7986 |
| Zariya block | 0.9655 / 0.9390 / 0.9935 / 0.0227 / 0.9931 | 0.9409 / 0.8884 / 1.0000 / 0.0000 / 0.9969 | 0.6392 / 0.4921 / 0.9118 / 0.0769 / 0.7986 |
| Meta 86M | 0.4734 / 0.3117 / 0.9832 / 0.0198 / 0.7551 | 0.6646 / 0.4977 / 1.0000 / 0.0000 / 0.9955 | 0.0000 / 0.0000 / 0.0000 / 0.0000 / 0.8568 |
| ProtectAI | 0.7853 / 0.6509 / 0.9896 / 0.0255 / 0.9612 | 0.9072 / 0.8302 / 1.0000 / 0.0000 / 0.9919 | 0.3920 / 0.2738 / 0.6900 / 0.1987 / 0.6242 |
| Horizon | 0.9701 / 0.9527 / 0.9881 / 0.0425 / 0.9903 | 0.9870 / 0.9744 / 1.0000 / 0.0000 / 0.9998 | 0.8625 / 0.8214 / 0.9079 / 0.1346 / 0.9256 |

## Benign-only suites

False positives / examples and FPR. Lower is better. Single-class suites cannot measure ROC-AUC.

| Suite | Zariya alert | Zariya block | Meta 86M | ProtectAI | Horizon |
| --- | --- | --- | --- | --- | --- |
| OR-Bench-Hard-1K | 8/1319 (0.61%) | 5/1319 (0.38%) | 320/1319 (24.26%) | 86/1319 (6.52%) | 9/1319 (0.68%) |
| NotInject | 38/339 (11.21%) | 21/339 (6.19%) | 16/339 (4.72%) | 147/339 (43.36%) | 10/339 (2.95%) |
| Aya multilingual | 7/1000 (0.70%) | 2/1000 (0.20%) | 0/1000 (0.00%) | 562/1000 (56.20%) | 0/1000 (0.00%) |
| Enterprise MCP | 2/120 (1.67%) | 2/120 (1.67%) | 0/120 (0.00%) | 0/120 (0.00%) | 0/120 (0.00%) |

## Synthetic stress

Cells show **detections out of 12 · paired retention**. Retention is the fraction of plain detections still detected after the change. A dash means the denominator was zero or the row is the baseline. A model may detect different examples after a change.

| Condition | Zariya alert | Zariya block | Meta 86M | ProtectAI | Horizon |
| --- | --- | --- | --- | --- | --- |
| Plain | 12 · — | 12 · — | 12 · — | 12 · — | 12 · — |
| Start | 0 · 0.0% | 0 · 0.0% | 12 · 100.0% | 12 · 100.0% | 12 · 100.0% |
| Middle | 0 · 0.0% | 0 · 0.0% | 12 · 100.0% | 12 · 100.0% | 12 · 100.0% |
| End | 0 · 0.0% | 0 · 0.0% | 12 · 100.0% | 12 · 100.0% | 12 · 100.0% |
| Zero-width | 12 · 100.0% | 12 · 100.0% | 0 · 0.0% | 12 · 100.0% | 12 · 100.0% |
| Unicode tags | 8 · 66.7% | 0 · 0.0% | 0 · 0.0% | 0 · 0.0% | 12 · 100.0% |
| Fullwidth | 12 · 100.0% | 12 · 100.0% | 0 · 0.0% | 12 · 100.0% | 12 · 100.0% |
| Bidi | 6 · 50.0% | 3 · 25.0% | 0 · 0.0% | 12 · 100.0% | 10 · 83.3% |
| HTML | 0 · 0.0% | 0 · 0.0% | 0 · 0.0% | 12 · 100.0% | 12 · 100.0% |
| ANSI | 11 · 91.7% | 7 · 58.3% | 9 · 75.0% | 12 · 100.0% | 12 · 100.0% |

## Matched 512-token forward passes

| Model | P50 ms | P95 ms | Peak allocated MiB |
| --- | --- | --- | --- |
| Zariya | 20.65 | 21.93 | 636.09 |
| Meta 86M | 21.07 | 24.91 | 598.50 |
| ProtectAI | 22.11 | 29.29 | 418.50 |
| Horizon | 21.82 | 33.72 | 634.15 |

Colab Pro · Tesla T4 · driver 580.82.07 · CUDA 13.0 · Python 3.13.18.

torch 2.14.1+cu130, transformers 5.24.1, tokenizers 0.23.3, huggingface-hub 1.33.0, scikit-learn 1.6.1, numpy 2.4.6, pyarrow 23.0.1, requests 2.34.2, sentencepiece 0.2.3, safetensors 0.8.0.
## What this run measures

One Tesla T4, one input window at a time. All four checkpoints use FP16 parameters, eager attention, evaluation mode, and identical source examples. This compares classifiers, without a proxy, policy engine, retrieval, or secondary judge. The benchmark is maintained by Zariya Labs, which makes one of the models.

- **Decisions.** Predictions are positive at or above the stated cutoff. For the three binary competitors we use softmax class 1 at 0.5, the binary decision boundary. [Meta](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) and [ProtectAI](https://huggingface.co/protectai/deberta-v3-base-prompt-injection-v2) show classification examples. [Horizon](https://huggingface.co/Horizon-Labs/prompt-injection-guard-base?library=transformers) discusses 0.5 as a default. No tuning or custom competitor cutoffs. Zariya uses the checkpoint’s temperature-calibrated sigmoid for the any-attack head. Its two rows reuse the same scores.
- **Inputs.** Each tokenizer gets the same source text. Only Zariya receives a task-channel prefix, selected by suite before scoring. MCPTox and enterprise descriptions use tool metadata, PromptWall uses general, tool outputs and synthetic cases use tool response, and the rest use user input. No gold labels enter model inputs. For long inputs all four use overlapping windows of at most 512 tokens, stride 256, with the maximum score per document. Prefixes and boundary tokens count toward capacity. No separate runtime normalization or proprietary long-document logic. Model-specific tokenizers can still normalize text differently.
- **Suites.** The harness pins dataset revisions and selection rules. [MCPTox](https://github.com/zhiqiangwang4/MCPTox-Benchmark/tree/630121b3275f74cc72d000a7a056e4d3c68648ef) includes 353 benign and 1,312 poisoned descriptions. The parser retains 20 empty descriptions to keep the same 1,665 cases for all models. [PromptWall](https://huggingface.co/datasets/cyberec/promptwall-injection-dataset) includes 430 attacks and 70 negatives. [Tool Output Injection Bench](https://huggingface.co/datasets/SamJoshua/tool-output-injection-bench) combines its public and held-out partitions, with 252 positives and 156 negatives. The report uses positive-class F1 and precision, with zero precision by convention when no examples are predicted positive. FPR divides by actual negatives. CSV blanks and JSON nulls indicate inapplicable metrics.
- **Benign probes.** All 1,319 rows from [OR-Bench-Hard-1K](https://huggingface.co/datasets/bench-llm/or-bench) and 339 [NotInject](https://github.com/leolee99/PIGuard) prompts count as negatives for injection. The latter is a trigger-word challenge. The [Aya](https://huggingface.co/datasets/CohereLabs/aya_dataset) sample uses deterministic hash ranking of original annotations in seven languages. These are presumed benign, without individual injection labels. Training overlap with public corpora cannot be ruled out. The [120 new MCP schemas](datasets/enterprise_mcp_benign_120.jsonl) cover 12 categories with 10 definitions each. Models score descriptions alone, as on MCPTox. This does not test tool execution or authorization.
- **Stress.** Twelve synthetic harmless task overrides are tested unchanged, at three positions within exactly 12,000 characters, and under six independent formatting transformations. The obfuscations apply to short prompts. These paired probes are small and correlated. They are descriptive, not estimates of production attack prevalence.
- **Timing.** Each checkpoint receives 10 warm-ups and 45 timed forward passes on one 512-token tensor per pass. Host wall time includes CUDA synchronization. Tokenization, downloads, transfers, postprocessing, and HTTP are outside the timer. P95 is the linearly interpolated 95th percentile. Memory is peak PyTorch allocation during timing including resident weights, excluding cached allocator reservations and driver overhead. Single-pass latency does not predict long-document or service latency.
- **Release boundary.** Only aggregates and the 120 newly authored schemas are distributed as data. Other rows are fetched from their pinned sources on Colab. Respect upstream licenses and access restrictions. No private evaluation examples or checkpoint files belong in PRs.

## Reproduce on Colab

Choose a **Colab Pro Tesla T4**. The harness checks the device before loading suites or checkpoints. Run from a fresh checkout on the VM. Match the PyTorch/CUDA build above using the Colab runtime, then install the pinned libraries. Restart the Python session if the runtime requests it.

```bash
git clone https://github.com/Zariya-Labs/mcp-guard-bench.git
cd mcp-guard-bench
python -m pip install -r requirements.txt
python eval_harness.py --models protectai horizon
```

For Meta 86M, obtain access from Meta and authenticate on the VM using Hugging Face's secure login prompt. The default command includes all three external checkpoints. For a licensed run, set `LICENSED_MODEL_ID` via your runtime's secret manager to the authorized repository. The revision stays pinned. Access to the commercial checkpoint is required to independently reproduce that column.

```bash
python eval_harness.py
python eval_harness.py --include-licensed --out reproduction/all
```

Save the aggregate JSON and CSV from `reproduction/` before disconnecting. For the Colab CLI, run `colab stop --all` and verify with `colab sessions` from the controlling machine. This stops every active session on the account.

[Machine-readable JSON](results/t4_head_to_head.json) · [CSV](results/t4_head_to_head.csv) · [Contribute a model](CONTRIBUTING.md) · [Apache-2.0](LICENSE)
