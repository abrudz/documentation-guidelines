# Markdown and MkDocs

!!! Info "Information"
    [Style_Guide_and_Best_Practice](https://wiki.bramley.dyalog.com/index.php/Style_Guide_and_Best_Practice) on the internal wiki covers:

    - The structure to use for documents
    - General rules to follow when writing, including language-related guidelines such as the use of Dyalog-specific terms, how to mention third-party products, and the use of abbreviations and acronyms.

    Please make sure you follow these as well as the styles detailed on this page.

Some aspects have been adapted in this document for use with Material for MkDocs:

- [Headings](structure.md#headings)
- [Code](code.md)
- [Notes](admonitions.md)

## Markdown and HTML

This document, and the documentation to which it refers, is written in Markdown.

Markdown is a markup language for formatting text documents. It is designed to be simple and legible even in raw form. For example, compare

```markdown
# My Heading
This is some **bold** text with [a link](#).
```

and

```HTML
<h1>My Heading</h1>
This is some <strong>bold</strong> text with <a href="#">a link</a>.
```

The [basic syntax page on markdownguide.org](https://www.markdownguide.org/basic-syntax/_) gives more examples of Markdown and the equivalent HTML.

Not only does Markdown render to HTML so that it can be viewed on any web browser, but you can also use HTML inside Markdown documents in order to apply custom styling with CSS or to create layouts which aren't possible with just Markdown.

In general, it is best to try and stick to just Markdown where possible because maintaining a set of custom CSS classes and styles can be cumbersome. Sometimes it is convenient to [include markdown inside HTML tags](#markdown-inside-html).

## Mixing HTML and Markdown

All HTML is valid Markdown, which on occasion provides a helpful escape hatch to create more elaborate constructs not supported directly in Markdown. However, avoid this unless absolutely necessary. The justifications for this are:

1. It's rarely required, and usually a sign that what you're doing can be simplified. 
2. It represents a contribution barrier. Markdown is designed to be read and written by humans first; HTML is not.

We have added extensions to make the use of HTML avoidable:

* Extended table syntax to allow the use of headerless [tables](./tables.md) with row-, and col-spans. 
* Attribute lists, such as `{ .example}` to allow for assigning CSS classes and IDs to elements without encasing them in HTML tags.

## Markdown inside HTML

Sometimes it might be useful to use Markdown inside HTML tags. For example, when including links inside a table.

Set `markdown="1"` inside the opening tag.

<p class="example">Example</p>

```
<p class="myClass" markdown="1">
Markdown renders in here. For example, *italicised text*.
</p>
```

<div class="example-output" markdown="1">
<p class="myclass" markdown="1">
Markdown renders in here. For example, *italicised text*.
</p>
</div>

## Source Files

Separate paragraphs with a single blank line. Do not leave two or more consecutive blank lines, as it makes the source messy.

When a change affects a parallel configuration file (for example, both `mkdocs.yml` and `print_mkdocs.yml`), make the same change in each.

## CSS

CSS, or [Cascading Style Sheets](https://en.wikipedia.org/wiki/CSS), define the presentation layer of a website. Our aim at Dyalog is that as a documentation contributor, you should not need to get your hands dirty at this level. Moreover, any CSS changes need to be discussed as a wider group, as there are more aspects (beyond MkDocs) to the documentation build pipeline that rely on the CSS, like the CHM and PDF versions of the documentation. CSS that you write is not automatically picked up (paged media CSS is very different).

### Dyalog MkDocs CSS

The CSS defining the Dyalog-specific customisations are found in the locations specified in the `mkdocs.yml` file. Typically, that means `docs/style`. In there, you'll see two files of interest:

1. **main.css**
2. **extra.css**

These are not mandated by MkDocs, but any CSS files found in the directories specified in the `mkdocs.yml` file will be included. Note, however, that there is a lot more CSS injected as part of the rendering pipeline, specific to the [MkDocs Material](https://github.com/squidfunk/mkdocs-material) theme, defining things like navigation panels etc. There _are_ ways to hook into that, but this is not something we should encourage.

As a "run of the mill" documentation contributor, you should rarely need to consider the CSS.

## Resources

* [MkDocs](https://www.mkdocs.org/)
* [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) theme
* [Markdown extensions](https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown/) available in Material
* [Attribute lists](https://squidfunk.github.io/mkdocs-material/setup/extensions/python-markdown/?h=attribute+lists#attribute-lists)
* [GitHub Flavored Markdown Spec](https://github.github.com/gfm/)
* [Extended Markdown tables](https://github.com/fumbles/tables_extended)
* [Captions](https://github.com/tobiasah/mkdocs-caption#readme)
