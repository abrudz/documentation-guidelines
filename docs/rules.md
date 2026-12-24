# Rules for Writing Documentation

## Language

The documentation uses U.K. English for spellings and grammar.

Abbreviations should not be used (for example, shouldn't, can't, won't) and neither should emoticons.

Address the reader as "you". Do not write in the first person: "you will see later that ..." rather than "we shall see later that ...".

Describe behaviour in the present tense: "clicking the column heading sorts the list", not "will sort the list". The future tense is acceptable where it reads more naturally, or where it is genuinely about something that happens later.

Although the documents are not currently translated, they should be written as if they could be. That means consideration of the language used...can it be understood and translated unambiguously? For example, "configure" should be used rather than "set up" as "set up" can be misunderstood. This might sound silly, but translation is not always done in context, and people can put single words into Google Translate (for example) and get random results! Idioms, colloquialisms, and foreign expressions (including Latin) should also be avoided; for example, use "exactly" or "precisely" rather than the Latin "verbatim", and "appears" rather than "springs into view".

Language style will vary between documents. For example, the Language Reference Guide needs to be very precise and official whereas a User Guide can include less formal statements such as "You might notice that...".

Do **not** use an apostrophe when pluralising an acronym ("CPU's today are..." = WRONG)

Try to make documents future-proof (especially with respect to dates/version numbers, "coming soon", and so on). Variables can help with this!

Document what the product does now, not what Dyalog Ltd plans or intends: remove statements such as "over time Dyalog intends to make Ride the default interface".

Write so that a sentence cannot be misread. Avoid "so" when you mean "therefore", which is ambiguous; use "therefore", "meaning that", or another unambiguous connective. Set connectives such as "therefore" and "that is" off with commas, for example, "the setting is, therefore, still in effect". Write "the only" to state that something is unique: "`⎕TRAP` is the only system variable that ...", not "the one system variable that ...", which reads as informal and can be taken as a count.

Do not join a statement to its consequence or its explanation with ", so" or a colon in running prose. End the sentence and begin the next with a connective that names the relationship: write "A line break is a separator. This means that a parenthesis continues onto the next line", not "A line break is a separator, so a parenthesis continues", and "A dfn does not fix. Instead, `⎕FX` returns an integer", not "A dfn does not fix: `⎕FX` returns an integer". A colon still introduces a code block, a list, or a table.

Put "However," at the start of its sentence, not inside it: "However, an opening parenthesis on one line ...", not "An opening parenthesis on one line, however, ...".

Do not let "one" stand for a noun from earlier in the sentence; repeat the noun. Write "lines that would each give an error run together without generating an error", not "... run together without one".

Gloss a short code or abbreviation the first time it is shown, for example, "if `Format` is `'D'` (which stands for *Data*)".

Use the Oxford (serial) comma before the final item in a list of three or more items, for example, "the major release, minor release, and build number". Do not put a comma before "and" (or "or") when it joins only two items; the serial comma is only for lists of three or more.

Keep the phrasing of parallel items consistent: entries in a list, rows in a table, or the descriptions of two related things should share the same structure and wording so the reader can compare them easily.

When documenting an interface, present its parts in the order the software presents them. Sections describing the tabs of a dialog box follow the tab order, and rows describing the fields of a tab follow the order of the fields. A reader working through the dialog box should be able to work down the page in step with it.

When you change or move documentation of an interface, check that every cross-reference into it still names something that exists. A reference to a field that has since been renamed or removed is worse than no reference, because it sends the reader looking for something that is not there.

State what is true now, not how it came to be. Prefer "X is also known as Y" to "X was previously (or formerly) called Y". The only exception is when history explains why current behaviour departs from a standard; there a brief note is warranted, for example, "in its initial implementation Dyalog evaluated this left-to-right because ...".

Use "that" to introduce a restrictive clause and "which" for a non-restrictive one, and do not set off with commas a phrase the sentence needs: in "Localising it by naming it in a function header gives it an empty value", the phrase says which localising is meant, and commas round it would mark it as removable and separate the subject from its verb. Use "if" for a condition and "whether" for a choice between alternatives. Prefer "when" for a situation that will occur and "if" for a genuine condition; avoid "where" for either.

Do not use "for example" and "and so on" in the same list: give a few examples or trail off with "and so on", but not both.

Do not open a sentence with an ambiguous "It ..."; start with "This ..." or the specific noun so the subject is clear.

Do not use minimising filler such as "simply", "just", or "merely"; state the step plainly. Drop "actually" and "in fact" where the sentence already carries the contrast, for example, in "however, the event is actually reported by each page". Drop intensifiers that add nothing to a statement that is already absolute: "the same effect", not "exactly the same effect".

Write "whether" rather than "whether or not"; keep "or not" only where both values are given, as in "whether (`1`) or not (`0`)".

Do not preface a sentence with "Note that" or "Note also that", nor say "in order to" where "to" suffices; state the point directly.

Do not use capitalisation for emphasis: write "only", not "ONLY". The same applies to a term set in capitals to mark it as a term: write "the session", "an external array", and "`⎕FCOPY` compacts the file", italicising the term on first use if it needs marking, rather than "SESSION", "EXTERNAL ARRAY" and "APL COMPACTS".

Hyphenate a compound modifier before the noun it qualifies, and leave its elements in lowercase: "operating-system-specific conventions", "a well-established convention". Without the hyphens the reader has to work out which words group together.

Set an introductory subordinate clause off with a comma, for example, "If `Ragged` is not set, then ...", "..., even if ...", and open a consequence with "Similarly, ...".

Set off a coordinated phrase that interrupts a sentence with a comma on each side, for example, "might not be reused immediately, and might never be reused, depending on ...". Where "and" adds a separate point to a long clause, put a comma before it: "directives used by the Dyalog .NET Compiler, and are specific to Dyalog". Do not separate a closing phrase that says how something is done from its verb: write "resize the pane by dragging its title bar", not "resize the pane, by dragging its title bar".

Write "prevent it from being invoked", not "prevent it being invoked".

## Terminology

The following table lists correct terminology and terms to avoid. A complete list of the [approved names for glyphs and primitive functions/operators](https://docs.dyalog.com/21.0/files/CheatSheet_Terminology_Functions_and_Operators.pdf) is also available.

**NOTE:** Although these terms are the correct ones to use, the documentation must always reflect the software. For example, if a field in the software uses "pdf" then the documentation should also use "pdf" when referring to that field content; the software usage always takes precedence.

|**Use**|**Avoid**|
|---|---|
|large-span file|64-bit file|
|small-span file|32-bit file|
|Dyalog (referring to the product)|Dyalog APL|
|Dyalog Ltd (referring to the company)|Dyalog|
|PDF|pdf|
|.NET|.Net, .net, any other variation|
|dfn (Dfn when starting a sentence)|dynamic function, d-fn, D-fn, Dfn (unless starting a sentence)|
|dop (Dop when starting a sentence)|dynamic operator, d-op, D-op|
|dialog box|dialog (as a noun)|
|Edit window (a window); the Editor (the tool)|Edit Window|
|Trace window (a window); the Debugger (the tool, docked in Standard mode)|Trace Window, Tracer|
|for example|eg, e.g., eg.|
|that is|ie, i.e., ie.|
|note|NB, N.B.|
|and so on|etc, etc., and so forth|
|Boolean|boolean|
|uppercase, lowercase|upper case, upper-case, lower case, lower-case|
|Unix|UNIX, unix|
|configuration parameter|environment variable|
|32-bit width, 64-bit width (of the interpreter)|32-bit, 64-bit (as a noun)|
|curly braces `{ }`|curly brackets|
|round parentheses `( )`|round brackets|
|square brackets `[ ]`|square braces|

"Editor" and "Debugger" name the tools; "Edit window" and "Trace window" name individual windows. Use "Session window" when you mean the window; bare "Session" is ambiguous, as it can also mean the session file, the session object (`⎕SE`), or the running interpreter. When introducing a configuration parameter, use the full term "configuration parameter", not just "parameter". Link a configuration parameter inline to its own page (for example, `configuration-parameters/cfext/`), not to the general configuration-parameters page.

Write a version with a lowercase "v", for example, "v19.0", not "V19.0". The same applies to the versions of other products: "Ride v4", not "Ride 4" or "Ride D4".

"System function" is the umbrella term: use it even for the sub-categories, as a system variable or system constant is still a system function; this keeps the documentation consistent.

Write "variant operator" and "variant option" in lowercase (capitalised only at the start of a sentence), and italicise the operator itself as the _variant_ operator. Refer to an option as a "variant option", not a bare "variant".

Write the common nouns that name language concepts in lowercase, capitalised only at the start of a sentence: class, instance, interface, base class, namespace, method, property, field, event, constructor, destructor, and the like. They are ordinary nouns, not proper ones, and capitalising them mid-sentence gives them a weight they do not carry.

Name a specific entity by its name, in code font, and leave the concept noun in lowercase: write "the `Parrot` class", "an instance of `DomesticParrot`", and "the `BirdBehaviour` interface", not "the Parrot Class" or "Interface `BirdBehaviour`".

Name a context specifically: avoid the vague "In APL" and write, for example, "In the Session".

  
Best practice:

|**Use**|**Avoid**|
|---|---|
|can, might|may|
|want|wish|

## Dyalog-specific Terms

"Dyalog":

- Dyalog = the product
- Dyalog APL = the language
- Dyalog Ltd = the company

Name a version as "Dyalog v" followed by the number, for example, "Dyalog v20.0" or "from Dyalog v14.1 onwards". Do not write "Version 14.1" alone, and do not write "Dyalog APL version 20.0", which names the language where the product is meant.

Syntax:

- System functions should be written in uppercase, for example, ⎕OFF
- System commands should be written in uppercase, for example, )CLEAR
- User commands should be written in upper camel case, with user command groups wtirren in uppercase, for example, ]LINK.GetItemName
- Control words and the other keywords that start with a colon should be written with an initial capital, as the Editor displays them, for example, `:Using`, `:EndIf`, and `:Access`. A quotation of a line from an example keeps the casing of the example.
- Configuration parameters should be written in uppercase if cross-platform; some of them are written in mixed case on Microsoft Windows, although this not case sensitive so uppercase works there too. See the appropriate _Dyalog for `<operating system>` Installation and Configuration Guide_ for operating-system-specific casing if you're documenting a configuration parameter on a particular platform.

