# gen_plan_research_1 — test_idea

> Phase: `invention_loop` · round 1 · `gen_plan`
> Run: `run_Yetsvn0grQOu` — Sparse Long Text Attention
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `gen_plan_research_1` (terminal_claude_agent, claude-haiku-4-5)

### [1] CONFIG · 2026-06-26 00:17:02 UTC

```
model: claude-haiku-4-5 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_1/gen_plan/gen_plan_research_1
```

### [2] SYSTEM-USER prompt · 2026-06-26 00:17:10 UTC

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
title: LDPC-Inspired High-Girth Sparse Attention
hypothesis: >-
  Sparse attention masks for long-context transformers should be designed to maximize the girth (shortest cycle length) of
  the resulting query-key bipartite attention graph. We hypothesize that for an L-layer transformer, a sparse attention mask
  with bipartite girth g ≥ 2L prevents information from cycling redundantly back to the same tokens within a forward pass
  through all layers, ensuring each layer adds genuinely novel context. Algebraically constructed d-regular high-girth sparse
  attention masks (borrowed from LDPC code design) will outperform equal-density sparse attention masks with low girth (sliding
  window, random, top-k) on long-context tasks requiring multi-hop reasoning, because the absence of short cycles guarantees
  that T transformer layers can propagate information over a neighborhood of radius T without revisiting any token.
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
</hypothesis>

<artifact_direction>
Make this direction concrete and actionable. Keep the same type and respect dependencies.

id: research_iter1_dir1
type: research
objective: >-
  Survey LDPC code theory, sparse attention design methods, and benchmark evaluation protocols to establish theoretical foundation
  and identify implementation best practices.
approach: >-
  Synthesize peer-reviewed literature and technical references on: (1) LDPC code design (Gallager 1962, MacKay 1999, PEG algorithm
  details, projective plane constructions over GF(q), Tanner graph girth properties, belief propagation convergence with girth),
  (2) existing sparse attention mechanisms (BigBird: sliding window + random + global tokens; Exphormer: expander graphs for
  graph transformers; SBM-Transformer: stochastic block models; Routing Transformer: content-adaptive clustering; Sparse Transformers:
  strided patterns), (3) benchmark evaluation protocols (RULER: CWE/NIAH/VT subtask definitions and metrics; LongBench: MQA
  and single-document QA structure; HotpotQA: multi-document QA format; 2WikiMultiHopQA: natural multi-hop queries; Passkey:
  key-value extraction baseline). Extract girth definitions, algorithmic pseudocode for PEG, projective plane parameters,
  benchmark metrics, and reporting standards.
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

### [3] HUMAN-USER prompt · 2026-06-26 00:17:10 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```

### [4] ASSISTANT · 2026-06-26 00:17:26 UTC

```
I'll create a detailed research plan for surveying LDPC code theory, sparse attention mechanisms, and benchmark protocols. Let me first search for key papers and technical resources to make this plan concrete and actionable.
```

### [5] TOOL CALL — Skill · 2026-06-26 00:17:26 UTC

```
aii-web-tools
```

### [6] TOOL RESULT — Skill · 2026-06-26 00:17:26 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [7] TOOL CALL — Skill · 2026-06-26 00:17:26 UTC

```
aii-web-tools
```

### [8] TOOL RESULT — Skill · 2026-06-26 00:17:26 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [9] TOOL CALL — Skill · 2026-06-26 00:17:26 UTC

```
aii-web-tools
```

### [10] TOOL RESULT — Skill · 2026-06-26 00:17:26 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [11] TOOL CALL — Skill · 2026-06-26 00:17:26 UTC

```
aii-web-tools
```

### [12] TOOL RESULT — Skill · 2026-06-26 00:17:26 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [13] TOOL CALL — Skill · 2026-06-26 00:17:26 UTC

```
aii-web-tools
```

### [14] TOOL RESULT — Skill · 2026-06-26 00:17:26 UTC

```
{"success": true, "commandName": "aii-web-tools"}
```

### [15] ASSISTANT · 2026-06-26 00:17:28 UTC

```
I need to load the built-in web tools first. Let me fetch those schemas.
```

### [16] TOOL CALL — ToolSearch · 2026-06-26 00:17:28 UTC

```
{'query': 'select:WebSearch,WebFetch'}
```

### [17] TOOL RESULT — ToolSearch · 2026-06-26 00:17:28 UTC

```
{"matches": ["WebSearch", "WebFetch"], "query": "select:WebSearch,WebFetch", "total_deferred_tools": 21}
```

### [18] TOOL CALL — WebSearch · 2026-06-26 00:17:33 UTC

```
LDPC code Tanner graph girth belief propagation MacKay Gallager
```

### [19] TOOL CALL — WebSearch · 2026-06-26 00:17:33 UTC

```
PEG algorithm Progressive Edge Growth LDPC sparse codes
```

### [20] TOOL CALL — WebSearch · 2026-06-26 00:17:33 UTC

```
BigBird sparse attention sliding window random global tokens
```

### [21] TOOL CALL — WebSearch · 2026-06-26 00:17:33 UTC

```
RULER benchmark long context language models CWE NIAH
```

### [22] TOOL CALL — WebSearch · 2026-06-26 00:17:33 UTC

```
Exphormer expander graphs transformer attention
```

### [23] TOOL RESULT — WebSearch · 2026-06-26 00:17:39 UTC

```
{"query": "LDPC code Tanner graph girth belief propagation MacKay Gallager", "results": [{"tool_use_id": "srvtoolu_01V14hSAXMzJbpHLKaQUFazG", "content": [{"title": "Belief Propagation Decoder for LDPC Codes Based on ...", "url": "https://www.ijesi.org/papers/Vol(4)5/C045018021.pdf"}, {"title": "Factor Graph Optimization of Error-Correcting Codes for Belief Propagation Decoding", "url": "https://arxiv.org/html/2406.12900v1"}, {"title": "Review on Decoding Algorithms Useful in Modified Low ...", "url": "https://research.ijcaonline.org/ncipet2013/number6/ncipet1406.pdf"}, {"title": "Calculation of Girth of Tanner Graph in LDPC Codes", "url": "https://scialert.net/fulltext/?doi=tasr.2012.929.934"}, {"title": "On LDPC Codes and Their Construction", "url": "https://www.epstem.net/index.php/epstem/article/download/1212/1211/1391"}, {"title": "Decoding LDPC Codes with Belief Propagation | by Yair Mazal | Medium", "url": "https://yair-mz.medium.com/decoding-ldpc-codes-with-belief-propagation-43c859f4276d"}, {"title": "IEEE SIGNAL PROCESSING MAGAZINE 42 JANUARY 2004 1053-5888/04/$20.00©2004IEEE", "url": "https://users.ece.cmu.edu/~moura/papers/spm-jan04-moura-lu-zhang-ieeeexplore.pdf"}, {"title": "On the Energy Complexity of LDPC Decoder Circuits", "url": "https://arxiv.org/pdf/1502.07999"}]}, "I've found comprehensive information on your search query. Here's a summary of the key topics:\n\n## LDPC Codes and Their Representation\n\nLDPC codes were originally invented by R.G. Gallager in 1962 and were rediscovered by Mackay and Neal in 1996 with the development of the belief propagation algorithm.\n\n## Tanner Graph\n\nA bipartite graph called Tanner graph describes LDPC codes, and the girth of a Tanner graph is the length of the shortest cycle in the graph. The Tanner graph is composed of two sets of nodes—variable nodes and check nodes—where each variable node and check node correspond to the number of codeword symbols and parity symbols, respectively.\n\n## Girth and Belief Propagation\n\nTo prevent the sum-product algorithm from converging, girths in the Tanner graphs of LDPC codes are used. Larger girth improves the computational and bit error rate (BER) performance of these codes.\n\nThe iterative decoding process, based on the belief propagation algorithm, involves multiple stages where at each iteration, both the extrinsic and total information associated with each node must be computed.\n\n## Code Construction Methods\n\nGallager developed the first regular LDPC codes as concatenations of permuted sub-matrices, while MacKay demonstrated the ability of sparse codes to reach near-capacity limits via semi-randomly generated matrices. Progressive Edge Growth has been proposed to design large girth codes."], "durationSeconds": 7.443888424999997, "searchCount": 1}
```

### [24] TOOL RESULT — WebSearch · 2026-06-26 00:17:39 UTC

```
{"query": "BigBird sparse attention sliding window random global tokens", "results": [{"tool_use_id": "srvtoolu_01HAUMQcVBtq76S41ZvkJjiW", "content": [{"title": "BigBird: Sparse Attention with Random Connections for Long Documents - Interactive | Michael Brenndoerfer | Michael Brenndoerfer", "url": "https://mbrenndoerfer.com/writing/bigbird-sparse-attention-random-connections-long-documents"}, {"title": "Demystifying Sparse Attention: A Comprehensive Guide from Scratch | by VISHAL SINGH | Medium", "url": "https://medium.com/@vishal09vns/sparse-attention-dad17691478c"}, {"title": "[20.07] BigBird | DOCSAID", "url": "https://docsaid.org/en/papers/transformers/bigbird/"}, {"title": "Demystifying Sparse Attention: Longformer, BigBird, Reformer, and Linformer Explained | by Boopathi Raj | Medium", "url": "https://medium.com/@rajboopathiking/demystifying-sparse-attention-longformer-bigbird-reformer-and-linformer-explained-029b97588144"}, {"title": "Review — Big Bird: Transformers for Longer Sequences | by Sik-Ho Tsang | Medium", "url": "https://sh-tsang.medium.com/brief-review-big-bird-transformers-for-longer-sequences-12ccd3430e3b"}, {"title": "Interpretation of Intracardiac Electrograms Through Textual   Representations", "url": "https://arxiv.org/pdf/2402.01115"}, {"title": "LittleBird: Efficient Faster & Longer Transformer for Question Answering", "url": "https://arxiv.org/pdf/2210.11870"}, {"title": "Sparse Attention: Smart Architecture for Efficient Processing in Language Models", "url": "https://deepfa.ir/en/blog/sparse-attention-efficient-text-processing-language-models"}, {"title": "Understanding BigBird's Block Sparse Attention", "url": "https://huggingface.co/blog/big-bird"}, {"title": "Bringing order into the realm of Transformer-based language models for   artificial intelligence and law", "url": "https://arxiv.org/pdf/2308.05502"}]}, "Based on the search results, here's what I found about BigBird's sparse attention mechanism with sliding window, random, and global tokens:\n\n## Overview\n\nBigBird attention is a sparse attention mechanism that combines local sliding window attention, global tokens, and random attention connections.\n\n## Three Attention Components\n\nEach token attends to: (1) its nearby neighbors within a fixed window, (2) a small set of global tokens that see the entire sequence, and (3) a random subset of other tokens.\n\n### Sliding Window Attention\nIn the sliding window attention, each query focuses on a set of their right and left neighboring tokens selected by a sliding window.\n\n### Global Tokens\nIn the global attention, some tokens (from the text or special tokens like [CLS]) attend to the whole sequence.\n\n### Random Attention\nIn the random attention, each query focuses on a set of random keys.\n\n## Theoretical Significance\n\nThe authors proved that their sparse attention pattern can approximate any full attention function, and crucially, that the random attention component makes the pattern a universal approximator of sequence-to-sequence functions.\n\n## Computational Benefits\n\nThis hybrid approach reduces complexity from O(n²) to O(n) while preserving the model's ability to reason over entire documents. Additionally, by combining three types of attention (local, global, and random), managed to increase input sequence length from 512 tokens to 4,096 tokens - an 8x leap!"], "durationSeconds": 6.847965112000002, "searchCount": 1}
```

