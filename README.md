# Agent Skills

Portable AI agent skills by Louie Liet.

## Available Skills

### Emotional Interface Audit

Reviews product interfaces as emotional systems. It helps audit UI, onboarding, forms, empty states, errors, feedback, and interaction flows through:

- visceral first impression
- behavioral usability
- reflective meaning
- emotional friction
- trust and motivation
- product-emotion-behavior loops

## Install

Install the skill with the `skills` CLI:

```bash
npx skills add louieliet/agent-skills --skill emotional-interface-audit
```

Install it globally:

```bash
npx skills add louieliet/agent-skills --skill emotional-interface-audit --global
```

Install it for specific agents:

```bash
npx skills add louieliet/agent-skills --skill emotional-interface-audit --agent codex --agent claude-code --agent cursor --agent windsurf
```

After installation, restart your agent so it can pick up the new skill.

## Usage

Example prompt:

```text
Use $emotional-interface-audit to review this onboarding flow for emotional friction, trust, clarity, and user behavior.
```

## Repository Structure

```text
skills/
  emotional-interface-audit/
    SKILL.md
    agents/
      openai.yaml
    references/
      audit-rubric.md
      output-format.md
      principles.md
```

## License

MIT

