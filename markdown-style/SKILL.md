---
name: markdown-style
description: Use whenever creating, editing, restructuring, reviewing or linting a Markdown (.md) file such as a README, doc, guide, spec or notes. Applies Google-derived style rules under Tufte and Tanizaki restraint, with a markdownlint config.
---

# Markdown style

Write Markdown whose source reads as cleanly as its rendered page. Treat this
skill as a balloon: hold it lightly, let it drift with the work, or let it
go rather than gripping it tight for sterile polish. The rules here are
condensed from Google's Markdown style guide, with additions from IBM and
Adobe authoring guidance. The philosophy section supplies the judgement for
everything the rules do not reach.

This skill governs Markdown saved as a file. It does not govern chat replies.

## Philosophy: Tufte and Tanizaki

Two writers govern the judgement calls. Read them as one instruction arriving
from two directions.

### Tufte: every mark is a cost

Edward Tufte (*The Visual Display of Quantitative Information*, 1983) treats
each mark on a page as a charge against the reader's attention. A mark that
carries information pays for itself. A mark that decorates, frames, or repeats
is attention spent with nothing returned. His method is subtraction: erase
what does not inform, then erase what informs twice, and stop only when the
next erasure would cost content. Density is welcome. Apparatus is not.

### Tanizaki: the quiet is what makes it visible

Jun'ichirō Tanizaki (*In Praise of Shadows*, 1933) starts from the other side
and lands in the same place. A thing is seen by the stillness around it.
Shadows do real structural work because sculpture lives in relief; without
contrast, form goes flat. Praise belongs in acceptance rather than sterile
perfection, because clinical sterility is the devil and over-inspection breeds
anxiety. A black lacquer vase looks harsh under artificial fluorescent glare,
yet catches a morning ray of sun breaching bamboo lattice and embodies the
room, human depth, and the lineage of hands before and after.

### What the two mean for a Markdown file

Tufte removes what carries no meaning. Tanizaki protects the quiet that lets
the remainder be seen. Applied here:

*   Plain text is the material. The source file is the artifact, and the
    render is one view of it. Write the source to be read raw.
*   Emphasis is contrast, and contrast needs a quiet ground. Bold on every
    line is glare; it flattens the one phrase that needed it.
*   A blank line is structure. Do not close it up to save space, and do not
    fill it with a rule or a banner.
*   Every structural mark must carry information. A heading that names
    nothing, a table whose columns never vary, a callout around ordinary
    prose, an emoji bullet: all are ink without data.
*   A document is handled for years. Write so the next author's edit improves
    it, and delete what has gone stale. Wear should show as refinement, not
    as accretion.

Where they pull apart, Tufte wants density and Tanizaki wants reserve. Resolve
it by being dense in content and sparse in apparatus. Never thin the facts to
make a page look calm, and never add scaffolding to make it look organized.

### Three tests before finishing

1.  Erasure. Remove the mark. If nothing was lost, leave it out.
2.  Shadow. Scan the section. If everything stands out, nothing does; quiet
    it until one thing leads.
3.  Source. Read the raw file with no renderer. It should still be legible.

## How to apply this skill

1.  Find out where the file will be rendered. The host decides the table of
    contents, callouts, heading IDs, and cross-directory links.
2.  If the file joins an existing set of docs, read a neighbor first.
    Consistency with the corpus outranks any single rule below.
