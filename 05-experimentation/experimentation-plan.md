# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** I believe adding trusted source labels and a details line to Spotlight picks for Overwhelmed Evening Viewers will help them choose faster and finish what they start, as measured by a 15% relative lift in 7-day completion rate vs. control. I will protect Wanderers' weekly watch time and decide go/no-go after a 6-week A/B test.
- **From M3, your primary success metric & guardrail metric:** Primary: 7-day completion rate of started titles among Wanderers (90% or more of runtime within 7 days), +15% relative vs. control. Completed titles per Wanderer per week must also rise.
Guardrail: Wanderers' total weekly watch time must not drop during the test. Power User watch time and churn must not drop at rollout.
- **From M4, the feature you scoped in your PRD this is what you're testing:** The trust layer of Spotlight Tonight: on today's Spotlight picks for Wanderers, a visible label naming the trusted source behind each pick ("★★★★ Critic," "Editors' pick," "Viewers like you finished this") and a details line (runtime, finish time, vibe, one honest caveat). No real source, no label. The three-pick rail at the top of home is a later test.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** Source labels and a details line added to today's Spotlight picks for Wanderers: each pick names the trusted source behind it ("★★★★ Critic," "Editors' pick," "Viewers like you finished this") and shows runtime, finish time, vibe and one honest caveat. Same row, same picks; no real source, no label. The three-pick rail is a later test.
- **Persona pull your M2 persona:** The Overwhelmed Evening Viewer ("Wanderers," 41% of subscribers): opens the app to unwind, wants something good tonight in minutes, and today scrolls, gives up, or defaults to trending titles.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Wanderers choose faster and finish what they start: shorter time to first play, and more started titles completed within 7 days.
- **Primary success metric the one number that defines success, from M3:** 7-day completion rate of started titles among Wanderers (90% or more of runtime watched within 7 days of starting).
- **Baseline rate today's rate of your primary metric, from your M3 data:** About 38% (proxy). M3 doesn't report 7-day completion directly. The closest data point is that 29% of visitors start playing and 11% reach a 30-minute session, so about 38% of plays go past 30 minutes. Prerequisite: measure the true baseline for 2–3 weeks before launch (see below) and recalculate the sample size from it.
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Wanderers' total weekly watch time vs. control. Investigate if it drops more than 2%; stop the test if it drops more than 5%. Also watch early abandonment (stopped in under 10% of runtime) and playback errors. Power User watch time and churn are checked at rollout.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** 10% relative (about 38% → 42%, roughly +4 points). Anything smaller isn't worth the cost of editors and licensing. The goal stays +15%, but the test is sized to detect 10%.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** About 2,600 started titles per arm (two-sided, 95% confidence, 80% power, 38% baseline, 10% relative MDE). Use the builder's calculator to confirm; it should land close to this.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50 split of Wanderers, randomized by account; Power Users excluded. 6 weeks: 5 weeks of enrollment plus 1 week so the last plays can complete within their 7-day window. That covers at least 2 weekly cycles. Starts after the Phase 0 bug fixes ship and the true baseline has been measured.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05, two-sided, standard with no deviation. The test runs the full 6 weeks with no early stopping for a win, so checking results early doesn't inflate false positives. Only the primary metric (7-day completion) decides the result at this threshold. Time to first play and the companion metric are read as supporting evidence, not separate pass/fail tests.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Today's StreamLine home for Wanderers. The existing Spotlight row shows picks with a title and poster only, with no reason, source or fit information, above the usual "Because you watched" and trending rows. This is the experience behind the moment of misery: viewers scroll for 20 minutes through look-alike titles they don't trust, then give up or default to trending. M3 funnel: 71% of visitors browse, 29% start playing, and only 11% reach a 30-minute session. 18% of users engage with Spotlight today.
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** Same home, same Spotlight row, same picks. The only change is what each pick shows (from the M4 PRD):

A visible source label on every pick, no hover needed: "★★★★ Critic," "Editors' pick" or "Viewers like you finished this" (FR2, FR4).
A details line: runtime, finish time, up to two vibe tags, at most one honest caveat and an optional comfort anchor, from stored data only (FR5).
No real source, no label: picks without a qualifying source show no label rather than a made-up one (FR3).
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** App and layout: same app version and release; same home layout, Spotlight row position and number of picks.
Picks: same recommendation engine and the same picks for a given viewer.
Catalog and playback: same catalog; same playback, resume and watchlist behavior (the Phase 0 fixes ship to both arms before the test starts).
Outreach: no new notifications, emails or "finish it" nudges in either arm (the digest email, A6, is not running).
Everything else: same onboarding with no setup lens (A4 is not live); same pricing, promotions and marketing; same audience (Wanderers only, randomized by account, Power Users excluded from both).

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that adding trusted source labels and a details line to each Spotlight pick, for Overwhelmed Evening Viewers (Wanderers), will result in them choosing faster and finishing what they start, as measured by a 15% relative increase in 7-day completion rate within a 6-week A/B test. We will protect Wanderers' total weekly watch time throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if 7-day completion rate improves by 10% relative or more (about 38% → 42%) at p < 0.05 and Wanderers' weekly watch time does not drop more than 5% vs. control after 6 weeks.

We will ITERATE if direction is positive but lift is below the 10% MDE.

We will KILL if the primary metric shows no improvement or moves negatively.

The read date is fixed at the end of 6 weeks; no results reviewed before this date.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** Hardest parameter: The baseline rate. My M3 data never measured 7-day completion directly, so I had to use a proxy: 38% of plays go past 30 minutes (11% ÷ 29%). True completion is probably lower, and a lower baseline means a larger sample, so the proxy carries real risk. I labeled it as an assumption and made measuring the real baseline a prerequisite before the test launches.

Did it change my hypothesis? Yes, in two ways. First, the isolation step narrowed what I'm testing: from the full three-pick rail with labels and details to only the trusted fit information on existing Spotlight picks, so a result points to a single cause. The rail becomes its own test later. Second, setting the MDE separated what I expect (+15%) from what's worth shipping (+10%). A +12% result is now a ship, not a miss.

## Prerequisite: measure the baseline before the test

_Added after the guide export, from a team discussion._

The plan rests on a proxy baseline (about 38%). Before the A/B test launches, measure the real 7-day completion rate for Wanderers. This is part of Phase 0 and runs in parallel with the bug fixes, so it adds little or no delay.

1. **Instrument completion.** Log the share of runtime watched per title per account, summed across sessions and devices over 7 days. If this logging doesn't exist yet, the test can't be read, so this has to be built first.
2. **Measure before and after the fixes.** Record completion before the Phase 0 fixes ship, then collect 2–3 weeks of baseline after they ship. The difference shows how much of the early drop-off (62% of plays end early) was bugs and how much was poor fit.
3. **Re-size the test.** Recalculate the sample size from the post-fix baseline. If it's well below 38%, extend enrollment or accept a larger MDE, and record the change before launch.
4. **Ready the variant.** By the end of week 6: critic licensing and attribution signed (by week 5, or the test runs without critic labels), the test's pick pool tagged with vibes and caveats, labels passing QA on the Smart TV app, and the Wanderer targeting rule (2 or fewer sessions a week, at least 50% of plays from trending) confirmed against the 41% segment. See `06-launch/gtm-and-dashboard.md`.
5. **Launch.** Start the A/B test only once steps 1–4 are done. Week-1 control data stays as a cross-check, not the first look at the baseline.
