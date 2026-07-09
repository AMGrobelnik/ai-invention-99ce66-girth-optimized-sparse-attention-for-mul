# gen_plan_experiment_1 — test_idea

> Phase: `invention_loop` · round 2 · `gen_plan`
> Run: `run_Yetsvn0grQOu` — Sparse Long Text Attention
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `gen_plan_experiment_1` (terminal_claude_agent, claude-haiku-4-5)

### [1] CONFIG · 2026-06-26 00:32:21 UTC

```
model: claude-haiku-4-5 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_plan/gen_plan_experiment_1
```

### [2] SYSTEM-USER prompt · 2026-06-26 00:32:33 UTC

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
You are expanding an artifact direction of type: EXPERIMENT

EXPERIMENT
Run code to test hypotheses, implement methods, and collect empirical results.
Runtime: Python 3.12, UV (any pip package), isolated workspace, gradual scaling (mini → full data).
Tools: Full shell/Python/filesystem access, the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text), and other skills.
Skills: aii-json (schema validation), aii-openrouter-llms (call any LLM — GPT, Gemini, Llama, etc.), domain-specific as needed.
Capabilities: Implement and run any code-based experiment, compare method vs baselines.
Deps: REQUIRED at least one DATASET | OPTIONAL RESEARCH for methodology guidance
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

The experiment executor has 6h total (including writing code, debugging, testing, and fixing errors).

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

id: experiment_iter2_dir2
type: experiment
objective: >-
  Implement Phase 1-2 of the experimental plan: construct and measure girth of 4-5 sparse attention mask variants, apply them
  to a pre-trained LLM at inference time, and evaluate on RULER multi-hop (CWE, VT) and single-hop (Passkey) benchmarks to
  obtain empirical girth-accuracy measurements.
approach: >-
  Python implementation: (1) Mask generators at fixed density k/n≈0.06: (a) random d-regular bipartite (low expected girth
  ~4, as baseline); (b) PEG (Progressive Edge Growth, greedy algorithm maximizing local girth around each node, target girth
  ~8–10); (c) algebraic construction if computable (incidence graph of projective plane over GF(q), theoretical girth exactly
  6) or fallback to random with multiple seeds. (2) Girth measurement: BFS from every node to find shortest cycle; verify
  Moore bound lower bounds match theory. Output {mask_type, girth_measured, params} for each. (3) Model + attention injection:
  Load Llama-2-7B or Llama-3-8B-Instruct via HuggingFace (or fallback to Pythia-7B for speed). Implement custom attention
  forward hook to apply static sparse mask at all layers without fine-tuning. (4) Benchmark: Download RULER from EleutherAI/RULER
  (HuggingFace); extract mini-version: CWE (multi-hop counting), VT (varying tokens), Passkey (single-hop needle-in-haystack).
  ~100 examples per task for rapid iteration. (5) Inference: Run all mask variants + baselines (sliding window girth-4, random,
  full attention oracle) on CWE, VT, Passkey. Measure accuracy per task-mask pair. (6) Output method_out.json: {mask_type,
  construction_method, girth_measured, task_id, task_type, accuracy, sequence_length, model, seed}. Include scatter plots:
  girth vs accuracy (separate plots for multi-hop and single-hop tasks) to visually inspect correlation strength and task-specificity.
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

EXPERIMENT executor scope:
  Output: method_out.json with results (metrics, predictions, analysis) — the core computational work
  DOES: Implement and run methods/algorithms, compute metrics, compare approaches, produce quantitative results
  DOES NOT: Collect new datasets (depends on DATASET artifacts for input data), write formal proofs
  This is the right artifact for any code that processes data and produces results
</artifact_executor_scope>

<artifact_planning_rules>
EXPERIMENT: Must depend on at least one DATASET. Define clear metrics and baselines before running. Consider trying multiple method variations rather than a single approach.
</artifact_planning_rules>

