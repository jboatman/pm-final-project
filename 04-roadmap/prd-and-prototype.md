# PRD & Prototype Sprint (Module 4)

## Confirm Claude's read, then audit MoSCoW
- **My finalized Must-Haves (after overriding the AI):** Three picks at the top of home, each with a visible source label ("4 Star Critic," "Editors' pick," "Viewers like you").
No real source, no label: titles without a genuine endorsement aren't shown as picks.
One tap from tile to play.
A 50% flag for Wanderers only (Power Users excluded), logging impressions, play starts and 7-day completion for test and control.
- **What I demoted from Must → Should/Won't, and why:** One line "why" reason to Should. Every title needs written copy, which is the slowest part to produce and won't be ready in two weeks. The source label alone addresses the moment of misery (untrusted recommendations), so viewers can still choose and finish without it.
Flag and logging merged into one Must. Separately they double-counted the measurement work.
- **One thing my PRD makes explicit that a vague brief would have missed:** "No real source, no label." A vague brief like "add a why you'll love this label" lets the system invent endorsements or reasons. One fake "Editors' pick" breaks the trust that the feature depends on and that drives 7-day completion.

## Check the prototype before you ship
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** While building it, I found that dismissing picks with "Not tonight" can leave fewer than three on screen. I added a rule to the PRD's if/then table: show only the remaining labeled picks plus "That's tonight's Spotlight," never pad with unlabeled titles.
- **My prototype check: GitHub link to 04-roadmap/prototype.html, or a screenshot of the core flow after Download raw file:** https://github.com/jboatman/pm-final-project/blob/main/04-roadmap/prototype.html (shareable page: https://claude.ai/artifact/5s7nD2ujDjTfMdA9Ye1Jab)
