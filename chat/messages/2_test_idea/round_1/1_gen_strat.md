# gen_strat_1 — test_idea

> Phase: `invention_loop` · round 1 · `gen_strat`
> Run: `run_Yetsvn0grQOu` — Sparse Long Text Attention
>
> Full, verbatim transcript of this agent task — every system/user prompt, assistant response, thinking block, tool call and tool result — in the order they occurred. Nothing truncated.

## Task: `gen_strat_1` (terminal_claude_agent, claude-haiku-4-5)

### [1] CONFIG · 2026-06-26 00:15:36 UTC

```
model: claude-haiku-4-5 | effort: low | permission: bypassPermissions | cwd: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_1/gen_strat/gen_strat_1
```

### [2] SYSTEM-USER prompt · 2026-06-26 00:15:46 UTC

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

<iteration_status>
Current iteration: 1 of 2
Remaining (including this one): 2
</iteration_status>

<previous_strategies>
No previous strategies exist. This is the FIRST iteration.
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

### [3] HUMAN-USER prompt · 2026-06-26 00:15:46 UTC

```
Efficient sparse attention mechanisms for long-context transformer language models
```

### [4] ASSISTANT · 2026-06-26 00:16:49 UTC

```
Looking at this task, I need to generate ONE strategy for iteration 1 of a 2-iteration research cycle on LDPC-inspired sparse attention.

**Key insight:** This is iteration 1 of 2, so I should focus on building the complete experimental pipeline and infrastructure that will enable deeper analysis in iteration 2. The hypothesis requires: (1) mask generation algorithms, (2) girth measurement, (3) inference evaluation on benchmarks. Since no existing artifacts exist, all new artifacts run in parallel.

**Strategy focus:** Establish foundation by simultaneously developing:
1. **RESEARCH** — Understand LDPC/PEG theory and benchmark evaluation protocols (guides both data collection and experiment design)
2. **DATASET** — Standardize RULER, LongBench, 2WikiMultiHopQA, and Passkey benchmarks into reproducible format
3. **EXPERIMENT** — Implement full pipeline: mask generation (random, PEG, projective plane), girth measurement via BFS, inference on pre-trained LLM, and preliminary accuracy-girth correlation

This gives us the complete infrastructure needed to test the hypothesis in iteration 1, with results guiding the deeper statistical analysis (g ≥ 2L threshold, layer-girth effects) in iteration 2.
```

### [5] TOOL CALL — Write · 2026-06-26 00:16:49 UTC