<compute_profiles>
Choose the compute profile this artifact needs for execution.
Available profiles for experiment artifacts:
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
  "description": "Plan for an EXPERIMENT artifact.",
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
    "implementation_pseudocode": {
      "description": "High-level pseudocode for the experiment implementation",
      "title": "Implementation Pseudocode",
      "type": "string"
    },
    "fallback_plan": {
      "description": "What to do if the primary approach fails - alternative methods, simplified versions",
      "title": "Fallback Plan",
      "type": "string"
    },
    "testing_plan": {
      "description": "How to validate the experiment works: start with small/fast tests, look for confirmation signals before running full-scale experiments",
      "title": "Testing Plan",
      "type": "string"
    }
  },
  "required": [
    "title",
    "implementation_pseudocode",
    "fallback_plan",
    "testing_plan"
  ],
  "title": "ExperimentPlan",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [3] HUMAN-USER prompt · 2026-06-26 00:32:33 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```

### [4] ASSISTANT · 2026-06-26 00:32:43 UTC

```
I'll plan this experiment carefully by researching the technical components, then write a detailed actionable plan for the executor.
```

### [5] TOOL CALL — Skill · 2026-06-26 00:32:43 UTC

```
aii-web-tools
```

### [6] TOOL RESULT — Skill · 2026-06-26 00:32:43 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [7] TOOL CALL — Skill · 2026-06-26 00:32:43 UTC

```
aii-web-tools
```

### [8] TOOL RESULT — Skill · 2026-06-26 00:32:43 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [9] TOOL CALL — Skill · 2026-06-26 00:32:43 UTC

```
aii-web-tools
```

### [10] TOOL RESULT — Skill · 2026-06-26 00:32:43 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [11] ASSISTANT · 2026-06-26 00:32:46 UTC

```
I'll load the built-in web tools and conduct targeted research on the key components.
```

### [12] TOOL CALL — ToolSearch · 2026-06-26 00:32:46 UTC

```
{'query': 'select:WebSearch,WebFetch', 'max_results': 2}
```

### [13] TOOL RESULT — ToolSearch · 2026-06-26 00:32:46 UTC

```
{"matches": ["WebSearch", "WebFetch"], "query": "select:WebSearch,WebFetch", "total_deferred_tools": 21}
```

### [14] TOOL CALL — WebSearch · 2026-06-26 00:32:50 UTC

```
RULER benchmark CWE VT Passkey EleutherAI 2024
```

### [15] TOOL CALL — WebSearch · 2026-06-26 00:32:50 UTC

```
PEG algorithm Progressive Edge Growth LDPC Tanner graph
```

### [16] TOOL CALL — WebSearch · 2026-06-26 00:32:50 UTC

```
sparse attention mask HuggingFace transformers forward hook custom
```

### [17] TOOL RESULT — WebSearch · 2026-06-26 00:32:58 UTC

```
{"query": "RULER benchmark CWE VT Passkey EleutherAI 2024", "results": [{"tool_use_id": "srvtoolu_01G4eKFty3KXcGVzG3QFbeDi", "content": [{"title": "From 128K to 4M: Efficient Training of Ultra-Long Context Large Language   Models", "url": "https://arxiv.org/pdf/2504.06214"}, {"title": "lm-evaluation-harness/lm_eval/tasks/ruler/README.md at main · EleutherAI/lm-evaluation-harness", "url": "https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/ruler/README.md"}, {"title": "LycheeDecode: Accelerating Long-Context LLM Inference via Hybrid-Head Sparse Decoding", "url": "https://arxiv.org/pdf/2602.04541"}, {"title": "Published as a conference paper at COLM 2024", "url": "https://arxiv.org/pdf/2404.06654"}, {"title": "GRKV: Global Regression for Training-Free KV Cache Compression in Long-Context LLMs", "url": "https://arxiv.org/html/2605.31105"}, {"title": "The Sparse Frontier: Sparse Attention Trade-offs in Transformer LLMs", "url": "https://arxiv.org/pdf/2504.17768"}, {"title": "HeadInfer: Memory-Efficient LLM Inference by Head-wise Offloading", "url": "https://arxiv.org/pdf/2502.12574"}, {"title": "Predicting Future Utility: Global Combinatorial Optimization for Task-Agnostic KV Cache Eviction", "url": "https://arxiv.org/pdf/2602.08585"}, {"title": "Ada-KV: Optimizing KV Cache Eviction by Adaptive Budget Allocation for Efficient LLM Inference", "url": "https://arxiv.org/pdf/2407.11550"}, {"title": "SEAL: Scaling to Emphasize Attention for Long-Context Retrieval", "url": "https://arxiv.org/pdf/2501.15225"}]}, "Based on the search results, here's what I found about the RULER benchmark and its components:\n\n## RULER Benchmark Overview\n\nRULER is a benchmark that assesses long-context language models by generating synthetic examples with configurable sequence lengths across four task categories. RULER includes diverse task domains beyond retrieval, reduces reliance on parametric knowledge with synthetic input, and offers flexibility to control the contexts for different sequence lengths and task complexities.\n\n## Task Categories\n\nThe benchmark includes several categories of tasks:\n\n1. **Retrieval Tasks**: Extending the vanilla NIAH, this category includes Single NIAH (S-NIAH), Multi-keys NIAH (MK-NIAH), Multi-values NIAH (MV-NIAH), and Multi-queries NIAH (MQ-NIAH), which test the model's robustness against distractors and its ability to retrieve diverse types and quantities of needles. The Needle in a Haystack passkey retrieval test evaluates models up to various token context lengths, with models achieving 100% accuracy across all input lengths and depths, showing strong long-context retrieval capability.\n\n2. **Multi-hop Tracing (VT - Variable Tracking)**: To evaluate coreference chain resolution, RULER utilizes a Variable Tracking (VT) task, requiring the model to trace variable assignment chains across the long context.\n\n3. **Aggregation Tasks**:\n   - **CWE (Common Word Extraction)**: Identify the 10 most frequent words (appearing 30 times each) among distractor words (appearing 3 times each), sampled from a vocabulary of ~9,000 English words.\n   - **FWE (Frequent Words Extraction)**: Similar aggregation task with different word distributions\n\n4. **Question Answering (QA)**: This domain uses augmented versions of SQuAD and HotpotQA with inserted distractors to simulate long-context question answering scenarios.\n\nThe Ruler benchmark is a recent synthetic benchmark suite that includes 13 complex tasks in four main categories, with each context length variation including 2,600 examples, with tests conducted at 4K, 8K, 16K, 32K, 64K, and 128K tokens."], "durationSeconds": 10.331593841000002, "searchCount": 1}
```

### [18] TOOL RESULT — WebSearch · 2026-06-26 00:32:58 UTC

```
{"query": "PEG algorithm Progressive Edge Growth LDPC Tanner graph", "results": [{"tool_use_id": "srvtoolu_01RgJakpa7eSLyJ4SvrfxT2t", "content": [{"title": "Regular and irregular progressive edge-growth Tanner graphs | Request PDF", "url": "https://www.researchgate.net/publication/3085299_Regular_and_irregular_progressive_edge-growth_Tanner_graphs"}, {"title": "Regular and irregular progressive edge-growth tanner graphs for IEEE Trans. Inf. Theory - IBM Research", "url": "https://research.ibm.com/publications/regular-and-irregular-progressive-edge-growth-tanner-graphs"}, {"title": "Generalized Adaptive Network Coded Cooperation (GANCC): A Unified   Framework for Network Coding and Channel Coding", "url": "https://arxiv.org/pdf/1002.3629"}, {"title": "Generating LDPC Tanner Graphs using the Progressive Edge Growth (PEG) Algorithm · Issue #70 · quantumgizmos/ldpc", "url": "https://github.com/quantumgizmos/ldpc/issues/70"}, {"title": "(PDF) Regular and Irregular Progressive Edge-Growth Tanner Graphs", "url": "https://www.researchgate.net/publication/2567034_Regular_and_Irregular_Progressive_Edge-Growth_Tanner_Graphs"}, {"title": "Strong Secrecy on the Binary Erasure Wiretap Channel Using Large-Girth   LDPC Codes", "url": "https://arxiv.org/pdf/1009.3130"}, {"title": "Binary Diversity for Non-Binary LDPC Codes over the Rayleigh Channel", "url": "https://arxiv.org/pdf/1301.4444"}, {"title": "GitHub - uzum/ldpc-peg: Implementation of Progressive Edge Growth algorithm in Tanner Graphs for short cycle free LDPC code construction · GitHub", "url": "https://github.com/uzum/ldpc-peg"}, {"title": "Scheduled-PEG construction of LDPC codes for Upper-Layer FEC", "url": "https://arxiv.org/pdf/1103.2690"}]}, "Based on the search results, here's what I found about the PEG algorithm, Progressive Edge Growth, LDPC codes, and Tanner graphs:\n\n## Overview\n\nThe Progressive Edge-Growth (PEG) algorithm is a method for constructing Tanner graphs having a large girth by establishing edges or connections between symbol and check nodes in an edge-by-edge manner.\n\n## Purpose and Benefits\n\nThe PEG algorithm constructs a Tanner graph by connecting variable nodes to check nodes in a way that maximizes the local girth, thereby avoiding short cycles. The main decoding algorithms (belief propagation, message passing) for LDPC codes heavily depend on the lack of short cycles in their parity check matrix.\n\n## How It Works\n\nThe PEG method builds the Tanner graph one edge at a time by choosing check nodes that are furthest (in graph distance) from the variable node being connected, while prioritising low-degree check nodes, to maintain degree regularity or a desired degree distribution.\n\n## Performance\n\nThe PEG algorithm is a powerful algorithm to generate good short-block-length LDPC codes. The PEG construction attains essentially the same girth as Gallager's explicit construction for regular graphs, both of which meet or exceed the Erdos-Sachs bound.\n\n## Related Variations\n\nSimple variations of the PEG algorithm can also be applied to generate linear-time encodeable LDPC codes."], "durationSeconds": 9.866444553000001, "searchCount": 1}
```

### [19] TOOL RESULT — WebSearch · 2026-06-26 00:33:00 UTC

```
{"query": "sparse attention mask HuggingFace transformers forward hook custom", "results": [{"tool_use_id": "srvtoolu_01BaMtMULxNPFJ5qVWfKcEET", "content": [{"title": "ReGATE: Learning Faster and Better with Fewer Tokens in MLLMs", "url": "https://arxiv.org/pdf/2507.21420"}, {"title": "custom 4d attention_mask as transformers .forward() argument · Issue #27493 · huggingface/transformers", "url": "https://github.com/huggingface/transformers/issues/27493"}, {"title": "4D masks support in Transformers", "url": "https://huggingface.co/blog/poedator/4d-masks"}, {"title": "Attention Interface · Hugging Face", "url": "https://huggingface.co/docs/transformers/v4.57.2/attention_interface"}, {"title": "Attention mask shape (custom attention masking) - 🤗Transformers - Hugging Face Forums", "url": "https://discuss.huggingface.co/t/attention-mask-shape-custom-attention-masking/104272"}, {"title": "Training a model with custom attention masks in each layer - 🤗Transformers - Hugging Face Forums", "url": "https://discuss.huggingface.co/t/training-a-model-with-custom-attention-masks-in-each-layer/64824"}, {"title": "Attention backends - Transformers", "url": "https://huggingface.co/docs/transformers/attention_interface"}, {"title": "Dynamic Token-Pass Transformers for Semantic Segmentation", "url": "https://arxiv.org/pdf/2308.01944"}, {"title": "AllShowers: One model for all calorimeter showers", "url": "https://arxiv.org/pdf/2601.11716"}]}, "Based on the search results, here's what I found about sparse attention masks, HuggingFace Transformers, and custom forward hooks:\n\n## Key Findings:\n\n**Sparse Attention Implementation:**\nSparse attention can be implemented by passing the mask directly as the attention mask to flash attention routines and by zeroing out the hidden states of pruned tokens. This implementation integrates seamlessly into popular libraries, such as HuggingFace Transformers, and remains compatible with pre-trained weights.\n\n**Custom 4D Attention Masks:**\nWith recently merged PRs, transformers can now accept custom 4D attention masks as arguments to .forward() method. Techniques that previously required custom forward functions for manipulating token attention can now be streamlined using 4D attention masks, rather than providing fine manipulation of tokens' attention.\n\n**Custom Attention Functions with Forward Hooks:**\nYou can customize the attention function to execute custom logic for each layer while registering the appropriate attention mask function to maintain masking in the original implementation. HuggingFace Transformers provides an AttentionInterface where you can register custom attention functions alongside corresponding mask formatters through the AttentionMaskInterface.\n\nThe results show that modern HuggingFace Transformers supports both sparse attention patterns through custom masks and extensible attention functions via registering custom implementations."], "durationSeconds": 9.824946619999999, "searchCount": 1}
```

### [20] TOOL CALL — WebFetch · 2026-06-26 00:33:06 UTC

```
URL: https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/ruler/README.md
Prompt: What are the exact task definitions for CWE, VT, and Passkey in RULER? How many examples per task? What metrics are used?
```

### [21] TOOL CALL — WebFetch · 2026-06-26 00:33:06 UTC

```
URL: https://arxiv.org/pdf/2404.06654
Prompt: What is RULER benchmark? How are CWE, VT, and Passkey tasks defined? What are typical accuracy scores?
```

### [22] TOOL CALL — WebFetch · 2026-06-26 00:33:06 UTC

```
URL: https://huggingface.co/docs/transformers/v4.57.2/attention_interface
Prompt: How do you implement custom attention masks in HuggingFace transformers? Can you apply sparse masks without fine-tuning?
```

### [23] TOOL RESULT — WebFetch · 2026-06-26 00:33:06 UTC

````
{"bytes": 8796, "code": 200, "codeText": "OK", "result": "# Attention Interface\n\nThis page describes how to use the `AttentionInterface` in order to register custom attention functions to use with\nsupported models.\n\n## Customizing attention function\n\nMost recent models can now switch from one attention function used in the Attention layer to the other, thanks to a simple mapping.\nBy default, we provide the implementation for [`sdpa`](https://pytorch.org/docs/stable/generated/torch.nn.functional.scaled_dot_product_attention.html),\n[`flash_attention_2`](https://github.com/Dao-AILab/flash-attention) and [`flex_attention`](https://pytorch.org/docs/stable/nn.attention.flex_attention.html#module-torch.nn.attention.flex_attention)\nas well as `eager`, which is a simple matrix multiplication without any optimization on top.  \nThis is the setting you can usually choose when instantiating a model:\n\n```python\nfrom transformers import AutoModelForCausalLM\n\nmodel_id = \"meta-llama/Llama-3.2-1B\"\n\n# Here, using flash attention as an example\nmodel = AutoModelForCausalLM.from_pretrained(model_id, attn_implementation=\"flash_attention_2\")\n```\n\nBut what if you wanted to create your own attention function? Or simply play around with existing ones, adding\na few statements here and there? You can now do so with the `AttentionInterface`! Here is an example:\n\n```python\nfrom transformers import AutoModelForCausalLM, AttentionInterface\nfrom transformers.integrations.sdpa_attention import sdpa_attention_forward\nimport torch\n\nmodel_id = \"meta-llama/Llama-3.2-1B\"\n\ndef my_new_sdpa(*args, **kwargs):\n    print(\"I just entered the attention computation\")\n    return sdpa_attention_forward(*args, **kwargs)\n\nAttentionInterface.register(\"my_new_sdpa\", my_new_sdpa)\n\nmodel = AutoModelForCausalLM.from_pretrained(model_id, attn_implementation=\"my_new_sdpa\")\n# Try running the forward with the new attention function\nmodel(torch.ones(1, 5, dtype=int))\n```\n\nYou will see it prints \"I just entered the attention computation\" as many times as there are layers in the model (with this example, 16 times).\n\n## Dynamically switching attention function\n\nYou could dynamically change the model's attention function as well:\n\n```python\n# Back to use original sdpa implementation\nmodel.set_attn_implementation(\"sdpa\")\n\nmodel(torch.ones(1, 5, dtype=int))\n```\n\nand it will stop printing the statements, as it now uses the `sdpa` attention.  \nThis allows to quickly change an attention function, without needing to reload the model!\n\n## Different attention per backbone in multimodal models\n\nFor multimodal models different attention functions may work better for each backbone module. For example, some vision backbones perform better in fp32, but are incompatible with FlashAttention. To continue using FlashAttention while keeping the vision encoder in fp32, create a dict and map each config to an attention implementation as shown below.\n\n```python\nfrom transformers import AutoModelForImageTextToText\n\nmodel_id = \"facebook/chameleon-7b\"\n\nattention_implementation_per_backbone = {\"vision_config\": \"sdpa\", \"text_config\": \"flash_attention_2\"}\nmodel = AutoModelForImageTextToText.from_pretrained(model_id, attn_implementation=attention_implementation_per_backbone)\n\n# NOTE: keys in the attention implementation have to be the same as the sub-config names\nfor key in attention_implementation_per_backbone:\n    assert key in model.config.sub_configs, f\"Invalid key in `attention_implementation`\"\n\n# You can omit certain backbones - the default attention function (SDPA) will be used\n# This is equivalent to the previous example\nmodel = AutoModelForImageTextToText.from_pretrained(model_id, attn_implementation={\"text_config\": \"flash_attention_2\"})\n\n# Set the same attention implementation for all backbones with single string, same as in non-multimodal models\nmodel = AutoModelForImageTextToText.from_pretrained(model_id, attn_implementation=\"eager\")\n\n# Alternatively use a dict with an empty key for global configuration\nmodel = AutoModelForImageTextToText.from_pretrained(model_id, attn_implementation={\"\": \"eager\"})\n```\n\n## What about new args needed in my custom attention function?\n\nBut indeed, what if the new function requires a new arg to be properly used? It's no issue! Models supporting the\n`AttentionInterface` propagate kwargs all the way to the Attention layers, and to the used attention function. That way,\nyou can simply pass the arg (as a kwargs, i.e. you need to qualify the name of the arg) in the model's forward, and it will be correctly used in the attention. However, custom attention functions have some limitations. In particular, it must follow the signature and return format of other attention functions, i.e.\n\n```python\nfrom transformers import AutoModelForCausalLM, AttentionInterface\nfrom transformers.integrations.sdpa_attention import sdpa_attention_forward\nimport torch\n\ndef custom_attention(\n    module: torch.nn.Module,  # required arg\n    query: torch.Tensor,  # required arg\n    key: torch.Tensor,  # required arg\n    value: torch.Tensor,  # required arg\n    attention_mask: Optional[torch.Tensor],  # required arg\n    a_new_kwargs = None,  # You can now add as many kwargs as you need\n    another_new_kwargs = None,  # You can now add as many kwargs as you need\n    **kwargs,  # You need to accept **kwargs as models will pass other args\n) -> tuple[torch.Tensor, Optional[torch.Tensor]]\n    ...  # do your magic!\n    return attn_output, attn_weights  # attn_weights are optional here\n\nAttentionInterface.register(\"custom\", custom_attention)\n\nmodel = AutoModelForCausalLM.from_pretrained(model_id, attn_implementation=\"custom\")\n# Forward pass with the new kwargs\nmodel(torch.ones(1, 5, dtype=int), a_new_kwargs=..., another_new_kwargs=...)\n```\n\nIf in doubt about what args/kwargs a given model sends to the attention function, simply check that model's modeling code on [GitHub](https://github.com/huggingface/transformers/tree/main/src/transformers/models)!\n\n## Accessing current available implementations\n\nMost of the time, you will simply need to `register` a new function. If, however, you need to access an existing one,\nand/or perform a few checks, the preferred way is to use the global `ALL_ATTENTION_FUNCTIONS`. It behaves the same way you\nwould expect from a usual Python dictionary:\n\n```python\n>>> from transformers.modeling_utils import ALL_ATTENTION_FUNCTIONS\n\n>>> list(ALL_ATTENTION_FUNCTIONS.keys())\n>>> ['flash_attention_2', 'flex_attention', 'sdpa']\n\n>>> ALL_ATTENTION_FUNCTIONS[\"sdpa\"]\n>>> \n\n>>> ALL_ATTENTION_FUNCTIONS.get(\"sdpa\", None)\n>>> \n\n# You can also globally `register` a new function directly on it\n>>> ALL_ATTENTION_FUNCTIONS.register(\"new_func\", new_func)\n```\n\n## Attention Mask Interface\n\nHaving a new attention function may mean that you need a new format of attention mask to decide what key and value tokens\nthe query tokens should attend to. This is now possible with the `AttentionMaskInterface`! It works in the same way as\nthe `AttentionInterface`:\n\n```python\nfrom transformers import AttentionMaskInterface\nfrom transformers.masking_utils import sdpa_mask\nimport torch\n\ndef my_new_sdpa_mask(*args, **kwargs):\n    print(\"I just entered the attention mask computation\")\n    return sdpa_mask(*args, **kwargs)\n\nAttentionMaskInterface.register(\"my_new_sdpa_mask\", my_new_sdpa_mask)\n```\n\nThe reason you have to register it is because we need to automatically correct your mask format based on the attention implementation (for example, flex attention uses a BlockMask format, while sdpa uses a 4D tensor).\nBy default, if you do not register an attention mask function along with your attention function, mask creation will be skipped\nand `attention_mask=None` will be passed along to the Attention layers.\n\nThe default signature of the attention mask functions is the following:\n\n```python\ndef custom_attention_mask(\n    batch_size: int,  # required arg\n    cache_position: torch.Tensor,  # required arg\n    kv_length: int,  # required arg\n    kv_offset: int = 0,  # required arg\n    mask_function: Callable = causal_mask_function,  # required arg\n    attention_mask: Optional[torch.Tensor] = None,  # required arg\n    **kwargs,  # a few additional args may be passed as kwargs, especially the model's config is always passed\n) -> Optional[torch.Tensor]:\n```\n\nIt mostly works thanks to the `mask_function`, which is a `Callable` in the form of [torch's mask_mod functions](https://pytorch.org/blog/flexattention/), taking 4 indices as input and returning a boolean to indicate if this position should take part in the attention computation.\n\nIf you cannot use the `mask_function` to create your mask for some reason, you can try to work around it by doing something similar to our [torch export workaround](https://github.com/huggingface/transformers/blob/main/src/transformers/integrations/executorch.py).\n\n", "durationMs": 705, "url": "https://huggingface.co/docs/transformers/v4.57.2/attention_interface"}
````

