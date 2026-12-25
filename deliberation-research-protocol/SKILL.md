---
name: deliberation-research-protocol
description: "Discipline for strategic decisions and research: a hard gate (no execution before the decision is settled), neutral independent review, multi-source verification with bad-source diagnosis, and skill-first-but-not-blind adoption. Use when facing strategic or irreversible decisions, when two agents must independently judge the same question, or when research must not trust a single source."
license: MIT
metadata:
  author: harvie
  version: "1.0.0"
  origin: distilled from Nous Research superpowers (HARD GATE), last30days (multi-source + doctor), merge-reconciler (neutral adjudication)
---

# Deliberation & Research Protocol

A reusable discipline for two failure modes in agent work: executing before a
strategy is settled, and trusting a single source. It defines a gate, a
neutrality contract for independent review, a research routine, and an
adoption filter for external skills.

## When to Use

- A strategic or irreversible action is being considered (hard gate).
- Two agents must judge the same question without one anchoring the other.
- A research/competitive/ranking task where one source is not enough.
- Deciding whether to install or replace an external skill.

## 1. HARD GATE — no execution before the decision is settled

- Any strategic or irreversible action requires a completed deliberation and
  an explicit decision from the human owner before execution begins.
  "This is too simple to deliberate" is always wrong.
- A completed deliberation must contain three things: (1) the points of
  disagreement, (2) the pass/fail criteria, (3) the owner's adjudication.
  Missing any one means the deliberation is not complete.
- Anti-patterns: executing while still deliberating; acting first and asking
  later; presenting "I think so" as a conclusion.

## 2. Neutrality contract for two-agent deliberation

- Full context isolation between the two agents is a necessary condition for
  the deliberation to be valid. Shared context when one agent should verify
  the other independently invalidates the exercise.
- The adjudicator must see each agent's independent conclusion, not one
  agent's retelling of the other's.
- When sending a question to the verifying agent, do not hint at the first
  agent's answer ("the other agent already said X"). Let it judge fresh.
- At convergence, report honestly whether the two agents independently
  reached the same conclusion. Agreement by echo is not convergence.
- Keep facts / inferences / designs explicitly separated; never blur them.

## 3. Multi-source research + bad-source diagnosis

1. Cross-check: no conclusion from a single source. Use at least two
   independent sources (web search + local API + direct page read, etc.).
2. Diagnose the source before changing the conclusion when data looks wrong.
   Typical symptoms and fixes:
   - Ranking/API returns stale data (cache, HTTP 429, changed JSON schema)
     → inspect freshness, wait or switch endpoint.
   - GitHub API rate-limited → read raw.githubusercontent.com directly.
   - JS-rendered page is empty in a static fetch → find embedded JSON or use a browser.
   - A tool says "no data" → first ask whether the tool broke, not whether
     the thing ceased to exist.
3. Verification over guessing: when command output was piped/truncated,
   re-run to get the real exit code. Numbers come from measurement, never
   from memory.
4. Sample audit: for bulk data, manually check 10-20 records before trusting
   the full set.

## 4. Skill-first, but not blind

Before acting, scan the skill index; if a skill matches, load it — but a
high star count only means the skill fits a mainstream niche, not this
scenario. Judge in this order:

1. What problem does this skill solve?
2. Does my scenario actually match?
3. Is there a better-fitting local skill already?
4. Does installing it introduce scripts/permission risk?

A home-grown skill is not automatically worse; a high-star external skill is
not automatically a fit. Choose by scenario, not by star count.

## Typical Triggers

- Strategic question needing a second independent opinion → sections 1-2.
- Network research, rankings, competitor studies → section 3.
- Deciding whether to install/replace a skill → section 4.

## Anti-Patterns (learned the hard way)

- Replacing the original pass criterion with an easier metric that happens to
  look significant (e.g. whole-sample Spearman p instead of the pre-registered
  high-vs-low Mann-Whitney p) — the number is right but the ruler is wrong.
- Passing sample-internal results off as out-of-sample.
- Large sample size manufacturing statistical significance while the effect
  size stays negligible — report effect size and confidence interval, not
  just p-value.
- Accepting a "convergence" that is really one agent agreeing with the other.
