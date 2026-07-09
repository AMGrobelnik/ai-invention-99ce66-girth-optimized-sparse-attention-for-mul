# gen_plan_research_1 — test_idea

> Phase: `invention_loop` · round 2 · `gen_plan`
> Run: `run_Yetsvn0grQOu` — Sparse Long Text Attention
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `gen_plan_research_1` (terminal_claude_agent, claude-haiku-4-5)

### [1] CONFIG · 2026-06-26 00:32:21 UTC

```
model: claude-haiku-4-5 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_2/gen_plan/gen_plan_research_1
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
You are expanding an artifact direction of type: RESEARCH

RESEARCH
Web research to answer key questions — like a researcher making decisions.
Runtime: LLM Agent, no code execution.
Tools: the aii-web-tools skill (web search, page fetch, regex grep over full page/PDF text).
Capabilities: Find, synthesize, and compare information across sources; survey SOTA and best practices.
Deps: REQUIRED none | OPTIONAL other RESEARCH to build on prior findings
</artifact_type_info>

<available_resources>
<software_constraints>
- Python only implementation
- Python standard library and all popular PyPI packages available (numpy, pandas, scikit-learn, scipy, matplotlib, requests, etc.)
- Local parallelism encouraged: multiprocessing, asyncio, threading — see aii-parallel-computing skill
- LLM API calls must go through OpenRouter only (no direct OpenAI, Anthropic, etc.)
- **HARD LIMIT**: Maximum $10 USD total spend on LLM API calls (OpenRouter). Track cumulative cost after every call and STOP IMMEDIATELY if approaching this limit. Never exceed this budget under any circumstances.
</software_constraints>
</available_resources>

<time_budget>

The research executor has 3h total (including writing code, debugging, testing, and fixing errors).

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

id: research_iter2_dir1
type: research
objective: >-
  Verify novelty of girth-optimized sparse attention and clarify what the LDPC analogy can and cannot claim given transformer-specific
  complexities (softmax, residuals, value vectors).
approach: >-
  Conduct systematic literature review targeting: (1) Exphormer details (verify whether it uses girth or spectral properties;
  distinguish novelty claim); (2) Girth or cycle-length analysis in transformer attention (search 'girth attention', 'cycle
  transformer', 'bipartite attention structure'); (3) Graph-theoretic sparse attention design (Jaszczur et al. NeurIPS 2021
  'Sparse Is Enough', Roy et al. Routing Transformer, Cho et al. SBM-Transformer); (4) Efficient attention for long-context
  LLMs (FlashAttention Dao et al., H2O Zhang et al., Streaming LLM Xiao et al., LongLoRA Chen et al., S²-Attn, MInference);
  (5) Coding-theoretic properties that do/do not transfer to transformers (LDPC belief propagation assumes message independence
  and tree-like factor graphs; transformers have softmax as global softmax normalization, residuals create paths outside attention
  graph, value vectors mix information non-linearly). Synthesize into: (a) Updated related work section acknowledging Exphormer,
  efficient attention, and sparse structure analysis; (b) Honest statement: 'The LDPC girth analogy is an empirical conjecture
  inspired by coding theory, not a formal consequence. While both belief propagation and transformer attention perform iterative
  message-passing, transformers lack the independence guarantees of BP on trees due to global softmax normalization, residual
  out-of-graph paths, and value-vector mixing. We empirically test whether approximate girth benefits persist despite these
  differences.'; (c) Sharpened novelty: 'To our knowledge, this is the first application of explicit girth optimization (via
  PEG and algebraic constructions) to bipartite sparse attention masks in transformer decoders, distinct from spectral-property-based
  expander designs (Exphormer).' Also note Moore bound scaling issue: 'At practical densities (d~16), maximum achievable girth
  is approximately 7–8 (Moore bound 2*log_d(n) for n=32k), making the LDPC target g≥2L=64 unachievable. We test the empirical
  hypothesis that partial girth benefits (girth 6–8 vs 4) persist even far below this threshold.'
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

RESEARCH executor scope:
  Output: research_out.json with {answer, sources, follow_up_questions} + research_report.md
  DOES: Web research — search, read, synthesize information from papers/docs/APIs into a structured report
  DOES NOT: Run code, download files, execute scripts, compute anything — no shell/Python access
  Use for literature surveys, API documentation, technical specifications — pure information gathering
</artifact_executor_scope>

<artifact_planning_rules>
RESEARCH: Plan early — findings guide dataset selection, experiment design, and methodology.
</artifact_planning_rules>

<compute_profiles>
Choose the compute profile this artifact needs for execution.
Available profiles for research artifacts:
  - cpu_light: 4 vCPUs, 16GB RAM — proofs, research, lightweight tasks (fallback: memory-optimized CPUs first (cpu3m → cpu5m), then GPU hosts last-ditch)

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
  "description": "Plan for a RESEARCH artifact.",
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
    "question": {
      "default": "",
      "description": "The specific research question to investigate",
      "title": "Question",
      "type": "string"
    },
    "research_plan": {
      "description": "Step-by-step plan for web research to gather this research",
      "title": "Research Plan",
      "type": "string"
    },
    "explanation": {
      "description": "Why this research matters and what question it answers",
      "title": "Explanation",
      "type": "string"
    }
  },
  "required": [
    "title",
    "research_plan",
    "explanation"
  ],
  "title": "ResearchPlan",
  "type": "object"
}
```

IMPORTANT: This task is NOT complete until you Write `./.terminal_claude_agent_struct_out.json`.
````

### [3] HUMAN-USER prompt · 2026-06-26 00:32:33 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```

### [4] ASSISTANT · 2026-06-26 00:32:39 UTC

```
I'll create a detailed research plan by first exploring the key topics via web research, then writing a concrete plan the executor can follow.
```

### [5] TOOL CALL — Skill · 2026-06-26 00:32:39 UTC

```
aii-web-tools
```

### [6] TOOL RESULT — Skill · 2026-06-26 00:32:39 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [7] TOOL CALL — Skill · 2026-06-26 00:32:39 UTC

```
aii-web-tools
```

### [8] TOOL RESULT — Skill · 2026-06-26 00:32:39 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [9] TOOL CALL — Skill · 2026-06-26 00:32:39 UTC

```
aii-web-tools
```

### [10] TOOL RESULT — Skill · 2026-06-26 00:32:39 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [11] TOOL CALL — Skill · 2026-06-26 00:32:39 UTC

```
aii-web-tools
```

### [12] TOOL RESULT — Skill · 2026-06-26 00:32:39 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [13] TOOL CALL — ToolSearch · 2026-06-26 00:32:41 UTC

```
{'query': 'select:WebSearch,WebFetch'}
```

### [14] TOOL RESULT — ToolSearch · 2026-06-26 00:32:41 UTC

```
{"matches": ["WebSearch", "WebFetch"], "query": "select:WebSearch,WebFetch", "total_deferred_tools": 21}
```

### [15] TOOL CALL — WebSearch · 2026-06-26 00:32:45 UTC

```
Exphormer expander graph transformer 2023
```

### [16] TOOL CALL — WebSearch · 2026-06-26 00:32:45 UTC

```
girth cycle length bipartite attention graph transformer
```

### [17] TOOL CALL — WebSearch · 2026-06-26 00:32:45 UTC

```
FlashAttention H2O sparse attention long context transformer
```

### [18] TOOL CALL — WebSearch · 2026-06-26 00:32:45 UTC

```
LDPC belief propagation message passing tree factor graph independence
```

### [19] TOOL RESULT — WebSearch · 2026-06-26 00:32:51 UTC

```
{"query": "Exphormer expander graph transformer 2023", "results": [{"tool_use_id": "srvtoolu_01YRSL2Vt4jVcK4JPNxwrVWf", "content": [{"title": "Exphormer: Scaling Graph Transformers with Expander Graphs | OpenReview", "url": "https://openreview.net/forum?id=8Tr3v4ueNd7"}, {"title": "Exphormer: Sparse Transformers for Graphs | OpenReview", "url": "https://openreview.net/forum?id=3Ge74dgjjU"}, {"title": "Exphormer: Scaling transformers for graph-structured data", "url": "https://research.google/blog/exphormer-scaling-transformers-for-graph-structured-data/"}, {"title": "Exphormer: Scaling Transformers for Graph-Structured Data - ExecuteAI Software", "url": "https://www.executeai.software/exphormer-scaling-transformers-for-graph-structured-data-2/"}, {"title": "Papers with Code - Exphormer: Sparse Transformers for Graphs", "url": "https://paperswithcode.com/paper/exphormer-sparse-transformers-for-graphs"}, {"title": "[2303.06147] Exphormer: Sparse Transformers for Graphs", "url": "https://arxiv.org/abs/2303.06147"}, {"title": "Attending to Graph Transformers", "url": "https://arxiv.org/pdf/2302.04181"}, {"title": "Size Transferability of Graph Transformers with Convolutional Positional Encodings", "url": "https://arxiv.org/pdf/2602.15239"}, {"title": "A Survey on Structure-Preserving Graph Transformers", "url": "https://arxiv.org/pdf/2401.16176"}, {"title": "Polynormer: Polynomial-Expressive Graph Transformer in Linear Time", "url": "https://arxiv.org/pdf/2403.01232"}]}, "Based on the search results, here's what I found about Exphormer:\n\n## Overview\n\nExphormer is a framework for building powerful and scalable graph transformers that consists of a sparse attention mechanism based on virtual global nodes and expander graphs. It was presented at ICML 2023.\n\n## Key Innovation\n\nGraph transformers remain challenging to scale to large graphs while maintaining accuracy competitive with message-passing networks. Exphormer's mathematical characteristics—such as spectral expansion, pseudorandomness, and sparsity—yield graph transformers with complexity only linear in the size of the graph.\n\n## Technical Approach\n\nExphormer constructs its interaction graph by combining edges from the input graph (local attention), edges from a constant-degree expander graph (expander attention), and edges from every node to a small set of virtual nodes (global attention).\n\n## Results\n\nIncorporating Exphormer into the GraphGPS framework produces models with competitive empirical results on a wide variety of graph datasets, including state-of-the-art results on three datasets, and can scale to datasets on larger graphs than shown in previous graph transformer architectures."], "durationSeconds": 5.842674431, "searchCount": 1}
```

### [20] TOOL RESULT — WebSearch · 2026-06-26 00:32:54 UTC

```
{"query": "FlashAttention H2O sparse attention long context transformer", "results": [{"tool_use_id": "srvtoolu_01HLfsdX6vHBuMExxtghSUmV", "content": [{"title": "[2205.14135] FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness", "url": "https://arxiv.org/abs/2205.14135"}, {"title": "S2-Attention: Hardware-Aware Context Sharding Among Attention Heads", "url": "https://arxiv.org/pdf/2407.17678"}, {"title": "Alleviating Forgetfulness of Linear Attention by Hybrid Sparse Attention and Contextualized Learnable Token Eviction", "url": "https://arxiv.org/pdf/2510.20787"}, {"title": "Summary: FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning - Wentao's Blog", "url": "https://wentao.site/flash_attention_v2_summary/"}, {"title": "Block Sparse Flash Attention", "url": "https://www.arxiv.org/pdf/2512.07011"}, {"title": "The Evolution of FlashAttention | ICLR Blogposts 2026", "url": "https://iclr-blogposts.github.io/2026/blog/2026/the-evolution-of-flashattention/"}, {"title": "FlexPrefill: A Context-Aware Sparse Attention Mechanism for Efficient   Long-Sequence Inference", "url": "https://arxiv.org/pdf/2502.20766"}, {"title": "MInference 1.0: Accelerating Pre-filling for Long-Context LLMs via   Dynamic Sparse Attention", "url": "https://arxiv.org/pdf/2407.02490"}, {"title": "DuoAttention: Efficient Long-Context LLM Inference with Retrieval and   Streaming Heads", "url": "https://arxiv.org/pdf/2410.10819"}, {"title": "FlashAttention-3: Fast and Accurate Attention with Asynchrony and Low-precision", "url": "https://arxiv.org/html/2407.08608v1"}]}, "Based on the search results, here's what I found about FlashAttention, H2O, sparse attention, and long-context transformers:\n\n## FlashAttention\n\nFlashAttention is an IO-aware exact attention algorithm that uses tiling to reduce the number of memory reads/writes between GPU high bandwidth memory (HBM) and GPU on-chip SRAM. FlashAttention and block-sparse FlashAttention enable longer context in Transformers, yielding higher quality models with improvements like 0.7 better perplexity on GPT-2 and 6.4 points of lift on long-document classification.\n\n## FlashAttention-2\n\nFlashAttention-2 is a new GPU kernel for exact (non-approximate) Transformer attention that targets long-context training/inference by cutting memory traffic to O(N) while pushing throughput close to matrix-multiply (GEMM) efficiency.\n\n## Sparse Attention with Long Context\n\nBlock-sparse patterns can be fused with FlashAttention-2 kernels to reach 100k+ token context at high efficiency. Composable APIs provide block-sparse patterns that can leverage FlashAttention-style tiled kernels for the non-zero blocks, combining sparsity with IO-efficient execution.\n\n## H2O and Token Eviction\n\nThe original designs of the H2O and TOVA algorithms are not compatible with FlashAttention during pre-filling, as they rely on attention scores to perform token eviction. Since attention scores in FlashAttention are never materialized, these algorithms cannot be used in pre-filling."], "durationSeconds": 6.5077543, "searchCount": 1}
```

