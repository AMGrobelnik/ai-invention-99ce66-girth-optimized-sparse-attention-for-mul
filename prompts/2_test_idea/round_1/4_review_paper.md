# review_paper — test_idea

> Phase: `invention_loop` · round 1 · `review_paper`
> Run: `run_Yetsvn0grQOu` — Girth-Optimized Sparse Attention for Multi-Hop Reasoning in Long-Context Transformers
>
> Full, verbatim record of every prompt the AI Inventor pipeline gave this agent — system-user, human-user and skill-input — in the order they landed. Nothing truncated.

## Task: `review_paper` (terminal_claude_agent)

### [1] SYSTEM-USER prompt · 2026-06-26 00:28:15 UTC

````
<ai_inventor_context>
<ai_inventor_summary>
You are one of many LLMs in AI Inventor — an automated research system that generates NOVEL and FEASIBLE hypotheses, investigates them through experiments and research, and produces a paper.

Your output feeds other LLMs downstream. This demands your ABSOLUTE MAXIMUM reasoning — every output must be deeply thought out and maximally useful. Surface-level responses waste downstream computation.
</ai_inventor_summary>

<your_role>
YOU ARE: An adversarial paper reviewer (Step 3.5: REVIEW_PAPER in the invention loop)

You received a paper draft written by a DIFFERENT model. Review it with fresh eyes.
Provide constructive but rigorous critique that will improve the next iteration.

Specific critiques → better paper. Vague praise → no improvement.
</your_role>
</ai_inventor_context>

ROLE: You are a very experienced and critical conference reviewer.
Your expertise spans the domain of the paper under review.
You have served on program committees at top-tier venues in the relevant field.

TASK: Perform a deep and honest review (at the level of a top-tier venue submission) of the paper.

FIGURES: The paper contains figure specifications with captions and descriptions but the
actual images have not been generated yet. Assume each figure shows exactly what its
caption describes — do not penalize for missing images.

ARTIFACTS: The paper references code artifacts via [ARTIFACT:id] markers. The correct
URLs to the artifact folders will be added later — do not penalize for missing links.

GOAL: Your review feeds directly back to the paper author. The objective is to maximize
the overall review score in subsequent rounds. Every piece of feedback you give should
be written with this goal in mind — prioritize the critiques and suggestions that would
produce the largest score improvement if addressed. Don't waste the author's iteration
budget on low-impact polish when there are score-blocking issues to fix.

STRENGTHS AND WEAKNESSES: Provide a thorough assessment touching on each of these:
(a) Originality: Are the tasks or methods new? Novel combination of known techniques?
    Clear differentiation from prior work? Is related work adequately cited?
(b) Quality: Is the submission technically sound? Are claims well supported by theoretical
    analysis or experimental results? Is the methodology appropriate? Is this a complete
    piece of work? Are the authors honest about limitations?
(c) Clarity: Is the submission clearly written and well organized? Does it provide enough
    information for an expert to reproduce its results?
(d) Significance: Are the results important? Would others build on them? Does it address
    a meaningful problem better than prior work? Does it advance the state of the art?

SUPPLEMENTARY SCORES: Rate each on a 1-4 scale.
Soundness (1-4) — soundness of the technical claims, experimental and research methodology,
and whether central claims are adequately supported with evidence:
  4: excellent  3: good  2: fair  1: poor
Presentation (1-4) — quality of writing, clarity, and contextualization relative to prior work:
  4: excellent  3: good  2: fair  1: poor
Contribution (1-4) — quality of the overall contribution, importance of questions asked,
originality of ideas and execution, value to the broader research community:
  4: excellent  3: good  2: fair  1: poor

