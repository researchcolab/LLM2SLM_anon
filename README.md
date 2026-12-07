# Distilling Tree-of-Thought Search into a Small Language Model

This repository accompanies an anonymous research artifact. A **teacher** large language model explores Game-of-24 puzzles with Tree-of-Thought (ToT) search and dead-end memory. Those search trees are **linearized** into short step-by-step traces (clean solutions plus explicit backtracks). A **student** model, Qwen2.5-0.5B-Instruct, is then fine-tuned on the traces and evaluated on a held-out test split.

The goal is to transfer search-style reasoning (try a path, detect a dead end, backtrack, continue) into a small model that cannot run ToT at inference time.

## Pipeline

```
24.csv puzzles
      │
      ▼
 teacher ToT (DeepSeek)  ──►  raw trees + dead_end_db.json
      │
      ▼
 linearizer (clean + backtrack mix)  ──►  training JSONL
      │
      ▼
 student SFT (Qwen2.5-0.5B-Instruct)
      │
      ▼
 greedy / sampled eval on ranks 901–1000
```

1. **Teacher** (`src/teacher/`): CodeAct-style ToT over Game of 24. Nodes store executable arithmetic, observations, and prune via a persistent dead-end memory.
2. **Linearizer** (`src/linearizer/`): Converts each tree into `(prompt, completion)` pairs. Completions use a fixed format: `A op B = R (left: …)` steps, optional `Backtrack. (to: …)` lines, and a final `Answer:` expression.
3. **Student** (`src/student/`): Supervised fine-tuning of Qwen2.5-0.5B-Instruct. Prompt tokens are masked; only the completion is trained.
4. **Analysis** (`src/analysis/`): Multi-seed aggregation and failure-mode categorization.

## Repository layout

```
data/
  puzzles/24.csv                 Game-of-24 puzzles (rank 1 = easiest)
  raw trees/                     Teacher ToT JSON trees
  dead_end_db.json               Persistent dead-end memory
  training/500/                  JSONL from the first 500 puzzles
  training/900/                  JSONL from ranks 1–900 (main setting)
src/
  teacher/                       ToT teacher (script + notebook)
  linearizer/                    Tree → training traces
  student/                       Train and evaluate Qwen2.5-0.5B
  analysis/                      Seed aggregation and failure categories
results/                         Greedy, sampled, training logs, failure tables
archive/                         Earlier teacher variants (not required to reproduce)
```

## Data splits

| Split | Puzzle ranks | Role |
| --- | --- | --- |
| Train / val source | 1–900 (or 1–500 in ablations) | Teacher trees → JSONL; 90/10 **puzzle-level** train/val split inside SFT |
| Test | 901–1000 | Held-out evaluation (`evaluate.py`) |

Puzzle ranks come from `data/puzzles/24.csv` (the standard 4nums.com / ToT Game-of-24 set). Higher rank is harder.

Main training files:

| File | Description |
| --- | --- |
| `data/training/900/training_data_augmented_1_to_900_balanced25252525_v2.jsonl` | Mixed traces (target mix of 0 / 1 / 2 / 3+ backtracks) |
| `data/training/900/training_data_augmented_1_to_900_cleanonly_v2.jsonl` | Clean solutions only (ablation) |

## Reported 900-puzzle student results

Held-out test: ranks **901–1000** (100 puzzles). Student: **Qwen2.5-0.5B-Instruct**.

| Training mix | Greedy (3 runs) | Sampled (temp 0.3, 5 seeds) |
| --- | --- | --- |
| Original mix (backtracking) | **21.0%** (deterministic) | 20.2% ± 2.7% (range 17–23%) |
| Clean only | **12.0%** (deterministic) | 12.2% ± 0.8% (range 11–13%) |

Full JSON lives under `results/`.

## Quick start

See **[REPRODUCE.md](REPRODUCE.md)** for the full pipeline (teacher → linearizer → train → eval).

If you only want to re-run student training and evaluation on the released JSONL:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Unix:    source .venv/bin/activate
pip install -r requirements.txt   # plus a CUDA torch build if you have a GPU

# From repo root, after pointing JSONL_PATH in train_qwen05.py (or copying the JSONL)
python src/student/train_qwen05.py

python src/student/evaluate.py \
  --model ./qwen05_finetuned \
  --csv data/puzzles/24.csv \
  --out eval_results.json
```

Teacher generation needs a DeepSeek API key (prompted at runtime; not written to disk). Fine-tuning needs a GPU with roughly 8 GB+ VRAM.

## Requirements

- Python 3.10+
- See `requirements.txt`
- Optional: DeepSeek API access for regenerating teacher trees
- Hugging Face access to [`Qwen/Qwen2.5-0.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)

## License

Code in this repository is released under the [MIT License](LICENSE).

Game-of-24 puzzles in `data/puzzles/24.csv` follow the commonly used 4nums.com ranking used by prior ToT work. Qwen2.5 weights are subject to the Qwen license on Hugging Face. DeepSeek API use is subject to DeepSeek’s terms.