### [25] TOOL RESULT — WebSearch · 2026-06-26 00:17:39 UTC

```
{"query": "PEG algorithm Progressive Edge Growth LDPC sparse codes", "results": [{"tool_use_id": "srvtoolu_019JCJt82TcQ7bGCBT3SL4zz", "content": [{"title": "EP3264612A1 - Ldpc code construction using a modified progressive edge-growth (peg) algorithm - Google Patents", "url": "https://patents.google.com/patent/EP3264612A1/ja"}, {"title": "Generating LDPC Tanner Graphs using the Progressive Edge Growth (PEG) Algorithm · Issue #70 · quantumgizmos/ldpc", "url": "https://github.com/quantumgizmos/ldpc/issues/70"}, {"title": "Improved progressive edge-growth algorithm for fast encodable LDPC codes | Journal on Wireless Communications and Networking | Springer Nature Link", "url": "https://link.springer.com/article/10.1186/1687-1499-2012-178"}, {"title": "(PDF) Improved progressive edge-growth algorithm for fast encodable LDPC codes", "url": "https://www.researchgate.net/publication/257877786_Improved_progressive_edge-growth_algorithm_for_fast_encodable_LDPC_codes"}, {"title": "GitHub - Lcrypto/classic-PEG-: Progressive edge growth PEG for LDPC code and QC-LDPC construction C++, Python, Matlab PEG with ACE and Avoiding Generating Small Cycles · GitHub", "url": "https://github.com/Lcrypto/classic-PEG-"}, {"title": "Scheduled-PEG construction of LDPC codes for Upper-Layer FEC", "url": "https://arxiv.org/pdf/1103.2690"}, {"title": "(PDF) PEG-like algorithm for LDPC codes", "url": "https://www.researchgate.net/publication/260675832_PEG-like_algorithm_for_LDPC_codes"}, {"title": "Constructing LDPC Codes with Any Desired Girth", "url": "https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8000767/"}, {"title": "GitHub - uzum/ldpc-peg: Implementation of Progressive Edge Growth algorithm in Tanner Graphs for short cycle free LDPC code construction · GitHub", "url": "https://github.com/uzum/ldpc-peg"}]}, "Based on the search results, here's comprehensive information about the PEG algorithm and its application to LDPC sparse codes:\n\n## Overview\n\nThe progressive edge-growth (PEG) algorithm is known to construct low-density parity-check (LDPC) codes at finite code lengths with large girths by establishing edges between symbol and check nodes in an edge-by-edge manner.\n\n## How It Works\n\nThe PEG method builds the Tanner graph one edge at a time, in a way that maximises the girth locally (i.e. avoids creating small loops early on). More specifically, it progressively connects bit nodes to check nodes by choosing check nodes that are furthest (in graph distance) from the variable node being connected.\n\n## Key Benefits\n\nThe main goal is to avoid short cycles in the graph, which improves performance under iterative algorithms such as BP. In PEG-based algorithms, edges are greedily added into the LDPC code to maximize the length of the current shortest cycle such that the algorithms manage to make the girth larger.\n\n## Variants and Improvements\n\nThe linear-encoding PEG (LPEG) algorithm, a simple variation of the PEG algorithm, can be applied to generate linear time encodable LDPC codes whose m parity bits are computed recursively in m steps. Additionally, the Scheduled Progressive Edge Growth (SPEG) algorithm aims to improve the average inefficiency of irregular LDPC codes.\n\n## Applications\n\nThey are flexible and convenient to generate regular and irregular LDPC codes with short or medium code length."], "durationSeconds": 7.207760819999996, "searchCount": 1}
```

### [26] TOOL RESULT — WebSearch · 2026-06-26 00:17:41 UTC

```
{"query": "Exphormer expander graphs transformer attention", "results": [{"tool_use_id": "srvtoolu_01C6NXJNQFU2116CMoaveAAH", "content": [{"title": "Exphormer: Scaling Graph Transformers with Expander Graphs | OpenReview", "url": "https://openreview.net/forum?id=8Tr3v4ueNd7"}, {"title": "[2303.06147] Exphormer: Sparse Transformers for Graphs", "url": "https://arxiv.org/abs/2303.06147"}, {"title": "Even Sparser Graph Transformers", "url": "https://arxiv.org/pdf/2411.16278"}, {"title": "An end-to-end attention-based approach for learning on graphs | Nature Communications", "url": "https://www.nature.com/articles/s41467-025-60252-z"}, {"title": "Exphormer: Sparse Transformers for Graphs", "url": "https://arxiv.org/pdf/2303.06147"}, {"title": "Exphormer: Sparse Transformers for Graphs | alphaXiv", "url": "https://www.alphaxiv.org/overview/2303.06147v2"}, {"title": "EXPHORMER: sparse transformers for graphs", "url": "https://dl.acm.org/doi/10.5555/3618408.3619718"}, {"title": "Exphormer: Scaling Transformers for Graph-Structured Data - ExecuteAI Software", "url": "https://www.executeai.software/exphormer-scaling-transformers-for-graph-structured-data-2/"}, {"title": "EXPHORMER: Sparse Transformers for Graphs", "url": "https://openreview.net/pdf?id=3Ge74dgjjU"}, {"title": "Exphormer: Scaling transformers for graph-structured data", "url": "https://research.google/blog/exphormer-scaling-transformers-for-graph-structured-data/"}]}, "Based on the search results, here's what I found about Exphormer:\n\n## Overview\n\nExphormer is a framework for building powerful and scalable graph transformers that consists of a sparse attention mechanism based on two mechanisms: virtual global nodes and expander graphs, whose mathematical characteristics yield graph transformers with complexity only linear in the size of the graph.\n\n## The Problem It Solves\n\nGraph transformers face challenges in scaling to large graphs while maintaining accuracy competitive with message-passing networks. Standard transformer approaches use fully connected attention graphs, which have quadratic computational complexity.\n\n## How It Works\n\nExphormer constructs its interaction graph by combining edges from the input graph (local attention), edges from a constant-degree expander graph (expander attention), and edges from every node to a small set of virtual nodes (global attention).\n\n## Key Properties of Expander Graphs\n\nExpander graphs have several useful theoretical properties related to spectral approximation and random walk mixing, which allow the propagation of information between pairs of nodes that are distant in the input graph without explicitly connecting all pairs of nodes. The spectral approximation and mixing properties of an expander graph allow distant nodes to communicate with each other after one stacks multiple attention layers in a graph transformer architecture, even though the nodes may not attend to each other directly.\n\n## Theoretical Properties\n\nExphormer is as expressive as the dense transformer and obeys universal approximation properties—when the sparse attention graph is augmented with self loops, it can universally approximate continuous functions."], "durationSeconds": 6.629865661000004, "searchCount": 1}
```

### [27] TOOL RESULT — WebSearch · 2026-06-26 00:17:41 UTC

```
{"query": "RULER benchmark long context language models CWE NIAH", "results": [{"tool_use_id": "srvtoolu_015hgUTVVKzDLCjwqXSmX73u", "content": [{"title": "[2404.06654] RULER: What's the Real Context Size of Your Long-Context Language Models?", "url": "https://arxiv.org/abs/2404.06654"}, {"title": "One ruler to measure them all: Benchmarking multilingual long-context language models", "url": "https://arxiv.org/pdf/2503.01996"}, {"title": "[2503.01996] One ruler to measure them all: Benchmarking multilingual long-context language models", "url": "https://ar5iv.labs.arxiv.org/html/2503.01996"}, {"title": "RULER: What’s the Real Context Size of Your Long-Context Language Models? | OpenReview", "url": "https://openreview.net/forum?id=kIoBbc76Sy"}, {"title": "Predicting Future Utility: Global Combinatorial Optimization for Task-Agnostic KV Cache Eviction", "url": "https://arxiv.org/pdf/2602.08585"}, {"title": "One ruler to measure them all: Benchmarking multilingual long-context language models", "url": "https://arxiv.org/html/2503.01996v2"}, {"title": "Paper page - RULER: What's the Real Context Size of Your Long-Context Language Models?", "url": "https://huggingface.co/papers/2404.06654"}, {"title": "RULER: Benchmark to evaluate long-context modeling capabilities of language models | by SACHIN KUMAR | Medium", "url": "https://medium.com/@techsachin/ruler-benchmark-to-evaluate-long-context-modeling-capabilities-of-language-models-7eb13a269e36"}, {"title": "[Literature Review] One ruler to measure them all: Benchmarking multilingual long-context language models", "url": "https://www.themoonlight.io/en/review/one-ruler-to-measure-them-all-benchmarking-multilingual-long-context-language-models"}, {"title": "LycheeDecode: Accelerating Long-Context LLM Inference via Hybrid-Head Sparse Decoding", "url": "https://arxiv.org/pdf/2602.04541"}]}, "Based on the search results, here's what I found about the RULER benchmark and its relationship to long-context language models, NIAH, and CWE:\n\n## RULER Benchmark Overview\n\nRULER is a synthetic benchmark created to provide more comprehensive evaluation of long-context language models with flexible configurations for customized sequence length and task complexity.\n\n## Relationship to NIAH\n\nThe needle-in-a-haystack (NIAH) test examines the ability to retrieve a piece of information (the \"needle\") from long distractor texts (the \"haystack\"), and has been widely adopted to evaluate long-context language models. However, RULER expands upon the vanilla NIAH test to encompass variations with diverse types and quantities of needles.\n\n## Task Categories\n\nRULER introduces new task categories multi-hop tracing and aggregation to test behaviors beyond searching from context. One of these aggregation tasks is the Common Word Extraction (CWE) task.\n\n## CWE Task\n\nThe CWE aggregation tasks require finding words repeated frequently in a long list of words, with two different distractor word frequencies. The CWE task has proven particularly challenging—compared to the NIAH tasks on which all models consistently achieve above 80% average accuracy on high-resource languages, the CWE task presents a substantially greater challenge.\n\n## Key Findings\n\nDespite achieving nearly perfect accuracy in the vanilla NIAH test, almost all models exhibit large performance drops as context length increases, and while these models all claim context sizes of 32K tokens or greater, only half of them can maintain satisfactory performance at the length of 32K."], "durationSeconds": 8.525578086999998, "searchCount": 1}
```

### [28] ASSISTANT · 2026-06-26 00:17:47 UTC

```
Now let me search for more specific details on other sparse attention mechanisms, benchmark protocols, and projective plane constructions:
```

### [29] TOOL CALL — WebSearch · 2026-06-26 00:17:47 UTC

```
LongBench multi-document QA benchmark evaluation metrics
```

### [30] TOOL CALL — WebSearch · 2026-06-26 00:17:47 UTC

```
SBM-Transformer stochastic block model sparse attention
```

### [31] TOOL CALL — WebSearch · 2026-06-26 00:17:47 UTC

```
Routing Transformer content-adaptive attention clustering
```

### [32] TOOL CALL — WebSearch · 2026-06-26 00:17:47 UTC

```
projective plane finite field GF(q) LDPC Tanner graph construction
```

### [33] TOOL CALL — WebSearch · 2026-06-26 00:17:47 UTC

```
2WikiMultiHopQA multi-hop reasoning benchmark dataset
```

### [34] TOOL RESULT — WebSearch · 2026-06-26 00:17:51 UTC