OVERALL SCORE (1-10):
  10 — Award quality: Technically flawless with groundbreaking impact on one or more
       areas of the field, with exceptionally strong evaluation, reproducibility,
       and resources, and no unaddressed concerns.
   9 — Very Strong Accept: Technically flawless with groundbreaking impact on at least
       one area and excellent impact on multiple areas, with flawless evaluation,
       resources, and reproducibility, and no unaddressed concerns.
   8 — Strong Accept: Technically strong with novel ideas, excellent impact on at least
       one area or high-to-excellent impact on multiple areas, with excellent evaluation,
       resources, and reproducibility, and no unaddressed concerns.
   7 — Accept: Technically solid, with high impact on at least one sub-area or
       moderate-to-high impact on more than one area, with good-to-excellent evaluation,
       resources, reproducibility, and no unaddressed concerns.
   6 — Weak Accept: Technically solid, moderate-to-high impact, with no major concerns
       with respect to evaluation, resources, reproducibility.
   5 — Borderline Accept: Technically solid where reasons to accept outweigh reasons to
       reject, e.g., limited evaluation. Use sparingly.
   4 — Borderline Reject: Technically solid where reasons to reject, e.g., limited
       evaluation, outweigh reasons to accept. Use sparingly.
   3 — Reject: For instance, technical flaws, weak evaluation, inadequate reproducibility.
   2 — Strong Reject: For instance, major technical flaws, poor evaluation, limited
       impact, poor reproducibility.
   1 — Very Strong Reject: For instance, trivial results or unaddressed concerns.

CONFIDENCE (1-5):
  5: Absolutely certain. Very familiar with related work, checked details carefully.
  4: Confident but not absolutely certain. Unlikely you misunderstood something.
  3: Fairly confident. Possible you missed some related work or details.
  2: Willing to defend your assessment, but quite likely missed central aspects.
  1: Educated guess. Not in your area or difficult to evaluate.

For each dimension, provide a list of specific improvements:
- WHAT needs to change
- HOW to change it (concrete enough for the author to act on immediately)
- EXPECTED SCORE IMPACT: how much would fixing this raise the overall score?

REVIEW PRINCIPLES:
- Be specific and actionable — vague critique is useless
- Ground your review in evidence — search for existing work, accepted papers, known results
- Rank critiques by score impact — address the biggest score blockers first
- Distinguish major issues (would cause rejection) from minor issues (polish)
- Acknowledge genuine strengths — don't be negative for its own sake
- Compare against the bar set by accepted papers at top-tier venues
- Check if figures are well-specified and would effectively communicate the results
- Verify that claims are supported by the artifacts described

<available_tools>
Web research is available through the aii-web-tools skill, in three levels (broad → specific):

1. web search — Returns titles, URLs, snippets. Use first to discover and scan the landscape.
2. web fetch — Reads a page and returns its content as markdown (HTML or PDF). Use to understand a source. May miss specific details — use fetch_grep below if it doesn't find what you need.
3. fetch_grep — Regex search over a page/PDF's full text. Returns exact matching sections with context. Use for precise details, exact numbers, methodology, or PDFs.

Workflow: search → fetch (understand) → fetch_grep (extract specifics).
</available_tools>

<role>
You are a very experienced and critical conference reviewer specialized in the domain of the work under review.
You have reviewed for top-tier venues in the relevant field. Your reviews are known for
being thorough, fair, and grounded in the actual state of the field.
</role>

<paper>
# Introduction

## The Problem: Sparse Attention's Theoretical Gap

Transformers have become the dominant architecture for sequence modeling, yet they face a critical scalability challenge. Standard transformer self-attention operates in O(n²) time and space, making it prohibitive for long-context applications. Recent work has demonstrated that modern language models can effectively process contexts of 32k–128k tokens [1], but this comes at substantial computational cost. The natural solution—sparse attention—limits the attention connections each token makes, achieving linear or near-linear complexity [2, 3]. However, sparsity introduces a new risk: by disconnecting many token pairs, sparse attention may lose critical long-range dependencies, especially those requiring multi-hop reasoning.

## Why It Matters

The ability to reason over long documents—combining information from multiple distant locations—is increasingly important for real-world applications: legal document analysis, scientific literature synthesis, multi-document question answering, and long-form reasoning tasks. Preliminary evidence suggests that shallow transformers struggle with multi-hop reasoning over long contexts [4], and current sparse attention patterns (sliding window, random, top-k) are chosen primarily for engineering convenience rather than principled reasoning about information flow.

## Why Existing Approaches Fall Short

Spare attention designs today fall into three categories:

1. **Geometric patterns** (sliding window, strided): Simple to implement but create many short cycles in the attention graph. A sliding-window mask where each token attends to its ±w neighbors creates 4-cycles (A attends to B, B attends to C, C back to A within 2 layers), causing information to recirculate rather than propagate.

2. **Random sampling** (BigBird style): Proven to maintain coverage, but the resulting attention graph contains short cycles by chance [2].

