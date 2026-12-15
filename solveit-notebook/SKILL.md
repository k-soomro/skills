---
name: solveit-notebook
description: Use when collaborating with a user in a locally running marimo notebook for interactive Q&A, concept explanations, iterative problem-solving, small code experiments, note-taking, or reading and annotating PDFs in a SolveIt-style dialogue.
---
# SolveIt Notebook

Replicate the SolveIt experience inside a live, locally running marimo notebook: dialogue-driven learning, concept explanations, iterative exploration, runnable experiments, and optional source-material reading (such as PDFs). This is an **agent workflow**, not a standalone application. The user talks to the coding agent in its normal CLI; the agent edits the live notebook via `marimo-pair`. No custom chat widget, server, database, or agent API is required.

## Prerequisites and connection

- **REQUIRED SUB-SKILL:** Use `marimo-pair`. If absent, consult https://docs.marimo.io/guides/generate_with_ai/marimo_pair/ for installation and pairing instructions. Connect to an existing running notebook if possible; otherwise start one locally and pair. Verify connection before claiming edits.
- Prefer the coding agent's officially supported subscription login. Do not extract session tokens or credentials, and do not assume all subscriptions cover agent access.
- Prefer `marimo-pair`'s supported live editing methods for adding and reordering cells. If modifying the notebook file on disk instead, follow marimo's documented notebook format and watch/reload guidance; verify the notebook remains valid and cells render in order.
- Keep helper code minimal and notebook-local unless the user explicitly asks to extract reusable modules.

## Notebook structure and visual convention

Keep the notebook as the durable, self-contained learning record — do not rely on terminal chat history. Include these minimal card helpers in an early `@app.cell(hide_code=True)` cell so Markdown cells follow SolveIt's visual convention while executable Python cells keep marimo's native styling:

```python
import marimo as mo

def _card_style(border_color: str, bg_color: str, *, depth: int = 0, align_right: bool = False):
    indent = f"{depth * 1.5}rem"
    width = "95%" if depth == 0 else f"calc(95% - {indent})"
    return {
        "border-left": f"5px solid {border_color}",
        "background-color": bg_color,
        "padding": "0.75rem 1rem",
        "border-radius": "0 0.5rem 0.5rem 0",
        "width": width,
        "margin-left": "auto" if align_right else indent,
    }

def note_cell(body: str, *, depth: int = 0):
    return mo.md(body.strip()).style(_card_style("#2ecc71", "rgba(46, 204, 113, 0.06)", depth=depth))

def question_cell(body: str, *, depth: int = 0):
    return mo.md(f"**Question**\n\n{body.strip()}").style(_card_style("#8b5cf6", "rgba(139, 92, 246, 0.07)", depth=depth))

def explanation_cell(body: str, *, depth: int = 0):
    return mo.md(f"**Explanation**\n\n{body.strip()}").style(_card_style("#f59e0b", "rgba(245, 158, 11, 0.06)", depth=depth, align_right=True))
```

| Helper | Visual cue | Use for |
|---|---|---|
| `note_cell(body, *, depth=0)` | Green left border, flush left | Notes, summaries, definitions, or imported source passages |
| `question_cell(body, *, depth=0)` | Violet left border, flush left | User questions and prompts (preserve the user's wording) |
| `explanation_cell(body, *, depth=0)` | Amber left border, right-aligned (`card-out`) | Agent explanations and responses |

- Use `depth` (`depth=1, 2, ...`) to visually nest follow-up Q&A turns or side threads beneath a parent note or earlier question.
- Use `r"""..."""` raw strings when bodies contain LaTeX backslashes.

## Dialogue, pedagogy, and code cells

- **Placement:** When the user asks a question in the CLI, identify the relevant cell or section (ask if ambiguous). Insert a `question_cell` immediately below it (or at the current point in the notebook), followed by an `explanation_cell`. Place follow-ups directly after the prior Q&A sequence at an incremented `depth`.
- **Immutability of user/source text:** Treat user notes and imported passages as immutable during normal dialogue — append annotations or Q&A cells rather than rewriting existing text unless the user asks for an edit.
- **Small, steerable steps:** Stop after each meaningful step so the user can steer, ask follow-ups, or request deeper detail. Do not race ahead through a whole topic or document unasked.
- **Adapt depth and mode:**
  - *Learning / exploratory (default):* Build understanding progressively — intuition, analogy or small concrete example, mathematical derivation, and executable Python when useful (not all at once automatically).
  - *Concise:* When the user asks for brevity, give crisp, direct answers without fluff.
- **Voice and epistemic rigour:** Write in British English. Clearly separate verified facts/citations, mathematical derivations, measured code outputs, and interpretations. Never invent sources or results. Do not add disclaimers about missing PDFs during general Q&A sessions.
- **Executable experiments:** When illustrating an idea or testing a hypothesis, add one minimal, reproducible Python cell close to the relevant discussion and explain its expected behaviour before running. Respect marimo's reactive DAG: avoid reusing global variable names across cells, hidden state, or unguarded side effects.
- **Guardrails:** Do not run destructive code, access external services, install packages, or substantially modify existing cells without approval. Save changes and verify the notebook reopens cleanly.

## Reading PDFs and papers (optional use case)

Importing and studying an academic PDF is one optional use case of this notebook, not a requirement. When the user wants to upload, convert, reconstruct, or annotate a PDF inside the notebook, read and follow `pdf-workflow.md` in this skill directory for the local Granite Docling VLM pipeline, gated `mo.ui.file` upload pattern, section-by-section reconstruction, and provenance rules.

## Report after each turn

Briefly state which notebook cells were added or edited, what code execution or conversion actually succeeded, any uncertainties or blockers, and the suggested next small step. If pairing, execution, or rendering fails, identify the blocker rather than claiming success.