```
File: /ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_1/gen_strat/gen_strat_1/.terminal_claude_agent_struct_out.json

{
  "strategies": [
    {
      "title": "LDPC-Inspired Sparse Attention - Foundation & Baselines",
      "objective": "Establish core infrastructure to generate high-girth sparse attention masks using LDPC design principles, measure their girth, apply them to pre-trained LLMs at inference time, and evaluate on long-context multi-hop reasoning benchmarks to validate feasibility and obtain preliminary girth-accuracy correlations.",
      "rationale": "Iteration 1 of 2 must build the complete experimental pipeline before iteration 2 can refine and analyze deeper properties. The hypothesis requires three foundational components: (1) theoretical understanding of LDPC codes, PEG algorithm, and algebraic constructions; (2) standardized benchmark data with multi-hop and retrieval tasks; (3) working implementations of mask generation, girth measurement, and inference-time mask application. Running all three artifacts in parallel maximizes parallelization and produces a minimal viable prototype with preliminary results. These initial findings will guide iteration 2's rigorous testing of the g ≥ 2L threshold prediction, layer-girth analysis, and hidden-state redundancy diagnostics.",
      "artifact_directions": [
        {
          "type": "research",
          "objective": "Survey LDPC code theory, sparse attention design methods, and benchmark evaluation protocols to establish theoretical foundation and identify implementation best practices.",
          "approach": "Synthesize peer-reviewed literature and technical references on: (1) LDPC code design (Gallager 1962, MacKay 1999, PEG algorithm details, projective plane constructions over GF(q), Tanner graph girth properties, belief propagation convergence with girth), (2) existing sparse attention mechanisms (BigBird: sliding window + random + global tokens; Exphormer: expander graphs for graph transformers; SBM-Transformer: stochastic block models; Routing Transformer: content-adaptive clustering; Sparse Transformers: strided patterns), (3) benchmark evaluation protocols (RULER: CWE/NIAH/VT subtask definitions and metrics; LongBench: MQA and single-document QA structure; HotpotQA: multi-document QA format; 2WikiMultiHopQA: natural multi-hop queries; Passkey: key-value extraction baseline). Extract girth definitions, algorithmic pseudocode for PEG, projective plane parameters, benchmark metrics, and reporting standards.",
          "depends_on": []
        },
        {
          "type": "dataset",
          "objective": "Acquire and standardize RULER, LongBench, 2WikiMultiHopQA, and Passkey benchmarks into a unified JSON schema with consistent metadata, enabling reproducible evaluation.",
          "approach": "Download from authoritative sources: RULER from EleutherAI/RULER (HuggingFace), LongBench from THUDM/LongBench, 2WikiMultiHopQA from Zheng-Xin-Yue/2WikiMultiHopQA, Passkey retrieval from benchmark papers and authors' repositories. Standardize to unified JSON schema with fields: task_id, task_type (multihop_reasoning|key_retrieval|document_qa), input_context (full text), expected_output, metadata {sequence_length, hop_count_if_applicable, task_category (CWE|NIAH|VT|MQA|Passkey)}, fold (train|val|test). Validate schema compliance, handle edge cases (missing fields, Unicode), compute basic statistics (sequence length distribution, label distribution). Generate full dataset and mini variants (100 examples per task for rapid iteration) for input to evaluation experiments.",
          "depends_on": []
        },
        {
          "type": "experiment",
          "objective": "Implement the complete mask generation and inference pipeline: construct multiple sparse attention masks with varying girth, measure their girth properties, apply to a pre-trained LLM at inference, and evaluate accuracy on long-context multi-hop benchmarks to establish feasibility and preliminary girth-performance relationship.",
          "approach": "Implement in Python using HuggingFace Transformers and NetworkX: (1) Mask generators for d-regular bipartite graphs: (a) random uniform sampling (low expected girth), (b) PEG algorithm (greedy progressive edge growth maximizing local girth), (c) algebraic construction (incidence graph of finite projective plane over GF(q), theoretical girth exactly 6). Control density k/n at ~0.05–0.10. (2) Girth measurement: BFS from every node to find shortest cycle length; verify Moore bound lower bounds. (3) Attention mask injection: load Llama-3-8B-Instruct via HuggingFace, implement custom attention forward hook to apply static sparse attention masks without fine-tuning. (4) Inference and evaluation: run on RULER (CWE, NIAH, VT), LongBench (MQA), 2WikiMultiHopQA subsets; measure accuracy for multi-hop tasks, retrieval for Passkey tasks. Include baseline comparisons: sliding window (girth 4), random BigBird-style, full attention. (5) Analysis: compute Pearson correlation coefficient between mask girth and accuracy across all mask variants for multi-hop sub-tasks; stratify by task type (multi-hop vs. retrieval) to test hypothesis prediction that girth matters for multi-hop only. Output method_out.json with columns: {mask_type, construction_method, d_regular, girth_measured, task_id, task_type, accuracy, sequence_length, hop_count, baseline_comparison}. Include girth-accuracy scatter plots.",
          "depends_on": []
        }
      ],
      "expected_outcome": "After iteration 1 completes, the run will have: (1) RESEARCH artifact: comprehensive survey document covering LDPC code theory (Tanner graphs, belief propagation, girth-g guarantees for t iterations), PEG algorithm pseudocode and complexity analysis, algebraic projective-plane constructions, detailed comparisons of BigBird/Exphormer/SBM-Transformer/Routing Transformer, and benchmark evaluation protocols with exact metric definitions. (2) DATASET artifact: standardized, validated benchmark data covering RULER (CWE, NIAH, VT), LongBench (MQA), 2WikiMultiHopQA, and Passkey, with full and mini variants, conforming to unified JSON schema. (3) EXPERIMENT artifact: working Python codebase implementing three mask generation methods (random, PEG, projective plane), girth measurement via BFS, and inference-time mask injection on Llama-3-8B-Instruct, with quantitative results (method_out.json) showing girth values and accuracy scores across mask variants and benchmarks. Preliminary results will reveal whether high-girth masks show promise (positive girth-accuracy correlation on multi-hop tasks, flat correlation on retrieval tasks) or negative findings (non-monotone relationship, no girth effect). Either outcome will guide iteration 2: if promising, refine statistical rigor and test g ≥ 2L threshold; if negative, diagnose why and explore alternative hypotheses or method variations.",
      "summary": "Build complete LDPC-sparse-attention experimental pipeline in iteration 1: (1) establish theoretical foundation with RESEARCH survey of LDPC theory, PEG, sparse attention baselines, and benchmarks; (2) prepare standardized RULER/LongBench/2WikiMultiHopQA/Passkey data with DATASET artifact; (3) implement mask generation (random, PEG, projective plane), girth measurement, and inference-time evaluation on Llama-3-8B-Instruct with EXPERIMENT artifact. All three run in parallel to establish feasibility and generate preliminary girth-accuracy correlations stratified by task type, providing the foundation for iteration 2's rigorous threshold testing and information redundancy analysis."
    }
  ]
}
```

