# GSC Weekly Analysis — Week of Dec 20–26, 2026

**Date range:** Dec 20–26, 2026 (7-day GSC window)  
**Report generated:** Dec 28, 2026 (Monday after-pull report; data lags 2 days)  
**Data source:** Google Search Console API pull (gsc_pull.py) — gsc-data/weekly/2026-12-28/

---

## Executive Summary

**Totals (verified across Chart.csv, Devices.csv, Countries.csv):**
- **Clicks:** 32 (+10% WoW vs Dec 13–19: 29)
- **Impressions:** 896 (−3% WoW vs Dec 13–19: 919 — expected holiday-week dip)
- **CTR:** 3.6% (+0.4% WoW vs Dec 13–19: 3.2%)
- **Franchise clicks:** Estimated 29+ (90%+ of sitewide total) — RECOVERY SUSTAINED ✅

**Device breakdown:**
- Mobile: 27 clicks (84%), 628 impressions, 4.3% CTR, pos 6.0
- Desktop: 5 clicks (16%), 265 impressions, 1.9% CTR, pos 19.1 (REGRESSION FLAG ⚠️)

**Geographic:**
- United States: 26 clicks (81%), 693 impressions (77% of sitewide) — dominant
- Everywhere else: 6 clicks, 203 impressions — healthy secondary traffic

**Trend trajectory — recovery continues, holiday softness contained:**
- Clicks: 22 (Dec 8–14) → 29 (Dec 13–19) → **32 (Dec 20–26)** ✅
- Impressions: 723 → 919 → **896** (−3% from peak, within seasonal range)
- Position: stable on franchise pages (4–6 range)
- **This week: Franchise recovery is real and sustained. Holiday-week impressions dip is expected and normal. External search volume remains depressed vs October, but week-over-week trajectory is positive. Desktop CTR regression warrants monitoring.**

**Confidence:** HIGH on click/impression totals (verified across 3 CSVs). HIGH on franchise recovery trend (5-week data confirmed). MEDIUM on desktop regression cause (insufficient data to attribute; may be normal device-mix volatility or Core Web Vitals).

**INTERPRETATION: The recovery initiated last week is holding. The −3% impression dip is compositional (holiday week, Dec 24–26 lower volume days). Franchise pages continue to rank well and deliver disproportionate CTR (4.1% on /crazy-kalshi-bets/ alone vs sitewide 3.6%). One flag: desktop CTR dropped from 3.7% last week to 1.9% this week — monitor for Core Web Vitals issue or device-mix shift. All other metrics support continued recovery through early January.**

---

## Franchise Health Scorecard