### [21] TOOL RESULT — WebSearch · 2026-06-26 00:32:54 UTC

```
{"query": "girth cycle length bipartite attention graph transformer", "results": [{"tool_use_id": "srvtoolu_01ChstPPu2Jh9UAKDYJgceFk", "content": [{"title": "Bipartite Graph Construction Techniques", "url": "https://www.emergentmind.com/topics/bipartite-graph-construction"}, {"title": "Cycles Girth Bipartite graphs Weighting", "url": "https://www.cs.auckland.ac.nz/compsci220s1c/lectures/2016S1C/CS220-Lectures24-26.pdf"}, {"title": "A Note on Bipartite Graphs without 2k-Cycles.", "url": "https://web.math.princeton.edu/~naor/homepage%20files/bipartite2k.pdf"}, {"title": "Generative Adversarial Transformers", "url": "https://arxiv.org/pdf/2103.01209"}, {"title": "BiG-Transformer: Integrating Hierarchical Features for Transformer via Bipartite Graph | Request PDF", "url": "https://www.researchgate.net/publication/347020186_BiG-Transformer_Integrating_Hierarchical_Features_for_Transformer_via_Bipartite_Graph"}, {"title": "BiG-Transformer: Integrating Hierarchical Features for Transformer via Bipartite Graph | IEEE Conference Publication | IEEE Xplore", "url": "https://ieeexplore.ieee.org/document/9207132/"}, {"title": "Published as a conference paper at ICLR 2022 HOW ATTENTIVE ARE GRAPH ATTENTION", "url": "https://arxiv.org/pdf/2105.14491"}, {"title": "EDGE-Rec: Efficient and Data-Guided Edge Diffusion For Recommender   Systems Graphs", "url": "https://arxiv.org/pdf/2409.14689"}, {"title": "HiGen: Hierarchical Graph Generative Networks", "url": "https://arxiv.org/pdf/2305.19337"}, {"title": "PolyFormer: Scalable Node-wise Filters via Polynomial Graph Transformer", "url": "https://arxiv.org/pdf/2407.14459"}]}, "The search results provide information about graph theory concepts and transformer architectures, though not all concepts are addressed together in a single unified way. Here's what I found:\n\n## Girth and Cycle Length\n\nIn coding theory and spectral graph theory, designing bipartite graphs with large girth (minimum cycle length) and predetermined degrees is fundamental, especially for low-density parity-check (LDPC) codes. The avoidance of short cycles, particularly 4-cycles and 6-cycles, is paramount for good code performance and matrix incoherence.\n\n## Bipartite Attention in Transformers\n\nSeveral transformer variants employ bipartite graph structures with attention mechanisms:\n\n- The Bipartite Transformer features a bipartite graph between two groups of variables, with forms of attention computed over the bipartite graph – such as Simplex attention and Duplex attention, depending on the direction in which information propagates.\n\n- BiG-Transformer employs attention with bipartite-graph structure to replace the fully-connected self-attention mechanism in Transformer, where two parts of the graph are designed for integrating hierarchical semantic information, and two types of connection are proposed to fuse information from different positions.\n\n- A Graph Diffusion Transformer (GDiT) proposes a transformer architecture based on Diffusion Transformers that applies custom attention mechanisms better suited to attention on bipartite graphs.\n\nThe search results don't appear to contain research that directly combines girth/cycle length analysis with bipartite attention graph transformers in a unified theoretical framework."], "durationSeconds": 7.082265778000001, "searchCount": 1}
```

### [22] TOOL RESULT — WebSearch · 2026-06-26 00:32:54 UTC

```
{"query": "LDPC belief propagation message passing tree factor graph independence", "results": [{"tool_use_id": "srvtoolu_017c5EdqvgA1uRM7k4a4Dvdm", "content": [{"title": "Quantum-enhanced belief propagation for LDPC decoding", "url": "https://arxiv.org/pdf/2412.08596"}, {"title": "Belief propagation — Grokipedia", "url": "https://grokipedia.com/page/Belief_propagation"}, {"title": "Informed Dynamic Scheduling for Belief-Propagation Decoding of LDPC Codes | IEEE Conference Publication | IEEE Xplore", "url": "https://ieeexplore.ieee.org/document/4288829/"}, {"title": "Tree-Structure Expectation Propagation for LDPC Decoding over the BEC", "url": "https://arxiv.org/pdf/1201.0715"}, {"title": "Unsourced Random Access with Coded Compressed Sensing: Integrating AMP   and Belief Propagation", "url": "https://arxiv.org/pdf/2010.04364"}, {"title": "Learning in Deep Factor Graphs with Gaussian Belief Propagation", "url": "https://arxiv.org/pdf/2311.14649"}, {"title": "Gaussian Belief Propagation: Theory and Aplication", "url": "https://arxiv.org/pdf/0811.2518"}, {"title": "Channel Coding Toward 6G: Technical Overview and Outlook", "url": "https://arxiv.org/pdf/2405.07547"}, {"title": "Graph Neural Networks for Propositional Model Counting", "url": "https://arxiv.org/pdf/2205.04423"}, {"title": "Lecture 25: LDPC Codes and Belief Propagation", "url": "https://www.cs.cmu.edu/~aarti/Class/10704_Spring15/lecs/lec25.pdf"}]}, "I've completed the web search. Here are the key findings related to LDPC belief propagation, message passing, tree factor graphs, and independence:\n\n## Overview\n\nLow-density parity-check (LDPC) codes are usually decoded by running an iterative belief-propagation, or message-passing, algorithm over the factor graph of the code.\n\n## Belief Propagation on Factor Graphs\n\nIn its standard form, known as the sum-product algorithm, BP operates on factor graphs, which bipartition variables and factors for clearer message passing. Each message is passed along the edge between one factor and one variable, with messages traveling in both directions.\n\n## Tree-Structured Graphs and Exactness\n\nA critical property is that the belief propagation algorithm is equivalent to maximum-likelihood decoding for tree graphs; but for graphs with cycles, there are no convergence guarantees, even though it performs well in practice. More specifically, the belief propagation routine is guaranteed to converge to the correct marginals in tree-structured graphs but not for graphs containing cycles.\n\n## Independence and Trees\n\nThe exactness of BP on trees relates to independence properties: The acyclic structure ensures that information flows without redundancy or contradiction, allowing messages to encapsulate complete conditional dependencies, and the algorithm requires only one forward-backward pass to obtain all marginals.\n\n## LDPC Codes with Cycles\n\nThe excellent performance of BP in LDPC decoding applications may be attributed to the sparsity of the graphs, which ensures that cycles in the graph are long, and inference may be performed as if it were a tree."], "durationSeconds": 7.8031647699999995, "searchCount": 1}
```

### [23] TOOL CALL — WebFetch · 2026-06-26 00:33:02 UTC

```
URL: https://arxiv.org/abs/2303.06147
Prompt: What is Exphormer? What graph properties does it use (expander graphs, spectral gap, girth)? How does it construct sparse attention? Is it for sequence transformers or only graph transformers?
```

### [24] TOOL CALL — WebSearch · 2026-06-26 00:33:02 UTC

```
PEG algorithm progressive edge growth LDPC girth
```

### [25] TOOL CALL — WebSearch · 2026-06-26 00:33:02 UTC

```
Moore bound girth regular bipartite graph degree
```

### [26] TOOL CALL — WebSearch · 2026-06-26 00:33:02 UTC

```
H2O token eviction sparse attention long context LLM
```

### [27] TOOL RESULT — WebFetch · 2026-06-26 00:33:06 UTC

```
{"bytes": 46508, "code": 200, "codeText": "OK", "result": "# Exphormer: Sparse Transformers for Graphs\n\n**What is Exphormer?**\n\nExphormer is a framework for constructing powerful and scalable graph transformers. According to the abstract, it \"consists of a sparse attention mechanism based on two mechanisms: virtual global nodes and expander graphs.\"\n\n**Graph Properties Used**\n\nThe paper leverages specific mathematical characteristics of expander graphs. It mentions that these properties—\"spectral expansion, pseduorandomness, and sparsity\"—enable transformers with linear complexity relative to graph size while maintaining theoretical guarantees.\n\n**Sparse Attention Construction**\n\nThe mechanism employs two key components: virtual global nodes and expander graphs. These work together to create the sparse attention pattern, though the webpage doesn't detail the specific construction process.\n\n**Scope: Graph Transformers Only**\n\nExphormer is designed specifically for graph transformers, not general sequence transformers. The framework integrates into the GraphGPS architecture and demonstrates competitive performance across multiple graph datasets, including state-of-the-art results on three benchmarks.", "durationMs": 4197, "url": "https://arxiv.org/abs/2303.06147"}
```

### [28] TOOL RESULT — WebSearch · 2026-06-26 00:33:08 UTC

```
{"query": "Moore bound girth regular bipartite graph degree", "results": [{"tool_use_id": "srvtoolu_018ZLiPv2S6v8STmGoV8k9u4", "content": [{"title": "Variations and Generalizations of Moore Graphs. Iwont 2012, Bandung", "url": "https://people.math.aau.dk/~leif/foredrag/Bandung-MooreGraphs.pdf"}, {"title": "Moore graphs and beyond: A survey of the degree/diameter problem Mirka Miller", "url": "https://www.combinatorics.org/files/Surveys/ds14/ds14v2-2013.pdf"}, {"title": "Moore graph - Wikipedia", "url": "https://en.wikipedia.org/wiki/Moore_graph"}, {"title": "Bipartite biregular Moore graphs∗", "url": "https://arxiv.org/pdf/2103.11443"}, {"title": "On new record graphs close to bipartite Moore graphs", "url": "https://arxiv.org/pdf/2005.02427"}, {"title": "Algebraic Graph Theory: A Spectral Moore Bound for Bipartite ...", "url": "https://www.youtube.com/watch?v=XX9AiHoXljI"}, {"title": "An entropy based proof of the Moore bound for irregular graphs", "url": "https://arxiv.org/pdf/1011.1058"}, {"title": "Small graphs and hypergraphs of given degree and girth", "url": "https://arxiv.org/pdf/2201.07117"}, {"title": "Bipartite Biregular Cages and Block Designs", "url": "https://arxiv.org/pdf/1907.11568"}, {"title": "Regular graphs of large girth and arbitrary degree", "url": "https://arxiv.org/pdf/1110.5259"}]}, "Based on the search results, here's what I found about the Moore bound for regular bipartite graphs with girth and degree:\n\n## Moore Bound for Bipartite Graphs\n\nIf a graph with degree ∆ and girth 2D has order MB(∆, D) then it is regular and bipartite and it is said to be a bipartite Moore graph.\n\nThe specific formula for the Moore bound for bipartite graphs is: MB(∆, D) := 2(1 + (∆−1) + (∆−1)² + ... + (∆−1)^(D−1))\n\nAlternatively, this can be expressed as: n ≥ M(∆,g)^b = 2((∆−1)^(g/2) − 1)/(∆−2) where g is the girth.\n\n## Key Results\n\nFor degrees 1 or 2, bipartite Moore graphs are K₂ and the 2D-cycles, respectively. However, when ∆ ≥ 3, the possibility of the existence of bipartite Moore graphs was settled by Feit and Higman in 1964 and, independently, by Singleton in 1966.\n\nA bipartite graph with degree ∆ and diameter D has at most MB(∆, D) vertices."], "durationSeconds": 6.071600292999996, "searchCount": 1}
```

