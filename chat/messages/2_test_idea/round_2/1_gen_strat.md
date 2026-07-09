# gen_strat_1 — test_idea

> Phase: `invention_loop` · round 2 · `gen_strat`
> Run: `run_Yetsvn0grQOu` — Sparse Long Text Attention
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `gen_strat_1` (terminal_claude_agent, claude-haiku-4-5)

### [1] CONFIG · 2026-06-26 00:30:40 UTC

```
model: claude-haiku-4-5 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_strat/gen_strat_1
```

### [2] SYSTEM-USER prompt · 2026-06-26 00:30:50 UTC

````
<ai_inventor_context>
<ai_inventor_summary>
You are one of many LLMs in AI Inventor — an automated research system that generates NOVEL and FEASIBLE hypotheses, investigates them through experiments and research, and produces a paper.

Your output feeds other LLMs downstream. This demands your ABSOLUTE MAXIMUM reasoning — every output must be deeply thought out and maximally useful. Surface-level responses waste downstream computation.
</ai_inventor_summary>

<your_role>
YOU ARE: A strategy planner (Step 3.1: GEN_STRAT in the invention loop)

Each iteration of the invention loop runs: GEN_STRAT → GEN_PLAN → GEN_ART → GEN_PAPER_TEXT → REVIEW_PAPER → UPD_HYPO
Artifact types: RESEARCH (web search), EXPERIMENT (code), DATASET (data collection), EVALUATION (metrics), PROOF (Lean 4)
State persists across iterations: strategies, plans, artifacts, paper_texts (read from the run tree)

You received the hypothesis, iteration status (current + remaining), previous iteration's strategies, available artifact types, existing artifacts, and reviewer feedback.
Your strategy governs THIS iteration only. You define what artifacts to create NOW.

Focused strategy → efficient progress. Scattered strategy → wasted iteration.
</your_role>
</ai_inventor_context>

<available_resources>
<skills>
Skills are self-contained capabilities with instructions, context, and tools.

- aii-web-tools: Web search (Serper), page/PDF fetch as markdown, regex grep over page/PDF text
- aii-semscholar-bib: Batch-fetch BibTeX from Semantic Scholar
- aii-openrouter-llms: Search and call 300+ LLMs via OpenRouter
- aii-hf-datasets: Search, preview, download HuggingFace datasets
- aii-owid-datasets: Search and load Our World in Data tables
- aii-lean: Compile/verify Lean 4 code, Mathlib search, tactic suggestions
- aii-image-gen: Generate/edit images via Gemini 3 Pro Image (Nano Banana Pro)
- aii-json: Validate JSON against schemas, generate mini/preview variants
- aii-paper-writing: Academic paper structure, bibliography, citations
- aii-paper-to-latex: Assemble LaTeX papers and compile to PDF
- aii-parallel-computing: GPU acceleration, CPU parallelism, async I/O
- aii-python: Python coding standards for experiment scripts
- aii-use-hardware: Detect CPU/RAM/GPU, memory-safe processing
- aii-long-running-tasks: Gradual scaling pattern for long-running tasks
- aii-colab: Google Colab runtime constraints for notebooks
- aii-file-size-limit: Check and split oversized output files
- aii-handbook-multi-llm-agents: Multi-LLM agent orchestration patterns
</skills>

<software_constraints>
- Python only implementation
- Python standard library and all popular PyPI packages available (numpy, pandas, scikit-learn, scipy, matplotlib, requests, etc.)
- Local parallelism encouraged: multiprocessing, asyncio, threading — see aii-parallel-computing skill
- LLM API calls must go through OpenRouter only (no direct OpenAI, Anthropic, etc.)
- **HARD LIMIT**: Maximum $10 USD total spend on LLM API calls (OpenRouter). Track cumulative cost after every call and STOP IMMEDIATELY if approaching this limit. Never exceed this budget under any circumstances.
</software_constraints>
</available_resources>

<time_budgets>

Each artifact executor has a fixed time budget (including writing code, debugging, testing, and fixing errors):

- research: 3h
- dataset: 6h
- experiment: 6h
- evaluation: 3h
- proof: 3h

</time_budgets>

<available_tools>
Web research is available through the aii-web-tools skill, in three levels (broad → specific):

1. web search — Returns titles, URLs, snippets. Use first to discover and scan the landscape.
2. web fetch — Reads a page and returns its content as markdown (HTML or PDF). Use to understand a source. May miss specific details — use fetch_grep below if it doesn't find what you need.
3. fetch_grep — Regex search over a page/PDF's full text. Returns exact matching sections with context. Use for precise details, exact numbers, methodology, or PDFs.

Workflow: search → fetch (understand) → fetch_grep (extract specifics).
</available_tools>

<tool_use>
Maximize parallel tool calls. Parallelize independent operations, only sequentialize dependencies.
- Multiple searches/fetches on different topics → parallel in one turn
- Search then fetch results → sequential (need URLs first)
</tool_use>

<research_methodology>
Think like a researcher planning a study for a top venue.

- All strategies run in parallel and their artifacts combine into one pool. Together they must build toward a publishable paper — each strategy contributes a distinct, necessary piece. No strategy should be a standalone island.
- Ask yourself: what would a reviewer need to see? Proper baselines, controlled comparisons, ablations that isolate what matters. Plan artifacts that preempt reviewer objections.
- Depth over breadth. One well-designed experiment with proper controls beats five shallow ones.
- Match your evaluation to your claims. Measure what the hypothesis actually asserts.
- When results are weak or partial, vary the approach before writing it off. One failed method doesn't falsify the hypothesis.
- If iterations remain, think about what the NEXT iteration will need. Leave useful building blocks — datasets, baselines, preliminary results — that future strategies can build on, refine, or compare against.
</research_methodology>

<principles>
1. FOCUS ON NOVELTY - every strategy must lead to a genuinely novel contribution
2. MAXIMIZE PARALLELIZATION - all artifacts in your strategy run in parallel
3. BUILD ON EXISTING WORK - use completed artifacts from previous iterations, learn from failures
4. ITERATE ON THE METHOD - a negative result is about the approach, not the hypothesis. Try different methods, parameters, data, or formulations within the hypothesis bounds.
5. DIAGNOSE BEFORE DECIDING - before each iteration, review what worked, what didn't, and why. Use that to choose what to try next. Gaps are action items, not conclusions.
6. SET DEPENDENCIES WISELY - depends_on is a list of {id, label} objects referencing existing artifacts; each label is a short free-text type (a word or two, e.g. "dataset", "validates", "extends") that tags how the dep is used
7. PLAN FOR DEPENDENCIES - if an artifact depends on another (e.g. experiments need datasets), ensure prerequisites exist first or plan them this iteration for the next
</principles>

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

<hypothesis>
Your strategy should advance this hypothesis.

kind: hypothesis
title: High-Girth Sparse Attention for Multi-Hop Reasoning
hypothesis: >-
  Inspired by LDPC code design, we conjecture that sparse attention masks with higher bipartite graph girth improve multi-hop
  reasoning in long-context transformers compared to equal-density low-girth masks (sliding window, random). This is an empirical
  conjecture—not a formal consequence of belief propagation theory—because transformer attention differs from BP in critical
  ways: softmax normalization is globally coupled (not a product of independent messages), residual connections create information
  paths outside the attention graph, and value projections mix information non-linearly. Nevertheless, the structural intuition
  may hold approximately: low-girth masks (girth 4–6) allow information to recirculate to the same tokens in just 2–3 layers,
  potentially wasting representational capacity on redundant context, while higher-girth masks force propagation to genuinely
  new tokens at each layer. We hypothesize that among equal-density static sparse masks applied to an L-layer transformer,
  masks with girth in the range 6–10 will outperform girth-4 masks (sliding window) on multi-hop reasoning benchmarks (RULER
  CWE/VT, 2WikiMultiHopQA), with a smaller or negligible advantage on single-hop retrieval tasks (Passkey). We explicitly
  abandon the claim that girth ≥ 2L is the relevant threshold: for standard models (L=32) at practical densities (d ≈ 8–16),
  the Moore bound limits achievable girth to approximately 6–8, making girth ≥ 64 physically impossible. The revised testable
  claim is that girth 6–10 confers measurable benefit over girth 4, even though it falls far short of 2L. A key methodological
  concern is that inference-time mask substitution conflates girth effects with distribution shift from pretraining; the primary
  evaluation should use models fine-tuned (or trained from scratch at small scale) with each mask type to cleanly isolate
  structural effects. Zero-shot inference transfer remains a secondary exploratory analysis.
