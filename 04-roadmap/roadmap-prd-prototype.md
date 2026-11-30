# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Lab 1 worksheet (guide export)

_Exported from the Module 4 · Exercise 1 Guide. Kept above the roadmap so the guide's download doesn't overwrite the `## Roadmap` section the lab generated._

### Your strategic anchors
- **Persona (M2), who are you solving for?:** The Overwhelmed Evening Viewer ("Wanderers," 41% of subscribers), who opens the app to unwind and just wants something good tonight in minutes.
- **Primary success metric (M3), your leading indicator:** 7-day completion rate of started titles among Wanderers, target +15% vs. control. Time to first play is the earliest signal.
- **Moment of misery (M2), the specific friction blocking the goal:** They scroll for 20 minutes through look alike titles and recommendations they don't trust, then give up without watching or default to whatever's trending.
- **Guardrail metric (M3), what must not drop or break:** Power User weekly watch time and churn must not drop. They're the highest-value segment (22% of subscribers, $14.20 LTV).

### Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** A1 - Spotlight Curated Rail. This is the core bet: a few hand-picked titles in place of the 15,000 titles. It goes straight at the moment of misery, and picks people trust are more likely to get finished.
A2 -  "Why You'll Love This" label. The reason behind a pick is what turns a click into a committed watch. Viewers who know why a title fits them are more likely to finish it, which moves 7-day completion directly. One tweak: show the label on the tile, not on hover, and name the source ("4 stars," "Editors' pick," "Viewers like you").
A5 - Personalized Spotlight Queue. A1 provides the trust and A5 matches the picks to each viewer's taste. A good match means more finished titles, and together they're our hybrid model of a curated pool plus algorithmic matching.

### Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):** A6 Digest Email: V3 Fill-In, Later to V4 Quick Win, Next. Wanderers open the app only 1.1 times a week, so the email reaches them on the other nights. Tom (M2) left for exactly this format, and Month 0 to 1 is the biggest leak (M3).
A2 label: changed the spec from an AI reason on hover to a visible label naming the trusted source, because M2 shows viewers trust named sources, not the algorithm.
- **Did Claude over-value a Sales/Eng request your M2 interviews don’t support?:** No. Watch Party and Offline Download (Sales) and Advanced Filters (Eng) were all cut. No interview asked for them, and filters add choices to a persona already overwhelmed by choice.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Snapshot 2 shows Month 0 to 1 is the biggest leak, even with Spotlight. That supports the email (A6) and a one-time setup (A4) more than the scores showed.
Snapshot 1 shows 62% of plays ending early, which supported adding the Phase 0 bug fixes (A11) to the backlog.

### Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:** Major project, A11 Phase 0 reliability fixes: ships watchlist sync, cross device resume and the Smart TV playback fix (BUG-1058, -1061, -1042). Done when all three are closed in production by the end of week 3.
Quick win, A2 source label: ships a visible label naming who vouches for each title ("4 star critic," "Editors' pick," "Viewers like you"), flagged for 50% of Wanderers. Live by the end of week 2, logging 7 day completion.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** Now is 100% Core / 0% Adjacent / 0% Explore. Both items are Core on purpose: the foundation lands before any bets. The file reports the same mix. The 20% bet (A6 email) is next in Next, and the 10% bet (A4 mood setup) waits in Later.
- **What I cut, and the “no” I’m protecting the scope from:** A8 Watch Party: the biggest build on the list, for a social use case no interview raised.
A10 Offline Download: Wanderers watch at home in the evening.
A9 Advanced Filters: more choices for a persona overwhelmed by choice.
A7 Curator Profiles: serves Power Users, not Wanderers.

The "no" protects the sprint from Sales and Engineering requests that don't move 7 day completion.
- **My Later backlog: explore bets and requests I’m parking, and where each came from:** A1 full rail: all lenses with source labels. (M2 UXR)
A5 full queue: taste profiles that learn. (M3 Cohort)
A4 mood setup, the 10% Explore bet: good picks from day one. (M2 UXR)
A3 Hidden Gem Badge, a Fill-In: helps quality-seekers find overlooked titles. (M3 Data)

## Roadmap

**Anchors.** Persona: the Overwhelmed Evening Viewer ("Wanderers," 41% of subscribers). Primary metric: 7-day completion rate of started titles among Wanderers (+15% vs. control); time to first play is the earliest signal. Moment of misery: 20 minutes of scrolling, then giving up or defaulting to trending. Guardrail: Power User weekly watch time and churn must not drop.

