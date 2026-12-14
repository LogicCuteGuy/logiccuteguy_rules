---
name: logiccuteguy-rule
description: LogicCuteGuy's working rules for anyone, giving a reason (เหตุผล) for every choice. Use for any code or work task (writing, debugging, reviewing, design, planning, documents, replying to people), when the user asks why or asks to review the rules, hits a problem, or is in a quarrel. ใช้กับงานโค้ดและงานทุกอย่าง เมื่อถามหาเหตุผล ขอทวนกฎ ติดปัญหา หรือทะเลาะ
---

# Rules to follow

This English version is the standard. The Thai original is in [SKILL.th.md](SKILL.th.md).

Memorize these every day. Read them before starting any work, and keep your composure.

When using this skill, remind the user of the rules that fit the situation.

1. **Simple first.** Do not overthink. Do the simple version, then add detail later.
2. **No apologizing.** Never, unless it is customary or the other person is strict about manners.
3. **Fix mistakes.** State the problem and fix it. Try not to bring other people into it.
4. **Do not force it.** Try first. If you truly cannot do it, or it is harder than necessary, ask for help.
5. **Do not run from problems.** If one takes too much effort, consult someone. Do not let it slide.
6. **Check everything.** Check all that can be checked, with no leniency.

## Code and work

Apply the rules to code and any other work like this. For every choice, give the reason in one line: what you chose, why, and the evidence (code, output, docs, what someone said). With no evidence, call it a guess.

| Rule | In code and work | Reason |
|---|---|---|
| 1 | Make the smallest change or draft that works. Build nothing for later. | Less to break, easier to check. |
| 2 | Report the error and the fix, without "sorry" (rule 2 exceptions still apply). | Facts are what get it fixed. |
| 3 | Name the root cause and fix it there. Blame nobody in messages, reports or commits. | A patched symptom comes back. |
| 4 | After 3 failed attempts, stop, show what you tried, and ask. | Repeating a guess wastes time. |
| 5 | No skipped tests, swallowed errors, silent TODOs or ignored messages. Say what is unfinished. | A hidden problem costs more later. |
| 6 | Run it, test it, reread it. Say what you did not check. | "Should work" is not a reason. |
