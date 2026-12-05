# code-preference-skill

A Claude Code skill that distills a personal, per-language code-style guide from your own
GitHub repos, compared against industry baselines (standards, formatters, linters, exemplar
repos), with conflicts resolved against you directly. The result is written into
[claude-memories](https://github.com/sabilmakbar/claude-memories)
(`guidelines/code-style-<lang>.md`), versioned and wired to load automatically for matching
files.

## Getting started (new machine)

```bash
git clone https://github.com/sabilmakbar/code-preference-skill.git ~/code-preference-skill
```

Add it as a plugin marketplace in `~/.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "code-preference-skill@code-preference-skill": true
  },
  "extraKnownMarketplaces": {
    "code-preference-skill": {
      "source": {
        "source": "github",
        "repo": "sabilmakbar/code-preference-skill",
        "ref": "v0.2.0"
      }
    }
  }
}
```

Then start a new Claude Code session and invoke the skill (`distill-code-style`), or just ask
to build or refresh a style guide for a language.

## How it works

The skill writes one guide per language. A hook then makes sure Claude reads a guide
only when it works on files of that language.

![How a code-style guide reaches Claude: the skill writes a guide, a sync hook copies it into a rules file that loads only for matching files, an always-loaded scope memory says when a guide gives way to a repo, and linters are the only part that enforces the style.](docs/how-it-works.svg)

- **The guide** is plain rule text and the source of truth. You edit it, and only it.
- **The rules file** is generated from the guide, with a `paths:` header. Never edit it by
  hand: the next sync overwrites it.
- **The scope memory** (`feedback_code_style`) decides which style applies. A new project
  follows the guide. A repo with a consistent style of its own is followed instead. A
  throwaway file is exempt.
- **A loaded guide is an instruction, not a check.** Claude follows it closely, but nothing
  stops a deviation. Put the formatter and linter config from the guide into the repo's
  pre-commit hooks if you want it enforced.

In a Bash test, a script written for a new file followed the guide's layout and passed
ShellCheck and shfmt. The check is described in
`skills/distill-code-style/references/wiring.md`, so you can repeat it for another language.

### Limits

- **Files are matched by name.** A script with no `.sh` suffix, such as an executable in
  `bin/`, does not load the Bash guide. Give the file a suffix, or ask Claude to read the guide.
- **A running session keeps the guide text it started with.** The rules file refreshes right
  away, but the session picks up the change only after a restart.
- **Examples anchor the output.** Claude tends to copy an example's wording closely. Keep
  the examples neutral, since their names and phrases will show up in new code.
- **Claude does not run the linter unless asked,** or unless pre-commit or CI does.

## Layout

| What | Where |
|---|---|
| The skill | `skills/distill-code-style/` |
| Rules sync: rebuilds `~/.claude/rules/code-style-<lang>.md` from each guide | `scripts/sync-rules.sh` (test: `tests/sync-rules.test.sh`) |
| Hooks that run the sync at session start and after Write or Edit | `hooks/hooks.json` |
| The diagram in "How it works" | `docs/how-it-works.svg` |
| Evals (case/prompt/graders per scenario) | `evals/` |
| Full-provenance working drafts, research, baselines | kept locally per the skill's paths table, not in this repo |
| The guide itself, provenance-stripped, per language | `claude-memories` (`guidelines/code-style-<lang>.md`) |

## Notes

- This repo holds the skill, the rules sync and its hooks, and the evals. Drafting work (full-provenance research,
  baseline comparisons) stays local, per the skill's own "Paths" table.
- Bump `version` in `.claude-plugin/plugin.json` and tag a release to ship an update; machines
  pick it up by bumping the `ref` in their `extraKnownMarketplaces` entry.
