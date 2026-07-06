# ai-academy

Thirteen proofs-of-concept covering the AI/ML stack, from information theory
through model serving. Each `poc-NN-*` folder is self-contained; shared
utilities live in `common/`.

## Curriculum

| # | Folder | Focus |
|---|---|---|
| 01 | `poc-01-info-theory` | Entropy, KL divergence, mutual information |
| 02 | `poc-02-probability` | Distributions, Bayes, sampling |
| 03 | `poc-03-linear-algebra` | Matrix ops, SVD, eigendecomposition |
| 04 | `poc-04-optimization` | Gradient descent, convexity, constrained optimization |
| 05 | `poc-05-classical-ml` | Linear/logistic regression, trees, SVMs |
| 06 | `poc-06-neural-nets` | MLPs, backprop from scratch |
| 07 | `poc-07-transformers` | Attention, positional encoding, decoder blocks |
| 08 | `poc-08-fine-tuning` | LoRA, PEFT, instruction tuning |
| 09 | `poc-09-rag` | Embeddings, retrieval, grounded generation |
| 10 | `poc-10-agents` | Tool use, planning, multi-step reasoning |
| 11 | `poc-11-evals` | Benchmarks, judging, regression tests |
| 12 | `poc-12-inference-opt` | Quantization, KV cache, batching |
| 13 | `poc-13-serving-throughput` | Concurrency, autoscaling, latency budgets |

## Setup

```bash
pip install -e .
```

## Layout

```
ai-academy/
├── common/                       # shared utilities (seeds, bootstrap)
├── poc-01-info-theory/ ... poc-13-serving-throughput/
├── pyproject.toml
└── README.md
```
