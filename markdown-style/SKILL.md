---
name: markdown-style
description: Use whenever creating, editing, restructuring, reviewing or linting a Markdown (.md) file such as a README, doc, guide, spec or notes. Applies Google-derived style rules under Tufte and Tanizaki restraint, with a markdownlint config.
---

# Markdown style

This skill is a guide; treat it as a balloon. Hold it lightly, let it
drift with the work, or let it go rather than gripping it tight for sterile
polish. Let the form settle naturally: brief lines read thin unless
eloquent, and long lines bring entropy, not alarm.

Write Markdown whose source reads as cleanly as its rendered page. The rules
here are condensed from Google's Markdown style guide, with additions from
IBM and Adobe authoring guidance. The philosophy section supplies the
judgement for everything the rules do not reach.

This skill governs Markdown saved as a file. It does not govern chat replies.

## Philosophy: Tufte and Tanizaki

Two writers govern the judgement calls. Read them as one instruction arriving
from two directions.

### Tufte: every mark is a cost

Edward Tufte (*The Visual Display of Quantitative Information*, 1983) treats
each mark on a page as a charge against the reader's attention. A mark that
carries information pays for itself. His method is subtraction: erase what
does not inform, then erase what informs twice, stopping where the next cut
removes meaning. Density belongs in the content; weight belongs in the
structure—like a da Vinci bridge holding load through clean geometry, or
honest brutalist concrete showing how the thing is built.

### Tanizaki: acceptance, relief, and lineage

Jun'ichirō Tanizaki (*In Praise of Shadows*, 1933) locates form in light,
relief, and lived room. Shadows do structural work: sculpture lives in the
relief, and contrast requires shadow to hold form. Acceptance and lived
presence give a surface depth; even graffiti or raw marks carry human trace
when the room has grain and room to breathe. A black lacquer vase that looks
harsh under artificial fluorescents can catch a morning ray of sun through
bamboo lattice and embody its room, time, and human depth—honoring the
path of those who came before and those who will come after.

### What the two mean for a Markdown file

Tufte gives the substance and load-bearing frame. Tanizaki gives the relief,
quiet ground, and lived trace that let the remainder be seen. Applied here:

*   Plain text is the material. The source file is the artifact, and the
    render is one view of it. Write the source to be read raw.
*   Emphasis is contrast, and contrast needs a quiet ground. Bold sets the
    one phrase that leads against calm surroundings.
*   A blank line is structure. Keep blank lines open around blocks and
    sections to give the eye room.
*   Every structural mark carries information: a heading names the subject,
    a table organizes uniform two-dimensional data, and a callout marks a
    consequence worth stopping for.
*   A document is handled for years. Write so the next author's edit improves
    it, keeping edits focused on what is active and current.

Where they meet, content stays dense and apparatus stays light:
structural weight comes from clear relationships and real data, while quiet
space and honest wear give the page room to breathe.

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

*   [https://example.com/more_info](https://example.com/more_info)