# Complementarism

This project is a Quarto wiki for notes, essays, and news about complementarism.

## Scope and structure

- Keep `index.qmd` as the landing page, titled "what is complementarism?", with links to the essays and news sections.
- In `_quarto.yml`, render the landing page and the Quarto pages under `essays/` and `news/`. Give entries a title and description, and include a date on news items.
- Put figures or supporting documents in `Attachments/` when needed.
- Clearly distinguish placeholders, assumptions, and verified findings. Do not invent facts or citations.

## Authoring and checks

- Use `awk` for text replacement and not Python scripts.
- Use Markdown and Quarto conventions. Read `skills/quarto-authoring/SKILL.md` and the relevant reference files for Quarto tasks.
- Use stable section, equation, table, and figure labels for cross-references.
- Separate multiplied variables or factors with `\,` in LaTeX equations, for example `$w_{12}\,w_{21}$`.
- Preserve the dark theme and table of contents unless asked otherwise.
- After changing page content, configuration, styles, or referenced resources, run `quarto render` from the repository root and check the rendered pages in `_site/`, including navigation and cross-references.
- Keep generated output and local environments out of Git.

## Attachments

- Read `skills/image-attachments/SKILL.md` when adding attachments.
- Copy attachments into `Attachments/` with names like `YYYYMMDD[-HHMMSS]-original-filename.ext`; never overwrite existing files.
- `temp/` is an ignored staging directory. Do not delete source files after copying them.
