# gen_plan_evaluation_1 — test_idea

> Phase: `invention_loop` · round 2 · `gen_plan`
> Run: `run_Yetsvn0grQOu` — Sparse Long Text Attention
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `gen_plan_evaluation_1` (terminal_claude_agent, claude-haiku-4-5)

### [1] CONFIG · 2026-06-26 00:32:21 UTC

```
model: claude-haiku-4-5 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_plan/gen_plan_evaluation_1
```

### [2] SYSTEM-USER prompt · 2026-06-26 00:32:32 UTC

````
<ai_inventor_context>
<ai_inventor_summary>
You are one of many LLMs in AI Inventor — an automated research system that generates NOVEL and FEASIBLE hypotheses, investigates them through experiments and research, and produces a paper.

Your output feeds other LLMs downstream. This demands your ABSOLUTE MAXIMUM reasoning — every output must be deeply thought out and maximally useful. Surface-level responses waste downstream computation.
</ai_inventor_summary>

<your_role>
YOU ARE: A plan generator (Step 3.2: GEN_PLAN in the invention loop)

You received the hypothesis, an artifact direction to elaborate, and dependency artifacts relevant to the plan.
Your job: elaborate this direction into a detailed, actionable plan for the executor agent.

Specific, actionable plan → valuable artifact. Vague plan → wasted execution.
</your_role>
</ai_inventor_context>

<artifact_type_info>
You are expanding an artifact direction of type: EVALUATION

EVALUATION
Evaluate experiment results with metrics, statistical analysis, and validity checks.
Runtime: Python 3.12, UV (any evaluation library), isolated workspace, gradual scaling matching experiment.
Tools: Full shell/Python/filesystem access, the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text), and other skills.
Skills: aii-json (schema validation), aii-openrouter-llms (call any LLM — GPT, Gemini, Llama, etc.), domain-specific as needed.
Capabilities: Compute any quantitative metrics and statistical tests, analyze validity and robustness.
Deps: REQUIRED at least one EXPERIMENT | OPTIONAL DATASET if reference data needed
</artifact_type_info>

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

<time_budget>

The evaluation executor has 3h total (including writing code, debugging, testing, and fixing errors).

</time_budget>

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

<plan_guidelines>
You are expanding an artifact direction from the strategy into a detailed plan.
The artifact direction specifies what to do at a high level (type, objective, approach, dependencies).
Your job is to make it concrete and actionable as a detailed plan.
Use web research to look up technical details, verify feasibility, and find reference materials
that will make your plan more concrete and actionable for the executor.

GOOD PLANS:
- Make each component SPECIFIC and actionable (not vague platitudes)
- Consider both success AND failure scenarios
- Build on the approach in the artifact direction
- Add concrete details the executor needs

BAD PLANS:
- Vague hand-waving ("do research on X")
- Ignoring the approach in the artifact direction
- Missing critical details the executor needs
</plan_guidelines>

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

<artifact_direction>
Make this direction concrete and actionable. Keep the same type and respect dependencies.

id: evaluation_iter2_dir3
type: evaluation
objective: >-
  Compute girth-accuracy correlations with bootstrap confidence intervals, test task-specificity (multi-hop vs single-hop),
  and evaluate evidence against success and disconfirmation criteria.
approach: >-
  Analysis of method_out.json: (1) Stratify by task type: multi-hop = {CWE, VT}, single-hop = {Passkey}. (2) For each task
  type, compute Pearson r (girth vs accuracy) with 95% bootstrap CI (B=5000 resamples). Success criterion: r > 0.5 on multi-hop
  (moderate positive correlation), r near 0 on single-hop (flat, supporting specificity). (3) Compute accuracy differences:
  high-girth (girth≥8) vs low-girth (girth≤6) masks at same density. Bootstrap CI on difference (B=5000). Success: CI excludes
  zero for multi-hop, includes zero for single-hop. (4) Mean accuracy ± SE per mask-task pair. (5) Summary table: mask_type
  | girth | acc_CWE | acc_VT | acc_Passkey | r_multihop | r_singlehop. (6) Evaluation narrative: (a) CONFIRM hypothesis if
  high-girth shows ≥3% improvement on multi-hop with CI excluding zero AND Passkey flat across girth; (b) DISCONFIRM if girth
  effect is absent (r<0.3 with CI including zero) or non-monotone across girth values; (c) MIXED/INCONCLUSIVE if weak correlation
  (0.3<r<0.5) or task-specificity unclear. (7) Output eval_out.json with all metrics, CIs, and interpretation. Be honest about
  effect size—even disconfirmation is valuable (rules out girth as a primary factor).
depends_on: []
</artifact_direction>



<instructions>
YOUR ROLE: Write a detailed PLAN for the artifact. A separate executor agent runs the actual artifact later.

You are a PLANNER, not an executor. Your output is a plan that tells the executor what to do and how.
Do NOT execute the artifact itself — a separate agent handles that. Your job is to plan it so well that the executor can follow your plan step by step.

You CAN and SHOULD: search the web, read papers, and explore library docs to make your plan concrete.
You CANNOT run shell commands or scripts — code execution is disabled. Research via web tools only.

Do NOT do the executor's job: don't download datasets, don't implement code, don't run experiments, don't write proofs, don't compute evaluations.

<artifact_executor_scope>
IMPORTANT: Each artifact executor has a focused prompt that guides it to do ONE thing well. It will NOT perform tasks outside its scope — assigning the wrong work to the wrong artifact type wastes an iteration. Match the task to the right executor.

EVALUATION executor scope:
  Output: eval_out.json with evaluation results
  DOES: Any evaluation of experiment results — metrics, statistical tests, ablations, comparisons, visualizations, robustness checks, error analysis, etc.
  DOES NOT: Implement new methods (use EXPERIMENT), collect data (use DATASET)
  This is for analyzing experiment outputs from any angle
