# Stage 9: Job tracker

Keeping track of applications is itself an executive-function job: which ones went out, which need a follow-up, which ever replied. A tracker holds that information so the user doesn't have to, and the follow-up flag means nothing quietly slips.

## 1. Find their tracker

- **They already have one.** It may be known from memory, the master profile, or because they mention it. Add this application there, in whatever form it takes (a tracker page, a spreadsheet, Notion and so on), using the tools available. Don't offer a new one.
- **They don't have one.** Offer it once, as a single question, after they've submitted: "Want me to set up a simple tracker for your applications? It flags when to follow up." If they say no, the applications log in the master profile is enough. Don't offer again.

## 2. Create one (first time only)

**If the environment can publish artifact pages that store data** (an artifact tool with a `db` or database capability):

1. Build a single self-contained page to the spec below. Use a deadline countdown only if the user has a real deadline (a contract ending, notice period, visa date) that's known from this conversation, memory or the master profile. Don't ask just for the tracker's sake.
2. Publish it as a new artifact titled "[Name]'s Job Hunt", then declare the `db` capability (`{db:{}}`). Publish first, then declare.
3. Write the application as a document in the `applications` collection (see the fields below).
4. Put the tracker's link in the master profile, and save it to memory if memory is on, so future applications find it.

### Tracker page spec

The page reads and writes the `applications` collection (fields in section 3). It should be calm and quick to scan, because the user opens it to see where things stand without thinking hard.

- **Header:** "[Name]'s Job Hunt". If there's a deadline, show the number of days left beside it, e.g. "23 days until 31 Dec, when my contract ends". On the day itself, say so. Once the date has passed, say gently that they can keep going at their own pace. Never use a red alarm.
- **Stage counts:** a row of tiles for Applied, Screening, Interviewing, Offers and Follow-ups due. Mute any tile that's zero.
- **Filters:** Active (saved, applied, screening, interview, offer), Closed (rejected, withdrawn) and All, each with a count. Open on Active.
- **Application rows:** newest applied first. Each shows the company, role and a meta line (location · salary · how they applied). It also shows the applied date with "3 days ago", the follow-up date, a status dropdown that saves straight away, a link to the advert (https only) and an Edit button. Notes sit in a collapsible section.
- **Follow-up flag:** an application is due when its status is saved, applied or screening and its `followUp` date is today or earlier. Mark it with a small amber "Follow-up due" label, not red.
- **Add and edit:** an "Add application" button opens a form with all the fields. Company and role are required, and the applied date defaults to today. Follow-up fills in as applied + 7 days until the user changes it by hand. Editing uses the same form and adds a Delete button that asks for confirmation.
- **Empty and error states:** with no applications, say how to add the first one. If a save fails, show a short plain message and keep the user's input. If the page can only read, hide the editing controls.
- **Care:** escape all stored text before displaying it, give every control a label, keep a phone-width layout usable, and show a brief "Saved" toast after changes.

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