### [29] TOOL RESULT — WebSearch · 2026-06-26 00:33:08 UTC

```
{"query": "PEG algorithm progressive edge growth LDPC girth", "results": [{"tool_use_id": "srvtoolu_01SUtkf3hm7WSeA9p8KrMuSH", "content": [{"title": "Improved progressive edge-growth algorithm for fast encodable LDPC codes | Journal on Wireless Communications and Networking | Springer Nature Link", "url": "https://link.springer.com/article/10.1186/1687-1499-2012-178"}, {"title": "Randomized Progressive Edge-Growth (RandPEG) | IEEE Conference Publication | IEEE Xplore", "url": "https://ieeexplore.ieee.org/document/4658712/"}, {"title": "Efficient Progressive Edge-Growth Algorithm Based on Chinese Remainder Theorem | IEEE Journals & Magazine | IEEE Xplore", "url": "https://ieeexplore.ieee.org/document/6725573/"}, {"title": "(PDF) Improved progressive edge-growth algorithm for fast encodable LDPC codes", "url": "https://www.researchgate.net/publication/257877786_Improved_progressive_edge-growth_algorithm_for_fast_encodable_LDPC_codes"}, {"title": "Constructing LDPC Codes with Any Desired Girth", "url": "https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8000767/"}, {"title": "Generalized Adaptive Network Coded Cooperation (GANCC): A Unified   Framework for Network Coding and Channel Coding", "url": "https://arxiv.org/pdf/1002.3629"}, {"title": "(PDF) Improved Progressive-Edge-Growth (PEG) Construction of Irregular LDPC Codes", "url": "https://www.researchgate.net/publication/4115700_Improved_Progressive-Edge-Growth_PEG_Construction_of_Irregular_LDPC_Codes"}, {"title": "Generating LDPC Tanner Graphs using the Progressive Edge Growth (PEG) Algorithm · Issue #70 · quantumgizmos/ldpc", "url": "https://github.com/quantumgizmos/ldpc/issues/70"}, {"title": "Strong Secrecy on the Binary Erasure Wiretap Channel Using Large-Girth   LDPC Codes", "url": "https://arxiv.org/pdf/1009.3130"}]}, "I've found relevant information about the PEG algorithm. Here's what the search results show:\n\n## PEG Algorithm Overview\n\nThe progressive edge-growth (PEG) algorithm is known to construct low-density parity-check (LDPC) codes at finite code lengths with large girths by establishing edges between symbol and check nodes in an edge-by-edge manner.\n\n## How It Works\n\nThe PEG algorithm construction builds a Tanner graph, or equivalently a parity-check matrix, for an LDPC code by establishing edges between the symbol nodes and the check nodes in an edge-by-edge manner and maximizing the girth in a greedy fashion. More specifically, edges are greedily added into the LDPC code to maximize the length of the current shortest cycle such that the algorithms manage to make the girth larger.\n\n## Purpose\n\nThe PEG algorithm is for generating Tanner graphs (parity check matrices) for LDPC codes, and its main goal is to avoid short cycles in the graph, which improves performance under iterative algorithms such as BP.\n\n## Computational Complexity\n\nThe complexity of the PEG algorithm scale is O(nm), where n is the number of symbol nodes and m is the number of check nodes.\n\n## Variations\n\nThe search results also show several improvements and variations of the PEG algorithm, including the Linear-Encoding PEG (LPEG), Randomized PEG (RandPEG), and algorithms based on the Chinese Remainder Theorem for handling larger code sizes more efficiently."], "durationSeconds": 6.4294559200000005, "searchCount": 1}
```

### [30] TOOL RESULT — WebSearch · 2026-06-26 00:33:10 UTC

```
{"query": "H2O token eviction sparse attention long context LLM", "results": [{"tool_use_id": "srvtoolu_01WriwXTCfBkKhyZnJYcZ5BQ", "content": [{"title": "H2EAL: Hybrid-Bonding Architecture with Hybrid Sparse Attention for Efficient Long-Context LLM Inference", "url": "https://arxiv.org/pdf/2508.16653"}, {"title": "SlimInfer: Accelerating Long-Context LLM Inference via Dynamic Token Pruning", "url": "https://arxiv.org/html/2508.06447v1"}, {"title": "HyLRA: Hybrid Layer Reuse Attention for Efficient Long-Context Inference", "url": "https://arxiv.org/pdf/2602.00777"}, {"title": "HeteroCache: A Dynamic Retrieval Approach to Heterogeneous KV Cache Compression for Long-Context LLM Inference", "url": "https://arxiv.org/pdf/2601.13684"}, {"title": "Lag-Relative Sparse Attention In Long Context Training", "url": "https://arxiv.org/pdf/2506.11498"}, {"title": "AQUA: Attention via QUery mAgnitudes for Memory and Compute Efficient Inference in LLMs", "url": "https://arxiv.org/pdf/2509.11155"}, {"title": "DuoAttention: Efficient Long-Context LLM Inference with Retrieval and   Streaming Heads", "url": "https://arxiv.org/pdf/2410.10819"}, {"title": "In-context KV-Cache Eviction for LLMs via Attention-Gate", "url": "https://arxiv.org/pdf/2410.12876"}, {"title": "Long-Context Modeling with Dynamic Hierarchical Sparse Attention for Memory-Constrained LLM Inference", "url": "https://arxiv.org/html/2510.24606"}]}, "Based on the search results, here's what I found about H2O token eviction, sparse attention, and long-context LLMs:\n\n## H2O Token Eviction Method\n\nH2O proposes a heavy-hitter oracle that evicts tokens with low cumulative attention scores. More specifically, H2O identifies \"Heavy Hitter\" tokens by monitoring their accumulated attention scores over time, and its eviction policy dynamically retains a balance of these important H2 tokens alongside the most recent tokens.\n\n## How It Addresses Long-Context LLM Inference\n\nLong-context LLM inference increases the computation and memory requirements induced by the KV cache, which becomes the prominent bottleneck, and sparse attention techniques have been proposed to reduce the number of attended tokens during each decoding step. Dynamic sparsity prunes less relevant tokens according to the input-based attention scores, offering better flexibility and utilization of the memory.\n\n## Limitations\n\nHowever, H2O has notable limitations. The original designs of the H2O and TOVA algorithms are not compatible with FlashAttention during pre-filling, as they rely on attention scores to perform token eviction, and since attention scores in FlashAttention are never materialized, these algorithms cannot be used in pre-filling. Additionally, while highly effective at reducing the memory and compute footprint, this approach risks the permanent loss of information, which can lead to a non-trivial degradation in model quality if important, but not immediately \"heavy-hitting\" tokens are discarded."], "durationSeconds": 7.873614564000003, "searchCount": 1}
```

### [31] ASSISTANT · 2026-06-26 00:33:12 UTC

```
Now let me search for more information on softmax normalization and residual connections in transformers, and also check on the specific evaluation benchmarks mentioned in the hypothesis.
```

### [32] TOOL CALL — WebSearch · 2026-06-26 00:33:12 UTC

```
RULER benchmark multi-hop reasoning CWE NIAH VT 2024
```

### [33] TOOL CALL — WebSearch · 2026-06-26 00:33:12 UTC

```
softmax normalization global coupling transformer attention
```

### [34] TOOL CALL — WebSearch · 2026-06-26 00:33:12 UTC

```
2WikiMultiHopQA long context question answering dataset
```

### [35] TOOL CALL — WebSearch · 2026-06-26 00:33:12 UTC

```
projective plane algebraic graph construction girth 6
```

### [36] TOOL RESULT — WebSearch · 2026-06-26 00:33:18 UTC

```
{"query": "RULER benchmark multi-hop reasoning CWE NIAH VT 2024", "results": [{"tool_use_id": "srvtoolu_01EBM8qSNwoy295SazX9JNEs", "content": [{"title": "Tucano 2 Cool: Better Open Source LLMs for Portuguese", "url": "https://arxiv.org/pdf/2603.03543"}, {"title": "Predicting Future Utility: Global Combinatorial Optimization for Task-Agnostic KV Cache Eviction", "url": "https://arxiv.org/pdf/2602.08585"}, {"title": "Q-RAG: Long Context Multi-step Retrieval via Value-based Embedder Training", "url": "https://arxiv.org/pdf/2511.07328"}, {"title": "Long-context Language Models Fail in Basic Retrieval Tasks Without Sufficient Reasoning Steps", "url": "https://arxiv.org/pdf/2410.04422"}, {"title": "PARSE: An Open-Domain Reasoning Question Answering Benchmark for Persian", "url": "https://arxiv.org/pdf/2602.01246"}, {"title": "Expansion Span: Combining Fading Memory and Retrieval in Hybrid State Space Models", "url": "https://arxiv.org/pdf/2412.13328"}, {"title": "[2404.06654] RULER: What's the Real Context Size of Your Long-Context Language Models?", "url": "https://arxiv.org/abs/2404.06654"}, {"title": "What are the Essential Factors in Crafting Effective Long Context Multi-Hop Instruction Datasets? Insights and Best Practices", "url": "https://arxiv.org/html/2409.01893"}, {"title": "Hybrid Associative Memories", "url": "https://arxiv.org/pdf/2603.22325"}, {"title": "EntropyLong: Effective Long-Context Training via Predictive Uncertainty", "url": "https://arxiv.org/pdf/2510.02330"}]}, "Based on the search results, I found comprehensive information about the RULER benchmark and its various components. Here's what I discovered:\n\n## RULER Benchmark Overview\n\nThe RULER benchmark is a synthetic benchmark with flexible configurations for customized sequence length and task complexity. RULER is designed to evaluate long-context language models beyond the standard retrieval-based \"needle-in-a-haystack\" (NIAH) tests, introducing flexible configurations to customize sequence length and task complexity.\n\n## Task Categories\n\nThe RULER benchmark consists of four different task categories: retrieval, multi-hop tracing, aggregation, and question answering.\n\n### Key Components:\n\n**Retrieval Tasks (NIAH):**\nRetrieval includes Single NIAH (S-NIAH), Multi-keys NIAH (MK-NIAH), Multi-values NIAH (MV-NIAH), and Multi-queries NIAH (MQ-NIAH), which test the model's robustness against distractors and its ability to retrieve diverse types and quantities of needles.\n\n**Multi-hop Tracing (VT):**\nTo evaluate coreference chain resolution, RULER utilizes a Variable Tracking (VT) task, requiring the model to trace variable assignment chains across the long context.\n\n**Aggregation:**\nAggregation tests the ability to aggregate relevant information spanning long-range context, with tasks including Common Words Extraction (CWE) and Frequent Words Extraction (FWE), where the model identifies words based on their frequency distribution."], "durationSeconds": 6.144220185999998, "searchCount": 1}
```

### [37] TOOL RESULT — WebSearch · 2026-06-26 00:33:19 UTC

```
{"query": "2WikiMultiHopQA long context question answering dataset", "results": [{"tool_use_id": "srvtoolu_01ACEtsyetcXv9WCsxp2ZRGc", "content": [{"title": "GraphReader: Building Graph-based Agent to Enhance Long-Context   Abilities of Large Language Models", "url": "https://arxiv.org/pdf/2406.14550"}, {"title": "FanOutQA: A Multi-Hop, Multi-Document Question Answering Benchmark for   Large Language Models", "url": "https://arxiv.org/pdf/2402.14116"}, {"title": "ParallelSearch: Train your LLMs to Decompose Query and Search Sub-queries in Parallel with Reinforcement Learning", "url": "https://arxiv.org/pdf/2508.09303"}, {"title": "Decomposing Complex Questions Makes Multi-Hop QA Easier and More   Interpretable", "url": "https://arxiv.org/pdf/2110.13472"}, {"title": "Retrieval Meets Reasoning: Dynamic In-Context Editing for Long-Text   Understanding", "url": "https://arxiv.org/pdf/2406.12331"}, {"title": "Modeling Contextual Passage Utility for Multihop Question Answering", "url": "https://arxiv.org/pdf/2512.06464"}, {"title": "Iterative Hierarchical Attention for Answering Complex Questions over   Long Documents", "url": "https://arxiv.org/pdf/2106.00200"}, {"title": "Multi-hop QA Datasets Overview", "url": "https://www.emergentmind.com/topics/multi-hop-qa-datasets"}, {"title": "README.md · framolfese/2WikiMultihopQA at main", "url": "https://huggingface.co/datasets/framolfese/2WikiMultihopQA/blob/main/README.md"}, {"title": "Locate Then Ask: Interpretable Stepwise Reasoning for Multi-hop Question   Answering", "url": "https://arxiv.org/pdf/2208.10297"}]}, "Based on the search results, here's what I found about the 2WikiMultiHopQA dataset:\n\n## Overview\n\n2WikiMultiHopQA is a multi-hop question answering dataset comprising 192,606 examples that addresses critical limitations in existing multi-hop QA benchmarks by guaranteeing genuine multi-hop reasoning requirements.\n\n## Dataset Composition and Structure\n\nThe dataset contains a total of 192,606 questions jointly constructed through the Wikipedia document set and the Wikidata knowledge base, all of which require multihop reasoning, and the data are split into a training set (167,454 questions), a development set (12,576 questions) and a test set (12,576 questions).\n\n## Question Types and Construction\n\nThe dataset uniquely combines structured data from Wikidata and unstructured text from Wikipedia summaries, leveraging logical rules and carefully designed templates to generate four distinct question types: comparison (requiring quantitative or logical comparisons), inference (requiring understanding of logical rules), compositional (requiring sequential answering of sub-questions), and bridge comparison (combining bridge entity identification with comparative reasoning).\n\n## Key Features\n\nA distinguishing feature of 2WikiMultiHopQA is the inclusion of evidence information, which provides complete reasoning paths from question to answer, serving the dual purposes of enabling comprehensive explanations for model predictions and facilitating rigorous evaluation of reasoning capabilities.\n\n2WikiMultihopQA is curated from Wikipedia, consisting of systematically constructed 5-hop questions using manual templates, with an average context length of 4,887 words."], "durationSeconds": 6.571904789, "searchCount": 1}
```