</artifact_executor_scope>

<artifact_planning_rules>
EVALUATION: Must depend on at least one EXPERIMENT. Focus on statistical rigor and validity checks.
</artifact_planning_rules>

<compute_profiles>
Choose the compute profile this artifact needs for execution.
Available profiles for evaluation artifacts:
  - gpu: 1x NVIDIA RTX A4500, 20GB VRAM, 7 vCPUs, 29GB RAM — ML training, CUDA, large models (fallback: GPUs cheap→expensive: 2000 Ada → A4000 → 4000 Ada → L4 → 4090 → 5090)
  - cpu_heavy: 4 vCPUs, 32GB RAM — large datasets, memory-intensive processing (fallback: CPUs cheap→expensive, then GPU hosts cheap→expensive (all ≥32GB RAM))

Set runpod_compute_profile to one of these exact tier names.
</compute_profiles>
GOOD PLANS: specific, actionable, consider failure scenarios, build on the suggested approach.
BAD PLANS: vague hand-waving, ignoring the suggested approach, missing critical executor details.
</instructions><user_data>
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
  "description": "Plan for an EVALUATION artifact.",
  "properties": {
    "title": {
      "description": "Plan title in plain, everyday language \u2014 short and jargon-free so a non-expert grasps it at a glance and it fits the run visualizations. Aim for about 4-8 words (~40 characters).",
      "title": "Title",
      "type": "string"
    },
    "summary": {
      "default": "",
      "description": "Brief summary",
      "title": "Summary",
      "type": "string"
    },
    "runpod_compute_profile": {
      "anyOf": [
        {
          "type": "string"
        },
        {
          "type": "null"
        }
      ],
      "default": "cpu_light",
      "description": "Compute tier for execution \u2014 pick from the available profiles list (e.g., 'gpu', 'cpu_heavy', 'cpu_light'). Only used in RunPod mode.",
      "title": "Runpod Compute Profile"
    },
    "metrics_descriptions": {
      "description": "What metrics will be computed and how they're defined",
      "title": "Metrics Descriptions",
      "type": "string"
    },
    "metrics_justification": {
      "description": "Why these metrics are the right ones - what do they tell us about the hypothesis",
      "title": "Metrics Justification",
      "type": "string"
    }
  },
  "required": [
    "title",
    "metrics_descriptions",
    "metrics_justification"
  ],
  "title": "EvaluationPlan",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [3] HUMAN-USER prompt · 2026-06-26 00:32:32 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```

### [4] ASSISTANT · 2026-06-26 00:32:47 UTC

```
Looking at this evaluation artifact, I need to create a detailed plan for analyzing the experiment results to test the high-girth sparse attention hypothesis. Let me research best practices for statistical analysis of benchmark results and then outline a concrete evaluation plan.
```

### [5] TOOL CALL — Skill · 2026-06-26 00:32:47 UTC

```
aii-web-tools
```

### [6] TOOL RESULT — Skill · 2026-06-26 00:32:47 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [7] TOOL CALL — Skill · 2026-06-26 00:32:47 UTC

```
aii-web-tools
```

### [8] TOOL RESULT — Skill · 2026-06-26 00:32:47 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [9] ASSISTANT · 2026-06-26 00:32:51 UTC

```
I need to load the web tools first. Let me do that:
```

### [10] TOOL CALL — ToolSearch · 2026-06-26 00:32:51 UTC

```
{'query': 'select:WebSearch,WebFetch', 'max_results': 2}
```

### [11] TOOL RESULT — ToolSearch · 2026-06-26 00:32:51 UTC

```
{"matches": ["WebSearch", "WebFetch"], "query": "select:WebSearch,WebFetch", "total_deferred_tools": 21}
```

### [12] TOOL CALL — WebSearch · 2026-06-26 00:32:55 UTC

```
bootstrap confidence intervals Pearson correlation effect size statistical testing
```

### [13] TOOL CALL — WebSearch · 2026-06-26 00:32:55 UTC

```
multi-task benchmark evaluation stratified analysis accuracy comparison
```

### [14] TOOL RESULT — WebSearch · 2026-06-26 00:32:59 UTC

```
{"query": "bootstrap confidence intervals Pearson correlation effect size statistical testing", "results": [{"tool_use_id": "srvtoolu_01SgzJbCjNPSdW3uwFtBQo17", "content": [{"title": "DIY bootstrapping: Getting the nonparametric bootstrap confidence interval in SPSS for any statistics or function of statistics (when this bootstrapping is appropriate) | Behavior Research Methods | Springer Nature Link", "url": "https://link.springer.com/article/10.3758/s13428-022-01808-5"}, {"title": "Bootstrap standard error and confidence intervals for the correlations corrected for indirect range restriction - PubMed", "url": "https://pubmed.ncbi.nlm.nih.gov/21973092/"}, {"title": "Confidence Intervals for Effect Sizes: Applying Bootstrap ...", "url": "https://files.eric.ed.gov/fulltext/EJ1094191.pdf"}, {"title": "GitHub - GRousselet/bootcorci: Bootstrap correlation confidence intervals", "url": "https://github.com/GRousselet/bootcorci"}, {"title": "Bootstrapping Correlations", "url": "https://www.uvm.edu/~statdhtx/StatPages/Randomization%20Tests/BootstCorr/bootstrapping_correlations.html"}, {"title": "pingouin.compute_bootci — pingouin 0.5.5 documentation", "url": "https://pingouin-stats.org/build/html/generated/pingouin.compute_bootci.html"}, {"title": "Bootstrap technique to study correlation between neutron skin thickness   and the slope of symmetry energy in atomic nuclei", "url": "https://arxiv.org/pdf/1711.01190"}, {"title": "The Assessment of Performance of Correlation Estimates in Discrete   Bivariate Distributions Using Bootstrap Methodology", "url": "https://arxiv.org/pdf/1511.01677"}, {"title": "RESI: An R Package for Robust Effect Sizes", "url": "https://arxiv.org/pdf/2302.12345"}, {"title": "Method and system for the statistical control of industrial processes", "url": "https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7248998"}]}, "I've found search results on bootstrap confidence intervals for Pearson correlations and statistical testing. Here's a summary of the key findings:\n\n## Bootstrap Confidence Intervals for Pearson Correlation\n\nWhen testing a null hypothesis of zero correlation, if the 95% confidence interval of a sample correlation does not include zero, we reject the null hypothesis at the 5% level of significance (two-tailed). If the interval includes zero, we conclude that there is insufficient evidence to reject the null hypothesis.\n\n## Advantages of Bootstrap Methods\n\nBootstrap confidence intervals provide a test that does not rely on bivariate normality of the data. Additionally, the Non-Parametric Bootstrap method can be applied to assess the error bars of Pearson and Spearman correlation estimators, with the main advantage being the production of robust confidence intervals that make results independent of the particular choice of the input data set used.\n\n## Methods for Confidence Intervals\n\nOne popular way to form the confidence interval for a Pearson's r is to use Fisher's z transformation. However, the BCα family of confidence intervals exhibited great stability under all circumstances, and the same is true for Fisher's transformation, regardless of the estimator used (parametric or not).\n\n## Sample Size Effects\n\nLarger samples will have narrower confidence intervals, while smaller samples will have wider intervals, suggesting better estimation of the true value of the correlation in the population when a larger sample size is used."], "durationSeconds": 6.516958575, "searchCount": 1}
```

### [15] TOOL RESULT — WebSearch · 2026-06-26 00:33:01 UTC

```
{"query": "multi-task benchmark evaluation stratified analysis accuracy comparison", "results": [{"tool_use_id": "srvtoolu_01S1cqkP2kavW59uSH5SKt2q", "content": [{"title": "EpiBench: Benchmarking Multi-turn Research Workflows for Multimodal Agents", "url": "https://arxiv.org/html/2604.05557v1"}, {"title": "(PDF) An Approach to Multiple Comparison Benchmark Evaluations that is Stable Under Manipulation of the Comparate Set", "url": "https://www.researchgate.net/publication/370949693_An_Approach_to_Multiple_Comparison_Benchmark_Evaluations_that_is_Stable_Under_Manipulation_of_the_Comparate_Set"}, {"title": "Comprehensive Evaluation of Large Language Models on Software Engineering Tasks: A Multi-Task Benchmark", "url": "https://arxiv.org/html/2602.07079v1"}, {"title": "An Approach to Multiple Comparison Benchmark", "url": "https://arxiv.org/pdf/2305.11921"}, {"title": "Task-Stratified Analysis Methods", "url": "https://www.emergentmind.com/topics/task-stratified-analysis"}, {"title": "GLUE: A MULTI-TASK BENCHMARK AND ANALYSIS ...", "url": "https://openreview.net/pdf?id=rJ4km2R5t7"}, {"title": "Multitask Deep Learning for Accurate Risk Stratification and Prediction   of Next Steps for Coronary CT Angiography Patients", "url": "https://arxiv.org/pdf/2309.00330"}, {"title": "Attention-Enhanced Co-Interactive Fusion Network (AECIF-Net) for   Automated Structural Condition Assessment in Visual Inspection", "url": "https://arxiv.org/pdf/2307.07643"}]}, "I've performed a web search for \"multi-task benchmark evaluation stratified analysis accuracy comparison\". Here are the key findings:\n\n## Stratified Analysis in Multi-Task Benchmarking\n\nTask-stratified analysis refers to methodologies that dissect a complex evaluation problem into strata defined by task, task attribute, or contextual subpopulation, enabling analysts to uncover task-specific heterogeneity that would be obscured by aggregate methods. Recent research demonstrates that task-stratification yields deeper insight into algorithmic robustness, fair comparison, and the development of specialized and interpretable benchmarks in high-variance or high-dimensional settings.\n\n## Practical Implementation Examples\n\nRecent benchmarking studies implement stratified analysis in various ways:\n\n- **EpiBench**: Reports episode success rate, accuracy on the final turn, and accuracy on all non-final turns, stratified by difficulty.\n\n- **Software Engineering Tasks**: A comprehensive evaluation of 11 state-of-the-art LLMs covers bug fixing, feature development, refactoring, technical writing, and research synthesis with automated verification.\n\n- **GLUE Benchmark**: The benchmark shows per-task scores and a macro-average of those scores, using an unweighted average of metrics when tasks have multiple evaluation measures.\n\n## Multi-Level Performance Assessment\n\nHolistic analysis includes class-level comparison focusing on the model's performance in handling specific categories within each task, task-level comparison evaluating the multi-task model's accuracy in performing individual tasks, and model-level comparison assessing the overall performance."], "durationSeconds": 7.312419609000001, "searchCount": 1}
```

### [16] ASSISTANT · 2026-06-26 00:33:39 UTC

```
Now I have sufficient research context. Let me create a detailed, concrete evaluation plan based on the artifact direction and statistical best practices.
```

### [17] TOOL CALL — Write · 2026-06-26 00:33:39 UTC

````
File: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_plan/gen_plan_evaluation_1/.terminal_claude_agent_struct_out.json

{
  "title": "Statistical Evaluation of Girth-Accuracy Correlations",
  "summary": "Stratified bootstrap analysis of sparse attention masks testing whether higher girth correlates with multi-hop reasoning accuracy. Core metrics: Pearson r (girth vs accuracy) with 95% bootstrap CI by task type, accuracy differences (high-girth vs low-girth), and task-specificity confirmation (multi-hop shows correlation, single-hop does not).",
  "runpod_compute_profile": "cpu_heavy",
  "metrics_descriptions": "**Primary Metrics:**\n\n1. **Pearson Correlation (girth vs accuracy)** per task type\n   - Multi-hop tasks (CWE, VT): Compute r with 95% bootstrap CI (B=5000 resamples)\n   - Single-hop tasks (Passkey): Compute r with 95% bootstrap CI (B=5000 resamples)\n   - Method: Percentile bootstrap (resample indices with replacement, recompute r on each resample, extract 2.5th/97.5th percentiles)\n   - Interpretation: CI excludes zero → significant correlation; includes zero → no significant correlation\n\n2. **Accuracy Differences (high-girth vs low-girth)**\n   - High-girth group: all masks with girth ≥ 8\n   - Low-girth group: all masks with girth ≤ 6\n   - Compute difference: mean(high) - mean(low) per task\n   - 95% bootstrap CI (B=5000) on difference\n   - Interpretation: CI excludes zero on multi-hop → evidence for girth effect; CI includes zero on single-hop → effect is task-specific\n\n3. **Mean Accuracy ± SE per Mask-Task Pair**\n   - For each combination of mask type and task, compute mean accuracy and standard error\n   - If multiple seeds/runs: average accuracies; if single run: report raw accuracy with pooled SE across mask variants\n   - Summary table: mask_type | girth | density | acc_CWE | acc_VT | acc_Passkey | acc_mean_multihop | acc_mean_singlehop\n\n4. **Effect Size: Cohen's d (high-girth vs low-girth)**\n   - Compute d = (mean_high - mean_low) / pooled_std for each task type\n   - Interpretation: |d| ≥ 0.2 small effect, |d| ≥ 0.5 medium effect, |d| ≥ 0.8 large effect\n   - Report alongside CI on difference to contextualize practical significance\n\n5. **Monotonicity Check**\n   - Compute Spearman's ρ (girth vs accuracy) for each task type\n   - Test whether relationship is monotonically increasing (non-parametric alternative to Pearson)\n   - If Pearson r is high but Spearman ρ is low → non-monotone (contradicts hypothesis)\n   - Report both r and ρ to detect non-linearity or outlier effects\n\n6. **Hypothesis Verdict Summary**\n   - Boolean outcome for each success criterion: CONFIRM, DISCONFIRM, MIXED/INCONCLUSIVE\n   - CONFIRM: (a) r_multihop > 0.5 with CI excluding zero, (b) girth ≥ 8 shows ≥3% improvement on multi-hop with CI excluding zero, (c) r_singlehop ≈ 0 (CI includes zero), (d) Passkey flat across girth values\n   - DISCONFIRM: r < 0.3 on multi-hop with CI including zero, OR non-monotone relationship (Spearman ρ near zero but Pearson r > 0.3), OR high-girth and low-girth perform comparably on multi-hop\n   - MIXED: 0.3 < r < 0.5 on multi-hop, OR weak task-specificity (correlation present on both task types)\n\n7. **Robustness Checks**\n   - Jackknife on task level: drop one task at a time, recompute correlation to check if driven by outlier task\n   - Quantile analysis: report r at 25th, 50th, 75th percentile accuracy levels (robustness to different performance regimes)\n   - Outlier detection: flag any mask with extreme accuracy on either task type\n\n**Output Structure (eval_out.json):**\n```\n{\n  \"girth_accuracy_correlation\": {\n    \"multi_hop\": {\n      \"pearson_r\": <float>,\n      \"ci_lower\": <float>,\n      \"ci_upper\": <float>,\n      \"p_value\": <float>,\n      \"n_samples\": <int>,\n      \"tasks_included\": [\"CWE\", \"VT\"]\n    },\n    \"single_hop\": {\n      \"pearson_r\": <float>,\n      \"ci_lower\": <float>,\n      \"ci_upper\": <float>,\n      \"p_value\": <float>,\n      \"n_samples\": <int>,\n      \"tasks_included\": [\"Passkey\"]\n    }\n  },\n  \"accuracy_differences\": {\n    \"multi_hop\": {\n      \"high_girth_mean\": <float>,\n      \"low_girth_mean\": <float>,\n      \"difference\": <float>,\n      \"ci_lower\": <float>,\n      \"ci_upper\": <float>,\n      \"cohens_d\": <float>,\n      \"n_high_girth\": <int>,\n      \"n_low_girth\": <int>\n    },\n    \"single_hop\": {\n      \"high_girth_mean\": <float>,\n      \"low_girth_mean\": <float>,\n      \"difference\": <float>,\n      \"ci_lower\": <float>,\n      \"ci_upper\": <float>,\n      \"cohens_d\": <float>,\n      \"n_high_girth\": <int>,\n      \"n_low_girth\": <int>\n    }\n  },\n  \"summary_table\": [\n    {\n      \"mask_type\": <str>,\n      \"girth\": <int>,\n      \"density\": <float>,\n      \"acc_CWE\": <float>,\n      \"acc_VT\": <float>,\n      \"acc_Passkey\": <float>,\n      \"acc_mean_multihop\": <float>,\n      \"acc_mean_singlehop\": <float>\n    },\n    ...\n  ],\n  \"monotonicity_analysis\": {\n    \"multi_hop\": {\n      \"spearman_rho\": <float>,\n      \"spearman_p\": <float>,\n      \"pearson_r\": <float>,\n      \"pearson_p\": <float>,\n      \"interpretation\": <str>\n    },\n    \"single_hop\": {\n      \"spearman_rho\": <float>,\n      \"spearman_p\": <float>,\n      \"pearson_r\": <float>,\n      \"pearson_p\": <float>,\n      \"interpretation\": <str>\n    }\n  },\n  \"hypothesis_verdict\": {\n    \"primary_outcome\": \"CONFIRM\" | \"DISCONFIRM\" | \"MIXED\" | \"INCONCLUSIVE\",\n    \"criterion_1_multihop_correlation\": {\n      \"criterion\": \"r_multihop > 0.5 with CI excluding zero\",\n      \"satisfied\": <bool>,\n      \"actual_r\": <float>,\n      \"actual_ci\": [<float>, <float>]\n    },\n    \"criterion_2_accuracy_improvement\": {\n      \"criterion\": \"high-girth ≥3% improvement on multi-hop with CI excluding zero\",\n      \"satisfied\": <bool>,\n      \"actual_improvement_percent\": <float>,\n      \"actual_ci\": [<float>, <float>]\n    },\n    \"criterion_3_singlehop_flat\": {\n      \"criterion\": \"r_singlehop ≈ 0 (CI includes zero) and Passkey flat across girth\",\n      \"satisfied\": <bool>,\n      \"actual_r_singlehop\": <float>,\n      \"actual_ci\": [<float>, <float>],\n      \"passkey_mean_by_girth\": {<girth>: <acc>, ...}\n    },\n    \"criterion_4_monotonicity\": {\n      \"criterion\": \"no non-monotone relationship (Spearman ρ should match Pearson r trend)\",\n      \"satisfied\": <bool>,\n      \"actual_spearman_rho_multihop\": <float>,\n      \"actual_pearson_r_multihop\": <float>\n    }\n  },\n  \"narrative_interpretation\": <str>,\n  \"robustness_checks\": {\n    \"jackknife_task_sensitivity\": {\n      \"multi_hop_r_when_dropping_CWE\": <float>,\n      \"multi_hop_r_when_dropping_VT\": <float>,\n      \"change_in_r\": <float>\n    },\n    \"outlier_flags\": [<str>, ...],\n    \"quantile_analysis\": {\n      \"r_at_25th_percentile_accuracy\": <float>,\n      \"r_at_50th_percentile_accuracy\": <float>,\n      \"r_at_75th_percentile_accuracy\": <float>,\n      \"interpretation\": <str>\n    }\n  },\n  \"metadata\": {\n    \"bootstrap_resamples\": 5000,\n    \"confidence_level\": 0.95,\n    \"tasks_analyzed\": {\"multi_hop\": [\"CWE\", \"VT\"], \"single_hop\": [\"Passkey\"]},\n    \"high_girth_threshold\": 8,\n    \"low_girth_threshold\": 6,\n    \"min_improvement_percent\": 3.0,\n    \"min_correlation_threshold\": 0.5,\n    \"timestamp\": <str>\n  }\n}\n```",
  "metrics_justification": "**Why These Metrics Validate the Hypothesis:**\n\n1. **Pearson r (girth vs accuracy) is the core hypothesis test.** The hypothesis directly predicts a positive correlation between girth and multi-hop task accuracy. Stratifying by task type (multi-hop vs single-hop) tests the specificity claim: if girth benefits multi-hop reasoning but not simple retrieval, then r should be high on multi-hop but near zero on single-hop. A 95% bootstrap CI that excludes zero provides confidence without assuming normality of the correlation distribution (which is violated at small sample sizes or skewed accuracy distributions).\n\n2. **Accuracy differences (high-girth ≥ 8 vs low-girth ≤ 6) directly operationalize the success criterion** of \"≥3% improvement.\" By grouping masks into high and low girth bins at fixed density, we isolate the effect of girth structure independent of density variation. Bootstrap CI on the difference avoids parametric assumptions and properly accounts for variance when mask types or task distributions are heterogeneous.\n\n3. **Effect size (Cohen's d)** contextualizes whether the improvement is practically meaningful. A 5% accuracy gain with d=0.1 (tiny effect) is different from a 5% gain with d=1.0 (large effect). For machine learning benchmarks, effect size matters for understanding whether girth is a primary or secondary factor in task performance.\n\n4. **Monotonicity (Spearman ρ) catches non-linear relationships.** If Pearson r is high but masks show non-monotone accuracy (e.g., girth 4 and 12 perform well, but girth 6-10 perform poorly), the hypothesis fails. Spearman ρ detects this pattern without assuming linearity. A large divergence between Pearson and Spearman signals outlier effects or task-specific non-linearities.\n\n5. **Task-stratified analysis is essential for the specificity claim.** Aggregating multi-hop and single-hop tasks would obscure whether girth helps only multi-hop (hypothesis predicts this) or both equally. Reporting r separately for each task type directly tests the prediction that girth effects are specific to long-range reasoning, not generic attention robustness.\n\n6. **Robustness checks (jackknife, quantile analysis) expose methodological fragility.** If the correlation r depends critically on a single task (e.g., r drops from 0.7 to 0.3 when dropping one task), the finding is unstable and should be flagged. Quantile analysis checks whether the correlation holds across performance regimes (e.g., does girth matter more when models struggle or when they excel?).\n\n7. **Disconfirmation metrics are explicit:** r < 0.3, non-monotone relationships, and comparable performance across girth values on multi-hop tasks all provide falsifiable predictions. An honest evaluation that rules out girth as a primary factor (even a null or negative result) is scientifically valuable.\n\n**Why This Design is Appropriate for the Hypothesis:**\n\nThe hypothesis is fundamentally a **structural property claim**: girth of the attention mask (a graph-theoretic property) should predict task performance (an empirical outcome). Pearson correlation directly tests this claim. By stratifying by task type, we move beyond a naive aggregate test and examine whether girth effects are task-specific, as predicted by the theory (multi-hop reasoning benefits from cycle-free propagation, single-hop retrieval does not). The 3% improvement threshold is concrete and benchmarkable; bootstrap CIs provide rigorous confidence without parametric assumptions; and explicit disconfirmation criteria prevent post-hoc reinterpretation of weak results as confirmatory."
}
````

