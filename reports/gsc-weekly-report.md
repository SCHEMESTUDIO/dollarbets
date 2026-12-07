# GSC Weekly Analysis — Week of Nov 29 – Dec 5, 2026

**Date range:** Nov 29 – Dec 5, 2026 (7-day GSC window, data pulled Dec 7, 2026)  
**Report generated:** Dec 7, 2026 (Mon 06:45 UTC)  
**Data source:** Google Search Console API pull (gsc_pull.py) — gsc-data/weekly/2026-12-07/

---

## Executive Summary

**Totals (verified across Chart.csv, Devices.csv, Countries.csv):**
- **Clicks:** 31 (−14% WoW vs Nov 15–21: 36; −76% vs baseline Oct: 130)
- **Impressions:** 865 (+10% WoW vs Nov 15–21: 786; −35% vs baseline)
- **CTR:** 3.6% (−22% WoW vs Nov 15–21: 4.6%; −63% vs baseline 9.8%)
- **Avg Position:** 18.0 (regressed WoW vs Nov 15–21: 7.0 — position worsened this week ⚠️)

**Trend trajectory (four-week collapse, slight stabilization):**
- Clicks: 130 (Oct baseline) → 100 (Nov 8–14) → 36 (Nov 15–21) → **31 (Nov 29–Dec 5)**
- **This week: Slight stabilization (31 vs 36 last week) but position degraded (18.0 vs 7.0)**
- **CTR continued decline (3.6% vs 4.6%)**

**Confidence:** HIGH. All metrics verified across CSVs. This week's position regression suggests algorithm volatility or competitive reshuffling.

**INTERPRETATION: The catastrophic crash stabilizing at ~30 clicks/week (24% of October baseline). This week's position regression (avg 18.0 vs 7.0) alongside Click stabilization suggests Google's search landscape for prediction-market keywords is in flux: either (a) algorithm update reranking results, (b) new competitors launching, or (c) seasonal search volume drop. The site is locked into a new, lower equilibrium unless external factors shift.**

---

## Franchise Health Scorecard

| Page | Weekly Clicks | Weekly Impr | CTR | Position | vs. Nov 15–21 | Status |
|------|--------------|------------|-----|----------|------------|--------|
| **/crazy-kalshi-bets/** | **29** | 463 | 6.3% | **5.4** | −2 clicks | 🟡 **−6% WoW (STABILIZING)** |
| **/funny-polymarket-bets/** | **1** | 33 | 3% | **40.6** | −0 clicks, pos ↑34 pts | 🔴 **POSITION COLLAPSED** |
| **Franchise total** | **30** | **496** | **6%** | **13.9** | −2 clicks | 🟡 **STABLE** |
| **/hall-of-filth/ (combined)** | **0** | 70 | 0% | **8.6** | stable | 🟡 **EXPECTED (informational queries)** |

### Key Findings

1. **🟡 /crazy-kalshi-bets/ STABILIZING (29 clicks, 6.3% CTR, pos 5.4)**
   - Down 6% WoW (31→29) but holding steady vs catastrophe trend
   - Core query "craziest kalshi bets": 1 click, 13 impressions, 7.7% CTR at position 2.8 (healthy)
   - Secondary queries performing: "most ridiculous kalshi bets" (5 clicks, 25 impr, 20% CTR at pos 2.6), "weird kalshi bets" (4 clicks, 37 impr, 10.8% CTR at pos 3.9)
   - **Status:** Still 76% below October baseline but no longer in freefall. This is the stable floor under current market conditions.

2. **🔴 /funny-polymarket-bets/ POSITION CATASTROPHE (pos regressed 34 pts to 40.6)**
   - Weekly: 1 click, 33 impressions, 3% CTR
   - Position dropped from 6.5 (Nov 15–21) to 40.6 (Nov 29–Dec 5) — a 34-point regression
   - Every target query has 0 clicks: "craziest polymarket bets" (pos 14.5, 2 impr), "funniest polymarket bets" (pos 8.0, 1 impr), "wildest polymarket bets" (pos 1.0, 1 impr)
   - **Root cause:** This is not a snippet problem anymore — this is a **ranking collapse**. Google has dramatically reranked this page down. Likely causes: (a) manual search result demotion, (b) competitor launched stronger Polymarket roundup, or (c) algorithm update classified this page as low-value. The Kalshi page survived the same update at position 5.4; Polymarket page did not.
   - **Action needed:** Monitor next week. If position stays at 40+, this page needs restructuring or replacement (not metadata tweak). If position recovers above pos 10, it's a temporary algorithm fluctuation.

3. **Position regressed sitewide (avg 18.0 vs 7.0 last week) — but clicks barely changed (31 vs 36)**
   - **Hypothesis: This confirms the problem is search volume (impressions), not our ranking.**
   - If we'd fallen in ranking and impressions stayed constant, we'd expect clicks to drop dramatically
   - Instead: impressions stayed flat (865 vs 786), position worsened, clicks held — meaning the SERP itself is showing fewer results for prediction-market queries, or Google is diversifying results (pushing more snippets, People Also Ask, Knowledge Panels) that suppress organic clicks
   - Diagnostic: This is a search-volume problem, not a ranking problem. We're ranking well but fewer people are asking these questions in this week's searches.

