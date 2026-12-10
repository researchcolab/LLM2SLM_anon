# Reproducing the experiments

This document is the step-by-step recipe. Paths assume you run commands from the **repository root** unless noted.

Hardware used in the reported student runs: a single GPU with at least **8 GB** VRAM (T4 / RTX 3080 class is enough for Qwen2.5-0.5B SFT at `MAX_LENGTH=1024`, batch 4, grad accum 4). Teacher tree generation is API-bound, not GPU-bound.

## 0. Environment

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

Install a **CUDA** PyTorch build that matches your driver if you train or evaluate locally ([pytorch.org](https://pytorch.org/get-started/locally/)). CPU evaluation of the 0.5B model is possible but slow.

You will also need:

- Hugging Face access to `Qwen/Qwen2.5-0.5B-Instruct`
- A DeepSeek API key **only** if you regenerate teacher trees (not required if you use `data/raw trees/` and `data/dead_end_db.json`)

Several scripts still use **working-directory-relative** filenames (`24.csv`, `training_data_augmented_v2.jsonl`, `raw_tree/`). Either copy those files into the cwd or edit the constants/CLI flags as shown below.

---

## 1. Teacher trees (optional)

Skip this section if you use the released trees under `data/raw trees/` and `data/dead_end_db.json`.

The teacher is `src/teacher/tot_prelim_deepseek_patch_test.py` (exported from the notebook in `src/teacher/ipynb version/`). It:

- prompts for a DeepSeek API key via `getpass` (kept in memory only)
- asks whether to use `deepseek-chat` or `deepseek-reasoner`
- writes `game24_tree_*.json` via `export_tree_to_json()`
- loads/saves `dead_end_db.json` in the **current working directory**
- logs propose/evaluate calls under `log_folder/`

Default batch at the bottom of the script is `solve_puzzle_range(720, 900)`. Change the rank range to cover **1–900** for the main setting (test ranks 901–1000 must **not** be used for training trees).

```bash
# Work in a directory where trees and dead_end_db.json should appear
cp data/puzzles/24.csv .
# Optionally seed memory from the released DB:
# cp data/dead_end_db.json .

python src/teacher/tot_prelim_deepseek_patch_test.py
```

Then collect `game24_tree_*.json` into a folder (this repo uses `data/raw trees/`) and keep the updated `dead_end_db.json`.

Solver defaults in `solve_puzzle_range`:

| Parameter | Value |
| --- | --- |
| `temperature` | 0.7 |
| `n_evaluate_sample` | 3 |
| `n_select_sample` | 5 |
| `max_steps` | 6 |
| `selection_method` | greedy |
| `enable_deadend_memory` | True |

---

## 2. Linearize trees into JSONL

`src/linearizer/backtracking_augmentation_v2.py` builds a mixed dataset with target fractions:

- 30% clean (0 backtracks)
- 30% one backtrack
- 25% two backtracks
- 15% three or more backtracks

```bash
python src/linearizer/backtracking_augmentation_v2.py \
  "data/raw trees" \
  data/dead_end_db.json \
  data/training/900/training_data_augmented_1_to_900_balanced25252525_v2.jsonl
```

Clean-only ablation: take the same trees and keep only examples with `example_type == "clean"` (the released file is `data/training/900/training_data_augmented_1_to_900_cleanonly_v2.jsonl`).

`src/linearizer/batch_executor.py` is a thin wrapper with **hardcoded** local paths; prefer the CLI above.

Single-tree sanity check:

```bash
python src/linearizer/backtracking_augmentation_v2.py path/to/one_tree.json
```

Arithmetic audit of a JSONL file:

```bash
python src/linearizer/check_arithmetic.py --file data/training/900/training_data_augmented_1_to_900_balanced25252525_v2.jsonl
```

Checks include step arithmetic, pool state, operand membership, false dead ends, backtrack targets, and whether `Answer:` evaluates to 24 using exactly the puzzle numbers.

---

## 3. Fine-tune the student

Edit these constants at the top of `src/student/train_qwen05.py` (they are not CLI flags):

| Constant | Reported setting |
| --- | --- |
| `JSONL_PATH` | path to the 900-puzzle mix or clean-only JSONL |
| `MODEL_NAME` | `Qwen/Qwen2.5-0.5B-Instruct` |
| `SAVE_PATH` | `./qwen05_finetuned` |
| `SEED` | `42` |
| `MAX_LENGTH` | `1024` |
| `LR` | `1.5e-5` |
| `BATCH_SIZE` | `4` |
| `GRAD_ACCUM` | `4` (effective batch 16) |
| `NUM_EPOCHS` | `5` |
| `WARMUP_RATIO` | `0.06` |
| `SCHEDULER` | `cosine` |

Puzzle-level 90/10 train/val split (`SEED=42`). Completions are trained with prompt tokens labeled `-100`.

```bash
python src/student/train_qwen05.py
```

Clean-only ablation: same hyperparameters, different JSONL. The notebook `src/student/train_qwen05_clean_only.ipynb` is the 500-puzzle version of that ablation; for 900-puzzle clean-only, point `JSONL_PATH` at `data/training/900/training_data_augmented_1_to_900_cleanonly_v2.jsonl`. Since the hyperparameters are the same, just editing the training data file with the desired one also works; the notebook code adjusts the step size depending on the data volume

---

## 4. Evaluate

Test set: **ranks 901–1000** in `data/puzzles/24.csv`. Prompts must match training (system prompt + in-context header).

### Greedy (three independent loads)

```bash
python src/student/evaluate.py --model ./qwen05_finetuned --csv data/puzzles/24.csv --out eval_results_run1.json
python src/student/evaluate.py --model ./qwen05_finetuned --csv data/puzzles/24.csv --out eval_results_run2.json
python src/student/evaluate.py --model ./qwen05_finetuned --csv data/puzzles/24.csv --out eval_results_run3.json
```

A puzzle is correct only if the `Answer:` line evaluates to 24 and uses exactly the four input numbers.

### Sampled (five seeds, temperature 0.3)

```bash
for seed in 42 123 456 789 2024; do
  python src/student/evaluate_sampled.py \
    --model ./qwen05_finetuned \
    --csv data/puzzles/24.csv \
    --seed $seed \
    --out eval_results_sampled_seed${seed}.json
done
```

On Windows PowerShell:

```powershell
foreach ($seed in 42,123,456,789,2024) {
  python src/student/evaluate_sampled.py --model ./qwen05_finetuned --csv data/puzzles/24.csv --seed $seed --out "eval_results_sampled_seed$seed.json"
}
```

Defaults: `--temperature 0.3`, `--top_p 0.95`, `--max_new_tokens 300`.

---

## 5. Aggregate seeds and categorize failures

`src/analysis/aggregate_seed_results.py` and `src/analysis/categorize_failures.py` currently list **hardcoded filenames**. Point those lists at your `eval_results_*.json` files (or copy the JSONs next to the script using the names already in the file), then:

```bash
python src/analysis/aggregate_seed_results.py
python src/analysis/categorize_failures.py
```

Released outputs:

- `results/sampled results/900/original mix/seed_aggregation_results_1_900_og_mix.json`
- `results/sampled results/900/clean only/seed_aggregation_results_1_900_cleanonly.json`
- `results/failure catagories/900/...`

---

## 6. Expected numbers (900-puzzle setting)

Do not expect bit-identical teacher trees if you re-call DeepSeek (sampling + API drift). Student SFT with the **released JSONL**, `SEED=42`, and the hyperparameters above should match the table below within ordinary GPU nondeterminism. Greedy eval of a **fixed** checkpoint is deterministic in the reported runs.

| Mix | Greedy success | Sampled mean ± std |
| --- | --- | --- |
| Original mix | 21.0% (3/3 runs) | 20.2% ± 2.7% |
| Clean only | 12.0% (3/3 runs) | 12.2% ± 0.8% |

Smaller 500-puzzle ablations (clean / 1-backtrack-only / 2-backtrack-only) are under `data/training/500/` and `results/greedy results/500/`.

---

## 7. What not to change if you want a fair comparison

- Test ranks **901–1000** only
- Puzzle-level split (no overlapping puzzles in train vs val)
- Identical system prompt and in-context header in train and eval
- Completion format: `A op B = R (left: …)`, `Backtrack. (to: …)`, `Answer: <expr> = 24`
- Linearizer must parse numbers from **code + observation**, not from free-text thoughts