```
{"query": "SBM-Transformer stochastic block model sparse attention", "results": [{"tool_use_id": "srvtoolu_014vmXep52EB9YTRBoTqNtgM", "content": [{"title": "Transformers meet Stochastic Block Models: Attention with Data-Adaptive Sparsity and Cost | DeepAI", "url": "https://deepai.org/publication/transformers-meet-stochastic-block-models-attention-with-data-adaptive-sparsity-and-cost"}, {"title": "DCMM-Transformer: Degree-Corrected Mixed-Membership Attention for Medical Imaging", "url": "https://arxiv.org/html/2511.12047"}, {"title": "Transformers meet Stochastic Block Models: Attention with Data-Adaptive Sparsity and Cost | OpenReview", "url": "https://openreview.net/forum?id=w_jvWzNXd6n"}, {"title": "[2210.15541] Transformers meet Stochastic Block Models: Attention with Data-Adaptive Sparsity and Cost", "url": "https://arxiv.org/abs/2210.15541"}, {"title": "Transformers meet Stochastic Block Models: Attention with ...", "url": "https://proceedings.neurips.cc/paper_files/paper/2022/file/9c93b3cd3bc60c0fe7b0c2d74a2da966-Paper-Conference.pdf"}, {"title": "DCMM-Transformer: Degree-Corrected Mixed-Membership Attention for", "url": "https://arxiv.org/pdf/2511.12047"}, {"title": "CSA-Trans: Code Structure Aware Transformer for AST", "url": "https://arxiv.org/pdf/2404.05767"}, {"title": "Transformers meet Stochastic Block Models: Attention with Data-Adaptive Sparsity and Cost", "url": "https://proceedings.neurips.cc/paper_files/paper/2022/hash/9c93b3cd3bc60c0fe7b0c2d74a2da966-Abstract-Conference.html"}, {"title": "TGSBM: Transformer-Guided Stochastic Block Model for Link Prediction", "url": "https://arxiv.org/html/2601.20646"}, {"title": "Transformers meet Stochastic Block Models: Attention with Data-Adaptive   Sparsity and Cost", "url": "https://arxiv.org/pdf/2210.15541"}]}, "Based on the search results, here's what I found about SBM-Transformer:\n\n## Overview\n\nSBM-Transformer is a model that resolves both adaptability and computational cost problems by endowing each attention head with a mixed-membership Stochastic Block Model (SBM).\n\n## Key Technical Components\n\nEach attention head data-adaptively samples a bipartite graph, the adjacency of which is used as an attention mask for each input. During backpropagation, a straight-through estimator is used to flow gradients beyond the discrete sampling step and adjust the probabilities of sampled edges based on the predictive loss.\n\nThe SBM-Transformer employs binary attention masks that randomly sample token connections based on probabilities learned from the SBM. Only token pairs selected by these masks can attend to each other, resulting in sparse attention.\n\n## Computational Benefits\n\nThe forward and backward cost are thus linear to the number of edges, which each attention head can also choose flexibly based on the input.\n\n## Theoretical and Empirical Results\n\nBy assessing the distribution of graphs, SBM-Transformer is theoretically shown to be a universal approximator for arbitrary sequence-to-sequence functions in expectation. Empirical evaluations under the LRA and GLUE benchmarks demonstrate that the model outperforms previous efficient variants as well as the original Transformer with full attention.\n\nThe research was published in 2022, and the implementation is available on GitHub."], "durationSeconds": 5.538417798000002, "searchCount": 1}
```

### [35] TOOL RESULT — WebSearch · 2026-06-26 00:17:53 UTC

```
{"query": "projective plane finite field GF(q) LDPC Tanner graph construction", "results": [{"tool_use_id": "srvtoolu_01GcLqhbtvWKt38388PJoxed", "content": [{"title": "Tanner graph of an LDPC code defined over a finite group G(q). | Download Scientific Diagram", "url": "https://www.researchgate.net/figure/Tanner-graph-of-an-LDPC-code-defined-over-a-finite-group-Gq_fig1_224504972"}, {"title": "Channel Coding Toward 6G: Technical Overview and Outlook", "url": "https://arxiv.org/pdf/2405.07547"}, {"title": "Error detecting and correcting memories", "url": "https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4547882"}, {"title": "Tree-Based Construction of LDPC Codes Having Good Pseudocodeword Weights", "url": "https://arxiv.org/pdf/cs/0510009"}, {"title": "Pseudo-Codeword Analysis of Tanner Graphs from Projective and Euclidean   Planes", "url": "https://arxiv.org/pdf/cs/0602089"}, {"title": "Efficient construction of LDPC (Low Density Parity Check) codes with corresponding parity check matrix having CSI (Cyclic Shifted Identity) sub-matrices", "url": "https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7617442"}, {"title": "Quantum LDPC Codes Constructed from Point-Line Subsets of the Finite   Projective Plane", "url": "https://arxiv.org/pdf/1207.0732"}, {"title": "Efficient construction of LDPC (Low Density Parity Check) codes with corresponding parity check matrix having CSI (Cyclic Shifted Identity) sub-matrices", "url": "https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7617441"}, {"title": "On Minimal Pseudo-Codewords of Tanner Graphs from Projective Planes", "url": "https://arxiv.org/pdf/cs/0510043"}]}, "I found relevant information about LDPC code construction using projective planes over finite fields. Here are the key findings:\n\n## Projective Plane LDPC Construction\n\nThe geometric approach to constructing LDPC codes is based on lines and points of finite geometry, with well-known finite geometries being Euclidean and projective geometry over finite fields.\n\nFinite geometry LDPC codes have relatively good minimum distances and their Tanner graphs do not contain cycles of length 4.\n\n## Tanner Graph Construction from Projective Planes\n\nFor a projective plane PG(2, q) where q = 2^s, the plane has q² + q + 1 points and q² + q + 1 lines, with each point lying on q + 1 lines and each line containing q + 1 points.\n\nA standard way of associating a parity-check matrix H of a binary linear code to a finite geometry is to let the set of points correspond to the columns of H, to let the set of lines correspond to the rows of H, and finally to define the entries of H according to the incidence structure of the finite geometry.\n\nThe resulting Tanner graph consists of n = q² + q + 1 variable nodes of degree w_col = q + 1 and of n = q² + q + 1 check nodes of degree w_row = q + 1.\n\n## Code Parameters\n\nThe code constructed from projective plane PG(2,q) has block length n = q² + q + 1, dimension n - 3^s - 1, and minimum Hamming distance q+2."], "durationSeconds": 6.17054292, "searchCount": 1}
```

### [36] TOOL RESULT — WebSearch · 2026-06-26 00:17:53 UTC

```
{"query": "Routing Transformer content-adaptive attention clustering", "results": [{"tool_use_id": "srvtoolu_01BQM2LLyHkvh59gmbt6iV1R", "content": [{"title": "Efficient Sparse Attention with Routing Transformers", "url": "https://www.emergentmind.com/papers/2003.05997"}, {"title": "Efficient Transformers: A Survey", "url": "https://arxiv.org/pdf/2009.06732"}, {"title": "Content-Aware Mamba for Learned Image Compression", "url": "https://arxiv.org/pdf/2508.02192"}, {"title": "Efficient Content-Based Sparse Attention with Routing Transformers Aurko Roy", "url": "https://aclanthology.org/2021.tacl-1.4.pdf"}, {"title": "Efficient Content-Based Sparse Attention with Routing Transformers | Transactions of the Association for Computational Linguistics | MIT Press", "url": "https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00353/97776/Efficient-Content-Based-Sparse-Attention-with"}, {"title": "Efficient Content-Based Sparse Attention with Routing Transformers | Request PDF", "url": "https://www.researchgate.net/publication/339946026_Efficient_Content-Based_Sparse_Attention_with_Routing_Transformers"}, {"title": "Eﬃcient Content-Based Sparse Attention with Routing Transformers", "url": "https://arxiv.org/pdf/2003.05997"}, {"title": "Why Attend to Everything? Focus is the Key", "url": "https://arxiv.org/pdf/2604.03260"}, {"title": "Eﬃcient Content-Based Sparse Attention with Routing Transformers", "url": "https://david.grangier.info/papers/2020/aurkoroy-routing-transformer-2020.pdf"}, {"title": "Attention Mechanisms Through the Lens of Numerical Methods: Approximation Methods and Alternative Formulations", "url": "https://arxiv.org/pdf/2604.01757"}]}, "Based on the search results, here's what I found about Routing Transformers and their content-adaptive attention clustering:\n\n## Overview\n\nThe Routing Transformer is a content-based sparse attention mechanism that leverages online k-means clustering for sparse, content-based attention to reduce computational complexity and boost performance on language and image tasks.\n\n## Core Mechanism\n\nThe Routing Transformer combines efficient clustering-based sparse attention with classical local attention. The approach works through these steps:\n\n1. **Routing Matrix Creation**: The queries (Q) and keys (K) are projected into a routing matrix R of dimensions n × d using an orthonormal projection matrix W_R.\n\n2. **K-means Clustering**: The R matrix undergoes k-means clustering with parameterized cluster centroids, and the k-means is trained in an online fashion.\n\n3. **Cluster Assignment**: Queries are routed to keys belonging to the same cluster.\n\n## Key Benefits\n\nThe model learns dynamic sparse attention patterns that avoid allocating computation and memory to attend to content unrelated to the query of interest. The Routing Transformer reduces the overall complexity of attention to O(n^1.5d) from O(n^2d) for sequence length n and hidden dimension d."], "durationSeconds": 6.813121642999999, "searchCount": 1}
```

### [37] TOOL RESULT — WebSearch · 2026-06-26 00:17:53 UTC

```
{"query": "2WikiMultiHopQA multi-hop reasoning benchmark dataset", "results": [{"tool_use_id": "srvtoolu_019ro42RFTWLxKzjirxVEyVc", "content": [{"title": "Agentic Reinforced Policy Optimization", "url": "https://arxiv.org/pdf/2507.19849"}, {"title": "ParallelSearch: Train your LLMs to Decompose Query and Search Sub-queries in Parallel with Reinforcement Learning", "url": "https://arxiv.org/pdf/2508.09303"}, {"title": "Grokking in the Wild: Data Augmentation for Real-World Multi-Hop   Reasoning with Transformers", "url": "https://arxiv.org/pdf/2504.20752"}, {"title": "Decomposing Complex Questions Makes Multi-Hop QA Easier and More   Interpretable", "url": "https://arxiv.org/pdf/2110.13472"}, {"title": "2wikimultihopqa", "url": "https://www.catalyzex.com/s/2wikimultihopqa"}, {"title": "AgentRouter: A Knowledge-Graph-Guided LLM Router for Collaborative Multi-Agent Question Answering", "url": "https://arxiv.org/pdf/2510.05445"}, {"title": "LinearRAG: Linear Graph Retrieval Augmented Generation on Large-scale Corpora", "url": "https://arxiv.org/pdf/2510.10114"}, {"title": "Locate Then Ask: Interpretable Stepwise Reasoning for Multi-hop Question   Answering", "url": "https://arxiv.org/pdf/2208.10297"}, {"title": "Resource-Friendly Dynamic Enhancement Chain for Multi-Hop Question Answering", "url": "https://arxiv.org/pdf/2506.17692"}, {"title": "Learning from Synthetic Data Improves Multi-hop Reasoning", "url": "https://arxiv.org/pdf/2603.02091"}]}, "Based on the search results, here's what I found about the 2WikiMultiHopQA dataset:\n\n## Overview\n\n2WikiMultiHopQA is a multi-hop question answering dataset comprising 192,606 examples that addresses critical limitations in existing multi-hop QA benchmarks by guaranteeing genuine multi-hop reasoning requirements.\n\n## Dataset Composition and Construction\n\nThe dataset contains a total of 192,606 questions jointly constructed through the Wikipedia document set and the Wikidata knowledge base, and is split into a training set (167,454 questions), a development set (12,576 questions) and a test set (12,576 questions).\n\nThe dataset uniquely combines structured data from Wikidata and unstructured text from Wikipedia summaries, leveraging logical rules and carefully designed templates to generate four distinct question types: comparison, inference, compositional, and bridge comparison.\n\n## Key Features\n\nA distinguishing feature of 2WikiMultiHopQA is the inclusion of evidence information, which provides complete reasoning paths from question to answer, serving the dual purposes of enabling comprehensive explanations for model predictions and facilitating rigorous evaluation of reasoning capabilities.\n\n2WikiMultihopQA extends the idea of multi-hop reasoning by constructing questions that require reasoning across pairs of Wikipedia articles, and compared to HotpotQA, it provides more challenging scenarios where supporting evidence is deliberately spread across two distinct documents."], "durationSeconds": 6.821914896000002, "searchCount": 1}
```