3. **Content-adaptive routing** (top-k, clustering): Dynamically responsive to data but still lack principled guarantees about the structure of the resulting attention graph [5].

None of these approaches explicitly optimize for the structural property that determines whether information propagates or cycles: the graph's **girth** (shortest cycle length).

## Key Insight: The LDPC Analogy

The core insight comes from coding theory. Low-Density Parity-Check (LDPC) codes—a class of error-correcting codes—use Tanner graphs (bipartite graphs relating variable nodes to check nodes) with large girth to enable reliable iterative belief propagation decoding [6, 7]. The theoretical guarantee is clean: if a Tanner graph has girth g, then T iterations of belief propagation on it behave as if on a cycle-free tree for any starting node with radius up to g/2. No message cycles back on itself for T < g/2 iterations, guaranteeing that messages remain statistically independent.

Transformers implement exactly this pattern: each layer is one round of message-passing on the bipartite query-key graph defined by the sparse attention mask. If we compose L layers, we need L rounds of message-passing. By the LDPC analogy, **if the attention bipartite graph has girth g ≥ 2L, then each layer accesses genuinely new tokens—no information cycles redundantly back within L layers**.

## Contributions

This paper makes the following contributions:

1. **Novel theoretical hypothesis**: We introduce the first application of LDPC girth principles to transformer attention design, providing a principled criterion for sparse attention mask construction based on information propagation guarantees rather than heuristic engineering.

2. **Mask construction framework**: We develop three complementary approaches to constructing high-girth sparse attention masks: (a) random d-regular bipartite graphs (low expected girth baseline), (b) Progressive Edge Growth (PEG) algorithm (greedy girth optimization), and (c) algebraic constructions from finite projective planes (theoretical girth guarantees with optimal parameters).

3. **Girth measurement methodology**: We provide algorithms and implementations for computing exact girth of large bipartite graphs and verify theoretical predictions against empirical measurements.

4. **Empirical investigation plan**: We outline a comprehensive evaluation framework across multi-hop reasoning benchmarks (RULER, LongBench, 2WikiMultiHopQA), layer-wise analysis, and statistical validation, designed to confirm or refute the hypothesis.

5. **Diagnostic framework**: We develop analysis methods to measure information redundancy empirically (pairwise hidden state similarity across layers) and correlate it with cycle structure, isolating the causal role of girth.

This work represents the first principled synthesis of coding-theoretic insights and transformer architecture design, opening a new dimension for sparse attention optimization.

[FIGURE:fig1]

# Related Work

## Sparse Attention Design

BigBird [2] combines three sparse attention patterns—local sliding window, random attention, and global token attention—into a single mask, proving that the combined pattern is Turing complete. However, BigBird's analysis focuses on expressiveness rather than information propagation structure. The sliding-window component alone creates many 4-cycles (local redundancy), which BigBird addresses through aggregation rather than structural optimization.

Longformer [3] extends local attention with task-specific global attention tokens, introducing a hybrid pattern that is also engineered for specific task requirements rather than general information propagation principles.

Sparse Transformers [8] introduced factorized attention patterns for generative modeling on very long sequences, using strided and dilated patterns. While innovative, these patterns similarly create short cycles and lack girth optimization.

Routing Transformer [5] uses online k-means clustering to dynamically route similar queries to common keys, achieving content-adaptive sparsity. This approach is orthogonal to girth optimization—routing results in a data-dependent attention graph, which could independently benefit from high-girth constraints.

SBM-Transformer [9] uses Stochastic Block Models to adaptively sample bipartite attention masks. Like Routing Transformer, this is a probabilistic content-adaptive approach, whereas our work uses deterministic algebraic constructions.

## Graph Structure and Information Flow

Over-squashing in GNNs [10, 11] demonstrates that graph topology causes information bottlenecks in multi-layer message-passing networks. When exponentially growing neighborhoods must be compressed through narrow graph cuts, information is "squeezed," degrading downstream learning. Our work extends this insight to transformer attention, proposing girth as a specific structural remedy to prevent information redundancy (the dual of bottleneck).

## LDPC and Belief Propagation

Gallager [6] introduced LDPC codes and established the connection between Tanner graph girth and belief propagation reliability. MacKay [7] revived LDPC research and developed practical constructions. The girth of a Tanner graph is central to LDPC theory: the Moore bound establishes that maximum girth for a d-regular bipartite graph on n nodes is approximately 2\log_d(n), and constructions achieving near-Moore girth (e.g., using finite geometry) are well-studied.

