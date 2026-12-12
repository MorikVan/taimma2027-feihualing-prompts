# Runtime environment

As recorded when the experiments were run (October 2026).

## Language model

- Qwen3-14B, Ollama tag `qwen3:14b`, Q4_K_M, digest `bdbd181c33f2ed1b31c972991882db3cf4d192569092138a7d29e973cd9debe8`
- Ollama 0.40.11, OpenAI-compatible `/v1/chat/completions`
- Thinking off (` /no_think` appended, `reasoning_effort: none`)
- Temperature 0, seed 20261023
- Max output tokens: 800 (link assessment), 300 (tie comparison, direct selection)

## Seeded orders

- Candidate order for tie comparison, direct selection, and baseline tie-breaking: shuffled with `random.Random(20261023 + state_index)`. Tie comparison is also run in reverse order.
- Random baseline: `random.Random(20261023 * 7 + state_index).choice(pool)`

## Embedding models (sentence-transformers, cosine similarity)

| Baseline | Model | Revision | Input |
| --- | --- | --- | --- |
| E5 | `intfloat/multilingual-e5-base` | `d128750597153bb5987e10b1c3493a34e5a4502a` | `query: ` + designated line + `。` + full poem |
| BGE | `BAAI/bge-large-zh-v1.5` | `79e7739b6ab944e86d6171e44d24c997fc1e0116` | designated line + `。` + full poem |

## Python

Python 3.12 (3.12.10 at archiving), Windows 11. Packages in `requirements.txt`. `torch==2.14.1+cpu` needs `--extra-index-url https://download.pytorch.org/whl/cpu`.

## Hardware

NVIDIA RTX 4090 (24 GB)