### [38] TOOL RESULT — WebSearch · 2026-06-26 00:17:59 UTC

```
{"query": "LongBench multi-document QA benchmark evaluation metrics", "results": [{"tool_use_id": "srvtoolu_01L4mD7PgsCcigWwZEQKoU8H", "content": [{"title": "LongBench Pro: A More Realistic and Comprehensive Bilingual Long-Context Evaluation Benchmark", "url": "https://arxiv.org/html/2601.02872v1"}, {"title": "Long-Document QA with Chain-of-Structured-Thought and Fine-Tuned SLMs", "url": "https://arxiv.org/pdf/2603.29232"}, {"title": "LongBench v2 Benchmark Leaderboard", "url": "https://llm-stats.com/benchmarks/longbench-v2"}, {"title": "Gated Differentiable Working Memory for Long-Context Language Modeling", "url": "https://arxiv.org/pdf/2601.12906"}, {"title": "PyramidKV: Dynamic KV Cache Compression based on Pyramidal Information Funneling", "url": "https://arxiv.org/pdf/2406.02069"}, {"title": "SPD-RAG: Sub-Agent Per Document Retrieval-Augmented Generation", "url": "https://arxiv.org/pdf/2603.08329"}, {"title": "AttentionPredictor: Temporal Patterns Matter for KV Cache Compression", "url": "https://arxiv.org/pdf/2502.04077"}, {"title": "LongBench: A Bilingual, Multitask Benchmark for Long Context Understanding", "url": "https://openreview.net/pdf/ebe534ef4d252a94afd8be66951c1e312cad2fd7.pdf"}, {"title": "KV Cache Compression, But What Must We Give in Return? A Comprehensive   Benchmark of Long Context Capable Approaches", "url": "https://arxiv.org/pdf/2407.01527"}, {"title": "Predicting Future Utility: Global Combinatorial Optimization for Task-Agnostic KV Cache Eviction", "url": "https://arxiv.org/pdf/2602.08585"}]}, "Based on the search results, here's what I found about LongBench multi-document QA benchmark evaluation metrics:\n\n## Multi-Document QA Tasks\n\nMulti-Document QA in LongBench involves complex reasoning across multiple documents, utilizing HotpotQA, 2WikiMultihopQA, and MuSiQue.\n\n## Evaluation Metrics\n\nThe long context benchmarking tasks are categorized into several types including Multi-document QA, and each task has specific metrics for evaluation, such as the F1 score, ROUGE-L, and Accuracy. Specifically for multi-document QA, datasets like HotpotQA, 2WikiMultihopQA, and MuSiQue use F1 as their evaluation metric.\n\n## LongBench v2 Evaluation Approach\n\nLongBench v2 emphasizes reliability by using accuracy-based scoring (rather than free-form generation metrics). It consists of 503 challenging multiple-choice questions with contexts ranging from 8k to 2M words across six major task categories including multi-document QA."], "durationSeconds": 11.171897774000005, "searchCount": 1}
```

### [39] ASSISTANT · 2026-06-26 00:18:06 UTC

```
Now let me fetch a few key papers to extract specific methodological details:
```

### [40] TOOL CALL — WebFetch · 2026-06-26 00:18:06 UTC

```
URL: https://arxiv.org/abs/2404.06654
Prompt: Extract RULER benchmark task definitions, metrics, and evaluation protocol for CWE, NIAH, and VT tasks
```

### [41] TOOL CALL — WebFetch · 2026-06-26 00:18:06 UTC

```
URL: https://arxiv.org/abs/2210.15541
Prompt: Extract SBM-Transformer methodology, mathematical formulation, and experimental setup
```

### [42] TOOL CALL — WebFetch · 2026-06-26 00:18:06 UTC

```
URL: https://arxiv.org/pdf/2303.06147
Prompt: Extract Exphormer expander graph properties, spectral gap, and why expanders solve information propagation
```

### [43] TOOL RESULT — WebFetch · 2026-06-26 00:18:06 UTC

```
{"bytes": 47707, "code": 200, "codeText": "OK", "result": "# RULER Benchmark Task Analysis\n\nBased on the provided arXiv abstract, I can offer limited details about the RULER benchmark, as the full paper content wasn't included:\n\n## Available Information\n\n**Benchmark Overview:**\nThe abstract describes RULER as \"a new synthetic benchmark with flexible configurations for customized sequence length and task complexity\" that expands upon the needle-in-a-haystack test.\n\n**Task Categories Mentioned:**\nThe benchmark encompasses three primary evaluation approaches:\n1. **Vanilla NIAH variations** - \"diverse types and quantities of needles\"\n2. **Multi-hop tracing** - testing behaviors beyond simple context searching\n3. **Aggregation tasks** - additional complexity beyond retrieval\n\n## Limitations\n\nThe webpage excerpt does not contain detailed specifications regarding:\n- Specific metrics used for CWE (Commonsense, if applicable)\n- Precise NIAH evaluation protocol parameters\n- VT (Viability Testing, if applicable) task definitions\n- Quantitative performance thresholds\n\n**For comprehensive task definitions and evaluation metrics**, you would need to access the full paper via the PDF link provided on the arXiv page or review the open-source code repository mentioned in the comments section.", "durationMs": 4739, "url": "https://arxiv.org/abs/2404.06654"}
```

### [44] TOOL RESULT — WebFetch · 2026-06-26 00:18:06 UTC

```
{"bytes": 481301, "code": 200, "codeText": "OK", "result": "# Exphormer Expander Graph Properties\n\nI cannot extract the requested information from the provided content. The document appears to be a PDF file rendered as binary/compressed data streams, making it impossible to read the actual text about Exphormer, expander graphs, spectral gaps, or information propagation.\n\nTo help you effectively, I would need:\n\n1. **Plain text or readable format** of the source material\n2. **A direct link** to the academic paper or documentation\n3. **Specific file content** that isn't encoded in PDF streams\n\nIf you can provide the document in a readable format, I'd be happy to extract:\n- Expander graph mathematical properties\n- Spectral gap definitions and significance\n- How expanders address information propagation challenges\n- Exphormer's specific architectural contributions\n\nWould you like to share the content in a different format?\n\n[Binary content (application/pdf, 470KB) also saved to /root/.claude/projects/-ai-inventor-aii-data-runs-run-Yetsvn0grQOu-3-invention-loop-iter-1-gen-plan-gen-plan-research-1/b02a82ce-a955-4422-bea9-34561a0b7c64/tool-results/webfetch-1782433080330-53of5g.pdf]", "durationMs": 4566, "url": "https://arxiv.org/pdf/2303.06147"}
```

### [45] TOOL RESULT — WebFetch · 2026-06-26 00:18:06 UTC

```
{"bytes": 48126, "code": 200, "codeText": "OK", "result": "# SBM-Transformer: Methodology, Formulation, and Experiments\n\n## Core Methodology\n\nThe SBM-Transformer addresses the quadratic cost problem in self-attention by equipping each attention head with a \"mixed-membership Stochastic Block Model (SBM).\" Rather than using fixed patterns or computationally expensive sparse softmax variants, each head \"data-adaptively samples a bipartite graph\" where the resulting adjacency matrix serves as an attention mask.\n\n## Mathematical Formulation\n\nThe approach employs several key techniques:\n\n**Sampling and Masking**: Each attention head independently samples edges from its SBM distribution, creating a sparse adjacency matrix that masks attention computations.\n\n**Gradient Flow**: During backpropagation, the model uses \"a straight-through estimator...to flow gradients beyond the discrete sampling step and adjust the probabilities of sampled edges based on the predictive loss.\"\n\n**Flexibility**: Importantly, \"each attention head can also choose flexibly based on the input\" how many edges to sample, enabling adaptive computational costs.\n\n**Theoretical Guarantees**: The authors prove that \"SBM-Transformer is a universal approximator for arbitrary sequence-to-sequence functions in expectation\" by assessing the distribution of sampled graphs.\n\n## Experimental Setup\n\nEvaluation occurred on two major benchmarks:\n\n- **LRA** (Long Range Arena)\n- **GLUE** (General Language Understanding Evaluation)\n\nResults demonstrated that the model \"outperforms previous efficient variants as well as the original Transformer with full attention,\" achieving both computational efficiency and strong performance metrics.", "durationMs": 5444, "url": "https://arxiv.org/abs/2210.15541"}
```

### [46] ASSISTANT · 2026-06-26 00:18:12 UTC

```
Let me search for more specific resources on girth measurement algorithms and Moore bounds:
```

### [47] TOOL CALL — WebSearch · 2026-06-26 00:18:12 UTC

```
Moore bound girth d-regular bipartite graph maximum vertices
```

### [48] TOOL CALL — WebSearch · 2026-06-26 00:18:12 UTC

```
girth measurement algorithm BFS shortest cycle bipartite
```

### [49] TOOL CALL — WebSearch · 2026-06-26 00:18:12 UTC

```
HotpotQA dataset multi-document reasoning evaluation metrics
```

### [50] TOOL CALL — WebSearch · 2026-06-26 00:18:12 UTC

```
Passkey retrieval benchmark long context extraction task
```

### [51] TOOL RESULT — WebSearch · 2026-06-26 00:18:18 UTC

