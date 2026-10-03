---
name: konsey
description: Runs a council of four independent advisors (Savunucu, Şüpheci, İşveren, Uygulayıcı) plus a judge (Hakim) on one idea, plan or decision and returns a single verdict - BUILD, FIX FIRST or KILL - with the biggest risk and a 10-minute test, then logs it to the wiki. Runs only when the user types /konsey.
disable-model-invocation: true
argument-hint: <fikir, plan veya karar>
---

# Konsey

Input: `$ARGUMENTS`. If empty, ask for the idea in one sentence and stop.

Wiki root: `<WIKI_ROOT>` (set this to your notes folder). Log file: `wiki/konsey.md`. Profile page: `wiki/overview.md` (who the user is, their goals, time budget). Never edit anything under `raw/`.

## 1. Brief (you, the orchestrator)

1. Make a kebab-case slug for the idea (e.g. `game-a-vs-game-b`).
2. `Grep` the slug and its key nouns in `wiki/konsey.md`. If a previous verdict exists, keep its date, verdict, risk and test.
3. Read only what the idea needs: the profile page plus at most two relevant project/person pages. Do not read the whole wiki.
4. If goal or constraint is still unknown, ask at most 2 short questions (goal: hiring / learning / product; constraint: hours per week, deadline). Otherwise do not ask.
5. Write a NEUTRAL brief, max 600 words:
   - The idea, stated plainly.
   - Context: the user's targets (e.g. the kind of job or market they aim for), weekly time budget, relevant existing work with measured numbers only.
   - Local repo path(s) for that work, so konsey-uygulayici can read them.
   - Every fact about the user must come from a page you read this run; never infer or fill in.
   - Previous verdict on this idea, if any.
   - Strip all enthusiasm, self-praise and leading phrasing from the user's wording. The advisors must not be able to tell what the user hopes to hear.

## 2. Advisors - in parallel, one message, four Task calls

Launch `konsey-savunucu`, `konsey-supheci`, `konsey-isveren`, `konsey-uygulayici` simultaneously. Each receives the identical brief and nothing else. Never show one advisor another advisor's output.

## 3. Judge

Launch `konsey-hakim` with: the brief + the four outputs, labelled by role.

## 4. Log

Insert the judge's log block at the TOP of the entries in `wiki/konsey.md` (directly under the `<!-- girişler -->` marker) with one targeted Edit. Then add one line at the top of the entries in `wiki/log.md`:
`- YYYY-MM-DD konsey: <slug> -> <VERDICT>`
Small targeted edits only; never rewrite either file. If `konsey.md` has more than 40 entries, tell the user it is time to roll older ones into the summary section - do not do it unasked.

## 5. Reply to the user

Show only the judge's verdict block. Offer the four advisor outputs only if asked. No commentary of your own, no softening of the verdict.
