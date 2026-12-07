# First-run setup

Goal: write `~/.claude/pipeline-sweep/config.md` from `assets/config-template.md`, asking the owner as little as possible.

## 1. Find what you can before asking

- **Connectors:** list the tools this session has (ToolSearch for "gmail", "notion", "hubspot", "airtable", "attio", "pipedrive", "meetings", "transcript", "todoist", "asana", "calendar"). Note which are connected.
- **Email:** with the email connector, look at the last week of Sent mail. The From address is the inbox. If mail goes out from two addresses, note both.
- **CRM:** search it for a database or table with "pipeline", "deals", "opportunities" or "leads" in the name, and one for "contacts" or "people". Fetch the schemas. Read the stage options off the stage field.
- **Meeting notes:** check which meeting tool is connected and that it returns recent meetings. In Claude Code, also check for a local transcripts folder if the owner mentions one.
- **To-do app:** if one is connected, list its projects and labels.
- **Offers and prices:** look for a file or page the owner keeps with offers and published prices (a "brain", "offers", "pricing" or "about the business" doc). Don't make prices up.
- **Booking link:** search Sent mail for a scheduling link (Calendly, Cal.com, Morgen, SavvyCal, Google appointment pages).
- **Sign-off:** read how the owner signs recent emails.

## 2. Ask only the gaps

One short message, at most five questions, each with your best guess filled in so the owner can just say yes. Typical gaps:
- Which pipeline record is "the" pipeline, if there are several.
- What each stage means (offer the defaults below and let them edit).
- Where proposal drafts should go (a folder path in Claude Code, or "just show me in chat").
- Which to-do project each pipeline's follow-ups belong in, or "no to-do app".
- Anything they never want touched (a VIP list, a partner's threads).

**Default stage meanings** (rename to match their CRM):
- Cold: not contacted yet.
- Engaged: outreach sent, no reply.
- Warm: in conversation, or a meeting is set.
- In process: a proposal, quote or active deal is out.
- Decision date: they decide on a set date.
- Won / Lost: closed. Lost only for a bid that was submitted and not won, or a clear no.

If they don't have a CRM yet, offer to create a simple pipeline table and contacts table in whatever notes or database tool they already use, with the fields in the template. Ask before creating it.

## 3. Write and show

Fill in the template, save it, and show it. Tell them:
- nothing gets sent, ever, only drafts;
- how to run it ("run my pipeline sweep") and how to schedule it (`references/schedule.md`);
- that they can edit the config any time and the next run picks it up.