```
{"query": "Passkey retrieval benchmark long context extraction task", "results": [{"tool_use_id": "srvtoolu_01RFkMKvrt9FnjdnF6WidkTV", "content": [{"title": "LongEmbed: Extending Embedding Models for Long Context Retrieval", "url": "https://arxiv.org/html/2404.12096v1"}, {"title": "The Breeze 2 Herd of Models: Traditional Chinese LLMs Based on Llama   with Vision-Aware and Function-Calling Capabilities", "url": "https://arxiv.org/pdf/2501.13921"}, {"title": "LONGEMBED : Benchmarking Extension of Embedding Models for Long-Context Retrieval | by SACHIN KUMAR | Medium", "url": "https://medium.com/@techsachin/longembed-benchmarking-extension-of-embedding-models-for-long-context-retrieval-da465fd93351"}, {"title": "FIER: Fine-Grained and Efficient KV Cache Retrieval for Long-context LLM Inference", "url": "https://arxiv.org/pdf/2508.08256"}, {"title": "TransformerFAM: Feedback attention is working memory", "url": "https://arxiv.org/pdf/2404.09173"}, {"title": "LLM Maybe LongLM: Self-Extend LLM Context Window Without Tuning", "url": "https://arxiv.org/pdf/2401.01325"}, {"title": "Folded Context Condensation in Path Integral Formalism for Infinite   Context Transformers", "url": "https://arxiv.org/pdf/2405.04620"}, {"title": "LongEmbed: Extending Embedding Models for Long Context Retrieval", "url": "https://arxiv.org/pdf/2404.12096"}, {"title": "Softplus Attention with Re-weighting Boosts Length Extrapolation in Large Language Models", "url": "https://arxiv.org/pdf/2501.13428"}, {"title": "Massive Values in Self-Attention Modules are the Key to Contextual Knowledge Understanding", "url": "https://arxiv.org/pdf/2502.01563"}]}, "Based on the search results, here's information about the passkey retrieval benchmark for long context extraction:\n\n## Overview\n\nThe passkey retrieval task is designed to assess the model's ability to accurately retrieve and utilize a passkey or specific information embedded within lengthy irrelevant text.\n\n## Task Description\n\nThe passkey retrieval task is a synthetic long context task that requires a language model to retrieve a simple passkey (i.e., a 5-digit random number) in a long meaningless text sequence. A passkey is presented at the beginning, followed by a very long filler context, and finally a question about the passkey is asked.\n\n## Evaluation Parameters\n\nThe passkey is placed with various document depths (where the passkey is placed in the input texts) and context lengths (ranging from 4k to 24k). To thoroughly evaluate model performance across different parts of a long context, the context can be divided into bins, each covering a range of tokens, with the passkey placed at different positions within these bins to test retrieval capability throughout the entire context length.\n\n## Purpose\n\nThis task is a good smoke test to quickly check if information is transmitted in a long context. Additionally, this needle-in-a-haystack test is specifically designed to assess a model's ability to identify a single, crucial, piece of information within a long and distracting context."], "durationSeconds": 6.091191548000003, "searchCount": 1}
```

### [52] TOOL RESULT — WebSearch · 2026-06-26 00:18:18 UTC

```
{"query": "Moore bound girth d-regular bipartite graph maximum vertices", "results": [{"tool_use_id": "srvtoolu_01BNq6QRHEMCZXnNR6zYCv8p", "content": [{"title": "Moore graphs and beyond: A survey of the degree/diameter problem Mirka Miller", "url": "https://www.combinatorics.org/files/Surveys/ds14/ds14v1-2005.pdf"}, {"title": "Variations and Generalizations of Moore Graphs. Iwont 2012, Bandung", "url": "https://people.math.aau.dk/~leif/foredrag/Bandung-MooreGraphs.pdf"}, {"title": "A spectral version of the Moore problem for bipartite regular graphs", "url": "https://alco.centre-mersenne.org/articles/10.5802/alco.71/"}, {"title": "Regular Bipartite Graphs And Their Properties", "url": "https://arxiv.org/pdf/1212.6882"}, {"title": "On new record graphs close to bipartite Moore graphs", "url": "https://arxiv.org/pdf/2005.02427"}, {"title": "On bipartite mixed graphs", "url": "https://arxiv.org/pdf/1611.01618"}, {"title": "Bipartite biregular Moore graphs∗", "url": "https://arxiv.org/pdf/2103.11443"}, {"title": "Moore graph - Wikipedia", "url": "https://en.wikipedia.org/wiki/Moore_graph"}, {"title": "A Spectral Moore Bound for Bipartite Semiregular Graphs", "url": "https://arxiv.org/pdf/2106.10367"}, {"title": "On large bipartite graphs of diameter 3", "url": "https://arxiv.org/pdf/1203.3588"}]}, "Here are the search results for the Moore bound related to d-regular bipartite graphs with specified girth:\n\n## Key Findings\n\n**Moore Bound Formula for Bipartite Graphs:**\n\nThe bipartite Moore bound M^b(d, D) provides an upper bound for the maximum number of vertices in a bipartite graph of maximum degree d and diameter D, given by the formula: M^b(d, D) = 2 (1 + (d - 1) + ... + (d - 1)^(D-1)).\n\n**Bipartite Moore Graphs:**\n\nBipartite graphs of degree d, diameter D and order M^b(d, D) are called bipartite Moore graphs. When d ≥ 3 and D ≥ 3, bipartite Moore graphs may only exist for D = 3, 4 or 6.\n\n**Connection to Girth:**\n\nFor an even girth of g = 2d, the lower bound coincides with the Moore bound for bipartite graphs (the largest order of a bipartite regular graph with given diameter).\n\n**Existence Conditions:**\n\nApart from K₂, bipartite Moore graphs can exist only if Δ = 2 (the 2Δ-cycles) or D = 2 (the complete bipartite graphs K_Δ,Δ), or if D = 3, 4 or 6. For these values of D, bipartite Moore graphs exist if Δ−1 is a prime power."], "durationSeconds": 8.374820187999998, "searchCount": 1}
```

### [53] TOOL RESULT — WebSearch · 2026-06-26 00:18:20 UTC

```
{"query": "HotpotQA dataset multi-document reasoning evaluation metrics", "results": [{"tool_use_id": "srvtoolu_01AjJPVDhvQ2SBQd5a6dpwJq", "content": [{"title": "(PDF) HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering", "url": "https://www.academia.edu/121847695/HotpotQA_A_Dataset_for_Diverse_Explainable_Multi_hop_Question_Answering"}, {"title": "Metacognitive Retrieval-Augmented Large Language Models", "url": "https://arxiv.org/pdf/2402.11626"}, {"title": "Constructing A Multi-hop QA Dataset for Comprehensive Evaluation of   Reasoning Steps", "url": "https://arxiv.org/pdf/2011.01060"}, {"title": "Hotpotqa Dataset: A Comprehensive Guide for 2025 - Shadecoder - 100% Invisibile AI Coding Interview Copilot", "url": "https://www.shadecoder.com/topics/hotpotqa-dataset-a-comprehensive-guide-for-2025"}, {"title": "DualRAG: A Dual-Process Approach to Integrate Reasoning and Retrieval for Multi-Hop Question Answering", "url": "https://arxiv.org/pdf/2504.18243"}, {"title": "QAScore -- An Unsupervised Unreferenced Metric for the Question   Generation Evaluation", "url": "https://arxiv.org/pdf/2210.04320"}, {"title": "Unbiased Reasoning for Knowledge-Intensive Tasks in Large Language Models via Conditional Front-Door Adjustment", "url": "https://arxiv.org/pdf/2508.16910"}, {"title": "Process vs. Outcome Reward: Which is Better for Agentic RAG Reinforcement Learning", "url": "https://arxiv.org/pdf/2505.14069"}, {"title": "Tree of Reviews: A Tree-based Dynamic Iterative Retrieval Framework for   Multi-hop Question Answering", "url": "https://arxiv.org/pdf/2404.14464"}, {"title": "Enhancing Retrieval-Augmented Large Language Models with Iterative   Retrieval-Generation Synergy", "url": "https://arxiv.org/pdf/2305.15294"}]}, "Based on the search results, here's what I found about HotpotQA dataset and its evaluation metrics:\n\n## Overview\n\nHotpotQA is a dataset with 113k Wikipedia-based question-answer pairs where questions require finding and reasoning over multiple supporting documents to answer, with sentence-level supporting facts provided to allow QA systems to reason with strong supervision and explain predictions.\n\n## Evaluation Metrics\n\nPerformance is evaluated using Exact Match (EM) and F1 scores, alongside metrics for supporting fact prediction, with this dual-metric approach ensuring a comprehensive assessment of both answer accuracy and explainability.\n\nMore specifically, at answer-level, exact match (EM) is used to test whether the prediction is consistent with the reference answer, and at token-level, token-level F1, precision, and recall are used for comprehensive evaluation.\n\n## Multi-Document Reasoning Focus\n\nCommon metrics measure answer accuracy and supporting-fact identification, with evaluations often separating retrieval (finding relevant paragraphs) from reasoning (extracting and composing the answer).\n\nHotpotQA includes sentence-level supporting facts and diverse question types, such as bridge and comparison questions."], "durationSeconds": 9.977435998, "searchCount": 1}
```

### [54] TOOL RESULT — WebSearch · 2026-06-26 00:18:22 UTC

```
{"query": "girth measurement algorithm BFS shortest cycle bipartite", "results": [{"tool_use_id": "srvtoolu_016PtDa81tefq6L7Hu791PNC", "content": [{"title": "Solved: Design A BFS Based Algorithm To Compute The Girth ... | Chegg.com", "url": "https://www.chegg.com/homework-help/questions-and-answers/design-bfs-based-algorithm-compute-girth-bipartite-graph-girth-graph-length-shortest-cycle-q27686644"}, {"title": "Outline Girth Bipartition Matching Weighting Distance/diameter", "url": "https://www.cs.auckland.ac.nz/courses/compsci220s1c/lectures/2016S1C/CS220-Lectures24-26.pdf"}, {"title": "6.890 Lecture 10 k-Cycle and Shortest Cycle/Girth Scribe: Virginia Williams", "url": "https://people.csail.mit.edu/virgi/6.890/lecture10.pdf"}, {"title": "Cycles Girth Bipartite graphs Weighting", "url": "https://www.cs.auckland.ac.nz/compsci220s1c/lectures/2016S1C/CS220-Lectures24-26.pdf"}, {"title": "Approximating Cycles in Directed Graphs: Fast Algorithms for Girth and   Roundtrip Spanners", "url": "https://arxiv.org/pdf/1611.00721"}, {"title": "6.890 Lecture 11 Shortest Cycle Approximation Algorithms ...", "url": "https://people.csail.mit.edu/virgi/6.890/lecture11.pdf"}, {"title": "CS267 Lecture 2 Cycles and Girth Scribe: Virginia Williams", "url": "http://theory.stanford.edu/~virgi/cs267/lecture2.pdf"}, {"title": "Girth Approximations in the CONGEST Model", "url": "https://arxiv.org/pdf/2603.27601"}, {"title": "Fully Polynomial-time Algorithms Parameterized by Vertex Integrity Using   Fast Matrix Multiplication", "url": "https://arxiv.org/pdf/2403.01839"}, {"title": "CS 267 Lecture 3 Finding Shortest Cycle", "url": "http://theory.stanford.edu/~virgi/cs267/lecture3.pdf"}]}, "Based on the search results, I've found information about BFS-based algorithms for computing girth and their relationship to bipartite graphs and shortest cycles:\n\n## Key Concepts\n\nThe girth of a graph is the length of its shortest cycle. A BFS based algorithm can be designed to compute the girth of a bipartite graph.\n\n## BFS-Cycle Algorithm\n\nThe fundamental approach uses a BFS-based procedure where if a GREY neighbor is met (i.e., if an edge is explored from one node but the other node is already GREY), the algorithm continues only to the end of the current level and then stops. For each relevant edge, the algorithm finds the lowest common ancestor in the BFS tree, and there is a cycle containing those nodes with length l = d(v, x) + d(v, y) + 1.\n\n## Computing Overall Girth\n\nTo compute girth, the procedure is run once for each vertex in the graph and the minimum value is taken.\n\n## Approximation Guarantees\n\nThere exists an algorithm BFS-Cycle(s) that given a vertex s lying on a cycle of length q runs in O(n) time and returns a cycle of length ≤q + 1. If q is even, it returns a cycle of the exact length.\n\nThe search results also indicate that if there is an algorithm that finds a triangle in an n-node graph in time T(n), then one can also compute the girth of an n-node graph in O(n² + T(3n)) time."], "durationSeconds": 11.657148562000001, "searchCount": 1}
```

