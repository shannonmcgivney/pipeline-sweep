# Pipeline sweep config

Edit freely. The sweep reads this at the start of every run.

## Business
- Owner: <first name> (<pronouns>)
- Business: <name>, <one line on what you sell>
- Sign-off for emails: <"Best,\nSam", or "none" if your email app adds a signature>

## Email
- Connector: <Gmail>
- Inbox to read (Inbox and Sent): <you@yourbusiness.com>
- Other addresses that send from this inbox: <none>
- Email link format: <https://mail.google.com/mail/u/0/#all/<thread id>>

## Meeting notes
- Source: <Wispr Flow / Granola / Fireflies / Otter / Fathom / Zoom / folder path / none>
- Only meetings with someone outside: <yourbusiness.com>

## CRM
- Tool: <Notion / HubSpot / Airtable / Attio / Pipedrive / ...>
- Pipeline table: <name and id or link>
- Contacts table: <name and id or link>
- Fields: Name = <title field, e.g. "Org | Contact">, Pipeline = <field>, Stage = <field>, Next Action = <field>, Follow-up = <date field>, Closed = <checkbox or status>, Contacts = <relation field>
- Fields never to touch: <none>
- Pipelines: <e.g. Clients, Partners, Grants>. Default for unclear new leads: <Clients>
- Stages and what they mean:
  - <Cold>: not contacted yet
  - <Engaged>: outreach sent, no reply
  - <Warm>: in conversation, or a meeting is set
  - <In process>: proposal, quote or active deal out
  - <Decision date>: they decide on a set date
  - <Lost>: a submitted bid not won, or a clear no
- Entry stage for a new org: <Engaged>; if they replied or met: <Warm>

## Follow-ups
- Nudge call to action: <"If you have 30 minutes, grab a time here: https://your-booking-link">
- Drafts cap per run: 15
- Never draft to: <VIPs, partners' threads, etc.>

## Deliverables
- Folder: <~/Documents/proposals, or "chat only">
- Commit and push the folder: <yes / no>
- Offers and published prices: <path or link>
- Approved claims and FAQ: <path or link, or none>
- Past proposals to copy structure from: <folder names, or none>

## To-do list (optional)
- App: <Todoist / Asana / Things / none>
- Project per pipeline: <Clients → Sales, Partners → Partnerships>
- Label for follow-ups: <outreach>

## Files
- Run log: ~/.claude/pipeline-sweep/runs.log
- Drafts log: ~/.claude/pipeline-sweep/follow-up-drafts.log