### [38] TOOL RESULT — WebSearch · 2026-06-26 00:33:21 UTC

```
{"query": "projective plane algebraic graph construction girth 6", "results": [{"tool_use_id": "srvtoolu_0169YoF59JNrAYE3EuPEmHu5", "content": [{"title": "Constructions of small regular bipartite graphs of girth 6 - Araujo‐Pardo - 2011 - Networks - Wiley Online Library", "url": "https://onlinelibrary.wiley.com/doi/abs/10.1002/net.20392"}, {"title": "finite projective plane", "url": "https://planetmath.org/finiteprojectiveplane"}, {"title": "Attainable bounds for algebraic connectivity and maximally-connected   regular graphs", "url": "https://arxiv.org/pdf/2307.07308"}, {"title": "On regular graphs of girth six arising from projective planes - ScienceDirect", "url": "https://www.sciencedirect.com/science/article/pii/S0195669812001229"}, {"title": "A CONSTRUCTION OF FINITE PROJECTIVE PLANES | Advances and Applications in Discrete Mathematics", "url": "https://pphmjopenaccess.com/aadm/article/view/4193?articlesBySimilarityPage=2"}, {"title": "On Mixed Cages of Girth 6", "url": "https://arxiv.org/pdf/2401.14768"}, {"title": "Projective plane graphs and 3-rigidity", "url": "https://arxiv.org/pdf/2003.05514"}, {"title": "Domination in designs", "url": "https://arxiv.org/pdf/1405.3436"}, {"title": "Dynamic Cage Survey Geoﬀrey Exoo and Robert Jajcay", "url": "https://www.combinatorics.org/files/Surveys/ds16/ds16v1-2008.pdf"}, {"title": "Error detecting and correcting memories", "url": "https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4547882"}]}, "I found relevant information about projective plane algebraic graph construction and girth 6. Here are the key findings:\n\n## Projective Plane Graphs and Girth 6\n\nA projective plane PG(2,q), where q is a prime power, is a degree q+1 regular graph of girth 6 and is one of the few Moore graphs.\n\n### Construction Method\n\nTo construct a projective plane graph, given a degree d, consider a finite field F of size q=d-1. A line in PG(2,q) is a non-zero tuple (a,b,c) with a,b,c in F, modded by scalar multiplication equivalence. A line can be represented uniquely by rescaling the first non-zero coordinate to one: either (1,b,c), (0,1,c), or (0,0,1). There are q²+q+1 such lines, and a point P=(x,y,z) in PG(2,q) has the same form as a line.\n\n### Applications to Regular Graphs\n\nStructures in the projective plane of order q can be found which allow construction of small k-regular balanced bipartite graphs of girth 6 for all k≤q. Brown constructed small k-regular graphs of girth six as induced subgraphs of the incidence graph of a projective plane of order q, q≥k.\n\n### Geometric Characterization\n\nDiameter 3 and girth 6 are not only necessary for the graph to represent a projective plane, they are also sufficient, and form an alternative formulation of what it means to be a projective plane."], "durationSeconds": 7.017731459000002, "searchCount": 1}
```

### [39] TOOL RESULT — WebSearch · 2026-06-26 00:33:21 UTC

```
{"query": "softmax normalization global coupling transformer attention", "results": [{"tool_use_id": "srvtoolu_01FjtwfSJRjthAcqExAXqY6C", "content": [{"title": "CAPS: Unifying Attention, Recurrence, and Alignment in Transformer-based Time Series Forecasting", "url": "https://arxiv.org/html/2602.02729"}, {"title": "Multi-Head Softmax Attention Transformer", "url": "https://www.emergentmind.com/topics/multi-head-softmax-attention-transformer"}, {"title": "Global Self-Attention for Transformers : Mathematical Explanation! How is it Different from Spatio-Temporal Attention? | by Chinmay Kapoor | Medium", "url": "https://medium.com/@kapoorchinmay231/global-self-attention-for-transformers-mathematical-explanation-2feeede0d3c1"}, {"title": "Attention by Synchronization in Coupled Oscillator Networks", "url": "https://arxiv.org/html/2606.12059"}, {"title": "COSFORMER : RETHINKING SOFTMAX IN ATTENTION", "url": "https://openreview.net/pdf?id=Bl8CQrx2Up4"}, {"title": "DLGSANet: Lightweight Dynamic Local and Global Self-Attention Networks   for Image Super-Resolution", "url": "https://arxiv.org/pdf/2301.02031"}, {"title": "ATTENTION BY SYNCHRONIZATION IN COUPLED OSCILLATOR NETWORKS A PREPRINT", "url": "https://arxiv.org/pdf/2606.12059"}, {"title": "Capacity-Controlled Global Attention for Graph Transformers", "url": "https://arxiv.org/html/2604.17324"}, {"title": "CAPS: Unifying Attention, Recurrence, and Alignment in Transformer-based Time Series Forecasting", "url": "https://arxiv.org/pdf/2602.02729"}, {"title": "The Softmax Function for Attention Weights", "url": "https://apxml.com/courses/foundations-transformers-architecture/chapter-2-attention-mechanism-core-concepts/softmax-attention-weights"}]}, "Here are the search results for \"softmax normalization global coupling transformer attention\":\n\n## Key Findings\n\n**Global Coupling Through Softmax Normalization:**\nA single layer of softmax attention couples all tokens through global normalization, preventing token-independent decay for transient dynamics. This is a fundamental limitation for time series with local shocks.\n\n**Softmax Function in Attention:**\nAttention scores are computed by taking a dot product of the query vector with key vectors, followed by a softmax operation to normalize the scores, which then determine the weighting of value vectors. Softmax transforms raw alignment scores into a probability distribution, enabling the model to selectively weight and combine information from Value vectors based on Query-Key similarities.\n\n**Why Softmax is Used:**\nThe softmax function is chosen for its ability to create a \"winner-takes-all\" scenario, where the highest scores get significantly more weight and lower scores are nearly zeroed out, allowing the model to focus on the most relevant information while ignoring the less relevant.\n\n**Challenges and Alternatives:**\nComputing all-pairs query-key similarities and applying a global exponential normalization scales quadratically with sequence length, dominating inference cost. Recent research explores alternatives—for example, CAPS introduces a structured attention mechanism that decouples global aggregation through a weighted Riemann softmax function called the Clock mechanism."], "durationSeconds": 7.433009990999999, "searchCount": 1}
```

### [40] ASSISTANT · 2026-06-26 00:33:25 UTC

```
Now let me fetch the RULER paper and look for any prior work on graph cycles in attention:
```

### [41] TOOL CALL — WebFetch · 2026-06-26 00:33:25 UTC

```
URL: https://arxiv.org/abs/2404.06654
Prompt: What does RULER benchmark test? What are the specific tasks CWE, NIAH, VT? How long are the context lengths?
```

### [42] TOOL CALL — WebSearch · 2026-06-26 00:33:25 UTC

```
over-squashing graph neural networks information bottleneck long paths
```

### [43] TOOL CALL — WebSearch · 2026-06-26 00:33:25 UTC

```
residual connections information path transformer layers
```

### [44] TOOL RESULT — WebFetch · 2026-06-26 00:33:29 UTC

```
{"bytes": 47707, "code": 200, "codeText": "OK", "result": "# RULER Benchmark Overview\n\n## What RULER Tests\n\nRULER is a synthetic benchmark that evaluates long-context language models more comprehensively than simple retrieval tests. It \"expands upon the vanilla NIAH test to encompass variations with diverse types and quantities of needles\" and introduces \"multi-hop tracing and aggregation to test behaviors beyond searching from context.\"\n\n## Specific Tasks\n\nThe abstract mentions RULER includes \"13 representative tasks\" but only provides explicit details about a few:\n\n- **NIAH (Needle-in-a-Haystack)**: The traditional retrieval task examining \"the ability to retrieve a piece of information (the 'needle') from long distractor texts (the 'haystack')\"\n- **Multi-hop tracing and aggregation**: New task categories testing more sophisticated reasoning\n\nThe specific acronyms \"CWE\" and \"VT\" are not mentioned in the provided content.\n\n## Context Lengths\n\nThe paper evaluates models at varying lengths without specifying exact standard lengths. Key findings include:\n- Models claim context sizes of \"32K tokens or greater\"\n- Only half maintain satisfactory performance at 32K tokens\n- Yi-34B supports \"context length of 200K\"\n\nThe research demonstrates that despite strong NIAH performance, models show \"large performance drops as the context length increases.\"", "durationMs": 4952, "url": "https://arxiv.org/abs/2404.06654"}
```

### [45] TOOL RESULT — WebSearch · 2026-06-26 00:33:31 UTC

```
{"query": "over-squashing graph neural networks information bottleneck long paths", "results": [{"tool_use_id": "srvtoolu_0112hDKepHTGnhGN1Tg3Acke", "content": [{"title": "[2006.05205] On the Bottleneck of Graph Neural Networks and its Practical Implications", "url": "https://arxiv.org/abs/2006.05205"}, {"title": "ICLR Poster On the Bottleneck of Graph Neural Networks and its Practical Implications", "url": "https://iclr.cc/virtual/2021/poster/2575"}, {"title": "On the Bottleneck of Graph Neural Networks and its Practical Implications | OpenReview", "url": "https://openreview.net/forum?id=i80OPhOCVH2"}, {"title": "When Graph Neural Networks Meet Dynamic Mode Decomposition", "url": "https://arxiv.org/pdf/2410.05593"}, {"title": "on the bottleneck of graph neural networks", "url": "https://openreview.net/pdf?id=i80OPhOCVH2"}, {"title": "On the Bottleneck of Graph Neural Networks and its Practical   Implications", "url": "https://arxiv.org/pdf/2006.05205"}, {"title": "[2111.14522] Understanding over-squashing and bottlenecks on graphs via curvature", "url": "https://arxiv.org/abs/2111.14522"}, {"title": "Understanding the Failure Modes of Transformers through the Lens of Graph Neural Networks", "url": "https://arxiv.org/pdf/2512.09182"}, {"title": "A Remedy for Over-Squashing in Graph Learning via ...", "url": "https://arxiv.org/pdf/2508.11390"}, {"title": "Over-squashing in Graph Neural Networks: : A comprehensive survey: Neurocomputing: Vol 642, No C", "url": "https://dl.acm.org/doi/10.1016/j.neucom.2025.130389"}]}, "I've found relevant research on over-squashing in graph neural networks. Here's what the literature shows:\n\n## Overview\n\nGNNs are susceptible to a bottleneck when aggregating messages across a long path, which causes the over-squashing of exponentially growing information into fixed-size vectors. This is a fundamental limitation of how GNNs propagate information across graphs.\n\n## The Problem\n\nOne of the major problems in training GNNs was their struggle to propagate information between distant nodes in the graph, causing them to fail to propagate messages originating from distant nodes and perform poorly when the prediction task depends on long-range interaction.\n\nMore specifically, in GNNs, the receptive field grows exponentially, not linearly, making the over-squashing effect particularly severe. For tasks where sufficiently long-range information propagation is necessary, GNNs can not even fit the training data even with sufficient number of layers.\n\n## Susceptibility Varies by Architecture\n\nGNNs that absorb incoming edges equally, such as GCN and GIN, are more susceptible to over-squashing than GAT and GGNN.\n\nThe search results show this is an active area of research with multiple papers proposing solutions to mitigate over-squashing in GNNs."], "durationSeconds": 6.651962438000003, "searchCount": 1}
```

