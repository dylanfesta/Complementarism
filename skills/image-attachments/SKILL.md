---
name: image-attachments
description: Add figures or supporting documents to a Quarto wiki page using timestamped filenames.
metadata:
  author: Dylan Festa
  version: "1.1"
license: MIT
---

# Attachments for the Complementarism wiki

Adapted from the source template's image-attachments skill.

## Workflow

1. Identify the requested source file, usually in the repository's `temp/` directory. If the intended file is ambiguous, ask which one to use.
2. Copy it into this repository's `Attachments/` directory using `YYYYMMDD-HHMMSS-original-filename.ext` with the current local date and time. Preserve the original filename, avoid collisions, and leave the source unchanged.
3. If the repository tracks attachments with Git LFS, confirm the applicable rule in `.gitattributes`.
4. Add the attachment to the relevant Quarto page. Use a path relative to that page and enable lightbox in its front matter if needed.
5. Run `quarto render` from the repository root and verify the link or figure on the corresponding page in `_site/`.

## Figures

Use a caption, a unique label, and meaningful alt text:

```markdown
![Figure caption](Attachments/YYYYMMDD-HHMMSS-original-filename.png){#fig-example fig-alt="Description of the figure."}
```

Refer to labeled figures with `@fig-example`. Replace example names with actual files and labels.

## Other files

Use a path relative to the page. These examples assume a page at the project root.

```markdown
[Supporting document](Attachments/YYYYMMDD-HHMMSS-original-filename.pdf)
```

Interactive HTML outputs may be linked or embedded using a relative path:

```html
<iframe src="Attachments/YYYYMMDD-HHMMSS-analysis.html" title="Interactive analysis" width="100%" height="600"></iframe>
```

Keep destination files inside this repository.