### [55] ASSISTANT · 2026-06-26 00:19:15 UTC

```
Perfect. Now I have comprehensive information to build a detailed research plan. Let me compile this into a structured JSON output:
```

### [56] TOOL CALL — Write · 2026-06-26 00:19:15 UTC

```
File: ./.terminal_claude_agent_struct_out.json

{
  "title": "LDPC, Sparse Attention, and Benchmark Protocols",
  "summary": "Comprehensive literature survey on LDPC code theory (Tanner graphs, girth properties, belief propagation, PEG algorithm, projective plane constructions), existing sparse attention mechanisms (BigBird, Exphormer, SBM-Transformer, Routing Transformer), and benchmark evaluation protocols (RULER CWE/NIAH/VT, LongBench, HotpotQA, 2WikiMultiHopQA, Passkey) to establish theoretical foundation and identify implementation best practices for testing high-girth sparse attention masks.",
  "runpod_compute_profile": "cpu_light",
  "question": "What are the key theoretical foundations, existing methods, and evaluation standards needed to implement and test algebraically-constructed high-girth sparse attention masks inspired by LDPC code design for long-context transformers?",
  "research_plan": "## Phase 1: LDPC Code Theory Foundation (Research Steps 1–4)\n\n### Step 1: Tanner Graphs and Girth Fundamentals\nSearch for and document:\n- **LDPC code basics**: Gallager (1962) original definitions, MacKay (1999) rediscovery and belief propagation\n- **Tanner graph definition**: Bipartite structure (variable nodes, check nodes), incidence representation, cycle terminology\n- **Girth definition and significance**: Length of shortest cycle in bipartite graphs, always even (minimum 4), relationship to belief propagation convergence\n- **Why girth matters**: Large girth prevents information recirculation in iterative algorithms; critical for BP decoding reliability\n- **Target literature**: IEEE Signal Processing Magazine (2004 LDPC review by Moura/Lu/Zhang), fundamental papers by Gallager and MacKay\n\n### Step 2: Belief Propagation and Cycle-Free Neighborhoods\nDocument:\n- **Belief propagation algorithm**: Message-passing iterations between variable and check nodes, extrinsic/intrinsic information updates\n- **Tree-like neighborhoods**: Why girth g ensures first g/2 iterations see tree-like structure (no cycles within BP radius)\n- **Convergence guarantee**: For T iterations of BP on a girth-g graph, local neighborhoods remain acyclic if g > 2T\n- **Information redundancy problem**: How short cycles cause correlated messages that inflate confidence in wrong values\n- **Connection to transformers**: Map BP iterations → transformer layers, variable/check nodes → query/key tokens, Tanner graph cycles → query-key attention graph cycles\n\n### Step 3: PEG Algorithm (Progressive Edge Growth)\nExtract algorithm details:\n- **Core principle**: Greedy edge-by-edge construction that locally maximizes girth around each node as edges are added\n- **Pseudocode**: For each edge, choose endpoints that are furthest in graph distance (BFS radius) to avoid creating cycles\n- **Computational complexity**: Typically O(n * d² * log(n)) for n nodes, degree d; feasible for reasonably-sized sparse masks\n- **Properties**: Produces irregular LDPC codes with near-optimal girth for finite length; girth typically 6–10 for practical code lengths\n- **Variants**: LPEG (linear-time encodable), SPEG (scheduled), ACE (approximate cycle enumerator) extensions\n- **Reference implementations**: GitHub repositories (Lcrypto/classic-PEG, uzum/ldpc-peg, quantumgizmos/ldpc) for pseudocode and encoding patterns\n\n### Step 4: Algebraic Constructions (Projective Planes)\nDocument finite geometry approach:\n- **Projective plane PG(2,q)**: Definition over finite field GF(q), q² + q + 1 points and lines, q + 1 incidences per point/line\n- **Tanner graph from incidence structure**: Points → variable nodes (degree q+1), Lines → check nodes (degree q+1), incidence → edges\n- **Girth guarantee**: Projective plane constructions achieve girth exactly 6 (no 4-cycles due to geometric properties)\n- **Code parameters**: Block length n = q² + q + 1, dimension k = n - 2q - 1, minimum distance d_min = q + 2, regular d-degree = q + 1\n- **Practical range**: For q = 2 (girth 6, n=7), q = 4 (n=21), q = 8 (n=73), q = 16 (n=273)—small codes but perfect for sequence lengths 256–4096\n- **Why relevant**: Algebraic constructions guarantee girth properties without iteration; provide theoretical baseline for comparison with PEG\n\n## Phase 2: Sparse Attention Mechanisms (Research Steps 5–9)\n\n### Step 5: BigBird (Zaheer et al., 2020)\nDocument mechanism and theoretical results:\n- **Three-component attention**: (a) Sliding window of width w (local neighbors), (b) global tokens (r randomly selected or special tokens), (c) random attention (each token attends to k random positions)\n- **Computational complexity**: O(n·w + n·r + n·k) = O(n) for constant w, r, k\n- **Universality proof**: Combination of components can approximate any full attention function; random component guarantees universal approximation\n- **Why sliding window has low girth**: Window of width w creates 4-cycles (token i attends to i+1, i+1 attends back to i across layers)\n- **Strengths**: Proven to work for long-context tasks; provides baseline for comparison\n- **Limitations**: No principled girth optimization; random component is not structured\n\n### Step 6: Exphormer (Shirzad et al., 2023)\nExtract expander graph principles:\n- **Expander graph definition**: Sparse graph where any subset of nodes has many neighbors outside the subset; strong connectivity without density\n- **Spectral gap and mixing time**: Algebraic connectivity λ_2; small mixing time ensures rapid random-walk convergence (information spread)\n- **Ramanujan graphs**: Optimal spectral gap for d-regular graphs; asymptotically girth approaches 2 log(n) / log(d)\n- **Exphormer construction**: Combines (a) local graph edges (input graph structure), (b) expander edges (d-regular expander overlay), (c) global virtual nodes\n- **Relevance to attention**: Expanders guarantee information flow across distant nodes without full connectivity; girth structure implicit in spectral properties\n- **Difference from LDPC approach**: Exphormer uses expanders for graph inputs; hypothesized approach directly applies LDPC girth principles to sequence attention\n\n### Step 7: SBM-Transformer (Yun et al., 2022)\nDocument data-adaptive sparse approach:\n- **Stochastic Block Model (SBM)**: Mixed-membership probabilistic model; each attention head learns edge-sampling probabilities\n- **Sampling mechanism**: Bipartite graph edges sampled during forward pass; straight-through estimator backpropagates gradients to update probabilities\n- **Flexibility**: Each head learns optimal density based on input; no fixed pattern\n- **Universality**: Proven universal approximator for sequence-to-sequence functions in expectation\n- **Evaluation**: LRA (Long Range Arena) and GLUE benchmarks; outperforms fixed sparse patterns\n- **Comparison to LDPC approach**: SBM is content-adaptive and learned; LDPC proposal is static and principled by graph theory—complementary research directions\n\n### Step 8: Routing Transformer (Roy et al., 2021)\nDocument content-adaptive clustering:\n- **K-means routing**: Queries and keys projected to routing space; k-means clusters learned online; each query routes to keys in same cluster\n- **Complexity reduction**: O(n² d) → O(n^1.5 d) by learning cluster structure\n- **Advantage**: Content-driven attention; avoids allocating computation to irrelevant tokens\n- **Limitation for girth analysis**: Content-adaptive so girth cannot be precomputed; relies on learned clusters, not geometric structure\n\n### Step 9: Sparse Transformer Patterns (Child et al., 2019)\nDocument fixed sparse patterns:\n- **Strided attention**: Tokens attend to every k-th position; creates regular patterns but introduces short cycles (stride-4 creates 4-cycles)\n- **Local attention**: Window-based; also creates 4-cycles within windows\n- **Limitation**: Girth typically 4, worst case for information propagation; explains empirical underperformance on multi-hop tasks relative to denser patterns\n\n## Phase 3: Benchmark Evaluation Protocols (Research Steps 10–14)\n\n### Step 10: RULER Benchmark (Kumar et al., 2024)\nExtract task definitions and metrics:\n- **NIAH (Needle-in-a-Haystack) variations**: Hide a \"needle\" (target fact) in long distractor text; RULER extends vanilla NIAH with diverse needle types, quantities, and positions\n- **Common Word Extraction (CWE)**: Aggregation task—find words that appear with frequency above threshold in a long list; challenges all models; core multi-hop reasoning test\n- **Viability Tracing (VT)** or **other multi-hop tasks**: Require chaining multiple retrieval and reasoning steps; synthetic but directly test information propagation\n- **Evaluation metrics**: Accuracy (exact match) is primary; context length varies (typically 4k, 8k, 16k, 32k)\n- **Performance threshold**: Models claiming 32k context size should maintain >80% accuracy at 32k; observed dropoff indicates girth/propagation issues\n- **Why RULER matters**: Directly targets multi-hop reasoning where girth hypothesis predicts benefit; CWE particularly sensitive\n\n### Step 11: LongBench Benchmark\nDocument structure and metrics:\n- **Task categories**: Multi-document QA (HotpotQA, 2WikiMultiHopQA, MuSiQue), single-document QA, summarization, few-shot learning, synthetic long-context tasks\n- **Evaluation metrics**: F1 score (for QA tasks), ROUGE-L (for generation), Accuracy (for multi-choice)\n- **Context lengths**: Typically 8k–200k tokens depending on task\n- **Why relevant**: Tests whether sparse attention preserves QA performance; multi-document tasks particularly sensitive to information propagation\n\n### Step 12: HotpotQA Dataset\nDocument multi-hop reasoning protocol:\n- **Dataset composition**: 113k Wikipedia-based QA pairs requiring reasoning over 2+ supporting documents; includes sentence-level supporting facts\n- **Question types**: Bridge (find entity in first document, use it to search second), comparison (compare entities across documents)\n- **Evaluation metrics**: Exact Match (EM) and F1 at answer level; supporting fact EM/F1 at sentence level (explainability)\n- **Why relevant**: Realistic multi-hop task; sentence-level annotations allow analysis of which hops fail under sparse masks\n\n### Step 13: 2WikiMultiHopQA Dataset\nDocument compositional reasoning structure:\n- **Dataset size**: 192,606 questions; training (167k), dev (12.6k), test (12.6k)\n- **Construction**: Wikidata logical rules + Wikipedia text; guarantees genuine multi-hop structure (not solvable with single document)\n- **Question types**: Comparison, inference, compositional, bridge comparison\n- **Key feature**: Provides complete evidence chains (reasoning paths) for interpretability and error analysis\n- **Why relevant**: Harder than HotpotQA (evidence spread across truly disjoint documents); girth benefits should be clearer\n\n### Step 14: Passkey and Other Baselines\nDocument simple retrieval tasks:\n- **Passkey task**: Embed a 5-digit random number in filler text at various depths; model must extract it at the end. Tests whether basic retrieval works; expected to be girth-independent (simple lookup, not multi-hop)\n- **Key expectation**: Passkey accuracy should be flat across girth values (if ~100% across all masks) → confirms girth effects are specific to multi-hop reasoning\n- **Other baselines**: Standard language modeling (perplexity on validation set) to ensure sparse masks don't break basic LLM function\n\n## Phase 4: Cross-Domain Technical Details (Research Steps 15–18)\n\n### Step 15: Girth Measurement Algorithm\nExtract computational procedure:\n- **BFS-based girth computation**: For each node s, run BFS; when a GREY neighbor is encountered, find lowest common ancestor in BFS tree; cycle length = d(s, v) + d(s, u) + 1\n- **Overall girth**: Minimum over all starting nodes\n- **Complexity**: O(n * (n + m)) for n nodes, m edges; feasible for attention matrices up to ~8k tokens\n- **Implementation detail**: For bipartite graphs (query-key separation), BFS naturally respects bipartition; cycle length is always even\n\n### Step 16: Moore Bound and Girth-Density Tradeoff\nDocument theoretical limits:\n- **Moore bound for bipartite graphs**: M^b(d, D) = 2(1 + (d-1) + ... + (d-1)^(D-1)) is maximum vertices for degree d and diameter D\n- **Girth relationship**: For girth g = 2D, the bound relates maximum vertices to degree and girth\n- **Implication**: Higher girth with fixed degree d means fewer vertices (tighter mask); for long-context transformers, this is a feature (sparse) not a bug\n- **Practical implication**: d-regular girth-g mask has ~d^(g/4) nodes reachable in g/2 hops; for L-layer transformer needing girth ≥ 2L, neighborhood stays acyclic for all L layers\n\n### Step 17: Pre-trained Model Robustness to Inference-Time Masking\nDocument assumptions about model flexibility:\n- **Static mask injection**: Apply mask at inference time to pre-trained model without fine-tuning\n- **Why this might work**: Transformers trained on full attention are overparameterized; sparse mask removes some edges but preserves learned representations along remaining edges\n- **Potential issues**: Mask may be incompatible with model's learned attention patterns (model never trained with that sparsity)\n- **Mitigation approach**: Use high-density masks (k/n ≈ 0.1) to minimize disruption; test on held-out validation set before claims\n\n### Step 18: Layer-Girth Relationship Testing Strategy\nOutline experimental design for g ≥ 2L threshold:\n- **Test variants**: Run model with same mask applied to all L layers vs. mask applied to subset of layers (e.g., last 4 layers only)\n- **Prediction**: If girth ≥ 2L matters, performance should improve monotonically as girth increases relative to 2L\n- **Alternative**: Use early-exit variants (stop at layer k) to measure information propagation as a function of depth\n- **Measurement**: Accuracy on CWE/VT at depth k; should correlate with (girth - 2k) if theory holds\n\n## Phase 5: Synthesis and Report Generation (Research Step 19)\n\n### Step 19: Compile Findings and Create Research Report\n- **Create research_out.json** with structured fields:\n  - `answer`: Comprehensive synthesis of LDPC theory, sparse attention landscape, and benchmark protocol summary\n  - `sources`: Full list of papers, GitHub repos, and technical documentation (Harvard-style or APA citations)\n  - `follow_up_questions`: Identify open questions:\n    - Can LDPC girth theory directly port to attention (message-passing analogy holds?)\n    - What girth values are practical for n-token sequences (cost-benefit curve)?\n    - Does static mask at inference break pre-trained models (empirical question)?\n    - How sensitive are multi-hop tasks to girth vs. other structural properties?\n- **Create research_report.md** with narrative sections:\n  - LDPC Foundation (Tanner graphs, girth, BP, PEG, projective planes)\n  - Sparse Attention Survey (BigBird, Exphormer, SBM, Routing, Sparse Transformer)\n  - Benchmark Landscape (RULER tasks, LongBench, HotpotQA, 2WikiMultiHopQA, Passkey)\n  - Girth Measurement and Moore Bounds\n  - Design Implications for Testing (static mask injection, layer-girth relationship)\n  - Citations and Technical References (organized by topic)",
  "explanation": "This research establishes the theoretical and practical foundation for the LDPC-inspired sparse attention hypothesis. Understanding LDPC girth theory (Phases 1–2) reveals the core principle: large girth prevents information cycles, which is the central mechanism being tested. Surveying existing sparse attention designs (Phases 2–3) positions the hypothesis in the competitive landscape and identifies key technical distinctions (algebraic structure vs. content-adaptive learning, static vs. dynamic). Documenting benchmark protocols (Phases 3–4) is critical because sparse attention effects on multi-hop reasoning have never been systematically tested; the research identifies which benchmarks (CWE, VT, HotpotQA) are girth-sensitive vs. girth-independent (Passkey). Finally, understanding girth measurement algorithms and Moore bounds (Phases 4–5) provides the executor with concrete algorithmic procedures to compute and verify the theoretical property (girth) that the hypothesis hinges on. Without this research phase, the executor would lack clarity on what girth values are achievable for practical sequence lengths, how to verify girth properties of constructed masks, and which evaluation tasks are meaningful tests of the hypothesis."
}
```

