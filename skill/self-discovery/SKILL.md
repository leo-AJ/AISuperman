---
name: self-discovery
description: "Structured self-reflection interview to discover personal strengths, weaknesses, unique talents, values, and career patterns. Use when the user wants to analyze themselves, understand their strengths and weaknesses, discover hidden talents, make career decisions, do periodic self-review, or explore who am I and what should I do questions. Trigger phrases: self-analysis, self-discovery, introspect, strengths and weaknesses, what am I good at, what should I do, career direction, personal SWOT, know myself."
---

# Self Discovery

Run a `/grilling` session to interview the user about their strengths, weaknesses, values, motivations, and patterns. Produce a structured self-discovery document.

## Workflow

1. **Establish focus** -- Ask the user what prompted this session (career decision, periodic review, general self-understanding). This determines which categories to prioritize.
2. **Load the question bank** -- Read [references/question-bank.md](references/question-bank.md) for the full framework of questions across 7 categories. Pick categories relevant to the user's focus.
3. **Grill one question at a time** -- Follow the grilling pattern: ask, wait for response, probe deeper. Never ask multiple questions at once. Surface contradictions and connect patterns across answers.
4. **Document findings** -- Write to a `SELF-DISCOVERY.md` file in the current workspace as themes crystallize. Update it incrementally throughout the session.
5. **Synthesize** -- At the end, produce a synthesis section in the document that identifies: core strengths, growth areas, unique talent patterns, energy map, and values alignment.

## Output Format

Write to `SELF-DISCOVERY.md` with this structure:

```
# Self-Discovery Analysis

## Context
[What prompted this session, focus area]

## Strengths
- [Strength 1]: [Evidence from the interview]
- [Strength 2]: ...

## Growth Areas
- [Weakness 1]: [Evidence and context]
- [Weakness 2]: ...

## Energy Map
**Energizing:** [Activities, environments, topics]
**Draining:** [Activities, environments, topics]

## Values & Preferences
- [Value 1]: [How it manifests]
- [Value 2]: ...

## Unique Talent Patterns
[The through-line across different domains -- what combination makes this person distinctive]

## Synthesis & Implications
[What this all means: career directions, decisions, next steps]
```

## Guiding Principles

- **Evidence over self-narrative** -- Probe for concrete stories and examples, not just labels the user has adopted.
- **Pattern over incident** -- A single story is interesting; a recurring pattern across contexts is revealing.
- **Tension is signal** -- When the user's stated values conflict with their behavior or their strengths show up as weaknesses, name it.
- **The user owns the conclusions** -- You surface patterns and ask probing questions; the user decides what's true.

## References

- [question-bank.md](references/question-bank.md) -- Full question framework across 7 self-discovery categories. Load at the start of every session.