### [6] TOOL RESULT — Write · 2026-06-26 00:16:49 UTC

```
{"type": "create", "filePath": "/ai-inventor/aii_data/runs/run_Yetsvn0grQOu/3_invention_loop/iter_1/gen_strat/gen_strat_1/.terminal_claude_agent_struct_out.json", "content": "{\n  \"strategies\": [\n    {\n      \"title\": \"LDPC-Inspired Sparse Attention - Foundation & Baselines\",\n      \"objective\": \"Establish core infrastructure to generate high-girth sparse attention masks using LDPC design principles, measure their girth, apply them to pre-trained LLMs at inference time, and evaluate on long-context multi-hop reasoning benchmarks to validate feasibility and obtain preliminary girth-accuracy correlations.\",\n      \"rationale\": \"Iteration 1 of 2 must build the complete experimental pipeline before iteration 2 can refine and analyze deeper properties. The hypothesis requires three foundational components: (1) theoretical understanding of LDPC codes, PEG algorithm, and algebraic constructions; (2) standardized benchmark data with multi-hop and retrieval tasks; (3) working implementations of mask generation, girth measurement, and inference-time mask application. Running all three artifacts in parallel maximizes parallelization and produces a minimal viable prototype with preliminary results. These initial findings will guide iteration 2's rigorous testing of the g ≥ 2L threshold prediction, layer-girth analysis, and hidden-state redundancy diagnostics.\",\n      \"artifact_directions\": [\n        {\n          \"type\": \"research\",\n          \"objective\": \"Survey LDPC code theory, sparse attention design methods, and benchmark evaluation protocols to establish theoretical foundation and identify implementation best practices.\",\n          \"approach\": \"Synthesize peer-reviewed literature and technical references on: (1) LDPC code design (Gallager 1962, MacKay 1999, PEG algorithm details, projective plane constructions over GF(q), Tanner graph girth properties, belief propagation convergence with girth), (2) existing sparse attention mechanisms (BigBird: sliding window + random + global tokens; Exphormer: expander graphs for graph transformers; SBM-Transformer: stochastic block models; Routing Transformer: content-adaptive clustering; Sparse Transformers: strided patterns), (3) benchmark evaluation protocols (RULER: CWE/NIAH/VT subtask definitions and metrics; LongBench: MQA and single-document QA structure; HotpotQA: multi-document QA format; 2WikiMultiHopQA: natural multi-hop queries; Passkey: key-value extraction baseline). Extract girth definitions, algorithmic pseudocode for PEG, projective plane parameters, benchmark metrics, and reporting standards.\",\n          \"depends_on\": []\n        },\n        {\n          \"type\": \"dataset\",\n          \"objective\": \"Acquire and standardize RULER, LongBench, 2WikiMultiHopQA, and Passkey benchmarks into a unified JSON schema with consistent metadata, enabling reproducible evaluation.\",\n          \"approach\": \"Download from authoritative sources: RULER from EleutherAI/RULER (HuggingFace), LongBench from THUDM/LongBench, 2WikiMultiHopQA from Zheng-Xin-Yue/2WikiMultiHopQA, Passkey retrieval from benchmark papers and authors' repositories. Standardize to unified JSON schema with fields: task_id, task_type (multihop_reasoning|key_retrieval|document_qa), input_context (full text), expected_output, metadata {sequence_length, hop_count_if_applicable, task_category (CWE|NIAH|VT|MQA|Passkey)}, fold (train|val|test). Validate schema compliance, handle edge cases (missing fields, Unicode), compute basic statistics (sequence length distribution, label distribution). Generate full dataset and mini variants (100 examples per task for rapid iteration) for input to evaluation experiments.\",\n          \"depends_on\": []\n        },\n        {\n          \"type\": \"experiment\",\n          \"objective\": \"Implement the complete mask generation and inference pipeline: construct multiple sparse attention masks with varying girth, measure their girth properties, apply to a pre-trained LLM at inference, and evaluate accuracy on long-context multi-hop benchmarks to establish feasibility and preliminary girth-performance relationship.\",\n          \"approach\": \"Implement in Python using HuggingFace Transformers and NetworkX: (1) Mask generators for d-regular bipartite graphs: (a) random uniform sampling (low expected girth), (b) PEG algorithm (greedy progressive edge growth maximizing local girth), (c) algebraic construction (incidence graph of finite projective plane over GF(q), theoretical girth exactly 6). Control density k/n at ~0.05–0.10. (2) Girth measurement: BFS from every node to find shortest cycle length; verify Moore bound lower bounds. (3) Attention mask injection: load Llama-3-8B-Instruct via HuggingFace, implement custom attention forward hook to apply static sparse attention masks without fine-tuning. (4) Inference and evaluation: run on RULER (CWE, NIAH, VT), LongBench (MQA), 2WikiMultiHopQA subsets; measure accuracy for multi-hop tasks, retrieval for Passkey tasks. Include baseline comparisons: sliding window (girth 4), random BigBird-style, full attention. (5) Analysis: compute Pearson correlation coefficient between mask girth and accuracy across all mask variants for multi-hop sub-tasks; stratify by task type (multi-hop vs. retrieval) to test hypothesis prediction that girth matters for multi-hop only. Output method_out.json with columns: {mask_type, construction_method, d_regular, girth_measured, task_id, task_type, accuracy, sequence_length, hop_count, baseline_comparison}. Include girth-accuracy scatter plots.\",\n          \"depends_on\": []\n        }\n      ],\n      \"expected_outcome\": \"After iteration 1 completes, the run will have: (1) RESEARCH artifact: comprehensive survey document covering LDPC code theory (Tanner graphs, belief propagation, girth-g guarantees for t iterations), PEG algorithm pseudocode and complexity analysis, algebraic projective-plane constructions, detailed comparisons of BigBird/Exphormer/SBM-Transformer/Routing Transformer, and benchmark evaluation protocols with exact metric definitions. (2) DATASET artifact: standardized, validated benchmark data covering RULER (CWE, NIAH, VT), LongBench (MQA), 2WikiMultiHopQA, and Passkey, with full and mini variants, conforming to unified JSON schema. (3) EXPERIMENT artifact: working Python codebase implementing three mask generation methods (random, PEG, projective plane), girth measurement via BFS, and inference-time mask injection on Llama-3-8B-Instruct, with quantitative results (method_out.json) showing girth values and accuracy scores across mask variants and benchmarks. Preliminary results will reveal whether high-girth masks show promise (positive girth-accuracy correlation on multi-hop tasks, flat correlation on retrieval tasks) or negative findings (non-monotone relationship, no girth effect). Either outcome will guide iteration 2: if promising, refine statistical rigor and test g ≥ 2L threshold; if negative, diagnose why and explore alternative hypotheses or method variations.\",\n      \"summary\": \"Build complete LDPC-sparse-attention experimental pipeline in iteration 1: (1) establish theoretical foundation with RESEARCH survey of LDPC theory, PEG, sparse attention baselines, and benchmarks; (2) prepare standardized RULER/LongBench/2WikiMultiHopQA/Passkey data with DATASET artifact; (3) implement mask generation (random, PEG, projective plane), girth measurement, and inference-time evaluation on Llama-3-8B-Instruct with EXPERIMENT artifact. All three run in parallel to establish feasibility and generate preliminary girth-accuracy correlations stratified by task type, providing the foundation for iteration 2's rigorous threshold testing and information redundancy analysis.\"\n    }\n  ]\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```

