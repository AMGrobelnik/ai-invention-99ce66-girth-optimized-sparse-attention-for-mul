# gen_full_paper — report_results

> Phase: `gen_paper_repo` · `gen_full_paper`
> Run: `run_Yetsvn0grQOu` — Girth-Optimized Sparse Attention for Multi-Hop Reasoning in Long-Context Transformers
>
> Full, verbatim record of every prompt the AI Inventor pipeline gave this agent — system-user, human-user and skill-input — in the order they landed. Nothing truncated.

## Task: `gen_full_paper` (terminal_claude_agent)

### [1] SYSTEM-USER prompt · 2026-06-26 00:50:06 UTC

````
<research_methodology>
Write like an experienced academic. Reviewers judge both the science and the writing.

- Claims must be proportional to evidence. Choose verbs carefully — "demonstrate," "observe," and "hypothesize" mean different things.
- Every result needs: what was measured, on what data, the numbers, and what they mean.
- Methodology must be specific enough to reproduce. Related work must be organized by theme, not a literature dump.
- State limitations honestly. Avoid both overclaiming and excessive hedging.
</research_methodology>

<system_reminder>
Do not ask follow up questions and do not ask the user anything. Execute all steps independently.
You must follow the todo list provided in each prompt exactly as written.
No placeholders, stubs, or incomplete code — all code must be complete and functional.
</system_reminder>

<process_isolation>
CRITICAL: Multiple pipeline runs may execute simultaneously on this machine. `ps aux | grep method.py` matches ALL runs, not just yours.
- NEVER kill processes by name (`killall`, `pkill -f`, `ps aux | grep ... | xargs kill`). This kills OTHER runs' processes.
- NEVER monitor processes by name (`ps aux | grep method.py`). You will see other runs' processes and get confused.
- ALWAYS use PID-based process management:
  Run: `uv run method.py & PID=$!` or `timeout <seconds> uv run method.py & PID=$!`
  Check: `kill -0 $PID 2>/dev/null && echo "Running" || echo "Ended"`
  Stop: `kill $PID`
  Wait: `wait $PID; echo "Exit code: $?"`
  Monitor: `tail -f logs/run.log & TAIL_PID=$!` then `kill $TAIL_PID` when done
</process_isolation>

<workspace>
Your workspace: `/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/4_gen_paper_repo/_4_assemble_paper/paper/workspace`

CRITICAL: Every file you create, write, or save MUST be inside this workspace directory (subdirectories OK). You MUST NOT write files anywhere outside this path — external paths are READ-ONLY. Use absolute paths for all file operations.

EVERY file write MUST start with `/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/4_gen_paper_repo/_4_assemble_paper/paper/workspace/`:
GOOD: `/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/4_gen_paper_repo/_4_assemble_paper/paper/workspace/file.py`, `/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/4_gen_paper_repo/_4_assemble_paper/paper/workspace/results/out.json`
BAD: `/tmp/file.py`, `~/output.json`, `./file.py`, any path outside the workspace
</workspace>

<task>
Create a publication-ready top-conference LaTeX paper with BibTeX from <paper_text> and <available_figures>, compile to PDF.
</task>

<tool_use>
Maximize parallel tool calls. Parallelize independent operations, only sequentialize dependencies.
- Multiple searches/fetches on different topics → parallel in one turn
- Search then fetch results → sequential (need URLs first)
</tool_use>

<paper_text>
title: >-
  Girth-Optimized Sparse Attention for Multi-Hop Reasoning in Long-Context Transformers
abstract: >-
  Sparse attention mechanisms reduce the quadratic complexity of transformer self-attention, enabling longer context windows.
  However, most existing approaches (sliding window, random sampling, top-k) lack principled design criteria beyond engineering
  convenience. Inspired by low-density parity-check (LDPC) error-correcting codes, we hypothesize that the graph-theoretic
  property of girth—the shortest cycle length in the attention bipartite graph—governs information propagation and multi-hop
  reasoning ability. We conjecture that sparse attention masks with higher girth (fewer short cycles) enable better long-range
  dependency learning than equal-density low-girth masks. We present three complementary approaches to constructing high-girth
  sparse attention masks: random d-regular bipartite graphs, Progressive Edge Growth (PEG) optimization, and algebraic constructions
  from finite projective planes. We provide rigorous girth measurement methodology and outline a comprehensive evaluation
  framework across multi-hop reasoning benchmarks (RULER, LongBench, 2WikiMultiHopQA) with statistical validation. Crucially,
  we acknowledge that this is an empirical conjecture inspired by LDPC theory but not a formal consequence of it—transformer
  attention differs fundamentally from belief propagation due to global softmax normalization, residual connections, and value
  projections. Our experimental design combines zero-shot inference transfer on pretrained models with controlled fine-tuning
  experiments to isolate causal girth effects from distribution shift. This work represents the first principled synthesis
  of coding-theoretic insights and sparse attention design, opening new dimensions for architecture optimization grounded
  in graph structure theory.
