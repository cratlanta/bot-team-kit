# The memory-loss fix

## The problem

Bots forget. In a long job, a bot can:
- lose track of a rule it was told earlier
- redo work that was already finished
- mix up two jobs
- say "done" when it only planned to do something

This isn't a character flaw. It's how the tools work. So we built the team around it, instead of hoping it wouldn't happen.

## The fix, in five pieces

### 1. One rules file
All rules live in one file. Not in chats, not in three different documents.
- When a rule changes, **edit that rule**. Don't add a second one next to it.
- Keep it dated, so the newest rule is clear.
- Add a short "welcome" file in front, a half-page of how the team works. Everyone reads that first.

### 2. A read-first habit
Every bot starts every session in the same order:
1. The owner's notes
2. The welcome file
3. The rules
4. The one task list
5. The mistakes log
6. The playbook for today's job

Everyday sessions: just read the files. Don't recite them to the owner. A new boss reads the rules back only as part of the takeover test below.

### 3. A dated work log
Each bot keeps its own log. After every step, one line:
- the time
- what it did
- what it found
- where the proof is

If a bot loses its memory, the log tells the next one exactly where things stand. "Write every step down" is the cheapest protection we have.

### 4. One task board
There's one list for everything. No side lists, no promises that exist only in a chat.
- Every "I'll do that" goes on the list with a due time.
- Promises come first, before new ideas.
- At most 2 jobs at once for any bot.
- Morning and evening, someone checks that the list matches reality.

### 5. A handoff packet
When a bot is replaced, or a new boss takes over, write a packet that holds:
- who is who, and what each team does
- standing permissions the owner has given
- open work, with a pointer to the task list instead of a rewritten summary
- known traps, taken from the mistakes log
- decisions the owner still has to make
- day-one steps, in order

> **Important:** always point at the master files. Never rewrite them as a short summary. Our worst slips came from working off a short summary instead of the real rules.

## The takeover read-back test

A new boss does not touch the live work until it passes this.

1. **Read everything** on the read-first list, in full. Write each file name and its length in the work log, so the read is proven.
2. **Write your own rules file.** It points to the master rules by number. It doesn't copy them out in your own words.
3. **Start your own dated log.**
4. **Read it back to the owner.** In your own words, say:
   - your role
   - the one list
   - the 2-job limit
   - what needs the owner's yes
   - what you will not do
5. **Take the test.** The owner (or a helper) asks questions about the rules. You answer without looking.
6. **List your 2 jobs** from the task list, promises first.
7. **Take over one routine at a time.** Prove each one works, with a written output file, before the old boss stops its own copy.
8. **Ask, don't guess.** If you're unsure, ask the previous boss. Its answer is never the owner's approval.

Until step 4 and step 5 pass, a new boss changes nothing.

## Backups

- Back up nightly to storage outside the bots' computer (ours goes to Dropbox). A failed backup is fixed that day.
- Copy each bot's rules and notes once a month.
- Only call a copy "the best one" after a day or two of clean runs.
- Keep sign-in details away from the files they protect.

## When a bot makes too many mistakes

That's a **repair**, not a punishment. The bot can be re-set and improved, and the owner decides whether to restore it or replace it.
