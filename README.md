# EditScope-Bench

**Do Vision-Language Models Know What a Visual Edit Should and Should Not Change?**

Vatsalam Krishna Jha and Kevin Thomas  
Columbia University | EECS E6694

## Overview

EditScope-Bench evaluates whether vision-language models correctly revise answers affected by visual edits while preserving answers that should remain unchanged.

The benchmark contains 200 image pairs and 1,000 questions across four edit categories and five question categories. Experiments use Qwen2.5-VL-3B-Instruct and Qwen2.5-VL-7B-Instruct.

## Benchmark Example

![Benchmark Example](sample_pair.jpg)

| Question | Original | Edited | Expected Behavior |
|---|---|---|---|
| What color is the cat curled up in the bed? | Gray | White | Revise |
| Is there a pinkish umbrella above the cat? | Yes | Yes | Preserve |
| Is the cat still curled up in the same round bed? | Yes | Yes | Preserve |

## Repository Structure

- `data/` — Dataset annotations and image archives.
- `notebooks/` — Inference, evaluation and analysis.
- `results/` — Predictions, executed notebooks, metrics and plots.
- `reference/` — Reference experimental outputs.

## Installation

```bash
pip install -r requirements.txt
pip install jupyter
```

A CUDA-enabled GPU is required for model inference.

## Reproducing the Experiments

Ensure both image ZIP archives are available in `data/` and configure `ROOT` to point to the repository directory.

Run the notebooks in order:

1. `01_Inference_3B.ipynb`
2. `01_Inference_7B.ipynb`
3. `02_Evaluation.ipynb`
4. `03_Results_Analysis.ipynb`
5. `04_Supplementary_Analysis.ipynb`

To reproduce the evaluation results without GPU inference, run notebooks 02–04 using the saved predictions. Keep `USE_REFERENCE = False`.

## Results

All predictions, evaluation metrics, statistical analyses and plots are available in `results/`.

## Dataset Attribution

The benchmark is derived from [MagicBrush](https://github.com/OSU-NLP-Group/MagicBrush). Original images remain subject to their respective licensing conditions.
