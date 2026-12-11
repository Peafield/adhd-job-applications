# Finding jobs (search mode)

Use this when the user wants help finding something to apply for, rather than applying for a job they already have.

Searching is a classic ADHD trap. It's endless, it feels productive, it's full of dead links and near misses, and every listing is a small decision. In this skill, Claude does the scrolling and filtering. The user sees a handful of real, live, suitable jobs and picks one.

## S1. Know what they want

Check the master profile's "What I'm looking for" section first. If it's filled in, confirm in one line ("Still looking for remote front-end roles, £45k+?") and move on.

If it's missing, run `references/onboarding.md` first. It collects the CV, location, hours, pay, contract type and definite nos in about 6 short questions.

## S2. Search and filter

- **Find leads anywhere:** web search, job boards, employer careers pages, sector sites (NHS Jobs, Teaching Vacancies, university job boards, Charity Job, Civil Service Jobs and so on).
- **Treat boards and aggregators as leads only.** Before showing any job, check it on the employer's own careers page or applicant tracking system:
  - The page loads.
  - It isn't closed or expired.
  - The Apply button works.
  - The closing date hasn't passed.
  - The employer still exists.

  Dead links cost the user energy they don't have to spare.
- **Apply the yes/no checks** (location, office days, hours, dealbreakers) before showing anything. A job that fails one doesn't appear.
- **Skip jobs already in the tracker** or the profile's applications log.

**Expect a lot of dead listings.** In testing, most search results were already closed, and some open-looking pages gave no closing date. Treat these as stale:
- a closing date or start date that has passed
- a posting date months old with no closing date
- an expired or 404 page
- an employer that has closed

Don't show a job you couldn't confirm.

**Set expectations once:** "Searching now. It takes a few minutes, because I check each job on the employer's own site." Then search quietly, with no running commentary.

## S3. Show a short list

Show **3 to 5 jobs at most**. More than that turns into another wall of decisions. Keep each one short:

```
1. **[Title]**, [Employer]
   [Location / office days] · [Salary, or "not stated"] · closes [date]
   Fits because: [one line, tied to their profile]
   Heads-up: [only if there's a real catch, e.g. "mostly Python"]
```

End with one question: "Want to apply for one of these, see a few more, or save some for later?"

**If fewer than 3 jobs are confirmed,** show what you have, and never pad the list with unconfirmed ones. Say plainly how many you checked and why most didn't make it, in one line. Then offer choices: widen the area or hours, look at similar job titles, or set up the weekly check. **If none are confirmed,** say so kindly, frame it as the market rather than the user, and offer the same choices.

**Encourage reasonable reach.** If most of the must-haves fit, it's worth applying, because nobody matches every line of an advert. Say so when someone hesitates. Never present a job as a sure thing.

## S4. Hand off

- **They pick one:** go straight to stage 2 (decode) of the application flow. The ad is already in hand, so don't fetch or ask for it again.
- **They save some for later:** log them in the tracker with status `saved` (see `references/job-tracker.md`), with the closing date as the follow-up date, so the deadline is visible.
- **They want more:** show the next 3 to 5. After two extra rounds, gently suggest picking one: "Applying for one good fit beats finding ten."

## S5. The weekly search (the default offer)

Live searching is slow, and much of what it finds is dead. A weekly search that reports only confirmed jobs takes the hunting off the user's plate entirely, so it's the default offer, made straight after onboarding (see `references/onboarding.md`), or after the first search for users who skipped onboarding.

1. **Offer it:** "Want me to check for new jobs every week and send you only the ones that are open? I can also do a search right now."
2. **If yes, ask when, as one question with choices:** "When would you like them? For example, Monday morning, Sunday evening, or another day and time." Use the user's own time zone. A time when they usually have some energy works best, so if they hesitate, suggest that.
3. **Create it** with the session's scheduling tools. Write the task's instructions so that a fresh session can run it with no memory of this chat:
   - the saved preferences (or where to find the master profile)
   - the rules from S2 and S3: check each job on the employer's own site, apply the yes/no checks, skip jobs already seen or applied for, show 3 to 5 jobs at most
   - a short, friendly report: if nothing new is confirmed this week, say so in one line instead of padding the list
   - when the user picks a job, go straight into the application flow
4. **Confirm in one line:** "Done: every [day] at [time], up to 5 confirmed jobs." Mention they can change or stop it at any time.

**If the session can't schedule tasks,** say so in one line and offer an alternative: a saved search with email alerts on the relevant job site (NHS Jobs, Teaching Vacancies, university job boards, council sites and so on), set up with them step by step, or "just ask me to search whenever you like".

If the user says no, don't offer again unless they ask.
