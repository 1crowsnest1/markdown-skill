# markdown-style

An agent skill for writing and reviewing Markdown files. It applies a
condensed set of style rules under two governing ideas: Edward Tufte's
subtraction and Jun'ichirō Tanizaki's restraint. It ships with a markdownlint
configuration that enforces the mechanical rules.

## What the skill covers

*   Philosophy. Every mark must carry information, and what remains needs
    quiet around it. Three tests make this operative: erasure, shadow, and
    source.
*   Rules. Document layout, line length, characters, headings, lists, code,
    links, images, tables, callouts, HTML, and sentence order.
*   Practice. Corpus consistency first, a light review posture, and a final
    check before delivery.

## Repository contents

*   `markdown-style/SKILL.md` is the skill.
*   `markdown-style/assets/markdownlint.json` is the linter configuration
    the skill hands out.
*   `.markdownlint.json` is the same configuration, applied to this
    repository.
*   `LICENSE` is the MIT license.

## Install the skill

If you use Claude Code, copy the `markdown-style` folder into
`~/.claude/skills/` for personal use, or into `.claude/skills/` inside a
project.

```shell
git clone <this repository's URL>
cp -r markdown-style-skill/markdown-style ~/.claude/skills/
```

Other agents that read the Agent Skills format can load the same folder.

## Use the linter configuration

The linter's defaults reject the 4-space list grid this skill uses, so the
configuration is required wherever markdownlint runs.

```shell
cp markdown-style/assets/markdownlint.json /path/to/repo/.markdownlint.json
cd /path/to/repo
npx markdownlint-cli2 "**/*.md"
```

The linter checks form only. Link text, table judgement, and the three tests
stay with the author.

## Status

Revision 2, 2026-12-04. The skill and this README lint clean under the
shipped configuration. The skill has not yet been evaluated against a body of
real documents.

## Credits

The style rules are adapted from the
[Google Markdown style guide](https://google.github.io/styleguide/docguide/style.html),
which Google publishes under [CC BY 3.0]. They are condensed, reworded, and
extended here.

Further practices are drawn from:

*   [Markdown documentation best practices](https://community.ibm.com/community/user/blogs/hiren-dave/2025/05/27/markdown-documentation-best-practices-for-document),
    by Hiren Dave, IBM Community.
*   [How to use Markdown for writing technical documentation](https://experienceleague.adobe.com/en/docs/contributor/contributor-guide/writing-essentials/markdown),
    Adobe.

The philosophy rests on Edward Tufte, *The Visual Display of Quantitative
Information*, and Jun'ichirō Tanizaki, *In Praise of Shadows*.

[CC BY 3.0]: https://creativecommons.org/licenses/by/3.0/

## License

This repository's own text and configuration are released under the MIT
license. See `LICENSE`. The rules adapted from Google's guide carry the
attribution above.
