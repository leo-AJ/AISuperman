# Self Discovery

A structured self-reflection skill for OpenAI Codex that helps you discover your strengths, weaknesses, unique talents, values, and career patterns through a relentless one-on-one interview -- while documenting every insight in real time.

## Features

- **7-Dimension Question Framework.** Covers experience & track record, strengths, weaknesses & growth areas, energy & motivation, values & preferences, unique talent patterns, and external feedback -- 40+ deep probing questions.
- **Relentless Grilling.** One question at a time, never multi-questioning. Surfaces contradictions, cross-references answers, and connects patterns across categories.
- **Real-Time Documentation.** Outputs to a `SELF-DISCOVERY.md` file as insights crystallize, with a structured format covering strengths, growth areas, energy map, values, unique talent patterns, and synthesis.
- **Evidence-Driven.** Probes for concrete stories and examples, not self-labels. A recurring pattern across contexts is worth more than a single anecdote.
- **You Own the Conclusions.** The skill surfaces patterns and asks probing questions; you decide what is true.

## Use Cases

- Career direction exploration and decision-making
- Periodic self-review and personal SWOT analysis
- Talent discovery -- understanding what makes you distinctive
- Pre-interview self-assessment
- Transition planning (career change, role change, industry change)

## Installation

```bash
# Clone into your Codex skills directory
git clone https://github.com/YOUR_USERNAME/self-discovery.git ~/.codex/skills/self-discovery
```

Or copy the `self-discovery/` folder directly into `~/.codex/skills/`.

After installation, invoke it in Codex:

```
$self-discovery
```

## Skill Structure

```
self-discovery/
├── SKILL.md                         # Core workflow & output format definition
├── agents/
│   └── openai.yaml                   # UI metadata for the Codex interface
└── references/
    └── question-bank.md              # 7-category deep question framework
```

## Built Upon

This skill is built on top of three foundational Codex skills:

| Skill | Role in self-discovery |
|---|---|
| grill-with-docs | Provides the "grill + document" meta-pattern -- relentless interview that produces structured docs in real time. |
| grilling | The core interview engine -- ask one question at a time, wait for response, probe deeper, surface contradictions. |
| domain-modeling | The incremental documentation discipline -- capture insights the moment they crystallize rather than batching them at the end. |

`self-discovery` adapts this trio for personal introspection: the "domain" being modeled is you.

## License

MIT
