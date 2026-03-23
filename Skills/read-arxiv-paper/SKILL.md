---
name: read-arxiv-paper
description: "Use this skill to search, collect, and deeply read arXiv papers for a given research direction. Supports two modes: (1) given a research direction/topic, search for relevant papers, collect arXiv links, then download and summarize each; (2) given a specific arXiv URL, directly download and summarize that single paper."
---

You will receive one of two types of input:

- **Mode A (Direction):** A research direction or topic description, e.g. "AI-assisted semi-structured interview systems" or "cross-disciplinary communication support tools in HCI"
- **Mode B (Single URL):** A specific arXiv URL, e.g. `https://arxiv.org/abs/2602.06396`

---

## Mode A: Research Direction → Search → Collect → Read → Summarize

### Step 1: Understand the project context

Read the current project's `CLAUDE.md` and/or `README.md` to understand what this project does, its architecture, core concepts, and goals. This context will be used later when writing the "Relevance to Our Project" section of each summary. Do NOT hardcode any project-specific details in this skill — always derive them dynamically from the project files.

### Step 2: Search for papers

Use WebSearch to find relevant arXiv papers for the given research direction. Run multiple search queries with varied keywords to maximize coverage. For example:

- The user's exact topic in English
- Synonyms and related terms
- Specific venue filters (CHI, CSCW, ACL, UIST, etc.)
- "arxiv" as a keyword to prioritize arXiv-hosted results

**Goal:** Collect **5-15 arXiv links** that are highly relevant. For each found paper, record:
- Title
- arXiv ID (e.g., `2602.06396`)
- A one-line relevance note

### Step 3: Present the list to the user

Before downloading, present the collected paper list to the user and ask for confirmation. The user may:
- Approve all
- Remove some
- Add additional arXiv links

### Step 4: For each approved paper, execute Mode B (below)

Process papers in parallel where possible (use Agent tool with multiple subagents). Each paper gets its own summary file.

### Step 5: Generate overview file

After all papers are processed, create/update `./related-papers/overview.md` with:

```markdown
# Related Work Overview

## Project Context
[Brief description derived from reading the project's CLAUDE.md / README.md]

## Paper Index

### [Category 1 Name]
| # | Tag | Title | arXiv | One-Line Summary | Relevance to Our Project |
|---|-----|-------|-------|-------------------|--------------------------|
| 1 | {tag} | {title} | {arxiv_id} | {one-line summary} | {one-line relevance} |

### [Category 2 Name]
...

## BibTeX Collection

All BibTeX entries for the papers above, consolidated for easy copy-paste into the project's `.bib` file:

\`\`\`bibtex
{All BibTeX entries concatenated here, one per paper, fetched from Google Scholar via WebSearch}
\`\`\`
```

---

## Mode B: Single arXiv Paper → Download → Read → Summarize

### Part 1: Normalize the URL

Extract the arXiv ID and construct the source URL:

```
https://arxiv.org/abs/2601.07372  →  arXiv ID: 2601.07372
https://arxiv.org/src/2601.07372  ←  source download URL (primary)
https://arxiv.org/html/2601.07372 ←  HTML version URL (fallback)
```

### Part 2: Download the paper source

**Primary method — LaTeX source:**

```bash
mkdir -p .cache/arxiv/{arxiv_id}
curl -L -o .cache/arxiv/{arxiv_id}/source.tar.gz https://arxiv.org/src/{arxiv_id}
```

If the file already exists, skip the download.

**Fallback — HTML version:** If the LaTeX source download fails (404, empty file, or unpacking errors), fall back to fetching the HTML rendered version:

```
https://arxiv.org/html/{arxiv_id}
```

Use WebFetch to retrieve the HTML content. This is less precise than LaTeX but still provides the full paper text in an AI-friendly format.

### Part 3: Unpack (LaTeX path only)

```bash
cd .cache/arxiv/{arxiv_id} && tar -xzf source.tar.gz
```

If tar fails (some papers use plain TeX without compression), try:
```bash
file source.tar.gz  # check actual file type
```
It might be a single .tex file renamed as .tar.gz — handle accordingly.

### Part 4: Locate the entrypoint (LaTeX path only)

Look for the main LaTeX file. Common patterns:
1. `main.tex`
2. `paper.tex`
3. A `.tex` file containing `\begin{document}`
4. The only `.tex` file in the directory

### Part 5: Read the paper

**LaTeX path:** Read the entrypoint file, then recursively follow `\input{}` and `\include{}` commands to read all relevant `.tex` files.

**HTML path:** Read the fetched HTML content directly.

