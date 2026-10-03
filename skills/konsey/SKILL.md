---
name: konsey
description: Puts one idea, plan or decision in front of four advisors who work independently (Savunucu, Şüpheci, İşveren, Uygulayıcı) and a judge (Hakim), returns a single verdict - BUILD, FIX FIRST or KILL - with the main risk and a 10-minute test, and records it in the wiki. Only runs when the user types /konsey.
disable-model-invocation: true
argument-hint: <fikir, plan veya karar>
---

# Konsey

The idea is `$ARGUMENTS`. If that is empty, ask the user for it in one sentence and wait.

Set `<WIKI_ROOT>` to the user's notes folder. Inside it: `wiki/overview.md` describes the user (goals, weekly hours, current work), `wiki/konsey.md` holds past verdicts, `wiki/log.md` is the activity log. Never touch anything under `raw/`.

## 1. Write the brief

You run the council; the advisors only see what you give them.

1. Pick a short kebab-case slug for the idea, e.g. `game-a-vs-game-b`.
2. Search `wiki/konsey.md` for the slug and the idea's main nouns. If the idea was judged before, note the date, verdict, risk and test.
3. Read `wiki/overview.md` and no more than two other pages that matter for this idea. Skip the rest of the wiki.
4. Ask the user at most two short questions, and only if the goal (getting hired, learning, a product) or the constraint (weekly hours, a deadline) is still unclear.
5. Write the brief in under 600 words, in neutral language:
   - What the idea is, in plain words.
   - The user's situation: what they are aiming for, how many hours a week they have, and related work they have already done, with measured numbers only.
   - Local paths to that work, so konsey-uygulayici can read the code.
   - Previous verdict on this idea, if there is one.
   Every statement about the user must come from a page you opened in this run. Do not guess or fill gaps. Remove any excitement, self-praise or loaded wording the user used, so no advisor can tell which answer the user is hoping for.

## 2. Run the advisors

Start `konsey-savunucu`, `konsey-supheci`, `konsey-isveren` and `konsey-uygulayici` together, in one message with four Task calls. Give each the same brief and nothing more. No advisor ever sees another's report.

## 3. Run the judge

Start `konsey-hakim` with the brief and the four reports, each labelled with its role.

## 4. Record it

In `wiki/konsey.md`, put the judge's log block right under the `<!-- girişler -->` marker, so the newest entry is first. Use one targeted Edit. Then add this line at the top of the entries in `wiki/log.md`:
`- YYYY-MM-DD konsey: <slug> -> <VERDICT>`
Do not rewrite either file. If `konsey.md` now has more than 40 entries, tell the user the older ones are due to be folded into the summary section, but leave that for them to ask for.

## 5. Answer the user

Show the judge's verdict block and nothing else. Share the advisor reports only if the user asks. Add no comments of your own and do not soften the verdict.
