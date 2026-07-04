# PDF Generation with Pandoc

Reference guide for generating styled PDFs from Markdown files, with CSS support, navigable table of contents, and PDF metadata.

---

## Installation

### macOS

```bash
brew install pandoc
brew install wkhtmltopdf
```

Google Chrome — download from [google.com/chrome](https://www.google.com/chrome/)

---

### Linux (Ubuntu / Debian)

```bash
sudo apt install pandoc wkhtmltopdf
```

Google Chrome:
```bash
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" \
  | sudo tee /etc/apt/sources.list.d/google-chrome.list
sudo apt update && sudo apt install google-chrome-stable
```

> Versions used when writing this guide: Pandoc 3.1.3 · wkhtmltopdf 0.12.6 · Chrome 147

---

## Generating PDFs

### Option A — wkhtmltopdf (simple, fast)

```bash
pandoc document.md -o document.pdf \
  --pdf-engine=wkhtmltopdf \
  --css=pdf.css \
  --toc \
  -V margin-left=1.5cm \
  -V margin-right=1.5cm \
  -V margin-top=1.5cm \
  -V margin-bottom=1.5cm
```

**Limitation:** table of contents links are not clickable in the output PDF.

---

### Option B — Chrome headless (clickable TOC links) ✓

**Step 1 — generate intermediate HTML**
```bash
pandoc document.md \
  -o document.html \
  --standalone \
  --toc \
  --css=pdf.css
```

**Step 2 — convert to PDF with Chrome**

*Linux*
```bash
google-chrome --headless --disable-gpu \
  --print-to-pdf=document.pdf \
  --print-to-pdf-no-header \
  "file:///absolute/path/to/document.html"
```

*macOS*
```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --headless --disable-gpu \
  --print-to-pdf=document.pdf \
  --print-to-pdf-no-header \
  "file:///absolute/path/to/document.html"
```

With this approach, clicking any item in the table of contents navigates to that section inside the PDF.

---

## PDF Metadata

Pandoc reads metadata from the YAML block at the top of the `.md` file and embeds it into the PDF:

```yaml
---
title: "Document Title"
author: "Author Name"
date: "July 2026"
subject: "Brief description of the document"
keywords: [keyword1, keyword2, keyword3]
lang: "en"
---
```

| Field | Effect |
|-------|--------|
| `title` | Document title — visible in PDF viewer tab and properties |
| `author` | Author field in PDF properties |
| `date` | Date field in PDF properties |
| `subject` | Subject field in PDF properties |
| `keywords` | Keywords field in PDF properties (list) |
| `lang` | Sets the document language (`en`, `es`, etc.) |

To verify embedded metadata after generation:

```bash
# Linux
pdfinfo document.pdf

# macOS — open PDF and press ⌘I, or:
mdls document.pdf
```

---

## Required Files

| File | Description |
|------|-------------|
| `document.md` | Markdown source |
| `pdf.css` | Visual styles (typography, tables, colors, spacing) |

---

## Markdown Elements

### Emphasis

```markdown
**bold**   *italic*   ~~strikethrough~~   `inline code`
```

---

### Headings

```markdown
# H1
## H2
### H3
#### H4
```

All headings are picked up automatically by `--toc` to build the table of contents.

---

### Lists

```markdown
# Unordered
- Item A
  - Sub-item

# Ordered
1. First
2. Second

# Definition list
Term
:   Definition of the term.

# Task list
- [x] Done
- [ ] Pending
```

---

### Tables

```markdown
| Column A  | Column B  | Column C  |
|:----------|:---------:|----------:|
| left      | center    | right     |
```

The colons (`:`) in the separator row control column alignment.

---

### Code blocks with syntax highlighting

````markdown
```javascript
const x = 42;
```
```python
print("hello")
```
```sql
SELECT * FROM table;
```
```bash
echo "hello"
```
````

Pandoc supports syntax highlighting for dozens of languages out of the box.

---

### Blockquote

```markdown
> This is a blockquote.
> It can span multiple lines.
```

---

### Footnotes

```markdown
Text with a footnote.[^1]

[^1]: Footnote content goes here.
```

---

### Links and images

```markdown
[Link text](https://url.com)
[Link with title](https://url.com "Hover title")

![Image alt text](path/to/image.png)
```

---

### Math (requires MathJax or KaTeX)

```markdown
Inline: $E = mc^2$

Block:
$$
\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

> With wkhtmltopdf, formulas render as plain text. For proper rendering, use `--mathjax` together with the Chrome headless workflow.

---

### Styled divs (fence div syntax)

```markdown
::: {style="background: #f0f4ff; padding: 12px; border-radius: 4px;"}
Highlighted content block — no raw HTML needed.
:::
```

---

### Inline HTML

Pandoc allows raw HTML directly inside `.md` files:

```html
<!-- Manual page break -->
<div style="page-break-before: always;"></div>

<!-- Inline styled text -->
<span style="color: red;">Red text</span>
```

Manual page breaks are especially useful for controlling section layout in the PDF.

---

### Superscript and subscript

```markdown
2^10^ = 1024

H~2~O
```

---

### Superscript and subscript

```markdown
2^10^ = 1024

H~2~O
```

---

## CSS Tips for PDF

```css
/* Prevent a heading from stranding alone at the bottom of a page */
h2 { page-break-after: avoid; }
h2 + * { page-break-before: avoid; }

/* Force a page break */
.new-page { page-break-before: always; }

/* Prevent a table from splitting across pages */
table { page-break-inside: avoid; }

/* Image that bleeds into the margins */
img {
  width: calc(100% + 3cm);
  margin-left: -1.5cm;
}
```

> `@page` CSS rules are ignored by wkhtmltopdf — pass margins via `-V margin-*` flags in the command instead.