# Skills

Reusable agent skills for real-world workflows.

## Available skills

- [`hermes-container-headless-gmail-api`](./skills/email/hermes-container-headless-gmail-api/SKILL.md) — Set up and verify Gmail API access for Hermes running in a Linux headless container, using Ortie, GPG-backed `pass`, and Himalaya.

## Installation

Install skills with the skills installer:

```bash
npx skills@latest add proSbeginner/skills
```

Select the skills you want to install. The skills are designed to be portable across agents that support the `SKILL.md` convention.

## Safety

Skills do not contain credentials, tokens, private keys, passphrases, or account-specific configuration. Review each skill before use and approve any action that creates or changes security artifacts.

## License

MIT