## Acronyms

Industry-standard abbreviations and acronyms can be used without explanation, for example, HTTP or XML.

When you use an acronym that is not an industry standard for the first time, write the full word or phrase in its entirety and then enclose its abbreviation or acronym in parentheses. Afterwards, use the abbreviation or acronym alone. For example, "...the Dyalog Remote Communicator (DRC). The DRC can be...". When you expand an acronym, capitalise the letters that form it to show its origin, for example, "Globally Unique IDentifier (GUID)".

## Ordinal Numbers

**NOTE:** The documentation, like the default Dyalog Session, uses an index origin of 1.

Ordinal numbers:

- should have postscripts rather than superscripts as superscripts can be hard to read, for example, 3rd.
- should be written as numbers rather than words when referring to something that is 11 or greater OR that is in a list, for example, "the 75th element in the vector" or "the 4th line of code"
- should be written as words rather than numbers when referring to something that is 10 or smaller AND not part of a list, for example, "the first time you do this" or "on the sixth day".

If an algebraic term is being used instead of the number, then it should be italicised to distinguish it from the postscript, for example, "the _i_th term" or "the _n_th time".

## Imaginary Numbers

The imaginary part should be prefixed with a capital letter J (that is how the session returns it), for example, 0J4.

## Lists

Lists can ordered or unordered. You should:

- use an ordered (numbered) list when the order in which steps are taken is important.
- use an unordered (bulleted) list when the order does not matter.

Lists can be nested to a depth of three.

Use full stops for your list items if they complete a sentence (in this situation the list items should start with lowercase letters), otherwise leave them without a full stop. In all ordered lists and most unordered lists, full stops will usually be appropriate.

A list is not a single sentence split across its items. Where the items share a common logic, state it once in the lead-in line (or an admonition) above the list and let each item stand alone, rather than stringing the items together with connective phrases or trailing semicolons. For example, introduce a precedence order with "Each source overrides those below it:" and then list the bare source names.

Do not use a numbered list where the numbering could imply an order or precedence that does not exist; use a bulleted list. If the numbers are genuinely part of each item's name, fold them into the item text and keep the list bulleted.

## APL Code

Every piece of APL code in the documentation, whether inline or in a code block, must:

- work with the default values of `⎕IO` and `⎕ML`, both `1`, unless there is a good reason to use other values, in which case the text states the values that the code uses.
- use a form that does not depend on `⎕ML` wherever one serves equally well. For example, `1⊃X` picks the first item whatever the value of `⎕ML`, whereas monadic `⊃` is _first_ only when `⎕ML` is less than `2`, and _mix_ otherwise.
- use array notation where appropriate.
- follow the current recommendations of Dyalog Ltd, including:
    - use `⎕←` rather than `⊢`, `⊣`, or `+` to display a shy result.
    - use `⎕VGET` rather than _execute_ (`⍎`) to obtain the value of a name.