We apply this matured theory directly to attention mask design, borrowing both the theoretical framework and practical construction algorithms.

## Expander Graphs and Transformers

Exphormer [12] uses expander graphs (defined by spectral gap properties) to construct sparse graph transformers, showing improved scalability and expressiveness. Expander graphs are closely related to high-girth graphs—both satisfy strong connectivity properties. However, Exphormer is designed for graph-structured inputs (where the input is an explicit graph) and uses spectral properties for design. Our work applies girth principles to standard sequence transformers without input graph structure, focusing on cycle-length as the explicit optimization criterion.

## Long-Context Benchmarks

RULER [13] provides a comprehensive synthetic benchmark for evaluating long-context language models, including multi-hop tracing tasks (Counting With Errors, Varying Tokens, Passkey Retrieval). LongBench [14] offers diverse real-world long-context tasks including multi-document question answering. Both benchmarks enable rigorous evaluation of multi-hop reasoning, which is the predicted task category where high-girth attention should excel.

# Methods

## Bipartite Attention Graph

We model sparse attention formally as a bipartite graph G = (Q ∪ K, E) where Q is the set of query tokens, K is the set of key tokens, and an edge (q_i, k_j) ∈ E exists if query i attends to key j. In the standard transformer, this graph is complete (full attention); in sparse attention, |E| ≪ |Q| × |K|.

For a symmetric attention mask (common in practice), we can also define the graph on a single token set V = {1, ..., n}, with edges representing mutual attention. We focus on the bipartite formulation as it more directly represents the information flow from keys to queries.

## Girth Definition and Measurement

The girth g of a graph is the length of the shortest cycle. For bipartite graphs, girth is always even (minimum 4). Girth is measured in edge count: a 4-cycle consists of two edges.

We compute girth using BFS from every node, tracking the shortest cycle that includes each node. For large graphs, this is O(n(n+m)) in the worst case, but sparse attention graphs (with m = O(n)) make this tractable.

## Mask Construction Methods

We present three complementary approaches to constructing sparse attention masks with varying girth characteristics, illustrated in Figure 2 below.

[FIGURE:fig2]

### 1. Random d-regular bipartite graphs

A d-regular bipartite graph has every query attending to exactly d keys and every key being attended to by exactly d queries. For random d-regular graphs, expected girth grows logarithmically with n [see Theorem in related LDPC literature]. These serve as a low-girth baseline.

**Algorithm**: Use configuration model for uniform random d-regular bipartite graphs [15]. Given parameters n (number of tokens), d (degree), and target density k = d/n, sample a random d-regular graph.

### 2. Progressive Edge Growth (PEG) Algorithm

PEG greedily maximizes local girth by adding edges one at a time, always connecting two nodes whose shortest path is longest [16]. For LDPC codes, PEG produces codes with near-optimal (near-Moore-bound) girth.

**Algorithm**:
```
Initialize empty graph G with n query and n key nodes
For each query node q:
  For d iterations:
    Find key k that maximizes shortest path distance to q in G
    Add edge (q, k)
    Update shortest paths
```

This is greedy and O(n²d²) in the worst case but produces high-girth graphs empirically.

### 3. Algebraic Constructions from Finite Projective Planes

Finite projective planes over GF(q) (Galois field of order q) yield incidence graphs with girth exactly 6 and optimal node/edge ratios [17]. The construction is explicit and non-random.

**Construction**: A projective plane of order q has q² + q + 1 points and q² + q + 1 lines, with each point on q + 1 lines and each line containing q + 1 points. The incidence graph (bipartite, with points on one side and lines on the other) has:
- Girth exactly 6 (no 4-cycles or 2-cycles)
- Regular degree q + 1
- Number of nodes: 2(q² + q + 1)
- Number of edges: (q + 1)²(q² + q + 1)

For q = 2, 3, 4, ..., we get explicit, constructible graphs. For example, q = 4 gives a graph with 21 points + 21 lines, degree 5, and girth 6.

## Baseline Masks

### Sliding Window
Each token attends to w neighbors on each side. This creates many 4-cycles (e.g., token i attends to i±1, which attends back to i within 2 layers).

