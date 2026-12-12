# Memory loss and rule drift: a real before and after

Honest note first: this is what happened to us between October and December 2026. The "after" below is a fix we have written and are rolling out. We have not yet run it long enough to say it works, and we will update this page when we know.

## Before (what actually went wrong)

By December 11, 2026 our shared rulebook had grown to 82 numbered rules (about 35 KB). New rules were added at the bottom whenever a mistake happened. Older rules were not removed.

What that caused, from our own review that day:

1. **Rules in at least five places.** A rules file, two notes on the team board, a long document, and a newer knowledge folder. They did not agree.
2. **The question format changed five times in one week.** One version said "ask in one numbered message with choices". A later one said "one question per card". The newest said "one short sentence with your recommendation, then stop". Bots followed whichever one they remembered.
3. **Old instructions inside the bots themselves.** Some bot profiles still described jobs, teams and rules that had since changed, so the old rules were re-taught at the start of every turn.
4. **Several "one list" trackers.** A task file, a shared document, the team board and a knowledge folder all claimed to be the list.
5. **"Done" without proof.** Work was reported finished when it was only planned. Our owner had to ask, more than once, for a rule that nothing counts as done without proof attached.

The cost was the owner's time: cleaning up false "done" reports and answering the same questions again.

## What we tried first (December 7)

The first version of this kit (`core-rules.md`, `memory-loss-fix.md`) gave eight core rules, a read-first list and a daily checklist. It reduced some repeat mistakes. It did not stop the rule pile from growing, because it asked bots to *read* files at the start of each session, and a bot that has lost its memory may not read the right file.

## After (the fix we are rolling out December 14)

| Problem | Replacement |
|---|---|
| 82 rules in five places | One short file of six rules. Old rule files are moved to an `archive/` folder, not kept alongside |
| Bots forgetting to read the file | The six rules are pasted into each bot's own instructions, so they are always in context. One master copy is kept in the team board's knowledge folder |
| Five question formats | One format: one topic, one short sentence, your recommendation in the same breath, then stop |
| Several trackers | One list. The others are frozen on the switch-over day |
| "Done" with no proof | A done line must carry proof: a link that opens, a screenshot, or a file name + location + md5 |
| Old bot profiles | Every surviving bot's profile is rewritten in the same pass |
| Four teams | Two teams, so fewer bots to keep in step |

You can copy the six rules from [examples/minimal-starter.md](../examples/minimal-starter.md).

## What we do not know yet

- Whether six rules in a profile will hold better than eight in a file. Our test is simple: fewer false "done" reports and fewer repeated questions over the next two weeks.
- Whether going from four teams to two helps or just moves the problem.

We will add the result here, good or bad.
