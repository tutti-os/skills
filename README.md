# Tutti Agent Skills

This repository catalogs skills for use with Tutti Agent.

Agent skills are folders of instructions, scripts, and resources that agents can
discover and use to complete specific tasks in a repeatable way. Write once, use
where the agent runtime supports skills.

## Repository Layout

- [`skills/.system`](skills/.system/) contains skills bundled by Tutti Agent.
- [`skills/.curated`](skills/.curated/) contains curated installable skills.
- [`skills/.experimental`](skills/.experimental/) contains experimental skills
  that may change more frequently.

## Installing A Skill

Tutti Agent installs system skills automatically. To install curated or
experimental skills, use the `$skill-installer` skill from inside Tutti Agent.

Curated skills can be installed by name:

```text
$skill-installer gh-address-comments
```

For experimental skills, specify the skill folder:

```text
$skill-installer install the create-plan skill from the .experimental folder
```

Or provide the GitHub directory URL:

```text
$skill-installer install https://github.com/tutti-os/skills/tree/main/skills/.experimental/create-plan
```

After installing a skill, restart the agent session so the runtime can reload
available skills.

## License

Each skill carries its own license in that skill directory's `LICENSE.txt`.
