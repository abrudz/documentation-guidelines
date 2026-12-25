# Admonitions

## When to Use an Admonition

Various icons are used in the documentation to emphasise specific material. Notes are also used to differentiate between operating-system-specific behaviour in cross-platform documents. See [Notes](#types).

Do not overuse notes. Only use an admonition when the content is a genuine aside (a hint, a warning, a piece of information set apart from the main flow). Content that belongs in the main narrative should be written as an ordinary paragraph, not wrapped in an admonition. In particular, do not use a Warning for a condition that merely raises an error message (for example, giving a name in the wrong case); write it as an ordinary sentence.

## Creating an Admonition

Notes are implemented as MkDocs [admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/).

They are denoted by three exclamation marks followed by the note type and title text. On subsequent lines, note content is indented by four spaces.

We use a fixed set of admonition types for consistency.

**Do not forget** to include the title text. The title text must be as shown below.

## Types

### General Types

Notes are used to highlight important information.

- Hints and Recommendations
    
    Hints, tips, best practice and recommendations from Dyalog Ltd

    ``` { .example}
    !!! Hint "Hints and Recommendations"
        If both DOSLimit and BufferSize are set, then the smaller value applies. Dyalog Ltd recommends using a modest BufferSize and not setting EnableBufferSizeHttp to ensure that abnormally large headers are not processed, then setting an appropriate DOSLimit to accommodate the expected size messages.
    ```

    <div class="example-output" markdown="1">

    !!! Hint "Hints and Recommendations"
        If both DOSLimit and BufferSize are set, then the smaller value applies. Dyalog Ltd recommends using a modest BufferSize and not setting EnableBufferSizeHttp to ensure that abnormally large headers are not processed, then setting an appropriate DOSLimit to accommodate the expected size messages.
    
    </div>

- Information

    Highlighting material of particular significance or relevance, including a call for action about functionality that is scheduled for removal; see [Deprecations](#deprecated-and-superseded-features)

    <p class="example">example</p>

    ```
    !!! Info "Information"
        The .NET interface only works with the Unicode edition of Dyalog; Classic edition is not supported.
    ```

    <div class="example-output" markdown="1">

    !!! Info "Information"
        The .NET interface only works with the Unicode edition of Dyalog; Classic edition is not supported.
    
    </div>

- Warning

    Warnings about actions that can impact the behaviour of Dyalog or have unforeseen consequences

    <p class="example">example</p>

    ```
    !!! Warning "Warning"
        The structure under the SALT directory must not be modified and the five sub-directories must not be renamed.
    ```

    <div class="example-output" markdown="1">

    !!! Warning "Warning"
        The structure under the SALT directory must not be modified and the five sub-directories must not be renamed.
    
    </div>

- Legacy

    Legacy information pertaining to behaviour in earlier releases of Dyalog, or to functionality that is retained for backwards compatibility but might be removed at some point. Functionality that is superseded yet staying indefinitely does not take this note, and functionality that is scheduled for removal, with a call for action, takes an Information note instead; see [Deprecations](#deprecated-and-superseded-features)

    <p class="example">example</p>

    ```
    !!! Legacy "Legacy"
        Although .dyapp files are supported for backwards compatibility, Dyalog Ltd recommends launching the interpreter directly from any APL source or configuration file (functionality introduced with Dyalog version 18.0) rather than through the now-superseded .dyapp file mechanism.
    ```

    <div class="example-output" markdown="1">

    !!! Legacy "Legacy"
        Although .dyapp files are supported for backwards compatibility, Dyalog Ltd recommends launching the interpreter directly from any APL source or configuration file (functionality introduced with Dyalog version 18.0) rather than through the now-superseded .dyapp file mechanism.
    
    </div>

### Operating-system Types

Notes are also used to differentiate between operating-system-specific behaviour in cross-platform documents:

- Dyalog on Linux

    Behaviour specific to Dyalog on Linux

    <p class="example">example</p>

    ```
    !!! linux "Dyalog on Linux"
        The MyUCMDs directory is located directly under the **$HOME** directory
    ```

    <div class="example-output" markdown="1">

    !!! linux "Dyalog on Linux"
        The MyUCMDs directory is located directly under the **$HOME** directory
    
    </div>

- Dyalog on Unix

    Behaviour specific to Dyalog on Unix

    <p class="example">example</p>

    ```
    !!! unix "Dyalog on Unix"
        By default, the cache file is located in **$HOME/.dyalog/**
    ```

    <div class="example-output" markdown="1">

    !!! unix "Dyalog on Unix"
        By default, the cache file is located in **$HOME/.dyalog/**
    
    </div>

- Dyalog on macOS

    Behaviour specific to Dyalog on macOS

    <p class="example">example</p>

    ```
    !!! macos "Dyalog on macOS"
        By default, the cache file is located in **Users/<name\>/.dyalog/**
    ```

    <div class="example-output" markdown="1">

    !!! macos "Dyalog on macOS"
        By default, the cache file is located in **Users/<name\>/.dyalog/**
    
    </div>

- Dyalog on Microsoft Windows

    Behaviour specific to Dyalog on Microsoft Windows

    <p class="example">example</p>

    ```
    !!! windows "Dyalog on Microsoft Windows"
        By default, the cache file is located in **Documents\\Dyalog APL <version> Files\\**
    ```

    <div class="example-output" markdown="1">

    !!! windows "Dyalog on Microsoft Windows"
        By default, the cache file is located in **Documents\\Dyalog APL <version> Files\\**
    
    </div>

For behaviour specific to Dyalog on AIX, use the `unix` admonition type with the title "Dyalog on AIX": `!!! unix "Dyalog on AIX"`.

## Placement

Place a warning about temporary or experimental (I-beam) functionality at the top of its page.

Present a glyph's Classic-edition replacement in an `!!! Info "Information"` admonition, for example, noting that `⍛` is unavailable in Classic edition and that the *behind* operator is represented by `⎕U235B` instead.

## Deprecated and Superseded Features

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