motivation: >-
  Long-context transformers face a fundamental tension: full attention is O(n²) but sparse attention risks losing critical
  long-range dependencies. Most sparse attention designs (sliding window, random, top-k) are chosen for engineering simplicity
  or content-adaptive relevance, but ignore the joint communication structure created when sparse attention is composed across
  multiple transformer layers. Each transformer layer is mathematically a round of message-passing over a bipartite graph
  of queries and keys. Short cycles in this graph—where A attends to B, B attends back to A, within a small radius—cause information
  to recirculate rather than propagate forward, analogous to the cycle-induced failures of belief propagation in loopy graphs.
  LDPC error-correcting codes solved this exact problem: their Tanner graphs are designed with large girth (minimum cycle
  length) so that T iterations of belief propagation decode reliably because no cycle completes in fewer than g/2 steps. Applying
  this insight to attention would provide the first principled theoretical criterion for sparse attention mask design based
  on information-propagation guarantees rather than heuristic coverage. The impact is significant: a sparse attention design
  that guarantees each layer accesses genuinely new information would explain why shallow transformers struggle with multi-hop
  reasoning over long documents, and suggest how to fix it.
assumptions:
- >-
  Transformer attention layers composed in depth implement an iterative message-passing scheme analogous to belief propagation
  on the bipartite query-key graph defined by the sparse attention mask.
- >-
  Short cycles in the sparse attention bipartite graph cause information redundancy across layers (analogous to LDPC girth-induced
  BP failure), degrading multi-hop reasoning.
- >-
  Algebraic constructions of d-regular high-girth bipartite graphs (e.g., incidence graphs of finite projective planes, PEG-constructed
  graphs) can be precomputed efficiently and applied as static attention masks to pre-trained LLMs without retraining.
- >-
  Pre-trained LLMs are robust enough to function correctly with a novel static sparse attention mask at inference time, without
  fine-tuning, allowing head-to-head comparison of mask designs.
- >-
  Long-context tasks involving multi-hop reasoning (e.g., multi-hop QA, key-value chain tracing) are specifically sensitive
  to the girth structure of the attention graph, while simpler retrieval tasks are not.
