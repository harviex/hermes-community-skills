# Deliberation & Research Protocol — release kit

A community-contributed Agent Skill following the agentskills.io open standard
and Hermes skill authoring conventions.

## What it is

A discipline for two failure modes in agent work:

1. Executing before a strategy is settled.
2. Trusting a single source.

It packages four reusable mechanisms:

- **HARD GATE** — no strategic/irreversible execution before the decision is settled and adjudicated.
- **Neutrality contract** — how two agents review the same question without anchoring each other.
- **Multi-source research + bad-source diagnosis** — cross-check, diagnose the source before the conclusion, verify over guess.
- **Skill-first but not blind** — a four-question filter for adopting external skills.

Origin: distilled from Nous Research superpowers (HARD GATE), last30days
(multi-source + doctor mode), and merge-reconciler (neutral adjudication),
adapted for autonomous multi-agent operation.

## Files

```
deliberation-research-protocol/
└── SKILL.md
```

## Validation performed

- `name` matches the parent directory, lowercase + hyphens only.
- `description` 390 chars (<= 1024), states both what and when.
- Frontmatter has `name`, `description`, `license`, `metadata`.
- Body 88 lines (< 500 recommended), progressive-disclosure friendly.
- No product-specific / private names — fully portable.

To validate with the reference tool:

```bash
skills-ref validate ./deliberation-research-protocol
```

## Installation (for users)

Via Hermes:

```bash
hermes skills install <owner>/hermes-community-skills/deliberation-research-protocol
```

Or copy the `deliberation-research-protocol/` directory into `~/.hermes/skills/`.

## License

MIT
