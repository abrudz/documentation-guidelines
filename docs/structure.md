# Page Structure

## Document Structure

In a MkDocs site, the left panel is defined by the organisation of the documentation source files and directories. Strive to keep this simple, and aim for fewer, larger files, instead of many smaller ones. The right panel is defined by each document's internal semantic structure (its headings sequence). We want a balance between the left and right navigation panels for several reasons:

1. Fewer HTTP requests means a decrease in perceived latency.
2. The MkDocs Material theme is designed with the two-panel navigation in mind. This means that if you write many, small documents with no internal sections, the presentation looks weird with large areas of whitespace.
3. Especially for large sites, a large, multi-tiered left side is harder to operate, as opening large folded sections soon becomes confusing.

Aim for a flatish structure, grouping logically related aspects into single Markdown documents.

Give a document a file name that matches its page title (the H1), and update any table-of-contents entry to match.

Where an overview introduces items that are then described in their own sub-sections, link the introductory bullets to those sub-sections, and keep the order of parallel constructs (an introductory list, any following list, and the sub-sections that expand them) identical throughout the page.

Do not repeat content that already appears in another section; move it to the section where it belongs. Merge a stranded one-line paragraph into the adjacent paragraph. Deliberate repetition is acceptable where it genuinely helps the reader.

Place hidden search keywords, deprecated material, and other less-relevant content at the end of the page.

Place an example, or any content, in the section describing the specific feature it illustrates, not in a general section. Conversely, write a section generically when its mechanism is general rather than tying it to one instance.

Do not search-boost summary, by-category, or index pages; consider excluding them from search instead of boosting them.

Number footnotes in the order in which they are first referenced on the page. Better still, avoid footnotes: put essential information in the text and cut the rest.

## Headings

Headings are denoted by a number of octothorpes (hashes) corresponding to the heading level.

```
# Heading 1 (H1)
## Heading 2 (H2)
###### Heading 6 (H6)
```

Headings should be written in [title case](https://en.wikipedia.org/wiki/Title_case#Chicago_Manual_of_Style). In a hyphenated compound, capitalise the first element but keep the second element lowercase, for example, "Pattern-matching Rules" and "Two-digit Years". [Table captions](./tables.md#captions-and-references), by contrast, use sentence case.

Headings must be meaningful and descriptive; revisit any heading that does not clearly describe its section.

Try to avoid multiple consecutive headings with no intervening text. If two consecutive headings sit at the same level with no content on the first, merge them, remove one, or add intervening text. Place a subsection under the section it logically belongs to, not at the same level as its parent; content that is not specific to the current topic belongs in the more general parent section.

Crucially, every document *must* start with an H1, and the heading sequence should never have gaps: when increasing nesting depth, an H{X} should only be followed by H{X+1}. Headings describe the semantic (the "meaning") structure of the document, not the layout. MkDocs rely on the semantic structure to lay out its left, and right navigational panels. 

Additionally, the MkDocs source can be used to render the documentation in different formats, such as CHM and PDF, and these conversions can depend on the correct semantic documentation structure.

## Lists

Lists can be ordered or unordered. You should:

- use an ordered (numbered) list when the order in which steps are taken is important.
- use an unordered (bulleted) list when the order does not matter.

Lists can be nested to a depth of three.

Use full stops for your list items if they complete a sentence (in this situation the list items should start with lowercase letters), otherwise leave them without a full stop. In all ordered lists and most unordered lists, full stops will usually be appropriate.

A list is not a single sentence split across its items. Where the items share a common logic, state it once in the lead-in line (or an admonition) above the list and let each item stand alone, rather than stringing the items together with connective phrases or trailing semicolons. For example, introduce a precedence order with "Each source overrides those below it:" and then list the bare source names.

Do not use a numbered list where the numbering could imply an order or precedence that does not exist; use a bulleted list. If the numbers are genuinely part of each item's name, fold them into the item text and keep the list bulleted.

## Actions and Instructions

Instructions are used when there is a logical sequence of steps to do something.

Instructions are written as an ordered list. Blocks that contain instructions should be surrounded by horizontal rules. The introductory line ("To do...") should be **bold** and should not end with any punctuation.

<span class="example">Example</span>

```markdown
---

**To do this thing**

1. Do this thing
2. Then do this thing

---
```

<div class="example-output" markdown="1">

---

**To do this thing**

1. Do this thing
2. Then do this thing

---

</div>

## Documenting an Interface

When documenting an interface, present its parts in the order the software presents them. Sections describing the tabs of a dialog box follow the tab order, and rows describing the fields of a tab follow the order of the fields. A reader working through the dialog box should be able to work down the page in step with it.

When you change or move documentation of an interface, check that every cross-reference into it still names something that exists. A reference to a field that has since been renamed or removed is worse than no reference, because it sends the reader looking for something that is not there.