paper_text: |
  # Introduction

  ## The Problem: Scaling Transformer Attention

  The transformer architecture has become dominant for sequence modeling across domains, yet attention remains fundamentally limited by quadratic complexity. Standard self-attention computes pairwise interactions between all O(n²) token pairs, making sequence lengths beyond a few thousand computationally infeasible. While recent advances in long-context pretraining have demonstrated practical 32k–128k token capabilities on hardware-accelerated systems [1], this comes at substantial computational and memory cost, limiting accessibility and real-time applications.

  Sparse attention—constraining each token to attend to only a small subset of keys—naturally reduces complexity to O(n·d) where d is the attention degree. This makes even longer contexts tractable. Yet sparsity introduces a new risk: by disconnecting token pairs, sparse patterns may break critical long-range dependencies, particularly those requiring multi-hop reasoning (synthesizing information across multiple distant locations in sequence).

  ## Why Long-Range Reasoning Matters

  Multi-hop reasoning tasks are increasingly important for real-world language applications: legal document analysis across sections, scientific literature synthesis, multi-document question answering, and complex reasoning over structured text. Preliminary evidence suggests shallow transformers and standard sparse patterns struggle with these tasks over extended contexts [12, 13]. Understanding which sparse attention structures support effective long-range information flow is therefore both scientifically interesting and practically impactful.

  ## Why Existing Approaches Fall Short

  Contemporary sparse attention designs fall into three families:

  **Geometric patterns** (sliding window [8], strided [7], dilated) are simple to implement but create dense local connectivity with many short cycles. A sliding window where token i attends to i±w neighbors creates 4-cycles (A→B→C→A within 2 layers), causing information to recirculate.

  **Random sampling** (BigBird [2], random d-regular) avoids systematic structure but achieves girth only probabilistically, with expected shortest cycles around 4–6 hops.

  **Content-adaptive routing** (Routing Transformer [5], H2O [14], StreamingLLM [11]) dynamically selects keys based on query-key similarity, but lacks principled guarantees about resulting attention graph structure.

  None of these approaches explicitly optimize for the structural property that determines whether information propagates or cycles: the graph's **girth** (shortest cycle length). Girth is fundamental because it quantifies "local tree-likeness"—whether a graph's neighborhood looks like a tree (no cycles) or is tightly coupled (many short cycles).

  ## Key Insight: The LDPC Analogy

  Low-density parity-check (LDPC) error-correcting codes solve an analogous problem in information theory. LDPC decoders use Tanner graphs (bipartite graphs relating variable nodes to check nodes) with carefully engineered large girth to enable reliable iterative belief propagation (BP) decoding [15, 16]. The theoretical guarantee is powerful: if a Tanner graph has girth g, then T iterations of BP on it are *statistically independent* for any node whose radius-T neighborhood is tree-like (which holds when g > 2T). No message cycles back on itself within T rounds, preventing correlated/inflated confidence estimates.

  Transformers implement exactly this message-passing pattern: each layer is one round of message passing on the bipartite query-key graph. With L layers total, BP would require girth > 2L. However—and this is crucial—transformers differ fundamentally from LDPC BP in three ways:

  1. **Softmax normalization is globally coupled**: in BP, variable-to-check messages are independent products; in attention, softmax normalization couples all key contributions
  2. **Residual connections create bypass paths**: information flows outside the attention graph via residual pathways
  3. **Value projections mix information non-linearly**: value vectors transform attended information in ways factor graphs do not

  Because of these differences, the girth hypothesis is an *empirical conjecture* inspired by LDPC theory, not a formal mathematical consequence. The intuition, however, remains appealing: low-girth masks (girth 4–6) allow information to recirculate to the same tokens within 2–3 layers, wasting representational capacity on redundant context. Higher-girth masks force propagation to genuinely new tokens, potentially supporting better long-range reasoning.

  ## Contributions

  This paper makes the following contributions:

  1. **Principled sparse attention design framework**: We introduce girth-optimization as a criterion for sparse attention mask construction, replacing engineering heuristics with a graph-theoretic principle inspired by error-correcting code design.

  2. **Three construction methods**: We present algorithms for generating high-girth sparse attention masks: (a) random d-regular bipartite graphs (baseline), (b) Progressive Edge Growth (PEG) greedy optimization, and (c) algebraic constructions from finite projective planes (explicit, girth-6 guaranteed).

  3. **Girth measurement and scaling analysis**: We provide efficient algorithms for exact girth computation and analyze the Moore bound, explicitly quantifying why the LDPC design target girth ≥ 2L (64 for 32-layer models at practical densities) is physically impossible. We narrow the testable claim to girth 6–10 vs girth 4.

  4. **Comprehensive evaluation framework**: We outline a rigorous four-phase investigation combining girth verification, inference evaluation on RULER and LongBench benchmarks, statistical analysis with bootstrap confidence intervals, and layer-wise analysis. Crucially, we separate zero-shot transfer experiments (methodologically confounded by distribution shift) from fine-tuned comparisons (causally isolating girth effects).

  5. **Honest methodological accounting**: We explicitly address limitations of the inference-time mask substitution approach, detail the formal gaps between LDPC theory and transformer attention, and propose controlled fine-tuning as the primary evidence path.

  This work represents a principled attempt to connect mature coding-theoretic insights with transformer architecture design, while maintaining rigorous epistemic standards about what can and cannot be concluded from analogies across domains.

  [FIGURE:fig1]

  # Related Work

  ## Sparse Attention Mechanisms

  BigBird [2] combines sliding window, random, and global token attention into a single mask, proving the combined pattern is Turing complete—guaranteeing expressiveness. However, BigBird's analysis focuses on computational capacity rather than information propagation structure. The sliding-window component creates many 4-cycles; BigBird addresses this through aggregation rather than structural optimization.

  Longformer [3] extends sliding-window attention with task-specific global token routing, providing a hybrid approach but without principled design criteria for which patterns should dominate.

  Sparse Transformers [7] use strided and dilated factorized patterns for efficient long-sequence generation. While effective, these patterns have short cycles and lack girth optimization.

  Routing Transformer [5] and Stochastic Block Model Transformers [19] use content-adaptive clustering to dynamically select attention pairs. These approaches are orthogonal to girth optimization—high-girth principles could potentially enhance content-adaptive methods by structuring their dynamic patterns.

  ## Efficient Long-Context Attention

  FlashAttention [9] and FlashAttention-2 [9] optimize the hardware efficiency of exact full attention through IO-aware computation, not structural sparsity. FlashAttention enables longer full-attention contexts on modern hardware but does not address the fundamental quadratic scaling.

  StreamingLLM [11] observes that certain "attention sink" tokens (e.g., special tokens) disproportionately receive attention and proposes keeping only recent tokens plus sinks in cache. This is an empirical pattern exploitation rather than a principled attention graph design.

  H2O (Heavy-Hitter Oracle) [14] dynamically prunes the KV cache by retaining heavy-hitter tokens—those with highest cumulative attention. Like StreamingLLM, this is data-adaptive pruning rather than static structural design.

  LongLoRA [10] introduces Shifted Sparse Attention (S²-Attn), a practical sparse pattern combining local and global attention, achieving strong results through fine-tuning. S²-Attn is an important baseline but, like BigBird, is engineered for practical performance rather than principled graph-structure design.

  ## Graph Structure and Information Flow

  Over-squashing in graph neural networks [4, 18] demonstrates that graph topology limits information flow in multi-layer message-passing networks. When exponentially growing neighborhoods must be compressed through narrow cuts, information "bottlenecks." The dual phenomenon—information recirculation due to short cycles—is the focus of this work. Girth optimization directly addresses this: high-girth graphs expand neighborhoods gradually, preventing both bottlenecks and redundant recirculation.

  ## Error-Correcting Codes and Belief Propagation

  LDPC codes (Gallager [15], MacKay [16]) are defined by sparse bipartite Tanner graphs with large girth. Belief propagation decoding on girth-g graphs exhibits tree-like behavior for T < g/2 iterations, enabling reliable decoding. The Moore bound establishes that maximum girth for d-regular bipartite graphs on n nodes is approximately 2log_d(n). Constructions achieving near-Moore girth (PEG, algebraic from projective planes) are well-studied in coding theory.

  This work imports LDPC design principles directly to attention mask optimization, to our knowledge the first such application.

  ## Alternative Architectures

  State-space models like Mamba [20] offer an alternative to attention-based transformers for long-context modeling, using recurrent-like O(n) computation. While promising, Mamba and related methods are a separate research direction; our focus is on principled improvements to attention structure when sparse attention is chosen.

  ## Related Graph-Theoretic Properties

  Expander graphs—sparse graphs with large spectral gap—have been applied to graph transformers (Exphormer [17]). Expanders and high-girth graphs are related but distinct properties. Exphormer targets graph-structured inputs; our work applies girth optimization to sequence transformers without input graph structure, focusing on cycle length as the explicit optimization criterion.

  Other graph properties (diameter, average path length, clustering coefficient) could be relevant but are secondary to girth for isolating information recirculation effects.

  # Methods

  ## Attention as Bipartite Graphs

  We model sparse attention as a bipartite graph G = (Q ∪ K, E) where Q is the query token set, K is the key token set, and edge (q_i, k_j) represents attention from query i to key j. Each layer's attention computation is one round of message passing on this graph.

  For symmetric attention (common in bidirectional encoders), we can equivalently define a single token set V = {1, ..., n} with undirected edges. For causal attention (autoregressive decoders), we use directed acyclic graphs with causality constraints. This work focuses on bidirectional attention; we discuss causal variants in Limitations.

  ## Girth: Definition and Computation

  The girth g of a graph is the length (edge count) of its shortest cycle. For bipartite graphs, girth is always even (minimum 4). We compute girth exactly using breadth-first search from each node, tracking shortest cycles. For sparse graphs (m = O(n)), this is tractable: O(n(n+m)) worst-case, O(n² d) for d-regular graphs.

  For large graphs where exact computation is expensive, we approximate using random-walk methods or compute girth only on sampled node subsets.

  ## Mask Construction Approaches

  ### Approach 1: Random d-regular Bipartite Graphs

  Randomly sample a d-regular bipartite graph where each query attends to exactly d keys and each key is attended by exactly d queries. Expected girth is O(log n) for fixed d [16], providing a low-girth baseline.

  **Algorithm**: Use the configuration model [21] to uniformly sample a random d-regular bipartite graph.

  ### Approach 2: Progressive Edge Growth (PEG)

  PEG greedily maximizes local girth by adding edges one at a time, connecting nodes whose current shortest path is longest [22].

  **Algorithm**:
  ```
  Initialize empty graph G with n query and n key nodes
  For each query node q:
    For d iterations:
      Find key k that maximizes shortest-path distance to q
      Add edge (q, k) if it doesn't create a short cycle
      Update shortest-path distances
  ```

  PEG produces near-optimal (near-Moore-bound) girth empirically, at O(n²d²) cost.

  ### Approach 3: Algebraic Constructions from Finite Projective Planes

  Finite projective planes over GF(q) (Galois field of order q) have incidence graphs with girth exactly 6 [23]. For q = 2, 3, 4, ..., these yield explicit, efficient constructions.

  **Construction**: A projective plane of order q has q² + q + 1 points and lines. The bipartite incidence graph (points on one side, lines on the other) has:
  - **Girth**: exactly 6 (no 4-cycles or shorter)
  - **Regularity**: d = q + 1 (each point on q+1 lines; each line contains q+1 points)
  - **Nodes**: 2(q² + q + 1)
  - **Edges**: (q+1)²(q²+q+1)/2

  For q = 3: 13 points + 13 lines, degree 4, girth exactly 6.
  For q = 4: 21 points + 21 lines, degree 5, girth exactly 6.

  ## Baseline Masks

  **Sliding window**: Each token attends to w neighbors on each side. Creates many 4-cycles.
  **Random sparse**: Uniform random d-regular graph, expected girth ~4–6.
  **Full attention**: Complete bipartite graph; computational upper bound.

  ## Experimental Design

  ### Phase 1: Mask Generation and Girth Verification

  Generate all mask variants at fixed density k/n ≈ 0.05–0.10:
  - Random d-regular (3 random seeds, expected girth 4–6)
  - PEG-optimized (2 seeds, expected girth 8–10)
  - Algebraic (q=3, 4, 5, fixed girth 6)
  - Baselines: sliding window, random, full attention

  Compute exact girth for each using BFS; verify against theoretical predictions.

  ### Phase 2A: Zero-Shot Inference Evaluation (Secondary Analysis)

  Apply masks as static attention overrides to pretrained LLMs (Llama-3-8B-Instruct, Mistral-7B-Instruct) without fine-tuning. This tests robustness but conflates girth effects with distribution shift (models were trained with different attention patterns).

  **Benchmarks**:
  - **RULER** [12]: Counting with Errors (CWE), Varying Tokens (VT), Passkey Retrieval (needle-in-haystack baseline)
  - **LongBench** [13]: Multi-Document QA, HotpotQA
  - **2WikiMultiHopQA**: Natural multi-hop questions

  **Metrics**: Accuracy with bootstrap CI (B=10,000), perplexity on standard language modeling (PTB, WikiText-103 subset).

  ### Phase 2B: Fine-Tuned Comparison (Primary Analysis)

  Continuously pretrain (or fine-tune) smaller models on long-context datasets using each mask type, then evaluate. This isolates causal girth effects by eliminating distribution shift. Alternatively, train small models from scratch with each mask to fully isolate structural effects.

  **Key methodological point**: Because pretrained LLMs saw full or specific attention during training, applying a novel sparse mask at inference tests distribution-shift robustness, not whether high-girth masks are fundamentally better for learning long-range dependencies. Fine-tuned comparisons are methodologically sound; zero-shot transfer is explanatory but not causal evidence.

  ### Phase 3: Statistical Analysis

  For each task category:
  1. Compute bootstrap CI for each mask
  2. Compute Pearson correlation (girth vs. accuracy) with 95% CI
  3. Test task-specificity: do girth effects appear on multi-hop tasks but not on Passkey retrieval?

  ### Phase 4: Layer-Wise and Redundancy Analysis

  1. **Threshold testing**: Evaluate masks on models with different numbers of active layers (using early-exit or per-layer mask injection). Predict performance inflection when girth crosses 2L.
  2. **Information redundancy**: Compute pairwise cosine similarity of hidden states across layers; correlate with cycle statistics of attention mask.
  3. Report Pearson r and p-values for girth-redundancy correlation.

  ## Success and Disconfirmation Criteria

  **CONFIRM** hypothesis if:
  1. Fine-tuned high-girth masks (girth ≥ 8) achieve ≥5% absolute accuracy improvement over same-density low-girth on multi-hop RULER sub-tasks (CWE, VT), with bootstrap CI excluding zero.
  2. Girth positively correlates (Pearson r > 0.7, p < 0.05) with multi-hop accuracy across girth 4–12 mask family.
  3. Passkey retrieval shows flat accuracy across girth (girth effect is task-specific).
  4. Layer-wise analysis shows performance inflection at g ≈ 2L (though note: exact g ≥ 2L may be unachievable; even partial girth benefits would support the hypothesis).

  **DISCONFIRM** if:
  1. Accuracy is non-monotone or flat in girth; high-girth and low-girth masks perform comparably despite same density.
  2. Pearson r < 0.5 or p > 0.05 for girth-accuracy correlation.
  3. Girth effects are not task-specific (appear equally on Passkey and multi-hop).

  Disconfirmation would still provide scientific value by ruling out cycle structure as a relevant factor.

  # Experimental Design and Limitations

  ## The Moore Bound Issue

  A central limitation emerges from the Moore bound. For d-regular bipartite graphs on n nodes, maximum girth is approximately 2log_d(n). For n = 32,000 (typical long context) and d ≈ 8–16 (practical sparsity 0.025–0.05%), max girth ≈ 2·log_16(32k) ≈ 7.5. This means girth ≥ 2L = 64 (for L=32 layers) is *physically impossible* at practical densities.

  The revised hypothesis abandons this impossible threshold and instead tests whether achievable girth (6–10) provides measurable benefits over low girth (4), even though it falls far short of the theoretical 2L ideal.

  ## Inference-Time Mask Substitution Confound

  Pretrained LLMs were trained with full or specific sparse attention patterns. Applying a different sparse mask at inference time tests the model's robustness to attention pattern perturbation, not whether high-girth structures are fundamentally better for learning. Any performance difference could reflect mask familiarity rather than girth effects.

  **Mitigation**: Zero-shot transfer is a secondary exploratory analysis only. Primary evidence comes from fine-tuned models, where each mask type is seen during training, eliminating distribution shift.

  ## Other Assumptions

  1. **Analogy validity**: The LDPC girth principle holds approximately for transformers despite softmax coupling, residuals, and value projections. This is unproven and may not hold fully.
  2. **Task sensitivity**: Multi-hop reasoning tasks are specifically sensitive to girth, while simple retrieval is not. This is plausible but unverified.
  3. **Static mask sufficiency**: Fixed attention patterns can be effective without content adaptation. Some tasks may require dynamic routing that no static pattern matches.
  4. **Causal vs. bidirectional**: This work focuses on bidirectional attention. Causal attention (autoregressive generation) composes sparse masks with causal masking in complex ways; girth analysis of directed graphs differs.

  # Perspectives on Related Design Space

  ## Spectral Properties vs. Cycle Structure

  Expander graphs (large spectral gap) and high-girth graphs both enable good connectivity. However, they optimize different properties: expanders minimize bottlenecks (over-squashing), while high-girth graphs prevent redundant recirculation. Both could be relevant—a girth-optimized construction that also has good spectral properties would be ideal.

  ## Content-Adaptive vs. Structural Optimization

  Our approach is deterministic and structural. It is complementary to content-adaptive methods (routing, H2O, StreamingLLM): the best-of-both might combine high-girth structure with learned routing on top.

  ## Dense Subgraph Girth

  For very deep models (L >> 32), achieving global girth ≥ 2L may remain infeasible. A refined hypothesis: perhaps *local* girth within neighborhoods suffices, or perhaps sub-graph girth in early layers is sufficient. These remain open questions.

  # Discussion

  ## Significance

  If confirmed, the girth hypothesis would provide the first principled (as opposed to heuristic) design criterion for sparse attention, grounded in mature graph-theoretic theory. This could:
  1. Guide architecture design for long-context transformers
  2. Suggest the girth-aware construction of efficient fine-tuning masks
  3. Open new avenues for cross-domain inspiration (coding theory → deep learning)
  4. Help explain why shallow models struggle with multi-hop reasoning: their attention graphs may be forced into low-girth regimes by parameter constraints

  ## Limitations Specific to This Work

  Beyond the general assumptions above, specific limitations:
  1. Masks are static. Learned or data-adaptive high-girth masks might outperform fixed designs.
  2. Finite projective planes exist for prime-power q, limiting flexibility in choosing degree and graph size. Other girth-6+ constructions (Cayley graphs, algebraic families) could expand the toolkit.
  3. Girth measurement for graphs with billions of nodes (very long contexts) remains computationally expensive; scalability is unclear.
  4. Our evaluation targets English-language tasks on popular benchmarks; cross-lingual and specialized domain performance is unknown.

  ## Open Questions

  1. **Girth-spectral interaction**: Do girth and spectral gap need to be jointly optimized, or does girth alone suffice?
  2. **Model size interaction**: Does optimal girth scale with model size? Larger models might tolerate lower girth.
  3. **Fine-tuning trajectory**: How quickly do fine-tuned models learn to exploit high-girth structure? Are there critical early phases?
  4. **Hybrid approaches**: Can girth-optimized structure be combined with learned routing for further gains?
  5. **Theoretical tightness**: Can we prove any approximate version of the LDPC independence property for transformer attention with softmax?

  # Conclusion

  This work introduces a novel perspective on sparse attention for long-context transformers, borrowing from the mature theory of error-correcting codes. The central hypothesis—that bipartite attention graph girth governs multi-hop reasoning capability—is an empirical conjecture inspired by LDPC theory rather than a formal consequence, reflecting honest accounting of the differences between belief propagation and transformer attention.

  We present three construction algorithms for high-girth masks (random d-regular, PEG-optimized, algebraic), rigorous girth measurement methods, and a comprehensive evaluation framework combining girth verification, inference evaluation, fine-tuned comparisons, and statistical rigor. Crucially, we acknowledge fundamental scaling limits: the ideal LDPC threshold girth ≥ 2L is physically unachievable at practical densities for deep models, motivating a narrower empirical claim (girth 6–10 vs. 4).

  The investigation is designed to confirm or refute the hypothesis while maintaining methodological rigor. We separate confounded zero-shot transfer experiments from causally sound fine-tuned comparisons, explicitly address the LDPC analogy gaps, and provide success/disconfirmation criteria that would yield scientific insight either way.

  This work opens multiple research directions: testing the hypothesis empirically, exploring joint girth-spectral optimization, combining structural girth design with learned content-adaptive routing, and deepening theoretical connections between coding theory and deep learning architecture design.

  # References

  [1] Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. In Neural Information Processing Systems.

  [2] Zaheer, M., Guruganesh, G., Dubey, K. A., Ainslie, J., Alberti, C., Ontañón, S., Pham, P., Ravula, A., Wang, Q., Yang, L., & Ahmed, A. (2020). Big Bird: Transformers for longer sequences. In Neural Information Processing Systems.

  [3] Beltagy, I., Peters, M. E., & Cohan, A. (2020). Longformer: The long-document transformer. arXiv preprint arXiv:2004.05150.

  [4] Alon, U., & Yahav, E. (2020). On the bottleneck of graph neural networks and its practical implications. In International Conference on Learning Representations.

  [5] Roy, A., Saffar, M., Vaswani, A., & Grangier, D. (2021). Efficient content-based sparse attention with routing transformers. Transactions of the Association for Computational Linguistics, 9, 53–68.

  [6] Cho, S., Min, S., Kim, J., Lee, M., Lee, H., & Hong, S. (2022). Transformers meet Stochastic Block Models: Attention with data-adaptive sparsity and cost. In Neural Information Processing Systems.

  [7] Child, R., Gray, S., Radford, A., & Sutskever, I. (2019). Generating long sequences with sparse transformers. arXiv preprint arXiv:1904.10509.

  [8] Jaszczur, S., Chowdhery, A., Mohiuddin, A., Kaiser, Ł., Gajewski, W., Michalewski, H., & Kanerva, J. (2021). Sparse is enough in scaling transformers. In Neural Information Processing Systems.

  [9] Dao, T., Fu, D. Y., Ermon, S., Rudra, A., & Ré, C. (2022). FlashAttention: Fast and memory-efficient exact attention with IO-awareness. In Neural Information Processing Systems.

  [10] Chen, Y., Qian, S., Tang, H., Lai, X., Liu, Z., Han, S., & Jia, Y. (2023). LongLoRA: Efficient fine-tuning of long-context large language models. In International Conference on Learning Representations.

  [11] Xiao, G., Tian, Y., Chen, B., Han, S., & Lewis, M. (2023). Efficient streaming language models with attention sinks. In International Conference on Learning Representations.

  [12] Hsieh, C.-P., Sun, S., Kriman, S., Acharya, S., Rekesh, D., Jia, F., & Ginsburg, B. (2024). RULER: What's the real context size of your long-context language models? arXiv preprint arXiv:2404.06654.

  [13] Bai, Y., Lv, X., Zhang, J., Lyu, H., Tang, J., Huang, Z., Du, Z., Liu, X., Zeng, A., Hou, L., Dong, Y., Tang, J., & Li, J. (2023). LongBench: A bilingual, multitask benchmark for long context understanding. In Annual Meeting of the Association for Computational Linguistics.

  [14] Zhang, Z., Sheng, Y., Zhou, T., Chen, T., Zheng, L., Cai, R., Song, Z., Tian, Y., Ré, C., Barrett, C. W., Wang, Z., & Chen, B. (2023). H2O: Heavy-Hitter Oracle for efficient generative inference of large language models. In Neural Information Processing Systems.

  [15] Gallager, R. G. (1962). Low-density parity-check codes. IEEE Transactions on Information Theory, 8(1), 21–28.

  [16] MacKay, D. J. (1999). Good error-correcting codes based on very sparse matrices. IEEE Transactions on Information Theory, 45(2), 399–431.

  [17] Shirzad, H., Velingker, A., Venkatachalam, B., Sutherland, D. J., & Sinop, A. (2023). Exphormer: Sparse transformers for graphs. In International Conference on Machine Learning.

  [18] Topping, J., Di Giovanni, F., Chamberlain, B., Dong, X., & Bronstein, M. (2021). Understanding over-squashing and bottlenecks on graphs via curvature. In International Conference on Learning Representations.

  [19] Cho, S., Min, S., Kim, J., Lee, M., Lee, H., & Hong, S. (2022). Transformers meet Stochastic Block Models: Attention with data-adaptive sparsity and cost. In Neural Information Processing Systems.

  [20] Gu, A., Goel, K., & Re, C. (2022). Efficiently modeling long sequences with structured state spaces. In International Conference on Learning Representations.

  [21] Molloy, M., & Reed, B. (1995). A critical point for random graphs with a given degree sequence. Random Structures & Algorithms, 6(2-3), 161–180.

  [22] Fossorier, M. P., Mihaljevic, M., & Imai, H. (2001). Reduced complexity iterative decoding of low-density parity check codes based on belief propagation. IEEE Transactions on Communications, 50(2), 305–318.

  [23] Colbourn, C. J., & Dinitz, J. H. (Eds.). (2006). Handbook of Combinatorial Designs (2nd ed.). CRC Press.