### [46] TOOL RESULT — WebSearch · 2026-06-26 00:33:31 UTC

```
{"query": "residual connections information path transformer layers", "results": [{"tool_use_id": "srvtoolu_011DqHZ68GtWubDdBB7BiYr7", "content": [{"title": "Day 19: 21 Days of Building a Small Language Model: Residual Connections | by Prashant Lakhera | Dec, 2025 | Medium", "url": "https://devopslearning.medium.com/welcome-to-day-19-of-21-days-of-building-a-small-language-model-2b927a0f89e7"}, {"title": "Why Are Residual Connections Important in Transformer Architectures? | Baeldung on Computer Science", "url": "https://www.baeldung.com/cs/transformer-networks-residual-connections"}, {"title": "Residual Connections: The Gradient Highways Enabling Deep Transformers - Interactive | Michael Brenndoerfer | Michael Brenndoerfer", "url": "https://mbrenndoerfer.com/writing/residual-connections-gradient-highways-deep-transformers"}, {"title": "The Role of Layer Normalization and Residual Connections", "url": "https://apxml.com/courses/how-to-build-a-large-language-model/chapter-4-transformer-architecture/layer-norm-residual-connections"}, {"title": "Add & Norm Layers (Residual Connections)", "url": "https://apxml.com/courses/introduction-to-transformer-models/chapter-3-transformer-encoder-decoder-architecture/add-norm-layers"}, {"title": "Improving Zero-Shot Translation by Disentangling Positional Information", "url": "https://arxiv.org/pdf/2012.15127"}, {"title": "A survey of the Vision Transformers and their CNN-Transformer based   Variants", "url": "https://arxiv.org/pdf/2305.09880"}, {"title": "Skip Connections in Transformer Models - MachineLearningMastery.com", "url": "https://machinelearningmastery.com/skip-connections-in-transformer-models/"}, {"title": "Introduction to Transformers: an NLP Perspective", "url": "https://arxiv.org/pdf/2311.17633"}, {"title": "Transformer-based CoVaR: Systemic Risk in Textual Information", "url": "https://arxiv.org/pdf/2602.12490"}]}, "Based on the web search results, here's what I found about residual connections and information paths in transformer layers:\n\n## Key Functions of Residual Connections\n\nResidual connections help preserve information as it flows through the network, and even if a layer's transformation is not perfect, the original information is still available through the residual path. They provide a direct path that allows information to flow from one layer to a later layer, skipping the intermediate transformations.\n\n## Implementation in Transformers\n\nIn transformer architectures, residual connections are used extensively within each transformer block, with each block typically having two residual connections: one after the attention mechanism and one after the feed-forward network. In the Transformer, the input to a sub-layer is added directly to the output of that sub-layer.\n\n## Gradient Flow Benefits\n\nBy adding a simple shortcut that lets information bypass each layer, residual connections transform the optimization landscape, and instead of learning absolute transformations, layers learn small adjustments. In transformer models, skip connections are applied around each sublayer (attention and feed-forward networks), providing a path for gradients to flow backward, enabling transformer models to converge faster.\n\n## Role in Deep Transformers\n\nThe transformer architecture relies heavily on residual connections, not as an optional enhancement, but as a fundamental design principle that makes training possible. Residual connections facilitate gradient flow and information propagation through deep networks, and their combined use with layer normalization is a critical factor enabling the successful training of deep Transformer models."], "durationSeconds": 7.312320049000009, "searchCount": 1}
```

### [47] ASSISTANT · 2026-06-26 00:34:39 UTC

```
Now I have enough context to write a detailed, actionable research plan. Let me create the JSON output file:
```

### [48] TOOL CALL — Write · 2026-06-26 00:34:39 UTC

````
File: ./.terminal_claude_agent_struct_out.json

