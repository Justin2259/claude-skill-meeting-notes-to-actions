---
name: meeting-notes-to-actions
description: Turn a raw meeting transcript or notes file into a clean list of action items grouped by person, each with an owner, a due date, and the exact quote from the transcript that generated it. Use when the user says "pull action items from this meeting", "who owns what from this call", "extract todos from this transcript", or invokes /meeting-notes-to-actions.

---

# Meeting Notes to Actions

Most teams leave meetings with a vague sense that things are owed but no
one writes it down. Two weeks later nothing shipped. This skill reads a
transcript and pulls out every commitment, assigns an owner, and quotes
the exact sentence where the commitment was made so nobody can deny it.

**Why this works:** LLMs are great at pattern-matching commitment language ("I'll take that",
"can you handle that", "by Friday"). The trick is not inventing action
items that were never committed to. Requiring an exact-quote citation for
every extracted item keeps the output grounded in what was actually said.

## Non-negotiable rules

1. Every action item must cite the exact sentence from the transcript that generated it. No quote, no item.

2. Do not invent owners. If nobody said "I'll do it" or got assigned, the item goes into an Unassigned pile with the context for someone to clean up, not attributed to a guess.

3. Due dates come from the transcript. If the text says "soon" or "next week", the due date is null, not a guess.


## Default workflow

### 1. Read the transcript

Accept a `.txt`, `.md`, or `.vtt` file. If `.vtt`, strip the timing
blocks so speaker tags and content remain. Identify the speaker roster
by scanning for repeated name prefixes.

### 2. Scan for commitment language

Flag sentences containing first-person commitment ("I'll", "I can",
"let me take that"), second-person assignment ("can you", "you've
got", "over to you"), or third-party assignment ("Jane's got the X").
These are candidate action items.

### 3. Attribute each action to a person

For each candidate, determine the owner from the speaker tag plus the
pronoun. If ambiguous (crosstalk, missing speaker tag, or name-pun
collision), flag as Unassigned with the surrounding quote for human
triage.

### 4. Extract explicit due dates

Look for absolute dates ("by April 29"), relative dates ("end of
week", "before the demo on Thursday"), or named milestones. Convert
relative dates to absolute using the meeting date (ask the user if
the meeting date is missing).

### 5. Write the action list

Write a grouped markdown file with one section per owner and an
Unassigned section at the bottom. Each item includes owner, item
summary, due date, and the exact quote in blockquote.


## Configuration

| Parameter | Default | Description |
|---|---|---|
| transcript_path | (required) | Path to transcript file |
| meeting_date | file mtime | Used to resolve relative dates |
| output_path | actions-<meeting-date>.md | Where the action list lands |

## Edge cases

- **Crosstalk without speaker tags.** If two people talk at once and the transcript does not mark who said what, mark the item Unassigned and include the surrounding 3 lines of context so a human can pick the right owner.

- **Joke commitments.** "I'll take care of world peace" and similar humor usually has the whole room laughing around it. If context strongly suggests humor, skip the item but log it to a `skipped.md` so the user can audit.

- **Speaker names not in the roster.** If someone says "Sarah's got it" and Sarah is not on the call roster, assign to Sarah anyway and flag "external owner" so the user can follow up.


## Output files

| File | Description |
|---|---|
| actions-<meeting-date>.md | Grouped action list |
| actions-<meeting-date>.skipped.md | Items that looked like commitments but were flagged humor or noise |

## Cost / rate-limit considerations

One Claude pass over the transcript. A 60-minute meeting transcript is
roughly 10K-15K tokens.
