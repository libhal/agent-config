# agent-config

Instructions and skills for AI coding agents working on libhal repositories.

The libhal docs site
([libhal.github.io](https://libhal.github.io)) is the source of truth for
style and design. This repo holds what an agent needs on top of that: an
overview of the organization, rules that haven't reached the docs yet, and
workflows (building, testing on hardware, opening pull requests).

## Layout

| Path                     | What it is                                                                        |
| ------------------------ | --------------------------------------------------------------------------------- |
| `AGENTS.md`              | Organization guide: repos, the v4 to v5 migration, design rules, tooling          |
| `CLAUDE.md`              | Imports `AGENTS.md` for Claude Code                                               |
| `plugins/libhal/skills/` | Skills, one directory each with a `SKILL.md`, loaded when a task needs them      |
| `.claude-plugin/`        | Claude Code marketplace manifest, so the skills install as a plugin              |

## Use it

### Claude Code

Install the skills as a plugin:

```
/plugin marketplace add libhal/agent-config
/plugin install libhal@libhal
```

`plugin.json` has no version on purpose, so `/plugin update libhal@libhal`
follows `main`.

For the organization guide, clone this repo next to the libhal repos you work
in and import it from the `CLAUDE.md` of the directory that holds them:

```
@agent-config/AGENTS.md
```

### Other agents

Most agents read `AGENTS.md`. Copy or symlink it into the directory that
holds your libhal clones. The skills are plain Markdown and can be read
directly.

## Contributing

- A style or design rule goes to the docs site's
  [style guide](https://github.com/libhal/libhal.github.io/blob/main/v5/mkdocs/contributor_guide/style.md)
  as well. Once it's there, replace the skill's copy with a link.
- Keep personal preferences (commit attribution, when to push, how to report)
  in your own agent settings, not here.
- Keep machine-specific details (serial port names, probe IDs, local paths)
  out of skills.
- One pull request per change, squash merged.
