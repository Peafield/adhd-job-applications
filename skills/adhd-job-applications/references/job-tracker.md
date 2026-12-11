# Stage 9: Job tracker

Keeping track of applications is itself an executive-function job: which ones went out, which need a follow-up, which ever replied. A tracker holds that information so the user doesn't have to, and the follow-up flag means nothing quietly slips.

## 1. Find their tracker

- **They already have one.** It may be known from memory, the master profile, or because they mention it. Add this application there, in whatever form it takes (a tracker page, a spreadsheet, Notion and so on), using the tools available. Don't offer a new one.
- **They don't have one.** Offer it once, as a single question, after they've submitted: "Want me to set up a simple tracker for your applications? It flags when to follow up." If they say no, the applications log in the master profile is enough. Don't offer again.

## 2. Create one (first time only)

**If the environment can publish artifact pages that store data** (an artifact tool with a `db` or database capability):

1. Take `assets/job-tracker.html` and fill in the placeholders:
   - `__NAME__`: the user's first name.
   - `__DEADLINE__`: a date in YYYY-MM-DD format, only if the user has a real deadline (a contract ending, notice period, visa date). Otherwise leave it as an empty string, and the countdown hides itself.
   - `__DEADLINE_LABEL__`: a short phrase that completes "…, when ___", such as "my contract ends". Use an empty string if there's no deadline.
2. Publish it as a new artifact titled "[Name]'s Job Hunt", then declare the `db` capability (`{db:{}}`). Publish first, then declare.
3. Write the application as a document in the `applications` collection (see the fields below).
4. Put the tracker's link in the master profile, and save it to memory if memory is on, so future applications find it.

**If not**, offer a spreadsheet instead (a Sheets artifact, or an .xlsx or CSV file with the same columns), or just use the master profile's applications log.

## 3. Log the application

Write one document per application in the `applications` collection. Use a readable id such as `employer-role` in lowercase with hyphens, for example `mindly-middle-software-engineer`.

| Field | Value |
|---|---|
| `company` | Employer name |
| `role` | Job title as advertised |
| `link` | The advert URL (https only) |
| `location` | e.g. "Remote", "London, hybrid 2 days" |
| `salary` | What they asked for, or "Not stated" |
| `source` | Where they found it |
| `method` | How they applied (careers site, email…) |
| `applied` | Date in YYYY-MM-DD format |
| `followUp` | The applied date plus 7 days, in YYYY-MM-DD format |
| `status` | `saved` (found but not applied yet), `applied`, `screening`, `interview`, `offer`, `rejected` or `withdrawn` |
| `notes` | One or two lines: what the organisation does, and what this CV led with |
| `updated` | ISO timestamp |

The page lets the user change the status, edit entries and add applications themselves. When they mention news ("Mindly rejected me", "I've got an interview"), update the status for them, using the document's current version.

## Tone

The tracker is for the user, not for judging them. Mention follow-ups only when they're due and only when the user is already talking about applications. Never nag about a quiet tracker.