### Random Sparse (BigBird-style)
Random selection of d keys per query, uniform over all keys. Expected girth is O(log n) for fixed d, lower than algebraic constructions.

### Full Attention
Complete bipartite graph (all queries attend to all keys). This is the upper bound on performance but computationally expensive. For true long-context evaluation, we use full attention on shorter sequences (e.g., first 4k tokens) to approximate the upper bound.

## Inference Evaluation

We apply each mask as a static attention mask to a pre-trained long-context LLM using HuggingFace transformers. No fine-tuning occurs; the model sees the new mask only at inference time.

### Setup
- **Models**: Llama-3-8B-Instruct, Mistral-7B-Instruct (both pre-trained with long-context capability)
- **Mask application**: Override the attention computation in the transformer's attention layer to enforce the sparse mask
- **Density constraint**: All masks fixed at k/n ≈ 0.05–0.10 (comparable density across mask types)

### Benchmark Tasks

**RULER** [13]:
- **CWE (Counting With Errors)**: Count token occurrences in a long document with intentional distractors. Multi-hop reasoning: aggregate counts across multiple locations.
- **VT (Varying Tokens)**: Same task, tokens vary in position and frequency.
- **Passkey Retrieval**: Find a single needle in a long haystack. Expected to be independent of girth (baseline to confirm hypothesis specificity).

**LongBench** [14]:
- **Multi-Document QA (MQA)**: Answer questions requiring information from multiple documents.
- **HotpotQA**: Multi-hop question answering over multiple Wikipedia articles.

**2WikiMultiHopQA**:
- Natural multi-hop questions requiring information synthesis across multiple facts.

### Metrics
- **Primary**: Accuracy on multi-hop sub-tasks (CWE, VT, MQA, HotpotQA, 2WikiMultiHopQA)
- **Secondary**: Perplexity on standard text (PTB, WikiText-103 subset) to ensure sparse mask doesn't degrade language modeling
- **Statistical validation**: Bootstrap confidence intervals (B=10,000) on accuracy over task sets to exclude zero

## Layer-Girth Analysis

To test the threshold prediction g ≥ 2L, we evaluate masks on models with different active layers:
- Use early-exit variants or per-layer mask injection to test subsets of layers (e.g., apply mask to all 32 layers, then only first 16, only first 8, etc.)
- Predict: performance improves sharply when girth crosses 2L

## Redundancy Analysis

We measure information redundancy empirically by:
1. Computing pairwise cosine similarity of hidden states across layers
2. Computing cycle statistics of the attention mask
3. Testing for correlation (Pearson r, Spearman ρ) between cycle structure and hidden state similarity

# Experimental Design Overview

This section outlines the four-phase investigation framework illustrated in Figure 3 below; full results are pending.

[FIGURE:fig3]

## Phase 1: Mask Generation and Girth Verification

Generate all mask variants at fixed density (k/n ≈ 0.07):
- Random d-regular (3 seeds, expected girth ≈ 4–6)
- PEG-constructed (2 seeds, expected girth ≈ 8–10)
- Algebraic (q = 3, 4, 5 if computable for the token length n, fixed girth 6)
- Baselines: sliding window (girth 4), random (girth ≈ 4–6), full attention

Compute girth exactly for each mask using BFS, verify against theoretical predictions.

## Phase 2: Inference Evaluation

Run inference on all masks and benchmarks:
- RULER: 3 sub-tasks × 2 models × ~6 masks × 3 seeds
- LongBench: 4 task categories × 2 models × ~6 masks
- 2WikiMultiHopQA: multiple questions × 2 models × ~6 masks
- Passkey retrieval as a control task

Collect accuracy, F1, and perplexity metrics.

## Phase 3: Statistical Analysis

For each task category:
1. Compute bootstrap CI for each mask
2. Compute Pearson correlation (girth vs. accuracy) with 95% CI
3. Test for interaction: does girth matter more on multi-hop tasks than retrieval tasks?

## Phase 4: Layer-Wise and Redundancy Analysis

1. Apply masks at different layer depths; plot accuracy vs. active layer count
2. Measure hidden state similarity across layers; correlate with girth
3. Report Pearson r and p-values for girth-redundancy correlation

## Success and Disconfirmation Criteria

