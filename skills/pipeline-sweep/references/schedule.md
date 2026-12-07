# Running it every day

Pick a time near the end of your workday, after your last call. The sweep reads everything since its last run, so a missed day catches up (up to 72 hours back).

## Claude Code desktop app (runs on your computer)

Ask Claude: "schedule my pipeline sweep every weekday at 3 PM." It creates a scheduled task whose prompt is:

> Run the pipeline-sweep skill. Nobody is watching, so write the CRM changes directly instead of showing a plan first. Never send anything.

It runs while the app is open, or the next time you open it. Set the task's permission mode so it can use your email, CRM and meeting connectors without stopping to ask.

## Cloud routine (runs with your laptop closed)

Use the `/schedule` command in Claude Code to make a routine with the same prompt. Routines can only use connectors set up on your Claude account, and they can't see files on your computer, so set the deliverables folder to a GitHub repo the routine can push to, or to "chat only".

## Claude.ai

There's no scheduler there yet. Run it by hand after your last call: "run my pipeline sweep for today."

## One writer at a time

If another tool also updates the same pipeline from your email (a CRM's own inbox sync, another agent), turn one of them off. Two writers make duplicate records and double drafts.