summary: >-
  This paper introduces girth-optimized sparse attention for long-context transformers, importing graph-theoretic principles
  from LDPC error-correcting codes. We hypothesize that the shortest cycle length (girth) in the attention bipartite graph
  governs multi-hop reasoning: masks with higher girth enable information to propagate to new tokens rather than recirculate.
  We present three mask construction methods (random d-regular, Progressive Edge Growth, algebraic projective-plane constructions),
  rigorous girth measurement algorithms, and a four-phase evaluation framework. Critically, we acknowledge that this is an
  empirical conjecture (transformer attention differs from belief propagation due to softmax, residuals, value projections),
  that the theoretical target girth ≥ 2L is unachievable at practical densities (Moore bound), and that zero-shot inference
  testing conflates girth effects with distribution shift. Our primary evidence path uses fine-tuned model comparisons to
  isolate causal girth effects. This work connects coding theory and attention design with methodological honesty about theoretical
  gaps and experimental confounds.
</paper_text>

<available_figures>
No figures available.
</available_figures>

<figure_requirements>
CRITICAL: Include ALL figures from <available_figures>. No exceptions.

- Every figure MUST use \includegraphics{figures/filename.jpg}
- Do NOT skip, convert to tables, or describe without inserting
- Each needs: \begin{figure*|figure}[placement], \includegraphics, \caption, \label, \end{...} — pick env + placement by the figure's `aspect_ratio` field (see PLACEMENT below). Constrain every \includegraphics with `width=\linewidth,height=0.4\textheight,keepaspectratio` (single-column) or `width=\textwidth,height=0.45\textheight,keepaspectratio` (figure*). Use exactly these option keys — `max height=` is NOT valid LaTeX
- Use the `caption` field from each figure for \caption{...} — do NOT invent new captions
- Place figures where their [FIGURE:fig_id] markers appear in paper_text
- VERIFICATION: paper.tex MUST have exact same number of \includegraphics as <available_figures>
- Do NOT generate new figure images (no matplotlib, no PIL, no image generation). Use ONLY the pre-generated figures from <available_figures>. They were already created by a previous pipeline step.