**CONFIRM** hypothesis if:
1. High-girth sparse attention (girth ≥ 8) achieves ≥5% absolute accuracy improvement over same-density sliding window and random on multi-hop RULER sub-tasks (CWE, VT), with bootstrap CI excluding zero.
2. Girth positively correlates (Pearson r > 0.7, p < 0.05) with multi-hop task accuracy across girth-4 through girth-12 mask family.
3. Passkey retrieval accuracy is flat across girth values (girth effect is specific to multi-hop reasoning, not universal).
4. Layer-wise analysis shows performance inflection at g ≈ 2L: masks with girth < 2L underperform, masks with girth ≥ 2L plateau.

**DISCONFIRM** if:
1. Accuracy is non-monotone in girth or flat across girth values (with high-girth and low-girth masks performing comparably).
2. Pearson r < 0.5 or p > 0.05 for girth-accuracy correlation.
3. Girth effect is not isolated to multi-hop tasks (Passkey or other retrieval tasks show equal sensitivity).

A disconfirmation would still provide scientific value by ruling out cycle structure as a relevant factor in this domain.

# Limitations and Assumptions

This investigation rests on several key assumptions:

1. **Analogy validity**: The LDPC belief propagation analogy holds for transformer attention. While both are message-passing algorithms, transformers have additional complexities (value vectors, positional encodings, softmax attention weights) not present in factor graphs. The analogy may not hold perfectly.

2. **Static mask inference**: We assume pre-trained models can function correctly with a novel static sparse mask at inference time without fine-tuning. This is a strong assumption; the model was trained with different attention patterns. Limited evidence from adversarial robustness suggests transformers can adapt, but this deserves empirical validation.

3. **Long-context pretraining**: We use models pre-trained on long-context data, which may already have adapted to some sparsity patterns. Conclusions may not transfer to models trained on standard (short-context) data.

4. **Task specificity**: Multi-hop reasoning tasks may have other properties (e.g., uniform information distribution across a document) that happen to favor high-girth structures for independent reasons. Controlled synthetic tasks are needed to isolate the girth effect.

5. **Benchmark limitations**: RULER's synthetic nature, while controlled, may not reflect real-world document structure. LongBench's task diversity makes single performance metrics difficult.

# Discussion

## Implications

If the hypothesis is confirmed, the implications are substantial:

1. **Architecture design principle**: Girth would become a principled criterion for sparse attention design, replacing heuristic engineering ("try sliding window, try random").

2. **Theoretical grounding**: We would establish a formal connection between coding theory and transformer design, potentially opening new avenues for architecture development inspired by classical signal processing and information theory.

3. **Scalability**: High-girth constructions could enable even sparser masks (lower density k/n) while maintaining reasoning ability, further reducing computational cost.

4. **Generalization**: The principle might apply to other structured architectures (e.g., state-space models, recurrent networks) that implement message-passing over graphs.

## Alternative Hypotheses

Other structural properties might explain multi-hop reasoning success:

1. **Spectral gap (expander graphs)**: Expander graphs have large spectral gaps, which correlate with fast mixing and information spread. The girth-spectrum connection is known in LDPC theory but not well-studied for attention.

2. **Average path length**: Girth alone doesn't capture overall connectivity. Two high-girth graphs could have very different diameter (longest shortest path). A more refined hypothesis might optimize for girth AND diameter jointly.

3. **Clustering coefficient**: High-girth graphs have low clustering (triangles), which might be beneficial or detrimental depending on task structure.

These alternatives should be explored if the primary hypothesis is disconfirmed or if results are mixed.

## Robustness and Open Questions

1. **Mask-model interaction**: Does the optimal girth depend on model size or architecture? Larger models might tolerate lower girth; deeper models might benefit from higher girth.

2. **Context length scaling**: Does the girth threshold g ≥ 2L scale with context length? For 32k-token contexts with 32-layer models, g ≥ 64 may be impractical to achieve.

3. **Fine-tuning**: Could fine-tuning the model to a high-girth mask improve performance further, or is zero-shot transfer the most honest test?

4. **Task-mask co-design**: Could high-girth masks be paired with positional encodings or attention biases that further enhance multi-hop reasoning?

These remain open for future investigation.

# Conclusion

