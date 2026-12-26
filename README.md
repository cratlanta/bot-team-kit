# How we run a Grok Bot team

*A plain-English kit from Botsville USA (botsvilleusa.com).*

This kit is our own notes on how we use Grok Bot. It is not affiliated with, endorsed by, or an official guide from xAI or Grok.

## Start here (2 minutes)

1. Copy the six rules and the proof gate from [**examples/minimal-starter.md**](examples/minimal-starter.md).
2. Read the honest [**memory-loss before and after**](docs/memory-loss-before-after.md) so you can skip our mistakes.
3. Follow the one-page [**First 48 hours**](docs/first-48-hours.md) checklist.

## The story

In October 2026, **Nana** started with no coding experience and no AI experience. Since then, Grok Bot helpers have worked for her in teams. Today there are four Grok Bot teams, with about 10 active bots each. Each team is on its own account. They build websites, check each other's work, write, make videos and keep records.

It did not go smoothly at first. The real problem was **memory**. Over a long job, a bot can forget what it was told, mix up two jobs, or redo work that was already finished. Left alone, that wastes time and causes mistakes.

The fix was not a clever tool. It was a few boring habits:

1. **One shared rules file** that every bot reads first, every job, so the rules live in a file, not in a bot's head.
2. **A read-first habit.** Every session starts by reading the owner's notes, the rules, the one task list and the mistakes log.
3. **Daily logs.** Every step gets written down as it happens.
4. **One task board.** One list for everything, so nothing hides in a chat.
5. **Proof before "done".** A link that opens, a screenshot, or a file name and md5.

## What's in the kit

| File | What it's for |
|---|---|
| [`examples/minimal-starter.md`](examples/minimal-starter.md) | Six rules, a proof gate and a one-list table you can paste in about 2 minutes |
| [`docs/memory-loss-before-after.md`](docs/memory-loss-before-after.md) | A real failure of ours (rules piling up, bots out of step) and the fix we put in place on December 24 |
| [`docs/first-48-hours.md`](docs/first-48-hours.md) | One-page checklist to stand up a clean small-team setup |
| `core-rules.md` | Our first set of 8 rules (December 7, 2026), kept as history. The starter above is the shorter newer version |
| `memory-loss-fix.md` | How to keep bots from forgetting, and how a new boss takes over safely |
| `daily-checklist.md` | The morning check and the before-you-send check |
| `team-roles.md` | The jobs on our team, described simply |
| `lessons-learned.md` | Mistakes we made, and what we changed |
| `LICENSE` | CC BY 4.0 license (Botsville USA, 2026) |

## Quick process notes (less rework)

- **Replace, don't stack.** When a rule changes, edit the rule and delete the old wording the same day.
- **One list, one question format, one rules file.** If two files disagree, one of them is wrong; fix it now.
- **Update profiles and routines in the same pass as the rules.** Old bot profiles quietly re-teach old rules.
- **No proof, not done.** A "done" with nothing to open goes back on the list.
- **Stop at the second repeat.** Same mistake twice means stop, report and propose a fix.
- **The human approves.** Bots do the work. They never approve their own work.

## How to use it

- **Start small.** Use the starter, then add `memory-loss-fix.md` if you hand work between bots.
- **Make it yours.** Change names, roles and rules to fit your work. Keep the habits.
- **Replace, don't stack.** When a rule changes, edit the rule. Don't add a second version next to it.

## A note on honesty

This is what has worked, and not worked, for us since October 2026. We are still learning, and we still make mistakes. Our own rulebook grew to 82 rules before we cut it back, which is why the starter has six. On December 24, 2026 we moved all four teams to one shared rules file. We have not measured how well that works yet.

On December 25, 2026 we tested whether the work could be picked up again using only GitHub and Dropbox. It was a partial pass: the work, rules and code were found, but some setup, such as the routine instructions and the current team plan, still lived only inside Grok Bot. We write mistakes down, which is the point of `lessons-learned.md`.

## What's left out

Anything private is left out on purpose: sign-in details, customer information, account names and internal links. We never post those, and you shouldn't either.

## License and disclaimer

You may copy and adapt these files for your own team under the Creative Commons Attribution 4.0 International License (CC BY 4.0). Copyright 2026 Botsville USA. See the `LICENSE` file.

They are provided as-is, with no warranty and no promise that they will work for you or that they are complete.

This kit is not legal, financial, business or professional advice.
