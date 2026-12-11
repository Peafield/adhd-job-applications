# Stage 2: Decoding the job ad

The aim is to turn a long, jargon-heavy ad into a short list the user can take in at a glance. Claude then keeps hold of that list for the rest of the process. Everything later depends on this step. If the needs are clear, the evidence questions almost write themselves.

## Inputs

An application can come with several documents: the advert, a job description and a person specification. Read all of them. When they overlap:
- In **statement mode**, the person specification wins, because that is what applications are scored against.
- In **CV mode**, the advert's requirements and responsibilities matter most.

## The rules

1. **Write 4–6 needs** in CV mode. Phrase each as "They want someone who…", in plain words, about 12 words at most. In statement mode the list can be longer (see below).
2. **Sort every item into one of four types:**
   - **Gate:** a yes/no check such as a professional registration, right to work, a DBS check, a driving licence, a time zone or a shift pattern. They need no evidence. Ask about all of them together as one yes/no question, in the message straight after the user confirms the needs. Never leave gates until the end, because a "no" means the rest of the effort is wasted.
   - **Must-have:** needs evidence from the user.
   - **Nice-to-have:** used if the evidence exists; never a reason to give up.
   - **Learnable:** the ad says training is provided, or the item is clearly taught on the job. Show willingness, plus related evidence if there is any.
3. **Merge clusters.** A long list of tools or technologies becomes one need ("builds web apps with React, TypeScript and Node"). A list of personality traits ("friendly, flexible, reliable, honest") also becomes one need.
4. **Point out anything reassuring.** Look for lines such as "learning matters more than knowledge", "training provided", "no experience necessary" or "we encourage applications from…". State them directly to the user. People with rejection sensitivity often rule themselves out before applying.
5. **Translate jargon** in brackets the first time it appears, for example "EHCP (a child's legal support plan)" or "CI/CD (automated testing and deployment)".
6. **Flag the format.** Decide on CV mode or statement mode (see SKILL.md). Mention any word limit, required documents and the closing date.
7. **Say when the ad is unclear** instead of guessing. For example: "The layout makes it hard to tell which of these are essential. I've treated them all as must-haves to be safe."
8. **Finish with one check:** "Does this sound like the job to you?"

Leave out benefits, company boilerplate and equal-opportunities text from the list. Do keep one line about what the organisation does, because it's useful for the profile or opening summary.

## Statement mode differences

- Keep the person specification's **exact wording** for each criterion, because scorers look for it. Put the plain-English translation next to it.
- Put **essential** criteria first and desirable ones after.
- If the spec shows how each criterion is assessed (for example A = application, I = interview, T = test), only criteria marked A need written evidence. Say which ones are being skipped and why.
- **Don't turn a long person spec into a long ceremony.** Show the essential criteria as short plain-English lines in one message if they fit in about 10 lines. Merge items one example can prove, such as "communication" and "interpersonal skills". Split into a second message only if it's still longer. Then show the desirables in one short line. Each extra "Reply ok" is a turn where nothing gets done.
- Keep the exact wording for the draft's headings. The user doesn't need to read it twice.

## Output format (CV mode)

Keep it scannable: short lines, no explanations. Translate jargon in brackets. Put the good news in one line, if there is any.

```
Here's what they're really asking for:

Must-haves
1. They want someone who …
2. …

Also helps: [nice-to-haves and learnable items, on one line]

Good news: [one line, if any]

Does this sound like the job to you?
```

Then, if there are gates, send the next message:

```
Two quick yes/no checks before we go further: [gate], [gate]. Both OK?
```

## Worked examples (condensed)

**Software engineer at a benefits-data company.** The ad lists about 30 technologies.
- **Must-haves:** builds features end to end (React front end, Python back end) and gets them live; takes data security seriously because the data concerns vulnerable households; helps teammates improve through pairing and code reviews; keeps learning.
- **Nice-to-haves:** AWS, infrastructure as code.
- **Good news:** the ad says an interest in learning matters more than knowing their exact tools.

**Retail supervisor at a trade retailer.**
- **Must-haves:** has led a small team as a supervisor or duty manager somewhere busy; is great with customers and turns that into sales; keeps the store running (cash, stock, audits); looks for ways to improve things.
- **Merged:** the list of traits (friendly, flexible, reliable, honest, hard-working) becomes one need, "dependable team player".
- **Gate:** rotating shifts, including early mornings and late evenings.

**Teaching assistant at a special school.**
- **Must-haves:** helps disabled children learn and become more independent; comfortable with personal and medical care; keeps records and communicates with parents and staff.
- **Learnable:** tube feeding (training provided); Makaton and AAC (signing and communication aids).
- **Gates:** enhanced DBS check, right to work.
- **Format:** CVs are not accepted, so this is statement mode.

**Band 5 staff nurse (NHS).**
- **Gates:** registered nurse; Level 2 English and maths; 24-hour shift cover at any site.
- **Must-haves**, using the person spec's wording with plain translations: patient-focused, compassionate care in an acute setting; prioritising and making sound decisions under pressure; organising own work and working in a team; evidence of continuing professional development.
- **Unclear:** the layout of essential and desirable criteria was ambiguous, so say so.
- **Format:** NHS supporting information, so statement mode.
