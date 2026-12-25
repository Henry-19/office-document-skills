---
name: humanizer-anti-slop-writer
description: >-
  Rewrites AI-generated prose to strip synthetic LLM tells (banned buzzwords,
  mechanical triads, buried leads) while preserving strict factual accuracy. Use when
  rewriting AI-generated emails, reports, articles, scripts, or landing pages.
license: MIT
compatibility: Python (python-docx, openpyxl), Typst/XeLaTeX, PptxGenJS, LibreOffice
metadata:
  author: Henry
  version: "1.1.0"
  category: office-and-documents
allowed-tools: read_file write_file edit_file run_command
---

# Humanizer & Anti-Slop Writer (SKILL.md)

## Overview

Rewrites robotic, generic LLM prose into sharp, natural, direct human writing. Eliminates corporate puffery and buried answers without sacrificing factual precision or technical depth.

## When to Use

- **Use when:** When rewriting AI-generated emails, reports, articles, scripts, or landing pages.
- **NOT for:** Unrelated one-off queries that require no structured workflow.

## Core Process

### 1. Core Operating Philosophy (5 Laws of Human-Grade Writing)

1. **Answer First (Zero Buried Leads):** Put the core answer, verdict, or takeaway in sentence 1. Never open with throat-clearing ("In today's fast-paced digital landscape...", "It is important to note that...").
2. **Purge AI Vocabulary Tells:** Ban hollow LLM crutches (`delve`, `tapestry`, `landscape`, `testament`, `realm`, `foster`, `underscore`, `beacon`, `game-changer`, `seamlessly`, `leverage`, `robust`, `navigate`, `pivotal`). Replace them with plain, concrete verbs and nouns.
3. **Break Mechanical Rhythm:** Vary sentence length naturally (short punchy sentences mixed with measured explanations). Kill repetitive "Not only X, but also Y" parallelisms and compulsive rule-of-three lists.
4. **Evidence Over Adjectives:** Replace vague praise ("innovative", "cutting-edge", "significant") with concrete numbers, mechanisms, or examples.
5. **Preserve Strict Factual Fidelity:** Never invent statistics, soften legal/technical precision, or alter code/identifiers while humanizing tone.
- See `references/banned-vocabulary.md` for the full banned-word list and before/after examples.
- **Loop-Back Rule:** If Pass 4 (Read-Aloud & Precision Gate) flags factual drift or leftover AI tells, return to Pass 2 before finalizing.

---

### 2. Four-Pass Humanization Pipeline

```text
[Draft / AI-Generated Text]
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Pass 1: Lead Extraction & Fluff Amputation             │ ── Move key point to line 1; delete filler intros/outros
└────────────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Pass 2: AI-Tell Scrubbing                              │ ── Strip banned buzzwords, em-dash spam, hedging clichés
└────────────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Pass 3: Voice & Rhythm Calibration                     │ ── Vary cadence, active voice, match audience register
└────────────────────────────────────────────────────────┘
             │
             ▼
┌────────────────────────────────────────────────────────┐
│ Pass 4: Read-Aloud & Precision Gate                    │ ── Verify clarity, zero factual drift, scannable layout
└────────────────────────────────────────────────────────┘
```

---

### 3. AI-Slop Detection & Replacement Table

| AI Tell (Cut) | Human Replacement |
| :--- | :--- |
| "In today's rapidly evolving landscape..." | *(Delete completely; start with the actual fact.)* |
| "Let's delve into..." / "Let's unpack..." | "Here is how it works:" or dive straight into point 1. |
| "Serves as a testament to..." | "Proves..." / "Shows..." |
| "Not only does it X, it also Y." | "It does X and Y." |
| Excessive `—` em-dashes in every sentence | Use periods, commas, or parentheses; cap em-dashes at $\le 1$ per paragraph. |
| "In conclusion, by leveraging..." | End cleanly on the final concrete action or takeaway. |

---

### 4. Constraints & Guardrails

- **Match User Language & Register:** Preserve the target language (English, Vietnamese, etc.) and desired tone (executive brief, casual email, technical docs, creator script).
- **ADHD-Friendly Scannability:** Keep paragraphs $\le 3$ lines; bold only genuine decision anchors; never bury key numbers inside walls of text.
- **Git Policy:** Follow `references/shared/git-policy.md`.

## Common Rationalizations

| Excuse | Rebuttal |
| :--- | :--- |
| "Keep the intro paragraph for context." | Buried leads lose the reader; put the core verdict in sentence 1. |
| "One `leverage` or `robust` won't hurt." | AI tells cluster quickly; replace every banned word with a concrete verb or noun. |

## Red Flags

- Any banned AI buzzword (`delve`, `tapestry`, `leverage`, `robust`, `seamlessly`) remaining in output.
- Altered numbers, dates, citations, or code identifiers.

## Verification

- [ ] Done when all 5 items in `checklists/humanizer-audit.md` pass with zero factual drift.
- [ ] Scenarios in [eval-cases.md](references/eval-cases.md) pass RED -> GREEN checks.
