# Terminology

## Use and Avoid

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

"System function" is the umbrella term: use it even for the sub-categories, as a system variable or system constant is still a system function; this keeps the documentation consistent.

Name a context specifically: avoid the vague "In APL" and write, for example, "In the Session".

## Dyalog and Its Versions

"Dyalog":

- Dyalog = the product
- Dyalog APL = the language
- Dyalog Ltd = the company

Name a version as "Dyalog v" followed by the number, for example, "Dyalog v20.0" or "from Dyalog v14.1 onwards". Do not write "Version 14.1" alone, and do not write "Dyalog APL version 20.0", which names the language where the product is meant.

Write a version with a lowercase "v", for example, "v19.0", not "V19.0". The same applies to the versions of other products: "Ride v4", not "Ride 4" or "Ride D4".

## Casing of Names

Syntax:

- System functions should be written in uppercase, for example, ⎕OFF
- System commands should be written in uppercase, for example, )CLEAR
- User commands should be written in upper camel case, with user command groups wtirren in uppercase, for example, ]LINK.GetItemName
- Control words and the other keywords that start with a colon should be written with an initial capital, as the Editor displays them, for example, `:Using`, `:EndIf`, and `:Access`. A quotation of a line from an example keeps the casing of the example.
- Configuration parameters should be written in uppercase if cross-platform; some of them are written in mixed case on Microsoft Windows, although this not case sensitive so uppercase works there too. See the appropriate _Dyalog for `<operating system>` Installation and Configuration Guide_ for operating-system-specific casing if you're documenting a configuration parameter on a particular platform.

Write "variant operator" and "variant option" in lowercase (capitalised only at the start of a sentence), and italicise the operator itself as the _variant_ operator. Refer to an option as a "variant option", not a bare "variant".

Write the common nouns that name language concepts in lowercase, capitalised only at the start of a sentence: class, instance, interface, base class, namespace, method, property, field, event, constructor, destructor, and the like. They are ordinary nouns, not proper ones, and capitalising them mid-sentence gives them a weight they do not carry.

Name a specific entity by its name, in code font, and leave the concept noun in lowercase: write "the `Parrot` class", "an instance of `DomesticParrot`", and "the `BirdBehaviour` interface", not "the Parrot Class" or "Interface `BirdBehaviour`".

## Third-party Products

Legally, the owner of the product ought to be included the first time that a product is mentioned - this applies to every paragraph. For example, when writing about something that's on the Windows system, "Microsoft Windows" must be used the first time in the paragraph and just "Windows" can be used after that. However, if Windows is referred to in the subsequent paragraph, it needs to be "Microsoft Windows" again.

Write "Unix", not "UNIX", when referring generically to non-Windows systems: "UNIX" is a trademark and names the certified operating system rather than the family. Product names keep their own spelling, so AIX remains "AIX". "Unix" already covers macOS and Linux, so write "Unix" alone rather than "Unix and macOS" or "UNIX/macOS"; name macOS separately only where its behaviour differs, in which case it takes its own `macos` admonition.

## Placeholders and Conventions

Refer to files supplied under the installation directory using the `[DYALOG]` placeholder, for example, **[DYALOG]/ws/dfns.dws**.

Do not explain a convention that the Conventions page of the documentation defines, such as **[DYALOG]** for the installation directory, in a note or aside on another page; use it without comment.

## Libraries: Operating System Differences

- Microsoft Windows: Dynamic Link Library (.dll)
- Linux or macOS: Shared library (.so or .dylib)
- AIX: Static library (.a)
