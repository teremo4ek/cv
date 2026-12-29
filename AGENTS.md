# AGENTS.md

LaTeX résumé with LLM-based tailoring. Setup, prerequisites, and commands (`build.sh`, `tailor.py`) are in `README.md`; this file covers only what the README doesn't.

## Working in the repo

- Run `build.sh` and `tailor.py` from the repo root: `build.sh` mounts the current directory into Docker.
- No tests, linter, or formatter are configured.
- ATS check after a build: `pdftotext output/<file>.pdf -`. The text must extract in reading order.

## Editing `yury_bely_cv.tex`

- A push to `main` publishes the PDF publicly on GitHub Pages (`.github/workflows/build.yml`; PRs only compile it). Keep the file submittable at all times.
- Never invent skills, experience, or metrics; write only what the candidate confirms.
- ATS-friendly; the rules are in `resume-requirements.md`, except its page limit: there is no maximum page count.
- Escape `#` and `%` (`C\#`, `10\%`): a bare `%` silently drops the rest of its line.
- Section tags `% %%NAME_BEGIN%%` / `% %%NAME_END%%` must be alone on their line; any text after them hides them from the parser. SUMMARY and SKILLS are required, EXPERIENCE is optional, HEADER and EDUCATION are unused.
- Skills lines are parsed by shape: `\textbf{Category:} item, item\\[2pt]`. The 7 category names are hardcoded in `tailor/prompts.py`, so renaming or adding a category means updating `prompts.py` too.
- `tailor.py` replaces everything between a section's tags, so SUMMARY holds only the 3 summary lines and SKILLS only the 7 `\textbf{Category:}` lines. `\heading{Technical Skills}` stays above `% %%SKILLS_BEGIN%%`.
- The Summary uses the normal body style: `\heading{Professional Summary}` directly above `% %%SUMMARY_BEGIN%%`, then 3 plain lines. Do not add `\small` or `\color` to it: ungrouped, they leak onto everything after and render the whole body 9pt gray.
- Page breaks are guarded by `\needspace` in `\heading` and `\roleentry`. Avoid `\newpage`: the length of the LLM-written Summary and Skills varies, so a hard break leaves an arbitrary gap.

## Editing the tailor

- Flow: `tailor.py` → `tailor/cli.py` → `tailor/tailorer.py::tailor_resume`. `tailor/latex_utils.py` finds sections by tag, `tailor/prompts.py` builds the prompt, the LLM returns JSON with keys `summary` and `skills`, and `replace_sections` swaps those two line ranges into a new file.
- `replace_sections` replaces bottom-up, so it relies on SKILLS coming after SUMMARY in the template.
- `_validate_skills` only logs warnings for items missing from the original; tailored output still needs review. Items come from `split_skill_items` in `latex_utils.py`: a comma inside parentheses is not a separator.
- `_fix_latex` repairs the usual line-break mistakes in the model's answer (one backslash before a newline or a word, `\[2pt]`). Known quirk: a correct `\\` immediately followed by an uppercase word is treated as a mistake too; the output then has one backslash too many, but renders the same.
- `prompts.py` also fixes the Summary as exactly 3 lines separated by `\\`, the first starting with the `\textbf{...}` role title copied verbatim from the current Summary. The model returns plain text only: no `\noindent`, `\color`, `\small` or `\heading`.
- `_parse_llm_response` doubles single backslashes (`\&`, `\textbf`, `\noindent`) before `json.loads`, because the model may write LaTeX that way.
