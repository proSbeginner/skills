# Skills

Reusable agent skills for real-world workflows.

## Available skills

- [`hermes-container-headless-gmail-api`](./skills/email/hermes-container-headless-gmail-api/SKILL.md) — Set up and verify Gmail API access for Hermes running in a Linux headless container, using Ortie, GPG-backed `pass`, and Himalaya.

## Installation

This repository follows the same layout as [`mattpocock/skills`](https://github.com/mattpocock/skills): every installable skill is an independent directory under `skills/`. The installer discovers those directories and lets you choose which skills to install.

### Interactive selection (recommended)

```bash
npx skills@latest add proSbeginner/skills
```

The installer presents the available skills. Select only the skill(s) you want; you do not need to install the whole repository.

### Install a specific skill

To target one skill directly, pass its skill path or use the installer's selection prompt and choose:

```text
email/hermes-container-headless-gmail-api
```

The skills are designed to be portable across agents that support the `SKILL.md` convention. They are ordinary files you can review and edit after installation.

## Safety

Skills do not contain credentials, tokens, private keys, passphrases, or account-specific configuration. Review each skill before use and approve any action that creates or changes security artifacts.

## License

MIT