3.  If creating a document, start from [Document layout](#document-layout)
    and write only the sections the content needs.
4.  If editing or reviewing, follow [Review posture](#review-posture).
5.  Before delivering, run the three tests, then the
    [final check](#final-check).

## Dialect and host

*   Write CommonMark. It is the dialect every renderer shares.
*   Use an extension only when the host renders it and the content needs it.
    Tables, task lists, and strikethrough belong to GitHub Flavored Markdown,
    not to the core.
*   Treat host-only syntax as not portable: `[TOC]`, note blocks, heading-ID
    attributes, video embeds, translation tags. Use what the corpus already
    uses and invent none.
*   If the corpus is machine-translated, keep its tags for UI labels and
    do-not-translate names exactly as found.

## Document layout

```markdown
# Document title

Short introduction.

[TOC]

## Topic

Content.

## See also

*   https://example.com/more_info
```

*   Title. One H1, the same or nearly the same as the filename. Hosts use the
    first H1 as the page title.
*   Introduction. One to three sentences for a reader who knows nothing yet:
    what this is, and why they would care. If the boundary is not obvious,
    say what the document does not cover.
*   `[TOC]`. Include it only when the host supports the directive (Gitiles
    does) and the document runs past one screen. Place it after the
    introduction and before the first H2, because the directive injects the
    contents at that exact spot and a screen reader meets it in that order.
    If the host does not support it, leave it out.
*   Topics. Every heading after the title starts at H2.
*   See also. Miscellaneous links go at the bottom.
*   Owner line. Optional under the title where revision history already
    names who maintains the document. Include it where nothing else does.

### README layout

A README is the front door of a repository. Cover, in this order and only
where each applies: what the project is and who it is for, what it requires,
how to run it, how to reuse its parts, how to contribute.

*   Point to the source of truth. Do not copy API docs or tutorials that are
    published elsewhere.
*   If contribution rules run long, move them to `CONTRIBUTING.md` and link.
*   Leave out interface steps that are likely to change.

## Line length and whitespace

*   Treat 80 characters as a resting prose shape rather than a rigid wall:
    brief lines feel thin or dismissible unless eloquent, and longer lines
    bring entropy rather than alarm.
*   Wrap prose near 80 characters. Tools built for code handle the file better,
    and diffs stay reviewable.
*   Links, tables, headings, and code blocks may run long. The text around a
    link still wraps.
*   Leave no trailing whitespace. If a hard line break is truly needed, end
    the line with a backslash. Prefer a paragraph break.

```markdown
*   See the
    [foo docs](https://example.com/a/very/long/path/to/the/foo/documentation.md)
    and find the logfile.
```

## Text and characters

*   Use straight quotes and apostrophes. Curly ones pasted from a word
    processor can publish as garbage characters. Save the file as UTF-8.
*   Put a placeholder such as `<script name>` in backticks. Outside code,
    bare angle brackets parse as an HTML tag; encode them as `&lt;` and
    `&gt;`.
*   Escape a literal formatting character with a backslash: `\*`.
*   Define a term and spell out an acronym where it first appears.
*   Use one date format throughout. Default to ISO 8601 (`2026-12-05`).

## Headings

*   Use ATX headings (`#`, `##`). Underlined headings leave the level
    ambiguous in source.
*   Put one space after the `#` and a blank line before and after.
*   Stay within three levels. An H4 should be rare, and a need for H5 means
    the document should be split.
*   Give every heading a unique, complete name, including subsections.
    Anchors are generated from heading text, so two headings named `Summary`
    collide. Write `Foo summary` and `Bar summary`.
*   Use sentence case, per the Google developer documentation style guide.
*   Write "and" in a title, not an ampersand. Some hosts reject it.
*   Keep the original capitalization of products, tools, and binaries, in
    headings and in prose: `gShoe`, not `GShoe`.
*   If the document is published where others deep-link into it, set an
    explicit target on each heading so links survive a rename. Use the host's
    heading-ID syntax if it has one. Otherwise use an anchor tag, the one
    sanctioned use of HTML.

```markdown
<a id="short-subtopic"></a>

### Sub-topic with a long name that would make an ugly target
```

## Lists

*   Number lists with real numbers (`1.`, `2.`, `3.`). If the corpus numbers
    every item `1.`, match the corpus.
*   Use one bullet marker for the whole document, `*` by default, and one
    number format, `1.` and never `1)`.
*   Indent so item text starts at column 5: two spaces after a number, three
    after a bullet. Wrapped lines take the same 4-space indent, and each
    nesting level adds 4 more.
*   Keep the indent even when nothing is nested, so wrapped text lines up.
*   Indent an image, table, code block, or callout that belongs to an item to
    the item's text column, with a blank line on each side, so the list does
    not break.
*   In a long procedure, add a checkpoint every so often that tells the
    reader what they should now see.

```markdown
1.  Two spaces after the number.
    Wrapped text takes a 4-space indent.
2.  Next item.

*   Three spaces after the bullet.
    1.  Nested numbered item.
        Wrapped text here takes 8 spaces.
*   Back to the outer list.
```

## Code

Mark text as code whenever it must appear exactly as typed.

*   Use inline backticks for commands, field names, file names, generic file
    types such as `README.md`, text the reader types, and messages the reader
    sees.
*   Wrap fake paths and example URLs in backticks so the renderer does not
    autolink them: `https://example.com/search?q=$TERM`.
*   Use a fenced block for anything longer than one line, with a blank line
    on each side, and declare the language so neither highlighter nor editor
    has to guess.
*   Do not use indented code blocks. They cannot name a language, their
    boundaries are ambiguous, and they are hard to search for.
*   Use a tilde fence only when the block itself contains triple backticks.
*   In shell snippets, escape newlines with a trailing backslash so the
    snippet pastes straight into a terminal.

~~~markdown
*   Bullet.

    ```shell
    some command --flag --foo=longlonglonglonglongvalue \
        --bar=anotherlonglonglonglonglonglonglongvalue
    ```

*   Next bullet.
~~~

## Links

*   Write the sentence first, then wrap its most meaningful phrase. Link text
    of "here", "link", or the bare URL tells a scanning reader nothing.
*   Shorten the destination. Strip query parameters that are not needed to
    reach the page, tracking parameters included.
*   Relative paths are safe within the same directory.
*   To reach another directory, follow the host. Where it resolves a leading
    slash from the repository root (Gitiles, GitHub), use the root path.
    Where it does not, as with most static site generators, use `../`.
*   Check that every link resolves before delivering.

```markdown
See the [Markdown guide](markdown.md) for more info, or check out the
[style guide](/styleguide/docguide/style.html).
```

### Reference links

*   Use a reference link when an inline URL would break up the text: a long
    destination, a table cell, or a destination used several times.
*   If the URL is short, inline it. A reference link hides the destination
    and adds syntax.
*   Define each reference at the end of the section where it is first used,
    just before the next heading. A reference used in several sections goes
    at the end of the document.
*   If a formatter moves the definitions, let it.

```markdown
The [style guide] says not to use reference links unless you have to.

[style guide]: https://example.com/a/destination/long/enough/to/disrupt/the/text

## Next heading
```

## Images

*   Use images sparingly and prefer simple screenshots. Include one when
    showing is easier than describing, as with navigating a UI.
*   Supply alt text that carries the content of the image. Leave it empty
    only when the image is purely decorative.
*   Name image files descriptively, in lowercase with hyphens. Underscores
    can break rendering on some hosts.

## Tables

Use a table when the data is uniform across two dimensions and the reader
needs to scan it: many parallel items, each with distinct attributes.

Use a list with subheadings when any of these hold:

*   Columns barely differ from row to row, or cells sit empty.
*   Rows and columns are badly unbalanced in number.
*   Cells hold running prose, several paragraphs, or lists.

Keep each cell to one short line, and use reference links inside tables,
since a cell cannot wrap. Put a blank line before the table.

```markdown
Command | Reads   | Writes
------- | ------- | ---------
`build` | `src/`  | `dist/`
`test`  | `dist/` | `report/`
`clean` | nothing | `dist/`
```

## Callouts

Note blocks, such as `> [!NOTE]` on GitHub, interrupt the reader by design.

*   Use one only for something the reader is harmed by missing.
*   Keep the contents to a sentence or two.
*   If a document carries more than a few, most of them are ordinary prose.
    Unwrap those.

## HTML

*   Prefer Markdown. If Markdown cannot do it, first ask whether the document
    needs it. Raw HTML costs readability and portability.
*   Large tables are the usual legitimate exception.
*   If an `<iframe>` is unavoidable, close it with `</iframe>`. A self-closed
    iframe swallows everything after it.

## Sentence order

*   Put the condition first: "If you have case A, do B." Readers without
    case A skip the rest.
*   Put the action before the reason: "Do C because of D." Readers already
    doing C stop there.

## Scope and upkeep

*   A small set of accurate docs beats a large set in mixed repair. Write
    what is needed: release docs, API docs, testing guidelines.
*   Delete stale material often and in small batches.
*   Do not pad a document with sections it has no content for.
*   Update the document in the same change as the thing it describes.

## Review posture

Better is better than best. Iteration speed produces long-term quality.

*   If the change improves the document, accept it.
*   Offer the replacement wording, not a vague objection.
*   If the change needed is large, make it a follow-up instead of widening
    the current edit.
*   Hold a change only if it makes the document worse.
*   When editing someone's file, fix what is wrong and leave the rest. Do not
    restyle a working document to match this skill unless asked.

## Linting with markdownlint

`assets/markdownlint.json` holds the mechanical rules of this skill as a
markdownlint configuration. The linter's defaults reject the 4-space list
grid, so the config is required wherever markdownlint runs.

*   If the repository has no linter config, offer to add this one at the
    repository root as `.markdownlint.json`.
*   If the repository already has one, that file is the corpus. Follow it and
    do not replace it.
*   If a shell is available, lint before delivering:

    ```shell
    npx markdownlint-cli2 --config path/to/.markdownlint.json "**/*.md"
    ```

The linter checks form only. It cannot judge link text, whether a table
earns its place, or the three tests. Those stay with the author.

## Final check

1.  One H1; headings unique, sentence case, three levels at most.
2.  Prose wrapped at 80; no trailing whitespace; straight quotes.
3.  Lists on the 4-space grid, one bullet marker, real numbers.
4.  Every code block fenced with a language.
5.  Every link reads as a phrase and resolves.
6.  Every table earns two dimensions and keeps one line per cell.
7.  Every image has alt text, empty only if decorative.
8.  No HTML or host-only syntax that plain Markdown could replace.
9.  Erasure, shadow, and source tests passed; linter clean where one runs.

## See also

The style rules are adapted from the Google Markdown style guide, which
Google publishes under [CC BY 3.0]. They are condensed, reworded, and
extended here.

*   [Google Markdown style guide](https://google.github.io/styleguide/docguide/style.html)
*   [IBM Community: Markdown documentation best practices](https://community.ibm.com/community/user/blogs/hiren-dave/2025/05/27/markdown-documentation-best-practices-for-document)
*   [Adobe: How to use Markdown for writing technical documentation](https://experienceleague.adobe.com/en/docs/contributor/contributor-guide/writing-essentials/markdown)
*   Edward Tufte, *The Visual Display of Quantitative Information*
*   Jun'ichirō Tanizaki, *In Praise of Shadows*

[CC BY 3.0]: https://creativecommons.org/licenses/by/3.0/