In both cases, read the **full paper content** including:
- Abstract
- Introduction
- Related Work
- Method / Approach
- Experiments / Evaluation
- Discussion / Conclusion
- **BibTeX citation** — after reading the paper, use WebSearch to search Google Scholar for this paper's title (query: `"{exact paper title}" site:scholar.google.com`) and extract its BibTeX citation entry. This BibTeX is for the user to cite THIS paper in their own project's bibliography.

### Part 6: Generate summary

Create a markdown summary at `./related-papers/summary_{tag}.md` where `{tag}` is a short descriptive slug (e.g., `interflow_interview_ai`, `jargon_identification`). Make sure the tag doesn't collide with existing files.

The summary format (bilingual parallel bullet style):

```markdown
# {Paper Title}

- **Authors:** {authors}
- **Venue:** {venue and year}
- **arXiv:** {arxiv_id}
- **Link:** https://arxiv.org/abs/{arxiv_id}

## TL;DR（EN + 中文）
- EN: {2-3 sentence summary of the paper's core contribution}
- 中文: {对应中文总结，保留关键 technical terms 原文不翻译}

## Motivation（EN + 中文）
- EN: {What problem does this paper address? Why is it important?}
- 中文: {对应中文动机说明，保留关键 technical terms 原文不翻译}

## Method Overview（EN + 中文）
- EN: {End-to-end pipeline in 1 concise paragraph: inputs, key intermediate representations, outputs.}
- 中文: {对应中文概览，保留关键 technical terms 原文不翻译}

## Method Details by Module（EN + 中文）
{For each major module, include all items below. For each item, write one EN bullet and one 中文 bullet:
- Why this module exists (motivation)
- Inputs and outputs (data/tokens/features)
- Core mechanism (how it works)
- Design rationale (why this design over alternatives)
- Difference vs. baseline/prior work
- Evidence anchor (Sec./Fig./Table references)}

## Configuration and Training/Inference Details
{Keep concrete settings whenever reported:
- Backbone/encoder-decoder setup, token design, key dimensions
- Losses/objectives and balancing coefficients
- Training setup (hardware, steps, batch size, horizons/window)
- Inference setup (history length, latency settings, view settings)
- If not reported, explicitly state: "Not reported in paper"}

## Principles and Design Rationale（EN + 中文）
{Explain mechanism-level principles behind key choices (e.g., injection position, parallel reasoning, efficiency-vs-accuracy trade-offs), with evidence anchors. For each principle, provide EN and 中文 bullets.}

## Key Findings（EN + 中文）
{Main results, evaluations, and practical implications — bullet points with concrete numbers when available. Each key finding must have EN and 中文 bullets.}

## Ablation Experiments（EN + 中文）
{Must include:
- Ablation Goal (what is being validated)
- Ablation Settings (benchmarks/metrics/control variables)
- Ablation Variants (what changes per variant)
- Main Results (direction and magnitude of changes, if available)
- Conclusions from Ablation (which components are necessary and why)

Also provide a compact variant summary list:
- Variant name
- Change introduced
- Metric impact
- One-line takeaway

Write each ablation item as EN bullet + 中文 bullet pair.
}

## Limitations and Failure Cases（EN + 中文）
{Summarize limitations/failure modes if the paper reports them; otherwise write: "Not reported in paper". Provide EN and 中文 bullets.}

## Relevance to Our Project（EN + 中文）
{Read the project's CLAUDE.md / README.md to understand the current project context, then analyze:
- What can we learn from or cite from this paper?
- How does our approach differ or extend their work?
- Which specific components or concepts in our project does this relate to?
- Any design implications for our system?}

For each analysis point, provide EN and 中文 bullets.

## Key Citable Points（EN + 中文）
{Specific claims, findings, or framings from this paper that we could cite in our related work section — with section/page references where possible. Provide EN and 中文 bullets for each point.}

## BibTeX
{The BibTeX citation entry for THIS paper, fetched from Google Scholar via WebSearch. The user will copy this directly into their project's .bib file to cite this paper.}

\`\`\`bibtex
{paste the exact BibTeX entry from Google Scholar here — entry type may be @inproceedings, @article, @misc, @book, etc. depending on the paper}
\`\`\`
```

### Part 7: Pre-delivery quality checklist (mandatory)

Before returning the summary, verify all checks:

- Method section contains at least 3 concrete technical details (not only high-level concepts).
- Every major module has a mechanism explanation and at least one evidence anchor (Sec./Fig./Table where possible).
- Ablation section includes all three elements: variant, result, conclusion.
- At least two evidence anchors appear in the whole summary.
- No unsupported speculation: any missing item is explicitly marked as "Not reported in paper".
- Bilingual formatting is consistent: each required bilingual section uses EN + 中文 bullet pairs under one unified heading.