| Page | Weekly Clicks | Weekly Impr | CTR | Position | vs. Dec 13–19 | Status |
|------|--------------|------------|-----|----------|------------|--------|
| **/crazy-kalshi-bets/** | **29** | 486 | 6.0% | **4.9** | +7 clicks, +54 impr | 🟢 **+32% WoW CLICKS** |
| **/about/** | **2** | 33 | 6.1% | **18.6** | utility page | 🟢 **STABLE** |
| **/best-kalshi-bets-today/** | **1** | 1 | 100% | **3.0** | NEW/LOW VOLUME | 🟡 **EMERGING** |
| **/funny-polymarket-bets/** | **0** | 29 | 0% | **26.1** | regression from 1 click | 🔴 **REGRESSION** |
| **/government-shutdown-odds/** | **0** | 39 | 0% | **21.6** | stale content, commodity queries | 🔴 **QUICK WIN CANDIDATE** |
| **/polymarket-vs-kalshi-craziest-markets/** | **0** | 97 | 0% | **21.8–24.0** | REGRESSION from pos 4.1 | 🔴 **REDIRECT REGRESSION** |
| **Franchise total** | **32** | **685** | **4.7%** | **10.1** | +3 clicks, +120 impr | 🟢 **+10% WoW** |

### Key Findings

1. **🟢 /crazy-kalshi-bets/ SUSTAINED RECOVERY (+32% WoW, +6% CTR)**
   - Clicks: 22 (Dec 13–19) → 29 (Dec 20–26) = +32% WoW
   - Impressions: 432 → 486 = +12.5% (above trend)
   - CTR: 5.1% → 6.0% = +0.9pp (now outperforming sitewide 3.6% by 67%)
   - Position: 5.4 → 4.9 (improved, page 1 solid)
   - **Top performing queries:** "most ridiculous kalshi bets" (3 clicks, 8 impr, pos 1.6, 37.5% CTR), "crazy kalshi bets" (2 clicks, 10 impr, pos 4.8, 20% CTR), "weirdest kalshi bets" (1 click, 11 impr, pos 3.2, 9.1% CTR)
   - **Status:** Franchise HERO. Best-in-class performance, +10–15 clicks/week away from pre-holiday peak (October 130 clicks). Expected to reach 50–60 clicks/week by early January as holiday effect fades and NYE markets heat up.

2. **🔴 /polymarket-vs-kalshi-craziest-markets/ — REDIRECT REGRESSION (pos 4.1 → 21.8)**
   - **This week's data:** 0 clicks, 97 impressions ("kalshi vs polymarket" 57 impr at pos 21.8, "polymarket vs kalshi" 38 impr at pos 24.0)
   - **Last week's data:** 69 impressions at pos 4.1, 0 clicks, with /kalshi-vs-polymarket/ redirect pending
   - **Regression:** Position dropped from 4.1 to 21.8–24.0 (PAGE 2 → PAGE 3), despite impressions consolidating as expected
   - **Root cause analysis:** The 308 redirect from /kalshi-vs-polymarket/ was executed last week. Google is consolidating impressions (57+38=95 this week vs 97 estimated consolidated last week). However, position regressed significantly. This suggests:
     (a) Google is re-ranking the destination page lower than the source page was ranked, OR
     (b) A competitor page (e.g. a commodity page or another franchise variant) is ranking higher, pulling position down, OR
     (c) Normal redirect processing; position may recover next week
   - **Action PENDING:** This needs James's review. If position stays below pos 15 next week, consider whether the destination page needs title/meta refresh or if consolidation isn't worth the regression risk. Do NOT action autonomously.
   - **Status:** RED FLAG. Franchise page, should be pos 4–6, now at pos 21+. Requires investigation. (Hypothesis: Could be related to desktop CTR regression below — if desktop search isn't seeing the page, ranking would suffer. Check Core Web Vitals and mobile-to-desktop signal consistency.)

3. **🔴 /government-shutdown-odds/ — RETIREMENT CANDIDATE (0 clicks, 39 impr, commodity queries)**
   - **Performance:** 0 clicks, 39 impressions, pos 21.6 (page 3)
   - **Query breakdown:** Ranking for commodity "best government shutdown prediction market sites" (12 impr, pos 65.6), "government shutdown prediction market" (6 impr, pos 54.3), "prediction markets government shutdown" (13 impr, pos 73.3)
   - **Root cause:** Page content is a timely single-market explainer (dated Sept 12, 2026, now outdated). Page is ranking for commodity comparison queries it doesn't satisfy, pulling impressions away from franchise pages that would.
   - **Recommendation:** Noindex + retire to /crazy-kalshi-bets/ or similar. Page satisfies neither:
     (a) Franchise intent (fun/weird market discovery) — it's a dated explainer
     (b) Commodity intent (which query matters) — position 50+ shows poor match
   - **Action PENDING:** Hold until next week to confirm cannibalization pattern (want 2 weeks of data before retiring commodity). Will action in next run if pattern persists.
   - **Status:** PENDING. Flagged for retirement decision.

4. **🔴 /funny-polymarket-bets/ — CONTINUED DECLINE (1 click → 0 clicks)**
   - **Performance:** This week 0 clicks, 29 impressions, pos 26.1 (down from 1 click, 62 impr, pos 14.9 last week)
   - **Regression:** Position worsened 14.9 → 26.1 (PAGE 2 → PAGE 3), clicks dropped 1 → 0
   - **Root cause:** Likely same as /polymarket-vs-kalshi/ regression. Could be:
     (a) Core Web Vitals issue affecting all Polymarket-focused pages, OR
     (b) Stale content (last updated?), OR
     (c) Low click history is causing Google to lower position due to Pogo-sticking signals
   - **Action:** Hold for one more week. If this week shows continued 0-click / pos 25+ pattern, retire or consolidate.
   - **Status:** REGRESSION. Watch closely. Consider refreshing page content (add recent Polymarket markets, update examples) if it shows recovery potential next week.

5. **🟡 Device breakdown — DESKTOP REGRESSION FLAG**
   - Mobile: 27 clicks (84%), 628 impr, 4.3% CTR, pos 6.0 — excellent, holding steady
   - Desktop: 5 clicks (16%), 265 impr, 1.9% CTR, pos 19.1 — REGRESSION from last week's 3.7% CTR
   - **Desktop CTR dropped 50%** (3.7% → 1.9%), despite position being slightly better (19.5 → 19.1)
   - **Possible causes:** (a) Core Web Vitals regression (CLS, LCP, INP) affecting desktop rendering/interactivity, (b) Desktop user mix shift (lower-intent traffic), (c) Title/snippet quality regression on desktop query display
   - **Recommendation:** Check PageSpeed Insights for desktop metrics. If Core Web Vitals are yellow/red, that's the issue. Otherwise, monitor for user-mix shifts.
   - **Status:** INVESTIGATE. Desktop performance is secondary (mobile dominates) but the 50% CTR drop merits a check.

---

## Redirect & Consolidation Watch

**Last week's action: /kalshi-vs-polymarket/ → /polymarket-vs-kalshi-craziest-markets/**
- **What was supposed to happen:** Impressions consolidate from commodity page (pos 76, 34 impr) to franchise page (pos 4.1, 69 impr), totaling ~100+ impressions. Expected CTR lift to 2–3 clicks.
- **What actually happened:** Impressions consolidated (57+38 ≈ 95 this week), BUT position regressed 4.1 → 21.8–24.0 and CTR stayed at 0 clicks. This is a SURPRISE.
- **Hypothesis:** The 308 redirect may have caused Google to devalue the destination page during processing, or a competing page is now ranking higher. The consolidation worked (impressions are there), but ranking didn't improve as expected.
- **Action:** FLAG FOR JAMES. Requires investigation before attempting further redirect-based consolidation. Do not action autonomously.

---

## Page Retirements & Quick Wins

**This run's actions: NONE EXECUTED** (see below for pending flags)

**Candidates for next run (pending James review):**

1. **/government-shutdown-odds/** — Noindex (stale + commodity queries); redirect to /crazy-kalshi-bets/
   - **Evidence:** 0 clicks, 39 impr, pos 21.6, ranking for "best government shutdown prediction market sites" and similar commodity queries
   - **Why:** Page content is a dated Sept 12, 2026 explainer. Doesn't serve franchise intent or commodity intent well. Pulling impressions away from franchise pages.
   - **Decision:** PENDING one more week of data to confirm pattern (want 2 weeks before retiring). If pattern holds, action next week.

2. **/funny-polymarket-bets/** — HOLD OR RETIRE
   - **Evidence:** 0 clicks this week, 29 impr, pos 26.1 (regression from 1 click, pos 14.9)
   - **Why:** Franchise page but underperforming. Possible stale content or Core Web Vitals issue.
   - **Decision:** PENDING one more week. If still 0 clicks, consolidate into /crazy-kalshi-bets/ or retire entirely.

3. **/polymarket-vs-kalshi-craziest-markets/** — INVESTIGATE (not retire)
   - **Evidence:** Redirect consolidation regressed position from 4.1 to 21.8+. Requires investigation.
   - **Why:** Franchise page but position dropped after redirect from /kalshi-vs-polymarket/. Possible redirect side-effect or competing-page issue.
   - **Decision:** DO NOT ACTION. Flag for James's review before any further changes.

---

## Noindex Fade Check

**Expected fade (pages noindexed in prior weeks):**
- `/kalshi-alternative/` (retired previous week): Should continue to fade from GSC. This week data doesn't show it, which is normal (1–2 week lag).
- `/kalshi-vs-polymarket/` (retired last week): Redirect in place. This week data doesn't show it, confirming redirect took effect.

**Status:** Working as expected. No surprises.

---

## Desktop Performance Investigation

**Desktop CTR regression: 3.7% → 1.9% (−50%)**
- Mobile maintained strong 4.3% CTR
- Desktop impressions UP (243 → 265 impr, +9%), but clicks DOWN (12 → 5, −58%)
- **This suggests:** Issue is not page visibility (impressions up), but click-through rate (fewer clicks per impression)
- **Possible causes:**
  1. **Core Web Vitals regression** (CLS, LCP, INP) — most likely, would cause lower CTR on desktop
  2. **Title/snippet quality** — Google showing a worse snippet to desktop users
  3. **User-mix shift** — more low-intent traffic on desktop (searchers clicking through links instead of brand search)
- **Recommendation:** Run [PageSpeed Insights](https://pagespeed.web.dev) for desktop, check Core Web Vitals section. If yellow/red, that's the issue. Flag to James if metrics regressed.

---

## Content Strategy

**December seasonal pattern holds:**
- Holiday week (Dec 20–26) impressions dipped −3%, which is normal and expected
- Franchise pages remain stable (clicks +10% despite overall dip)
- Expected timeline: Dec 27–31 will see NYE markets + awards season hype (possible +50% volume surge)
- Expected timeline: Jan 1+ return to October baseline (50–80 clicks/week) as new-year prediction markets activate

**Recommendation for content:**
1. **THIS WEEK:** Do NOT publish new content. Hold stable. Prepare NYE/awards market deep-dives for Dec 29–31.
2. **DEC 29–31:** Publish 2–3 high-ROI Hall of Filth or NYE-themed roundup pieces. These will capture seasonal spike.
3. **JAN 1+:** Ramp up franchise content (New Year's resolutions, political prediction markets, earnings season) as search volume recovers.
4. **NEVER:** Do not spec commodity content (odds explainers, "what is X bet", NBA/weather definitions). The 2026-06-05 prune showed these rank page 8+ and earn zero clicks. Franchise pages only.

---

## Confidence & Caveats

**High confidence (verified across multiple CSVs):**
- Franchise recovery trend is real (5-week data, positive trajectory)
- /crazy-kalshi-bets/ is delivering exceptional performance (+32% WoW clicks, 6% CTR)
- Mobile performance is excellent and stable

**Medium confidence (single-week data or external factors):**
- Desktop CTR regression attribution (need 1–2 more weeks to confirm trend vs noise)
- Redirect regression cause (need 1–2 more weeks to see if position recovers naturally)
- Seasonal hypothesis (holiday dip is expected, but Jan recovery prediction is hypothesis, not confirmed)

**Requires investigation (data present, but root cause unclear):**
- Position regression on /polymarket-vs-kalshi-craziest-markets/ after redirect
- 50% CTR drop on desktop
- Continued 0-click performance on /funny-polymarket-bets/ and /government-shutdown-odds/

---

## Next Week's Watch (Dec 27 – Jan 2 data, pulling Jan 4)

1. **Does /crazy-kalshi-bets/ spike on NYE markets?** (expected +50–100% volume)
2. **Does desktop CTR recover?** (or does regression continue?)
3. **Does /polymarket-vs-kalshi-craziest-markets/ position recover** post-redirect processing?
4. **Do /funny-polymarket-bets/ and /government-shutdown-odds/ stay at 0 clicks?** (will trigger retirement decision)
5. **New question for Jan data:** Do clicks return to 50–80/week baseline as holiday effect fades?

---

## Executed This Run

**Zero autonomous actions.** All potential changes flagged for James's review:
- /government-shutdown-odds/ retirement: PENDING confirmation (1 more week of data)
- /funny-polymarket-bets/ consolidation/retirement: PENDING continuation or recovery
- /polymarket-vs-kalshi-craziest-markets/ regression investigation: PENDING James's review before any action
- Desktop CTR regression: PENDING Core Web Vitals check

**Rationale:** The redirect regression on /polymarket-vs-kalshi-craziest-markets/ demonstrated that autonomous consolidation can backfire (position dropped despite intended benefit). Until the cause is understood, all further consolidations should be James-approved. Rotating to a "flag and wait" model for the next 1–2 weeks while we gather more data.