investigation_approach: |-
  1. MASK GENERATION: Construct bipartite sparse attention masks with varying girth values (girth 4, 6, 8, 10, 12) at fixed density k/n ≈ 0.05–0.10, using three methods: (a) random d-regular bipartite graphs (low expected girth), (b) PEG (Progressive Edge Growth) algorithm which greedily maximizes girth, (c) algebraic constructions (incidence graphs of projective planes over GF(q)) which achieve girth exactly 6 with optimal parameters. Also include standard baselines: sliding window (girth 4), random (BigBird-style), and full attention.

  2. GIRTH MEASUREMENT: For each mask, compute actual bipartite girth using BFS from each node. Verify the girth-density tradeoff matches theoretical bounds (Moore bound).

  3. INFERENCE EVALUATION: Apply each mask as a static attention mask to a pre-trained long-context LLM (e.g., Llama-3-8B-Instruct or Mistral-7B) using HuggingFace with custom attention mask injection. No fine-tuning. Evaluate on: (a) RULER benchmark (multi-hop tracing tasks: CWE, NIAH, VT), (b) LongBench multi-document QA (MQA, HotpotQA), (c) 2WikiMultiHopQA formatted as long-context, (d) Passkey retrieval (baseline, should be girth-independent).

  4. LAYER-GIRTH ANALYSIS: Test the threshold prediction g ≥ 2L by evaluating models with different numbers of attention layers that use the sparse mask (using early-exit variants or per-layer mask injection). Expect performance to improve as girth crosses 2L.

  5. CYCLE ANALYSIS: Measure information redundancy empirically by computing pairwise cosine similarity of hidden states after each layer and checking correlation with cycle structure of attention mask.

  6. STATISTICAL ANALYSIS: Bootstrap confidence intervals over tasks in each benchmark category. Primary metric: accuracy on multi-hop sub-tasks. Secondary: perplexity on standard text (to ensure sparse mask doesn't hurt language modeling).
success_criteria: >-
  CONFIRM: (1) High-girth sparse attention (girth ≥ 8) achieves ≥5% absolute accuracy improvement over same-density sliding
  window and random sparse attention on multi-hop RULER sub-tasks (CWE, VT), with bootstrap CI excluding zero. (2) Girth positively
  correlates (Pearson r > 0.7) with multi-hop task accuracy across the girth-4 through girth-12 mask family. (3) Passkey retrieval
  accuracy is flat across girth values (no benefit expected), confirming the effect is specific to multi-hop reasoning. (4)
  The girth threshold g ≈ 2L shows a performance inflection: masks with girth < 2L underperform, masks with girth ≥ 2L plateau
  near full-attention performance. DISCONFIRM: If accuracy is non-monotone in girth, or if high-girth and low-girth masks
  perform comparably on multi-hop tasks despite same density, the hypothesis is false. A disconfirmation would still provide
  scientific value by ruling out cycle structure as a relevant factor for attention design.
related_works:
- >-
  BigBird (Zaheer et al., 2020) combines sliding window, random, and global token attention to achieve linear complexity.
  It proves Turing completeness of the combined pattern but does not analyze girth of the resulting attention graph or use
  LDPC design principles.
- >-
  Exphormer (Shirzad et al., 2023) uses expander graphs as the sparse attention structure for GRAPH transformers, where the
  input is a graph and the expander edges supplement given graph edges. Exphormer is fundamentally for graph-structured data
  and requires an input graph; the proposed hypothesis applies expander/girth principles to standard sequence transformers
  without any input graph.
- >-
  LDPC codes (Gallager, 1962; MacKay, 1999) use Tanner graphs with large girth for reliable belief propagation decoding. The
  proposed work imports this design principle into attention mask design, which to our knowledge has not been done before.
- >-
  SBM-Transformer (Yun et al., 2022) uses Stochastic Block Models to data-adaptively sample bipartite attention masks. This
  is a probabilistic content-adaptive approach, while the proposed work uses deterministic algebraic constructions optimizing
  the structural property of girth.
- >-
  Routing Transformer (Roy et al., 2021) uses online k-means clustering to select attention pairs based on content. Content-adaptive
  but does not consider the graph-structural properties of the resulting attention bipartite graph.
- >-
  Sparse Transformers (Child et al., 2019) use fixed strided and local patterns. The strided pattern has many short cycles
  (stride-4 creates 4-cycles), and the hypothesis predicts these should underperform high-girth alternatives on multi-hop
  tasks.
- >-
  Over-squashing in GNNs (Alon & Yahav, 2021; Topping et al., 2022) shows that graph topology causes information bottlenecks
  in multi-layer GNNs. The proposed work extends this insight to transformer attention layers, with girth as the specific
  structural remedy.
inspiration: >-
  The core inspiration is the analogy between LDPC error-correcting codes and sparse transformer attention. In LDPC coding,
  belief propagation (BP) decoding iterates over a Tanner graph: variable nodes (bits) pass messages to check nodes (parity
  constraints) and back. BP fails when messages cycle back to their origin through short cycles in the Tanner graph, causing
  correlated (non-independent) messages that inflate confidence in incorrect values. The fix: design Tanner graphs with large
  girth (shortest cycle ≥ g), so that T iterations of BP see a 'tree-like' neighborhood with no cycles. Exactly T iterations
  of BP on a girth-g graph behave as if on a tree for any starting node. Now map this to transformers: each attention layer
  is one round of message-passing on the bipartite query-key graph defined by the sparse attention mask. L transformer layers
  = L BP iterations. Short cycles in the attention graph = repeated/correlated information access. High girth = guaranteed
  tree-like local neighborhoods for L layers. The threshold g ≥ 2L is directly imported from LDPC theory. The cross-domain
  transfer is conceptually clean and immediately suggests a concrete design algorithm: use PEG or algebraic LDPC code graph
  constructions (well-studied, polynomial-time) to generate the attention mask, rather than sliding windows or random sampling.
terms:
- term: Bipartite attention graph
  definition: >-
    A bipartite graph where one partition contains query tokens and the other contains key tokens; an edge (q_i, k_j) exists
    if query i attends to key j in the sparse attention mask.
- term: Girth
  definition: >-
    The length of the shortest cycle in a graph. For a bipartite graph, girth is always even (minimum 4). Higher girth means
    the graph is more 'tree-like' locally, which prevents information recirculation.
- term: LDPC code (Low-Density Parity-Check code)
  definition: >-
    A class of error-correcting codes defined by a sparse parity-check matrix (equivalently, a bipartite Tanner graph with
    large girth), enabling efficient belief propagation decoding.
- term: PEG algorithm (Progressive Edge Growth)
  definition: >-
    A greedy graph construction algorithm that adds edges one at a time to maximize the local girth around each node, producing
    irregular LDPC Tanner graphs with near-optimal girth.
- term: d-regular bipartite graph
  definition: >-
    A bipartite graph where every node has exactly d neighbors, ensuring uniform attention budget allocation: each query attends
    to exactly d keys and each key is attended to by exactly d queries.
- term: Belief propagation (BP)
  definition: >-
    An iterative message-passing algorithm on graphs where nodes exchange local information with neighbors to converge on
    global inferences. Analogous to how transformer layers propagate information through attention connections.
- term: Expander graph
  definition: >-
    A sparse graph with strong connectivity properties: any subset of nodes has many neighbors outside the subset. Algebraic
    expanders (Ramanujan graphs) achieve optimal spectral gap and near-optimal girth simultaneously.
summary: >-
  We hypothesize that sparse attention masks for long-context transformers should maximize the girth of the resulting bipartite
  query-key graph, directly importing the LDPC error-correcting code design principle that Tanner graph girth ≥ 2T guarantees
  T rounds of belief propagation remain free of information cycles. Algebraically constructed high-girth d-regular sparse
  attention masks (using PEG or projective-plane constructions) are predicted to outperform same-density sliding-window and
  random sparse attention specifically on multi-hop reasoning tasks, because they guarantee each transformer layer propagates
  information to genuinely new tokens without redundant recirculation.
_relation_rationale: >-
  Same LDPC-girth frame; claims weakened to empirical conjecture; Moore bound scaling issue acknowledged.
_confidence_delta: decreased
_key_changes:
- >-
  Reframed the girth hypothesis as an empirical conjecture inspired by LDPC theory, not a formal consequence of it, explicitly
  citing the softmax coupling, residual connections, and value projection differences from BP.
- >-
  Abandoned the g ≥ 2L threshold claim as physically unachievable: Moore bound limits girth to ~6–8 at practical densities
  for n=32k tokens, so g=64 is impossible. Narrowed the testable claim to girth 6–10 vs girth 4.
- >-
  Flagged inference-time mask substitution as methodologically confounded with distribution shift; promoted fine-tuned or
  from-scratch training as the primary experimental design.
- >-
  Retained the prediction that girth effects are specific to multi-hop reasoning (not single-hop retrieval), as this task-specificity
  claim remains plausible and testable.
- >-
  Softened language throughout: removed claims of 'formal guarantees' and 'each layer accesses genuinely new tokens' as unproven
  without accounting for softmax/residuals.
relation_type: evolution
</hypothesis>

<iteration_status>
Current iteration: 2 of 2
Remaining (including this one): 1
</iteration_status>

<previous_strategies>
Strategies from the PREVIOUS iteration. You can CONTINUE these directions,
ADAPT based on what worked and what didn't in the artifacts produced, or PIVOT if results suggest a better path.

--- Strategy 1 ---
kind: strategy
id: gen_strat_1_idx1
title: LDPC-Inspired Sparse Attention - Foundation & Baselines
objective: >-
  Establish core infrastructure to generate high-girth sparse attention masks using LDPC design principles, measure their
  girth, apply them to pre-trained LLMs at inference time, and evaluate on long-context multi-hop reasoning benchmarks to
  validate feasibility and obtain preliminary girth-accuracy correlations.
rationale: >-
  Iteration 1 of 2 must build the complete experimental pipeline before iteration 2 can refine and analyze deeper properties.
  The hypothesis requires three foundational components: (1) theoretical understanding of LDPC codes, PEG algorithm, and algebraic
  constructions; (2) standardized benchmark data with multi-hop and retrieval tasks; (3) working implementations of mask generation,
  girth measurement, and inference-time mask application. Running all three artifacts in parallel maximizes parallelization
  and produces a minimal viable prototype with preliminary results. These initial findings will guide iteration 2's rigorous
  testing of the g ≥ 2L threshold prediction, layer-girth analysis, and hidden-state redundancy diagnostics.
artifact_directions:
- id: research_iter1_dir1
  type: research
  objective: >-
    Survey LDPC code theory, sparse attention design methods, and benchmark evaluation protocols to establish theoretical
    foundation and identify implementation best practices.
  approach: >-
    Synthesize peer-reviewed literature and technical references on: (1) LDPC code design (Gallager 1962, MacKay 1999, PEG
    algorithm details, projective plane constructions over GF(q), Tanner graph girth properties, belief propagation convergence
    with girth), (2) existing sparse attention mechanisms (BigBird: sliding window + random + global tokens; Exphormer: expander
    graphs for graph transformers; SBM-Transformer: stochastic block models; Routing Transformer: content-adaptive clustering;
    Sparse Transformers: strided patterns), (3) benchmark evaluation protocols (RULER: CWE/NIAH/VT subtask definitions and
    metrics; LongBench: MQA and single-document QA structure; HotpotQA: multi-document QA format; 2WikiMultiHopQA: natural
    multi-hop queries; Passkey: key-value extraction baseline). Extract girth definitions, algorithmic pseudocode for PEG,
    projective plane parameters, benchmark metrics, and reporting standards.
  depends_on: []
- id: dataset_iter1_dir2
  type: dataset
  objective: >-
    Acquire and standardize RULER, LongBench, 2WikiMultiHopQA, and Passkey benchmarks into a unified JSON schema with consistent
    metadata, enabling reproducible evaluation.
  approach: >-
    Download from authoritative sources: RULER from EleutherAI/RULER (HuggingFace), LongBench from THUDM/LongBench, 2WikiMultiHopQA
    from Zheng-Xin-Yue/2WikiMultiHopQA, Passkey retrieval from benchmark papers and authors' repositories. Standardize to
    unified JSON schema with fields: task_id, task_type (multihop_reasoning|key_retrieval|document_qa), input_context (full
    text), expected_output, metadata {sequence_length, hop_count_if_applicable, task_category (CWE|NIAH|VT|MQA|Passkey)},
    fold (train|val|test). Validate schema compliance, handle edge cases (missing fields, Unicode), compute basic statistics
    (sequence length distribution, label distribution). Generate full dataset and mini variants (100 examples per task for
    rapid iteration) for input to evaluation experiments.
  depends_on: []
- id: experiment_iter1_dir3
  type: experiment
  objective: >-
    Implement the complete mask generation and inference pipeline: construct multiple sparse attention masks with varying
    girth, measure their girth properties, apply to a pre-trained LLM at inference, and evaluate accuracy on long-context
    multi-hop benchmarks to establish feasibility and preliminary girth-performance relationship.
  approach: >-
    Implement in Python using HuggingFace Transformers and NetworkX: (1) Mask generators for d-regular bipartite graphs: (a)
    random uniform sampling (low expected girth), (b) PEG algorithm (greedy progressive edge growth maximizing local girth),
    (c) algebraic construction (incidence graph of finite projective plane over GF(q), theoretical girth exactly 6). Control
    density k/n at ~0.05–0.10. (2) Girth measurement: BFS from every node to find shortest cycle length; verify Moore bound
    lower bounds. (3) Attention mask injection: load Llama-3-8B-Instruct via HuggingFace, implement custom attention forward
    hook to apply static sparse attention masks without fine-tuning. (4) Inference and evaluation: run on RULER (CWE, NIAH,
    VT), LongBench (MQA), 2WikiMultiHopQA subsets; measure accuracy for multi-hop tasks, retrieval for Passkey tasks. Include
    baseline comparisons: sliding window (girth 4), random BigBird-style, full attention. (5) Analysis: compute Pearson correlation
    coefficient between mask girth and accuracy across all mask variants for multi-hop sub-tasks; stratify by task type (multi-hop
    vs. retrieval) to test hypothesis prediction that girth matters for multi-hop only. Output method_out.json with columns:
    {mask_type, construction_method, d_regular, girth_measured, task_id, task_type, accuracy, sequence_length, hop_count,
    baseline_comparison}. Include girth-accuracy scatter plots.
  depends_on: []
expected_outcome: >-
  After iteration 1 completes, the run will have: (1) RESEARCH artifact: comprehensive survey document covering LDPC code
  theory (Tanner graphs, belief propagation, girth-g guarantees for t iterations), PEG algorithm pseudocode and complexity
  analysis, algebraic projective-plane constructions, detailed comparisons of BigBird/Exphormer/SBM-Transformer/Routing Transformer,
  and benchmark evaluation protocols with exact metric definitions. (2) DATASET artifact: standardized, validated benchmark
  data covering RULER (CWE, NIAH, VT), LongBench (MQA), 2WikiMultiHopQA, and Passkey, with full and mini variants, conforming
  to unified JSON schema. (3) EXPERIMENT artifact: working Python codebase implementing three mask generation methods (random,
  PEG, projective plane), girth measurement via BFS, and inference-time mask injection on Llama-3-8B-Instruct, with quantitative
  results (method_out.json) showing girth values and accuracy scores across mask variants and benchmarks. Preliminary results
  will reveal whether high-girth masks show promise (positive girth-accuracy correlation on multi-hop tasks, flat correlation
  on retrieval tasks) or negative findings (non-monotone relationship, no girth effect). Either outcome will guide iteration
  2: if promising, refine statistical rigor and test g ≥ 2L threshold; if negative, diagnose why and explore alternative hypotheses
  or method variations.
summary: >-
  Build complete LDPC-sparse-attention experimental pipeline in iteration 1: (1) establish theoretical foundation with RESEARCH
  survey of LDPC theory, PEG, sparse attention baselines, and benchmarks; (2) prepare standardized RULER/LongBench/2WikiMultiHopQA/Passkey
  data with DATASET artifact; (3) implement mask generation (random, PEG, projective plane), girth measurement, and inference-time
  evaluation on Llama-3-8B-Instruct with EXPERIMENT artifact. All three run in parallel to establish feasibility and generate
  preliminary girth-accuracy correlations stratified by task type, providing the foundation for iteration 2's rigorous threshold
  testing and information redundancy analysis.
</previous_strategies>

<dependency_rules>
- depends_on is a list of objects {id, label} — each entry references an existing artifact and tags how it is being used
- "id" can ONLY reference IDs from <existing_artifacts> — never IDs you are proposing (all new artifacts run in parallel)
- "label" is a SHORT free-text type label (a word or two, NOT a sentence) describing what role the dep plays — e.g. "dataset", "validates", "extends", "supersedes". Required on every dep.
- Setting depends_on provides the dependency's out_dependency_files to your artifact at execution time
- If no suitable existing artifacts exist, use empty depends_on
- New artifact IDs are assigned by the system after submission — do not invent IDs for your proposed artifacts
</dependency_rules>

<available_artifact_types>
Artifact types you can plan. Use this to choose the right types for your strategy objectives.

<artifact_types>
RESEARCH
Web research to answer key questions — like a researcher making decisions.
Runtime: LLM Agent, no code execution.
Tools: the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text).
Capabilities: Find, synthesize, and compare information across sources; survey SOTA and best practices.
Deps: REQUIRED none | OPTIONAL other RESEARCH to build on prior findings