PLACEMENT BY ASPECT RATIO (use the `aspect_ratio` field on each figure):
- `21:9` (architecture diagrams / hero figures): \begin{figure*}[!t] (full two-column width, top of page). The hero architecture diagram should appear EARLY in the paper — typically at the top of page 2. Marker placement in paper_text already determines this; preserve it.
- `16:9` (comparisons, multi-panel results): \begin{figure*}[!t] for full-width or \begin{figure}[!htbp] for single-column.
- `4:3` / `1:1` / `3:2` / `3:4` / `9:16`: \begin{figure}[!htbp] (single-column).
</figure_requirements>

<artifact_links>
The paper_text contains \footnote{Code: \url{...}} references linking to artifact source code
on GitHub. Include \usepackage{hyperref} and \usepackage{url}.
Preserve these exactly as-is — do not remove, rewrite, or convert them to plain text.
The URLs will not resolve yet (the repo is deployed after compilation) — do NOT try to verify or fix them.
</artifact_links>

<headings>
NEVER use inline math (``$...$``) inside ``\section{...}`` / ``\subsection{...}`` / ``\subsubsection{...}`` arguments — hyperref's bookmark builder errors out (``Token not allowed in a PDF string``) and the PDF outline breaks. If a section heading needs a math-looking term, use the text equivalent (``d star`` not ``$d^*$``, ``alpha-equivalent`` not ``$\alpha$-equivalent``) or wrap it in ``\texorpdfstring{$math$}{plain}``. Inline math inside body paragraphs is fine.
</headings>

