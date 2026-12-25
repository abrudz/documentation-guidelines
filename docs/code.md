# APL Code and Examples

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

In an example, force the display of a shy result with `⎕←`, not with `⊢` or `+`. Neither `⊢` nor `+` displays anything when the example is run under **dyalogscript**, and monadic `+` is _conjugate_, so it alters a complex result: `+2j3` is `2J¯3`.

## Code Font

Inline code and code blocks render in APL font unless the class "language-nonAPL" is used.

Syntax highlighting is not enabled.

Use a code span for every APL glyph, system name, code identifier, and literal value, for example, `⎕IO`, `X`, `0`, `1`, and `'en'`. Within a single example, list, or table, treat comparable items consistently: do not put some in a code span and leave others in plain text. Render non-APL literals with the `language-nonAPL` class, for example, <code class="language-nonAPL">true</code>, <code class="language-nonAPL">false</code>, and <code class="language-nonAPL">null</code>. Choose the font by the token's language: APL names and expressions go in an APL code span, while foreign type, class, and interface names (for example, .NET types) go in `language-nonAPL`, and file names go in bold. Do not place a code span inside an `example`-class element; the combination renders badly.

## Inline Code

Inline, use `<code>[your code here]</code>` or single backticks `` `[your code here]` ``.

<p class="example">Example: APL code</p>

```html
The average of a vector (`+⌿÷≢`) is the sum divided by the tally.
```

<div class="example-output" markdown="1">

The average of a vector (`+⌿÷≢`) is the sum divided by the tally.

</div>>

<p class="example">Example: non-APL code</p>

```html
<code class="language-nonAPL">getpid()</code> is common to all Unix platforms.
```

<div class="example-output" markdown="1">

<code class="language-nonAPL">getpid()</code> is common to all Unix platforms.

</div>>

## Code Blocks

End the sentence that introduces a code block with a colon, not a full stop, so that the block reads as part of it. Where the sentence would otherwise end and a separate remark follows, join them with a semicolon and keep the colon at the end, as in "You can change MultiLine dynamically, using `⎕WS`:".

A code block contains code in one language only, and its fence carries the tag for that language: `apl` for [APL code blocks](code.md#apl-code-blocks) and `nonAPL` for [non-APL code blocks](code.md#non-apl-code-blocks). In an APL code block, indent each line of input by six spaces, as the Session does, and show output where the interpreter displays it, normally at the left margin.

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

### APL Code Blocks

Code blocks use triple backticks with "apl" (lowercase) to denote the language.

```apl
      3+⍳10
4 5 6 7 8 9 10 11 12 13
```

<p class="example">Example: Using backticks</p>

```````
```apl
      3+⍳10
4 5 6 7 8 9 10 11 12 13
```
```````

```apl
      3+⍳10
4 5 6 7 8 9 10 11 12 13
```

### Non-APL Code Blocks

Use triple backticks with "nonAPL".

<p class="example">Example: Using backticks</p>

``````
```nonAPL
>>> print("hello")   # Code block example
hello
```
``````

```nonAPL
>>> print("hello")   # Code block example
hello
```

## APL Code <span class="language-apl">+⌿÷≢⌹</span> in Titles

Try to avoid using APL code in headings – although it is rendered in APL font on the page, it is not rendered correctly in the navigation menus.

If it is essential, use `<span class="language-apl">` to add code to titles. 

<p class="example">Example</p>

```markdown
### APL Code <span class="language-apl">+⌿÷≢⌹</span> in Titles
```

## Examples

Examples are used to demonstrate the functionality discussed.

Introduce full examples with:

```
<h* class="example">Example</h*>
```

Where `<h*>` is a heading one level below the containing section. You must use an HTML `<h>` tag, both to include the `example` class and because headings written in HTML will not appear in the table of contents. Use "Example" for a single example and "Examples" when the section contains more than one.

Exception – if there are several consecutive examples illustrating different things, they can each be introduced with "Example: <text\>" if that helps to clarify things for the reader. Precede every example, and every example sub-heading, with a brief explanation of what it demonstrates; do not show output for its own sake. An example's label may carry a platform qualifier, for example, "Example (Microsoft Windows)".

!!! Info "Information"
    The examples in this document use `<div class="example-output" markdown="1">` to provide a grey background that distinguishes examples from normal text. However, we do not use this convention in our actual documentation.
```
<h3 class="example">Example</h3>

This is an example
```

<h3 class="example">Example</h3>

This is an example