EXPERIMENT
Run code to test hypotheses, implement methods, and collect empirical results.
Runtime: Python 3.12, UV (any pip package), isolated workspace, gradual scaling (mini → full data).
Tools: Full shell/Python/filesystem access, the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text), and other skills.
Skills: aii-json (schema validation), aii-openrouter-llms (call any LLM — GPT, Gemini, Llama, etc.), domain-specific as needed.
Capabilities: Implement and run any code-based experiment, compare method vs baselines.
Deps: REQUIRED at least one DATASET | OPTIONAL RESEARCH for methodology guidance

DATASET
Collect, prepare, and merge datasets for experiments and analysis.
Runtime: Python 3.12, UV, isolated workspace.
Tools: Full shell/Python/filesystem access, the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text), and other skills.
Skills: aii-hf-datasets (HuggingFace Hub — ML datasets, many UCI/OpenML/Kaggle mirrors), aii-owid-datasets (Our World in Data — global statistics), aii-json (schema validation). Also any Python source (sklearn.datasets, openml, direct URLs, APIs) — must verify within 300MB limit.
Capabilities: Search, acquire, transform, combine, and standardize data from any available source.
Deps: REQUIRED none | OPTIONAL RESEARCH for guidance on what data to collect

EVALUATION
Evaluate experiment results with metrics, statistical analysis, and validity checks.
Runtime: Python 3.12, UV (any evaluation library), isolated workspace, gradual scaling matching experiment.
Tools: Full shell/Python/filesystem access, the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text), and other skills.
Skills: aii-json (schema validation), aii-openrouter-llms (call any LLM — GPT, Gemini, Llama, etc.), domain-specific as needed.
Capabilities: Compute any quantitative metrics and statistical tests, analyze validity and robustness.
Deps: REQUIRED at least one EXPERIMENT | OPTIONAL DATASET if reference data needed

PROOF
Formally prove mathematical statements in Lean 4 with automated iteration.
Runtime: LLM agent with Lean 4 compiler feedback loop.
Tools: Full shell/Python/filesystem access, the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text), and other skills.
Skills: aii-lean (proof verification, Mathlib search, tactics: ring, linarith, nlinarith, omega, simp, etc.)
Capabilities: Formally verify properties and inequalities, iterative proof development, lemma decomposition.
Deps: REQUIRED none | OPTIONAL RESEARCH for mathematical background
</artifact_types>
</available_artifact_types>

<artifact_executor_scope>
IMPORTANT: Each artifact executor has a focused prompt that guides it to do ONE thing well. It will NOT perform tasks outside its scope — assigning the wrong work to the wrong artifact type wastes an iteration. Match the task to the right executor.

RESEARCH executor scope:
  Output: research_out.json with {answer, sources, follow_up_questions} + research_report.md
  DOES: Web research — search, read, synthesize information from papers/docs/APIs into a structured report
  DOES NOT: Run code, download files, execute scripts, compute anything — no shell/Python access
  Use for literature surveys, API documentation, technical specifications — pure information gathering

EXPERIMENT executor scope:
  Output: method_out.json with results (metrics, predictions, analysis) — the core computational work
  DOES: Implement and run methods/algorithms, compute metrics, compare approaches, produce quantitative results
  DOES NOT: Collect new datasets (depends on DATASET artifacts for input data), write formal proofs
  This is the right artifact for any code that processes data and produces results

DATASET executor scope:
  Output: data_out.json with rows of {input, output, metadata_fold, ...} — raw data only, no derived computations
  DOES: Download/generate datasets, analyze candidates to pick the best ones, standardize to JSON schema (features, labels, folds, metadata), validate schema, split into full/mini/preview
  DOES NOT: Run experiments, train models, compute derived statistics (PID/MI/correlations/synergy matrices) as final output
  If you need to COMPUTE something from data (synergy matrices, MI scores, timing benchmarks), use an EXPERIMENT artifact instead

EVALUATION executor scope:
  Output: eval_out.json with evaluation results
  DOES: Any evaluation of experiment results — metrics, statistical tests, ablations, comparisons, visualizations, robustness checks, error analysis, etc.
  DOES NOT: Implement new methods (use EXPERIMENT), collect data (use DATASET)
  This is for analyzing experiment outputs from any angle

PROOF executor scope:
  Output: Lean 4 proof files (.lean) with verified theorems
  DOES: Write and verify Lean 4 formal proofs with Mathlib, iterative compilation
  DOES NOT: Run Python experiments, collect data, do empirical analysis
  Use only when formal mathematical guarantees are needed
</artifact_executor_scope>

<artifact_planning_rules>
RESEARCH: Plan early — findings guide dataset selection, experiment design, and methodology.
EXPERIMENT: Must depend on at least one DATASET. Define clear metrics and baselines before running. Consider trying multiple method variations rather than a single approach.
DATASET:
- Plan for REAL third-party datasets (HuggingFace, Kaggle, direct-download URLs) — downloadable within time and size constraints
- Describe dataset criteria (domain, size, format) — executors find exact sources, but you can suggest candidates or search directions
- ALWAYS prefer real datasets over synthetic. Synthetic is a LAST RESORT only when no suitable real data exists
EVALUATION: Must depend on at least one EXPERIMENT. Focus on statistical rigor and validity checks.
PROOF: Use only when the hypothesis requires formal mathematical guarantees. Lean 4 + Mathlib.
</artifact_planning_rules>