{
  "title": "LDPC Girth Novelty & Transformer Sparse Attention",
  "summary": "Systematic literature review to verify the novelty of girth-optimized sparse attention in transformers, clarify what insights from LDPC coding theory transfer to transformers given their architectural differences (softmax coupling, residuals, value vectors), and identify key evaluation benchmarks and prior work on sparse attention design.",
  "runpod_compute_profile": "cpu_light",
  "question": "Is girth optimization of sparse attention bipartite graphs a novel application to transformers? What are the key differences between LDPC belief propagation and transformer attention that limit the theoretical guarantees? What existing work exists on sparse attention design principles and long-context evaluation benchmarks?",
  "research_plan": "# Research Plan: LDPC Girth & Sparse Attention Transfer to Transformers\n\n## Objective\nVerify novelty of girth-optimized sparse attention masks for transformers, clarify limitations of the LDPC analogy given transformer-specific complexities, and identify required benchmark implementations and baseline sparse attention methods.\n\n## Phase 1: Novelty Verification (Steps 1–3)\n\n### Step 1: Exphormer Deep Dive\n**Goal:** Determine if Exphormer already uses girth optimization or other graph-theoretic criteria for attention masks.\n\n**Actions:**\n- Fetch and read Exphormer paper (arxiv.org/abs/2303.06147) in full to understand:\n  - What graph properties does it optimize for? (spectral gap, expansion, girth, or other?)\n  - Is it specific to graph transformers (input is a graph) or does it apply to sequence transformers?\n  - What is the sparse attention construction method (virtual nodes + expanders)?\n  - Are the expanders Ramanujan graphs, and if so, do they explicitly target girth?\n- **Key differentiation claim to verify:** \"Exphormer uses spectral properties of expanders; our hypothesis proposes explicit girth optimization via PEG/algebraic constructions, which are spectral-agnostic. This is distinct novelty.\"\n- Document: (1) Exphormer's actual approach, (2) whether girth is mentioned, (3) degree of overlap with girth-based design.\n\n### Step 2: Graph-Theoretic Sparse Attention Prior Work\n**Goal:** Find all prior work combining graph theory (cycles, girth, expansion) with transformer/attention design.\n\n**Search queries:**\n- \"girth cycle attention transformer\" (prior searches returned mostly false positives on unrelated works)\n- \"graph structure sparse attention\" + \"bipartite\" + \"transformer\"\n- \"expander graph attention\", \"spectral gap attention\"\n- \"SBM-Transformer\" (mentioned in hypothesis as content-adaptive, not girth-optimized), Routing Transformer (Roy et al. 2021), \"Sparse Transformers\" (Child et al. 2019, strided patterns)\n- Check papers citing Exphormer for related work on attention graph structure\n\n**Expected findings:** Likely none will use girth explicitly for sequence attention masks (based on initial searches). Document:\n- Exphormer (graph transformers, spectral properties)\n- SBM-Transformer (probabilistic bipartite masks, no girth mention)\n- Routing Transformer (content-adaptive)\n- Child et al. strided/local patterns (have many 4-cycles but not analyzed)\n\n**Novelty statement to draft:** \"To our knowledge, this is the first application of explicit girth optimization (via PEG and algebraic constructions) to bipartite sparse attention masks in sequence transformers, distinct from spectral-property designs (Exphormer) and content-adaptive sampling (SBM, Routing).\"\n\n### Step 3: Efficient Attention & Long-Context Mechanisms\n**Goal:** Catalog existing static sparse attention designs (sliding window, random, strided, bigbird) and dynamic approaches (H2O, MInference) to clarify where girth-based masks fit.\n\n**Searches & reads:**\n- BigBird (Zaheer et al. 2020): combines sliding window + random + global tokens for linear complexity. Document girth of sliding window (many 4-cycles from stride). No girth analysis in paper.\n- FlashAttention (Dao et al., 2022-2024): IO-efficient exact attention, not sparse. Block-sparse variants enable static block patterns. Document whether it discusses sparse mask design principles.\n- H2O (Zhang et al.): dynamic token eviction by heavy-hitter attention scores. Not compatible with FlashAttention pre-filling. Document: incompatibility with static masks if token eviction is content-dependent.\n- MInference (Xiao et al.): dynamic sparse attention for long-context prefilling. Document interaction with static mask designs.\n- S²-Attn, LongLoRA, Streaming-LLM: collect brief descriptions.\n\n**Deliverable:** Table summarizing: (1) mask design (static vs dynamic), (2) design principle (content-adaptive, strided, random, expander, etc.), (3) girth mentioned? (4) context length tested.\n\n---\n\n## Phase 2: LDPC-to-Transformer Theory Gap (Steps 4–6)\n\n### Step 4: LDPC Belief Propagation Independence & Trees\n**Goal:** Understand the conditions under which LDPC belief propagation is guaranteed correct, and which transformer features violate these conditions.\n\n**Fetch & read:**\n- CMU lecture on LDPC codes and BP (search result: \"Lecture 25: LDPC Codes and Belief Propagation\")\n- Key paper: \"Tree-Structure Expectation Propagation for LDPC Decoding over the BEC\" (arxiv 1201.0715) for exactness on trees\n- Gallager 1962 original and MacKay 1999 surveys for girth-to-BP-failure connection\n\n**Document:**\n- BP is exact on tree-structured factor graphs: messages encapsulate full conditional independence\n- BP on graphs with cycles: no convergence guarantees, but long cycles (high girth) approximate tree-like neighborhoods for T iterations\n- The g ≥ 2T threshold: on a girth-g graph, any T-step BP trajectory from a node sees a tree-like local neighborhood (no cycles completed in 2T steps)\n- **Critical assumption:** BP messages are products of independent local computations; correctness relies on messages arriving un-correlated\n\n### Step 5: Softmax Normalization as Global Coupling\n**Goal:** Explain how softmax breaks the independence assumption LDPC-BP relies on.\n\n**Read:**\n- COSFORMER paper (OpenReview 2023) on rethinking softmax in attention\n- Medium article \"Global Self-Attention for Transformers\"\n- Papers on linear/kernel attention as alternatives to softmax\n\n**Key findings to document:**\n- Softmax normalization couples all query-key pairs globally: Z = Σ_j exp(q_i · k_j). Each attention weight depends on all scores in the sequence.\n- LDPC-BP: each variable node's outgoing message to a check node is independent of messages from other variables to the same check (product structure)\n- Transformer softmax: all attention weights are jointly normalized; information leaks globally even in sparse attention because the denominator includes all keys, not just attended ones\n- This violates the factorization assumption BP relies on\n- **Implication:** Even if sparse attention graph has high girth (tree-like structure for L layers), the softmax coupling can reintroduce global dependencies that undermine the independence guarantees\n\n### Step 6: Residual Connections & Value Projection Information Mixing\n**Goal:** Document how residuals and value projections create information paths outside the attention graph.\n\n**Read:**\n- \"Residual Connections: The Gradient Highways...\" article for residual mechanics in transformers\n- Intro to Transformers (arxiv 2311.17633) section on Skip Connections\n\n**Document:**\n- Residual connections: x_i^(l+1) = x_i^(l) + Attention(x_i^(l)) + FFN(x_i^(l)). Information from layer l can bypass l+1 and reach l+2 directly.\n- The sparse attention graph only models Attention(...) edges, not the x^(l) → x^(l+1) shortcut\n- **Implication:** Even if attention has high girth, a token's representation in layer l+2 depends not only on L=2 layers of attention-graph message-passing, but also on its original token embedding (layer 0 → layer 2 residual path)\n- This means the effective information propagation graph is NOT the sparse attention bipartite graph; it includes residual shortcuts\n- Value projections: the value matrix V mixes information non-linearly after aggregation. A girth-optimized attention graph does not control how values are combined.\n\n---\n\n## Phase 3: Evaluation Benchmarks & Methodology (Steps 7–9)\n\n### Step 7: RULER Benchmark Details\n**Goal:** Understand RULER task definitions, expected performance metrics, and context lengths for multi-hop reasoning tests.\n\n**Fetch & read:**\n- RULER paper (arxiv 2404.06654) in full\n- Understand all 13 tasks and which are multi-hop (CWE, VT) vs single-hop retrieval (NIAH)\n\n**Document:**\n- Task definitions:\n  - **CWE (Common Words Extraction):** Aggregation task. Model identifies N most frequent words in long context. Tests information aggregation, not direct multi-hop reasoning. Girth might help less here if aggregation is distributive.\n  - **VT (Variable Tracking):** Multi-hop coreference chain resolution. Model tracks variable assignments across long code/pseudocode snippets. E.g., x=1; y=x+2; z=y*3; what is z? Requires following chains of 3+ hops. **Predicted high girth benefit: YES** (direct multi-hop dependency).\n  - **NIAH variants:** Single retrieval (NIAH should be girth-insensitive; flat performance across girth values predicted)\n- Context lengths: varies, but RULER tests up to 32k tokens\n- Evaluation metric: exact accuracy on answers\n- Baseline models tested (to check robustness)\n\n### Step 8: 2WikiMultiHopQA & Multi-Hop QA Benchmarks\n**Goal:** Understand 2WikiMultiHopQA format and why it is good for testing girth hypothesis (requires genuine multi-hop reasoning).\n\n**Fetch & read:**\n- 2WikiMultiHopQA HuggingFace dataset page for structure\n- Original paper if findable (search: \"2WikiMultiHopQA\" + pdf)\n- Understand: (1) How many hops? (2) Context format (long document concatenation? or separate documents to retrieve?), (3) Metrics\n\n**Document:**\n- ~192k questions, 5-hop average reasoning required\n- Evidence chains show the full path from question to answer\n- If context is long contiguous document: tests whether sparse attention can trace multi-hop reasoning paths\n- If context requires retrieval: primarily tests retrieval, less relevant to girth (girth helps propagation given the full context)\n- Prepare note: \"If 2Wiki context is document-concatenation, it directly tests girth hypothesis; if retrieval-based, it tests a different capability (token importance ranking).\"\n\n### Step 9: Inference-Time vs Fine-Tuning Evaluation\n**Goal:** Clarify the methodological issue of applying inference-time sparse mask substitution vs fine-tuned models.\n\n**Read:**\n- Papers on sparse attention robustness to mask change at inference time\n- Works on \"mask transfer\" or \"attention pattern generalization\"\n\n**Document:**\n- **Inference-time substitution:** Replace attention mask in a pre-trained model at inference. Problem: the model was trained with full attention (or a different mask). Unknown whether performance drop is due to (a) girth/structure, or (b) distribution shift.\n- **Fine-tuning:** Train/fine-tune the model with each sparse mask. Isolates structure effect from distribution shift. Expensive but rigorous.\n- **From-scratch:** Train models with each mask from initialization. Cleanest; no pretrain-ft mismatch. Very expensive.\n- **Hypothesis design decision:** Primary evaluation should be fine-tuned or from-scratch (if budget allows). Inference-time transfer is secondary exploratory analysis.\n- Note computational cost: fine-tuning Llama-8B on each mask type is expensive; from-scratch at small scale (e.g., 1B model, 2k context) is an alternative.\n\n---\n\n## Phase 4: Mask Construction Methods (Steps 10–11)\n\n### Step 10: PEG Algorithm & Implementation\n**Goal:** Understand PEG (Progressive Edge Growth) for LDPC code construction and how to adapt it for attention mask generation.\n\n**Read:**\n- \"Improved progressive edge-growth algorithm for fast encodable LDPC codes\" (Springer, on ResearchGate)\n- \"Progressive Edge Growth (PEG)\" GitHub implementations (e.g., quantumgizmos/ldpc)\n- Algorithm pseudocode: add edges greedily to maximize local girth around each added edge\n\n**Document:**\n- **Input:** degree d (queries attend to d keys), number of nodes n (tokens), target girth g\n- **Output:** d-regular bipartite adjacency matrix\n- **Complexity:** O(nm) or O(nd) for sparse graphs\n- **Key property:** greedy, near-optimal girth (not guaranteed exact girth, but close to Moore bound for most nodes)\n- **For transformers:** treat queries as one partition, keys as the other, build d-regular bipartite mask\n- **Adaptation:** ensure mask is symmetric (if i attends j, should j attend i) or design query-key asymmetry explicitly\n\n### Step 11: Algebraic Constructions (Projective Planes)\n**Goal:** Understand algebraic constructions of girth-6 bipartite graphs and verify feasibility.\n\n**Read:**\n- \"Constructions of small regular bipartite graphs of girth 6\" (Araujo-Pardo 2011, Wiley/ScienceDirect)\n- \"On regular graphs of girth six arising from projective planes\"\n- Lecture/tutorial on finite projective planes over GF(q)\n\n**Document:**\n- **Projective plane PG(2,q):** For prime power q, constructs (q+1)-regular graph of girth exactly 6. Example: q=7 gives 8-regular, girth 6.\n- **Number of nodes:** q² + q + 1. For q=7: 57 nodes. For q=31: 993 nodes. Grows quadratically in degree.\n- **Incidence graph:** q² + q + 1 points (queries) and q² + q + 1 lines (keys). Point i connects to line j if point is on line. Symmetric bipartite graph.\n- **Constraints:** degree must be q+1 for some prime power q. So d ∈ {2,3,4,5,7,8,9,11,13,...}. Cannot arbitrary choose d.\n- **For transformers:** If d=16 (practical density for 32k tokens, ~0.05% density), need q=15. q=15 is not a prime power. Nearest: q=16 (degree 17) or q=13 (degree 14). Slight mismatch.\n- **Takeaway:** Algebraic constructions achieve exact girth 6 but may not perfectly match desired density; PEG is more flexible for arbitrary d.\n\n---\n\n## Phase 5: Synthesis & Moore Bound Scaling (Step 12)\n\n### Step 12: Moore Bound & Realistic Girth Limits\n**Goal:** Verify that the Moore bound limits achievable girth at practical densities, confirming the hypothesis's revision that g ≥ 2L is unachievable.\n\n**Read:**\n- Moore bound formula for bipartite graphs: n ≥ 2(1 + (d-1) + (d-1)² + ... + (d-1)^(g/2-1))\n- Simplify for large d: n ≥ 2(d-1)^(g/2) / (d-2) (approximation)\n\n**Compute:**\n- Given: n = 32,000 (32k tokens), d = 16 (practical density for O(n) attention: 16/32000 ≈ 0.05%)\n- Solve for max achievable girth g such that n ≥ M(d, g):\n  - g=4: n ≥ 2(1 + 15) = 32. ✓ Easily achieved.\n  - g=6: n ≥ 2(1 + 15 + 225) = 482. ✓ Easily achieved.\n  - g=8: n ≥ 2(1 + 15 + 225 + 3375) = 7192. ✓ Achievable.\n  - g=10: n ≥ 2(1 + 15 + ... + 15^4) = 2(1 + 15 + 225 + 3375 + 50625) = 108,482. ✗ Exceeds 32k.\n\n**Result:** For d=16 and n=32k, maximum feasible girth is approximately **g ≈ 8–9**.\n\n**Document:**\n- Moore bound derivation and formula\n- Calculation for d=16, various n (4k, 8k, 32k tokens)\n- Conclusion: girth ≥ 2L = 64 is physically impossible. Realistic target: g=6–8.\n- **Revised hypothesis claim:** \"We test whether partial girth benefits (g=6–8 vs g=4) persist even far below the LDPC threshold g ≥ 2L.\"\n\n---\n\n## Deliverables\n\n### Output: research_out.json\n**Structure:**\n```json\n{\n  \"answer\": \"Detailed synthesis of novelty, theory gaps, and benchmark requirements (see below)\",\n  \"sources\": [\"[list of all URLs fetched and searched]\"],\n  \"follow_up_questions\": [\"Questions for the executor (e.g., 'Should from-scratch training be prioritized or will fine-tuning suffice?')\"],\n  \"novelty_findings\": {\n    \"exphormer\": \"Spectral property-based expanders, graph transformers, distinct from girth optimization\",\n    \"prior_work_summary\": \"(table of sparse attention methods and whether girth is considered)\",\n    \"novel_claim\": \"First explicit girth optimization via PEG/algebraic constructions for sequence transformer bipartite attention masks\"\n  },\n  \"theory_gaps\": {\n    \"softmax_coupling\": \"Global normalization violates LDPC independence assumption\",\n    \"residuals\": \"Bypass attention graph, creating out-of-graph information paths\",\n    \"value_projection\": \"Non-linear mixing of information not controlled by girth\",\n    \"implication\": \"LDPC girth guarantees do NOT directly transfer; empirical hypothesis only\"\n  },\n  \"benchmarks\": {\n    \"ruler\": {\"multi_hop_tasks\": [\"CWE\", \"VT\"], \"single_hop_tasks\": [\"NIAH variants\"], \"context_lengths\": \"up to 32k\"},\n    \"2wikimultihopqa\": {\"hops\": \"5-hop average\", \"question\": \"Is context long-document or retrieval-based?\"},\n    \"longbench\": \"(brief description)\"\n  },\n  \"mask_construction\": {\n    \"peg_algorithm\": \"O(nd) greedy girth maximization; flexible for arbitrary degree d\",\n    \"projective_planes\": \"Exact girth 6, degree q+1 for prime power q; may not match desired density\",\n    \"feasibility_note\": \"Both are polynomial-time; PEG is more flexible\"\n  },\n  \"moore_bound_analysis\": {\n    \"max_girth_for_32k_tokens_d16\": \"g ≈ 8–9\",\n    \"implication\": \"LDPC target g ≥ 64 unachievable; test g ∈ {4, 6, 8} instead\",\n    \"hypothesis_revision_validated\": true\n  },\n  \"methodology_recommendation\": {\n    \"primary_evaluation\": \"Fine-tuned or from-scratch models with each mask (isolates structure from distribution shift)\",\n    \"secondary_analysis\": \"Inference-time mask substitution (exploratory, confounded with distribution shift)\",\n    \"baseline_masks\": [\"full attention\", \"sliding window (girth 4)\", \"random (expected girth 4–5)\", \"high-girth PEG (girth 8)\", \"projective plane (girth 6)\"]\n  }\n}\n```\n\n### Output: research_report.md\n**Sections:**\n1. **Executive Summary:** Novelty is confirmed, theory gaps explained, benchmarks identified.\n2. **Novelty Analysis:** Exphormer vs girth optimization, prior work table.\n3. **LDPC-to-Transformer Transfer Gaps:** Softmax, residuals, value projection with citations.\n4. **Benchmark & Evaluation Plan:** RULER, 2WikiMultiHopQA, longbench details; fine-tuning vs inference.\n5. **Mask Construction Methods:** PEG and projective planes, feasibility, code references.\n6. **Moore Bound Calculation:** Girth limits at practical scales; hypothesis revision justified.\n7. **Recommended Experimental Plan:** Baseline models, mask types, evaluation metrics, compute budget estimate.\n\n---\n\n## Research Timeline & Effort\n\nTotal effort: **~2–2.5 hours** of web research, reading, calculation, and synthesis.\n- Phase 1 (novelty): 40 min (fetching papers, scanning related work)\n- Phase 2 (theory): 35 min (reading LDPC, softmax, residuals papers)\n- Phase 3 (benchmarks): 30 min (RULER, 2WikiMultiHopQA details)\n- Phase 4 (masks): 25 min (PEG, projective planes)\n- Phase 5 (synthesis): 20 min (Moore bound calculation, final synthesis)\n\n**Success criteria for research executor:**\n- All 12 steps completed with cited sources\n- research_out.json contains novelty verdict, theory gaps explained, 3+ recommended benchmarks\n- research_report.md is ready for hypothesis executor to reference\n- Moore bound analysis validates hypothesis revision (g ≥ 2L → g 6–8)\n- No placeholders; all findings specific and actionable\n",
  "explanation": "This research plan directly supports the hypothesis by verifying novelty (Exphormer is spectral-based, not girth-based; no prior work on explicit girth optimization for sequence attention), clarifying which LDPC guarantees do NOT transfer (softmax global coupling, residual shortcuts, value mixing), and identifying the exact benchmarks and masks needed for experimental validation. The plan also validates the hypothesis's key revision: Moore bound limits achievable girth to ~8 at practical scales, making the LDPC target g ≥ 64 impossible and refocusing the empirical claim on g 6–8 vs g 4 benefits. This research output will directly feed the experimental design (confirming baseline masks, benchmark selection, methodology choice between fine-tuning and inference-time substitution) and ensure the executor wastes no effort on already-ruled-out approaches."
}
````

