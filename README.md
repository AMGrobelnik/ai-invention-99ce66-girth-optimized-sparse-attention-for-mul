# Girth-Optimized Sparse Attention for Multi-Hop Reasoning in Long-Context Transformers

> **TL;DR** — This paper introduces girth-optimized sparse attention for long-context transformers, importing graph-theoretic principles from LDPC error-correcting codes. We hypothesize that the shortest cycle length (girth) in the attention bipartite graph governs multi-hop reasoning: masks with higher girth enable information to propagate to new tokens rather than recirculate. We present three mask construction methods (random d-regular, Progressive Edge Growth, algebraic projective-plane constructions), rigorous girth measurement algorithms, and a four-phase evaluation framework. Critically, we acknowledge that this is an empirical conjecture (transformer attention differs from belief propagation due to softmax, residuals, value projections), that the theoretical target girth ≥ 2L is unachievable at practical densities (Moore bound), and that zero-shot inference testing conflates girth effects with distribution shift. Our primary evidence path uses fine-tuned model comparisons to isolate causal girth effects. This work connects coding theory and attention design with methodological honesty about theoretical gaps and experimental confounds.

<details>
<summary>Full hypothesis</summary>

We conjecture that sparse attention masks with higher bipartite graph girth improve multi-hop reasoning in long-context transformers compared to equal-density low-girth masks. This is an empirical conjecture—not a formal consequence of belief propagation theory—because transformer attention differs from BP: softmax normalization is globally coupled, residual connections create information paths outside the attention graph, and value projections mix information non-linearly. Nevertheless, the structural intuition may hold approximately: low-girth masks (girth 4) allow information to recirculate to the same tokens within 2–3 layers, wasting representational capacity, while higher-girth masks force propagation to genuinely new tokens.

The testable claim is that girth 6–10 confers measurable benefit over girth 4 on multi-hop reasoning benchmarks (RULER CWE/VT, 2WikiMultiHopQA), with no benefit on single-hop retrieval (Passkey). The Moore bound limits achievable girth to approximately 6–8 at practical densities (d≈8–16 keys per query at n=32k tokens), making girth≥2L=64 physically impossible; the revised claim is thus bounded and realistic.

Three construction methods are compared at fixed density: (a) random d-regular bipartite graphs (baseline, expected girth 4–6), (b) PEG (Progressive Edge Growth, Hu et al. 2001) greedy optimization achieving near-Moore girth 8–10, and (c) algebraic constructions from finite projective planes achieving girth exactly 6 with deterministic guarantees and O(n) construction time—valued for their certifiability, not for exceeding PEG girth. PEG achieves higher girth; algebraic constructions offer exact guarantees and efficiency.

The primary evidence path uses fine-tuned (or from-scratch small-scale) comparisons to eliminate distribution-shift confounds; zero-shot inference transfer is a secondary exploratory analysis only. The next iteration must report: (1) a girth verification table for all mask types (Phase 1), and (2) RULER CWE and VT accuracy with bootstrap CIs for at least sliding-window, random d-regular, and PEG masks on one model (Llama-3-8B or Mistral-7B), even at 4k–8k context where experiments are computationally tractable.

</details>

[![Download PDF](https://img.shields.io/badge/Download-PDF-red)](https://cdn.jsdelivr.net/gh/AMGrobelnik/ai-invention-99ce66-girth-optimized-sparse-attention-for-mul@main/paper.pdf) [![LaTeX Source](https://img.shields.io/badge/LaTeX-Source-orange)](https://github.com/AMGrobelnik/ai-invention-99ce66-girth-optimized-sparse-attention-for-mul/tree/main/paper_latex)

This repository contains all **0 artifacts** produced across **0 rounds** of an autonomous AI research run — round by round, exactly in the order they were invented.

## Repository Structure

Artifacts are grouped by the round of invention that produced them. Each
artifact has its own folder with source code and a self-contained demo:

```
.
├── round-1/                         # One folder per round of invention
│   ├── experiment-1/
│   │   ├── README.md                # What this artifact is + dependencies
│   │   ├── src/                     # Full workspace from execution
│   │   │   ├── method.py            # Main implementation
│   │   │   ├── method_out.json      # Full output data
│   │   │   └── ...                  # All execution artifacts
│   │   └── demo/                    # Self-contained demo
│   │       └── method_code_demo.ipynb # Colab-ready notebook (code + data inlined)
│   ├── dataset-1/
│   │   ├── src/
│   │   └── demo/
│   └── evaluation-1/
│       ├── src/
│       └── demo/
├── round-2/                         # Later rounds build on earlier artifacts
├── paper.pdf                        # Research paper
├── paper_latex/                     # LaTeX source files
└── README.md
```

## Running Notebooks

### Option 1: Google Colab (Recommended)

Click the "Open in Colab" badges above to run notebooks directly in your browser.
No installation required!

### Option 2: Local Jupyter

```bash
# Clone the repo
git clone https://github.com/AMGrobelnik/ai-invention-99ce66-girth-optimized-sparse-attention-for-mul
cd ai-invention-99ce66-girth-optimized-sparse-attention-for-mul

# Install dependencies
pip install jupyter

# Run any artifact's demo notebook
jupyter notebook <artifact_folder>/demo/
```

## Source Code

The original source files are in each artifact's `src/` folder.
These files may have external dependencies - use the demo notebooks for a self-contained experience.

---
*Generated by AI Inventor Pipeline - Automated Research Generation*
