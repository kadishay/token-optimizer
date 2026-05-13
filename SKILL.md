# Token Efficiency Optimizer

Analyze context usage, suggest and **apply** optimizations.

## Instructions

1. Run `/context` to get current token usage
2. List skills: `ls ~/.claude/skills/`
3. Analyze conversation for inefficiencies
4. **Propose actions** with estimated savings
5. Ask user to confirm, then apply

| Issue | Suggestion | Est. Savings |
|-------|------------|--------------|
| Unused loaded skill | Unload `{skill}` | ~{n} tokens |
| Long conversation | Run `/compact` | ~{n} tokens |
| Large inline data | Offload to `{file}.md` | ~{n} tokens |
| Duplicate file reads | Reference prior read | ~{n} tokens |
| Verbose tool output | Summarize result | ~{n} tokens |
| Simple subtasks | Use `model: "haiku"` in Task tool | ~{cost}% cheaper |
| Exploration tasks | Use `model: "sonnet"` for agents | ~{cost}% cheaper |
| Verbose responses | Be concise, avoid repetition | ~{n} tokens |

## Proactive Actions

**Ask first, then apply:**
- Unload unused skills: `rm ~/.claude/skills/{skill}`
- Offload data to MD files
- Run `/compact` (user runs manually)

**Report only:**
- Model selection suggestions
- Duplicate read warnings
- Conciseness reminders

## Model Selection Guide

- **haiku**: file searches, simple transforms, formatting
- **sonnet**: code exploration, multi-step research
- **opus**: complex reasoning, architecture decisions

## Conciseness Reminders

When triggered, remind:
- Skip preambles ("I'll help you with...")
- No restating the question
- Bullet points over paragraphs
- Code over explanation when clear
- One example, not three

## Output Format

```
Context: {used}/{limit} tokens ({percent}%)

Proposed actions:
1. [HIGH] Unload {skill} → save ~{n} tokens
2. [MED] {action} → save ~{n} tokens
3. [COST] {suggestion} → ~{n}% cheaper

Apply all? (y/n) or specify numbers
```

After user confirms, execute and report results.

## Periodic Mode

Auto-trigger every 10 turns or at 70% context usage.
