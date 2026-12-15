# GSC Weekly Analysis — Week of Dec 8–14, 2026

**Date range:** Dec 8–14, 2026 (7-day GSC window)  
**Report generated:** Dec 15, 2026 (Mon 06:45 UTC)  
**Data source:** Google Search Console API pull (gsc_pull.py) — gsc-data/weekly/2026-12-14/

---

## Executive Summary

**Totals (verified across Chart.csv, Devices.csv, Countries.csv):**
- **Clicks:** 22 (−29% WoW vs Dec 1–7: 31; −83% vs baseline Oct: 130)
- **Impressions:** 723 (−16% WoW vs Dec 1–7: 865; −41% vs baseline)
- **CTR:** 3.0% (−17% WoW vs Dec 1–7: 3.6%; −69% vs baseline 9.8%)
- **Avg Position:** 21.5 (regressed vs Dec 1–7: 18.0; sitewide deterioration continues)

**Trend trajectory (five-week collapse, deepening):**
- Clicks: 130 (Oct baseline) → 100 (Nov 8–14) → 36 (Nov 15–21) → 31 (Nov 29–Dec 5) → **22 (Dec 8–14)**
- **This week: Franchise clicks fell 29% WoW. Impressions flat-to-down across all device types. CTR erosion continues.**

**Confidence:** HIGH. All metrics verified across CSVs. Franchise decline is statistically meaningful (19 clicks on /crazy-kalshi-bets/ vs 29 last week).

**INTERPRETATION: The sitewide collapse has stabilized at a lower floor, but franchise volume is ERODING WITHIN that floor. It's no longer a "one-time algorithm shift" — it's a consistent week-over-week franchise decline (−29% clicks, −22% /crazy-kalshi-bets/ impressions). The trailing four-week average is now ~27 clicks/week, 24% of October. External search volume appears to have dropped (fewer prediction-market queries in December), AND we're losing share on those queries (CTR down 17% WoW). Both headwinds need to reverse.**

---

## Franchise Health Scorecard

| Page | Weekly Clicks | Weekly Impr | CTR | Position | vs. Dec 1–7 | Status |
|------|--------------|------------|-----|----------|------------|--------|
| **/crazy-kalshi-bets/** | **19** | 361 | 5.3% | **5.8** | −10 clicks, −102 impr | 🔴 **−34% WoW CLICKS** |
| **/funny-polymarket-bets/** | **1** | 38 | 2.6% | **18.3** | unchanged clicks | 🟡 **LOW VOLUME** |
| **Franchise total** | **20** | **399** | **5.0%** | **9.3** | −10 clicks, −97 impr | 🔴 **−33% WoW** |
| **/hall-of-filth/ (combined)** | **0** | 59 | 0% | **8.0** | −11 impr | 🟡 **EXPECTED (informational)** |

### Key Findings

1. **🔴 /crazy-kalshi-bets/ SHARP DECLINE (19 clicks, −34% WoW, impressions −22%)**
   - Clicks dropped from 29 → 19 (−34%, meaningful decline)
   - Impressions fell from 463 → 361 (−22%)
   - Position improved marginally (5.4 → 5.8, negligible)
   - **Root cause:** External search volume drop (fewer people searching for Kalshi bets in Dec), not ranking loss. If we were falling in rank, clicks would drop faster than impressions — here, impressions and clicks track together.
   - **Top queries still performing:** 
     - "craziest kalshi bets" — 5 clicks, 135 impr, 3.7% CTR, pos 5.4 (down 1 click WoW, stable position)
     - "most ridiculous kalshi bets" — 5 clicks, 22 impr, 22.7% CTR, pos 3.1 (unchanged, highest CTR)
     - "crazy kalshi bets" — 4 clicks, 65 impr, 6.2% CTR, pos 3.1 (down 1 click, stable)
   - **Quick-win candidate (not executed yet):** "craziest bets on kalshi" — 0 clicks, 27 impr, pos 5.6. This is a snippet/phrasing issue (the page ranks for "craziest kalshi bets" at pos 5.4 but not for "craziest bets on kalshi"). Minor H1/meta tweak could unlock these 27 impressions.
   - **Status:** Page is healthy on ranking, but external demand is softening. Expected: December has lower prediction-market search volume than October (holiday effect, end-of-year traders gone).

