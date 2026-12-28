# Content Brief — Week of Dec 23–29, 2026

**Authored by:** GSC Analysis + AI (Claude)  
**Data source:** Google Search Console weekly pull (Dec 20–26 data)  
**Execution rail:** External Postwerks pipeline (`Publish: postwerks m2 — {slug}` commits to `content/pages/`)  
**Publish window:** Dec 29–31 (NYE spike), then Jan 2–5 (recovery window)

---

## Strategy Summary

**Seasonal opportunity:** December 20–31 holiday period is showing expected search-volume dip (−3% impressions WoW), but franchise pages are holding CTR strength. External volume will recover sharply Dec 30–Jan 2 as:
1. New Year's Eve prediction markets spike (government resolutions, celebrity outcomes, weather, awards)
2. Awards season markets heat up (Golden Globes, Grammys predictions)
3. Post-holiday internet usage spikes on Jan 1

**Content priority:** HIGH-ROI franchise pieces only. NO commodity content. Franchise pages are delivering 4.7% CTR vs sitewide 3.6% — focus there.

**Recommendation:** Hold existing franchise pages steady. Publish 2–3 seasonal deep-dives targeting NYE/awards/New Year's intent (Dec 29–Jan 2 publish window). No new commodity explainers, definitional pages, or generic odds/betting mechanics.

---

## Content Specs (Upcoming Window)

### SPEC 1: NYE Market Roundup — "The Craziest New Year's Eve Bets"

**Target publish date:** Mon Dec 29, 2026 (early to capture pre-holiday search volume)

**Format:** E (weird_market_roundup)  
**Slug:** `nye-craziest-bets-2026` (or `craziest-new-years-eve-prediction-markets`)  
**SEO cluster:** Seasonal / Weird Bets  
**Primary keyword:** "new year's eve bets", "new year's eve prediction markets"  
**Target GSC queries (from search volume trends, not live data):**
- "new year's eve odds polymarket" (pos est. 20+, pos 1 opportunity)
- "nye prediction markets" (pos est. unknown, emerging)
- "new year's eve resolutions prediction market" (pos est. unknown)
- "new year 2027 prediction markets" (pos est. unknown)

**Hero market guidance:**
- Lead with a countdown-to-midnight market (ball drop timing, weather, crowd size if Kalshi lists it)
- Include Taylor Swift NYE speculation (if contracts exist — carry from /crazy-kalshi-bets/ precedent)
- Include government action market (new cabinet appointments, surprise resignations, emergency orders)
- Include celebrity outcomes (awards nominations announced on NYE, award-show hosting decisions)
- Include weather (snow in NYC, record temperatures, etc.)
- Price as: "$1 returns $X" framing

**Internal links (franchise pages only, no noindexed pages):**
- `/crazy-kalshi-bets/` (hero page, link early)
- `/funny-polymarket-bets/` (companion roundup, only if page recovers to pos <15 by publish date)
- `/hall-of-filth/` or specific Hall of Filth story if on-theme (e.g., past NYE upset)

**Editorial guardrails:**
- H1 in Title Case: "The Craziest New Year's Eve Prediction Markets"
- Lede: fun/weird hook, then quick-answer paragraph (dek, no "Quick answer:" label)
- By Dollar Bets Staff, dateline "Dec. 29, 2026" (NYT style)
- No "why these will probably lose" sections — compliance disclaimers handle risk
- Dry, direct voice with humor (not prescriptive tone)
- Max 2 em dashes per page (others convert to commas)

**Cannibalization watch:**
- Check `/weird-prediction-markets/` or `/weird-markets/` for competing NYE content
- If overlap exists, link from one to the other explicitly to avoid signal dilution

**Success criteria for this spec:**
- Target: 50+ impressions, 3+ clicks, 6%+ CTR within 2 weeks
- Measure: Does page rank for "nye bets" and "new year prediction" queries by Jan 10?
- Fallback: If pos stays >30, consider merging into `/crazy-kalshi-bets/` as a seasonal subsection

---

### SPEC 2: Hall of Filth — "The Biggest New Year's Eve Upsets"

**Target publish date:** Tue Dec 30, 2026 (captures overnight/early-morning browsers)

**Format:** G (historical_story / Hall of Filth)  
**Slug:** `hall-of-filth/nye-upsets` (or similar)  
**SEO cluster:** Hall of Filth / Seasonal  
**Primary keyword:** "new year's eve upsets", "craziest new year's eve outcomes"  
**Target GSC queries:**
- "biggest nye surprises" (est. pos 50+, low volume, emerging)
- "new year's eve shock outcomes" (est. unknown)
- Carry over from broader Hall of Filth query demand

**Story angle:**
- 5–8 historical NYE prediction market shocks, upset stories, or unexpected outcomes
- Examples: (1) midnight ball-drop timing off by seconds (if markets exist), (2) celebrity NYE plans that collapsed/changed, (3) awards announcements made on NYE that inverted predictions, (4) weather forecasts that completely missed, (5) political news that broke at midnight
- Each story: hero market + payout if same contract existed today + why the market got it wrong

**Internal links (franchise + Hall of Filth pages):**
- `/hall-of-filth/` (parent)
- `/crazy-kalshi-bets/` (lead franchise)
- Other Hall of Filth stories if topically related (e.g., celebrity outcomes)

**Editorial guardrails:** Same as Spec 1 (Title Case H1, dek, byline, no em-dash abuse, dry voice)

**Success criteria:**
- Target: 20+ impressions, 1–2 clicks, 5%+ CTR within 2 weeks (lower volume expected for Hall of Filth)
- Measure: Does page rank for Hall of Filth navigational queries + NYE-specific variants?

---

### SPEC 3 (OPTIONAL): Polymarket Awards Season Comparison

