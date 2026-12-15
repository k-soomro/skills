# PDF Reading and Annotation Workflow

Extension to [SKILL.md](SKILL.md) for importing, converting, reconstructing, and discussing an academic PDF inside a paired marimo notebook. Follow [SKILL.md](SKILL.md) for `marimo-pair` connection, `note_cell` / `question_cell` / `explanation_cell` helpers, reactivity rules, and dialogue pedagogy.

## Runtime and Docling setup

1. **Hardware and runtime detection:** Prefer an Apple Silicon M2 MacBook Pro when available. Use Docling's MLX runtime on `macOS/arm64` if installed and supported; otherwise fall back to Docling's documented auto/Transformers runtime. Detect actual hardware, memory, and installed dependencies rather than assuming accelerator availability. Install missing dependencies only with user permission.
2. **Docling Granite VLM reference:** Before writing conversion code, check the current Docling Granite VLM example (https://docling-project.github.io/docling/_generated/examples/minimal_vlm_pipeline/) and model variants (https://docling-project.github.io/docling/_generated/examples/granite_docling_v2_500m/). Use `VlmConvertOptions.from_preset("granite_docling")` with `VlmPipeline` as a documented baseline (or an appropriate verified preset).
3. **Model weight cache:** Initial runs may need to download model weights; do not promise offline-first conversion until weights are cached locally.

## PDF upload inside marimo

- **Upload widget:** Create or reuse a small upload cell in the **same notebook** using `mo.ui.file(filetypes=[".pdf"], kind="area", label="Upload a paper")` (see https://docs.marimo.io/api/inputs/file/), which yields PDF bytes via `.contents()` after upload.
- **Gated processing cell:** Put conversion in a separate gated cell—for instance with `mo.ui.run_button`—so marimo's reactive execution does **not** re-run expensive VLM conversion whenever an input changes. Confirm before converting when necessary, and handle the empty-upload state gracefully.
- **Validation and local storage:** Validate the `.pdf` extension, file size, and PDF file signature (`%PDF-`) before writing. Save the uploaded bytes under a safe, unique filename inside a notebook-relative `papers/<paper-slug>/` subfolder—never use an unsanitised uploaded filename as a filesystem path, and avoid overwriting prior work.
- **Portability and persistence:** Keep a stable local path for the paired agent. Note that upload bytes held only in a UI widget are not necessarily persisted across notebook restarts; saving both the source PDF and derived Docling JSON, Markdown, and extracted images inside `papers/<paper-slug>/` keeps the notebook portable when moved with its companion `papers/` folder.

## Convert and reconstruct

1. **Local VLM conversion:** Run the **local Granite Docling VLM pipeline** against the saved PDF, not a hosted API. Convert to `DoclingDocument`, export structured JSON and Markdown into the paper's `papers/<paper-slug>/` subfolder, and retain image assets and provenance where available. Check what provenance fields the extractor actually populates; never invent page numbers or bounding-box metadata.
2. **Fidelity and uncertainty:** Preserve original text, headings, reading order, equations, figures, captions, and tables as faithfully as the converter allows. Flag complex mathematics, dense tables, figures, or uncertain OCR for manual verification against the original PDF. Never silently alter or "fix" an equation by guessing.
3. **Section-by-section reconstruction:** Reconstruct the paper across **multiple native marimo Markdown cells** wrapped in `note_cell` (see [SKILL.md](SKILL.md)), split by section or short coherent passage and kept in paper order. Do not dump the whole paper into a single cell. Render valid equations as LaTeX and figures with stable relative paths into `papers/<paper-slug>/`.
4. **Opening cell and identifiers:** Start with an opening `note_cell` containing the paper's title, available bibliographic metadata, a link to the saved PDF, and a clear note that the text was machine-extracted. Label each passage with its section, page, or element reference where supported. Keep reconstructed source passages immutable during dialogue—insert `question_cell` and `explanation_cell` cells beneath the relevant passage rather than rewriting it.
5. **No separate app infrastructure:** Do not build a separate PDF-import app, CLI, API service, SQLite store, or custom chat UI. Keep any helper code minimal and notebook-local unless the user explicitly asks to extract reusable modules.

## Citations and verification

- Cite only paper sections, equations, and page numbers verified directly from the PDF or Docling provenance.
- Keep the paper's claims, mathematical derivations, measured experimental outputs, and your own interpretations clearly separated.
- When reporting a PDF step, state which PDF was processed, any extraction uncertainties flagged for manual review, and the next small step.

## Worked example

User uploads `attention.pdf` through the marimo upload widget and asks in the CLI:

> "Reconstruct this paper, stop at the scaled dot-product attention section, and explain why we divide by $\sqrt{d_k}$."

Expected workflow:

1. Validate and save the uploaded bytes to `papers/attention/attention.pdf`, then run the gated local Granite Docling VLM conversion (using MLX on `macOS/arm64` if available, else auto/Transformers), writing JSON, Markdown, and image assets alongside it.
2. Add an opening `note_cell` with title, metadata, PDF link, and machine-extraction notice, followed by ordered `note_cell` passages up to and including the *Scaled Dot-Product Attention* section—stopping there as requested rather than converting or inserting later sections unasked.
3. Insert a `question_cell` immediately below that section preserving the user's question, followed by an `explanation_cell` deriving the variance scaling of $q \cdot k$ with verified equation and page references from the extracted text.
4. Offer a small reproducible Python cell to demonstrate the variance empirically, without running or adding unapproved steps ahead of the user.