### [24] TOOL RESULT — WebFetch · 2026-06-26 00:33:08 UTC

```
{"bytes": 682955, "code": 200, "codeText": "OK", "result": "I apologize, but the content provided appears to be a PDF file with compressed/encoded data that I cannot meaningfully parse. The text shows what looks like PDF object streams and binary content rather than readable documentation about the RULER benchmark.\n\nTo properly answer your questions about:\n- What the RULER benchmark is\n- How CWE, VT, and Passkey tasks are defined\n- Typical accuracy scores\n\nI would need access to the actual readable content of the document. Could you please provide:\n1. The document in a text-readable format, or\n2. A direct link to the RULER benchmark paper/documentation, or\n3. Specific excerpts from the document that contain this information?\n\nOnce I have readable content, I'll be happy to summarize the benchmark's definition, task specifications, and performance metrics while adhering to your guidelines.\n\n[Binary content (application/pdf, 666.9KB) also saved to /root/.claude/projects/-ai-inventor-aii-data-runs-run-Yetsvn0grQOu-3-invention-loop-iter-2-gen-plan-gen-plan-experiment-1/60ff2bdf-438e-451a-9323-da0ad2e2ad44/tool-results/webfetch-1782433983338-slf4q6.pdf]", "durationMs": 4321, "url": "https://arxiv.org/pdf/2404.06654"}
```