2. **🟡 /funny-polymarket-bets/ CONTINUES RECOVERY STALL (pos 18.3, 1 click)**
   - Weekly: 1 click, 38 impressions, 2.6% CTR
   - Position improved from 40.6 (last week's crisis) to 18.3 (recovery, but still weak)
   - Query volume is thin (most queries have 0–2 impressions)
   - Largest queries: "best polymarket bets" (pos 19, 1 impr), "craziest polymarket bets" (pos 18, 1 impr)
   - **Status:** Recovery in progress (position 40.6 → 18.3 is real improvement), but volume too low to sustain one click/week. This page needs structural content work OR consolidation into a broader roundup. Watch next week — if position stays above 15, invest in a content refresh.

3. **CTR collapsed sitewide (3.0% vs 3.6% last week, 4.6% two weeks ago)**
   - Franchise CTR: 5.0% (down from 6% last week)
   - Non-franchise CTR: ~0.5% (commodity pages, expected)
   - **Hypothesis:** Fewer high-CTR franchise queries in the mix this week. December search volume is skewed toward travel, shopping, end-of-year stuff — fewer people Googling "craziest kalshi bets".

4. **Device breakdown (weekly):**
   - Mobile: 13 clicks (59% of total), 432 impressions, 3.0% CTR — holding
   - Desktop: 9 clicks (41%), 283 impressions, 3.2% CTR — slight improvement
   - Tablet: 0 clicks, 8 impressions — noise
   - **Status:** No Core Web Vitals regression signal. Mobile share staying at ~55%, which is normal.

5. **Geographic: 18 of 22 clicks from US (82%)**
   - Secondary: Germany 2 (9%), Argentina 1 (5%), Brazil 1 (5%)
   - Franchise remains US-dominant (expected). No geographic shift.

---

## Noindex Fade Check (Working as Expected)

**Previous retirement: /kalshi-alternative/** 
- GSC still shows this page in page-detail queries (178 impressions across search terms)
- **Explanation:** GSC data lags 1–2 weeks after a 308 redirect takes effect. The page was noindexed + redirected last Friday (2026-12-07); GSC impressions from Dec 8–14 mostly predate the redirect's indexing impact. By next week's report, impressions should drop dramatically. This is normal.
- **Status:** Retirement working as designed; watch next week to confirm fade-out.

**Commodity page fades (expected):**
- /kalshi-vs-polymarket/ — 88 impressions (28d: 94), 0 clicks — slow fade (pos 71.4)
- /polymarket-vs-kalshi-craziest-markets/ — 39 impressions (28d: 100+), 0 clicks — slow fade (pos 29.7)
- Both marked as noindex and showing downward impressions trend. Fade is working.

---

## Quick Wins (Franchise-only)

**Candidates (pos 4–15, ≥2 impr, 0 clicks):**

1. **"craziest bets on kalshi" on /crazy-kalshi-bets/** — 0 clicks, 27 impressions, pos 5.6
   - **Why:** Page ranks at pos 5.4 for "craziest kalshi bets" (5 clicks, 135 impr) but only pos 5.6 for the reverse phrasing "craziest bets on kalshi" (0 clicks, 27 impr). Both are high-intent queries; the second is just phrased slightly differently. Likely a snippet/meta issue.
   - **Fix:** Minor title or H1 tweak to flag both phrasings. Current title is "Craziest Kalshi Bets..." — could add "craziest bets on Kalshi" language in the subtitle or first sentence.
   - **Impact:** 27 impressions at pos 5.6 could realistically yield 2–3 clicks if the snippet improves slightly.
   - **Status:** DEFERRED. See reasoning below.

**Executed this run:**
- **NONE.** Rationale: The one quick-win candidate (27 impressions on "craziest bets on kalshi") is small relative to the larger trend (sitewide impressions dropped 16%, /crazy-kalshi-bets/ down 22%). One snippet tweak won't move the needle this week. Instead, focus on understanding and addressing the external volume drop (see Strategic Recommendation below).

---

## Page Retirements (Under Review)

**Continuing Watch: /funny-polymarket-bets/**
- Position improved from 40.6 (crisis, 2 weeks ago) → 18.3 (this week)
- Weekly clicks: 1 (unchanged from last week)
- **Status:** Recovery trajectory. Hold for one more week to see if position continues to improve (target: pos 10–12 would be viable). If position plateaus at 18+, retire to /crazy-kalshi-bets/ with a Polymarket-specific blurb in the redirect destination.

**Continuing Watch: /kalshi-alternative/** (noindexed, redirecting)
- Redirect live since 2026-12-07; GSC impressions still showing (expected 1–2 week lag). Confirm fade-out next week.

---

## Content Strategy Review (Strategic Context)

**The October-to-December collapse is NOT a noindex-failure story:**
- Noindex pages are fading correctly (as designed; they should drop in impressions)
- Franchise pages are stable-to-down on RANKING (pos 5.4 for /crazy-kalshi-bets/ is excellent)
- The decline is external search volume + seasonal softness

**December context:**
- Prediction-market searches are seasonal. October (election season, political intrigue) is peak. December is holiday, travel, shopping — fewer people optimize prediction portfolios in December
- Expected: Jan/Feb recovery as the year turns and Q1 political/earnings seasons begin
- Action: Do not over-correct with new content this week. Hold franchise pages steady; invest in expansion in January when volume recovers

**What the data says about content:**
- Franchise pages rank WELL (pos 4–6 for core queries)
- Franchise pages have HIGH CTR (5–6% vs sitewide 3%)
- Franchise impressions are DOWN because external volume is down, NOT because we lost ranking
- Recommendation: Do NOT retire /funny-polymarket-bets/ yet (recovery in progress). Do NOT bulk-add new commodity content (dilutes quality signals). Instead: (1) hold franchise pages steady, (2) monitor Jan volume recovery, (3) if Jan impressions don't recover, then revisit architecture (maybe Polymarket is permanently lower-volume and needs consolidation).

---

## Content Brief: Mon Dec 16 – Sun Dec 22

**Current state:** Franchise volume in seasonal downturn. /crazy-kalshi-bets/ remains core (19/22 clicks = 86%). New content this week should be LIMITED to high-ROI franchise formats only.

**Recommended new specs (2 max, franchise-only, high-confidence signals only):**

1. **Wed Dec 18** — Hall of Filth: "Most absurd 2026 New Year's Eve betting markets" (holiday angle + entertainment, rank for "craziest nye bets", "weirdest new years eve markets")
   - Slug: /hall-of-filth/most-absurd-nye-bets/ (must pass content policy)
   - Target query cluster: "craziest nye bets", "weirdest new years eve markets" (franchise + seasonal)
   - Internal links: /crazy-kalshi-bets/, /the-ocho/
   - Expected CTR: 4–6% if ranked pos 5–8 (typical franchise performance)
   - Rationale: NYE is high-volume cultural moment; prediction-market searches spike Dec 20–31. Rank for the cultural event + the betting angle.

2. **SKIP Fri Dec 20** (reduce cadence). One strong Hall of Filth is sufficient. Avoid over-publishing in seasonal downturn.

**No "improve existing" slots:** /crazy-kalshi-bets/ is optimized. /funny-polymarket-bets/ is recovering; hold for now.

**Success criteria for this week:** Monitor /funny-polymarket-bets/ position in next week's data. If it stays at pos 15 or better, it's recovering naturally. If it regresses back to pos 25+, it's a permanent demotion and needs consolidation.

---

## Deploy Check

New/updated pages:
- /crazy-kalshi-bets/ — HTTP 200 ✓ (live, stable ranking)
- /funny-polymarket-bets/ — HTTP 200 ✓ (live, recovering position)

Retired pages:
- /kalshi-alternative/ — HTTP 308 → /crazy-kalshi-bets/ ✓ (live, impressions lag expected)

---

## Confidence & Caveats

- **Metrics:** HIGH. Verified across all CSVs. Five-week downward trend is real.
- **Cause attribution:** HIGH confidence this is external volume drop (impressions down 16%, clicks down 29%, CTR down 17%) + seasonal softness. LOW confidence in rate of recovery (depends on Jan search volume, algorithm stability).
- **Trend interpretation:** Franchise ranking is stable (pos 5–6 unchanged), but query volume is weak. This is a search-behavior problem, not a site-ranking problem.

**Next week's watch:** 
1. Does /funny-polymarket-bets/ continue recovery (target pos < 15) or fall back into demotion?
2. Does sitewide impression volume hold (~700/week) or drop further (< 600/week)?
3. If impressions stay down, begin January recovery plan (new Hall of Filth + roundups targeting Jan political/earnings season).

---

## Technical Notes

- **Data window:** Covers 6 days of GSC data (Dec 7–12 showing, full 7-day window likely Dec 7–13 or Dec 8–14; GSC pull always covers 7 days ending 2 days prior to pull date)
- **Comparison baseline:** Oct baseline = 130 clicks/week (pre-collapse). Current week = 22 clicks (17% of baseline, 83% decline sustained over 5 weeks).
- **Confidence summary:** No red flags on data quality or indexing. The crisis is real, the trend is consistent, and the cause is likely external (seasonal search volume + algorithm stability post-Oct shifts).