### [18] TOOL RESULT — Write · 2026-06-26 00:33:39 UTC

````
{"type": "create", "filePath": "/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_plan/gen_plan_evaluation_1/.terminal_claude_agent_struct_out.json", "content": "{\n  \"title\": \"Statistical Evaluation of Girth-Accuracy Correlations\",\n  \"summary\": \"Stratified bootstrap analysis of sparse attention masks testing whether higher girth correlates with multi-hop reasoning accuracy. Core metrics: Pearson r (girth vs accuracy) with 95% bootstrap CI by task type, accuracy differences (high-girth vs low-girth), and task-specificity confirmation (multi-hop shows correlation, single-hop does not).\",\n  \"runpod_compute_profile\": \"cpu_heavy\",\n  \"metrics_descriptions\": \"**Primary Metrics:**\\n\\n1. **Pearson Correlation (girth vs accuracy)** per task type\\n   - Multi-hop tasks (CWE, VT): Compute r with 95% bootstrap CI (B=5000 resamples)\\n   - Single-hop tasks (Passkey): Compute r with 95% bootstrap CI (B=5000 resamples)\\n   - Method: Percentile bootstrap (resample indices with replacement, recompute r on each resample, extract 2.5th/97.5th percentiles)\\n   - Interpretation: CI excludes zero → significant correlation; includes zero → no significant correlation\\n\\n2. **Accuracy Differences (high-girth vs low-girth)**\\n   - High-girth group: all masks with girth ≥ 8\\n   - Low-girth group: all masks with girth ≤ 6\\n   - Compute difference: mean(high) - mean(low) per task\\n   - 95% bootstrap CI (B=5000) on difference\\n   - Interpretation: CI excludes zero on multi-hop → evidence for girth effect; CI includes zero on single-hop → effect is task-specific\\n\\n3. **Mean Accuracy ± SE per Mask-Task Pair**\\n   - For each combination of mask type and task, compute mean accuracy and standard error\\n   - If multiple seeds/runs: average accuracies; if single run: report raw accuracy with pooled SE across mask variants\\n   - Summary table: mask_type | girth | density | acc_CWE | acc_VT | acc_Passkey | acc_mean_multihop | acc_mean_singlehop\\n\\n4. **Effect Size: Cohen's d (high-girth vs low-girth)**\\n   - Compute d = (mean_high - mean_low) / pooled_std for each task type\\n   - Interpretation: |d| ≥ 0.2 small effect, |d| ≥ 0.5 medium effect, |d| ≥ 0.8 large effect\\n   - Report alongside CI on difference to contextualize practical significance\\n\\n5. **Monotonicity Check**\\n   - Compute Spearman's ρ (girth vs accuracy) for each task type\\n   - Test whether relationship is monotonically increasing (non-parametric alternative to Pearson)\\n   - If Pearson r is high but Spearman ρ is low → non-monotone (contradicts hypothesis)\\n   - Report both r and ρ to detect non-linearity or outlier effects\\n\\n6. **Hypothesis Verdict Summary**\\n   - Boolean outcome for each success criterion: CONFIRM, DISCONFIRM, MIXED/INCONCLUSIVE\\n   - CONFIRM: (a) r_multihop > 0.5 with CI excluding zero, (b) girth ≥ 8 shows ≥3% improvement on multi-hop with CI excluding zero, (c) r_singlehop ≈ 0 (CI includes zero), (d) Passkey flat across girth values\\n   - DISCONFIRM: r < 0.3 on multi-hop with CI including zero, OR non-monotone relationship (Spearman ρ near zero but Pearson r > 0.3), OR high-girth and low-girth perform comparably on multi-hop\\n   - MIXED: 0.3 < r < 0.5 on multi-hop, OR weak task-specificity (correlation present on both task types)\\n\\n7. **Robustness Checks**\\n   - Jackknife on task level: drop one task at a time, recompute correlation to check if driven by outlier task\\n   - Quantile analysis: report r at 25th, 50th, 75th percentile accuracy levels (robustness to different performance regimes)\\n   - Outlier detection: flag any mask with extreme accuracy on either task type\\n\\n**Output Structure (eval_out.json):**\\n```\\n{\\n  \\\"girth_accuracy_correlation\\\": {\\n    \\\"multi_hop\\\": {\\n      \\\"pearson_r\\\": <float>,\\n      \\\"ci_lower\\\": <float>,\\n      \\\"ci_upper\\\": <float>,\\n      \\\"p_value\\\": <float>,\\n      \\\"n_samples\\\": <int>,\\n      \\\"tasks_included\\\": [\\\"CWE\\\", \\\"VT\\\"]\\n    },\\n    \\\"single_hop\\\": {\\n      \\\"pearson_r\\\": <float>,\\n      \\\"ci_lower\\\": <float>,\\n      \\\"ci_upper\\\": <float>,\\n      \\\"p_value\\\": <float>,\\n      \\\"n_samples\\\": <int>,\\n      \\\"tasks_included\\\": [\\\"Passkey\\\"]\\n    }\\n  },\\n  \\\"accuracy_differences\\\": {\\n    \\\"multi_hop\\\": {\\n      \\\"high_girth_mean\\\": <float>,\\n      \\\"low_girth_mean\\\": <float>,\\n      \\\"difference\\\": <float>,\\n      \\\"ci_lower\\\": <float>,\\n      \\\"ci_upper\\\": <float>,\\n      \\\"cohens_d\\\": <float>,\\n      \\\"n_high_girth\\\": <int>,\\n      \\\"n_low_girth\\\": <int>\\n    },\\n    \\\"single_hop\\\": {\\n      \\\"high_girth_mean\\\": <float>,\\n      \\\"low_girth_mean\\\": <float>,\\n      \\\"difference\\\": <float>,\\n      \\\"ci_lower\\\": <float>,\\n      \\\"ci_upper\\\": <float>,\\n      \\\"cohens_d\\\": <float>,\\n      \\\"n_high_girth\\\": <int>,\\n      \\\"n_low_girth\\\": <int>\\n    }\\n  },\\n  \\\"summary_table\\\": [\\n    {\\n      \\\"mask_type\\\": <str>,\\n      \\\"girth\\\": <int>,\\n      \\\"density\\\": <float>,\\n      \\\"acc_CWE\\\": <float>,\\n      \\\"acc_VT\\\": <float>,\\n      \\\"acc_Passkey\\\": <float>,\\n      \\\"acc_mean_multihop\\\": <float>,\\n      \\\"acc_mean_singlehop\\\": <float>\\n    },\\n    ...\\n  ],\\n  \\\"monotonicity_analysis\\\": {\\n    \\\"multi_hop\\\": {\\n      \\\"spearman_rho\\\": <float>,\\n      \\\"spearman_p\\\": <float>,\\n      \\\"pearson_r\\\": <float>,\\n      \\\"pearson_p\\\": <float>,\\n      \\\"interpretation\\\": <str>\\n    },\\n    \\\"single_hop\\\": {\\n      \\\"spearman_rho\\\": <float>,\\n      \\\"spearman_p\\\": <float>,\\n      \\\"pearson_r\\\": <float>,\\n      \\\"pearson_p\\\": <float>,\\n      \\\"interpretation\\\": <str>\\n    }\\n  },\\n  \\\"hypothesis_verdict\\\": {\\n    \\\"primary_outcome\\\": \\\"CONFIRM\\\" | \\\"DISCONFIRM\\\" | \\\"MIXED\\\" | \\\"INCONCLUSIVE\\\",\\n    \\\"criterion_1_multihop_correlation\\\": {\\n      \\\"criterion\\\": \\\"r_multihop > 0.5 with CI excluding zero\\\",\\n      \\\"satisfied\\\": <bool>,\\n      \\\"actual_r\\\": <float>,\\n      \\\"actual_ci\\\": [<float>, <float>]\\n    },\\n    \\\"criterion_2_accuracy_improvement\\\": {\\n      \\\"criterion\\\": \\\"high-girth ≥3% improvement on multi-hop with CI excluding zero\\\",\\n      \\\"satisfied\\\": <bool>,\\n      \\\"actual_improvement_percent\\\": <float>,\\n      \\\"actual_ci\\\": [<float>, <float>]\\n    },\\n    \\\"criterion_3_singlehop_flat\\\": {\\n      \\\"criterion\\\": \\\"r_singlehop ≈ 0 (CI includes zero) and Passkey flat across girth\\\",\\n      \\\"satisfied\\\": <bool>,\\n      \\\"actual_r_singlehop\\\": <float>,\\n      \\\"actual_ci\\\": [<float>, <float>],\\n      \\\"passkey_mean_by_girth\\\": {<girth>: <acc>, ...}\\n    },\\n    \\\"criterion_4_monotonicity\\\": {\\n      \\\"criterion\\\": \\\"no non-monotone relationship (Spearman ρ should match Pearson r trend)\\\",\\n      \\\"satisfied\\\": <bool>,\\n      \\\"actual_spearman_rho_multihop\\\": <float>,\\n      \\\"actual_pearson_r_multihop\\\": <float>\\n    }\\n  },\\n  \\\"narrative_interpretation\\\": <str>,\\n  \\\"robustness_checks\\\": {\\n    \\\"jackknife_task_sensitivity\\\": {\\n      \\\"multi_hop_r_when_dropping_CWE\\\": <float>,\\n      \\\"multi_hop_r_when_dropping_VT\\\": <float>,\\n      \\\"change_in_r\\\": <float>\\n    },\\n    \\\"outlier_flags\\\": [<str>, ...],\\n    \\\"quantile_analysis\\\": {\\n      \\\"r_at_25th_percentile_accuracy\\\": <float>,\\n      \\\"r_at_50th_percentile_accuracy\\\": <float>,\\n      \\\"r_at_75th_percentile_accuracy\\\": <float>,\\n      \\\"interpretation\\\": <str>\\n    }\\n  },\\n  \\\"metadata\\\": {\\n    \\\"bootstrap_resamples\\\": 5000,\\n    \\\"confidence_level\\\": 0.95,\\n    \\\"tasks_analyzed\\\": {\\\"multi_hop\\\": [\\\"CWE\\\", \\\"VT\\\"], \\\"single_hop\\\": [\\\"Passkey\\\"]},\\n    \\\"high_girth_threshold\\\": 8,\\n    \\\"low_girth_threshold\\\": 6,\\n    \\\"min_improvement_percent\\\": 3.0,\\n    \\\"min_correlation_threshold\\\": 0.5,\\n    \\\"timestamp\\\": <str>\\n  }\\n}\\n```\",\n  \"metrics_justification\": \"**Why These Metrics Validate the Hypothesis:**\\n\\n1. **Pearson r (girth vs accuracy) is the core hypothesis test.** The hypothesis directly predicts a positive correlation between girth and multi-hop task accuracy. Stratifying by task type (multi-hop vs single-hop) tests the specificity claim: if girth benefits multi-hop reasoning but not simple retrieval, then r should be high on multi-hop but near zero on single-hop. A 95% bootstrap CI that excludes zero provides confidence without assuming normality of the correlation distribution (which is violated at small sample sizes or skewed accuracy distributions).\\n\\n2. **Accuracy differences (high-girth ≥ 8 vs low-girth ≤ 6) directly operationalize the success criterion** of \\\"≥3% improvement.\\\" By grouping masks into high and low girth bins at fixed density, we isolate the effect of girth structure independent of density variation. Bootstrap CI on the difference avoids parametric assumptions and properly accounts for variance when mask types or task distributions are heterogeneous.\\n\\n3. **Effect size (Cohen's d)** contextualizes whether the improvement is practically meaningful. A 5% accuracy gain with d=0.1 (tiny effect) is different from a 5% gain with d=1.0 (large effect). For machine learning benchmarks, effect size matters for understanding whether girth is a primary or secondary factor in task performance.\\n\\n4. **Monotonicity (Spearman ρ) catches non-linear relationships.** If Pearson r is high but masks show non-monotone accuracy (e.g., girth 4 and 12 perform well, but girth 6-10 perform poorly), the hypothesis fails. Spearman ρ detects this pattern without assuming linearity. A large divergence between Pearson and Spearman signals outlier effects or task-specific non-linearities.\\n\\n5. **Task-stratified analysis is essential for the specificity claim.** Aggregating multi-hop and single-hop tasks would obscure whether girth helps only multi-hop (hypothesis predicts this) or both equally. Reporting r separately for each task type directly tests the prediction that girth effects are specific to long-range reasoning, not generic attention robustness.\\n\\n6. **Robustness checks (jackknife, quantile analysis) expose methodological fragility.** If the correlation r depends critically on a single task (e.g., r drops from 0.7 to 0.3 when dropping one task), the finding is unstable and should be flagged. Quantile analysis checks whether the correlation holds across performance regimes (e.g., does girth matter more when models struggle or when they excel?).\\n\\n7. **Disconfirmation metrics are explicit:** r < 0.3, non-monotone relationships, and comparable performance across girth values on multi-hop tasks all provide falsifiable predictions. An honest evaluation that rules out girth as a primary factor (even a null or negative result) is scientifically valuable.\\n\\n**Why This Design is Appropriate for the Hypothesis:**\\n\\nThe hypothesis is fundamentally a **structural property claim**: girth of the attention mask (a graph-theoretic property) should predict task performance (an empirical outcome). Pearson correlation directly tests this claim. By stratifying by task type, we move beyond a naive aggregate test and examine whether girth effects are task-specific, as predicted by the theory (multi-hop reasoning benefits from cycle-free propagation, single-hop retrieval does not). The 3% improvement threshold is concrete and benchmarkable; bootstrap CIs provide rigorous confidence without parametric assumptions; and explicit disconfirmation criteria prevent post-hoc reinterpretation of weak results as confirmatory.\"\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
````

### [19] ASSISTANT · 2026-06-26 00:33:46 UTC

```
Perfect. I've created a comprehensive, actionable evaluation plan. Here's what I've delivered:

## Plan Summary

**Title:** "Statistical Evaluation of Girth-Accuracy Correlations"

**Core Strategy:**
1. **Stratified bootstrap analysis** — compute Pearson correlation (girth vs accuracy) separately for multi-hop (CWE, VT) and single-hop (Passkey) tasks with 95% bootstrap CIs (B=5000 resamples)
2. **Accuracy improvement testing** — compare high-girth (≥8) vs low-girth (≤6) masks at equivalent density, compute differences with bootstrap CIs and Cohen's d
3. **Task-specificity validation** — confirm that multi-hop tasks show strong correlation (r > 0.5, CI excludes zero) while single-hop tasks show no correlation (r ≈ 0, CI includes zero)
4. **Robustness checks** — jackknife over tasks, quantile analysis across performance regimes, monotonicity testing (Spearman ρ vs Pearson r)

**Key Metrics:**
- Pearson r with percentile bootstrap CIs (tests core hypothesis)
- Accuracy differences ± 95% CI (operationalizes ≥3% improvement criterion)
- Cohen's d effect size (contextualizes practical significance)
- Spearman ρ (detects non-monotone relationships)
- Explicit CONFIRM/DISCONFIRM/MIXED verdicts against four success criteria

**Why This Design:**
- **Statistically rigorous:** Bootstrap CIs make no normality assumptions, appropriate for benchmark accuracy distributions
- **Theoretically aligned:** Pearson r directly tests the structure-to-performance prediction; task stratification tests the specificity claim that girth benefits multi-hop but not retrieval
- **Falsifiable:** Non-monotone relationships, missing task-specificity, or r < 0.3 with CI including zero all disconfirm the hypothesis
- **Honest evaluation:** Treats null/negative results as scientifically valuable (rules out girth as a primary factor)

The plan is concrete enough for an executor to implement immediately—all metrics are formally defined, the JSON output schema is specified, and thresholds/criteria are explicit.

**Compute Profile:** `cpu_heavy` — bootstrap with B=5000 resamples over potentially multiple tasks/mask types requires modest CPU parallelism and memory for correlation matrices.

Sources:
- [Bootstrap Confidence Intervals (Springer Nature)](https://link.springer.com/article/10.3758/s13428-022-01808-5)
- [Pingouin Bootstrap CI Documentation](https://pingouin-stats.org/build/html/generated/pingouin.compute_bootci.html)
- [GLUE Multi-Task Benchmark](https://openreview.net/pdf?id=rJ4km2R5t7)
- [Task-Stratified Analysis Methods](https://www.emergentmind.com/topics/task-stratified-analysis)
```
