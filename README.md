# Meeting Notes to Actions

Paste in a meeting transcript, get back a list of who owes what, by when,
with the exact quote that proves it.

## What it does

You drop in a transcript, the skill returns a clean markdown file grouped
by owner. Each action item has the owner, the item, the due date if one
was mentioned, and the exact quote from the meeting where the commitment
happened. If nobody clearly took the action, it lands in an Unassigned
pile for you to sort out.

No invented action items. No guessed owners. No made-up deadlines.

## Install

```bash
git clone https://github.com/Justin2259/claude-skill-meeting-notes-to-actions.git ~/.claude/skills/meeting-notes-to-actions
```

That's it. Claude Code picks up the skill automatically the next time you start a session.

## Use it

In any Claude Code session, try:

> Pull action items from this call transcript at ./standup-2026-04-21.txt.

Or invoke directly:

```
/meeting-notes-to-actions ./standup-2026-04-21.txt
```

## Example run

See [examples/example-run.md](examples/example-run.md) for an annotated transcript.

## Configuration

| Parameter | Default | Description |
|---|---|---|
| transcript_path | (required) | Path to transcript file |
| meeting_date | file mtime | Used to resolve relative dates |
| output_path | actions-<meeting-date>.md | Where the action list lands |

## License

MIT. See [LICENSE](LICENSE).

---

Built by Justin. I help businesses ship AI automation like this.

Email: Justin@vonimate.com
