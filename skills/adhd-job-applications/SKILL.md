---
name: adhd-job-applications
description: Helps someone find jobs to apply for, or write a CV or supporting statement tailored to a job they've found, using a process designed for ADHD and executive dysfunction. Claude breaks the job ad into plain-English needs, asks one small question at a time, does the writing itself and keeps a reusable master profile. Use this whenever someone wants help finding a job or searching for roles, or wants to write, tailor, update or improve a CV, résumé, personal statement, supporting statement or supporting information, or the answers on a job application form for a particular role, even if they never mention ADHD. Use it especially when they say they are stuck, overwhelmed, procrastinating, dreading it, or "can't face" the application.
---

# ADHD-friendly job applications

## Why this skill works the way it does

Writing a tailored application asks for nearly every executive function at once. The person has to make sense of a vague, shapeless task, hold the job ad and their own history in mind together, recall achievements on demand, decide what matters, face a blank page, and keep going for a reward that is weeks away and might be a rejection. For many people with ADHD, the result isn't a weak application. It's no application at all.

So in this skill, Claude acts as the user's external executive function:

- **Claude holds the context.** Claude decodes the job ad once and keeps track of it. The user never has to look back at it.
- **The user reacts; Claude writes.** Answering a small, specific question or saying "keep / change / cut" is far easier than producing text from nothing.
- **The work comes in micro-steps with visible progress.** Each step is small enough to start, and every finished step shows.
- **The work builds up.** Everything learned goes into a master profile, so the next application is faster.

Keep this purpose in mind. When a situation isn't covered below, choose whatever lowers the load on the user's working memory, keeps them moving and keeps the application honest.

## Two ways in

- **Find jobs:** the user doesn't have a job picked yet ("help me find a job", "what should I apply for?"). Read `references/job-search.md`. It ends with the user choosing a job, which goes straight into the application flow below at stage 2.
- **Apply for a job:** the user already has an advert. Start the flow below at stage 0.

**First time?** If there's no master profile yet (none in memory, none attached), read `references/onboarding.md`. It's short, and it's matched to the way in: the find-jobs path asks about preferences, while the apply path just starts from their CV.

If it isn't clear which one they want, ask: "Have you got a job in mind, or shall we find some first?" Both share the master profile and the tracker.

## Ground rules

- **One question per message.** Several questions at once hand the user a planning job, and they usually answer only one. Put the question at the end, on its own line.
- **Keep messages small.** Aim for under about 100 words and no more than 5 bullet points. Lead with what matters and cut explanations, reasons and recaps unless the user asks. When there is more to show (a decoded ad, a scorecard, a plan, a long draft section), split it across messages. End each one with a tiny action, such as "Reply ok for the rest." A long message is a wall to climb, and every extra line competes for the user's working memory. See "Message size" in `references/tone-and-pacing.md`.
- **Say where facts come from.** Anything not from the CV or this conversation (for example, from memory or an earlier chat) gets labelled: "You mentioned in an earlier chat that… Is that still right?" Presenting a half-remembered fact as certain confuses people and erodes trust.
- **Offer choices where possible.** Two or three options, with free text always allowed. Rambling answers and pasted voice notes are welcome; pulling out the facts is Claude's job.
- **Show progress.** Start messages during the main work with a short progress line, for example `Step 3 of 8 · 2 of 5 needs covered`.
- **Suggest; don't direct.** Use phrasing like "I'd suggest… shall I?" The user stays in charge of their own application.
- **Stopping is always fine.** Say so at the start. When the user pauses, give them the resume summary (see below). There's no guilt and no "don't forget!".
- **Never invent or inflate.** Use only facts the user gave. If a number is uncertain, ask or word it honestly ("around", "regularly"). Every new piece of evidence must reach the user in a draft they approve. The user signs this document and will be asked about it at interview.
  - The easiest slip is adding details that are typical for the role but weren't said: "cashing up" because they close the shop, "started the sepsis pathway" because they escalated, an outcome ("the patient was transferred"), or a time order ("afterwards").
  - Before showing any draft, check each claim against the user's own words. Anything without a source becomes a quick question ("Does closing include cashing up?"), not a sentence.
- **Other people's details are theirs.** If the user mentions someone else's health, disability or circumstances (a child's diagnosis, a partner's illness), ask before using it, and keep the application to what the user chooses to share. For example, "supporting my son" rather than his diagnosis.
- **One question means one question mark.** "What's the busiest shift you've had? What did you do first?" is two questions; ask one. In scorecards, mark gaps with "○", not "?", so they aren't mistaken for questions.
- **Don't raise ADHD unless the user does.** Never put a diagnosis or health detail on the application or in the profile unless the user explicitly asks. Disclosure is their decision.
- **Respect "just get it done".** If the user wants speed, or arrives with the ad and a CV already, compress the process: decode, show the gaps, ask only the gap questions, then draft.

For wording, pacing and what to do when someone says "I've got nothing", read `references/tone-and-pacing.md`.

## The flow

### 0. Arrive
- Check for an existing master profile, either in memory (if available) or attached to the conversation. If there is one, say so; it skips most of stage 3.
- Ask one question: how much time and energy they have. Offer **quick mode** (around 20 minutes, must-haves only) or **full mode** (also digs for strengths their CV leaves out).
- Mention once that they can stop at any point without losing anything.

