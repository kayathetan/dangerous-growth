# Dangerous Growth

*Dangerous to business myths, not to your customers.*

**An evidence-graded business playbook: marketing science, unit economics, behavioural psychology and intelligence-analysis tradecraft, for Claude Code.**

Most "psychology of persuasion" content mixes solid findings with studies that failed to replicate, and rarely tells you which is which. This manual grades every item, so you know what can drive a decision and what you need to test first.

## What's inside

| File | Covers |
| --- | --- |
| `skills/evidence-graded-influence/SKILL.md` | Guardrails, evidence grades, proactive business lens, the twelve highest-leverage rules |
| `references/business.md` | Question map, unit economics (CAC, LTV, payback, cohorts), pricing strategy and research, go-to-market, experiment design, founder decision hygiene |
| `references/marketing.md` | How brands grow (Ehrenberg-Bass, Binet and Field), measurement and incrementality, pricing, conversion, retention, creator and content launches, negotiation |
| `references/psychology.md` | Self-knowledge limits, perception as prediction, memory and familiarity, motivation, group behaviour, status, relationships, choice architecture |
| `references/intelligence.md` | Structured analytic techniques (ACH, key assumptions, pre-mortems), forecasting, investigative interviewing, elicitation awareness, influence frameworks (MICE, RASCLS), risk and ergodicity |
| `references/graveyard.md` | Famous findings that failed replication, and a five-point check for spotting the next one |
| `agents/growth-reviewer.md` | A reviewer subagent that checks customer-facing changes for opportunities, measurement and a ship verdict |
| `CLAUDE-snippet.md` | An always-on business lens to paste into your project's `CLAUDE.md` |

### Evidence grades

| Grade | Meaning |
| --- | --- |
| Solid | Replicated many times, large samples, holds in the real world |
| Decent | Replicated, but smaller or context-dependent |
| Shaky | Mixed replications or lab-only; test before using |
| Dead | Failed large replications, or flawed or faked original |
| Theory | A framework, not a single tested finding |
| Practitioner | Field tool used by professionals; judged by usefulness |


## Verified Edition

This free version is the full playbook. The **Verified Edition** adds:

- **Six step-by-step workflows**: diagnose a business problem, run a pre-mortem, test pricing, write a customer interview guide, plan a launch, and review growth.
- **A verification log**: each key source checked against the paper, its abstract or a reliable secondary source, with the level stated honestly.
- **Corrected references**: fixes to three attributions that are still wrong in this free version.
- **Claude Code extras**: slash commands, a reviewer agent and an always-on snippet, ready to drop in.

Get it on Agensi: [Pricing, Growth & Launch Advisor](https://agensi.io/skills/pricing-growth-launch-advisor-evidence-graded)

## Install in Claude Code

**1. The skill.** Copy the skill folder into one of these locations:

```bash
# For one project
mkdir -p .claude/skills
cp -r skills/evidence-graded-influence .claude/skills/

# For all your projects
mkdir -p ~/.claude/skills
cp -r skills/evidence-graded-influence ~/.claude/skills/
```

Claude loads the skill automatically when a task matches its description, such as pricing, growth, customer research or decision analysis. You can also ask for it by name.

**2. The reviewer agent.**

```bash
mkdir -p .claude/agents
cp agents/growth-reviewer.md .claude/agents/
```

**3. The always-on lens.** Paste `CLAUDE-snippet.md` into your project's `CLAUDE.md`. Skills only load when a task matches; the snippet makes Claude raise relevant business ideas during everyday work, such as suggesting a measurement event while you build a checkout page.

## Ethics

The guardrails in `SKILL.md` are part of the skill, not decoration:

- No claims the evidence doesn't support
- No fake social proof, fake scarcity or dark patterns
- Disclose paid promotion
- Elicitation techniques are documented for research and self-defence, never for deceiving customers or targeting individuals

## Sources

Every item names its source study, book or public document. Key sources include Sharp, *How Brands Grow*; Romaniuk, *Building Distinctive Brand Assets*; Binet and Field, *The Long and the Short of It*; Heuer, *Psychology of Intelligence Analysis*; CIA, *A Tradecraft Primer* (2009); Tetlock and Gardner, *Superforecasting*; Henrich, *The Secret of Our Success*; and peer-reviewed studies cited inline.

Some figures were recalled from the literature rather than re-checked against originals. Corrections are welcome: open an issue with a citation.

## Contributing

Pull requests that add findings must include a source and a proposed grade with reasoning. Downgrades backed by replication evidence are especially welcome.

## License

MIT. See `LICENSE`.
