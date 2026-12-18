# AGENTS.md

LaTeX résumé with LLM-based tailoring. Setup, prerequisites, and commands (`build.sh`, `tailor.py`) are in `README.md`; this file covers only what the README doesn't.

## Working in the repo

- Run `build.sh` and `tailor.py` from the repo root: `build.sh` mounts the current directory into Docker.
- No tests, linter, or formatter are configured.
- ATS check after a build: `pdftotext output/<file>.pdf -`. The text must extract in reading order.

## Editing `yury_bely_cv.tex`

- A push to `main` publishes the PDF publicly on GitHub Pages (`.github/workflows/build.yml`; PRs only compile it). Keep the file submittable at all times.
- Never invent skills, experience, or metrics; write only what the candidate confirms.
- At most 2 pages, ATS-friendly; the rules are in `resume-requirements.md`. The PDF is currently exactly 2 pages, so additions need matching cuts.
- Escape `#` and `%` (`C\#`, `10\%`): a bare `%` silently drops the rest of its line.
- Section tags `% %%NAME_BEGIN%%` / `% %%NAME_END%%` must be alone on their line; any text after them hides them from the parser. SUMMARY and SKILLS are required, EXPERIENCE is optional, HEADER and EDUCATION are unused.
- Skills lines are parsed by shape: `\textbf{Category:} item, item\\[2pt]`. The 7 category names are hardcoded in `tailor/prompts.py`, so renaming or adding a category means updating `prompts.py` too.

## Editing the tailor

- Flow: `tailor.py` → `tailor/cli.py` → `tailor/tailorer.py::tailor_resume`. `tailor/latex_utils.py` finds sections by tag, `tailor/prompts.py` builds the prompt, the LLM returns JSON with keys `summary` and `skills`, and `replace_sections` swaps those two line ranges into a new file.
- `replace_sections` replaces bottom-up, so it relies on SKILLS coming after SUMMARY in the template.
- `_validate_skills` only logs warnings for skills missing from the original; tailored output still needs review.
- `prompts.py` also fixes the Summary as 2–3 sentences starting with `\noindent\color{graytext}\small`.
