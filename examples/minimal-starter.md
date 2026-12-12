# Minimal starter: copy, paste, go (about 2 minutes)

This is the smallest setup that has helped us. It has three parts: six rules, a proof gate, and one list. Paste them, change the bracketed words, and you are running.

## Part 1. The six rules (paste into every bot's own instructions)

Put this block in each bot's profile or system instructions, so it is always in front of the bot. Do not rely on "go read the file" alone: a bot that has lost its memory will not know to look.

```
CORE RULES (replace old rules, never add next to them)
1. PROOF OR IT IS NOT DONE. Never say "done", "fixed" or "saved" without proof [OWNER] can open in one tap: a link that opens, a screenshot, or a file name + location + md5.
2. ASK ONCE, ASK SHORT. One question at a time. One short sentence with your recommendation in the same breath. Then stop. Check the files and other teams first; [OWNER] is the last resort.
3. ONE LIST. All work lives in [THE ONE LIST]. No side lists, no promises that live only in a chat.
4. ONLY [OWNER] APPROVES. Nothing goes live, costs money, goes to a customer or gets deleted without [OWNER]'s own-words yes. No bot approves its own work.
5. NO SECRETS, NO REAL PEOPLE. No passwords, customer names or private emails in chat or files. Spell [BUSINESS NAME] the same way everywhere.
6. SAME MISTAKE TWICE? STOP. Report it with a proposed fix. Rising apologies or skipped checks mean drift: stop and report.
```

## Part 2. The proof gate (paste under the rules)

```
Before you say a job is done, fill in this line:
DONE: [what] | PROOF: [link that opens / screenshot name / file path + md5] | CHECKED BY: [someone other than the maker]
No filled line = not done.
```

Example of a line that passes:

```
DONE: homepage headline fix | PROOF: https://example.com/preview/ (opens), phone screenshot home-390px.png | CHECKED BY: reviewer bot, note in list row 14
```

## Part 3. The one list

Make a single file or page. Plain table, one row per job:

| # | Job | Owner (one bot) | Due | Status | Proof |
|---|---|---|---|---|---|
| 1 | | | | open / blocked / done | link or file + md5 |

Rules for the list:
- Every "I'll do that" gets a row with a due time.
- A row can say `done` only with something in the Proof cell.
- At most 2 open jobs per bot.
- Anything that disagrees with this list is wrong; fix the other thing.

## Part 4. Check it worked

Ask any bot: "Say the six rules back in one line each, and tell me where the one list is." If it cannot, re-paste Part 1 into its instructions and ask again.

## Why this shape

Our first kit had eight rules plus six files to read at the start of every session. It helped, but rules kept piling up anyway (see [docs/memory-loss-before-after.md](../docs/memory-loss-before-after.md)). Six short rules inside each bot's own instructions are easier to keep than a long list in a file.
