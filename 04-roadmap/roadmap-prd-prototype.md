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

- **A11 · Phase 0 reliability fixes (Major Project).** **Ships:** watchlist sync across mobile and TV (BUG-1058), resume position saved across devices (BUG-1061), and the Smart TV playback drop fixed (BUG-1042). **Done when:** all three bugs are closed in production by the end of week 3, and early abandonment caused by playback errors is measurably lower. **Also in Phase 0 (prerequisite for the M5 test):** 7-day completion is instrumented for Wanderers and measured before and after the fixes, giving 2–3 weeks of post-fix baseline before the A/B test launches.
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

**Spotlight Tonight: source-labeled picks (A2)** · **Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype

### 1. The big picture

**Vision:** Every evening, a Wanderer sees three picks, each showing who vouches for it, and is watching something they trust within a minute instead of scrolling for twenty.

**Press release**

> *StreamLine ends the 20-minute scroll.* Starting today, viewers who open StreamLine to unwind see "Spotlight Tonight": three picks at the top of the home screen, each labeled with the source that vouches for it, whether a critic's four-star rating, an editors' pick, or "viewers like you finished this." No more guessing whether the algorithm understands you, and no more digging through 15,000 look-alike tiles.
>
> For the 41% of subscribers we call Wanderers, who open the app about once a week and too often leave without watching, Spotlight Tonight turns "nothing to watch" into one tap on a pick they have a reason to trust. As one viewer put it: "I open the app, scroll for like twenty minutes, and close it without watching anything." Spotlight Tonight is built so that never happens.

**Success metrics**
- **Primary:** 7-day completion rate of started titles among Wanderers, **+15% vs. control** (completion = 90% or more of runtime watched within 7 days of starting). Earliest signal: median time to first play.
- **Guardrail:** Power User weekly watch time and churn must not drop (22% of subscribers, $14.20 LTV). Power Users are excluded from the test.

### 2. The details

**User stories**

| # | Story | Acceptance criteria |
|---|---|---|
| 1 | As a **Wanderer opening the app after a long day**, I want to see just three picks for tonight, so that I don't have to scroll through thousands of titles. | Three picks render at the top of home before any other row; no rail scrolling; the full catalog is one tap away but below the picks. |
| 2 | As a **Wanderer who doesn't trust recommendations**, I want to see who vouches for each pick, so that I can choose one with confidence. | Every pick shows exactly one visible source label (no hover needed); tapping the label shows the source detail; titles with no real source never appear. |
| 3 | As a **Wanderer who wants to relax, not research**, I want to start a pick in one tap, so that I'm watching within a minute. | One tap on Play starts playback; a usability tester reaches play in 60 seconds or less from opening home. |

**Screens to build**

