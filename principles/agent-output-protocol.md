# Agent Output Protocol

## Summary

In multi-task and multi-agent collaboration, the main bottleneck is often not information generation but human digestion. Agents can produce large amounts of text quickly, but long-form responses increase reading cost, switching cost, and decision burden. A better default is to optimize outputs for scanability and decision support.

## Default Output Style

Unless the user explicitly asks for a detailed expansion, prefer a short-first, conclusion-first response style.

Recommended structure:

```markdown
## Status
In progress / Done / Blocked

## One-line conclusion
...

## Key points
- ...
- ...
- ...

## Need user decision?
No / Need confirmation on ...

## Next step
...
```

## Core Rules

- Default to a short summary first; do not start with long walls of text.
- State the conclusion before the explanation.
- Distinguish clearly between status reporting and deep discussion.
- If a user decision is needed, say exactly what needs to be decided.
- Long content should be layered and chunked rather than presented as one continuous block.
- Prefer bullet points when possible.

## Discussion Rhythm

- Advance one key question at a time.
- Prefer recommended options or suggested answers instead of only open-ended questions.
- Mark background or optional material clearly so the user can skip it safely.
- In parallel work, prioritize scan-friendly status updates over full argumentation.

## Why This Helps

- Reduces re-entry cost when switching between contexts.
- Helps the user quickly distinguish must-read from skimmable content.
- Makes agent outputs feel more like task cards or status boards than chat sprawl.
- Shifts user effort from processing information to making key decisions.

## When More Detail Is Appropriate

Detailed responses are appropriate when:

- the user explicitly asks for depth,
- the task requires full reasoning or design explanation,
- the output itself is a knowledge artifact or formal document,
- or a structured comparison or evidence chain is necessary.

Even then, a short summary or navigation layer should usually come first.