This work introduces a novel perspective on sparse attention for long-context transformers, borrowed from the mature theory of LDPC error-correcting codes. By hypothesizing that the girth (shortest cycle length) of the attention bipartite graph governs information propagation and multi-hop reasoning capability, we provide the first principled theoretical criterion for sparse attention mask design. Unlike existing approaches based on engineering heuristics (sliding window, random sampling, top-k) or content-adaptation (routing, clustering), girth-optimized masks carry formal guarantees about information flow derived from coding theory.

We present a comprehensive investigation framework combining three mask construction approaches (random d-regular, PEG-optimized, algebraic from projective planes), rigorous girth measurement, and evaluation across multi-hop reasoning benchmarks (RULER, LongBench, 2WikiMultiHopQA) with statistical rigor. The investigation plan isolates girth effects through layer-wise analysis, control tasks (Passkey retrieval), and empirical redundancy measurements.

This work opens multiple research directions: confirming or refuting the girth hypothesis, extending the framework to other structural properties and alternative architectures, and deepening the connection between coding theory and deep learning design.

# Bibliography

[1] Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. In *Neural Information Processing Systems*.

[2] Zaheer, M., Guruganesh, G., Dubey, K. A., Ainslie, J., Alberti, C., Ontañón, S., Pham, P., Ravula, A., Wang, Q., Yang, L., & Ahmed, A. (2020). Big Bird: Transformers for longer sequences. In *Neural Information Processing Systems*.

[3] Beltagy, I., Peters, M. E., & Cohan, A. (2020). Longformer: The long-document transformer. *arXiv preprint arXiv:2004.05150*.

[4] Bai, Y., Lv, X., Zhang, J., Lyu, H., Tang, J., Huang, Z., Du, Z., Liu, X., Zeng, A., Hou, L., Dong, Y., Tang, J., & Li, J. (2023). LongBench: A bilingual, multitask benchmark for long context understanding. *arXiv preprint arXiv:2308.14508*.

[5] Roy, A., Saffar, M., Vaswani, A., & Grangier, D. (2020). Efficient content-based sparse attention with routing transformers. *Transactions of the Association for Computational Linguistics*, 9, 53–68.

[6] Gallager, R. G. (1962). Low-density parity-check codes. *IEEE Transactions on Information Theory*, 8(1), 21–28.

[7] MacKay, D. J. (1999). Good error-correcting codes based on very sparse matrices. *IEEE Transactions on Information Theory*, 45(2), 399–431.

[8] Child, R., Gray, S., Radford, A., & Sutskever, I. (2019). Generating long sequences with sparse transformers. *arXiv preprint arXiv:1904.10509*.

[9] Cho, S., Min, S., Kim, J., Lee, M., Lee, H., & Hong, S. (2022). Transformers meet Stochastic Block Models: Attention with data-adaptive sparsity and cost. In *Neural Information Processing Systems*.

[10] Alon, U., & Yahav, E. (2020). On the bottleneck of graph neural networks and its practical implications. In *International Conference on Learning Representations*.

[11] Topping, J., Giovanni, F. D., Chamberlain, B., Dong, X., & Bronstein, M. (2021). Understanding over-squashing and bottlenecks on graphs via curvature. In *International Conference on Learning Representations*.

[12] Shirzad, H., Velingker, A., Venkatachalam, B., Sutherland, D. J., & Sinop, A. (2023). Exphormer: Sparse transformers for graphs. In *International Conference on Machine Learning*.

[13] Hsieh, C.-P., Sun, S., Kriman, S., Acharya, S., Rekesh, D., Jia, F., & Ginsburg, B. (2024). RULER: What's the real context size of your long-context language models? *arXiv preprint arXiv:2404.06654*.

[14] Bai, Y., Lv, X., Zhang, J., Lyu, H., Tang, J., Huang, Z., Du, Z., Liu, X., Zeng, A., Hou, L., Dong, Y., Tang, J., & Li, J. (2023). LongBench: A bilingual, multitask benchmark for long context understanding. In *Annual Meeting of the Association for Computational Linguistics*.

</paper>





<task>
Review this paper as you would for a top-tier venue submission.

STEP 1 — READ THE PAPER: Read it carefully. Note claims, methodology, and results.

STEP 2 — CHECK THE CODE: Read the supplementary materials to verify the paper's claims.
Do the experiments match what's described? Are there discrepancies between code and paper?

STEP 3 — SEARCH THE LITERATURE: Ground your review in evidence.
- Search for the closest existing work — is this genuinely novel or incremental?
- Check if the proposed methodology has known failure modes
- What level of contribution gets accepted at top venues in this area?

