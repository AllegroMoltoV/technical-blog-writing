# Evidence-Based Technical Blog Writing

[![a11v lab](https://a11v.dev/badge.svg)](https://a11v.dev/technical-blog-writing)

Turn logs and experiments into a technical post with a specific reader, a defensible headline and a practical next step. Revise the whole argument when a new run changes the finding.

## Try it

Copy [the skill folder](skills/technical-blog-writing/) into your agent's skills directory, keeping the folder name and its contents together. For a project install, use `.agents/skills/technical-blog-writing/` in Codex or `.claude/skills/technical-blog-writing/` in Claude Code. Start a fresh session.

> Draft a technical blog post for build engineers. Cache off took 42 s on a cold worker. Cache on took 11 s on a warm worker. What should we test next?

Expect a headline about comparing cache settings, the two observations with worker state intact and a matched test. A faster warm run alone cannot establish the cache benefit.

See the [worked example](skills/technical-blog-writing/references/example.md).

## Access

Use a supplied glossary for product names. Drafting does not grant access to editing services or publishing accounts.

Works with supplied material. Share only publishable excerpts or label sensitive material clearly. Source checks require access to those sources. The skill does not publish articles. No scripts, credentials or companion skills required.

[MIT license](LICENSE)

---

<img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-light.svg#gh-light-mode-only" alt="a11v lab" width="120"><img src="https://raw.githubusercontent.com/AllegroMoltoV/a11v-dev/main/site/assets/logo-on-dark.svg#gh-dark-mode-only" alt="a11v lab" width="120">

by [a11v lab](https://a11v.dev/technical-blog-writing).

a11v lab のロゴは、このリポジトリのライセンスの対象外です。 / The a11v lab logo is not covered by this repository's license.