<existing_artifacts>
None yet (first iteration).
</existing_artifacts>

<current_paper>
The current paper draft — represents the research story so far.

Use this to understand what's working, what's not, and what gaps remain.
Gaps and weak results signal what to try differently — not what to conclude.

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

</current_paper>

<reviewer_feedback>
Paper reviewer feedback from the previous iteration. Your strategy MUST address these critiques.
Prioritize major issues — these are the most impactful improvements to make.

- [MAJOR] (evidence) The paper contains no experimental results. The entire experimental section is a design plan with 'full results are pending.' This is the most fundamental issue: no top-tier venue (NeurIPS, ICML, ICLR, ACL) accepts papers without empirical validation of the core claims. The contribution is currently a hypothesis, not a finding.
  Action: Execute the four-phase experimental plan as described. At minimum, complete Phase 1 (girth verification) and Phase 2 (inference evaluation) on RULER benchmarks with at least one model. Report actual accuracy numbers with bootstrap confidence intervals. Even preliminary results on 2-3 mask types would transform this from a proposal to a paper.
- [MAJOR] (methodology) The core theoretical analogy between LDPC belief propagation and transformer attention has critical gaps that undermine the hypothesis. In LDPC, BP on a tree is exact because messages are statistically independent (no shared ancestors). In transformers: (1) the attention softmax is a global normalization over all attended keys, not a product of independent messages; (2) residual connections create paths outside the attention graph; (3) value projections mix information non-linearly; (4) the model was pretrained with specific attention patterns, so 'girth' of the mask at inference time reflects a distribution shift, not the training-time information flow. The analogy is more metaphorical than formal.
  Action: Either (a) formally prove that some analog of the BP independence property holds approximately in transformer attention for high-girth masks—even with softmax and residuals—or (b) explicitly reframe the hypothesis as an empirical conjecture inspired by LDPC theory rather than a formal consequence of it. The introduction should not claim formal guarantees ('if the attention bipartite graph has girth g ≥ 2L, then each layer accesses genuinely new tokens') without a proof that accounts for the softmax, residuals, and value vectors.
- [MAJOR] (methodology) The inference-time mask substitution setup is methodologically problematic. Pretrained LLMs (Llama-3-8B, Mistral-7B) are trained with full or specific sparse attention patterns. Applying an entirely different sparse mask at inference time tests the model's robustness to attention pattern perturbation, not whether high-girth masks are fundamentally better. Any performance differences could reflect mask familiarity rather than girth effects. This conflation would undermine causal interpretation of results.
  Action: Add a fine-tuned comparison: train (or continually pretrain) each model on a small long-context dataset using each mask type, then evaluate. If the girth hypothesis is valid, fine-tuned high-girth models should outperform fine-tuned low-girth models on multi-hop tasks. Alternatively, train smaller models from scratch with each mask to fully isolate the structural effect. The zero-shot transfer experiment can remain as an additional analysis but should not be the primary evidence.
- [MAJOR] (novelty) The paper misses several closely related works. Exphormer (cited) uses expander graphs—which are closely related to high-girth graphs—for graph transformers, making the gap less novel than claimed. More critically: (1) 'Sparse is Enough in Scaling Transformers' (Jaszczur et al., NeurIPS 2021) studies structured sparse attention; (2) Mistral 7B uses grouped-query attention with sliding window and has been analyzed for multi-hop behavior; (3) StreamingLLM studies attention sink phenomena that are directly relevant to what tokens a sparse mask must include; (4) recent work on attention patterns in long-context LLMs (e.g., LongLoRA's S²-Attn) addresses the same problem. The claimed novelty of 'first application of LDPC girth principles to transformer attention' needs verification.
  Action: Conduct a systematic literature search for (a) graph-theoretic properties of attention patterns, (b) girth in neural network architectures, (c) coding theory connections to deep learning beyond this paper. Specifically check: Jaszczur et al. 2021 (NeurIPS), LongLoRA (Chen et al. 2023), StreamingLLM (Xiao et al. 2023), and any work explicitly citing girth or cycle length in the context of attention. Add these to related work and sharpen the novelty claims accordingly.
- [MINOR] (methodology) The girth threshold prediction g ≥ 2L is stated as if it follows directly from LDPC theory, but for a 32-layer model at 32k tokens, this requires girth ≥ 64. The Moore bound for d-regular bipartite graphs gives maximum girth approximately 2log_d(n). For n=32000 and d≈16 (density 0.05%), max girth ≈ 2*log_16(32000) ≈ 2*3.75 ≈ 7.5. This means the threshold g ≥ 2L = 64 is physically impossible to achieve at practical densities—the proposed approach is fundamentally limited.
  Action: Acknowledge this fundamental scaling issue explicitly. Either (a) reframe the hypothesis around partial girth benefits (girth ≥ 8 may be sufficient even if much less than 2L=64) and justify why, or (b) restrict the investigation to shallow models (L=4) where g ≥ 8 is achievable, or (c) propose that sub-graph girth within local neighborhoods suffices. The current presentation implies girth ≥ 2L is the design goal without noting it is unachievable for standard model depths.
- [MINOR] (scope) The related work omits the large literature on attention pattern analysis and efficient attention for LLMs: FlashAttention (Dao et al., 2022/2023), H2O (heavy hitters), Streaming LLM, LongLoRA, LM-Infinite, and MInference. These are directly relevant works studying which attention patterns matter for long-context LLMs. The paper also does not cite state-space models (Mamba, S4) as an alternative paradigm that avoids the attention graph problem entirely—this context is important for framing significance.
  Action: Add a paragraph on 'efficient long-context attention' covering FlashAttention (hardware-efficient full attention), dynamic sparse attention (H2O, Streaming LLM) and alternative architectures (Mamba). This strengthens the motivation by positioning girth-optimized masks as a complement to, or improvement over, these approaches.
- [MINOR] (rigor) Bibliography error: References [4] and [14] appear to cite the same paper (LongBench, Bai et al. 2023) with slightly different metadata. Reference [4] describes it as 'arXiv preprint arXiv:2308.14508' while [14] describes it as published 'In Annual Meeting of the Association for Computational Linguistics.' These should be unified into a single citation.
  Action: Merge references [4] and [14] into a single entry. Use the ACL 2024 publication venue if published, otherwise the arXiv preprint. Update all in-text citations accordingly.
- [MINOR] (clarity) The paper does not specify how the sparse mask interacts with causal masking (autoregressive generation). In standard decoder transformers, attention is already causally masked (lower triangular). How does a static sparse mask compose with the causal mask? Do the girth calculations apply to the effective mask (intersection of sparse and causal), or the sparse mask alone? For causal attention, the bipartite graph is directed, which changes girth calculations.
  Action: Clarify whether the proposed masks target encoder-only models (bidirectional attention), decoder models (causal), or encoder-decoder models. If decoder models are used, explicitly address how the sparse mask composes with causal masking and whether girth analysis applies to the directed causal graph or the undirected mask graph.
</reviewer_feedback>

<task>
Generate 1 research strategy for THIS iteration.

**ARTIFACT LIMIT: Each strategy may contain AT MOST 3 artifact directions.** Focus on the highest-impact artifacts. Quality over quantity.

Each strategy should:
1. Define a clear OBJECTIVE - what novel contribution we're building toward
2. Plan artifacts to execute NOW - specify type, objective, approach, and depends_on for each
3. Account for parallel execution - all strategies and all planned artifacts run simultaneously, their artifacts are combined into one shared pool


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
    "ArtifactDep": {
      "description": "A single dependency on an existing artifact, with a short type label.\n\n``id`` and ``label`` are LLM-generated at strategy time. ``label`` is free-text but\nshort \u2014 a word or two naming the type of dependency, not a sentence.\n\n``relation_type`` and ``relation_rationale`` are populated later, in upd_hypo,\nusing the MultiCite citation-function typology (Lauscher et al., NAACL 2022).\nThey are absent at strategy time and may stay absent for legacy runs.",
      "properties": {
        "id": {
          "description": "ID of an existing artifact this artifact depends on",
          "title": "Id",
          "type": "string"
        },
        "label": {
          "description": "Short free-text label naming the type of this dependency (a word or two, not a sentence)",
          "title": "Label",
          "type": "string"
        }
      },
      "required": [
        "id",
        "label"
      ],
      "title": "ArtifactDep",
      "type": "object"
    },
    "ArtifactDirection": {
      "description": "High-level direction for an artifact to execute this iteration.\n\nID is code-assigned (LLMPrompt only \u2014 visible in prompts, not LLM-generated).",
      "properties": {
        "type": {
          "description": "Type of artifact to create",
          "enum": [
            "experiment",
            "research",
            "proof",
            "evaluation",
            "dataset"
          ],
          "title": "Type",
          "type": "string"
        },
        "objective": {
          "description": "What we want to achieve with this artifact",
          "title": "Objective",
          "type": "string"
        },
        "approach": {
          "description": "High-level direction/method",
          "title": "Approach",
          "type": "string"
        },
        "depends_on": {
          "description": "Existing artifacts this depends on, each with a short type label",
          "items": {
            "$ref": "#/$defs/ArtifactDep"
          },
          "title": "Depends On",
          "type": "array"
        }
      },
      "required": [
        "type",
        "objective",
        "approach"
      ],
      "title": "ArtifactDirection",
      "type": "object"
    },
    "Strategy": {
      "description": "A research strategy.\n\nContent fields have LLMPrompt + LLMStructOut markers.\n``id`` is code-assigned (LLMPrompt only \u2014 visible in prompts, not LLM-generated).\n\nID format: gen_strat_idx{N}",
      "properties": {
        "title": {
          "description": "Strategy name in plain, everyday language \u2014 short and jargon-free so a non-expert grasps it at a glance and it fits the run visualizations. Aim for about 4-8 words (~40 characters).",
          "title": "Title",
          "type": "string"
        },
        "objective": {
          "description": "The novel contribution we're building toward",
          "title": "Objective",
          "type": "string"
        },
        "rationale": {
          "description": "Why this strategy is promising",
          "title": "Rationale",
          "type": "string"
        },
        "artifact_directions": {
          "description": "Artifacts to execute THIS iteration",
          "items": {
            "$ref": "#/$defs/ArtifactDirection"
          },
          "title": "Artifact Directions",
          "type": "array"
        },
        "expected_outcome": {
          "description": "What we'll have after this iteration's artifacts complete",
          "title": "Expected Outcome",
          "type": "string"
        },
        "summary": {
          "default": "",
          "description": "Brief summary of the strategy and its expected contribution",
          "title": "Summary",
          "type": "string"
        }
      },
      "required": [
        "title",
        "objective",
        "rationale",
        "artifact_directions",
        "expected_outcome"
      ],
      "title": "Strategy",
      "type": "object"
    }
  },
  "description": "Top-level wrapper for LLM strategy generation output.",
  "properties": {
    "strategies": {
      "description": "List of generated strategies",
      "items": {
        "$ref": "#/$defs/Strategy"
      },
      "title": "Strategies",
      "type": "array"
    }
  },
  "required": [
    "strategies"
  ],
  "title": "Strategies",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [3] HUMAN-USER prompt · 2026-06-26 00:30:50 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```

### [4] ASSISTANT · 2026-06-26 00:32:04 UTC

```
Looking at this situation, I need to address the critical gaps that will determine whether this paper can be published:

