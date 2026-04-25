# Example Run: Meeting Notes to Actions

Annotated transcript of this skill in action.

## The prompt

```
Pull action items from this call transcript at ./standup-2026-04-21.txt.
```

## What Claude does

1. **Reads the transcript**: 45 minutes of standup. Identifies 4 speakers from speaker tags.
2. **Flags commitment sentences**: 11 candidate action items. 9 have clear owners. 2 are ambiguous.
3. **Resolves due dates**: 6 items have explicit dates. 3 say "this week" (resolved to Friday 2026-04-24). 2 have no date.
4. **Writes the output file**: Creates actions-2026-04-21.md grouped by owner, with an Unassigned section for the 2 ambiguous items.

## Output

```
Extracted 11 action items from 45-minute transcript.

Actions by owner:
- Alex: 3 items (2 due 2026-04-24, 1 no deadline)
- Priya: 4 items (all due 2026-04-25)
- Dan: 2 items (1 due 2026-04-30, 1 no deadline)
- Unassigned: 2 items (crosstalk, see quotes)

Saved to ./actions-2026-04-21.md
```

## What to notice

- Every item has its source quote in blockquote, so the owner cannot deny the commitment
- Relative dates like "end of week" always resolve to an absolute date
- Unassigned pile exists so the skill does not have to guess owners
