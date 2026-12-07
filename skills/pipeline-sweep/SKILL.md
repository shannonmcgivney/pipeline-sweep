---
name: pipeline-sweep
description: End-of-day sales pipeline sweep. Reads the day's business email and meeting transcripts, updates the CRM pipeline (dated notes, stage, next action, follow-up date, new contacts and leads), saves follow-up and nudge emails as Gmail drafts, starts first drafts of any proposal or quote you promised, puts follow-ups on your to-do list and writes back the ones you checked off, and ends with one short summary you can read on your phone. Never sends anything. Use when someone says "run my pipeline sweep", "sweep my inbox into the pipeline", "update my CRM from today's emails and meetings", "end of day pipeline run", "who do I need to follow up with", "set up a daily pipeline sweep", or when a scheduled pipeline routine fires, even if they don't say "sweep".
---

# Pipeline sweep

Turn a day of email and meetings into an up-to-date pipeline, ready-to-send drafts and a short summary, so the owner only has to review and hit send. It runs on demand or once a day on a schedule.

Everything specific to one business (which inbox, which CRM, stage names, booking link, prices, where drafts go) lives in a config file, not in this skill. Read it first.

## Hard rules

- **Never send.** No sending, scheduling or reply-sending email. The only email writes allowed are **drafts**.
- Never sign in, enter passwords or change settings. Never label, archive, trash or delete email.
- In the CRM: never delete, archive or overwrite existing content, and never change the schema. Only add dated notes to the bottom of a record, update fields, or create records.
- Never invent facts, prices, outcomes, partners, approvals or shared history. What you don't have becomes a visible placeholder like `[YOU: price]`, `[ATTACH: file]` or `[LINK: one-pager]`.
- Keep personal data out: organization, role, work email and the business facts only. No personal phone numbers, health, family, travel or location details, even if they came up. Remarks about third parties and anything said in confidence stay out too.
- Write like a person: plain, short, warm, no em dashes, none of the usual AI tells listed in `references/writing-rules.md`. If the human-writing skill is installed (github.com/shannonmcgivney/human-writing), run its checker on every draft and fix every flag.

## Step 0. Setup

1. **Config.** Read `~/.claude/pipeline-sweep/config.md`. If it's missing, this is the first run: follow `references/setup.md` to build it with the user (it asks only what it can't find), then stop and show the config. On a scheduled run with no config, write one line saying setup is needed and stop.
2. **Window.** Read the last line of the run log named in the config (format `<ISO time>\tOK\t<summary>`) and process everything since then. No log: the last 24 hours. Never look back more than 72 hours. In Claude.ai, where there's no log file, use the last 24 hours unless the user names a window.
3. **Connectors.** Load the tools the config lists (email, CRM, meeting notes, to-do list) with ToolSearch if they're deferred. If one needs signing in, skip the steps that need it, finish the rest, and put "Reconnect <connector>" at the top of the summary. If the CRM isn't connected, stop: don't write pipeline notes anywhere else.
4. **Schemas.** Fetch the CRM pipeline and contacts schemas now. Someone may have renamed a field or a stage since the config was written. If a field the config names is gone, skip writes to it and flag it.

## Step 1. Finished to-dos into the pipeline (optional)

Skip this step if the config names no to-do app. Otherwise, before reading any email, check what the owner already did:

1. **Pull the tasks the owner completed in the window**, in the to-do projects the config maps to the pipelines. Keep only the ones this sweep made: titles shaped `<Org> (<first name>): Follow up <reason>` or `Review draft <type>: <Org>`. Leave every other task alone.
2. **Skip the ones the sweep closed itself.** If the record is Lost or Closed, the sweep completed that task in Step 6 last time; there's nothing to log. Also skip a task already noted on the record (look for its title in the record's notes).
3. **Match each task to its CRM record** by the record link at the top of the task description. No link: match by org name, the same way as "Matching" below. If it still isn't clear, list it under Problems and write nothing.
4. **Write it to the record** (see "Writing to the CRM"), with the task as the source:
   - **Follow-up done:** add `## <date completed>: Follow-up done` with one bullet: "Marked done in <app>: <task title>". Clear the follow-up from Next Action, keeping anything else still open. If the record is still open and nothing newer gives a date, set Follow-up about a week after the completion date. Don't change the stage: checking off a task says the owner reached out, not how they answered.
   - **Draft reviewed:** add `## <date completed>: Draft reviewed` with the draft link, and set Next Action to "Send <type> to <first name>". Don't mark it sent unless a later email shows it went out.