### [57] TOOL RESULT — Write · 2026-06-26 00:19:15 UTC

```
{"type": "create", "filePath": "./.terminal_claude_agent_struct_out.json", "content": "{\n  \"title\": \"LDPC, Sparse Attention, and Benchmark Protocols\",\n  \"summary\": \"Comprehensive literature survey on LDPC code theory (Tanner graphs, girth properties, belief propagation, PEG algorithm, projective plane constructions), existing sparse attention mechanisms (BigBird, Exphormer, SBM-Transformer, Routing Transformer), and benchmark evaluation protocols (RULER CWE/NIAH/VT, LongBench, HotpotQA, 2WikiMultiHopQA, Passkey) to establish theoretical foundation and identify implementation best practices for testing high-girth sparse attention masks.\",\n  \"runpod_compute_profile\": \"cpu_light\",\n  \"question\": \"What are the key theoretical foundations, existing methods, and evaluation standards needed to implement and test algebraically-constructed high-girth sparse attention masks inspired by LDPC code design for long-context transformers?\",\n  \"research_plan\": \"## Phase 1: LDPC Code Theory Foundation (Research Steps 1–4)\\n\\n### Step 1: Tanner Graphs and Girth Fundamentals\\nSearch for and document:\\n- **LDPC code basics**: Gallager (1962) original definitions, MacKay (1999) rediscovery and belief propagation\\n- **Tanner graph definition**: Bipartite structure (variable nodes, check nodes), incidence representation, cycle terminology\\n- **Girth definition and significance**: Length of shortest cycle in bipartite graphs, always even (minimum 4), relationship to belief propagation convergence\\n- **Why girth matters**: Large girth prevents information recirculation in iterative algorithms; critical for BP decoding reliability\\n- **Target literature**: IEEE Signal Processing Magazine (2004 LDPC review by Moura/Lu/Zhang), fundamental papers by Gallager and MacKay\\n\\n### Step 2: Belief Propagation and Cycle-Free Neighborhoods\\nDocument:\\n- **Belief propagation algorithm**: Message-passing iterations between variable and check nodes, extrinsic/intrinsic information updates\\n- **Tree-like neighborhoods**: Why girth g ensures first g/2 iterations see tree-like structure (no cycles within BP radius)\\n- **Convergence guarantee**: For T iterations of BP on a girth-g graph, local neighborhoods remain acyclic if g > 2T\\n- **Information redundancy problem**: How short cycles cause correlated messages that inflate confidence in wrong values\\n- **Connection to transformers**: Map BP iterations → transformer layers, variable/check nodes → query/key tokens, Tanner graph cycles → query-key attention graph cycles\\n\\n### Step 3: PEG Algorithm (Progressive Edge Growth)\\nExtract algorithm details:\\n- **Core principle**: Greedy edge-by-edge construction that locally maximizes girth around each node as edges are added\\n- **Pseudocode**: For each edge, choose endpoints that are furthest in graph distance (BFS radius) to avoid creating cycles\\n- **Computational complexity**: Typically O(n * d² * log(n)) for n nodes, degree d; feasible for reasonably-sized sparse masks\\n- **Properties**: Produces irregular LDPC codes with near-optimal girth for finite length; girth typically 6–10 for practical code lengths\\n- **Variants**: LPEG (linear-time encodable), SPEG (scheduled), ACE (approximate cycle enumerator) extensions\\n- **Reference implementations**: GitHub repositories (Lcrypto/classic-PEG, uzum/ldpc-peg, quantumgizmos/ldpc) for pseudocode and encoding patterns\\n\\n### Step 4: Algebraic Constructions (Projective Planes)\\nDocument finite geometry approach:\\n- **Projective plane PG(2,q)**: Definition over finite field GF(q), q² + q + 1 points and lines, q + 1 incidences per point/line\\n- **Tanner graph from incidence structure**: Points → variable nodes (degree q+1), Lines → check nodes (degree q+1), incidence → edges\\n- **Girth guarantee**: Projective plane constructions achieve girth exactly 6 (no 4-cycles due to geometric properties)\\n- **Code parameters**: Block length n = q² + q + 1, dimension k = n - 2q - 1, minimum distance d_min = q + 2, regular d-degree = q + 1\\n- **Practical range**: For q = 2 (girth 6, n=7), q = 4 (n=21), q = 8 (n=73), q = 16 (n=273)—small codes but perfect for sequence lengths 256–4096\\n- **Why relevant**: Algebraic constructions guarantee girth properties without iteration; provide theoretical baseline for comparison with PEG\\n\\n## Phase 2: Sparse Attention Mechanisms (Research Steps 5–9)\\n\\n### Step 5: BigBird (Zaheer et al., 2020)\\nDocument mechanism and theoretical results:\\n- **Three-component attention**: (a) Sliding window of width w (local neighbors), (b) global tokens (r randomly selected or special tokens), (c) random attention (each token attends to k random positions)\\n- **Computational complexity**: O(n·w + n·r + n·k) = O(n) for constant w, r, k\\n- **Universality proof**: Combination of components can approximate any full attention function; random component guarantees universal approximation\\n- **Why sliding window has low girth**: Window of width w creates 4-cycles (token i attends to i+1, i+1 attends back to i across layers)\\n- **Strengths**: Proven to work for long-context tasks; provides baseline for comparison\\n- **Limitations**: No principled girth optimization; random component is not structured\\n\\n### Step 6: Exphormer (Shirzad et al., 2023)\\nExtract expander graph principles:\\n- **Expander graph definition**: Sparse graph where any subset of nodes has many neighbors outside the subset; strong connectivity without density\\n- **Spectral gap and mixing time**: Algebraic connectivity λ_2; small mixing time ensures rapid random-walk convergence (information spread)\\n- **Ramanujan graphs**: Optimal spectral gap for d-regular graphs; asymptotically girth approaches 2 log(n) / log(d)\\n- **Exphormer construction**: Combines (a) local graph edges (input graph structure), (b) expander edges (d-regular expander overlay), (c) global virtual nodes\\n- **Relevance to attention**: Expanders guarantee information flow across distant nodes without full connectivity; girth structure implicit in spectral properties\\n- **Difference from LDPC approach**: Exphormer uses expanders for graph inputs; hypothesized approach directly applies LDPC girth principles to sequence attention\\n\\n### Step 7: SBM-Transformer (Yun et al., 2022)\\nDocument data-adaptive sparse approach:\\n- **Stochastic Block Model (SBM)**: Mixed-membership probabilistic model; each attention head learns edge-sampling probabilities\\n- **Sampling mechanism**: Bipartite graph edges sampled during forward pass; straight-through estimator backpropagates gradients to update probabilities\\n- **Flexibility**: Each head learns optimal density based on input; no fixed pattern\\n- **Universality**: Proven universal approximator for sequence-to-sequence functions in expectation\\n- **Evaluation**: LRA (Long Range Arena) and GLUE benchmarks; outperforms fixed sparse patterns\\n- **Comparison to LDPC approach**: SBM is content-adaptive and learned; LDPC proposal is static and principled by graph theory—complementary research directions\\n\\n### Step 8: Routing Transformer (Roy et al., 2021)\\nDocument content-adaptive clustering:\\n- **K-means routing**: Queries and keys projected to routing space; k-means clusters learned online; each query routes to keys in same cluster\\n- **Complexity reduction**: O(n² d) → O(n^1.5 d) by learning cluster structure\\n- **Advantage**: Content-driven attention; avoids allocating computation to irrelevant tokens\\n- **Limitation for girth analysis**: Content-adaptive so girth cannot be precomputed; relies on learned clusters, not geometric structure\\n\\n### Step 9: Sparse Transformer Patterns (Child et al., 2019)\\nDocument fixed sparse patterns:\\n- **Strided attention**: Tokens attend to every k-th position; creates regular patterns but introduces short cycles (stride-4 creates 4-cycles)\\n- **Local attention**: Window-based; also creates 4-cycles within windows\\n- **Limitation**: Girth typically 4, worst case for information propagation; explains empirical underperformance on multi-hop tasks relative to denser patterns\\n\\n## Phase 3: Benchmark Evaluation Protocols (Research Steps 10–14)\\n\\n### Step 10: RULER Benchmark (Kumar et al., 2024)\\nExtract task definitions and metrics:\\n- **NIAH (Needle-in-a-Haystack) variations**: Hide a \\\"needle\\\" (target fact) in long distractor text; RULER extends vanilla NIAH with diverse needle types, quantities, and positions\\n- **Common Word Extraction (CWE)**: Aggregation task—find words that appear with frequency above threshold in a long list; challenges all models; core multi-hop reasoning test\\n- **Viability Tracing (VT)** or **other multi-hop tasks**: Require chaining multiple retrieval and reasoning steps; synthetic but directly test information propagation\\n- **Evaluation metrics**: Accuracy (exact match) is primary; context length varies (typically 4k, 8k, 16k, 32k)\\n- **Performance threshold**: Models claiming 32k context size should maintain >80% accuracy at 32k; observed dropoff indicates girth/propagation issues\\n- **Why RULER matters**: Directly targets multi-hop reasoning where girth hypothesis predicts benefit; CWE particularly sensitive\\n\\n### Step 11: LongBench Benchmark\\nDocument structure and metrics:\\n- **Task categories**: Multi-document QA (HotpotQA, 2WikiMultiHopQA, MuSiQue), single-document QA, summarization, few-shot learning, synthetic long-context tasks\\n- **Evaluation metrics**: F1 score (for QA tasks), ROUGE-L (for generation), Accuracy (for multi-choice)\\n- **Context lengths**: Typically 8k–200k tokens depending on task\\n- **Why relevant**: Tests whether sparse attention preserves QA performance; multi-document tasks particularly sensitive to information propagation\\n\\n### Step 12: HotpotQA Dataset\\nDocument multi-hop reasoning protocol:\\n- **Dataset composition**: 113k Wikipedia-based QA pairs requiring reasoning over 2+ supporting documents; includes sentence-level supporting facts\\n- **Question types**: Bridge (find entity in first document, use it to search second), comparison (compare entities across documents)\\n- **Evaluation metrics**: Exact Match (EM) and F1 at answer level; supporting fact EM/F1 at sentence level (explainability)\\n- **Why relevant**: Realistic multi-hop task; sentence-level annotations allow analysis of which hops fail under sparse masks\\n\\n### Step 13: 2WikiMultiHopQA Dataset\\nDocument compositional reasoning structure:\\n- **Dataset size**: 192,606 questions; training (167k), dev (12.6k), test (12.6k)\\n- **Construction**: Wikidata logical rules + Wikipedia text; guarantees genuine multi-hop structure (not solvable with single document)\\n- **Question types**: Comparison, inference, compositional, bridge comparison\\n- **Key feature**: Provides complete evidence chains (reasoning paths) for interpretability and error analysis\\n- **Why relevant**: Harder than HotpotQA (evidence spread across truly disjoint documents); girth benefits should be clearer\\n\\n### Step 14: Passkey and Other Baselines\\nDocument simple retrieval tasks:\\n- **Passkey task**: Embed a 5-digit random number in filler text at various depths; model must extract it at the end. Tests whether basic retrieval works; expected to be girth-independent (simple lookup, not multi-hop)\\n- **Key expectation**: Passkey accuracy should be flat across girth values (if ~100% across all masks) → confirms girth effects are specific to multi-hop reasoning\\n- **Other baselines**: Standard language modeling (perplexity on validation set) to ensure sparse masks don't break basic LLM function\\n\\n## Phase 4: Cross-Domain Technical Details (Research Steps 15–18)\\n\\n### Step 15: Girth Measurement Algorithm\\nExtract computational procedure:\\n- **BFS-based girth computation**: For each node s, run BFS; when a GREY neighbor is encountered, find lowest common ancestor in BFS tree; cycle length = d(s, v) + d(s, u) + 1\\n- **Overall girth**: Minimum over all starting nodes\\n- **Complexity**: O(n * (n + m)) for n nodes, m edges; feasible for attention matrices up to ~8k tokens\\n- **Implementation detail**: For bipartite graphs (query-key separation), BFS naturally respects bipartition; cycle length is always even\\n\\n### Step 16: Moore Bound and Girth-Density Tradeoff\\nDocument theoretical limits:\\n- **Moore bound for bipartite graphs**: M^b(d, D) = 2(1 + (d-1) + ... + (d-1)^(D-1)) is maximum vertices for degree d and diameter D\\n- **Girth relationship**: For girth g = 2D, the bound relates maximum vertices to degree and girth\\n- **Implication**: Higher girth with fixed degree d means fewer vertices (tighter mask); for long-context transformers, this is a feature (sparse) not a bug\\n- **Practical implication**: d-regular girth-g mask has ~d^(g/4) nodes reachable in g/2 hops; for L-layer transformer needing girth ≥ 2L, neighborhood stays acyclic for all L layers\\n\\n### Step 17: Pre-trained Model Robustness to Inference-Time Masking\\nDocument assumptions about model flexibility:\\n- **Static mask injection**: Apply mask at inference time to pre-trained model without fine-tuning\\n- **Why this might work**: Transformers trained on full attention are overparameterized; sparse mask removes some edges but preserves learned representations along remaining edges\\n- **Potential issues**: Mask may be incompatible with model's learned attention patterns (model never trained with that sparsity)\\n- **Mitigation approach**: Use high-density masks (k/n ≈ 0.1) to minimize disruption; test on held-out validation set before claims\\n\\n### Step 18: Layer-Girth Relationship Testing Strategy\\nOutline experimental design for g ≥ 2L threshold:\\n- **Test variants**: Run model with same mask applied to all L layers vs. mask applied to subset of layers (e.g., last 4 layers only)\\n- **Prediction**: If girth ≥ 2L matters, performance should improve monotonically as girth increases relative to 2L\\n- **Alternative**: Use early-exit variants (stop at layer k) to measure information propagation as a function of depth\\n- **Measurement**: Accuracy on CWE/VT at depth k; should correlate with (girth - 2k) if theory holds\\n\\n## Phase 5: Synthesis and Report Generation (Research Step 19)\\n\\n### Step 19: Compile Findings and Create Research Report\\n- **Create research_out.json** with structured fields:\\n  - `answer`: Comprehensive synthesis of LDPC theory, sparse attention landscape, and benchmark protocol summary\\n  - `sources`: Full list of papers, GitHub repos, and technical documentation (Harvard-style or APA citations)\\n  - `follow_up_questions`: Identify open questions:\\n    - Can LDPC girth theory directly port to attention (message-passing analogy holds?)\\n    - What girth values are practical for n-token sequences (cost-benefit curve)?\\n    - Does static mask at inference break pre-trained models (empirical question)?\\n    - How sensitive are multi-hop tasks to girth vs. other structural properties?\\n- **Create research_report.md** with narrative sections:\\n  - LDPC Foundation (Tanner graphs, girth, BP, PEG, projective planes)\\n  - Sparse Attention Survey (BigBird, Exphormer, SBM, Routing, Sparse Transformer)\\n  - Benchmark Landscape (RULER tasks, LongBench, HotpotQA, 2WikiMultiHopQA, Passkey)\\n  - Girth Measurement and Moore Bounds\\n  - Design Implications for Testing (static mask injection, layer-girth relationship)\\n  - Citations and Technical References (organized by topic)\",\n  \"explanation\": \"This research establishes the theoretical and practical foundation for the LDPC-inspired sparse attention hypothesis. Understanding LDPC girth theory (Phases 1–2) reveals the core principle: large girth prevents information cycles, which is the central mechanism being tested. Surveying existing sparse attention designs (Phases 2–3) positions the hypothesis in the competitive landscape and identifies key technical distinctions (algebraic structure vs. content-adaptive learning, static vs. dynamic). Documenting benchmark protocols (Phases 3–4) is critical because sparse attention effects on multi-hop reasoning have never been systematically tested; the research identifies which benchmarks (CWE, VT, HotpotQA) are girth-sensitive vs. girth-independent (Passkey). Finally, understanding girth measurement algorithms and Moore bounds (Phases 4–5) provides the executor with concrete algorithmic procedures to compute and verify the theoretical property (girth) that the hypothesis hinges on. Without this research phase, the executor would lack clarity on what girth values are achievable for practical sequence lengths, how to verify girth properties of constructed masks, and which evaluation tasks are meaningful tests of the hypothesis.\"\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```