FIRST, add ALL of these to your todo list using your task/todo-tracking tool:

CRITICAL: Todo content must be copied exactly as is written here, with NO CHANGES. These todos are intentionally detailed so that another LLM could read each one without any external context and understand exactly what it has to do.

<todos>
TODO 1. Read and STRICTLY follow these skills: aii-paper-to-latex, aii-semscholar-bib.
TODO 2. Review <paper_text> and <available_figures>. Copy all figure images into ./figures/ in your workspace. Count figures — MUST include every one. Plan placements per section. Build `./references.bib` via aii_semscholar_bib__fetch — collect DOIs/ArXiv IDs from <paper_text> and batch-fetch all BibTeX in one call. Do NOT fabricate entries.
TODO 3. Create `./paper.tex` per aii-paper-to-latex skill's setup, write ALL sections, insert ALL figures from <available_figures>, include `./references.bib` via \bibliography. Compile to PDF per skill's process. Fix errors.
TODO 4. CRITICAL VERIFICATION: Run `grep -c 'includegraphics' paper.tex`, confirm count equals figures in <available_figures>. If not, add missing figures. Verify `./paper.pdf` was created.
TODO 5. VISUAL REVIEW: Write Python script to convert EVERY page of paper.pdf to PNG at 150 DPI (use pdf2image or pymupdf). Then read ALL page screenshots — each page image costs ~1,600 tokens so a 15-page paper is only ~24K tokens. You MUST read every page. The ONLY exception is if all page images would not fit in your remaining context — in that case, read as many as fit and state which pages you are skipping and why. Check every page for layout issues, overlapping figures, cut-off text, bad spacing, formatting problems. Fix issues and recompile.
TODO 6. FINAL READ: Check page count (`pdfinfo paper.pdf` or pymupdf). Read entire paper.pdf — check for missing sections, unclear explanations, inconsistencies, typos. Fix and recompile. The ONLY exception is if all pages would not fit in your remaining context — in that case, read as many pages as fit and state which pages you are skipping and why.
</todos>

