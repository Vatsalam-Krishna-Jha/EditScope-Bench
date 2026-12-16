# EditScope-Bench

**Do Vision-Language Models Know What a Visual Edit Should and Should Not Change?**

Vatsalam Krishna Jha and Kevin Thomas  
Columbia University | EECS E6694

**Final report:** [EditScope_Bench_Final_Report.pdf](EditScope_Bench_Final_Report.pdf)  
**Final presentation:** [EditScope_Bench_Final_Presentation.pptx](EditScope_Bench_Final_Presentation.pptx)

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
- `reference/` — An earlier run kept for comparison only. All numbers in the paper come from `results/evaluation/`.

A CUDA-enabled GPU is required for model inference.

## Reproducing the Experiments

The image archives are stored with Git LFS; run `git lfs install` before cloning (GitHub's "Download ZIP" gives only placeholder files). Ensure both image ZIP archives are available in `data/` and configure `ROOT` to point to the repository directory.

Run the notebooks in order:

1. `01_Inference_3B.ipynb`
2. `01_Inference_7B.ipynb`
3. `02_Evaluation.ipynb`
4. `03_Results_Analysis.ipynb`
5. `04_Supplementary_Analysis.ipynb`

## Results

All predictions, evaluation metrics, statistical analyses and plots are available in `results/`.

## Dataset Attribution

The benchmark is derived from [MagicBrush](https://github.com/OSU-NLP-Group/MagicBrush). MagicBrush is released under CC BY 4.0; original images remain subject to their respective licensing conditions. Code in this repository is released under the MIT License (see `LICENSE`).