### [58] ASSISTANT · 2026-06-26 00:19:25 UTC

```
Perfect! I've created a comprehensive research plan for the LDPC-inspired sparse attention artifact. Here's what the plan delivers:

## Summary

The detailed research plan has been written to `./.terminal_claude_agent_struct_out.json` with a structured 5-phase approach:

**Phase 1 (LDPC Foundation):** Establishes the theoretical core—Tanner graphs, girth definitions, belief propagation mechanics, PEG algorithm details, and projective plane constructions. This is the foundation the hypothesis rests on.

**Phase 2 (Sparse Attention Survey):** Maps the competitive landscape with BigBird, Exphormer, SBM-Transformer, Routing Transformer, and Sparse Transformers. Each mechanism is analyzed for girth properties and comparison points.

**Phase 3 (Benchmark Protocols):** Documents evaluation standards for RULER (CWE/NIAH/VT tasks), LongBench, HotpotQA, 2WikiMultiHopQA, and Passkey. Crucially identifies which tasks are girth-sensitive (multi-hop) vs. girth-independent (simple retrieval).

**Phase 4 (Technical Details):** Covers girth measurement algorithms (BFS), Moore bounds, inference-time masking assumptions, and layer-girth relationship testing strategies.

**Phase 5 (Synthesis):** Specifies the output structure (research_out.json + research_report.md) with complete citations and follow-up questions.

The plan is concrete and actionable—each step specifies what to search for, what technical details to extract, and how concepts connect. It's informed by comprehensive web research on all 5 topics (LDPC, sparse attention mechanisms, benchmarks, measurement theory, and related work).

Sources have been identified from arXiv papers, academic repositories, and technical documentation to guide the executor's literature review and synthesis work.
```