### [25] TOOL RESULT — WebFetch · 2026-06-26 00:33:10 UTC

```
{"bytes": 291363, "code": 200, "codeText": "OK", "result": "# RULER Task Definitions\n\nBased on the provided documentation, I can only offer limited details about specific RULER tasks:\n\n**Available Task Information:**\nThe README identifies these relevant tasks:\n- `\"niah_single_1\"` described as `\"NIAH single needle; key=word,value=number,haystack=repeat ∼passkey retrieval\"`\n- `\"ruler_vt\"` listed as `\"Variation tracing\"`\n- `\"ruler_cwe\"` listed as `\"Common word extraction\"`\n\n**What's Missing:**\nThe document does not provide:\n- Precise task definitions beyond these brief labels\n- Number of examples per task\n- Specific metrics used for evaluation\n\n**Note:** The README appears to be an index/documentation file for the RULER benchmark within the lm-evaluation-harness repository. For comprehensive task specifications, example counts, and evaluation metrics, you would need to consult the actual benchmark implementation files or the original RULER paper at `https://arxiv.org/abs/2404.06654`.", "durationMs": 6960, "url": "https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/ruler/README.md"}
```

### [26] ASSISTANT · 2026-06-26 00:33:15 UTC

```
Now I'll search for more concrete details on bipartite graph girth measurement and dense-regular bipartite construction algorithms.
```

### [27] TOOL CALL — WebSearch · 2026-06-26 00:33:15 UTC

```
bipartite graph girth BFS shortest cycle algorithm implementation
```

### [28] TOOL CALL — WebSearch · 2026-06-26 00:33:15 UTC

```
finite projective plane incidence graph construction regular bipartite
```

### [29] TOOL RESULT — WebSearch · 2026-06-26 00:33:23 UTC

```
{"query": "bipartite graph girth BFS shortest cycle algorithm implementation", "results": [{"tool_use_id": "srvtoolu_016YyK7LssCZXzqppzDuqAxs", "content": [{"title": "Cycles Girth Bipartite graphs Weighting", "url": "https://www.cs.auckland.ac.nz/compsci220s1c/lectures/2016S1C/CS220-Lectures24-26.pdf"}, {"title": "Outline Girth Bipartition Matching Weighting Distance/diameter", "url": "https://www.cs.auckland.ac.nz/courses/compsci220s1c/lectures/2016S1C/CS220-Lectures24-26.pdf"}, {"title": "CS 267 Lecture 3 Finding Shortest Cycle", "url": "http://theory.stanford.edu/~virgi/cs267/lecture3.pdf"}, {"title": "Counting Short Cycles in Bipartite Graphs: A Fast Technique/Algorithm and a Hardness Result | IEEE Journals & Magazine | IEEE Xplore", "url": "https://ieeexplore.ieee.org/document/8943145/"}, {"title": "Approximating Cycles in Directed Graphs: Fast Algorithms for Girth and   Roundtrip Spanners", "url": "https://arxiv.org/pdf/1611.00721"}, {"title": "Fully Polynomial-time Algorithms Parameterized by Vertex Integrity Using   Fast Matrix Multiplication", "url": "https://arxiv.org/pdf/2403.01839"}, {"title": "6.890 Lecture 10 k-Cycle and Shortest Cycle/Girth Scribe: Virginia Williams", "url": "https://people.csail.mit.edu/virgi/6.890/lecture10.pdf"}, {"title": "6.890 Lecture 11 Shortest Cycle Approximation Algorithms ...", "url": "https://people.csail.mit.edu/virgi/6.890/lecture11.pdf"}, {"title": "On new record graphs close to bipartite Moore graphs", "url": "https://arxiv.org/pdf/2005.02427"}, {"title": "New Subquadratic Approximation Algorithms for the Girth", "url": "https://arxiv.org/pdf/1704.02178"}]}, "I found search results on bipartite graph girth computation using BFS. Here's a summary of the key findings:\n\n## BFS Algorithm for Finding Graph Girth\n\nTo compute girth, a BFS-based procedure can be used: Do BFS from a vertex v, and when a GREY neighbour is met (an edge from x to y where y is already GREY), continue only to the end of the current level and then stop.\n\nFor each edge (x, y) found at this level, find v as the lowest common ancestor of x and y in the BFS tree, then the cycle length is l = d(v, x) + d(v, y) + 1. Report the minimum cycle length obtained along the current level, and to compute girth, run this procedure once for each vertex in the graph and take the minimum.\n\n## Algorithm Complexity and Implementation\n\nRunning n breadth first searches gives an O(mn) time combinatorial algorithm for finding the girth.\n\nFor bipartite graphs specifically, a BFS-based technique can count short cycles in bipartite graphs with time complexity of O(|V|²Δ) to count g-cycles and (g + 2)-cycles, and O(|V|²Δ²) to count (g + 4)-cycles, where Δ is the maximum node degree.\n\nThe search results primarily focus on theoretical aspects of girth computation rather than detailed implementation code, but the algorithmic approach is clearly documented in academic papers."], "durationSeconds": 7.543047379000003, "searchCount": 1}
```

### [30] TOOL RESULT — WebSearch · 2026-06-26 00:33:23 UTC

```
{"query": "finite projective plane incidence graph construction regular bipartite", "results": [{"tool_use_id": "srvtoolu_01WgrjdBvy29e3G3EhwLoyzx", "content": [{"title": "(PDF) Incidence Matrices of Projective Planes and of Some Regular Bipartite Graphs of Girth 6 with Few Vertices", "url": "https://www.researchgate.net/publication/262244241_Incidence_Matrices_of_Projective_Planes_and_of_Some_Regular_Bipartite_Graphs_of_Girth_6_with_Few_Vertices"}, {"title": "Incidence Matrices of Projective Planes and of Some Regular Bipartite Graphs of Girth 6 with Few Vertices | SIAM Journal on Discrete Mathematics", "url": "https://epubs.siam.org/doi/abs/10.1137/070688225"}, {"title": "Combinatorics and Graph Theory 1 Lecture #4 Finite ...", "url": "https://iuuk.mff.cuni.cz/~ipenev/KG1W2020Lecture04.pdf"}, {"title": "Finite projective planes meet spectral gaps", "url": "https://arxiv.org/pdf/2509.06247"}, {"title": "On new record graphs close to bipartite Moore graphs", "url": "https://arxiv.org/pdf/2005.02427"}, {"title": "On conflict-free colorings of cyclic polytopes and the girth conjecture for graphs", "url": "https://arxiv.org/pdf/2408.09391"}, {"title": "A CONSTRUCTION OF FINITE PROJECTIVE PLANES | Advances and Applications in Discrete Mathematics", "url": "https://pphmjopenaccess.com/aadm/article/view/4193?articlesBySimilarityPage=2"}, {"title": "Constructions of bipartite graphs from finite geometries", "url": "http://homepages.math.uic.edu/~mubayi/papers/ArcConstf.pdf"}]}, "Based on the search results, here's what I found about finite projective plane incidence graphs and their construction as regular bipartite graphs:\n\n## Incidence Graph Definition\n\nThe incidence graph of a finite projective plane (X, P) is a bipartite graph with bipartition (X, P), in which x ∈ X and P ∈ P are adjacent if and only if x ∈ P.\n\n## Regularity Properties\n\nIn such a bipartite graph, a point p and a line l are adjacent if and only if p is on l, making the graph (q+1)-regular, where q is the order of the projective plane.\n\n## Construction Using Galois Fields\n\nUsing Latin squares obtained by multiplying each entry of the addition table of the Galois field of order q by an element distinct from zero, one can obtain the incidence matrices of projective planes and incidence matrices of (q-r)-regular bipartite graphs of girth 6.\n\n## Applications to Graph Construction\n\nA (q+2)-regular bipartite graph of diameter 3 and girth 4 can be constructed by adding 8 vertices to the incidence graph of the projective plane of order q. Additionally, the incidence graph G_q is a (q + 1, 6)-Moore Cage with diameter 3 and girth 6.\n\n## Spectral Properties\n\nThe eigenvalues of an incidence graph of a finite projective plane of order n are ±(n+1), ±√n, where the multiplicity of √n (resp., -√n) is n² + n."], "durationSeconds": 8.103130305999999, "searchCount": 1}
```

### [31] ASSISTANT · 2026-06-26 00:34:21 UTC

```
Excellent. Now I have enough technical details to write a concrete, actionable plan. Let me create a comprehensive plan document.
```

### [32] TOOL CALL — Write · 2026-06-26 00:34:21 UTC

```
File: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_plan/gen_plan_experiment_1/.terminal_claude_agent_struct_out.json

