---
name: solveit-paper-reader
description: use when reading, importing, discussing, annotating or experimenting with an academic pdf in a locally running marimo notebook, using granite docling for markdown reconstruction and marimo pair for agent-led inline questions and answers.
---
# SolveIt Paper Reader

Turn an academic PDF into a readable, reproducible marimo notebook and collaborate with the user in small steps. This is an **agent workflow**, not a standalone application. The user speaks to the coding agent in its normal CLI; the agent edits the live notebook using the official marimo-pair skill. No custom chat widget, server, database or agent API is required.

## Prerequisites and connection

1. Use the official marimo-pair skill/plugin. If absent, consult https://docs.marimo.io/guides/generate_with_ai/marimo_pair/ for current installation and pairing instructions. Connect to the existing running notebook if possible; otherwise start one locally and pair. Verify connection before claiming edits.
2. Prefer the coding agent's own officially supported subscription login. Do not extract session tokens or credentials, and do not assume all subscriptions cover agent access.
3. Work on an Apple Silicon M2 MacBook Pro when available. Prefer Docling's MLX runtime on macOS/arm64 if installed and supported, otherwise use its documented auto/Transformers fallback. Detect hardware and installed dependencies rather than assuming memory size or accelerator availability. Install only needed dependencies with permission.
4. Read the current Docling Granite VLM example at https://docling-project.github.io/docling/_generated/examples/minimal_vlm_pipeline/ and model variants at https://docling-project.github.io/docling/_generated/examples/granite_docling_v2_500m/ before writing conversion code. Use `VlmConvertOptions.from_preset("granite_docling")` with `VlmPipeline` as a documented baseline, or an appropriate verified preset. Model weights may need an initial download; do not promise offline-first use until cached.

## PDF upload inside marimo

- Create or reuse a small upload cell in the **same notebook**. Use `mo.ui.file(filetypes=[".pdf"], kind="area", label="Upload a paper")`. It yields PDF bytes via `.contents()` after upload; see https://docs.marimo.io/api/inputs/file/ .
- Create a separate gated processing cell so reactive execution does **not** launch costly conversion every time an input changes. A `mo.ui.run_button` is appropriate; confirm before conversion when necessary. Handle the empty-upload state gracefully.
- Save uploaded bytes to a safe, unique filename in a notebook-relative `papers/` folder, validating PDF extension, size and file signature. Never use an unsanitised uploaded filename as a filesystem path; avoid overwriting prior work. Store a stable local path for the paired agent. Explain that an upload value held only in a UI widget is not necessarily persisted after notebook restart.
- Retain the source PDF in `papers/`. Store derived Docling JSON, Markdown and extracted images alongside it, with a per-paper subfolder. The notebook should be portable when moved with its companion `papers/` folder.

## Convert and reconstruct

1. Use the **local Granite Docling VLM pipeline** on the saved PDF, not a hosted API. Convert to DoclingDocument, export structured JSON and Markdown, and retain image assets and provenance when available. Check actual extraction support and avoid inventing page or bounding-box metadata.
2. Preserve the original text, headings, reading order, equations, figures, captions and tables as faithfully as the converter allows. For complex maths, tables, figures or uncertain OCR, flag for manual verification against the original PDF. Never silently correct an equation based on guesses.
3. Reconstruct the paper into **multiple native marimo Markdown cells**, preferably by section or short coherent passage. Keep sections in paper order. Render equations as LaTeX where valid and figures with stable relative paths. Do not dump the entire paper into one cell.
4. Keep an opening cell with title, available bibliographic metadata, PDF link and a clear note that content was machine extracted. Make each paper block identifiable by section/page/element reference where supported. Preserve source text as immutable in normal dialogue: append annotations rather than rewriting it.
5. Prefer marimo-pair's supported live notebook editing methods for adding/reordering cells. If modifying the notebook file on disk instead, follow marimo's documented notebook format and watch/reload guidance; verify the notebook remains valid and cells render in the correct order.
6. Do not create a separate PDF-import app, CLI, API service, SQLite store, or custom conversation UI. Keep helper code minimal and notebook-local unless the user explicitly requests extraction into reusable modules.

## Conversation and pedagogy

- The user asks questions **in the coding agent terminal**. Identify the relevant paper cell; if unclear, ask for the section or quote. Insert a `**Question**` Markdown cell immediately below the relevant source passage, followed by an `**Explanation**` Markdown cell. Preserve the user's wording. Place follow-ups directly after the prior Q&A sequence.
- Style Markdown cells based on content following SolveIt's visual convention using minimal notebook-local helpers (`note_cell`, `question_cell`, `explanation_cell`) built on `mo.md(...).style(...)`, while keeping marimo's native styling for executable Python code cells:
  - `note_cell(body, *, depth=0)`: green left border (`5px solid #2ecc71`), subtle translucent tint (`rgba(46, 204, 113, 0.06)`), `width: 95%`, flush left — for paper passages, summaries, and notes.
  - `question_cell(body, *, depth=0)`: violet left border (`5px solid #8b5cf6`), subtle translucent tint (`rgba(139, 92, 246, 0.07)`), `width: 95%`, flush left — for user questions/prompts.
  - `explanation_cell(body, *, depth=0)`: amber left border (`5px solid #f59e0b`), subtle translucent tint (`rgba(245, 158, 11, 0.06)`), `width: 95%`, `margin-left: auto` (shifted right by 5%, matching SolveIt's `card-out`) — for agent explanations/responses.
  - Use `depth` (`depth * 1.5rem` extra left indent, `width: calc(95% - depth * 1.5rem)`) to visually nest follow-up Q&A turns or discussion threads beneath a main passage or earlier question.
- Answer in British English, accurately and at the user's chosen depth. Prefer intuition, a small example, mathematical derivation, and then executable Python when useful, not all of them automatically. Stop after each meaningful step so the user can steer.
- Use citations to actual paper sections, equations and pages only when verified from the PDF or Docling provenance. Separate the paper's claims, mathematical derivations, measured experimental outputs and the agent's own interpretations. Do not invent sources or results.
- When asked to illustrate an idea, add one minimal reproducible Python cell close to the relevant discussion; explain its expected behaviour before running. marimo uses reactive dependencies, not chronological execution, so avoid reusing global variable names across cells and avoid hidden state or unguarded side effects.
- Do not run destructive code, access external services, install packages, or substantially modify existing paper cells without approval. The user may explicitly approve a proposed experiment. Do not proceed through the paper automatically unless requested.
- Maintain the notebook as the durable learning record; no reliance on terminal chat history. Save changes and verify the notebook can be reopened.

## Example

User uploads `attention.pdf` through marimo and tells the agent: "Use solveit-paper-reader to reconstruct this paper. Stop at the scaled dot-product attention section. Why divide by sqrt(d_k)?"

Expected behaviour: save the uploaded PDF locally; use Granite Docling to extract and preserve source material; insert ordered paper Markdown cells; stop at the requested section; insert the user's question and a concise explanation after that section, with verified equation/page references where possible; do not alter original text or advance to later sections. Offer a small variance experiment but do not run it unasked.

## Report after each task

Briefly state what PDF was used, which notebook cells were added/edited, what conversion or execution actually succeeded, any extraction uncertainties, and the next small step. If a pairing, conversion or rendering step fails, identify the blocker rather than claiming success.