### [7] ASSISTANT · 2026-06-26 00:16:56 UTC

```
✅ **Strategy generation complete.**

I've written **one comprehensive strategy** to `.terminal_claude_agent_struct_out.json` that establishes the complete LDPC-sparse-attention experimental pipeline for iteration 1.

**Strategy summary:**
- **RESEARCH artifact:** Survey LDPC code theory (Tanner graphs, belief propagation, girth properties), PEG algorithm, projective plane constructions, and existing sparse attention methods (BigBird, Exphormer, etc.) + benchmark evaluation protocols.
- **DATASET artifact:** Standardize RULER, LongBench, 2WikiMultiHopQA, and Passkey benchmarks to unified JSON schema with task metadata, sequence lengths, and fold splits.
- **EXPERIMENT artifact:** Implement three mask generation methods (random d-regular, PEG greedy, projective plane algebraic construction), measure bipartite girth via BFS, apply masks to Llama-3-8B-Instruct at inference (no fine-tuning), evaluate on multi-hop and retrieval benchmarks, compute girth-accuracy correlations stratified by task type.

All three artifacts run **in parallel** (no inter-dependencies), producing the minimal viable prototype needed for iteration 1. Preliminary girth-accuracy results—whether positive (correlation > 0.7 on multi-hop, flat on retrieval) or negative—will guide iteration 2's deeper analysis of the g ≥ 2L threshold prediction and hidden-state redundancy diagnostics.
```