- run as shown, with every result and error message exactly as the interpreter displays it.
- define everything that it uses, or refer to a definition given earlier on the same page, for example, a definition that several examples share and that is given once at the top of the page. Do not refer to another page for a definition. Each page contains all the code that its examples need.
- define a tradfn or tradop in `∇` form, not with `⎕FX` or by showing the result of `⎕VR`.
- be minimal but complete.
- not depend on any environment that the text does not state.
- use relative, platform-neutral paths, unless the code is about a platform-specific path.
- show version-specific strings, such as installation paths, virtual-directory names, URLs, and banners, for the current version. When updating one, check the whole string, not only its version number.
- show results in the plain display, which assumes `]Boxing on` without showing the command that turns it on.
- use `]Display` or `DISPLAY` only when the extra information earns its place: distinguishing an empty character vector from an empty numeric one, showing rank and prototype, or exposing a nested structure that the plain display flattens.

When the text refers to lines of a listing by number, for example, "lines `[45,47]` add the buttons to the form", check every reference against the listing, and check them again whenever the code or its numbering changes.

Present code and its explanation in the same way throughout a document. The usual form is a complete listing followed by a walk-through, in which each sentence that explains a group of lines ends with a colon and is followed by an excerpt of those lines, copied from the listing. Do not explain one listing in a bullet list of line numbers and another through excerpts.

## Code Blocks