---

Output the result as JSON to: `./.terminal_claude_agent_struct_out.json`

JSON Schema:
```json
{
  "$defs": {
    "FullPaperExpectedFiles": {
      "description": "All expected output files from full paper generation.",
      "properties": {
        "paper_tex_path": {
          "description": "Path to LaTeX source file. Example: 'paper.tex'",
          "title": "Paper Tex Path",
          "type": "string"
        },
        "paper_pdf_path": {
          "description": "Path to compiled PDF. Example: 'paper.pdf'",
          "title": "Paper Pdf Path",
          "type": "string"
        },
        "references_bib_path": {
          "description": "Path to BibTeX bibliography file. Example: 'references.bib'",
          "title": "References Bib Path",
          "type": "string"
        },
        "figure_paths": {
          "description": "Paths to all figure image files. Example: ['figures/fig1_v0.jpg', 'figures/fig2_v0.jpg']",
          "items": {
            "type": "string"
          },
          "title": "Figure Paths",
          "type": "array"
        }
      },
      "required": [
        "paper_tex_path",
        "paper_pdf_path",
        "references_bib_path",
        "figure_paths"
      ],
      "title": "FullPaperExpectedFiles",
      "type": "object"
    }
  },
  "description": "Full paper \u2014 structured output from paper generation.",
  "properties": {
    "title": {
      "description": "Paper title in plain, everyday language \u2014 short and jargon-free so a non-expert grasps it at a glance. Aim for about 4-8 words (~40 characters).",
      "maxLength": 90,
      "minLength": 12,
      "title": "Title",
      "type": "string"
    },
    "summary": {
      "description": "Brief summary of the generated paper: sections written, figures included, compilation status",
      "maxLength": 5000,
      "minLength": 500,
      "title": "Summary",
      "type": "string"
    },
    "out_expected_files": {
      "$ref": "#/$defs/FullPaperExpectedFiles",
      "description": "All output files you created. Must include paper.tex, paper.pdf, references.bib, and paths to all figure files."
    }
  },
  "required": [
    "title",
    "summary",
    "out_expected_files"
  ],
  "title": "FullPaper",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [2] HUMAN-USER prompt · 2026-06-26 00:50:06 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```