**Target publish date:** Wed Dec 31, 2026 (last-minute publish; captures final-day searchers)

**Format:** E (weird_market_roundup)  
**Slug:** `awards-season-polymarket-bets` (or similar)  
**SEO cluster:** Entertainment / Polymarket  
**Primary keyword:** "awards prediction markets", "golden globes odds polymarket"  
**Target GSC queries:**
- "golden globes 2027 prediction markets" (est. pos 10+, emerging)
- "grammy awards odds polymarket" (est. pos 20+)
- Capitalize on early-January awards season (Golden Globes early Jan, Grammys early Feb)

**Hero market guidance:**
- Lead with Golden Globes surprise predictions (Polymarket's specialty)
- Include Grammy nomination/winner predictions
- Include celebrity outcomes tied to awards season
- Include social-media viral moments predicted (awards show memes, speeches, surprises)

**Internal links:**
- `/funny-polymarket-bets/` (franchise, only if it recovers; otherwise use `/crazy-kalshi-bets/`)

**Note:** This spec is OPTIONAL. It's a "if capacity exists" suggestion. If Postwerks can only do 2 specs this week, prioritize Specs 1 & 2 (NYE > Awards season in immediate impact).

**Success criteria:**
- Target: 30+ impressions, 2+ clicks, 6%+ CTR within 3 weeks
- Awards season is high-volume territory if executed well

---

## Hold / No-Spec Items

**NO NEW COMMODITY CONTENT** — Do not spec:
- "What are prediction markets?" or "Odds explained" (noindexed, page-8 rankers)
- "Best prediction market sites" or "X vs Y comparison" (commodity, conflicted)
- NBA/weather/politics definitional pages (generic, no franchise differentiation)

**HOLD (do not retire or consolidate without data confirmation):**
- `/funny-polymarket-bets/` — Regressed this week (1 click → 0, pos 14.9 → 26.1). Hold for 1 more week of data before retirement decision. If still 0 clicks next week, retire or consolidate into `/crazy-kalshi-bets/`.
- `/government-shutdown-odds/` — Ranking for commodity queries, 0 clicks. Hold for 1 more week before noindex. If pattern persists, retire next week.
- `/polymarket-vs-kalshi-craziest-markets/` — Redirect regression (pos 4.1 → 21.8) requires investigation before further action. Do NOT consolidate or retire; flag for James's review.

---

## Content Gap Analysis

**What the data says:**
- `/crazy-kalshi-bets/` dominates at +32% WoW clicks (29 clicks). This page is the revenue driver.
- Franchise pages (Polymarket, Hall of Filth, comparison pages) are underperforming:
  - `/funny-polymarket-bets/`: 0 clicks
  - `/polymarket-vs-kalshi-craziest-markets/`: 0 clicks (position regressed)
  - Hall of Filth pages: 0 clicks across majority (miracle-on-ice, taylor-swift-pope, etc.)

**Gap:** The franchise category has breadth but weak execution. /crazy-kalshi-bets/ works because it's:
1. Fresh (updated weekly)
2. Specific to Kalshi (not generic)
3. Listicle format with clear CTA ("framed as $1 returns $X")

**Recommendation:** Incoming franchise pieces (Specs 1–3) should follow the same template: specific-platform focus, high-impact market selection, clear payout framing, fresher voice than the existing Hall of Filth corpus.

---

## Deploy Check (Pre-Publish Verification)

**Live pages tested (curl 200 check):**
- ✅ https://www.dollarbets.lol/crazy-kalshi-bets/ — 200, pos 4.9, 29 clicks ← HERO
- ✅ https://www.dollarbets.lol/about/ — 200, utility
- ⚠️ https://www.dollarbets.lol/funny-polymarket-bets/ — 200, but pos 26.1 (regressed)
- ⚠️ https://www.dollarbets.lol/government-shutdown-odds/ — 200, but 0 clicks (retirement watch)
- 🔴 https://www.dollarbets.lol/polymarket-vs-kalshi-craziest-markets/ — 200, but pos 21.8–24.0 (regression alert)

**New specs — no deploy check needed** (they don't exist yet; Postwerks will publish when ready)

---

## Success Criteria for This Week

**Measurement window:** Dec 29–31 publish, then track Jan 4–10 GSC data (next Monday's pull)

**Franchise clicks target:** 35–45 clicks/week (recovery trajectory — was 22 Oct 8–14 baseline, 29 last week, target 32+ this week to 50+ by Jan 15)
- **Metric:** Do Specs 1–3 contribute 3–5 clicks combined? (would indicate strong seasonal demand capture)

**Franchise CTR target:** Maintain 4.5%+ (currently at 4.7% on hero page, sitewide 3.6%)
- **Metric:** Does CTR stay above 4%? (if drops, suggests device regression or content quality shift)

**Desktop regression resolution:** 1.9% CTR this week — should return to 3%+ next week if Core Web Vitals are OK
- **Metric:** Does desktop CTR recover by 50%+? (indicates transient issue, not structural problem)

**NYE seasonal spike:** External volume expected to increase +50–100% Dec 30–Jan 2
- **Metric:** Do impressions reach 1200+ for the Dec 27–Jan 2 window? (indicates seasonal volume captured)

---

## Notes for Postwerks

- Specs 1 & 2 are ready to brief. Spec 3 (awards) is optional/lower-priority.
- All three should follow `/crazy-kalshi-bets/` template: weird_market_roundup format, high-impact markets, "$1 returns $X" framing, fresh voice.
- No commodity content. No "X explained" or "best sites" pieces.
- Hall of Filth specs (Spec 2) can be archived after NYE window if traffic doesn't materialize.
- Measure success on franchise CTR, not impressions. CTR is the signal that content resonates with intent; impressions are noisy due to seasonal variation.