5. **Keep the later steps honest.** A follow-up marked done counts as the owner having followed up that day: Step 4b doesn't draft a nudge for that thread for 5 days, and Step 6 doesn't reopen or recreate the finished task. Step 6 makes a new task only if this run sets a new Follow-up date.

Email and meetings in Steps 2 and 3 can still move the record further. They come after this step, so the newest news wins.

## Step 2. Email into the pipeline

Read the inbox's Inbox and Sent for the window.

**What counts:** replies from buyers, partners or referrers; meetings proposed, accepted or booked; quotes or proposals sent; intros; new outreach the owner sent; "I'm no longer the right person"; declines. **Ignore** newsletters, receipts, travel, security codes, tool notifications and personal mail.

For each thread that counts, find the matching CRM record (see "Matching" below) and write the change (see "Writing to the CRM"). Use the email link as the source.

## Step 3. Meetings into the pipeline

Find the window's meetings in the meeting-notes source from the config (Wispr Flow, Granola, Fireflies, Otter, Zoom, Fathom, or a folder of transcripts). Keep finished meetings the owner recorded that had at least one person from outside the business. When two entries share a title and start time, use the one with a transcript. A meeting with no transcript yet: skip it, the next run picks it up.

For each meeting, read the **whole transcript** (page until it ends; summaries drop details) and pull out, per organization:
- where it stands: interest, objections, budget or funding source, who decides, timing;
- next steps by owner (the owner's, theirs, shared) with any dates;
- intros and new names, and who's making the intro;
- new leads: organizations, grants, events or RFPs that came up and aren't in the pipeline;
- **deliverables the owner promised** (Step 5) and other promises (an intro, an invite, sending a file).

If a role, date or amount is unclear, write "unconfirmed". Then write each change to the CRM. Use the meeting link or "<tool>: <title>, <date>" as the source. Skip a meeting if the record already has a note for it.

## Matching

- Look the person's email up in the contacts table and follow it to the opportunity. Otherwise search the pipeline by organization or person name.
- **One record per organization and pipeline.** A new person at a known org goes onto that existing record. Check for a near-duplicate before creating anything.
- Some CRMs refuse a query that joins two tables. Query one table at a time.

## Writing to the CRM

For each change:
1. **Add a dated note** to the bottom of the record (never edit what's there):
   ```
   ## <Mon D, YYYY>: <email subject, or meeting title>
   Source: <email or meeting link>
   - <fact or decision, with a short quote as evidence when it moved the stage>
   - <next step> (owner, date)
   - Stage: <old> → <new>   (only if it moved)
   ```
   Three to six bullets.
2. **Update fields.** Stage only when the email or meeting clearly moves it, using the stage meanings in the config. Next Action starts with the date and names the owner ("Dec 7 update: Sam sends the budget by Friday"), keeping one short "Earlier:" clause for anything still open. Follow-up is the next real date that came up, or about a week out if none did.
3. **New person at a known org:** create a contact (name, work email, organization, role) and link it to the record.
4. **New organization:** create a record in the right pipeline at the entry stage the config names (or the "replied" stage if they wrote back or were in the meeting), plus its contact. If the right pipeline isn't clear, use the config's default and flag it in the summary.

## Step 4. Follow-up drafts

**a. After each meeting from Step 3,** save one follow-up draft to the attendees:
- Skip it if this meeting is already in the drafts log, a follow-up draft for it already exists (search drafts to those people from the last 3 days), or the owner already emailed them after the meeting ended.
- Shape: "Hi <first name>," → one line of thanks naming something specific from the meeting → a two-sentence recap at most → "On my end:" and "On your end:" lists (their commitments in their words, friendly, never like homework), with dates → each thing the owner promised, included if the transcript gives the link or detail, otherwise a placeholder → one line on the next touchpoint → the owner's sign-off from the config.
- Reply in the existing thread with that person if there's a recent one; otherwise a new email with a short, specific subject.
- Append `<meeting id>\t<title>\t<draft id>\t<ISO time>` to the drafts log.

**b. Nudges on unanswered threads.** For each open record whose Follow-up is today or earlier, where the owner's last email has had no reply from anyone:
- Confirm in the thread itself that nobody replied. Skip it if a meeting is booked, a draft already exists in that thread, or the owner followed up in the last 5 days.
- Write a short reply in that thread: an opener like "Floating this to the top of your inbox", one line recapping the original ask in their terms with their first name, then the config's call to action (usually the booking link). A second nudge on the same thread is two sentences, no more.
- Add a dated line to the record ("follow-up drafted <date>, waiting to send") and move Follow-up a week out.

Never make two drafts for one thread in one run. Cap the run at the config's draft limit (default 15) and list the extras in the summary. Save every draft From the address that sent the original.

## Step 5. Start the work that was promised

While reading, list every **document** the owner owes someone: a proposal, quote, scope of work, one-pager, outline or pricing summary. Draft at most 2 per run (list the rest for next time). For each:

1. Write `<deliverables folder>/<org-slug>/DRAFT-<YYYY-MM-DD>-<type>.md`. In Claude.ai, put it in the chat as a document instead. Start with a header: who asked, in which email or meeting (with the link), what they asked for in their words, the due date if one was given, and "DRAFT: not sent, needs review".
2. **Build it from what exists**, never from scratch: the offers and prices file from the config, the nearest past proposal in the deliverables folder for structure, and any approved-claims file. Shape it around the buyer's stated problem, audience size, timeline and funding source.
3. **Prices:** only published prices from the config's offers file. Anything custom or unpublished becomes `[YOU: price]` with a list of the inputs needed to decide it. No references, outcome numbers or partner names unless a source document already approved them.
4. If the folder is a git repo and the config says to, commit only that folder ("Draft: <org> <type> (<date>)") and push.
5. Add a dated line to the CRM record ("draft <type> started, waiting for review: <link>") and set Next Action to "Review draft <type>".

Promises that aren't documents (an intro, a calendar invite, a file the owner has) go into the summary's to-do list. Don't attempt them.

## Step 6. Follow-ups onto the to-do list (optional)

Skip this step if the config names no to-do app. Otherwise, for every record whose Follow-up date you set or changed:
- Make sure there's **one** open task: title `<Org> (<first name>): Follow up <short reason>`, due on the Follow-up date, with the record link first in the description, then the Next Action and the draft link ("send it first"). Use the project and label the config maps to that pipeline.
- **No duplicates:** search open tasks for the org first. If a follow-up task for it exists, update its date and description. A task for a different action at the same org isn't a duplicate; leave it.
- For each deliverable from Step 5, add "Review draft <type>: <Org>", due tomorrow.
- If the record is now lost or closed, complete its open follow-up task.

## Step 7. Log and summary

Append `<ISO time now>\tOK\t<N records changed, N drafts, N deliverables, N to-dos read back>` to the run log (create it if missing). If the run failed partway, log `FAILED` and the reason.

The final message is the summary, read on a phone. Short and plain, in this order:
1. **Ready to send:** each draft (recipient, org, subject or meeting) with its link.
2. **Drafts to review:** each deliverable started (org, type, link, the placeholders to fill).
3. **Pipeline changes:** one line per record (org, old → new stage, next action, follow-up date, link), plus how many to-do tasks were added or moved, and the finished to-dos written back from Step 1 (org, task, what changed).
4. **Your to-dos:** promises that need the owner personally, and decisions only they can make.
5. **Coming up:** meetings in the next 3 days and follow-ups due tomorrow.
6. **Problems:** connectors to reconnect, meetings without a transcript yet, anything skipped and why, possible duplicates.

If nothing happened in the window, say so in one line and list only what's due tomorrow.

## Running it every day

See `references/schedule.md` for setting it up as a Claude Code scheduled task or a cloud routine. Run one writer at a time: if another tool or routine also writes to the same pipeline, turn one off.
