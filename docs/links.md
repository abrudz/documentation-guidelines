# Links

Used to create links to other parts of the same document, [other documents](#other-documents) or external sources.

Link text is surrounded by square brackets and the link URL is in round parentheses.

## Link Targets

Link to another page by its file path, including the `.md` extension, both within a sub-site (from one page to another in the same guide, for example, within the _Language Reference Guide_), as in `[Notes](../primitive-functions/notes.md)`, and between sub-sites (from one guide to another), as in `[⎕SIGNAL](../../language-reference-guide/system-functions/signal.md)`. The file is resolved and rewritten to the correct URL.

Make a link relative to the current file, not an absolute site path. When the exact target cannot be linked (for example, it sits inside a collapsible), link to the containing page instead.

Do not put a version number in an internal link; start the link after the version segment so that it does not go stale.

A version-specific document, such as the Release Notes for a release, is the exception to the rule against version numbers in links: pin that release's version in its links rather than using "latest", so the historical page keeps pointing at the matching version.

## Link Text

Always use meaningful link text. Never use "see [here](#)".

Link text carries no leading or trailing space: write `[StatusOnEdit](...)`, never `[ StatusOnEdit](...)`. The stray space is rendered as part of the link, so it underlines oddly and makes the link text no longer match the thing it names.

Where the link text names a field, tab, or other part of the interface, it must match the software exactly. If the link text instead describes the destination, say what the reader will arrive at, as in "the **⎕WX** field on the **Session** tab", rather than naming the field alone and leaving the reader to guess where it lives.

Punctuation that belongs to the sentence goes outside the link text, not inside it. Write "[Chromium Embedded Framework (CEF)](https://example.com)." rather than "[Chromium Embedded Framework (CEF).](https://example.com)". Link only the words that name the target, so a trailing full stop, comma, or closing bracket stays unlinked.

In a statement or expression, link only the keyword or name, not the whole statement. Keep the statement in one code element by writing it as HTML, with the link inside: `<code>[:Signature](signature.md) type ← fnname ...</code>` and `<code>[⎕ML](ml.md)←2</code>`, not ``[`:Signature type ← fnname ...`](signature.md)`` or ``[`⎕ML←2`](ml.md)``. Do not split the statement into adjacent code spans, as in ``[`:Signature`](signature.md) `type ← fnname ...` ``: that breaks one statement into two code elements, and the space between them is set in the body font. Markdown is still processed inside the `<code>` element, so the link keeps its `.md` form and MkDocs rewrites and checks it as usual; for the same reason, escape any `*`, `_`, or `<` in the statement.

### Descriptive Text

Link text names or describes the target, whatever the target is: a place on the same page, another page or guide, another Dyalog project, or an external site.

<h4 class="example">Example</h4>

```
The [Link User Guide](https://dyalog.github.io/link) describes...
```

<div class="example-output" markdown="1">
The [Link User Guide](https://dyalog.github.io/link) describes...
</div>

### Visible Addresses

Show the address itself as the link text only where the reader needs the address, for example, a download location or a repository to clone.

<h4 class="example">Example</h4>

```
Link can be downloaded from [https://github.com/Dyalog/link](https://github.com/Dyalog/link)
```

<div class="example-output" markdown="1">
Link can be downloaded from [https://github.com/Dyalog/link](https://github.com/Dyalog/link)
</div>

## Organic Links

Prefer organic links: put the link on the words of the sentence that name or describe the target, rather than adding words that point the reader to it. Do not append a parenthetical such as "(see [Name](#))", a clause such as ", which [Unrecovered Components](#) describes" or "as [Name](#) explains", or a sentence such as "For more information, see [Name](#)". Write "`R` is the numbers of [the components that the repair could not recover](#)", not "`R` is the numbers of the components that the repair could not recover, which [Unrecovered Components](#) describes". This applies to every link, whether to a section of the same page, another page, another guide, or an external site.

## What to Link

Link the first mention of a function, operator, configuration parameter, or defined term to its reference page. When the target is a specific subsection, link to that subsection's anchor, not to the page as a whole.

On repeated mentions, link only the first; later mentions of the same target stay plain. A request to "link X" is already satisfied if the page links X earlier, so check the whole page before adding one; where the earlier mention is the better place for it, move the link rather than adding a second.

Do not over-link. Judge whether a link adds value before adding it, and do not link every item in a set (for example, every sub-option of an option) where doing so would clutter the text.

Companion reference pages should cross-link reciprocally: each page's "See also" points to the others. Where link text pairs a code identifier with a gloss, separate them with an en-dash, for example, [`109⌶` – deprecated-feature log file](#).

Use a "See also" link to point to a closely related page, such as a companion configuration parameter.

Link out to an authoritative external source (for example, an ISO standard or a Wikipedia article) where it helps the reader.

## Cross-references

Do not refer to another part of a document by position. Replace phrases such as "the table below", "the following table", "see above", and "as shown below" with an actual [cross-reference](./tables.md#captions-and-references) to the anchored target.

### Within the Same Document

Reference to another section within the same document.

```
The [link text](#link-text) names the target.
```

<div class="example-output" markdown="1">
The [link text](#link-text) names the target.
</div>>

## Other Documents

References to other documents should correctly name the document and be italicised. Ideally they should link to the document. Before naming one, confirm that it still exists, and link it: an italicised title with no link is invisible to the link checker, so a reference to a document that has been withdrawn or folded into another guide rots silently. Where the material now lives in this documentation set, link the section that covers it instead of naming the old document.

<p class="example">Example</p>

```
The [_SALT User Guide_](../../files/SALT_User_Guide.pdf) describes the _Clean_ function.
```

<div class="example-output" markdown="1">

The [_SALT User Guide_](../../files/SALT_User_Guide.pdf) describes the _Clean_ function.

</div>>

The PDF guides and cheat sheets of a release are published in the **files** directory of that release, with underscores in place of spaces, for example, `https://docs.dyalog.com/21.0/files/SALT_User_Guide.pdf`. The listing at `https://docs.dyalog.com/21.0/files/` shows which exist; confirm that a document is still published before linking it. The older form `https://docs.dyalog.com/latest/SALT%20User%20Guide.pdf` redirects to the v19.0 copy. From a documentation page, link a PDF relative to the page, so that each release links to its own copy. MkDocs does not rewrite such a link, so count one `../` for each level of the rendered URL below the version: `../../files/SALT_User_Guide.pdf` from `<guide>/<page>/`, and `../../../files/SALT_User_Guide.pdf` from `<guide>/<directory>/<page>/`.

Link the [Ride documentation](https://dyalog.github.io/ride/latest/) at the section that covers the topic, through its `latest` alias, for example, `https://dyalog.github.io/ride/latest/working_in_a_dyalog_session/#entering-apl-glyphs`, as an [organic link](#organic-links) on the term in the sentence that needs it.

To refer the reader to the whole documentation set, link `https://www.dyalog.com/documentation/`, not the root of docs.dyalog.com.