{
  "title": "Sparse Attention Girth & Multi-Hop Reasoning",
  "summary": "Construct 4-5 sparse attention mask variants with varying girth (girth 4, 6, 8, 10), measure their actual girth via BFS, apply them as inference-time masks to Llama-3-8B-Instruct, and evaluate on RULER multi-hop (CWE, VT) and single-hop (Passkey) tasks to measure girth-accuracy correlation.",
  "runpod_compute_profile": "gpu",
  "implementation_pseudocode": "# PHASE 1: MASK GENERATION & MEASUREMENT\n# ========================================\n\n1. MASK GENERATOR SUITE\n   - Random d-regular bipartite (baseline, low expected girth ~4)\n     * Input: n_tokens=4096, density k=n*0.06 (e.g., 246 neighbors per token)\n     * Output: n×n binary adjacency matrix A where A[i,j]=1 means query_i attends to key_j\n     * Method: Construct configuration model (random d-regular bipartite)\n     * Verify: Check degree regularity across both partitions\n   \n   - PEG (Progressive Edge Growth, greedy high-girth)\n     * Input: n_tokens=4096, target_degree=8, target_girth=10\n     * Algorithm: For each query node q:\n       - Initialize candidate_keys = all unvisited keys\n       - For each edge to add to q (up to degree d):\n         - Pick key k that maximizes distance to q in partial graph\n         - Add edge (q,k)\n     * Output: n×n binary adjacency matrix (irregular degrees likely, near d-regular)\n     * Complexity: O(n * d^2 * log n) feasible for n=4096, d=8\n   \n   - Algebraic construction (projective plane incidence graph)\n     * Try: q=63 (Galois field GF(63) if computable; q+1=64-regular, q^2+q+1=4032 vertices)\n     * Fallback: If q=63 too expensive, use q=7 (8-regular, 57 vertices) as proof-of-concept\n     * Theory: Incidence graph of PG(2,q) is exactly (q+1)-regular with girth exactly 6\n     * Construction: Incidence matrix from finite projective plane definition\n     * Output: n×n binary matrix (note: likely smaller n than 4096)\n   \n   - Baselines (sliding window, random, full attention)\n     * Sliding window: Tri-diagonal + local hops, girth~4 by design\n     * Random: Purely random edges at density 0.06, expected girth~4\n     * Full attention: All-to-all (oracle, no sparsity)\n\n2. GIRTH MEASUREMENT (for each mask)\n   Algorithm: BFS-based shortest cycle detection\n   - For each token i in range(n):\n     * Run BFS from node i in bipartite query-key graph\n     * Track GREY nodes (visited but not processed)\n     * When encountering edge (x,y) to a GREY node y:\n       - Compute cycle_length = depth[x] + depth[y] + 1\n       - Record min_cycle_from_i = min(cycle_length) over all such edges\n   - girth = min(min_cycle_from_i for all i)\n   \n   Complexity: O(n * (n + edges)) = O(n^2) for sparse graphs, feasible for n=4096\n   \n   Output per mask: {mask_id, mask_type, girth_measured, expected_girth, degree_stats}\n\n\n# PHASE 2: MODEL & ATTENTION INJECTION\n# ======================================\n\n3. MODEL LOADING\n   - Load Llama-3-8B-Instruct from HuggingFace\n   - Use flash_attention_2 or eager (test which works)\n   - Model is frozen; NO fine-tuning\n   \n4. CUSTOM ATTENTION HOOK\n   - Register custom attention function via AttentionInterface\n   - Signature:\n     def sparse_attention_forward(module, query, key, value, attention_mask, sparse_mask=None, **kwargs):\n         # query, key, value: (batch, seq_len, hidden)\n         # sparse_mask: (n, n) boolean or float, passed via kwargs\n         # Compute standard scaled attention: scores = Q @ K^T / sqrt(d)\n         scores = torch.matmul(query, key.transpose(-2, -1)) / sqrt(d_k)\n         # Apply sparse mask: scores[~sparse_mask] = -inf\n         if sparse_mask is not None:\n             # Expand sparse_mask to match batch/head dimensions if needed\n             scores = scores.masked_fill(~sparse_mask, float('-inf'))\n         # Softmax + dropout + value projection (standard)\n         attn_weights = torch.softmax(scores, dim=-1)\n         attn_output = torch.matmul(attn_weights, value)\n         return attn_output, attn_weights\n   \n   - Register: AttentionInterface.register(\"sparse_girth\", sparse_attention_forward)\n   - Load model: model = AutoModelForCausalLM.from_pretrained(..., attn_implementation=\"sparse_girth\")\n\n\n# PHASE 3: BENCHMARK EVALUATION\n# ===============================\n\n5. DATA: RULER MINI-VERSION\n   - Download RULER from EleutherAI/lm-evaluation-harness or huggingface datasets\n   - Tasks to evaluate:\n     * CWE (Common Word Extraction): Find 10 most frequent words among distractors\n       - Metric: exact match accuracy\n       - Type: aggregation (multi-hop in spirit)\n     * VT (Variable Tracking): Trace variable assignment chains\n       - Metric: exact value accuracy\n       - Type: multi-hop (coreference chain)\n     * Passkey: Needle-in-haystack retrieval (single fact lookup)\n       - Metric: exact match accuracy\n       - Type: single-hop (should be girth-independent)\n   \n   - Mini-version size: 50-100 examples per task (for 6h runtime)\n   - Context length: Test at 4K, 8K, 16K (pragmatic for GPU memory)\n   \n6. INFERENCE PIPELINE\n   For each (mask_variant, task, context_length):\n     a) Prepare batch of ~8-16 examples\n     b) Concatenate context + question\n     c) Tokenize to exactly context_length tokens\n     d) Forward pass with sparse_mask applied to each batch\n     e) Extract model completion or probability of correct answer\n     f) Compute accuracy\n     g) Log: {mask_type, girth, task, context_len, accuracy, seed}\n\n\n# PHASE 4: ANALYSIS & OUTPUT\n# ============================\n\n7. METRICS & CORRELATION\n   - Primary correlation: Pearson r(girth, accuracy) for each task type\n   - Secondary: Bootstrap CI over tasks within each category\n   - Plots:\n     * Scatter: girth (x-axis) vs accuracy (y-axis), separate subplots for CWE, VT, Passkey\n     * Overlay: full attention oracle line (reference)\n     * Color: by mask construction method (random, PEG, algebraic, baseline)\n   \n8. SUCCESS CRITERIA CHECK\n   - High-girth (girth 8-10) ≥5% absolute accuracy above girth-4 on multi-hop? YES/NO\n   - Correlation r(girth, multi-hop accuracy) > 0.7? YES/NO\n   - Passkey flat across girth? (slope ≈ 0) YES/NO\n   - Statistical significance (CI excluding zero)? YES/NO\n\n9. OUTPUT: method_out.json\n   {\n     \"experiment_id\": \"sparse_attention_girth_iter2\",\n     \"timestamp\": \"ISO8601\",\n     \"model\": \"Llama-3-8B-Instruct\",\n     \"masks\": [\n       {\n         \"mask_id\": \"random_k246_seed1\",\n         \"mask_type\": \"random_d_regular\",\n         \"construction_method\": \"configuration_model\",\n         \"girth_measured\": 4.2,\n         \"expected_girth\": 4.0,\n         \"degree\": 246,\n         \"density\": 0.06,\n         \"n_tokens\": 4096,\n         \"seed\": 1\n       },\n       ... (repeat for PEG, algebraic, baselines)\n     ],\n     \"results\": [\n       {\n         \"mask_id\": \"random_k246_seed1\",\n         \"task_id\": \"ruler_cwe_4k\",\n         \"task_type\": \"multi_hop_aggregation\",\n         \"context_length\": 4096,\n         \"accuracy\": 0.87,\n         \"num_examples\": 50,\n         \"seed\": 1\n       },\n       ... (rows for all mask × task combinations)\n     ],\n     \"analysis\": {\n       \"multi_hop_correlation\": {\"r\": 0.72, \"p_value\": 0.008},\n       \"single_hop_flat\": true,\n       \"girth_8_vs_4_delta_accuracy\": 0.08,\n       \"girth_8_vs_4_ci_lower\": 0.02,\n       \"girth_8_vs_4_ci_upper\": 0.14\n     },\n     \"plots_metadata\": {\n       \"scatter_multi_hop\": \"girth_vs_accuracy_multi_hop.png\",\n       \"scatter_single_hop\": \"girth_vs_accuracy_single_hop.png\"\n     }\n   }",
  "fallback_plan": "FALLBACK SCENARIO 1: Model too large for GPU (OOM on inference)\n- Downgrade to Llama-2-7B or Pythia-7B-deduped\n- Or: Use smaller context windows (2K instead of 4K)\n- Or: Reduce batch size to 1 (slower but fits)\n\nFALLBACK SCENARIO 2: Attention hook injection fails\n- If AttentionInterface fails: Fall back to manual model patching\n  * Monkey-patch model.forward() to intercept attention calls\n  * Wrap the standard attention forward with sparse mask application\n  * Less clean but functionally equivalent\n- If custom hooks unsupported in model architecture: Use eager (simple) attention backend\n\nFALLBACK SCENARIO 3: PEG algorithm too slow\n- If greedy PEG O(n*d^2*log n) exceeds time budget (n=4096): \n  * Use smaller graph for PEG proof-of-concept (n=256 or n=512)\n  * Run random d-regular as primary girth-8 replacement\n  * Test PEG on smaller n to demonstrate feasibility\n\nFALLBACK SCENARIO 4: Algebraic construction fails (GF(q) computation expensive)\n- If finite projective plane construction too slow:\n  * Skip algebraic construction for full run\n  * Or use pre-computed Paley graphs (Ramanujan graphs) as reference\n  * Or manually construct small example (q=7, girth=6)\n  * Focus on PEG + random for girth sweep\n\nFALLBACK SCENARIO 5: RULER data download fails\n- Download from backup: github.com/EleutherAI/lm-evaluation-harness\n- Or: Use synthetic multi-hop tasks:\n  * Hand-craft simple chain tasks (e.g., \"A is at location L1, L1 is in region R. What region is A in?\")\n  * Generate 50-100 instances with varying chain depth\n  * Use exact-match accuracy metric\n\nFALLBACK SCENARIO 6: Girth measurement too slow (O(n^2) for n=4096)\n- If BFS over all nodes > 30 min:\n  * Sample girth from random subset of 256-512 nodes (statistical estimate)\n  * Or: Pre-compute girth for smaller n, extrapolate\n  * Document sampling method in output\n\nFALLBACK SCENARIO 7: Inference too slow\n- Reduce number of examples per task: 20 instead of 50\n- Or: Test only 2 context lengths (4K, 16K) instead of 3\n- Or: Evaluate only top 2-3 mask variants (skip low-priority baselines)\n- Priority: multi-hop > single-hop; CWE/VT > Passkey\n\nCODE-LEVEL SAFEGUARDS:\n- Try/except on model load; if it fails, print device info and memory, try smaller model\n- Timeout on girth computation: if > 60 min, abort and use estimate\n- Checkpoint results every 5 tasks to disk so partial runs are recoverable\n- Log all mask parameters and girth measurements to CSV as row-wise output (not just final JSON)",
  "testing_plan": "STAGE 1: UNIT TESTS (5 min)\n1. Test random d-regular bipartite generation\n   - Generate mask n=64, d=4\n   - Verify: all rows sum to d, all columns sum to d\n   - Check symmetry (if needed for your model)\n\n2. Test girth measurement\n   - Create simple known graph: 4-cycle (girth=4)\n   - Expected girth: 4\n   - Verify BFS algorithm returns 4\n   - Test 6-cycle, verify returns 6\n\n3. Test attention mask shape\n   - Create sparse_mask (4096, 4096) as boolean tensor\n   - Verify it broadcasts correctly to attention scores (batch, num_heads, seq, seq)\n\nSTAGE 2: INTEGRATION TEST (15 min)\n1. Verify model loading\n   - Load Llama-3-8B-Instruct (or smaller fallback)\n   - Run single forward pass with full attention (attention_mask=None)\n   - Confirm no errors, output shape correct\n   - Log: model name, device (CPU/CUDA), memory used\n\n2. Test sparse attention injection on small model\n   - Use Llama-2-7B or Pythia-1B for speed\n   - Create n=256 token sparse_mask with girth=4 (sliding window)\n   - Register custom attention function\n   - Run forward pass with sparse_mask kwarg\n   - Compare output shape vs full attention (should match)\n   - Confirm inference completes without OOM\n\n3. Test RULER data pipeline\n   - Download CWE task (mini-version, 10 examples)\n   - Tokenize one example to 4K tokens\n   - Verify prompt format, tokenization, label extraction\n\nSTAGE 3: SMOKE TEST (30 min)\n1. Full pipeline on tiny data\n   - 1 mask variant (random, n=4096, d=8)\n   - 3 tasks (CWE, VT, Passkey)\n   - 1 context length (4K)\n   - 5 examples per task (15 forward passes total)\n   - Time estimate: ~15 min (1 min per pass)\n   - Confirms:\n     * Model loads and runs\n     * Sparse mask applies without error\n     * Results DataFrame is generated\n     * method_out.json writes successfully\n     * No numerical NaNs in accuracies\n\n2. Spot-check correlation\n   - Run 2 mask variants (girth=4 and girth=8) on CWE only\n   - Expect girth=8 ≥ girth=4 or near-tied (not significantly worse)\n   - If girth=8 << girth=4, debug mask application\n\nSTAGE 4: RAMP UP (30 min)\n1. If smoke test passes:\n   - Add 2 more mask variants\n   - Run on all 3 tasks\n   - 10-20 examples per task (pragmatic)\n   - Time: ~30 min\n   - Generates partial scatter plots\n\n2. Sanity checks:\n   - Full attention accuracy > sparse masks? (expected)\n   - Passkey generally flat across girths? (expected if hypothesis holds)\n   - Multi-hop tasks show girth correlation? (hypothesis)\n   - No unexplained crashes or OOMs\n\nSTAGE 5: PRODUCTION RUN (once stages 1-4 pass)\n- Run all 5 mask variants\n- All 3 tasks\n- All 3 context lengths (4K, 8K, 16K)\n- 50-100 examples per task\n- Time budget: remaining hours (goal: complete within 5.5h)\n\nFAILURE MODES TO WATCH:\n1. Sparse mask corruption → attn_weights all-zero rows → no gradient/output\n   Fix: Verify mask is boolean True (attend) not float 1.0; check softmax doesn't collapse\n\n2. Girth=4 and girth=8 masks perform identically\n   Fix: Verify masks have different structures (plot adjacency patterns), verify attention actually differs\n\n3. All tasks show flat accuracy across masks\n   Fix: Check full attention oracle is working (should be ~95%+); if oracle also flat, data/task might be trivial\n\n4. Memory spike on inference\n   Fix: Reduce batch size to 1, reduce context length to 2K\n\n5. Mask application silently fails (attention_mask kwarg ignored)\n   Fix: Add debug prints inside custom attention function to confirm mask is received and applied"
}
```

### [33] TOOL RESULT — Write · 2026-06-26 00:34:21 UTC

```
{"type": "create", "filePath": "/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_plan/gen_plan_experiment_1/.terminal_claude_agent_struct_out.json", "content": "{\n  \"title\": \"Sparse Attention Girth & Multi-Hop Reasoning\",\n  \"summary\": \"Construct 4-5 sparse attention mask variants with varying girth (girth 4, 6, 8, 10), measure their actual girth via BFS, apply them as inference-time masks to Llama-3-8B-Instruct, and evaluate on RULER multi-hop (CWE, VT) and single-hop (Passkey) tasks to measure girth-accuracy correlation.\",\n  \"runpod_compute_profile\": \"gpu\",\n  \"implementation_pseudocode\": \"# PHASE 1: MASK GENERATION & MEASUREMENT\\n# ========================================\\n\\n1. MASK GENERATOR SUITE\\n   - Random d-regular bipartite (baseline, low expected girth ~4)\\n     * Input: n_tokens=4096, density k=n*0.06 (e.g., 246 neighbors per token)\\n     * Output: n×n binary adjacency matrix A where A[i,j]=1 means query_i attends to key_j\\n     * Method: Construct configuration model (random d-regular bipartite)\\n     * Verify: Check degree regularity across both partitions\\n   \\n   - PEG (Progressive Edge Growth, greedy high-girth)\\n     * Input: n_tokens=4096, target_degree=8, target_girth=10\\n     * Algorithm: For each query node q:\\n       - Initialize candidate_keys = all unvisited keys\\n       - For each edge to add to q (up to degree d):\\n         - Pick key k that maximizes distance to q in partial graph\\n         - Add edge (q,k)\\n     * Output: n×n binary adjacency matrix (irregular degrees likely, near d-regular)\\n     * Complexity: O(n * d^2 * log n) feasible for n=4096, d=8\\n   \\n   - Algebraic construction (projective plane incidence graph)\\n     * Try: q=63 (Galois field GF(63) if computable; q+1=64-regular, q^2+q+1=4032 vertices)\\n     * Fallback: If q=63 too expensive, use q=7 (8-regular, 57 vertices) as proof-of-concept\\n     * Theory: Incidence graph of PG(2,q) is exactly (q+1)-regular with girth exactly 6\\n     * Construction: Incidence matrix from finite projective plane definition\\n     * Output: n×n binary matrix (note: likely smaller n than 4096)\\n   \\n   - Baselines (sliding window, random, full attention)\\n     * Sliding window: Tri-diagonal + local hops, girth~4 by design\\n     * Random: Purely random edges at density 0.06, expected girth~4\\n     * Full attention: All-to-all (oracle, no sparsity)\\n\\n2. GIRTH MEASUREMENT (for each mask)\\n   Algorithm: BFS-based shortest cycle detection\\n   - For each token i in range(n):\\n     * Run BFS from node i in bipartite query-key graph\\n     * Track GREY nodes (visited but not processed)\\n     * When encountering edge (x,y) to a GREY node y:\\n       - Compute cycle_length = depth[x] + depth[y] + 1\\n       - Record min_cycle_from_i = min(cycle_length) over all such edges\\n   - girth = min(min_cycle_from_i for all i)\\n   \\n   Complexity: O(n * (n + edges)) = O(n^2) for sparse graphs, feasible for n=4096\\n   \\n   Output per mask: {mask_id, mask_type, girth_measured, expected_girth, degree_stats}\\n\\n\\n# PHASE 2: MODEL & ATTENTION INJECTION\\n# ======================================\\n\\n3. MODEL LOADING\\n   - Load Llama-3-8B-Instruct from HuggingFace\\n   - Use flash_attention_2 or eager (test which works)\\n   - Model is frozen; NO fine-tuning\\n   \\n4. CUSTOM ATTENTION HOOK\\n   - Register custom attention function via AttentionInterface\\n   - Signature:\\n     def sparse_attention_forward(module, query, key, value, attention_mask, sparse_mask=None, **kwargs):\\n         # query, key, value: (batch, seq_len, hidden)\\n         # sparse_mask: (n, n) boolean or float, passed via kwargs\\n         # Compute standard scaled attention: scores = Q @ K^T / sqrt(d)\\n         scores = torch.matmul(query, key.transpose(-2, -1)) / sqrt(d_k)\\n         # Apply sparse mask: scores[~sparse_mask] = -inf\\n         if sparse_mask is not None:\\n             # Expand sparse_mask to match batch/head dimensions if needed\\n             scores = scores.masked_fill(~sparse_mask, float('-inf'))\\n         # Softmax + dropout + value projection (standard)\\n         attn_weights = torch.softmax(scores, dim=-1)\\n         attn_output = torch.matmul(attn_weights, value)\\n         return attn_output, attn_weights\\n   \\n   - Register: AttentionInterface.register(\\\"sparse_girth\\\", sparse_attention_forward)\\n   - Load model: model = AutoModelForCausalLM.from_pretrained(..., attn_implementation=\\\"sparse_girth\\\")\\n\\n\\n# PHASE 3: BENCHMARK EVALUATION\\n# ===============================\\n\\n5. DATA: RULER MINI-VERSION\\n   - Download RULER from EleutherAI/lm-evaluation-harness or huggingface datasets\\n   - Tasks to evaluate:\\n     * CWE (Common Word Extraction): Find 10 most frequent words among distractors\\n       - Metric: exact match accuracy\\n       - Type: aggregation (multi-hop in spirit)\\n     * VT (Variable Tracking): Trace variable assignment chains\\n       - Metric: exact value accuracy\\n       - Type: multi-hop (coreference chain)\\n     * Passkey: Needle-in-haystack retrieval (single fact lookup)\\n       - Metric: exact match accuracy\\n       - Type: single-hop (should be girth-independent)\\n   \\n   - Mini-version size: 50-100 examples per task (for 6h runtime)\\n   - Context length: Test at 4K, 8K, 16K (pragmatic for GPU memory)\\n   \\n6. INFERENCE PIPELINE\\n   For each (mask_variant, task, context_length):\\n     a) Prepare batch of ~8-16 examples\\n     b) Concatenate context + question\\n     c) Tokenize to exactly context_length tokens\\n     d) Forward pass with sparse_mask applied to each batch\\n     e) Extract model completion or probability of correct answer\\n     f) Compute accuracy\\n     g) Log: {mask_type, girth, task, context_len, accuracy, seed}\\n\\n\\n# PHASE 4: ANALYSIS & OUTPUT\\n# ============================\\n\\n7. METRICS & CORRELATION\\n   - Primary correlation: Pearson r(girth, accuracy) for each task type\\n   - Secondary: Bootstrap CI over tasks within each category\\n   - Plots:\\n     * Scatter: girth (x-axis) vs accuracy (y-axis), separate subplots for CWE, VT, Passkey\\n     * Overlay: full attention oracle line (reference)\\n     * Color: by mask construction method (random, PEG, algebraic, baseline)\\n   \\n8. SUCCESS CRITERIA CHECK\\n   - High-girth (girth 8-10) ≥5% absolute accuracy above girth-4 on multi-hop? YES/NO\\n   - Correlation r(girth, multi-hop accuracy) > 0.7? YES/NO\\n   - Passkey flat across girth? (slope ≈ 0) YES/NO\\n   - Statistical significance (CI excluding zero)? YES/NO\\n\\n9. OUTPUT: method_out.json\\n   {\\n     \\\"experiment_id\\\": \\\"sparse_attention_girth_iter2\\\",\\n     \\\"timestamp\\\": \\\"ISO8601\\\",\\n     \\\"model\\\": \\\"Llama-3-8B-Instruct\\\",\\n     \\\"masks\\\": [\\n       {\\n         \\\"mask_id\\\": \\\"random_k246_seed1\\\",\\n         \\\"mask_type\\\": \\\"random_d_regular\\\",\\n         \\\"construction_method\\\": \\\"configuration_model\\\",\\n         \\\"girth_measured\\\": 4.2,\\n         \\\"expected_girth\\\": 4.0,\\n         \\\"degree\\\": 246,\\n         \\\"density\\\": 0.06,\\n         \\\"n_tokens\\\": 4096,\\n         \\\"seed\\\": 1\\n       },\\n       ... (repeat for PEG, algebraic, baselines)\\n     ],\\n     \\\"results\\\": [\\n       {\\n         \\\"mask_id\\\": \\\"random_k246_seed1\\\",\\n         \\\"task_id\\\": \\\"ruler_cwe_4k\\\",\\n         \\\"task_type\\\": \\\"multi_hop_aggregation\\\",\\n         \\\"context_length\\\": 4096,\\n         \\\"accuracy\\\": 0.87,\\n         \\\"num_examples\\\": 50,\\n         \\\"seed\\\": 1\\n       },\\n       ... (rows for all mask × task combinations)\\n     ],\\n     \\\"analysis\\\": {\\n       \\\"multi_hop_correlation\\\": {\\\"r\\\": 0.72, \\\"p_value\\\": 0.008},\\n       \\\"single_hop_flat\\\": true,\\n       \\\"girth_8_vs_4_delta_accuracy\\\": 0.08,\\n       \\\"girth_8_vs_4_ci_lower\\\": 0.02,\\n       \\\"girth_8_vs_4_ci_upper\\\": 0.14\\n     },\\n     \\\"plots_metadata\\\": {\\n       \\\"scatter_multi_hop\\\": \\\"girth_vs_accuracy_multi_hop.png\\\",\\n       \\\"scatter_single_hop\\\": \\\"girth_vs_accuracy_single_hop.png\\\"\\n     }\\n   }\",\n  \"fallback_plan\": \"FALLBACK SCENARIO 1: Model too large for GPU (OOM on inference)\\n- Downgrade to Llama-2-7B or Pythia-7B-deduped\\n- Or: Use smaller context windows (2K instead of 4K)\\n- Or: Reduce batch size to 1 (slower but fits)\\n\\nFALLBACK SCENARIO 2: Attention hook injection fails\\n- If AttentionInterface fails: Fall back to manual model patching\\n  * Monkey-patch model.forward() to intercept attention calls\\n  * Wrap the standard attention forward with sparse mask application\\n  * Less clean but functionally equivalent\\n- If custom hooks unsupported in model architecture: Use eager (simple) attention backend\\n\\nFALLBACK SCENARIO 3: PEG algorithm too slow\\n- If greedy PEG O(n*d^2*log n) exceeds time budget (n=4096): \\n  * Use smaller graph for PEG proof-of-concept (n=256 or n=512)\\n  * Run random d-regular as primary girth-8 replacement\\n  * Test PEG on smaller n to demonstrate feasibility\\n\\nFALLBACK SCENARIO 4: Algebraic construction fails (GF(q) computation expensive)\\n- If finite projective plane construction too slow:\\n  * Skip algebraic construction for full run\\n  * Or use pre-computed Paley graphs (Ramanujan graphs) as reference\\n  * Or manually construct small example (q=7, girth=6)\\n  * Focus on PEG + random for girth sweep\\n\\nFALLBACK SCENARIO 5: RULER data download fails\\n- Download from backup: github.com/EleutherAI/lm-evaluation-harness\\n- Or: Use synthetic multi-hop tasks:\\n  * Hand-craft simple chain tasks (e.g., \\\"A is at location L1, L1 is in region R. What region is A in?\\\")\\n  * Generate 50-100 instances with varying chain depth\\n  * Use exact-match accuracy metric\\n\\nFALLBACK SCENARIO 6: Girth measurement too slow (O(n^2) for n=4096)\\n- If BFS over all nodes > 30 min:\\n  * Sample girth from random subset of 256-512 nodes (statistical estimate)\\n  * Or: Pre-compute girth for smaller n, extrapolate\\n  * Document sampling method in output\\n\\nFALLBACK SCENARIO 7: Inference too slow\\n- Reduce number of examples per task: 20 instead of 50\\n- Or: Test only 2 context lengths (4K, 16K) instead of 3\\n- Or: Evaluate only top 2-3 mask variants (skip low-priority baselines)\\n- Priority: multi-hop > single-hop; CWE/VT > Passkey\\n\\nCODE-LEVEL SAFEGUARDS:\\n- Try/except on model load; if it fails, print device info and memory, try smaller model\\n- Timeout on girth computation: if > 60 min, abort and use estimate\\n- Checkpoint results every 5 tasks to disk so partial runs are recoverable\\n- Log all mask parameters and girth measurements to CSV as row-wise output (not just final JSON)\",\n  \"testing_plan\": \"STAGE 1: UNIT TESTS (5 min)\\n1. Test random d-regular bipartite generation\\n   - Generate mask n=64, d=4\\n   - Verify: all rows sum to d, all columns sum to d\\n   - Check symmetry (if needed for your model)\\n\\n2. Test girth measurement\\n   - Create simple known graph: 4-cycle (girth=4)\\n   - Expected girth: 4\\n   - Verify BFS algorithm returns 4\\n   - Test 6-cycle, verify returns 6\\n\\n3. Test attention mask shape\\n   - Create sparse_mask (4096, 4096) as boolean tensor\\n   - Verify it broadcasts correctly to attention scores (batch, num_heads, seq, seq)\\n\\nSTAGE 2: INTEGRATION TEST (15 min)\\n1. Verify model loading\\n   - Load Llama-3-8B-Instruct (or smaller fallback)\\n   - Run single forward pass with full attention (attention_mask=None)\\n   - Confirm no errors, output shape correct\\n   - Log: model name, device (CPU/CUDA), memory used\\n\\n2. Test sparse attention injection on small model\\n   - Use Llama-2-7B or Pythia-1B for speed\\n   - Create n=256 token sparse_mask with girth=4 (sliding window)\\n   - Register custom attention function\\n   - Run forward pass with sparse_mask kwarg\\n   - Compare output shape vs full attention (should match)\\n   - Confirm inference completes without OOM\\n\\n3. Test RULER data pipeline\\n   - Download CWE task (mini-version, 10 examples)\\n   - Tokenize one example to 4K tokens\\n   - Verify prompt format, tokenization, label extraction\\n\\nSTAGE 3: SMOKE TEST (30 min)\\n1. Full pipeline on tiny data\\n   - 1 mask variant (random, n=4096, d=8)\\n   - 3 tasks (CWE, VT, Passkey)\\n   - 1 context length (4K)\\n   - 5 examples per task (15 forward passes total)\\n   - Time estimate: ~15 min (1 min per pass)\\n   - Confirms:\\n     * Model loads and runs\\n     * Sparse mask applies without error\\n     * Results DataFrame is generated\\n     * method_out.json writes successfully\\n     * No numerical NaNs in accuracies\\n\\n2. Spot-check correlation\\n   - Run 2 mask variants (girth=4 and girth=8) on CWE only\\n   - Expect girth=8 ≥ girth=4 or near-tied (not significantly worse)\\n   - If girth=8 << girth=4, debug mask application\\n\\nSTAGE 4: RAMP UP (30 min)\\n1. If smoke test passes:\\n   - Add 2 more mask variants\\n   - Run on all 3 tasks\\n   - 10-20 examples per task (pragmatic)\\n   - Time: ~30 min\\n   - Generates partial scatter plots\\n\\n2. Sanity checks:\\n   - Full attention accuracy > sparse masks? (expected)\\n   - Passkey generally flat across girths? (expected if hypothesis holds)\\n   - Multi-hop tasks show girth correlation? (hypothesis)\\n   - No unexplained crashes or OOMs\\n\\nSTAGE 5: PRODUCTION RUN (once stages 1-4 pass)\\n- Run all 5 mask variants\\n- All 3 tasks\\n- All 3 context lengths (4K, 8K, 16K)\\n- 50-100 examples per task\\n- Time budget: remaining hours (goal: complete within 5.5h)\\n\\nFAILURE MODES TO WATCH:\\n1. Sparse mask corruption → attn_weights all-zero rows → no gradient/output\\n   Fix: Verify mask is boolean True (attend) not float 1.0; check softmax doesn't collapse\\n\\n2. Girth=4 and girth=8 masks perform identically\\n   Fix: Verify masks have different structures (plot adjacency patterns), verify attention actually differs\\n\\n3. All tasks show flat accuracy across masks\\n   Fix: Check full attention oracle is working (should be ~95%+); if oracle also flat, data/task might be trivial\\n\\n4. Memory spike on inference\\n   Fix: Reduce batch size to 1, reduce context length to 2K\\n\\n5. Mask application silently fails (attention_mask kwarg ignored)\\n   Fix: Add debug prints inside custom attention function to confirm mask is received and applied\"\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```

### [34] ASSISTANT · 2026-06-26 00:34:36 UTC

```
Perfect! I've written a detailed, actionable plan for the sparse attention girth experiment. Here's what the plan covers:

## Plan Summary

**Title:** Sparse Attention Girth & Multi-Hop Reasoning

**Compute Profile:** GPU (needed for Llama-3-8B-Instruct inference)

### Key Components:

**1. Implementation Pseudocode** (~400 lines)
- **Phase 1:** Mask generation (random d-regular, PEG greedy algorithm, algebraic projective-plane construction, baselines)
- **Phase 2:** Girth measurement via BFS (O(n²) algorithm to find shortest cycles)
- **Phase 3:** Model loading & attention hook injection (HuggingFace AttentionInterface API)
- **Phase 4:** RULER evaluation (CWE, VT, Passkey tasks) with inference pipeline
- **Phase 5:** Analysis & JSON output (correlation metrics, scatter plots, success criteria)

**2. Fallback Plan** (7 scenarios)
- Model OOM → downgrade to smaller LLMs
- Attention hook fails → monkey-patch model.forward()
- PEG too slow → use smaller n for proof-of-concept
- Algebraic construction expensive → pre-computed Paley graphs
- RULER unavailable → hand-crafted synthetic multi-hop tasks
- Girth measurement slow → sample from subset of nodes
- Inference bottleneck → reduce examples/contexts tested

**3. Testing Plan** (5 stages)
- **Stage 1 (5 min):** Unit tests on mask generation & girth algorithm
- **Stage 2 (15 min):** Integration test (model load, attention hook, RULER pipeline)
- **Stage 3 (30 min):** Smoke test (1 mask, 3 tasks, 5 examples each)
- **Stage 4 (30 min):** Ramp-up (2-3 masks, all tasks, 10-20 examples)
- **Stage 5:** Production run (5 masks, all tasks, 50-100 examples, all context lengths)

The plan is grounded in research:
- **RULER benchmark:** CWE (aggregation), VT (multi-hop), Passkey (single-hop) with 50-100 examples per task
- **Girth algorithms:** BFS-based shortest cycle detection (O(n²)), PEG greedy construction (O(n·d²·log n))
- **Attention injection:** HuggingFace's AttentionInterface + custom sparse mask application in softmax
- **Analysis:** Pearson correlation r(girth, accuracy) with bootstrap CIs, task-specific scatter plots

The result is written to `./.terminal_claude_agent_struct_out.json` as required.

Sources:
- [RULER benchmark in lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness/blob/main/lm_eval/tasks/ruler/README.md)
- [HuggingFace Attention Interface Documentation](https://huggingface.co/docs/transformers/v4.57.2/attention_interface)
- [PEG Algorithm for LDPC Construction](https://research.ibm.com/publications/regular-and-irregular-progressive-edge-growth-tanner-graphs)
- [Bipartite Girth Algorithms](https://people.csail.mit.edu/virgi/6.890/lecture10.pdf)
- [Projective Plane Incidence Graphs](https://epubs.siam.org/doi/abs/10.1137/070688225)
```
