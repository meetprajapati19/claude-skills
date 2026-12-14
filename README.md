# claude-skills

A Claude Code plugin marketplace with reusable skills.

## Skills

| Plugin | Skill | What it does |
|---|---|---|
| `dev-tools` | `flutter-setup` | Sets up the base architecture of a new Flutter app with GetX + Dio: folder structure, API client with token refresh, services, theme, localization, common widgets, and sample Login + Home/More screens. |

## Install (Claude Code)

Run these inside Claude Code:

```
/plugin marketplace add meetprajapati19/claude-skills
/plugin install dev-tools@claude-skills
```

Restart Claude Code after installing.

## Use

Either ask in plain words:

> Create a new Flutter project with the base setup

or run the skill directly:

```
/dev-tools:flutter-setup
```

The skill asks for the app name, API base URL, brand colours, font and second language, then builds the project and runs `flutter analyze` until it is clean.

## Update

After new skills are pushed to this repo:

```
/plugin marketplace update claude-skills
```

## Use without the plugin system

- **Claude Code, personal:** copy `plugins/dev-tools/skills/flutter-setup/` into `~/.claude/skills/`.
- **claude.ai:** zip the `flutter-setup` folder and upload it under Settings → Capabilities → Skills.

## Add a new skill

1. Create `plugins/dev-tools/skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Commit and push.
3. On each device, run `/plugin marketplace update claude-skills`.
