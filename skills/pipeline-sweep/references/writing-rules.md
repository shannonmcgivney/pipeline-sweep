# Writing rules for drafts, notes and the summary

Write the way the owner talks: warm, plain, direct, short enough to read on a phone. Read a few of their sent emails first and match the length and tone.

## Always
- Contractions. Short sentences. First names.
- Straight quotes. Commas, colons or periods where an em dash wants to go.
- One ask per email.
- Their words for their commitments.
- A placeholder in brackets for anything you don't have: `[YOU: price]`, `[ATTACH: deck]`, `[LINK: one-pager]`.

## Never
- Em dashes.
- Openers like "I hope this email finds you well" or "I wanted to reach out".
- Closers like "Let me know if you have any questions!" or "Looking forward to hearing from you!"
- Words that give AI away: delve, testament, tapestry, leverage (as a verb), seamless, robust, pivotal, navigate (for anything that isn't a road).
- "Not just X, but Y" lines, and lists of three padded to sound complete.
- Praise you can't back ("Your amazing work..."), or a recap of what they already know.
- Personal details about anyone: where they live or travel, health, family, identity.
- Private notes about the person, internal pricing they haven't seen, or anything said in confidence.

## Check

If the human-writing skill is installed (github.com/shannonmcgivney/human-writing), run its linter on each draft and fix every flag before saving:

```bash
python3 ~/.claude/skills/human/scripts/check.py <file>
```

Without it, read each draft aloud in your head once. If a line sounds like a brochure, rewrite it.
