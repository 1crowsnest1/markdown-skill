# Markdown style skill

```text
%        e   e                    888         888
%       d8b d8b     ,"Y88b 888,8, 888 ee  e88 888  e88 88e  Y8b Y8b Y888P 888 8e
%      e Y8b Y8b   "8" 888 888 "  888 P  d888 888 d888 888b  Y8b Y8b Y8P  888 88b
%     d8b Y8b Y8b  ,ee 888 888    888 b  Y888 888 Y888 888P   Y8b Y8b "   888 888
%    d888b Y8b Y8b "88 888 888    888 8b  "88 888  "88 88"     YP  Y8P    888 888
%
%
%                       dP"8   d8             888
%                      C8b Y  d88   Y8b Y888P 888  ,e e,
%                       Y8b  d88888  Y8b Y8P  888 d88 88b
%                      b Y8D  888     Y8b Y   888 888   ,
%                      8edP   888      888    888  "YeeP"
%                                      888
%                                      888
```

Write and review Markdown that reads **as cleanly in source as on the page**.
Treat this skill as a balloon: hold it lightly, let it drift with the work,
or let it go rather than gripping it tight for sterile polish.

`markdown-style` is an agent skill. It gives the agent:

*   A condensed rule set for layout, line length, headings, lists, code,
    links, images, tables, callouts, and HTML.
*   A governing philosophy from Edward Tufte and Jun'ichirō Tanizaki—covering
    erasure, relief, acceptance over sterility, and lineage—with three
    tests that make it operative: erasure, shadow, and source.
*   A markdownlint configuration that enforces the mechanical rules.

## Why this exists

Markdown that renders acceptably can still be hard to read raw: bold on every
line, tables holding prose, headings that name nothing, lists on three
different indents. A style guide fixes that only if the author remembers it.
This skill puts one rule set in front of the agent every time it touches a
Markdown file, and ships a linter configuration so the mechanical part is
checked, not recalled.

## Installation

```shell
git clone https://github.com/1crowsnest1/markdown-skill.git
cp -r markdown-skill/markdown-style ~/.claude/skills/
```

That installs the skill for personal use in Claude Code. For a single
project, copy the folder into `.claude/skills/` inside the project. Other
agents that read the Agent Skills format can load the same folder.

## Usage

Ask the agent to write, edit, or review a Markdown file. The skill loads when
the task matches.

```text
Write a README for this repository.
Review docs/setup.md against the style rules and fix what is wrong.
Add the markdownlint config to this repo and lint the docs.
```

### Linter usage

The linter's defaults reject the 4-space list grid this skill uses, so the
configuration is required wherever markdownlint runs.

```shell
cp markdown-style/assets/markdownlint.json /path/to/repo/.markdownlint.json
cd /path/to/repo
npx markdownlint-cli2 "**/*.md"
```

The linter checks form only. Link text, table judgement, and the three tests
stay with the author.

### Repository layout

```text
markdown-skill/
  README.md
  LICENSE
  markdown-style/
    SKILL.md
    assets/
      markdownlint.json
```

## Linter rules

Rule  | Setting       | Meaning
----- | ------------- | -----------------------------------------------
MD003 | `atx`         | Headings use `#`, never underlines
MD004 | `asterisk`    | One bullet marker throughout
MD007 | `indent: 4`   | Nested bullets sit on the 4-space grid
MD009 | no breaks     | No trailing whitespace, including as a line break
MD013 | `80`          | Prose wraps near 80; code, tables, headings exempt
MD029 | `ordered`     | Lists carry real numbers
MD030 | `3` and `2`   | Spaces after a bullet and after a number
MD033 | `a` only      | No HTML except anchor targets
MD046 | `fenced`      | No indented code blocks
MD048 | off           | Tilde fences allowed for nested examples

## Status

Revision 3, 2026-12-05. Updated with the balloon preface posture,
Tanizaki notes on relief, acceptance, sterility, and lineage, and the
`MARLOWE STYLE` `%` banner in the README. The skill and this README lint
clean under the shipped configuration. The skill has not yet been evaluated
against a body of real documents.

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

## Topics

`markdown` · `agent-skills` · `claude` · `claude-code` · `style-guide` ·
`markdownlint` · `technical-writing` · `documentation` · `tufte` ·
`tanizaki` · `balloon`

## License

MIT – see [LICENSE](LICENSE). The rules adapted from Google's guide carry the
attribution above.