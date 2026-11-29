# Office Document Intelligence

> A production-grade Agent Skill and AI Web instruction set for processing, analyzing, summarizing, and generating office documents (PDF, Word, Excel) with extreme token efficiency, executive-grade communication discipline, and zero-hallucination citation fidelity.

[![GitHub Stars](https://img.shields.io/github/stars/Henry-19/office-doc-intelligence?style=for-the-badge&logo=github)](https://github.com/Henry-19/office-doc-intelligence)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![skills.sh](https://img.shields.io/badge/skills.sh-Compatible-0a0a0a.svg?style=for-the-badge)](https://skills.sh)

## ⚡ Quick Install

```bash
npx skills add Henry-19/office-doc-intelligence -g
```

---

## Synthesis Provenance (Meta-Skill Synthesizer Stage 2)

This skill was forged by the **Meta-Skill Synthesizer** pipeline, synthesizing and evolving patterns from leading community implementations:

| Source / Pattern | Core Strength Extracted | Inherent Limitation Identified | Synthesized Mitigation in This Skill |
| :--- | :--- | :--- | :--- |
| **`office-document-processor`** (community SKILL.md pattern) | Structured PDF/Word processing phases; script-based extraction helpers (pdfplumber, python-docx) | Requires local Python runtime; no guidance for AI Web (Claude/Gemini chat); no token optimization | Designed as a **runtime-agnostic** skill: works identically on AI agents (Antigravity, Claude Code) AND on AI Web chat interfaces (Claude Projects, Gemini, ChatGPT) without scripts. |
| **Claude Project Instructions** (BLUF executive pattern) | Excellent BLUF (Bottom Line Up Front) framework; XML-tagged structural boundaries; eliminates conversational filler | Only covers output formatting; ignores input token optimization (how to feed documents efficiently); no document-type-specific handling | Added comprehensive **Input Token Discipline** (Section-Target Strategy, Delimiter Compression) alongside output BLUF framework. Added document-type protocols for PDF, Word, Excel, and legal contracts. |
| **`pdf-markdown-summary`** (wangminle) | Strong PDF-to-Markdown conversion pipeline; figure/table-aware extraction | Monolithic design; no structured output schema; no handling for scanned/image PDFs; heavy token footprint | Integrated OCR detection alerts, structured table extraction protocols, and schema-first spreadsheet analysis. Compressed into modular < 200 line `SKILL.md`. |
| **`executive-assistant-skills`** (mgonto) | Meeting prep, executive digest, action-item extraction workflows | Heavily dependent on external MCP tools (Todoist, Gmail); not portable as standalone document skill | Extracted the **executive communication discipline** (BLUF, Risk/Gap flagging, Action Items with owners/deadlines) as a universal output framework independent of external tools. |

---

## Directory Structure

```text
office-doc-intelligence/
├── SKILL.md                                # Agent runtime instructions & token optimization rules
├── README.md                               # Architecture overview, provenance & usage guide
├── references/
│   ├── document-type-protocols.md          # Deep-dive handling rules for PDF, DOCX, XLSX, legal docs
│   └── token-budget-strategies.md          # Advanced token conservation patterns for chat & API
└── checklists/
    └── document-analysis-preflight.md      # Pre-analysis quality checklist
```

---

## Core Capabilities

### 1. BLUF Executive Communication Framework
Every response begins with the bottom-line conclusion, followed by structured key findings, risks, and actionable next steps. Zero conversational filler.

### 2. Extreme Token Optimization (Input + Output)
- **Input Side:** Section-target strategy for long documents; delimiter compression; pre-filtering boilerplate.
- **Output Side:** Tables over prose; deduplication mandate; atomic precision for numbers/dates; explicit null handling.

### 3. Document-Type Specialist Protocols
- **PDF:** Text vs. scanned detection; multi-column layout handling; table structure preservation.
- **Word (.docx):** Heading hierarchy preservation; track changes summarization; professional generation defaults.
- **Excel (.xlsx):** Schema-first analysis; formula preservation; statistical summaries on demand.
- **Contracts & Legal:** Verbatim clause extraction; obligation/deadline tracking; risk-level classification.

### 4. Chat Session Token Budget Management
Strategies specifically designed for AI Web interfaces (Claude, Gemini, ChatGPT) where token budgets are limited: front-loading critical questions, incremental refinement, context reset awareness.

---

## Usage

### For Antigravity / Claude Code / AI Agents
```bash
# Install as a global skill:
cp -r office-doc-intelligence ~/.gemini/config/skills/
# Or workspace-specific:
cp -r office-doc-intelligence .agents/skills/
```

### For Claude Web (Projects)
Copy the content of `SKILL.md` sections 1–6 directly into your **Claude Project Instructions**. The skill is designed to function without any external scripts or tools — pure instruction-driven optimization.

### For ChatGPT / Gemini Web
Paste sections 1–4 of `SKILL.md` into the **Custom Instructions** or **System Prompt** field. The BLUF framework and token rules apply universally across all LLM chat interfaces.

---

## Git Commit & Sole Author Policy

- **Sole Author Integrity:** All commits record exactly one author.
- **No Co-Authors:** `Co-authored-by:` trailers are strictly prohibited.

---

## License

MIT License. Free for use in commercial, enterprise, and open-source projects.