### [49] TOOL RESULT — Write · 2026-06-26 00:34:39 UTC

````
{"type": "create", "filePath": "./.terminal_claude_agent_struct_out.json", "content": "{\n  \"title\": \"LDPC Girth Novelty & Transformer Sparse Attention\",\n  \"summary\": \"Systematic literature review to verify the novelty of girth-optimized sparse attention in transformers, clarify what insights from LDPC coding theory transfer to transformers given their architectural differences (softmax coupling, residuals, value vectors), and identify key evaluation benchmarks and prior work on sparse attention design.\",\n  \"runpod_compute_profile\": \"cpu_light\",\n  \"question\": \"Is girth optimization of sparse attention bipartite graphs a novel application to transformers? What are the key differences between LDPC belief propagation and transformer attention that limit the theoretical guarantees? What existing work exists on sparse attention design principles and long-context evaluation benchmarks?\",\n  \"research_plan\": \"# Research Plan: LDPC Girth & Sparse Attention Transfer to Transformers\\n\\n## Objective\\nVerify novelty of girth-optimized sparse attention masks for transformers, clarify limitations of the LDPC analogy given transformer-specific complexities, and identify required benchmark implementations and baseline sparse attention methods.\\n\\n## Phase 1: Novelty Verification (Steps 1–3)\\n\\n### Step 1: Exphormer Deep Dive\\n**Goal:** Determine if Exphormer already uses girth optimization or other graph-theoretic criteria for attention masks.\\n\\n**Actions:**\\n- Fetch and read Exphormer paper (arxiv.org/abs/2303.06147) in full to understand:\\n  - What graph properties does it optimize for? (spectral gap, expansion, girth, or other?)\\n  - Is it specific to graph transformers (input is a graph) or does it apply to sequence transformers?\\n  - What is the sparse attention construction method (virtual nodes + expanders)?\\n  - Are the expanders Ramanujan graphs, and if so, do they explicitly target girth?\\n- **Key differentiation claim to verify:** \\\"Exphormer uses spectral properties of expanders; our hypothesis proposes explicit girth optimization via PEG/algebraic constructions, which are spectral-agnostic. This is distinct novelty.\\\"\\n- Document: (1) Exphormer's actual approach, (2) whether girth is mentioned, (3) degree of overlap with girth-based design.\\n\\n### Step 2: Graph-Theoretic Sparse Attention Prior Work\\n**Goal:** Find all prior work combining graph theory (cycles, girth, expansion) with transformer/attention design.\\n\\n**Search queries:**\\n- \\\"girth cycle attention transformer\\\" (prior searches returned mostly false positives on unrelated works)\\n- \\\"graph structure sparse attention\\\" + \\\"bipartite\\\" + \\\"transformer\\\"\\n- \\\"expander graph attention\\\", \\\"spectral gap attention\\\"\\n- \\\"SBM-Transformer\\\" (mentioned in hypothesis as content-adaptive, not girth-optimized), Routing Transformer (Roy et al. 2021), \\\"Sparse Transformers\\\" (Child et al. 2019, strided patterns)\\n- Check papers citing Exphormer for related work on attention graph structure\\n\\n**Expected findings:** Likely none will use girth explicitly for sequence attention masks (based on initial searches). Document:\\n- Exphormer (graph transformers, spectral properties)\\n- SBM-Transformer (probabilistic bipartite masks, no girth mention)\\n- Routing Transformer (content-adaptive)\\n- Child et al. strided/local patterns (have many 4-cycles but not analyzed)\\n\\n**Novelty statement to draft:** \\\"To our knowledge, this is the first application of explicit girth optimization (via PEG and algebraic constructions) to bipartite sparse attention masks in sequence transformers, distinct from spectral-property designs (Exphormer) and content-adaptive sampling (SBM, Routing).\\\"\\n\\n### Step 3: Efficient Attention & Long-Context Mechanisms\\n**Goal:** Catalog existing static sparse attention designs (sliding window, random, strided, bigbird) and dynamic approaches (H2O, MInference) to clarify where girth-based masks fit.\\n\\n**Searches & reads:**\\n- BigBird (Zaheer et al. 2020): combines sliding window + random + global tokens for linear complexity. Document girth of sliding window (many 4-cycles from stride). No girth analysis in paper.\\n- FlashAttention (Dao et al., 2022-2024): IO-efficient exact attention, not sparse. Block-sparse variants enable static block patterns. Document whether it discusses sparse mask design principles.\\n- H2O (Zhang et al.): dynamic token eviction by heavy-hitter attention scores. Not compatible with FlashAttention pre-filling. Document: incompatibility with static masks if token eviction is content-dependent.\\n- MInference (Xiao et al.): dynamic sparse attention for long-context prefilling. Document interaction with static mask designs.\\n- S²-Attn, LongLoRA, Streaming-LLM: collect brief descriptions.\\n\\n**Deliverable:** Table summarizing: (1) mask design (static vs dynamic), (2) design principle (content-adaptive, strided, random, expander, etc.), (3) girth mentioned? (4) context length tested.\\n\\n---\\n\\n## Phase 2: LDPC-to-Transformer Theory Gap (Steps 4–6)\\n\\n### Step 4: LDPC Belief Propagation Independence & Trees\\n**Goal:** Understand the conditions under which LDPC belief propagation is guaranteed correct, and which transformer features violate these conditions.\\n\\n**Fetch & read:**\\n- CMU lecture on LDPC codes and BP (search result: \\\"Lecture 25: LDPC Codes and Belief Propagation\\\")\\n- Key paper: \\\"Tree-Structure Expectation Propagation for LDPC Decoding over the BEC\\\" (arxiv 1201.0715) for exactness on trees\\n- Gallager 1962 original and MacKay 1999 surveys for girth-to-BP-failure connection\\n\\n**Document:**\\n- BP is exact on tree-structured factor graphs: messages encapsulate full conditional independence\\n- BP on graphs with cycles: no convergence guarantees, but long cycles (high girth) approximate tree-like neighborhoods for T iterations\\n- The g ≥ 2T threshold: on a girth-g graph, any T-step BP trajectory from a node sees a tree-like local neighborhood (no cycles completed in 2T steps)\\n- **Critical assumption:** BP messages are products of independent local computations; correctness relies on messages arriving un-correlated\\n\\n### Step 5: Softmax Normalization as Global Coupling\\n**Goal:** Explain how softmax breaks the independence assumption LDPC-BP relies on.\\n\\n**Read:**\\n- COSFORMER paper (OpenReview 2023) on rethinking softmax in attention\\n- Medium article \\\"Global Self-Attention for Transformers\\\"\\n- Papers on linear/kernel attention as alternatives to softmax\\n\\n**Key findings to document:**\\n- Softmax normalization couples all query-key pairs globally: Z = Σ_j exp(q_i · k_j). Each attention weight depends on all scores in the sequence.\\n- LDPC-BP: each variable node's outgoing message to a check node is independent of messages from other variables to the same check (product structure)\\n- Transformer softmax: all attention weights are jointly normalized; information leaks globally even in sparse attention because the denominator includes all keys, not just attended ones\\n- This violates the factorization assumption BP relies on\\n- **Implication:** Even if sparse attention graph has high girth (tree-like structure for L layers), the softmax coupling can reintroduce global dependencies that undermine the independence guarantees\\n\\n### Step 6: Residual Connections & Value Projection Information Mixing\\n**Goal:** Document how residuals and value projections create information paths outside the attention graph.\\n\\n**Read:**\\n- \\\"Residual Connections: The Gradient Highways...\\\" article for residual mechanics in transformers\\n- Intro to Transformers (arxiv 2311.17633) section on Skip Connections\\n\\n**Document:**\\n- Residual connections: x_i^(l+1) = x_i^(l) + Attention(x_i^(l)) + FFN(x_i^(l)). Information from layer l can bypass l+1 and reach l+2 directly.\\n- The sparse attention graph only models Attention(...) edges, not the x^(l) → x^(l+1) shortcut\\n- **Implication:** Even if attention has high girth, a token's representation in layer l+2 depends not only on L=2 layers of attention-graph message-passing, but also on its original token embedding (layer 0 → layer 2 residual path)\\n- This means the effective information propagation graph is NOT the sparse attention bipartite graph; it includes residual shortcuts\\n- Value projections: the value matrix V mixes information non-linearly after aggregation. A girth-optimized attention graph does not control how values are combined.\\n\\n---\\n\\n## Phase 3: Evaluation Benchmarks & Methodology (Steps 7–9)\\n\\n### Step 7: RULER Benchmark Details\\n**Goal:** Understand RULER task definitions, expected performance metrics, and context lengths for multi-hop reasoning tests.\\n\\n**Fetch & read:**\\n- RULER paper (arxiv 2404.06654) in full\\n- Understand all 13 tasks and which are multi-hop (CWE, VT) vs single-hop retrieval (NIAH)\\n\\n**Document:**\\n- Task definitions:\\n  - **CWE (Common Words Extraction):** Aggregation task. Model identifies N most frequent words in long context. Tests information aggregation, not direct multi-hop reasoning. Girth might help less here if aggregation is distributive.\\n  - **VT (Variable Tracking):** Multi-hop coreference chain resolution. Model tracks variable assignments across long code/pseudocode snippets. E.g., x=1; y=x+2; z=y*3; what is z? Requires following chains of 3+ hops. **Predicted high girth benefit: YES** (direct multi-hop dependency).\\n  - **NIAH variants:** Single retrieval (NIAH should be girth-insensitive; flat performance across girth values predicted)\\n- Context lengths: varies, but RULER tests up to 32k tokens\\n- Evaluation metric: exact accuracy on answers\\n- Baseline models tested (to check robustness)\\n\\n### Step 8: 2WikiMultiHopQA & Multi-Hop QA Benchmarks\\n**Goal:** Understand 2WikiMultiHopQA format and why it is good for testing girth hypothesis (requires genuine multi-hop reasoning).\\n\\n**Fetch & read:**\\n- 2WikiMultiHopQA HuggingFace dataset page for structure\\n- Original paper if findable (search: \\\"2WikiMultiHopQA\\\" + pdf)\\n- Understand: (1) How many hops? (2) Context format (long document concatenation? or separate documents to retrieve?), (3) Metrics\\n\\n**Document:**\\n- ~192k questions, 5-hop average reasoning required\\n- Evidence chains show the full path from question to answer\\n- If context is long contiguous document: tests whether sparse attention can trace multi-hop reasoning paths\\n- If context requires retrieval: primarily tests retrieval, less relevant to girth (girth helps propagation given the full context)\\n- Prepare note: \\\"If 2Wiki context is document-concatenation, it directly tests girth hypothesis; if retrieval-based, it tests a different capability (token importance ranking).\\\"\\n\\n### Step 9: Inference-Time vs Fine-Tuning Evaluation\\n**Goal:** Clarify the methodological issue of applying inference-time sparse mask substitution vs fine-tuned models.\\n\\n**Read:**\\n- Papers on sparse attention robustness to mask change at inference time\\n- Works on \\\"mask transfer\\\" or \\\"attention pattern generalization\\\"\\n\\n**Document:**\\n- **Inference-time substitution:** Replace attention mask in a pre-trained model at inference. Problem: the model was trained with full attention (or a different mask). Unknown whether performance drop is due to (a) girth/structure, or (b) distribution shift.\\n- **Fine-tuning:** Train/fine-tune the model with each sparse mask. Isolates structure effect from distribution shift. Expensive but rigorous.\\n- **From-scratch:** Train models with each mask from initialization. Cleanest; no pretrain-ft mismatch. Very expensive.\\n- **Hypothesis design decision:** Primary evaluation should be fine-tuned or from-scratch (if budget allows). Inference-time transfer is secondary exploratory analysis.\\n- Note computational cost: fine-tuning Llama-8B on each mask type is expensive; from-scratch at small scale (e.g., 1B model, 2k context) is an alternative.\\n\\n---\\n\\n## Phase 4: Mask Construction Methods (Steps 10–11)\\n\\n### Step 10: PEG Algorithm & Implementation\\n**Goal:** Understand PEG (Progressive Edge Growth) for LDPC code construction and how to adapt it for attention mask generation.\\n\\n**Read:**\\n- \\\"Improved progressive edge-growth algorithm for fast encodable LDPC codes\\\" (Springer, on ResearchGate)\\n- \\\"Progressive Edge Growth (PEG)\\\" GitHub implementations (e.g., quantumgizmos/ldpc)\\n- Algorithm pseudocode: add edges greedily to maximize local girth around each added edge\\n\\n**Document:**\\n- **Input:** degree d (queries attend to d keys), number of nodes n (tokens), target girth g\\n- **Output:** d-regular bipartite adjacency matrix\\n- **Complexity:** O(nm) or O(nd) for sparse graphs\\n- **Key property:** greedy, near-optimal girth (not guaranteed exact girth, but close to Moore bound for most nodes)\\n- **For transformers:** treat queries as one partition, keys as the other, build d-regular bipartite mask\\n- **Adaptation:** ensure mask is symmetric (if i attends j, should j attend i) or design query-key asymmetry explicitly\\n\\n### Step 11: Algebraic Constructions (Projective Planes)\\n**Goal:** Understand algebraic constructions of girth-6 bipartite graphs and verify feasibility.\\n\\n**Read:**\\n- \\\"Constructions of small regular bipartite graphs of girth 6\\\" (Araujo-Pardo 2011, Wiley/ScienceDirect)\\n- \\\"On regular graphs of girth six arising from projective planes\\\"\\n- Lecture/tutorial on finite projective planes over GF(q)\\n\\n**Document:**\\n- **Projective plane PG(2,q):** For prime power q, constructs (q+1)-regular graph of girth exactly 6. Example: q=7 gives 8-regular, girth 6.\\n- **Number of nodes:** q² + q + 1. For q=7: 57 nodes. For q=31: 993 nodes. Grows quadratically in degree.\\n- **Incidence graph:** q² + q + 1 points (queries) and q² + q + 1 lines (keys). Point i connects to line j if point is on line. Symmetric bipartite graph.\\n- **Constraints:** degree must be q+1 for some prime power q. So d ∈ {2,3,4,5,7,8,9,11,13,...}. Cannot arbitrary choose d.\\n- **For transformers:** If d=16 (practical density for 32k tokens, ~0.05% density), need q=15. q=15 is not a prime power. Nearest: q=16 (degree 17) or q=13 (degree 14). Slight mismatch.\\n- **Takeaway:** Algebraic constructions achieve exact girth 6 but may not perfectly match desired density; PEG is more flexible for arbitrary d.\\n\\n---\\n\\n## Phase 5: Synthesis & Moore Bound Scaling (Step 12)\\n\\n### Step 12: Moore Bound & Realistic Girth Limits\\n**Goal:** Verify that the Moore bound limits achievable girth at practical densities, confirming the hypothesis's revision that g ≥ 2L is unachievable.\\n\\n**Read:**\\n- Moore bound formula for bipartite graphs: n ≥ 2(1 + (d-1) + (d-1)² + ... + (d-1)^(g/2-1))\\n- Simplify for large d: n ≥ 2(d-1)^(g/2) / (d-2) (approximation)\\n\\n**Compute:**\\n- Given: n = 32,000 (32k tokens), d = 16 (practical density for O(n) attention: 16/32000 ≈ 0.05%)\\n- Solve for max achievable girth g such that n ≥ M(d, g):\\n  - g=4: n ≥ 2(1 + 15) = 32. ✓ Easily achieved.\\n  - g=6: n ≥ 2(1 + 15 + 225) = 482. ✓ Easily achieved.\\n  - g=8: n ≥ 2(1 + 15 + 225 + 3375) = 7192. ✓ Achievable.\\n  - g=10: n ≥ 2(1 + 15 + ... + 15^4) = 2(1 + 15 + 225 + 3375 + 50625) = 108,482. ✗ Exceeds 32k.\\n\\n**Result:** For d=16 and n=32k, maximum feasible girth is approximately **g ≈ 8–9**.\\n\\n**Document:**\\n- Moore bound derivation and formula\\n- Calculation for d=16, various n (4k, 8k, 32k tokens)\\n- Conclusion: girth ≥ 2L = 64 is physically impossible. Realistic target: g=6–8.\\n- **Revised hypothesis claim:** \\\"We test whether partial girth benefits (g=6–8 vs g=4) persist even far below the LDPC threshold g ≥ 2L.\\\"\\n\\n---\\n\\n## Deliverables\\n\\n### Output: research_out.json\\n**Structure:**\\n```json\\n{\\n  \\\"answer\\\": \\\"Detailed synthesis of novelty, theory gaps, and benchmark requirements (see below)\\\",\\n  \\\"sources\\\": [\\\"[list of all URLs fetched and searched]\\\"],\\n  \\\"follow_up_questions\\\": [\\\"Questions for the executor (e.g., 'Should from-scratch training be prioritized or will fine-tuning suffice?')\\\"],\\n  \\\"novelty_findings\\\": {\\n    \\\"exphormer\\\": \\\"Spectral property-based expanders, graph transformers, distinct from girth optimization\\\",\\n    \\\"prior_work_summary\\\": \\\"(table of sparse attention methods and whether girth is considered)\\\",\\n    \\\"novel_claim\\\": \\\"First explicit girth optimization via PEG/algebraic constructions for sequence transformer bipartite attention masks\\\"\\n  },\\n  \\\"theory_gaps\\\": {\\n    \\\"softmax_coupling\\\": \\\"Global normalization violates LDPC independence assumption\\\",\\n    \\\"residuals\\\": \\\"Bypass attention graph, creating out-of-graph information paths\\\",\\n    \\\"value_projection\\\": \\\"Non-linear mixing of information not controlled by girth\\\",\\n    \\\"implication\\\": \\\"LDPC girth guarantees do NOT directly transfer; empirical hypothesis only\\\"\\n  },\\n  \\\"benchmarks\\\": {\\n    \\\"ruler\\\": {\\\"multi_hop_tasks\\\": [\\\"CWE\\\", \\\"VT\\\"], \\\"single_hop_tasks\\\": [\\\"NIAH variants\\\"], \\\"context_lengths\\\": \\\"up to 32k\\\"},\\n    \\\"2wikimultihopqa\\\": {\\\"hops\\\": \\\"5-hop average\\\", \\\"question\\\": \\\"Is context long-document or retrieval-based?\\\"},\\n    \\\"longbench\\\": \\\"(brief description)\\\"\\n  },\\n  \\\"mask_construction\\\": {\\n    \\\"peg_algorithm\\\": \\\"O(nd) greedy girth maximization; flexible for arbitrary degree d\\\",\\n    \\\"projective_planes\\\": \\\"Exact girth 6, degree q+1 for prime power q; may not match desired density\\\",\\n    \\\"feasibility_note\\\": \\\"Both are polynomial-time; PEG is more flexible\\\"\\n  },\\n  \\\"moore_bound_analysis\\\": {\\n    \\\"max_girth_for_32k_tokens_d16\\\": \\\"g ≈ 8–9\\\",\\n    \\\"implication\\\": \\\"LDPC target g ≥ 64 unachievable; test g ∈ {4, 6, 8} instead\\\",\\n    \\\"hypothesis_revision_validated\\\": true\\n  },\\n  \\\"methodology_recommendation\\\": {\\n    \\\"primary_evaluation\\\": \\\"Fine-tuned or from-scratch models with each mask (isolates structure from distribution shift)\\\",\\n    \\\"secondary_analysis\\\": \\\"Inference-time mask substitution (exploratory, confounded with distribution shift)\\\",\\n    \\\"baseline_masks\\\": [\\\"full attention\\\", \\\"sliding window (girth 4)\\\", \\\"random (expected girth 4–5)\\\", \\\"high-girth PEG (girth 8)\\\", \\\"projective plane (girth 6)\\\"]\\n  }\\n}\\n```\\n\\n### Output: research_report.md\\n**Sections:**\\n1. **Executive Summary:** Novelty is confirmed, theory gaps explained, benchmarks identified.\\n2. **Novelty Analysis:** Exphormer vs girth optimization, prior work table.\\n3. **LDPC-to-Transformer Transfer Gaps:** Softmax, residuals, value projection with citations.\\n4. **Benchmark & Evaluation Plan:** RULER, 2WikiMultiHopQA, longbench details; fine-tuning vs inference.\\n5. **Mask Construction Methods:** PEG and projective planes, feasibility, code references.\\n6. **Moore Bound Calculation:** Girth limits at practical scales; hypothesis revision justified.\\n7. **Recommended Experimental Plan:** Baseline models, mask types, evaluation metrics, compute budget estimate.\\n\\n---\\n\\n## Research Timeline & Effort\\n\\nTotal effort: **~2–2.5 hours** of web research, reading, calculation, and synthesis.\\n- Phase 1 (novelty): 40 min (fetching papers, scanning related work)\\n- Phase 2 (theory): 35 min (reading LDPC, softmax, residuals papers)\\n- Phase 3 (benchmarks): 30 min (RULER, 2WikiMultiHopQA details)\\n- Phase 4 (masks): 25 min (PEG, projective planes)\\n- Phase 5 (synthesis): 20 min (Moore bound calculation, final synthesis)\\n\\n**Success criteria for research executor:**\\n- All 12 steps completed with cited sources\\n- research_out.json contains novelty verdict, theory gaps explained, 3+ recommended benchmarks\\n- research_report.md is ready for hypothesis executor to reference\\n- Moore bound analysis validates hypothesis revision (g ≥ 2L → g 6–8)\\n- No placeholders; all findings specific and actionable\\n\",\n  \"explanation\": \"This research plan directly supports the hypothesis by verifying novelty (Exphormer is spectral-based, not girth-based; no prior work on explicit girth optimization for sequence attention), clarifying which LDPC guarantees do NOT transfer (softmax global coupling, residual shortcuts, value mixing), and identifying the exact benchmarks and masks needed for experimental validation. The plan also validates the hypothesis's key revision: Moore bound limits achievable girth to ~8 at practical scales, making the LDPC target g ≥ 64 impossible and refocusing the empirical claim on g 6–8 vs g 4 benefits. This research output will directly feed the experimental design (confirming baseline masks, benchmark selection, methodology choice between fine-tuning and inference-time substitution) and ensure the executor wastes no effort on already-ruled-out approaches.\"\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
````

### [50] ASSISTANT · 2026-06-26 00:34:55 UTC

```
Perfect! I've written a comprehensive, actionable research plan for investigating the novelty and feasibility of the high-girth sparse attention hypothesis. Here's what I've delivered:

## Summary of the Plan

The research plan is organized into **5 phases with 12 concrete steps**:

**Phase 1: Novelty Verification**
- Deep dive into Exphormer to distinguish it (spectral properties vs explicit girth optimization)
- Survey prior work on graph-theoretic sparse attention (SBM-Transformer, Routing Transformer, BigBird)
- Catalog efficient attention mechanisms (FlashAttention, H2O, MInference) to position girth-based masks

**Phase 2: LDPC-to-Transformer Theory Gap**
- Document LDPC BP exactness conditions (trees, independence, factor graphs)
- Explain softmax global coupling violation of independence assumptions
- Show how residuals and value projections create information paths outside the attention bipartite graph

**Phase 3: Evaluation Benchmarks & Methodology**
- Detailed breakdown of RULER tasks (CWE = aggregation, VT = multi-hop tracing, NIAH = single-hop)
- 2WikiMultiHopQA structure and data format
- Methodological distinction: fine-tuning/from-scratch (isolates structure) vs inference-time substitution (confounded with distribution shift)

**Phase 4: Mask Construction Methods**
- PEG algorithm: O(nd) greedy girth maximization, flexible for arbitrary degree
- Algebraic constructions (projective planes): exact girth 6, degree constraints

**Phase 5: Moore Bound Scaling**
- Concrete calculation: for d=16 (practical density), n=32k tokens, max achievable girth ≈ 8–9
- Validates hypothesis revision: g ≥ 64 unachievable, focus on g 6–8 vs g 4 empirically

## Key Output Structure

The JSON includes:
- **novelty_findings**: Exphormer is spectral-based (distinct), first explicit girth optimization application
- **theory_gaps**: Softmax coupling, residuals, value mixing break LDPC guarantees
- **benchmarks**: RULER (multi-hop + single-hop tasks), 2WikiMultiHopQA, LongBench
- **methodology_recommendation**: Fine-tuned evaluation (primary) vs inference-time (secondary)
- **moore_bound_analysis**: Validates that practical girth limits are g ≤ 9, not g ≥ 64

The plan is designed so the executor can follow it step-by-step without ambiguity, with specific papers to fetch, concrete calculations to perform, and deliverables to produce (research_out.json and research_report.md).
```
