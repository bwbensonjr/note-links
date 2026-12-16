---
id: 1519
url: https://portablemarkdown.com/
title: Portable Markdown (PMD) – Markdown with a fixed page layout
domain: portablemarkdown.com
source_date: '2026-12-11'
tags:
- rust
- cli-tool
- web-dev
summary: Portable Markdown (PMD) is a plain-text document format that bundles text,
  styles, fonts, and images into a single .pmd file so that viewers reproduce the
  same line and page breaks everywhere. It extends CommonMark with features like fixed
  page layouts, tables with formulas, forms, comments, and page references. The page
  also offers an interactive browser viewer, command-line tools in Rust, and options
  to export PDFs, SVGs, or JSON.
fetch_status: success
summarizer_model: global.anthropic.claude-haiku-5-5
---

# Portable Markdown (PMD) – Markdown with a fixed page layout

Markdown with a fixed page layout.
==================================

Portable Markdown (PMD) is a document format you can edit as plain text. A single .pmd file holds the text, styles, fonts and images so PMD viewers can reproduce the same line and page breaks.

Samples
Article
Report
Invoice
Form
Open a .pmd file

The interactive viewer requires JavaScript and WebAssembly. You can still read the [article](samples/article.pmd), [report](samples/report.pmd), [invoice](samples/invoice.pmd) or [form](samples/form.pmd) as plain text.

Edit the text in **Source** or choose a thumbnail to try a style. Preview your changes in **Pages** and select **Download .pmd** to save them before switching documents. Drop your own .pmd file anywhere on this page to open it. Your file stays in your browser.

Inside a .pmd file
------------------

The [PMD 0.1 draft](https://github.com/portable-markdown/spec/blob/main/SPEC.md) defines the file structure and Markdown syntax. The [layout proposal for 0.2](https://github.com/portable-markdown/spec/blob/main/LAYOUT.md) specifies how to style the document and position its contents on the page. This viewer applies the proposed rules to left-to-right text.

Select any example below to open its source in the viewer.

File structure
:   Each UTF-8 text file starts with `%PMD-0.1` and ends with `%PMD:end`. The `%PMD:meta` and `%PMD:body` sections are required. All other sections are optional and follow the body.

Metadata
:   The metadata section can include a title, authors, a date, a language, a subject and keywords. Each entry takes one line, as in `lang: en`.

Body
:   The body is Markdown. It follows CommonMark, a specification for Markdown, and the draft lists where version 0.1 still reads a text differently. PMD adds tables, attributes and directives so you can give a heading an ID, group an image with its caption or add a form field.

Styles
:   A subset of CSS controls typography, colours, spacing and page breaks. In the report, a single rule gives the note its green border and shaded background.
    ![]()View the note’s style rules

Fonts
:   The file embeds each font it uses. Readers can see the same typefaces and line breaks without installing the fonts on their devices.

Images
:   PMD embeds PNG, JPEG and SVG images. The report stores its chart as SVG text, so you can edit each bar directly in the file. The PDF exporter preserves simple shapes and paths with solid colours as vector graphics.
    ![]()View the chart’s SVG source

Tables
:   Columns can hold text, numbers or dates. Tables support merged cells, captions and header rows that repeat across pages. In the invoice, the style displays `1238.00` as `1.238,00` without changing the stored value.

Formulas
:   Formulas on rows and columns let software check the values in a table. In the invoice, `is="qty * price"` checks each line total in the Net column. Change a quantity and the viewer offers to recalculate the totals.
    ![]()View the table formulas

Pages
:   You can set the page size, margins, running headers, footers and numbering. In the article’s table of contents, `:page{of=why}` gives the page number of “Why fixed layout”. If the section moves, the number updates automatically.
    ![]()View the page references

Columns
:   You can balance text across columns or fill one column at a time. Headings and tables can span all columns.
    ![]()View the two-column style

Recorded layout
:   PMD measures positions in thousandths of a point and specifies how to round each calculation. The optional `%PMD:layout` section records the layout version and the position of every word, image and box. A viewer can display those pages directly.

Forms
:   The body defines text fields, checkboxes and groups of options. The `%PMD:form` section stores each answer on its own line. Filling in a field leaves the surrounding text in place.
    ![]()View the saved answers

Comments
:   The `%PMD:comments` section stores notes, replies and highlights. A note can refer to the whole document or to a specific passage without shifting the text on the page.

Signatures
:   PMD 0.1 reserves a section for signatures. The draft leaves signing and verification for a future version.

How software reads PMD
----------------------

The body preserves headings, paragraphs, lists and tables in reading order. Accounting software, for example, can read quantities and prices directly from the invoice table without analysing the page layout.

This summary shows the open document’s structure, including any form answers and comments. It updates as you edit the source.

The layout connects each word, image, link and field to its source in the body. The PDF exporter uses these connections to tag the document with its reading order, image descriptions and language changes. It marks running headers and page numbers so screen readers can skip them.

In the viewer, you can select and search text, use the keyboard to follow links and fill in forms directly on the page.

Export the open document
------------------------

Download a tagged PDF for sharing or printing, an SVG of the first page or the document structure as JSON. Your browser creates each file locally.

Download PDF
Download first page as SVG
Download JSON

Use PMD from the command line
-----------------------------

The [Rust reference implementation](https://github.com/portable-markdown/pmd-rs) includes the `pmd` command. With Git and Rust installed, run these commands to check the sample report, create a PDF, save each page as an SVG and print the document structure as JSON.

```
git clone --recurse-submodules https://github.com/portable-markdown/pmd-rs
cd pmd-rs
cargo run --release -p pmd-cli -- check spec/samples/report.pmd
cargo run --release -p pmd-cli -- pdf spec/samples/report.pmd report.pdf
cargo run --release -p pmd-cli -- svg spec/samples/report.pmd pages
cargo run --release -p pmd-cli -- json spec/samples/report.pmd
```

Use `compile` to convert Markdown to PMD, `recalc` to update table totals, `fill` to complete forms and `record` to save the page layout in the file.

If a file includes a recorded layout, the viewer and the `pdf` and `svg` commands recalculate the layout from the source and compare the two byte for byte before they use it, as `pmd check` does. If they differ, the viewer dims the recorded pages and offers to record them again, and no PDF or SVG is exported.

Embed the viewer on your site
-----------------------------

Build the [web viewer](https://github.com/portable-markdown/pmd-web) and serve `pmd-view.js`, `pmd.js` and `pmd.wasm` from the same directory. Add the following HTML to your page and replace `invoice.pmd` with the path to your document.

```
<script type="module" src="pmd-view.js"></script>

<pmd-view src="invoice.pmd"></pmd-view>
```

The viewer renders each page as an SVG image with a text layer for selection, search and read-aloud tools.

Add `panes="source pages"` to `<pmd-view>` to show the source and the preview together. Add `editable` to let readers edit the source.

How PMD relates to other formats
--------------------------------

PDF
:   Keep the .pmd file for editing and export a PDF to send to a print shop or a reader without a PMD viewer.

Markdown
:   PMD uses familiar Markdown syntax for headings, lists and links. The `pmd compile` command converts existing Markdown files and embeds local images.

CSS
:   PMD accepts a defined subset of CSS. The layout engine reports an error for unsupported properties so you know which rules need to change.

HTML
:   Use HTML when text should reflow to fit the screen. Use PMD when a reference like “page 3, line 12” needs to point to the same words for every reader.

Typst and LaTeX
:   Typst and LaTeX support mathematical typesetting and bibliographies. PMD 0.1 treats mathematical notation such as `$x^2$` as plain text.