A code block contains code in one language only, and its fence carries the tag for that language: `apl` for [APL code blocks](style.md#apl-code-blocks) and `nonAPL` for [non-APL code blocks](style.md#non-apl-code-blocks). In an APL code block, indent each line of input by six spaces, as the Session does, and show output where the interpreter displays it, normally at the left margin.

In a Session example, show a `∇` definition with the opening `∇` and header indented by six spaces, each line of the body indented by eight spaces (plus the indentation of any control structure it is in), and the closing `∇` indented by six spaces. Do not show line-number prompts.

```apl
      ∇ R←FOO
        R←10
      ∇
      FOO
10
```

Leave a single blank line on both sides of a fenced code block. Without it the fence is not recognised as a block boundary: the paragraph, the fence, and everything up to the next blank line are swallowed into a single `<p>`, so the prose renders as raw text and the code block is nested inside the paragraph. This bites hardest for a one-line explanation between two code blocks, which touches a fence above and below at once.

```markdown
Correct:

      1

Wrong:
      2
```

## Third-party Products

Legally, the owner of the product ought to be included the first time that a product is mentioned - this applies to every paragraph. For example, when writing about something that's on the Windows system, "Microsoft Windows" must be used the first time in the paragraph and just "Windows" can be used after that. However, if Windows is referred to in the subsequent paragraph, it needs to be "Microsoft Windows" again.

Write "Unix", not "UNIX", when referring generically to non-Windows systems: "UNIX" is a trademark and names the certified operating system rather than the family. Product names keep their own spelling, so AIX remains "AIX". "Unix" already covers macOS and Linux, so write "Unix" alone rather than "Unix and macOS" or "UNIX/macOS"; name macOS separately only where its behaviour differs, in which case it takes its own `macos` admonition.

## Describing Parameters and Values

State a parameter's default value inline, in parentheses, for example, "(default)". In a table's value column, mark it as `<small>(default)</small>`.

A configuration parameter's page carries as many of these blocks as apply, in this order: any restriction on when the parameter is relevant; the description, linking the system functions, parameters, and concepts it mentions; the valid values; the default; and links to related parameters. Open the description with "Whether ..." for a Boolean parameter and "The ..." for one that names a path or a value, rather than "This parameter specifies ...".

Write "The default is `X`", not "If unset, the default is `X`": a default is by definition what applies when the parameter is not set, so the condition adds nothing.

Give a default that differs between operating systems for each one, and never state one platform's default as though it were universal. Before documenting a parameter in a platform's guide, confirm that it applies on that platform at all; a parameter that only has an effect on some platforms is documented in those guides and not the others.

Describe a Boolean parameter with a parallel "whether ... or not" phrase that gives both values and marks the default, for example, "specifies whether (`1`) or not (`0`, default) to enable multi-line input". Where it helps, add a sentence explaining what the default means, for example, "the default is `1`, meaning that multi-line input is enabled".

Set argument, option, and result *values* in code wherever they appear, not only the names: "`0` if the object is not an operator", "if `X` is `1`", "always reported as `0`". Counts and quantities stay plain: "0 or more names", "a 4-element vector". Where a table cell lists the alternative values of one element, separate them with commas rather than running them together.

When a system function is documented as two pages, one per form, each page reaches the other through an [organic link](#links) on the form itself ("the [dyadic form](#) closely emulates APL2"), not through a trailing "for the other form, see ...". The disambiguation page opens with a single sentence on what the function does, common to both forms, before naming either. Each form then gets an H2 that is the title of its page, so that the page's own table of contents lists the forms by name rather than by valence; under each, one sentence introducing that form ends with a colon and is followed by a short example. Do not link the heading itself: the table of contents entry and the heading would then carry the same words to different destinations, which reads as a mistake. Put the link in that sentence, on whatever selects the form, for example "[`⎕TALLOC 1`](#) reserves a range" or "[Monadic `⎕AT`](#) reports".

Introduce a function's arguments and result with consistent lead phrasing, for example, "`Y` is specified as either a character vector or a vector of character vectors", "The result `R` is a two-element vector consisting of ...", or "`X` must be omitted". Argument and result names (`X`, `Y`, `R`) are set in code spans wherever they appear, in prose as well as in code.

Refer to an item of an argument or result by the expression that selects it:

- If the array is simple and always a vector, use indexing: `Y[1]`, `Y[2]`, and so on.
- If any of its items can be nested, use _pick_: `1⊃Y`, `2⊃Y`, and so on. `Y[2]` is then an enclosure of the item rather than the item itself, and `1⊃Y` rather than `⊃Y` keeps the expression [independent of `⎕ML`](#apl-code).
- If the array can also be a scalar, write `⊃Y` instead of `1⊃Y` for its first item. `⊃Y` is the scalar itself when `Y` is a scalar, whereas `1⊃Y` and `Y[1]` signal `RANK ERROR`.

Where an argument or option takes a set of values, list them as "value – meaning" pairs (en-dash) and mark the default inline, for example:

- `0` – sub-directories are not scanned (default).
- `1` – sub-directories are scanned.

### Variant Options

A system function's variant options are documented under a "Variant Options" H2, with each option as an H3 named "Variant Option: `<Name>`". Set option names and their values in code font (`Wildcard`, `0`), open each with "The `<Name>` variant option ...", state the value constraints, and end with "The default is `<value>`." (state it plainly, not as "... if not specified"). Name the principal option explicitly ("The principal option is `Wildcard`"); if there is none, write "There is no principal option". List the principal option first: in the introductory line, in the summarising table, and among the H3 sections. State an absent option's assumed value, for example, "if `Unique` is not present, it is assumed to be `0`". 

Open the H2 with an introductory line that is consistent across all the system-function pages: name the _variant_ operator, list the options (in code font, with a serial comma), and link to a captioned summarising table by an empty cross-reference, for example, "`⎕FCHK` supports three variant options, `Repair`, `Task`, and `Force`, specified using the _variant_ operator [`⍠`](#), summarised in [](#variantoptionsforfchk), and described in detail beneath it. The principal option is `Repair`." Give that table a caption, "Table&#58; Variant options for `⎕FCHK` { #variantoptionsforfchk }". The table has the columns Variant Option, Value, and Effect, with one row per value. Mark the principal option with `<br><small>principal</small>` after its name and the default value with `<br><small>(default)</small>` after the value, and make the option's name a [row span](tables.md) over all of its rows: leave the Variant Option cell empty in each further row except the last, which holds `_-  -_`. An option whose value is open-ended, such as a name, a namespace, or any character, has a single row that describes the value, as `ProgressCallback` has on the `⎕NINFO` page. When most of a function's options are open-ended, as on the `⎕CSV` pages, a row per value would suit few of them; the table then has one row per option, with the columns Name, Meaning, and Default, the principal option (if there is one) first, and the others in alphabetical order. When several options share one H3, the heading stays singular: "Variant Option: `A`, `B`, and `C`".

When a function also accepts its variant options through a left argument, describe that argument in prose under "Left Argument", as the `⎕XML` and `⎕FCHK` pages do, not with a table of its items. Say that `X` is optional and specifies [variant options](#), and in what form, then that "The [`⍠`](#) operator is the recommended way to set these options; `X` is retained for backwards compatibility." Then state the rule that maps the items of `X` to the options, for example, "`'repair'` sets [`Repair`](#) to `1`, `'force'` sets [`Force`](#) to `1`, and `'rebuild'` sets [`Task`](#) to `'Rebuild'`".

In an example, force the display of a shy result with `⎕←`, not with `⊢` or `+`. Neither `⊢` nor `+` displays anything when the example is run under **dyalogscript**, and monadic `+` is _conjugate_, so it alters a complex result: `+2j3` is `2J¯3`.

## Deprecations

Describe a deprecated feature consistently:

- state that it has been deprecated and is scheduled for removal in a future release;
- do not date the deprecation with a version (avoid "from Version 16.0"); state what is true now;
- name the replacement (or the configuration parameter that reinstates the previous behaviour) and link to it;
- link to the relevant _Release Notes_ for guidance on identifying the deprecated usage in existing code.

For example: "`739⌶` has been deprecated and is scheduled for removal in a future release. Its functionality is now provided by [`⎕SYSTEM.Directories.Temp`](#)."

A feature that still works but is superseded or deprecated is written in one of three ways. What separates them is whether the feature is going away, and whether readers have to act before it does.

- Superseded but staying indefinitely: do not use an admonition. Name the newer feature in the flow of the text, as a positive statement of what that feature offers, for example "A newer system function, [`⎕ATX`](#), can be used instead: it is a superset of `⎕AT` that reports many more attributes, lets you choose which of them to report, and applies to any name, not only defined functions and operators."
- Retained for backwards compatibility, and possibly removed at some unspecified point: describe it with the fixed phrase "retained for backwards compatibility purposes" and, where it is an aside, present it in a `!!! Legacy "Legacy"` admonition. The box tells readers not to build on the feature.
- Scheduled for removal, with a call for action: present it in a `!!! Info "Information"` admonition, not a Legacy one, even when it would otherwise be a Legacy note. A call for action asks readers to do something before the feature goes, such as converting files or changing code, and a Legacy box would understate it. For example:

    ```
    !!! Info "Information"
        Component files that have both journalling and checksum properties set to `0` have been deprecated, and component files with this combination of properties are read-only. Dyalog Ltd recommends using [`⎕FPROPS`](#) to convert any such files to have different properties.
    ```

A Legacy box on a feature that is not going away reads as a warning that it is, which alarms readers and invites questions the documentation then has to answer. It also interrupts a page to say something that belongs in its narrative.

## Notes

Various icons are used in the documentation to emphasise specific material. Notes are also used to differentiate between operating-system-specific behaviour in cross-platform documents. See [Notes](./style.md#notes).

Do not overuse notes. Only use an admonition when the content is a genuine aside (a hint, a warning, a piece of information set apart from the main flow). Content that belongs in the main narrative should be written as an ordinary paragraph, not wrapped in an admonition. In particular, do not use a Warning for a condition that merely raises an error message (for example, giving a name in the wrong case); write it as an ordinary sentence.

## Links

Link to another page by its file path, including the `.md` extension, both within a sub-site (from one page to another in the same guide, for example, within the _Language Reference Guide_), as in `[Notes](../primitive-functions/notes.md)`, and between sub-sites (from one guide to another), as in `[⎕SIGNAL](../../language-reference-guide/system-functions/signal.md)`. The file is resolved and rewritten to the correct URL.

Punctuation that belongs to the sentence goes outside the link text, not inside it. Write "[Chromium Embedded Framework (CEF)](https://example.com)." rather than "[Chromium Embedded Framework (CEF).](https://example.com)". Link only the words that name the target, so a trailing full stop, comma, or closing bracket stays unlinked.

In a statement or expression, link only the keyword or name, not the whole statement. Keep the statement in one code element by writing it as HTML, with the link inside: `<code>[:Signature](signature.md) type ← fnname ...</code>` and `<code>[⎕ML](ml.md)←2</code>`, not ``[`:Signature type ← fnname ...`](signature.md)`` or ``[`⎕ML←2`](ml.md)``. Do not split the statement into adjacent code spans, as in ``[`:Signature`](signature.md) `type ← fnname ...` ``: that breaks one statement into two code elements, and the space between them is set in the body font. Markdown is still processed inside the `<code>` element, so the link keeps its `.md` form and MkDocs rewrites and checks it as usual; for the same reason, escape any `*`, `_`, or `<` in the statement.

Prefer organic links: put the link on the words of the sentence that name or describe the target, rather than adding words that point the reader to it. Do not append a parenthetical such as "(see [Name](#))", a clause such as ", which [Unrecovered Components](#) describes" or "as [Name](#) explains", or a sentence such as "For more information, see [Name](#)". Write "`R` is the numbers of [the components that the repair could not recover](#)", not "`R` is the numbers of the components that the repair could not recover, which [Unrecovered Components](#) describes". This applies to every link, whether to a section of the same page, another page, another guide, or an external site.

The PDF guides and cheat sheets of a release are published in the **files** directory of that release, with underscores in place of spaces, for example, `https://docs.dyalog.com/21.0/files/SALT_User_Guide.pdf`. The listing at `https://docs.dyalog.com/21.0/files/` shows which exist; confirm that a document is still published before linking it. The older form `https://docs.dyalog.com/latest/SALT%20User%20Guide.pdf` redirects to the v19.0 copy. From a documentation page, link a PDF relative to the page, so that each release links to its own copy. MkDocs does not rewrite such a link, so count one `../` for each level of the rendered URL below the version: `../../files/SALT_User_Guide.pdf` from `<guide>/<page>/`, and `../../../files/SALT_User_Guide.pdf` from `<guide>/<directory>/<page>/`.

Link the [Ride documentation](https://dyalog.github.io/ride/latest/) at the section that covers the topic, through its `latest` alias, for example, `https://dyalog.github.io/ride/latest/working_in_a_dyalog_session/#entering-apl-glyphs`, as an [organic link](#links) on the term in the sentence that needs it.

To refer the reader to the whole documentation set, link `https://www.dyalog.com/documentation/`, not the root of docs.dyalog.com.

## Miscellaneous

Full stops should be followed by a single space, not a double space. Do not put a space before a full stop or comma, including immediately after a code span.

Do not explain a convention that the Conventions page of the documentation defines, such as **[DYALOG]** for the installation directory, in a note or aside on another page; use it without comment.

When using a dash in a sentence, use an en-dash not a hyphen. Write a numeric range with an unspaced en-dash, for example, "1–2147483647".

Separate paragraphs with a single blank line. Do not leave two or more consecutive blank lines, as it makes the source messy.

Number footnotes in the order in which they are first referenced on the page. Better still, avoid footnotes: put essential information in the text and cut the rest.

Refer to files supplied under the installation directory using the `[DYALOG]` placeholder, for example, **[DYALOG]/ws/dfns.dws**.

Make sure visible (rendered) parentheses are balanced.

## Contributing

- Associate every pull request with an issue.
- Name a branch after the issue it addresses, as `<issue-id>-slug`.
- Close the issue from the merge message (`Closes #N`), not from a commit message.
- Run a spell checker over every page that you change before asking for review.
- A review comment that starts "Throughout" applies to the whole page, not only to the line it is attached to. Apply it everywhere on the page.

## Libraries: Operating System Differences

- Microsoft Windows: Dynamic Link Library (.dll)
- Linux or macOS: Shared library (.so or .dylib)
- AIX: Static library (.a)
