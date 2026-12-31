# Reference Pages

Open a reference page with a brief statement of what the function or feature does, before the argument or case detail.

## Values and Defaults

State a parameter's default value inline, in parentheses, for example, "(default)", and in a [value table](tables.md), in the value's cell.

Write "The default is `X`", not "If unset, the default is `X`": a default is by definition what applies when the parameter is not set, so the condition adds nothing.

Give a default that differs between operating systems for each one, and never state one platform's default as though it were universal. Before documenting a parameter in a platform's guide, confirm that it applies on that platform at all; a parameter that only has an effect on some platforms is documented in those guides and not the others.

Describe a Boolean parameter with a parallel "whether ... or not" phrase that gives both values and marks the default, for example, "specifies whether (`1`) or not (`0`, default) to enable multi-line input". Where it helps, add a sentence explaining what the default means, for example, "the default is `1`, meaning that multi-line input is enabled".

Set argument, option, and result *values* in code wherever they appear, not only the names: "`0` if the object is not an operator", "if `X` is `1`", "always reported as `0`". Counts and quantities stay plain: "0 or more names", "a 4-element vector". Where a table cell lists the alternative values of one element, separate them with commas rather than running them together.

Where an argument or option takes a set of values, list them as "value – meaning" pairs (en-dash) and mark the default inline, for example:

- `0` – sub-directories are not scanned (default).
- `1` – sub-directories are scanned.

## Configuration Parameters

A configuration parameter's page carries as many of these blocks as apply, in this order: any restriction on when the parameter is relevant; the description, linking the system functions, parameters, and concepts it mentions; the valid values; the default; and links to related parameters. Open the description with "Whether ..." for a Boolean parameter and "The ..." for one that names a path or a value, rather than "This parameter specifies ...".

## System Functions

When a system function is documented as two pages, one per form, each page reaches the other through an [organic link](links.md#organic-links) on the form itself ("the [dyadic form](#) closely emulates APL2"), not through a trailing "for the other form, see ...". The disambiguation page opens with a single sentence on what the function does, common to both forms, before naming either. Each form then gets an H2 that is the title of its page, so that the page's own table of contents lists the forms by name rather than by valence; under each, one sentence introducing that form ends with a colon and is followed by a short example. Do not link the heading itself: the table of contents entry and the heading would then carry the same words to different destinations, which reads as a mistake. Put the link in that sentence, on whatever selects the form, for example "[`⎕TALLOC 1`](#) reserves a range" or "[Monadic `⎕AT`](#) reports".

Introduce a function's arguments and result with consistent lead phrasing, for example, "`Y` is specified as either a character vector or a vector of character vectors", "The result `R` is a two-element vector consisting of ...", or "`X` must be omitted". Argument and result names (`X`, `Y`, `R`) are set in code spans wherever they appear, in prose as well as in code.

Refer to an item of an argument or result by the expression that selects it:

- If the array is simple and always a vector, use indexing: `Y[1]`, `Y[2]`, and so on.
- If any of its items can be nested, use _pick_: `1⊃Y`, `2⊃Y`, and so on. `Y[2]` is then an enclosure of the item rather than the item itself, and `1⊃Y` rather than `⊃Y` keeps the expression [independent of `⎕ML`](code.md#apl-code).
- If the array can also be a scalar, use _pick_ even when the array is simple, and write `⊃Y` instead of `1⊃Y` for its first item: `⊃Y`, `2⊃Y`, and so on. `⊃Y` is the scalar itself when `Y` is a scalar, whereas `1⊃Y` and `Y[1]` signal `RANK ERROR`. Do not mix the forms, as in `⊃Y` followed by `Y[2]`.
- If the first item can also be the whole argument, as the file name can be for `⎕NGET`, write `⊃⊆Y` for it: `⊃⊆Y`, `2⊃Y`, and so on. _Nest_ (`⊆`) encloses a simple array and leaves a nested one unchanged, so `⊃⊆Y` is the first item whether `Y` is that item alone, that item enclosed, or a vector whose other items are optional.

## Variant Options

### Headings and Wording

A system function's variant options are documented under a "Variant Options" H2, with each option as an H3 named "Variant Option: `<Name>`". Set option names and their values in code font (`Wildcard`, `0`), open each with "The `<Name>` variant option ...", state the value constraints, and end with "The default is `<value>`." (state it plainly, not as "... if not specified"). Name the principal option explicitly ("The principal option is `Wildcard`"); if there is none, write "There is no principal option". List the principal option first: in the introductory line, in the summarising table, and among the H3 sections. State an absent option's assumed value, for example, "if `Unique` is not present, it is assumed to be `0`". 

### Introduction and Summary Table

Open the H2 with an introductory line that is consistent across all the system-function pages: name the _variant_ operator with its glyph, list the options (in code font, with a serial comma), and link to a captioned summarising table by an empty cross-reference, for example, "`⎕FCHK` supports three variant options, `Repair`, `Task`, and `Force`, specified using the [_variant_ (`⍠`)](#) operator, summarised in [](#variantoptionsforfchk), and described in detail beneath it. The principal option is `Repair`." Give that table a caption, "Table&#58; Variant options for `⎕FCHK` { #variantoptionsforfchk }". The table has the columns Variant Option, Value, and Effect, with one row per value. Mark the principal option with `<br><small>principal</small>` after its name and the default value with `<br><small>(default)</small>` after the value, and make the option's name a [row span](tables.md) over all of its rows: leave the Variant Option cell empty in each further row except the last, which holds `_-  -_`. An option whose value is open-ended, such as a name, a namespace, or any character, has a single row that describes the value, as `ProgressCallback` has on the `⎕NINFO` page. When most of a function's options are open-ended, as on the `⎕CSV` pages, a row per value would suit few of them; the table then has one row per option, with the columns Name, Meaning, and Default, the principal option (if there is one) first, and the others in alphabetical order. When several options share one H3, the heading stays singular: "Variant Option: `A`, `B`, and `C`".

### Left Argument

When a function also accepts its variant options through a left argument, describe that argument in prose under "Left Argument", as the `⎕XML` and `⎕FCHK` pages do, not with a table of its items. Say that `X` is optional and specifies [variant options](#), and in what form, then that "The [_variant_ (`⍠`)](#) operator is the recommended way to set these options; `X` is retained for backwards compatibility." Then state the rule that maps the items of `X` to the options, for example, "`'repair'` sets [`Repair`](#) to `1`, `'force'` sets [`Force`](#) to `1`, and `'rebuild'` sets [`Task`](#) to `'Rebuild'`".