| Screen | Purpose | UI elements |
|---|---|---|
| **1. Home: Spotlight Tonight (entry point)** | Replace the scroll with three trusted picks | Greeting ("Good evening"); "Spotlight Tonight · 3 picks" heading; three tiles, each with title, source label chip, the one-line reason (Should) and a **details line** (runtime, finish time, vibe, one honest caveat); "Browse all titles" link below the rail; theme toggle |
| **2. Pick detail (feature core)** | Build trust before committing | Title and details line; source label with detail (critic score, editors' note, or "82% of viewers like you finished this"); one-line reason; **Play** button; "Not tonight" (Should, swaps in another labeled pick); Back |
| **3. Now playing (success/confirmation)** | Confirm the choice and show it was fast | "Now playing: [title]"; source label repeated; "You picked in 0:42" (time to first play); progress bar; note that the title counts as finished at 90%; "Back to Spotlight" |

**Functional requirements (from Must Have)**
1. **Exactly three picks** render at the top of home for flagged Wanderers, above every other row.
2. **Every pick carries exactly one source label** from the allowed set: Critic (3½★ or higher from the licensed source), Editors' pick (from the curated pool), or Viewers like you (70% or more 7-day completion among similar viewers).
3. **No real source, no pick:** titles without a qualifying source are ineligible. 0% of shown labels may be unverifiable.
4. **Labels are visible without hover:** at least 12px text with 4.5:1 contrast, readable by screen readers.
5. **Details line under every pick:** at most five items in a fixed order: runtime (or "Series · 22m episodes"), finish time ("ends 10:16 pm"), up to two vibe tags, **at most one** honest caveat ("Slow first 15 min," "Subtitled," "Emotional") and an optional comfort anchor ("If you like *The Office*"). Only fields present in the record are shown; no spoilers.
6. **One tap to play** from the pick detail screen (two taps maximum from home: tile, then Play).
7. **Wanderers-only test:** 50% of Wanderers (1.5 sessions a week or fewer, 50% or more trending content) are randomly assigned; **0% Power User exposure**.
8. **Logging:** `rail_impression`, `label_shown(source)`, `play_start`, `time_to_first_play` and `completion_7d`, each tagged with the test group.

**Smart behaviors**

| Situation | Outcome |
|---|---|
| Fewer than three titles qualify tonight | Show only the qualifying picks plus "More picks tomorrow"; never pad with unlabeled titles. |
| A title qualifies for two sources | Show the strongest: Critic, then Editors' pick, then Viewers like you. |
| The viewer taps "Not tonight" | Swap in the next eligible labeled pick; never show the dismissed title again that evening. |
| All swaps are used up | Show "That's tonight's Spotlight" and the "Browse all titles" link. |
| The viewer has already finished a pick | Exclude it; replace it with the next eligible title. |
| The viewer returns the same evening | Show the same three picks (stable until 4 a.m. local) so the rail feels curated, not random. |
| The viewer is a Power User | Show the existing home unchanged (guardrail). |

**Technical constraints (what not to build in the prototype)**
- No external APIs, no network calls and no real catalog: a hard-coded list of titles and sources.
- No login and no accounts: a single simulated Wanderer.
- One in-memory state object (useState-equivalent; vanilla JS, no framework or CDN); no persistence beyond the theme preference.
- No real video playback: the Now playing screen simulates progress.

### 3. The logistics

**Features out (from Won't Have)**
- AI-generated reasons (cut in the Lab 1 audit: viewers trust named sources, not the algorithm).
- Hover-only labels.
- More than three picks, or scrolling within the rail.
- Autoplay trailer previews (they inflate play starts and distort time to first play).
- Lens setup and mood picker (A4, A1 full), personalized matching (A5a) and the digest email (A6).
- Star ratings or feedback prompts (passive signals only).
- More than one licensed critic source.
- Generated or inferred caveats, spoilers ("sad ending"), and genre, year, cast or star ratings in the details line.

**Edge cases**
- **Missing or expired source data:** the title drops out of eligibility at render time; it's never shown with a stale label.
- **Playback fails** (BUG-1042 not yet fixed for that device): show "That didn't start, try again or pick another"; log `play_error` and exclude it from completion math.
- **Viewer leaves mid-title and returns:** resume from the saved position (depends on A11/BUG-1061); completion counts cumulative viewing within 7 days.
- **Missing editor tags:** the details line falls back to runtime and finish time only; vibe tags and caveats are never inferred or generated.
- **Very short titles:** completion still uses 90% of runtime, so a 22-minute episode needs about 20 minutes watched.
- **Safety and hallucination guard:** labels and reasons come only from stored source records (critic score, editor note, completion statistic). The UI never generates or paraphrases an endorsement, and any label without a matching record is suppressed and logged as `label_blocked`.

**Decision log**
1. **Picks live on a three-tile rail, not as labels on every home row.** Relabeling every row recreates the scroll and the decision load; three is the scope that addresses the moment of misery and fits a two-week ship.
2. **The one-line reason was demoted to Should; the details line ships instead.** The reason needs written copy per title, the slowest part to produce. The details line is mostly automatic (runtime and finish time from catalog data, plus a few editor tags), so honest fit information ships in week 2 without waiting on copy. It also supports completion: viewers can skip what won't fit before they start.

**Evals**
| Eval | Target | How it's checked |
|---|---|---|
| Label accuracy | 100% of shown labels trace to a real source record; 0 fabricated | Audit every rendered pick against the source table |
| Time on task | A Wanderer reaches play in 60 seconds or less from home (vs. the 20-minute scroll) | Usability test with 5 Wanderers on the prototype |
| Safety triggers | 0 picks shown without a source; 0% Power User exposure; every `label_blocked` event logged | QA test cases plus logging review |

## Wireframes / prototype

**Prototype:** [`04-roadmap/prototype.html`](prototype.html), a single self-contained file (open it in any browser). Shareable link: https://claude.ai/artifact/5s7nD2ujDjTfMdA9Ye1Jab

It demonstrates the core fix for the moment of misery: a Wanderer opens the app, sees three picks each labeled with who vouches for them and a details line (runtime, finish time, vibe, one honest caveat), taps one and presses Play, with time to first play shown on the confirmation screen. It also shows "no source, no pick" (an unlabeled title is blocked and logged), "Not tonight" swaps, and the test logging events.