**Constraints.** 2 engineers + 1 designer, 3-week sprint. **Added row:** A11 (Phase 0 reliability fixes) comes from the M3 working notes: a play that crashes or restarts at 0:00 can't be finished, and 62% of plays end early (Snapshot 1).

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| A11 | Phase 0 reliability fixes (sync, resume, playback) | 5 | 3 | Major Project | 70 Core | Now | Crashed or restarted plays can't be completed; fixing them first also keeps the Spotlight A/B test clean. |
| A2 | "Why You'll Love This" label (source-labeled) | 4 | 2 | Quick Win | 70 Core | Now | A visible label naming the trusted source ("★★★★ critic," "Editors' pick," "Viewers like you") turns a click into a committed watch; M2 shows viewers trust named sources, not the algorithm. |
| A1a | Spotlight Curated Rail, v1 | 5 | 3 | Major Project | 70 Core | Next | Three editor-picked "Easy tonight" titles replace the scroll for Wanderers: the core bet on the moment of misery, A/B tested on 7-day completion. |
| A5a | Personalized Spotlight Queue, v1 | 5 | 3 | Major Project | 70 Core | Next | Matches the curated pool to each Wanderer's taste, so picks get finished, not just clicked. |
| A6 | Spotlight Digest Email | 4 | 2 | Quick Win | 20 Adjacent | Next | Wanderers open the app only 1.1× a week, so a weekly email of three picks brings them back to start and finish titles, lifting 7-day completion; Tom (M2) left for this exact format, and Month 0→1 is the biggest leak (M3). |
| A1 | Spotlight Curated Rail, full rollout | 5 | 4 | Major Project | 70 Core | Later | All lenses, critic and editor source labels, and a monthly-refreshed pool for every segment. |
| A5 | Personalized Spotlight Queue, full | 5 | 4 | Major Project | 70 Core | Later | Full taste profiles that learn from finished, saved and skipped titles. |
| A4 | Mood-Based Entry Point | 3 | 2 | Fill-In | 10 Explore | Later | As specified (a mood prompt on every login) it adds a choice. Reframed as a one-time setup with "Easy tonight" as the default, it targets the Month 0→1 leak (M3) and would score 4; re-score after A1a. |
| A3 | Hidden Gem Badge | 2 | 1 | Fill-In | 70 Core | Later | Appeals to Curator-Seekers and Power Users; Wanderers want easy picks, not obscure ones. |
| A7 | Curator Profiles | 2 | 3 | Time Sinker | 10 Explore | Cut | Wanderers don't want to follow anyone; this serves Power Users who already find curated content. |
| A9 | Advanced Filter Engine | 1 | 3 | Time Sinker | 70 Core | Cut | More filters mean more choices, the opposite of the moment of misery. |
| A10 | Offline Download | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Wanderers watch at home in the evening; offline viewing doesn't touch completion. |
| A8 | Watch Party (Spotlight) | 1 | 5 | Time Sinker | 20 Adjacent | Cut | Large sync and chat build with no link to the solo evening viewer or the primary metric. |

_Audit overrides (Step 3): **A6** moved from V3 Fill-In in Later to V4 Quick Win in Next; **A2** respecified from an AI reason on hover to a visible label naming the trusted source; **A4** rationale reframed as a one-time setup._

_Quadrants: Value 4–5 is high, Effort 1–2 is low. Quick Win = high value, low effort. Major Project = high value, high effort. Fill-In = low value, low effort. Time Sinker = low value, high effort._

### Now

_This sprint (3 weeks). One major project plus one quick win, sized to 2 engineers and 1 designer._

- **A11 · Phase 0 reliability fixes (Major Project).** **Ships:** watchlist sync across mobile and TV (BUG-1058), resume position saved across devices (BUG-1061), and the Smart TV playback drop fixed (BUG-1042). **Done when:** all three bugs are closed in production by the end of week 3, and early abandonment caused by playback errors is measurably lower.
- **A2 · "Why You'll Love This" label (Quick Win).** **Ships:** a visible label on home-row tiles naming the source that vouches for the title ("★★★★ critic," "Editors' pick," "Viewers like you"), behind a flag for 50% of Wanderers. **Done when:** it's live by the end of week 2, with completion and time to first play logged for the test and control groups.
- **Designer, alongside:** prototypes the A1a rail and tests it with three to five Wanderers, so Next starts ready to build.

### Next

_The next one to two cycles._

- **A1a · Spotlight Curated Rail, v1:** a home rail of three editor-picked "Easy tonight" titles for Wanderers, A/B tested against the scroll on 7-day completion.
- **A5a · Personalized Spotlight Queue, v1:** matches the curated pool to each viewer's taste profile, using finished, saved and skipped signals.
- **A6 · Spotlight Digest Email (Quick Win, being scoped):** a weekly email with three labeled picks for Wanderers and new subscribers in their first month, measured on return sessions and 7-day completion.

### Later

_Explore bets and the rest of the backlog. Fill-Ins wait here so they don't distract this quarter._

- **A1 · Curated Rail, full rollout:** every segment gets a Spotlight lens with source labels (critic, editors, viewers like you). _Source: M2 UXR._
- **A5 · Personalized Queue, full:** taste profiles get sharper with every title finished or skipped. _Source: M3 Cohort._
- **A4 · Mood-Based Entry Point (10% Explore):** new viewers choose a mood once in setup ("Easy tonight" by default) and get good picks from day one. _Source: M2 UXR._
- **A3 · Hidden Gem Badge:** quality-seekers spot great, overlooked titles at a glance. _Source: M3 Data._

### Cut List

| ID | Feature | Reason |
|---|---|---|
| A7 | Curator Profiles | Wanderers don't want to follow curators; it serves Power Users who already find curated content. Revisit after A1 proves editor trust. |
| A9 | Advanced Filter Engine | Adds more choices to a persona overwhelmed by choice, the opposite of the moment of misery. |
| A10 | Offline Download | A sales request with no link to evening viewing at home or to completion. |
| A8 | Watch Party (Spotlight) | The biggest build on the list (sync plus chat) for a social use case our persona never raised. |

### Now lane mix (70 / 20 / 10)

**Now: 100% Core / 0% Adjacent / 0% Explore** (A11 and A2 are both 70 Core).

This is deliberate: the foundation has to land before bets, and both items move the primary metric directly. The 20% bet, A6 (Adjacent, email channel), is next in line in Next; the 10% bet, A4 (Explore, mood setup), waits in Later. Across the whole roadmap, excluding cuts, the mix is 7 Core / 1 Adjacent / 1 Explore.

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
