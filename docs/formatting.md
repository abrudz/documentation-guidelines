# Formatting

## Italics

Use italics when:

- introducing a new term, or using a defined technical term as a gloss, for example, a *shy* result, a *lossy* conversion, the *prototype*, a *pass-through* value. Mark the term with italics, not quotation marks, for example, "This feature is known as *pass-through localisation*"
- naming a function or operator by its English name
- an algebraic term is being used instead of the number, then it should be italicised to distinguish it from the postscript, for example, "the ith term" or "the nth time".

When naming a primitive, give its English name in italics followed by its glyph in a code span, and link the first mention to the primitive's page, for example, [*format* (`⍕`)](#). Name any other glyph the same way, dropping the link where there is no page to link to, for example, "_quad_ (`⎕`)" rather than "the Quad symbol".

Italics are denoted by single asterisks or underscores surrounding the text.

``` { .example}
The word *asterisks* is italicised.

The word _asterisks_ is italicised.
```

The word *asterisks* is italicised.
{ .example-output }

## Bold

Bold text is denoted by double asterisks surrounding text.

Bold text is used for:

- file names
- file paths
- directory and folder names
- file extensions
- configuration parameter names (for example, **edit_first_x**)
- UI components such as menus, menu items, tabs, dialog boxes, checkboxes, and field labels (but not buttons)

``` { .example }
Go to the **file** menu
```

Write a path through menus, tabs or dialog boxes as its successive items in bold, separated by a greater-than sign with a space on each side, and reproduce each label exactly as the software shows it, including any trailing ellipsis: **Options** > **Configure...** rather than `Options/Configure/Keyboard Shortcuts`.

Go to the **file** menu
{ .example-output}

Do not use bold to emphasise ordinary words in running text; reserve it for the categories above.

## Command Codes and Keys

When referring to keyboard shortcuts, such as those controlled by `⎕KL` on Microsoft Windows, put the code in angle brackets and make it bold.

Closing angle brackets must be escaped with a backslash (e.g. `**<keycode\>**`). This applies to any literal `<` in prose, not only keycodes: escape it as `&lt;`, because unescaped angle-bracket content is silently stripped as an HTML tag when rendered. Introduce a command by its italicised English name followed by the bold command code in parentheses, then use the bold code alone thereafter, for example, "the *Reformat* command (**<RD\>**)".

Example
{ .example}

```
**<TC\>** is the command code for trace.
```

**<TC\>** is the command code for trace.
{ .example-output}

## Keyboard Keys

Use the `<kbd>` tag to refer to keys. This is a case where using HTML markup is unavoidable.

example
{ .example}

```
Press the <kbd>Enter</kbd> key.
```

Press the <kbd>Enter</kbd> key.
{ .example-output}

## Icons

Sometimes it is relevant to include an icon. For example, when describing a combination of key presses.

Icons are included using a special name surrounded by colons.

Here is the list of icons used in our documentation.

- Apple icons:
    - Apple key: :material-apple: (`:material-apple:`)
    - Command Key: :material-apple-keyboard-command: (`:material-apple-keyboard-command:`)
    - Option key: :material-apple-keyboard-option: (`:material-apple-keyboard-option:`)
- Windows Key: :fontawesome-brands-windows: (`:fontawesome-brands-windows:`) 

<p class="example">Example</p>

```
Use <kbd markdown="1">:material-apple-keyboard-command:</kbd> + <kbd>C</kbd> to copy text
```

<div class="example-output" markdown="1">
Use <kbd markdown="1">:material-apple-keyboard-command:</kbd> + <kbd>C</kbd> to copy text
</div>>
