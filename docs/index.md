# Dyalog Documentation Guidelines

## Introduction

These guidelines collect a large number of rules, and no contributor is expected to remember or apply every one of them. Their purpose is to keep the documentation consistent, not to discourage you from contributing.

You are welcome to use AI tools to help you follow the rules: giving an assistant your draft together with the relevant parts of this guide is an effective way to find anything you have missed. Equally, if a contribution does not follow every rule, there is no need to worry, because Dyalog uses AI in the same way to make contributions compliant with these guidelines before they are published. Please focus on the content, and leave this final adjustment to Dyalog.

## How the Guidelines Are Organised

The guidelines are grouped by subject:

- [Language](language.md) and [Terminology](terminology.md) cover the words: spelling, grammar, punctuation, and the names of things.
- [Page Structure](structure.md), [Admonitions](admonitions.md), [APL Code and Examples](code.md), [Links](links.md), [Tables](tables.md), [Figures](figures.md), and [Formatting](formatting.md) cover how a page is put together.
- [Reference Pages](reference-pages.md) covers the conventions for configuration parameters and system functions.
- [Markdown and MkDocs](markdown.md) covers the source format and the site build.

## Contributing

- Associate every pull request with an issue.
- Name a branch after the issue it addresses, as `<issue-id>-slug`.
- Close the issue from the merge message (`Closes #N`), not from a commit message.
- Run a spell checker over every page that you change before asking for review.
- A review comment that starts "Throughout" applies to the whole page, not only to the line it is attached to. Apply it everywhere on the page.