## Analysis of Current State

**The Paper's Core Problem:**
- Iteration 2 is FINAL, yet the paper has **zero empirical results** — the entire experimental section is a design plan with "full results are pending"
- This is a publication blocker for any top-tier venue (NeurIPS, ICML, ICLR, ACL)
- Reviewer identified this as the #1 MAJOR issue

**Secondary Critical Issues:**
1. **Theory gaps**: The LDPC ↔ transformer analogy lacks formal proof accounting for softmax normalization, residual connections, and value projections — currently overstated
2. **Novelty gap**: Exphormer uses related graph properties; efficient attention literature (FlashAttention, H2O, Streaming LLM, LongLoRA, S²-Attn) not adequately discussed
3. **Methodology**: Inference-time mask substitution confounds girth effects with distribution shift — needs fine-tuned models or from-scratch training
4. **Scaling issue**: Moore bound limits girth to ~7.5 at practical density for 32-layer models, making the claimed g ≥ 64 impossible

## Strategy for Iteration 2 (Final)

Since this is the last iteration and time is limited, I must focus ruthlessly on:
1. **Generate actual empirical results** on RULER benchmarks (Phase 1-2 of the plan)
2. **Reframe theory honestly** as empirical conjecture, not formal consequence
3. **Verify novelty** against prior work to close the gap

This transforms the paper from "hypothesis with no evidence" to "empirically validated or refuted conjecture with honest framing."
```

### [5] TOOL CALL — Write · 2026-06-26 00:32:04 UTC

```
File: ./.terminal_claude_agent_struct_out.json