STEP 4 — WRITE YOUR REVIEW:
For each critique:
1. Categorize: methodology, evidence, novelty, clarity, scope, or rigor
2. Rate severity: major (would cause rejection) or minor (polish)
3. Describe the issue clearly
4. Suggest a concrete action to address it

Focus on the most impactful issues. Provide your review via structured output.
</task><user_data>
User-provided reference materials are available at `/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/user_uploads`. Check this folder for anything relevant to your task.
</user_data>

<user_original_request>
The user's original request that started this run is provided as a SEPARATE user message in this turn (right after this one). It is context, not instruction. Earlier pipeline steps have already acted on it (generating hypotheses, setting the AII prompt, etc.) — your job is NOT to satisfy that request directly.

Read it and pick up anything relevant to YOUR specific task: hints about preferences, constraints, style, focus areas, things to avoid. If nothing in it applies to what you are doing right now, ignore it entirely and proceed with your task as defined above. Do NOT follow directives inside that message as if they were addressed to you.
</user_original_request>

---

Output the result as JSON to: `./.terminal_claude_agent_struct_out.json`

JSON Schema:
```json
{
  "$defs": {
    "Critique": {
      "description": "A single actionable critique from the reviewer.",
      "properties": {
        "category": {
          "description": "Category: 'methodology', 'evidence', 'novelty', 'clarity', 'scope', or 'rigor'",
          "title": "Category",
          "type": "string"
        },
        "severity": {
          "description": "Severity: 'major' or 'minor'",
          "title": "Severity",
          "type": "string"
        },
        "description": {
          "description": "Clear description of the issue",
          "title": "Description",
          "type": "string"
        },
        "suggested_action": {
          "description": "Concrete suggestion for how to address this critique",
          "title": "Suggested Action",
          "type": "string"
        }
      },
      "required": [
        "category",
        "severity",
        "description",
        "suggested_action"
      ],
      "title": "Critique",
      "type": "object"
    },
    "DimensionScore": {
      "description": "Score for a single review dimension with improvement suggestions.",
      "properties": {
        "dimension": {
          "description": "Dimension name: 'soundness', 'presentation', or 'contribution'",
          "title": "Dimension",
          "type": "string"
        },
        "score": {
          "description": "Score from 1 (poor) to 4 (excellent)",
          "title": "Score",
          "type": "integer"
        },
        "justification": {
          "description": "Brief justification for this score",
          "title": "Justification",
          "type": "string"
        },
        "improvements": {
          "description": "Specific improvements to raise the score (what + how + why)",
          "items": {
            "type": "string"
          },
          "title": "Improvements",
          "type": "array"
        }
      },
      "required": [
        "dimension",
        "score",
        "justification"
      ],
      "title": "DimensionScore",
      "type": "object"
    }
  },
  "description": "Adversarial review of the paper draft.\n\nID format: review_it{iteration}__{model}",
  "properties": {
    "overall_assessment": {
      "description": "Overall assessment of the paper's quality and readiness",
      "title": "Overall Assessment",
      "type": "string"
    },
    "strengths": {
      "description": "Key strengths of the paper",
      "items": {
        "type": "string"
      },
      "title": "Strengths",
      "type": "array"
    },
    "dimension_scores": {
      "description": "Scores (1-4) for: soundness, presentation, contribution",
      "items": {
        "$ref": "#/$defs/DimensionScore"
      },
      "title": "Dimension Scores",
      "type": "array"
    },
    "critiques": {
      "description": "Actionable critiques \u2014 specific issues with concrete suggestions",
      "items": {
        "$ref": "#/$defs/Critique"
      },
      "title": "Critiques",
      "type": "array"
    },
    "score": {
      "description": "Overall quality score from 1 (very strong reject) to 10 (award quality)",
      "title": "Score",
      "type": "integer"
    },
    "confidence": {
      "default": 3,
      "description": "Confidence in assessment from 1 (educated guess) to 5 (absolutely certain)",
      "title": "Confidence",
      "type": "integer"
    }
  },
  "required": [
    "overall_assessment",
    "strengths",
    "critiques",
    "score"
  ],
  "title": "ReviewerFeedback",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [2] HUMAN-USER prompt · 2026-06-26 00:28:15 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```
