# Token Budget Strategies for Document Intelligence

Advanced token conservation patterns for both AI Web chat interfaces and AI agent pipelines.

---

## 1. Input Token Optimization Techniques

### 1.1 The Section-Target Strategy (For Long Documents)
Never paste an entire 50+ page document into a single prompt. Use a two-pass approach:

```text
Pass 1 (Low Token Cost):
  "Here is the Table of Contents of a 75-page contract.
   Which sections are most relevant to [my question]?"
  → AI identifies: Sections 4, 7, 12

Pass 2 (Targeted Extraction):
  "Here is the full text of Sections 4, 7, and 12.
   [Specific analytical question]"
  → AI analyzes only relevant content
```

**Token Savings:** Typically reduces input tokens by 60%–80% compared to full-document pasting.

### 1.2 Delimiter Compression
Replace verbose natural-language introductions with compact structural tags:

| Wasteful (High Token Cost) | Optimized (Low Token Cost) |
| :--- | :--- |
| "Below is the full text of the quarterly financial report that our CFO sent to the board last Tuesday. I would like you to carefully read through it and then provide me with a summary." | `<doc title="Q3 Financial Report">` ... `</doc>` `<q>Summarize key metrics and risks.</q>` |

**Token Savings:** 30–50 tokens saved per document submission.

### 1.3 Pre-Filtering Boilerplate
Before pasting document text, manually or programmatically strip:
- Repeated headers/footers on every page
- Page numbers and watermarks
- Standardized legal disclaimers that appear on every page
- Table of Contents (if you are pasting the full text anyway)

---

## 2. Output Token Optimization Techniques

### 2.1 The Information Density Hierarchy
Force the AI to use the highest-density format appropriate for the content:

```text
Priority 1: Structured Table     → Comparative data, multi-entity metrics
Priority 2: Bullet Points        → Sequential findings, action items
Priority 3: Key-Value Pairs      → Single-entity attribute extraction
Priority 4: Concise Prose        → Narrative summaries (3 sentences max per section)
Priority 5: Full Paragraphs      → Only when explicitly requested for formal reports
```

### 2.2 The "Rule of 3" Compression
For any summarization task, default to exactly 3 core takeaways unless the user specifies otherwise. This prevents the common LLM failure mode of generating 8–12 redundant bullet points that dilute signal.

### 2.3 Deduplication Across Multi-Document Analysis
When analyzing 2+ documents simultaneously:
- Consolidate overlapping findings into a single unified insight.
- Use a comparison table rather than separate summaries for each document.
- Explicitly note contradictions between documents.

---

## 3. Chat Session Lifecycle Management

### 3.1 Front-Loading Strategy
Ask the most critical analytical questions first, while the full document context is freshly loaded. Save follow-up formatting or clarification questions for later turns.

### 3.2 Context Checkpoint Pattern
When a conversation approaches token limits (typically signaled by degraded response quality):

```text
User: "Before we run out of context, please compile a compact reference
       summary of everything we have analyzed so far. Format it as a
       structured block I can paste into a fresh session."

AI: [Produces compressed checkpoint block]

--- New Session ---

User: "<context>[Paste checkpoint block]</context>
       Continue analysis from where we left off. Next question: ..."
```

### 3.3 Anti-Echo Discipline
- Never ask the AI to repeat or rephrase a previous answer — scroll up instead.
- Never ask "Can you elaborate on what you said about X?" — instead ask a specific follow-up question targeting the gap.
- Each message should advance the analysis, never circle back.

---

## 4. API-Specific Optimizations (For Developers)

### 4.1 Prompt Caching
Keep the system prompt (SKILL.md content) completely static across API calls to leverage provider-side prompt caching (reduces input token costs by up to 90%).

### 4.2 Structured Output Enforcement
Use native provider features for JSON extraction:
- **OpenAI:** `response_format: { type: "json_schema", json_schema: {...} }`
- **Anthropic:** Tool-use mode with Pydantic schema validation
- **Open-Source:** Outlines / XGrammar constrained decoding

### 4.3 Model Tier Routing
| Task Complexity | Recommended Tier | Rationale |
| :--- | :--- | :--- |
| Simple extraction (dates, names, amounts) | Flash / Mini | High throughput, low cost |
| Multi-document comparison, reasoning | Pro / Sonnet | Superior contextual reasoning |
| Legal clause risk analysis | Pro / Opus | Highest fidelity for high-stakes content |