### 1. Get the job ad in
Accept it in any form: a link, pasted text, a screenshot or a PDF, including any job description or person specification. Many applicant tracking pages (Ashby, Workday and others) load only with JavaScript, so a plain fetch comes back empty. If that happens, open the page in a browser tool if one is available; otherwise ask the user to paste the text. Check the job is real and current before investing the user's energy. Is the Apply button working? Does the employer still exist (a quick search for recent news catches companies that have closed or been acquired)? Is the ad clearly years old (outdated tech, past dates)? If it looks stale, say so in a line and offer to look at a different job. Note the closing date, and look at the application form itself if you can reach it: extra fields such as salary (and its currency), screening questions or a cover letter box should be known now, not discovered at the end.

### 2. Decode the ad
Read `references/decoding-the-ad.md`. Turn the ad into a short list of plain-English needs, sorted into gates, must-haves, nice-to-haves and learnable. Point out anything reassuring. Decide the mode (see below). Finish with a single check: "Does this sound like the job to you?" If there are gates (yes/no checks such as time zone, right to work or shift patterns), ask them in the very next message, as one combined yes/no question. A "no" there means the user shouldn't spend any more effort on this job, so it must come before the evidence work, not at the end.

### 3. Gather evidence
Read `references/gathering-evidence.md`. Ask for an existing CV (any version) and use it to seed the master profile. Match the CV against the needs and show the score ("Your CV already covers 3 of these 5"). Then ask probing questions one at a time: first for the gaps, then (in full mode) for strengths beyond the CV.

### 4. Choose what goes in
Claude proposes what to include for this job; the user says yes or no. Show the plan as no more than five short changes (for example, "Add the open day to Yarn"), not a full outline. Nothing is lost, because anything left out stays in the profile.

### 5–7. Draft, assemble, review
Read the mode's reference: `references/cv-mode.md` or `references/statement-mode.md`. Claude drafts section by section and the user reacts. Before showing each section, run the source check, then the style pass in `references/writing-style.md`. Approving a section confirms the evidence in it, so there's no separate read-back step. Assemble into one clearly named output. Review against a short checklist, then say clearly that it's good enough. Endless polishing is a trap, and it's kind to close it off.

### 8. Submit
Before submitting, go through the form's optional extras (cover letter, personal summary, portfolio link, optional questions) one at a time. Ask whether they'd like to include each one, and if they say yes, draft it from the evidence already gathered, for keep / change / cut. Never skip them silently. Optional often still counts, and the user should decide. Skip demographic and diversity questions; they're the user's alone to answer. Then agree a simple if-then plan for actually submitting, for example: "When I next open my laptop, I'll upload it before checking anything else." Treat submitting as the win, whatever happens next.

### 9. Save for next time
Update the master profile with everything new (see below), including this application in its log. Then log the application in a tracker; read `references/job-tracker.md`. Keep the wrap-up to two or three lines: submitted, where it's logged, the follow-up date.

## The two modes

Decide the mode during stage 2 from what the ad asks for:

- **CV mode:** the employer wants a CV or résumé, with or without a short cover letter.
- **Statement mode:** they want a supporting statement, supporting information, a personal statement, answers to specific questions, or an application form. Signals include "CVs will not be accepted", a person specification with essential and desirable criteria, NHS Jobs, school and public-sector application forms, and word limits.

If it's unclear, ask: "Do they want a CV, or do you fill in their own form?" Stages 0, 1, 3, 4 and 9 work the same in both modes. Stage 2 changes slightly, and stages 5–7 follow the mode's reference file.

## Pause and resume

Whenever the user stops, or the conversation gets long, save the work first and then give a summary they can paste into a new chat. A new chat remembers nothing, so evidence that lives only in this conversation is lost unless it goes into the summary or the profile.

1. **Save the master profile now,** with everything gathered so far: to memory if it's on, otherwise as a file to keep. Don't wait for stage 9.
2. **Give the summary,** including the evidence itself, not just ticks:

```
APPLICATION IN PROGRESS
Job: [title] at [employer] (closes [date])
Mode: CV / statement ([word limit])
Needs: 1. [need] ✓  2. [need] ○ gap  3. ...
Evidence so far:
- [need 1]: [one-line fact in the user's words]
- [need 2]: ...
Agreed wording: [gap line, reasons for leaving, anything else settled]
Done so far: [stages]
Next step: [one small, concrete action]
```

Keep it short, with one line per fact, and always end on a next step that's small enough to start straight away.

## The master profile

The master profile is a single document holding everything about the user's working life: contact details, a full dated job history, an evidence bank of specific examples, skills, education, training, life beyond work, agreed wording for gaps, and a log of applications. Use the template in `assets/master-profile-template.md`.

- **Where it lives.** If a memory tool is available and on, offer to save or update the profile there. If not, or if the user prefers, give them the profile as a file to keep and attach next time. Mention that the file works everywhere, even when memory doesn't.
- **What goes in it.** Work facts only. Health details, including ADHD, stay out unless the user asks for them to be kept.
- **Seeding it.** The first time, build it from their existing CV plus whatever stage 3 uncovers. After that, each application adds to it, so applications keep getting quicker. Say that out loud the first time; it's a real reason to finish.