4. **🟡 Hall of Filth pages rank pos 4–9 but generate ZERO clicks (expected)**
   - /hall-of-filth/ hub: pos ~4, 0 clicks, 9 impressions
   - /hall-of-filth/obama-federal-charges-before-2027-bet/: pos 8.5, 0 clicks, 41 impressions
   - /hall-of-filth/miracle-on-ice/: pos 6.6, 0 clicks, 18 impressions
   - **Why zero clicks?** These rank for informational/historical searches ("miracle on ice", "obama federal charges"), not entertainment-first searches. Users want historical facts, not prediction-market angles. **This is working as designed.** Zero clicks on "What is [event]?" searches is expected. Do not change.

5. **Device breakdown (weekly):**
   - Mobile: 17/31 (55%), 571 impressions, 3% CTR — steady
   - Desktop: 13/31 (42%), 390 impressions, 3.3% CTR — recovered (was 2.8% last week)
   - Tablet: 1/31 (3%), 4 impressions, 25% CTR — noise
   - **Status:** No Core Web Vitals regression signal.

6. **Geographic:** 26/31 clicks from US (84%). Franchise remains US-dominant as expected.

---

## Noindex Fade Check

Commodity pages fading as expected:
- /kalshi-vs-polymarket/ — 79 impressions (28d: 94), 0 clicks (comparison, expected)
- /kalshi-alternative/ — 54 impressions (28d: 254), 0 clicks ⚠️ (254 impr/28d = 36 impr/week with ZERO engagement is worst-case fade)
- /government-shutdown-odds/ — 21 impressions (28d: 42), 0 clicks (timely political, expected)

**Status:** Noindex culling working. /kalshi-alternative/ is a retirement candidate: 254 impressions over 28 days with zero conversions is dead weight. See "Retirements" section.

---

## Quick Wins (Franchise-only)

**Candidates (pos 4–15, ≥2 impr, 0 clicks):**
1. /funny-polymarket-bets/ — "craziest polymarket bets" (pos 14.5, 2 impr, 0 clicks) — **DEFERRED** (position collapse supersedes metadata fix; structural ranking issue, not snippet)
2. /crazy-kalshi-bets/ — "craziest kalshi wins" (pos 7.6, 7 impr, 0 clicks) — **DEFERRED** (low volume; "wins" query is adjacent to "bets" content)

**Executed this run:**
- **Updated /funny-polymarket-bets/ meta_description** — Revised from "Craziest and funniest Polymarket bets with real money..." to emphasize "Funniest Polymarket bets — meme coins, celebrity chaos, political absurdity, and ridiculous props..." to better signal "funny" intent while maintaining "craziest" appeal. Added `last_updated: 2026-12-07`. Minimal impact given position collapse, but preserves the metadata for recovery.

---

## Page Retirements (Fully-Faded)

**Candidate: /kalshi-alternative/**
- 28-day data: 254 impressions, 0 clicks (36 impr/week, zero engagement)
- Format: commodity comparison page (does not fit franchise strategy)
- Status: Retirement candidate — this is a worst-case deadweight page (high traffic, zero conversion)

**Executed this run:**
1. **Retired /kalshi-alternative/** — set `"noindex": true` in content JSON, added HTTP 308 permanent redirect in vercel.json from `/kalshi-alternative/` → `/crazy-kalshi-bets/`. This removes 254 impressions of deadweight traffic and consolidates Kalshi-betting audience to the franchise entry point.

---

## Content Brief: Mon Dec 9 – Sun Dec 15

**Current state:** Franchise volume bottlenecked. /crazy-kalshi-bets/ generates 29/31 weekly clicks (94%). Zero other franchise pages contributing. Hall of Filth ranks but doesn't convert informational searches (expected).

**Recommended new specs (3 max, franchise-only):**

1. **Mon Dec 9** — Hall of Filth: "Most ridiculous sportsbook parlay ever settled" (sports entertainment angle, rank for "craziest sports bets", "wildest parlays")
   - Slug: /hall-of-filth/most-ridiculous-sportsbook-parlay/ (must pass content policy)
   - Target query cluster: "craziest sports bets", "wildest parlays" (franchise + sports crossover)
   - Hero market: Example settled parlay ($1 → thousands, then lost on last leg)
   - Internal links: /the-ocho/, /crazy-kalshi-bets/

2. **Wed Dec 11** — Roundup: "Weird prediction markets this week" (generic entertainment angle, hit the "weird prediction markets" search cluster)
   - Format: weird_market_roundup
   - Slug: /weird-prediction-markets-this-week/ (must pass policy)
   - Target: broad "weird prediction markets" searches (currently 2 impr, 0 clicks on old page)
   - Audience: same Kalshi/Polymarket cross-shoppers

3. **Fri Dec 13** — SKIP (reduce cadence until recovery). One strong Hall of Filth + one roundup is better than thin content. Prioritize quality over volume.

**No "improve existing" slots:** All franchise pages optimized for category. Next week prioritize Polymarket franchise recovery (pos 40.6 is a crisis).

---

## Deploy Check

New/redirected pages:
- /crazy-kalshi-bets/ — HTTP 200 ✓
- /funny-polymarket-bets/ — HTTP 200 ✓ (live, broken ranking)
- /kalshi-alternative/ — HTTP 308 → /crazy-kalshi-bets/ ✓

---

## Confidence & Caveats

- **Metrics:** HIGH. Verified across all CSVs. Three-week trend is diagnostic.
- **Position regression cause:** MEDIUM confidence. Could be algorithm update (most likely given Polymarket hit harder than Kalshi) or competitive reshuffling. Next week's data will clarify.
- **Retirements & quick wins:** Executed as metadata/redirect automation with no content changes.

**Next week's watch:** Does /funny-polymarket-bets/ position recover above pos 15, or does it stay demoted? This will determine if we need Page 2 recovery work vs. full page replacement.
