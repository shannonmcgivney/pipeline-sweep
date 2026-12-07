# Pipeline Sweep: a Claude skill

Say **"run my pipeline sweep"** after your last call and Claude reads your business email and meeting transcripts, then brings your sales pipeline up to date. You get updated CRM records, follow-up emails waiting in Gmail Drafts, first drafts of any proposal you promised, and one short summary you can read on your phone.

**[⬇️ Download pipeline-sweep.zip](https://github.com/shannonmcgivney/pipeline-sweep/releases/latest/download/pipeline-sweep.zip)**

Use this link, not GitHub's green Code button, which zips the whole repo instead of just the skill.

Most small businesses don't lose deals because the offer is wrong. They lose them because a follow-up slipped, a promised quote never went out, or the CRM is two weeks behind what happened in the inbox. This skill does the admin half of selling every day. It never sends anything: you review the drafts and hit send.

## What it does

| Step | What happens |
|---|---|
| **0. Setup** | First run only: finds your inbox, CRM, meeting tool and booking link on its own, asks about what's missing (five questions at most), and saves a config file. |
| **1. Finished to-dos** | Optional: reads the follow-up and review tasks you checked off since the last run and notes each one on its CRM record, so the sweep doesn't nudge someone you already reached or reopen a task you finished. |
| **2. Email** | Reads Inbox and Sent since the last run. Replies, booked meetings, intros, quotes and declines become dated notes on the right CRM record, with stage, next action and follow-up date updated. |
| **3. Meetings** | Reads the full transcript of each external meeting. Records where the deal stands, next steps by owner, new names and new leads. |
| **4. Follow-ups** | Saves a thank-you and next-steps draft after each meeting, plus a short nudge on threads that went quiet past their follow-up date. Drafts only, capped per run. |
| **5. Promised work** | Starts a first draft of any proposal, quote or one-pager you promised, built from your own offers and past proposals. Unknown prices become `[YOU: price]` placeholders. |
| **6. To-dos** | Optional: one follow-up task per deal in Todoist, Asana or similar, due on the follow-up date, with no duplicates and none reopened. |
| **7. Summary** | Ready to send, drafts to review, pipeline changes (including the to-dos it read back), your to-dos, what's coming up, and anything that needs a reconnect. |

## What you need

- **Email:** the Gmail connector.
- **A CRM** Claude can reach: Notion works well; HubSpot, Airtable, Attio or Pipedrive work if their connector is set up. No CRM yet? It offers to make a simple pipeline table for you.
- **Meeting notes (optional):** any meeting tool with a connector (Wispr Flow, Granola, Fireflies, Otter, Fathom, Zoom), or a folder of transcripts in Claude Code.
- **A to-do app (optional):** Todoist, Asana or similar.

## Install

**Claude.ai or the Claude desktop app:** download `pipeline-sweep.zip` (don't unzip it), then go to **Customize → Skills → + Add → Upload skill** and pick the zip. In Claude.ai, proposal drafts show up in the chat instead of a folder.

**Claude Code:**

```bash
git clone https://github.com/shannonmcgivney/pipeline-sweep.git
cp -R pipeline-sweep/skills/pipeline-sweep ~/.claude/skills/
```

Or install the whole folder as a plugin (it already has `.claude-plugin/plugin.json`).

## Run it every day

In the Claude Code desktop app, say "schedule my pipeline sweep every weekday at 3 PM." It runs while the app is open and catches up on anything it missed, up to 72 hours back. For runs with your laptop closed, use a cloud routine (`/schedule`). Details are in [`references/schedule.md`](skills/pipeline-sweep/references/schedule.md).

## Try it

- "Set up my pipeline sweep."
- "Run my pipeline sweep for today."
- "Who do I need to follow up with this week?"

## What it won't do

- Send, schedule or reply-send any email. Drafts only.
- Delete, archive or overwrite anything in your inbox or CRM. It adds dated notes and updates fields.
- Make up prices, results, partners or history. Anything it doesn't have is a visible placeholder.
- Write personal details into your CRM or emails (health, family, where someone lives or travels), even if they came up on a call.

## Works well with

- [Build Your AI Team](https://github.com/shannonmcgivney/build-ai-team) sets up the teammate this sweep belongs to.
- [Human](https://github.com/shannonmcgivney/human-writing) checks every draft for AI-writing tells before it's saved.
- [Draft Follow-Up Email](https://github.com/shannonmcgivney/draft-follow-up-email) does the after-meeting email on its own, right after a call.

## Credit

Built from the end-of-day pipeline run McGivney Media uses every day. The skill text and templates are original material by McGivney Media.

By McGivney Media.
