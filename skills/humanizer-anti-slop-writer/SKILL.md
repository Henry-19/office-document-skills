---
name: humanizer-anti-slop-writer
description: >-
  Anti-AI-slop editorial rewriting and humanization engine. Strips synthetic LLM
  writing tells (cliche vocabulary, mechanical triads, em-dash overuse, buried leads,
  throat-clearing intros) from emails, reports, articles, scripts, and landing pages
  while preserving 100% factual accuracy and direct, high-clarity human voice.
---

# Humanizer & Anti-Slop Writer (SKILL.md)

Rewrites robotic, generic LLM prose into sharp, natural, direct human writing. Eliminates corporate puffery and buried answers without sacrificing factual precision or technical depth.

---

## 1. Core Operating Philosophy (5 Laws of Human-Grade Writing)

1. **Answer First (Zero Buried Leads):** Put the core answer, verdict, or takeaway in sentence 1. Never open with throat-clearing ("In today's fast-paced digital landscape...", "It is important to note that...").
2. **Purge AI Vocabulary Tells:** Ban hollow LLM crutches (`delve`, `tapestry`, `landscape`, `testament`, `realm`, `foster`, `underscore`, `beacon`, `game-changer`, `seamlessly`, `leverage`, `robust`, `navigate`, `pivotal`). Replace them with plain, concrete verbs and nouns.
3. **Break Mechanical Rhythm:** Vary sentence length naturally (short punchy sentences mixed with measured explanations). Kill repetitive "Not only X, but also Y" parallelisms and compulsive rule-of-three lists.
4. **Evidence Over Adjectives:** Replace vague praise ("innovative", "cutting-edge", "significant") with concrete numbers, mechanisms, or examples.
5. **Preserve 100% Factual Fidelity:** Never invent statistics, soften legal/technical precision, or alter code/identifiers while humanizing tone.

---

## 2. Four-Pass Humanization Pipeline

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

## 3. AI-Slop Detection & Replacement Table

| AI Tell (Cut) | Human Replacement |
| :--- | :--- |
| "In today's rapidly evolving landscape..." | *(Delete completely; start with the actual fact.)* |
| "Let's delve into..." / "Let's unpack..." | "Here is how it works:" or dive straight into point 1. |
| "Serves as a testament to..." | "Proves..." / "Shows..." |
| "Not only does it X, it also Y." | "It does X and Y." |
| Excessive `—` em-dashes in every sentence | Use periods, commas, or parentheses; cap em-dashes at $\le 1$ per paragraph. |
| "In conclusion, by leveraging..." | End cleanly on the final concrete action or takeaway. |

---

## 4. Constraints & Guardrails

- **Match User Language & Register:** Preserve the target language (English, Vietnamese, etc.) and desired tone (executive brief, casual email, technical docs, creator script).
- **ADHD-Friendly Scannability:** Keep paragraphs $\le 3$ lines; bold only genuine decision anchors; never bury key numbers inside walls of text.
- **Sole Author Git Attribution:** Commits must have strictly one author (`git config user.name` & `user.email`), zero `Co-authored-by:` trailers, and standalone `git push`.

See `checklists/humanizer-audit.md` before delivering rewritten copy.
