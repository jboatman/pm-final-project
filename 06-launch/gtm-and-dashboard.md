# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Feature:** Spotlight trust labels. Each Spotlight pick gets a source label ("★★★★ Critic," "Editors' pick," "Viewers like you finished this") and a details line (runtime, finish time, vibe, one honest caveat). This is the change tested in Module 5. The three-pick rail is a later test.

**Goal: Engagement.** Spotlight already reaches Wanderers, but they don't trust or finish what it shows them. The labels deepen use of something existing subscribers already see; they don't change who knows about it. The M5 metric, 7-day completion, is an engagement measure. Lower churn is the expected payoff later, not the launch goal.

**Audience:** Overwhelmed Evening Viewers ("Wanderers," 41% of subscribers, 1.1 sessions a week, 61% of plays from trending content). They open the app to unwind, mostly on TV in the evening, and give up or default to trending. No secondary audience. Power Users are excluded and protected by guardrails.
- **Targeting rule for the flag:** active subscribers with 2 or fewer sessions a week over the last 4 weeks and at least 50% of plays from trending rows. The data analyst confirms the rule matches the 41% segment before week 7.

**Launch tier: M (targeted).** Every Wanderer sees the labels on a home screen they already use, so in-app messages reach them without outreach. Reach builds slowly because Wanderers average 1.1 sessions a week. **Reach target:** 80% of Wanderers see at least one labeled pick within 4 weeks of rollout. Revenue impact is indirect (lower churn later, not yet proven). Silence carries a small risk: unexplained labels can read as ads, so a short "Who picks these?" explainer builds trust. Anything bigger overpromises a small change and adds noise to the test. The digest email (A6) stays in Next.

### Channels
1. **Owned: in-app on the Spotlight row, on TV and mobile.** The labels themselves, plus a one-time "Who picks these?" tip the first time a Wanderer sees them. Labels, details line and tip are designed for the Smart TV app and remote, not just phones, because that is where Wanderers watch in the evening.
2. **Owned: "What's new" card on the TV and mobile home screens during rollout week.** "Now you can see who picks your Spotlight titles." Shown once and dismissible.
3. **Owned: each pick's detail page and an "About our picks" page.** "Why it's here" names the source; the page explains editors, critics and "viewers like you" and answers "Is this an ad?" This isn't counted as reach (Wanderers tap once to play and rarely open it), but it is where the Support FAQ and partners link.

**Supporting asset, not a reach channel:** partner critics post "Our picks are now on StreamLine." Their followers are cinephiles, closer to Power Users than Wanderers, so this is used for credibility only, and its timing isn't on the critical path.

### Enablement & assets
- **Support:** FAQ for "Why am I seeing this label?" and "Are these paid placements?" (no). Support is briefed before rollout.
- **Editorial:** label rules (no source, no label; at most one honest caveat; no spoilers) and a tagging guide for vibes and caveats.
- **Legal and partnerships:** critic licensing and attribution approved before the test, not at launch.
- **Assets:** "Who picks these?" tip (TV and mobile), "What's new" card, "About our picks" page, release-notes line, partner post kit.
- **Analytics:** completion and watch-time dashboard, with a 10% holdout, live at rollout.

### Ownership & budget
Names are placeholders until the team assigns people.

| Activity | Owner | Due | Budget / gap |
|---|---|---|---|
| Plan, A/B read, ship/iterate/kill call, rollback call, post-launch metrics | PM ([name]) | Ongoing | None |
| Phase 0 fixes, completion tracking, label flag and targeting rule | Eng lead ([name]) | End of week 3 | None |
| TV QA: labels, details line and tip with a remote | Eng lead ([name]) | End of week 6 | None |
| Labels, details line, tip, "What's new" card, "About our picks" page (TV and mobile) | Designer ([name]) | End of week 5 | None |
| Vibe and caveat tags covering the test's pick pool; label rules | Editorial lead ([name]) | End of week 6 | **Gap:** no editorial headcount. PM requests a part-time editor by week 2. Without one, the test pool isn't tagged and the test slips. |
| Critic licensing; partner post kit | Partnerships ([name]) | Signed by end of week 5 | **$[X], the only extra budget and the main cost risk.** If it isn't signed by week 5, the test launches without critic labels. |
| Critic attribution approval | Legal ([name]) | End of week 5 | None |
| Support FAQ and briefing | Support lead ([name]) | Week 12 | None |
| Release-notes line | PM ([name]) | Week 13 | None |
| Targeting rule check, baseline, sample size re-check, dashboard with holdout | Data analyst ([name]) | Weeks 4–6; dashboard by week 13 | None |

### Timeline
- **Phase 1, beta (weeks 1–12)**
  - Weeks 1–3: Phase 0 fixes ship and completion tracking goes live. Part-time editor requested by week 2.
  - Weeks 4–6: measure the post-fix baseline and re-size the test. Licensing and legal approval signed by week 5. Pick pool tagged and TV QA passed by week 6.
  - Weeks 7–12: A/B test on 50% of Wanderers. Results read at the end of week 12, with no peeking.
- **Phase 2, launch moment (weeks 13–14), depending on the result:**
  - **Ship:** roll out to all Wanderers except a 10% holdout, with the tip, "What's new" card and "About our picks" page. Support briefed; release notes out; partner critics post.
  - **Iterate:** revise labels or caveats and re-test in weeks 14–19. No launch comms.
  - **Kill:** remove the flag in week 13 and end critic licensing at the first opt-out date.
- **Phase 3, post-launch (weeks 15–18):** check the Power User guardrails, watch completion against the holdout, read completion by label type at week 4 of rollout, and review label-related support contacts. Decide what's next: the three-pick rail test or the digest email (A6).

### Bad signals and what we do
- **Labels overpromise:** time to first play improves 10% or more, but the completion lift is under 5% for 2 straight weeks. The labels earn the click but the picks don't fit. **Action:** audit caveats and pause the weakest label type.
- **Labels read as ads:** more than [N] "Is this an ad?" contacts in the first 2 weeks. **Action:** rewrite the tip and "What's new" copy.
- **Critic labels don't earn their cost:** critic-labeled picks don't beat editors' picks on completion at week 4 of rollout. **Action:** don't renew critic licensing.

### Most likely post-launch decision
**Double down** if completion holds +10% or more vs. the holdout for 4 weeks after rollout and the guardrails are safe: run the three-pick rail test next. **Iterate** if the lift fades below 10%.

## Success dashboard

All comparisons are against a 10% Wanderer holdout, not the pre-launch baseline, so seasonality and new catalog titles don't distort the result. Baselines are measured in Phase 0 (weeks 4–6).

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| 7-day completion rate of started titles (Wanderers) | ~38% proxy; confirmed in Phase 0 | +10% or more vs. holdout (goal +15%) | Held for 4 weeks after rollout |
| Completed titles per Wanderer per week | Measured in Phase 0 | +5% or more vs. holdout | 4 weeks after rollout |
| Time to first play (Wanderers) | Measured in Phase 0 | −10% or more vs. holdout | 4 weeks after rollout |
| Reach: Wanderers who saw at least one labeled pick | 0% | 80% or more | First 4 weeks after rollout |
| Guardrail: Wanderers' weekly watch time | Measured in Phase 0 | No more than 5% below holdout | Weekly, from rollout |
| Guardrail: Power User watch time and churn | Current levels | Flat (no significant drop) | 4 weeks after rollout |
| Diagnostic: completion by label type (critic, editors, viewers) | n/a | Critic labels beat editors' picks, or licensing isn't renewed | Week 4 of rollout |
