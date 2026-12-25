# Language

## Spelling and Register

The documentation uses U.K. English for spellings and grammar.

Abbreviations should not be used (for example, shouldn't, can't, won't) and neither should emoticons.

Address the reader as "you". Do not write in the first person: "you will see later that ..." rather than "we shall see later that ...".

Language style will vary between documents. For example, the Language Reference Guide needs to be very precise and official whereas a User Guide can include less formal statements such as "You might notice that...".

## Tense and Currency

Describe behaviour in the present tense: "clicking the column heading sorts the list", not "will sort the list". The future tense is acceptable where it reads more naturally, or where it is genuinely about something that happens later.

State what is true now, not how it came to be. Prefer "X is also known as Y" to "X was previously (or formerly) called Y". The only exception is when history explains why current behaviour departs from a standard; there a brief note is warranted, for example, "in its initial implementation Dyalog evaluated this left-to-right because ...".

Try to make documents future-proof (especially with respect to dates/version numbers, "coming soon", and so on). Variables can help with this!

Document what the product does now, not what Dyalog Ltd plans or intends: remove statements such as "over time Dyalog intends to make Ride the default interface".

## Clear Sentences

Although the documents are not currently translated, they should be written as if they could be. That means consideration of the language used...can it be understood and translated unambiguously? For example, "configure" should be used rather than "set up" as "set up" can be misunderstood. This might sound silly, but translation is not always done in context, and people can put single words into Google Translate (for example) and get random results! Idioms, colloquialisms, and foreign expressions (including Latin) should also be avoided; for example, use "exactly" or "precisely" rather than the Latin "verbatim", and "appears" rather than "springs into view".

Write so that a sentence cannot be misread. Avoid "so" when you mean "therefore", which is ambiguous; use "therefore", "meaning that", or another unambiguous connective. Set connectives such as "therefore" and "that is" off with commas, for example, "the setting is, therefore, still in effect". Write "the only" to state that something is unique: "`⎕TRAP` is the only system variable that ...", not "the one system variable that ...", which reads as informal and can be taken as a count.

Do not join a statement to its consequence or its explanation with ", so" or a colon in running prose. End the sentence and begin the next with a connective that names the relationship: write "A line break is a separator. This means that a parenthesis continues onto the next line", not "A line break is a separator, so a parenthesis continues", and "A dfn does not fix. Instead, `⎕FX` returns an integer", not "A dfn does not fix: `⎕FX` returns an integer". A colon still introduces a code block, a list, or a table.

Put "However," at the start of its sentence, not inside it: "However, an opening parenthesis on one line ...", not "An opening parenthesis on one line, however, ...".

Do not let "one" stand for a noun from earlier in the sentence; repeat the noun. Write "lines that would each give an error run together without generating an error", not "... run together without one".

Do not open a sentence with an ambiguous "It ..."; start with "This ..." or the specific noun so the subject is clear.

Do not use minimising filler such as "simply", "just", or "merely"; state the step plainly. Drop "actually" and "in fact" where the sentence already carries the contrast, for example, in "however, the event is actually reported by each page". Drop intensifiers that add nothing to a statement that is already absolute: "the same effect", not "exactly the same effect".

Do not preface a sentence with "Note that" or "Note also that", nor say "in order to" where "to" suffices; state the point directly.

Gloss a short code or abbreviation the first time it is shown, for example, "if `Format` is `'D'` (which stands for *Data*)".

Keep the phrasing of parallel items consistent: entries in a list, rows in a table, or the descriptions of two related things should share the same structure and wording so the reader can compare them easily.

## Word Choice

Use "that" to introduce a restrictive clause and "which" for a non-restrictive one, and do not set off with commas a phrase the sentence needs: in "Localising it by naming it in a function header gives it an empty value", the phrase says which localising is meant, and commas round it would mark it as removable and separate the subject from its verb. Use "if" for a condition and "whether" for a choice between alternatives. Prefer "when" for a situation that will occur and "if" for a genuine condition; avoid "where" for either.

Write "whether" rather than "whether or not"; keep "or not" only where both values are given, as in "whether (`1`) or not (`0`)".

Do not use "for example" and "and so on" in the same list: give a few examples or trail off with "and so on", but not both.

Write "prevent it from being invoked", not "prevent it being invoked".

Best practice:

|**Use**|**Avoid**|
|---|---|
|can, might|may|
|want|wish|

## Punctuation and Capitalisation

Use the Oxford (serial) comma before the final item in a list of three or more items, for example, "the major release, minor release, and build number". Do not put a comma before "and" (or "or") when it joins only two items; the serial comma is only for lists of three or more.

Set an introductory subordinate clause off with a comma, for example, "If `Ragged` is not set, then ...", "..., even if ...", and open a consequence with "Similarly, ...".

Set off a coordinated phrase that interrupts a sentence with a comma on each side, for example, "might not be reused immediately, and might never be reused, depending on ...". Where "and" adds a separate point to a long clause, put a comma before it: "directives used by the Dyalog .NET Compiler, and are specific to Dyalog". Do not separate a closing phrase that says how something is done from its verb: write "resize the pane by dragging its title bar", not "resize the pane, by dragging its title bar".

Hyphenate a compound modifier before the noun it qualifies, and leave its elements in lowercase: "operating-system-specific conventions", "a well-established convention". Without the hyphens the reader has to work out which words group together.

Do **not** use an apostrophe when pluralising an acronym ("CPU's today are..." = WRONG)

Full stops should be followed by a single space, not a double space. Do not put a space before a full stop or comma, including immediately after a code span.

When using a dash in a sentence, use an en-dash not a hyphen. Write a numeric range with an unspaced en-dash, for example, "1–2147483647".

Make sure visible (rendered) parentheses are balanced.

Do not use capitalisation for emphasis: write "only", not "ONLY". The same applies to a term set in capitals to mark it as a term: write "the session", "an external array", and "`⎕FCOPY` compacts the file", italicising the term on first use if it needs marking, rather than "SESSION", "EXTERNAL ARRAY" and "APL COMPACTS".

## Numbers

### Ordinal Numbers

**NOTE:** The documentation, like the default Dyalog Session, uses an index origin of 1.

Ordinal numbers:

- should have postscripts rather than superscripts as superscripts can be hard to read, for example, 3rd.
- should be written as numbers rather than words when referring to something that is 11 or greater OR that is in a list, for example, "the 75th element in the vector" or "the 4th line of code"
- should be written as words rather than numbers when referring to something that is 10 or smaller AND not part of a list, for example, "the first time you do this" or "on the sixth day".

If an algebraic term is being used instead of the number, then it should be italicised to distinguish it from the postscript, for example, "the _i_th term" or "the _n_th time".

### Imaginary Numbers

The imaginary part should be prefixed with a capital letter J (that is how the session returns it), for example, 0J4.

## Acronyms

Industry-standard abbreviations and acronyms can be used without explanation, for example, HTTP or XML.

When you use an acronym that is not an industry standard for the first time, write the full word or phrase in its entirety and then enclose its abbreviation or acronym in parentheses. Afterwards, use the abbreviation or acronym alone. For example, "...the Dyalog Remote Communicator (DRC). The DRC can be...". When you expand an acronym, capitalise the letters that form it to show its origin, for example, "Globally Unique IDentifier (GUID)".