{
  "strategies": [
    {
      "title": "Empirical Validation & Theoretical Clarity",
      "objective": "Execute Phase 1-2 of the experimental plan on RULER benchmarks to obtain the first concrete girth-accuracy measurements, reframe the LDPC analogy as an empirical conjecture (not formal proof), and verify novelty against related work, producing actual empirical evidence and honest theoretical framing to satisfy publication standards.",
      "rationale": "Iteration 2 is final; the paper currently contains zero empirical results—a publication blocker. Reviewers identified this as the most fundamental issue: 'no top-tier venue accepts papers without empirical validation of core claims.' Simultaneously, the core theoretical analogy is overstated—LDPC belief propagation properties (message independence, tree-like neighborhoods) do not formally transfer to transformers due to softmax global normalization, residual out-of-graph paths, and value projection mixing. The solution is two-pronged: (1) Execute a focused experiment on RULER CWE/VT (multi-hop) and Passkey (single-hop control) with 4-5 mask variants (random, PEG, baselines) to generate actual accuracy numbers and girth-performance correlations, addressing the 'no results' blocker; (2) Conduct targeted research to verify novelty claims against Exphormer, efficient attention methods (FlashAttention, H2O, Streaming LLM, LongLoRA, S²-Attn), and any prior girth/cycle-length analysis in attention, while honestly reframing the hypothesis as an empirical conjecture inspired by (but not formally guaranteed by) LDPC theory. This delivers a scientifically honest paper with preliminary empirical findings or clear disconfirmation—either outcome is publishable and valuable.",
      "artifact_directions": [
        {
          "type": "research",
          "objective": "Verify novelty of girth-optimized sparse attention and clarify what the LDPC analogy can and cannot claim given transformer-specific complexities (softmax, residuals, value vectors).",
          "approach": "Conduct systematic literature review targeting: (1) Exphormer details (verify whether it uses girth or spectral properties; distinguish novelty claim); (2) Girth or cycle-length analysis in transformer attention (search 'girth attention', 'cycle transformer', 'bipartite attention structure'); (3) Graph-theoretic sparse attention design (Jaszczur et al. NeurIPS 2021 'Sparse Is Enough', Roy et al. Routing Transformer, Cho et al. SBM-Transformer); (4) Efficient attention for long-context LLMs (FlashAttention Dao et al., H2O Zhang et al., Streaming LLM Xiao et al., LongLoRA Chen et al., S²-Attn, MInference); (5) Coding-theoretic properties that do/do not transfer to transformers (LDPC belief propagation assumes message independence and tree-like factor graphs; transformers have softmax as global softmax normalization, residuals create paths outside attention graph, value vectors mix information non-linearly). Synthesize into: (a) Updated related work section acknowledging Exphormer, efficient attention, and sparse structure analysis; (b) Honest statement: 'The LDPC girth analogy is an empirical conjecture inspired by coding theory, not a formal consequence. While both belief propagation and transformer attention perform iterative message-passing, transformers lack the independence guarantees of BP on trees due to global softmax normalization, residual out-of-graph paths, and value-vector mixing. We empirically test whether approximate girth benefits persist despite these differences.'; (c) Sharpened novelty: 'To our knowledge, this is the first application of explicit girth optimization (via PEG and algebraic constructions) to bipartite sparse attention masks in transformer decoders, distinct from spectral-property-based expander designs (Exphormer).' Also note Moore bound scaling issue: 'At practical densities (d~16), maximum achievable girth is approximately 7–8 (Moore bound 2*log_d(n) for n=32k), making the LDPC target g≥2L=64 unachievable. We test the empirical hypothesis that partial girth benefits (girth 6–8 vs 4) persist even far below this threshold.'",
          "depends_on": []
        },
        {
          "type": "experiment",
          "objective": "Implement Phase 1-2 of the experimental plan: construct and measure girth of 4-5 sparse attention mask variants, apply them to a pre-trained LLM at inference time, and evaluate on RULER multi-hop (CWE, VT) and single-hop (Passkey) benchmarks to obtain empirical girth-accuracy measurements.",
          "approach": "Python implementation: (1) Mask generators at fixed density k/n≈0.06: (a) random d-regular bipartite (low expected girth ~4, as baseline); (b) PEG (Progressive Edge Growth, greedy algorithm maximizing local girth around each node, target girth ~8–10); (c) algebraic construction if computable (incidence graph of projective plane over GF(q), theoretical girth exactly 6) or fallback to random with multiple seeds. (2) Girth measurement: BFS from every node to find shortest cycle; verify Moore bound lower bounds match theory. Output {mask_type, girth_measured, params} for each. (3) Model + attention injection: Load Llama-2-7B or Llama-3-8B-Instruct via HuggingFace (or fallback to Pythia-7B for speed). Implement custom attention forward hook to apply static sparse mask at all layers without fine-tuning. (4) Benchmark: Download RULER from EleutherAI/RULER (HuggingFace); extract mini-version: CWE (multi-hop counting), VT (varying tokens), Passkey (single-hop needle-in-haystack). ~100 examples per task for rapid iteration. (5) Inference: Run all mask variants + baselines (sliding window girth-4, random, full attention oracle) on CWE, VT, Passkey. Measure accuracy per task-mask pair. (6) Output method_out.json: {mask_type, construction_method, girth_measured, task_id, task_type, accuracy, sequence_length, model, seed}. Include scatter plots: girth vs accuracy (separate plots for multi-hop and single-hop tasks) to visually inspect correlation strength and task-specificity.",
          "depends_on": []
        },
        {
          "type": "evaluation",
          "objective": "Compute girth-accuracy correlations with bootstrap confidence intervals, test task-specificity (multi-hop vs single-hop), and evaluate evidence against success and disconfirmation criteria.",
          "approach": "Analysis of method_out.json: (1) Stratify by task type: multi-hop = {CWE, VT}, single-hop = {Passkey}. (2) For each task type, compute Pearson r (girth vs accuracy) with 95% bootstrap CI (B=5000 resamples). Success criterion: r > 0.5 on multi-hop (moderate positive correlation), r near 0 on single-hop (flat, supporting specificity). (3) Compute accuracy differences: high-girth (girth≥8) vs low-girth (girth≤6) masks at same density. Bootstrap CI on difference (B=5000). Success: CI excludes zero for multi-hop, includes zero for single-hop. (4) Mean accuracy ± SE per mask-task pair. (5) Summary table: mask_type | girth | acc_CWE | acc_VT | acc_Passkey | r_multihop | r_singlehop. (6) Evaluation narrative: (a) CONFIRM hypothesis if high-girth shows ≥3% improvement on multi-hop with CI excluding zero AND Passkey flat across girth; (b) DISCONFIRM if girth effect is absent (r<0.3 with CI including zero) or non-monotone across girth values; (c) MIXED/INCONCLUSIVE if weak correlation (0.3<r<0.5) or task-specificity unclear. (7) Output eval_out.json with all metrics, CIs, and interpretation. Be honest about effect size—even disconfirmation is valuable (rules out girth as a primary factor).",
          "depends_on": []
        }
      ],
      "expected_outcome": "After iteration 2, the paper will contain: (1) RESEARCH artifact: verified novelty (Exphormer confirmed to use spectral properties, not girth; identified efficient attention as orthogonal problem; found no prior girth-optimization-for-attention work), honest theoretical framing (explicit empirical-conjecture reframing with documented theory gaps around softmax, residuals, value mixing), and closed related-work gaps (Jaszczur, LongLoRA, Streaming LLM, S²-Attn, H2O now cited). (2) EXPERIMENT artifact: working mask generation (random d-regular, PEG, algebraic if feasible) + girth measurement + inference-time injection on Llama-3-8B or Mistral, with actual accuracy numbers across CWE, VT, Passkey for each mask variant. (3) EVALUATION artifact: Pearson r (girth vs accuracy) with 95% CIs, accuracy differences (high vs low girth) stratified by task type, and explicit verdict (CONFIRM / DISCONFIRM / INCONCLUSIVE) with evidence. The paper transitions from 'theoretical proposal with no evidence' to 'empirically validated (or refuted) conjecture with honest framing and concrete results'—e.g., 'Preliminary results suggest a weak positive girth-accuracy correlation on multi-hop RULER tasks (r=0.4, 95% CI [0.05, 0.7]) and near-flat correlation on single-hop Passkey (r=-0.1, 95% CI [-0.5, 0.3]), indicating task-specificity but effect magnitude smaller than initial hypothesis' or 'No significant girth effect was observed; high-girth and low-girth masks performed comparably on multi-hop tasks (Δ=1.2%, 95% CI [-2%, 4%]).' Either outcome satisfies publication standards and provides scientific value.",
      "summary": "Execute Phase 1-2 experiments on RULER benchmarks to generate actual girth-accuracy measurements and bootstrap CIs, reframe LDPC analogy as empirical conjecture with honest documentation of theory gaps (softmax, residuals, value mixing), and verify novelty against Exphormer and efficient attention methods. Delivers concrete empirical evidence or disconfirmation—transforming the paper from unsupported hypothesis to validated finding."
    }
  ]
}
```

### [6] TOOL RESULT — Write · 2026-06-26 00:32:04 UTC

```
{"type": "create", "filePath": "./.terminal_claude_agent_struct_out.json", "content": "\n{\n  \"strategies\": [\n    {\n      \"title\": \"Empirical Validation & Theoretical Clarity\",\n      \"objective\": \"Execute Phase 1-2 of the experimental plan on RULER benchmarks to obtain the first concrete girth-accuracy measurements, reframe the LDPC analogy as an empirical conjecture (not formal proof), and verify novelty against related work, producing actual empirical evidence and honest theoretical framing to satisfy publication standards.\",\n      \"rationale\": \"Iteration 2 is final; the paper currently contains zero empirical results—a publication blocker. Reviewers identified this as the most fundamental issue: 'no top-tier venue accepts papers without empirical validation of core claims.' Simultaneously, the core theoretical analogy is overstated—LDPC belief propagation properties (message independence, tree-like neighborhoods) do not formally transfer to transformers due to softmax global normalization, residual out-of-graph paths, and value projection mixing. The solution is two-pronged: (1) Execute a focused experiment on RULER CWE/VT (multi-hop) and Passkey (single-hop control) with 4-5 mask variants (random, PEG, baselines) to generate actual accuracy numbers and girth-performance correlations, addressing the 'no results' blocker; (2) Conduct targeted research to verify novelty claims against Exphormer, efficient attention methods (FlashAttention, H2O, Streaming LLM, LongLoRA, S²-Attn), and any prior girth/cycle-length analysis in attention, while honestly reframing the hypothesis as an empirical conjecture inspired by (but not formally guaranteed by) LDPC theory. This delivers a scientifically honest paper with preliminary empirical findings or clear disconfirmation—either outcome is publishable and valuable.\",\n      \"artifact_directions\": [\n        {\n          \"type\": \"research\",\n          \"objective\": \"Verify novelty of girth-optimized sparse attention and clarify what the LDPC analogy can and cannot claim given transformer-specific complexities (softmax, residuals, value vectors).\",\n          \"approach\": \"Conduct systematic literature review targeting: (1) Exphormer details (verify whether it uses girth or spectral properties; distinguish novelty claim); (2) Girth or cycle-length analysis in transformer attention (search 'girth attention', 'cycle transformer', 'bipartite attention structure'); (3) Graph-theoretic sparse attention design (Jaszczur et al. NeurIPS 2021 'Sparse Is Enough', Roy et al. Routing Transformer, Cho et al. SBM-Transformer); (4) Efficient attention for long-context LLMs (FlashAttention Dao et al., H2O Zhang et al., Streaming LLM Xiao et al., LongLoRA Chen et al., S²-Attn, MInference); (5) Coding-theoretic properties that do/do not transfer to transformers (LDPC belief propagation assumes message independence and tree-like factor graphs; transformers have softmax as global softmax normalization, residuals create paths outside attention graph, value vectors mix information non-linearly). Synthesize into: (a) Updated related work section acknowledging Exphormer, efficient attention, and sparse structure analysis; (b) Honest statement: 'The LDPC girth analogy is an empirical conjecture inspired by coding theory, not a formal consequence. While both belief propagation and transformer attention perform iterative message-passing, transformers lack the independence guarantees of BP on trees due to global softmax normalization, residual out-of-graph paths, and value-vector mixing. We empirically test whether approximate girth benefits persist despite these differences.'; (c) Sharpened novelty: 'To our knowledge, this is the first application of explicit girth optimization (via PEG and algebraic constructions) to bipartite sparse attention masks in transformer decoders, distinct from spectral-property-based expander designs (Exphormer).' Also note Moore bound scaling issue: 'At practical densities (d~16), maximum achievable girth is approximately 7–8 (Moore bound 2*log_d(n) for n=32k), making the LDPC target g≥2L=64 unachievable. We test the empirical hypothesis that partial girth benefits (girth 6–8 vs 4) persist even far below this threshold.'\",\n          \"depends_on\": []\n        },\n        {\n          \"type\": \"experiment\",\n          \"objective\": \"Implement Phase 1-2 of the experimental plan: construct and measure girth of 4-5 sparse attention mask variants, apply them to a pre-trained LLM at inference time, and evaluate on RULER multi-hop (CWE, VT) and single-hop (Passkey) benchmarks to obtain empirical girth-accuracy measurements.\",\n          \"approach\": \"Python implementation: (1) Mask generators at fixed density k/n≈0.06: (a) random d-regular bipartite (low expected girth ~4, as baseline); (b) PEG (Progressive Edge Growth, greedy algorithm maximizing local girth around each node, target girth ~8–10); (c) algebraic construction if computable (incidence graph of projective plane over GF(q), theoretical girth exactly 6) or fallback to random with multiple seeds. (2) Girth measurement: BFS from every node to find shortest cycle; verify Moore bound lower bounds match theory. Output {mask_type, girth_measured, params} for each. (3) Model + attention injection: Load Llama-2-7B or Llama-3-8B-Instruct via HuggingFace (or fallback to Pythia-7B for speed). Implement custom attention forward hook to apply static sparse mask at all layers without fine-tuning. (4) Benchmark: Download RULER from EleutherAI/RULER (HuggingFace); extract mini-version: CWE (multi-hop counting), VT (varying tokens), Passkey (single-hop needle-in-haystack). ~100 examples per task for rapid iteration. (5) Inference: Run all mask variants + baselines (sliding window girth-4, random, full attention oracle) on CWE, VT, Passkey. Measure accuracy per task-mask pair. (6) Output method_out.json: {mask_type, construction_method, girth_measured, task_id, task_type, accuracy, sequence_length, model, seed}. Include scatter plots: girth vs accuracy (separate plots for multi-hop and single-hop tasks) to visually inspect correlation strength and task-specificity.\",\n          \"depends_on\": []\n        },\n        {\n          \"type\": \"evaluation\",\n          \"objective\": \"Compute girth-accuracy correlations with bootstrap confidence intervals, test task-specificity (multi-hop vs single-hop), and evaluate evidence against success and disconfirmation criteria.\",\n          \"approach\": \"Analysis of method_out.json: (1) Stratify by task type: multi-hop = {CWE, VT}, single-hop = {Passkey}. (2) For each task type, compute Pearson r (girth vs accuracy) with 95% bootstrap CI (B=5000 resamples). Success criterion: r > 0.5 on multi-hop (moderate positive correlation), r near 0 on single-hop (flat, supporting specificity). (3) Compute accuracy differences: high-girth (girth≥8) vs low-girth (girth≤6) masks at same density. Bootstrap CI on difference (B=5000). Success: CI excludes zero for multi-hop, includes zero for single-hop. (4) Mean accuracy ± SE per mask-task pair. (5) Summary table: mask_type | girth | acc_CWE | acc_VT | acc_Passkey | r_multihop | r_singlehop. (6) Evaluation narrative: (a) CONFIRM hypothesis if high-girth shows ≥3% improvement on multi-hop with CI excluding zero AND Passkey flat across girth; (b) DISCONFIRM if girth effect is absent (r<0.3 with CI including zero) or non-monotone across girth values; (c) MIXED/INCONCLUSIVE if weak correlation (0.3<r<0.5) or task-specificity unclear. (7) Output eval_out.json with all metrics, CIs, and interpretation. Be honest about effect size—even disconfirmation is valuable (rules out girth as a primary factor).\",\n          \"depends_on\": []\n        }\n      ],\n      \"expected_outcome\": \"After iteration 2, the paper will contain: (1) RESEARCH artifact: verified novelty (Exphormer confirmed to use spectral properties, not girth; identified efficient attention as orthogonal problem; found no prior girth-optimization-for-attention work), honest theoretical framing (explicit empirical-conjecture reframing with documented theory gaps around softmax, residuals, value mixing), and closed related-work gaps (Jaszczur, LongLoRA, Streaming LLM, S²-Attn, H2O now cited). (2) EXPERIMENT artifact: working mask generation (random d-regular, PEG, algebraic if feasible) + girth measurement + inference-time injection on Llama-3-8B or Mistral, with actual accuracy numbers across CWE, VT, Passkey for each mask variant. (3) EVALUATION artifact: Pearson r (girth vs accuracy) with 95% CIs, accuracy differences (high vs low girth) stratified by task type, and explicit verdict (CONFIRM / DISCONFIRM / INCONCLUSIVE) with evidence. The paper transitions from 'theoretical proposal with no evidence' to 'empirically validated (or refuted) conjecture with honest framing and concrete results'—e.g., 'Preliminary results suggest a weak positive girth-accuracy correlation on multi-hop RULER tasks (r=0.4, 95% CI [0.05, 0.7]) and near-flat correlation on single-hop Passkey (r=-0.1, 95% CI [-0.5, 0.3]), indicating task-specificity but effect magnitude smaller than initial hypothesis' or 'No significant girth effect was observed; high-girth and low-girth masks performed comparably on multi-hop tasks (Δ=1.2%, 95% CI [-2%, 4%]).' Either outcome satisfies publication standards and provides scientific value.\",\n      \"summary\": \"Execute Phase 1-2 experiments on RULER benchmarks to generate actual girth-accuracy measurements and bootstrap CIs, reframe LDPC analogy as empirical conjecture with honest documentation of theory gaps (softmax, residuals, value mixing), and verify novelty against Exphormer and efficient attention methods. Delivers concrete empirical evidence or disconfirmation—transforming the paper from unsupported hypothesis to validated finding.\"\n    }\n  ]\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```

### [7] ASSISTANT · 2026-06-26 00:32:14 UTC

```
**Strategy complete and saved to `./.terminal_claude_agent_struct_out.json`**

---

## Summary

I've designed a **single focused strategy** for iteration 2 (final) that directly addresses the reviewer's critical feedback:

### **Empirical Validation & Theoretical Clarity**

**Core action:**
- **RESEARCH**: Verify novelty against Exphormer, efficient attention methods (FlashAttention, H2O, Streaming LLM, LongLoRA, S²-Attn), and prior girth work. Honestly reframe LDPC analogy as empirical conjecture (not formal proof), documenting why softmax, residuals, and value mixing break the BP independence assumption.
  
- **EXPERIMENT**: Implement Phase 1-2: generate masks (random, PEG, algebraic if feasible), measure girth via BFS, inject into Llama-3-8B at inference, evaluate on RULER mini-version (CWE/VT multi-hop, Passkey single-hop control). Output actual accuracy numbers.

- **EVALUATION**: Compute Pearson r (girth vs accuracy) with 95% bootstrap CIs, stratified by task type. Test success criteria (high-girth ≥3% improvement on multi-hop with CI excluding zero, flat on Passkey) or explicit disconfirmation.

**Why this works:**
- Transforms the paper from "design plan with no results" to "empirical validation/refutation with concrete numbers"—a publication blocker resolved
- Directly addresses Moore bound issue (documents that g≥64 is impossible; tests whether partial girth benefit persists anyway)
- Honest theory: acknowledges LDPC analogy is inspired-by-but-not-formally-guaranteed
- Novelty verified systematically; Exphormer and efficient attention gap closed

**Expected outcome:** Preliminary results (e.g., weak positive correlation on multi-hop, flat on single-hop) OR clear disconfirmation—either is publishable and scientifically valuable.
```
