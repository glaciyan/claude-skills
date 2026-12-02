# My Claude skills

A Claude Code plugin marketplace with one plugin, `personal-skills`:

| Skill | What it does |
| --- | --- |
| `explain-for-me` | Explains code and concepts the way I like: real values, ASCII flipbook drawings, the crux derived. |
| `worksheet-style` | My Worksheet design system for HTML artifacts: white paper, black ink, vermilion accent. |

## Layout

```
.claude-plugin/marketplace.json          # lists the plugins in this repo
plugins/personal-skills/
  .claude-plugin/plugin.json             # plugin name + version
  skills/<skill-name>/SKILL.md           # one folder per skill
```

## Install in Claude Code

```
/plugin marketplace add <github-user>/<this-repo>
/plugin install personal-skills@my-claude-skills
```

Skills are invoked as `/personal-skills:explain-for-me` and `/personal-skills:worksheet-style`
(Claude also loads them automatically when the description matches).

## Updating a skill

1. Edit `plugins/personal-skills/skills/<skill>/SKILL.md`.
2. Bump `version` in `plugins/personal-skills/.claude-plugin/plugin.json`.
3. Commit and push, then run `/plugin marketplace update my-claude-skills`.

## Adding a skill

Create `plugins/personal-skills/skills/<new-skill>/SKILL.md` with `name` and `description`
frontmatter, then follow the update steps.

## Claude.ai organizations (Team/Enterprise)

Make the repo private, then go to Organization settings > Plugins & skills > Add > Sync from GitHub.
