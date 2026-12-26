---
name: docs-style
description: RomM's house style for docs pages, on top of writing:plain-prose and writing:humanizer. Use whenever you write, edit or review prose under docs/ in this repo, including new pages, release-notes passes and PR review. Covers "RomM" as a filler subject, the fragments the docs allow, cross-reference form, semicolons, where history belongs, UI walkthroughs, facts that belong on another page, front matter and warnings, RomM's terms, and links from the app.
---

# RomM docs style

These rules come from edits maintainers kept making by hand on docs PRs. Apply them while drafting, not only as a cleanup pass.

They sit on top of two skills from the `rommapp-skills` marketplace ([rommapp/agent-skills](https://github.com/rommapp/agent-skills)): `writing:plain-prose`, which covers restated context, crammed clauses, choppy runs, clipped sentences, em dashes and history words, and `writing:humanizer`, which covers AI tells. This file is the overlay on `writing:plain-prose`. When it disagrees with either of them, this file wins (see rule 1 on passive voice).

Every rule has the same limit: never drop or add a fact, and never change code, inline code, paths, env vars, link targets, anchors or table values. Each edit should read better _and_ say the same thing.

## What to leave as written

When you edit an existing page, rewrite only the paragraphs your change adds or touches. Within them, `writing:humanizer` would flag some things that have to stay:

- **Heading text.** Pages link to the `#anchors` derived from it, and the docs use Title Case, so skip the humanizer's title case rule.
- **Front matter.** `title`, `description` and `search` feed the nav and the search index. Change a `description` only to meet rule 8.
- **MkDocs syntax.** Keep `!!!` and `???` admonition lines and their quoted titles, `===` tab labels, `--8<--` includes, `{ ... }` attribute lists, `/// caption` blocks, footnote markers and table structure. The prose inside them can be edited.
- **UI labels, setting names and version numbers.** They have to match the app, even when another wording sounds more natural.
- **Bold on UI labels and on lead-in sentences in lists.** Cut bold only where a new paragraph uses it for emphasis.

Leave `docs/resources/snippets/` and `docs/Navigation.md` out of a cleanup pass. Snippets are included in several pages, so a rewrite there changes pages the diff doesn't show, and `Navigation.md` is the nav tree.

## 1. Don't use "RomM" as a filler subject

Every page is about RomM, so `RomM <verbs> X` usually just names the obvious actor. Lead with the thing acted on, and use the passive if that's what it takes.

- "RomM seeds two groups" → "Two groups are seeded"
- "RomM keeps a notification inbox for each user" → "Each user has a notification inbox"
- "RomM can convert disc and cartridge images" → "Disc and cartridge images can be converted"
- "RomM upgrades in place" → "Upgrades happen in place"

Keep "RomM" when it tells RomM apart from another actor in the same passage, such as RetroArch, a metadata provider, the OIDC provider, a reverse proxy, the browser or a device app. On integration pages that's most occurrences, so leave those.

Don't turn a gerund into the actor: "Turning sync off refuses that device's requests" is wrong, and "Turning sync off means that device's requests are refused" is right.

## 2. Fragments the docs allow

Merging choppy runs (`writing:plain-prose` rule 11) doesn't apply to table cells, glossary entries (`**Term**: noun phrase.` is that page's voice), colon-introduced lists and tight numbered steps. Fragments are fine there.

## 3. Cross-references are parentheticals

Fold a "more info" link into the sentence it supports: "... in `config.yml`. See [Configuration File](...)." → "... in `config.yml` (see [Configuration File](...))." A standalone "See also" list stays a list.

## 4. No semicolons in prose

Use a period, a comma, a colon, parentheses or a linking word ("and", "but", "so", "because") instead of a semicolon. `writing:plain-prose` already rules out em dashes. This doesn't apply to code, URLs or hyphenated compounds like "read-only".

## 5. History belongs in the upgrade guide

In the docs, the history words `writing:plain-prose` rules out belong only in `install/upgrading.md` and other migration guides. Elsewhere, state the current fact and link to the upgrade page if the change matters.

- "An invalid bearer token no longer returns a `500`" → "An invalid bearer token leaves the request unauthenticated"

## 6. No UI walkthroughs

UI labels, menus and layouts change faster than the docs do.

- Under `docs/using/`, keep concepts, paths, URLs, config keys, scopes and API endpoints. Cut click sequences, menu paths ("Settings › Logs › Events"), dialog, drawer and tab names, button labels and icon descriptions. Ask whether the sentence would survive a UI redesign.
- Leave out UI-only detail, such as which values a dropdown offers. Give the range the API accepts instead.
- Under `docs/install/`, provider pages carry URLs, paths, env vars and specs. Screenshots cover the provider's ordering flow and control panel, so don't narrate them.

## 7. Keep facts on the page that owns them

Don't repeat a rule, a default or a caveat that a reference page or another feature page already owns. Link to it instead, or leave it out.

- Defaults belong to the env var and config tables, so "Both are off by default" in a feature intro is redundant.
- Image contents belong to Image Variants, so cut "The CLI ships in both the slim and full images" from a feature page.
- Password rules belong in one place, not on every page that mentions a password.
- Cut asides with no action attached, such as "Messages are plain text and in English."

## 8. Short front matter, short warnings

- A front-matter `description` is one clause about the page's subject: "Age limits on permission groups and users", not "..., and how RomM works out a game's age".
- A warning is the instruction alone, without its justification: "**Back up your library before the first run!**"

## 9. Terms and facts

- The embedded store is **Valkey**, not Redis.
- The slim image fetches EmulatorJS and `js-dos` from a CDN at runtime, so it doesn't disable them. Ruffle, PICO-8, EasyRPG and Parchment ship only in the full image.
- Check behavior against the `rommapp/romm` source at the ref in `scripts/sources.toml`, not against changelogs or older pages, because both drift.

## 10. Links from the app

RomM's UI has (?) icons that open pages and sections of these docs. The targets are listed in [`frontend/src/utils/docsLinks.ts`](https://github.com/rommapp/romm/blob/master/frontend/src/utils/docsLinks.ts) in `rommapp/romm`.

- **A new page or section about a specific screen, setting or dialog should get an icon.** Once the docs PR is merged, open a RomM PR that adds the link (see "Docs links" in RomM's `frontend-components` skill). Install guides, general reference and troubleshooting don't need one.
- **Renaming, moving or deleting a linked page or heading breaks its icon.** Search `docsLinks.ts` for the old path or anchor first, and update it in a RomM PR if it's there. RomM's `Docs Links` workflow checks the links weekly.
- **The icons open `latest`**, so a new section has to be deployed by the time the RomM release that links to it is out.

## Before you finish

Read each changed paragraph against "What to fix" in `writing:plain-prose` and rule 1 here one more time. Those are the patterns that survive a first draft. Then run:

```bash
BASE="$(git merge-base origin/main HEAD)"
# Dashes and semicolons in added prose (inspect each hit, since code is exempt)
git diff "$BASE" -- docs ':!docs/resources/snippets' | grep '^+[^+]' | grep -nE '—|[a-z]; [a-z]'
# "RomM" as a sentence subject in added lines (keep the ones that tell RomM apart from another actor)
git diff "$BASE" -- docs ':!docs/resources/snippets' | grep '^+[^+]' | grep -noE '(^\+|\. )RomM [a-z]+s\b'
# Slash lists and "else" chains (paths, MIME types and and/or are fine)
git diff "$BASE" -- docs ':!docs/resources/snippets' | grep '^+[^+]' | grep -nE ' [a-z]+/[a-z]+(/[a-z]+)* |, else |\be\.g\.'
# History words outside the upgrade guide (some hits are fine, like "no longer matches a DAT")
git diff "$BASE" -- docs ':!docs/install/upgrading.md' | grep '^+[^+]' | grep -nE '\b([Nn]o longer|used to (be|have|allow|return|send)|now [a-z]+s|[Bb]efore [0-9]\.[0-9])\b'
```

Finish with `trunk fmt && trunk check` and `uv run mkdocs build --strict`.