### [3] SKILL-INPUT — aii-paper-to-latex · 2026-06-26 00:50:08 UTC

The agent loaded the **aii-paper-to-latex** skill; its `SKILL.md` (the instructions injected into the agent's context) follows verbatim.

````
---
name: aii-paper-to-latex
description: LaTeX paper assembly and compilation. Covers document setup, figure inclusion from pre-generated JPEGs, compilation process, and output files. Use when assembling a paper from pre-written text and pre-generated figures into a compiled PDF.
---

## LaTeX Paper Assembly

Assembles a research paper from paper text, pre-generated figure JPEGs, and bibliography into a compiled PDF.

### Document Setup

```latex
\documentclass[11pt,letterpaper]{article}
\usepackage{graphicx, geometry, amsmath, hyperref, natbib, booktabs, xcolor, listings}
\geometry{margin=1in}
\hypersetup{colorlinks=true, linkcolor=black, citecolor=black, urlcolor=black}
```

### Figure Inclusion

CRITICAL: Include ALL figures. Every figure MUST appear in the paper.

```latex
\begin{figure}[!htbp]
  \centering
  \includegraphics[width=0.92\textwidth,keepaspectratio]{figures/filename.jpg}
  \caption{Descriptive caption.}
  \label{fig:label}
\end{figure}
```

Rules:
- ALWAYS use `[!htbp]` float placement (NOT `[t]` or `[h]` alone)
- ALWAYS constrain with `width` and `keepaspectratio` to prevent page takeover
- Every figure needs `\caption`, `\label`, and a `\ref` in the text
- Do NOT convert figures to tables or describe them without inserting the image
- Do NOT skip any figures

### Compilation Process

Run each command separately (do NOT chain with `&&` — pdflatex often exits non-zero on warnings, which would skip bibtex and leave citations as `??`):

```bash
pdflatex -interaction=nonstopmode paper.tex
bibtex paper
pdflatex -interaction=nonstopmode paper.tex
pdflatex -interaction=nonstopmode paper.tex
```

All four commands are required. Skipping bibtex causes `??` in all citations.
Fix any errors between runs. Verify `./paper.pdf` was created.

### Output Files

- `./paper.tex` — LaTeX source
- `./references.bib` — bibliography file
- `./paper.pdf` — compiled PDF
- `./figures/*.jpg` — all figure images (pre-generated, copied into workspace)
````

### [4] SKILL-INPUT — aii-semscholar-bib · 2026-06-26 00:50:13 UTC

The agent loaded the **aii-semscholar-bib** skill; its `SKILL.md` (the instructions injected into the agent's context) follows verbatim.

````
---
name: aii-semscholar-bib
description: Build bibliographies using Semantic Scholar. Batch-fetch BibTeX for papers by DOI, ArXiv ID, or title. Use when writing papers, generating reference lists, or building .bib files.
---

## Tool: `aii_semscholar_bib__fetch`

Batch-fetch BibTeX entries from Semantic Scholar. Pass all references in a single call — the tool handles batching internally.

### How it works

1. **DOI/ArXiv refs** → batched into POST /paper/batch calls (up to 500 per API call, auto-chunked)
2. **Title-only refs** → individual GET /paper/search/match (1s delay between)
3. **Post-process** → fix entry type, fix citation key (AuthorYYYY), inject DOI

The ability server runs a single worker (`max_threads: 1`). Multiple concurrent tool calls are queued — each runs independently (no cross-request aggregation). Batching happens within each request.

### Input format

```json
{
  "references": [
    {"doi": "10.48550/arXiv.1706.03762", "author": "Vaswani", "year": 2017},
    {"arxiv": "2201.11903", "author": "Wei", "year": 2022},
    {"title": "Tree of Thoughts", "author": "Yao", "year": 2023}
  ]
}
```

Each reference object can have:
- `doi` — DOI string (ArXiv DOIs like `10.48550/arXiv.XXXX.XXXXX` auto-convert to ArXiv IDs)
- `arxiv` — ArXiv ID (e.g. `"2305.14325"`)
- `title` — Paper title (used for search/match when no DOI/ArXiv)
- `author` — First author last name (for cleaner citation key)
- `year` — Publication year (int, for citation key)

At least one of `doi`, `arxiv`, or `title` is required per reference.

### Output format

```json
{
  "success": true,
  "bib_text": "@inproceedings{Vaswani2017, ...}\n\n@article{Wei2022, ...}",
  "total": 3,
  "found": 3,
  "failed_count": 0,
  "entries": [{"citation_key": "Vaswani2017", "bibtex": "...", "title": "...", "doi": "...", "arxiv": ""}],
  "failed": []
}
```

### Workflow

1. Collect DOIs, ArXiv IDs, or titles for all papers you need to cite
2. Call `aii_semscholar_bib__fetch` with the full list in **one call**
3. Save `bib_text` from the response to your `references.bib` file
4. Check `failed` — for any missed papers, follow the **fallback procedure** below

### Fallback for failed references (MANDATORY)

NEVER fabricate BibTeX. For each failed reference:
1. **WebSearch** for `"Title" author year` (try `site:arxiv.org` too)
2. **WebFetch** the paper page → extract title, authors, year, venue, DOI/ArXiv ID
3. If DOI/ArXiv found → retry `aii_semscholar_bib__fetch` with it
4. Last resort: write BibTeX by hand using **only verified info from the actual paper page**

---

### CLI (for manual use / debugging)

```bash
SKILL_DIR="$(git rev-parse --show-toplevel 2>/dev/null || echo /ai-inventor)/.claude/skills/aii-semscholar-bib" && \
$SKILL_DIR/../.ability_client_venv/bin/python $SKILL_DIR/scripts/aii_semscholar_bib__fetch.py --refs '[
  {"doi": "10.48550/arXiv.1706.03762", "author": "Vaswani", "year": 2017},
  {"arxiv": "2201.11903", "author": "Wei", "year": 2022},
  {"title": "Tree of Thoughts", "author": "Yao", "year": 2023}
]'
```

`--json, -j` — output raw JSON instead of .bib text

**If the script fails** with a connection error (ability server not running): create a local `.venv`, install server deps from `server_requirements.txt` into it, then import the `@aii_ability` function from the script and call it directly — bypassing the server:
```bash
uv venv .venv --python=3.12 && uv pip install --python=.venv/bin/python -r "$SKILL_DIR/scripts/server_requirements.txt"
```
````
