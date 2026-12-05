# Experiment Card: First Ad Campaign

**AstraPath · Paid Acquisition Experiment Plan**

Fill this in before spending a dollar. Commit it to your team folder, then launch. Do not edit sections 1 to 8 after launch; section 9 is for post-test results.

## 1. Question

"Should we use Meta ads to grow the AstraPath waitlist (https://astrapath-indoornav.netlify.app/) with campus indoor-navigation users during our public rollout while App Store review is pending, or rely instead on direct campus and building outreach?"

## 2. Hypothesis

"At least 6% of visitors from Columbia and Barnard students and NYC campus visitors who see the promise of instant turn-by-turn indoor navigation from existing 2D floor plans (no hardware or App Store download needed) will join the AstraPath waitlist on https://astrapath-indoornav.netlify.app/."

## 3. The One Variable

**What we're testing:** The promise and value proposition ("Navigate indoor buildings instantly from 2D floor plans — no hardware or app download needed") and whether it drives waitlist signups on https://astrapath-indoornav.netlify.app/.

**Everything we hold fixed:** Landing page and waitlist form (the https://astrapath-indoornav.netlify.app/ homepage, unchanged since HW6), free access offer, target audience (Morningside Heights and NYC college students and campus visitors), $100 lifetime budget, 7-day campaign window (Dec 5, 2026 to Dec 12, 2026), and Meta placements.

## 4. Audience

**Platform and targeting:** Meta (Instagram and Facebook) targeting adults ages 18–30 around Morningside Heights / Columbia University and Barnard College in New York, NY, with interests in university life, campus events, study/building spaces, and navigation or productivity apps.

**Why this audience:** Because AstraPath already supports campus and Milstein indoor navigation (live web app at https://astrapath-milstein.fly.dev/) and we currently have zero users, local students and campus visitors are immediate users who experience indoor wayfinding friction inside multi-level campus buildings and can join the waitlist right away while App Store review is pending.

## 5. Setup

| | |
|---|---|
| **Platform** | Meta (Instagram / Facebook) |
| **The question this platform can answer** | Do visitors from our target campus audience click through and join our waitlist on https://astrapath-indoornav.netlify.app/ when shown our indoor wayfinding promise? |
| **Campaign objective** | Traffic (optimize for landing page views). The site has no Meta Pixel, so Meta can't optimize for signups; we count signups ourselves in GA4 and Netlify Forms. |
| **Ad link** | `https://astrapath-indoornav.netlify.app/?utm_source=meta&utm_medium=paid&utm_campaign=pola_astrapath_ad_dec2026&utm_content=ad1` (lowercase UTMs, following our HW6 convention; the campaign name is separate from our organic `pola_astrapath_dec2026` posts) |
| **Budget** | $100 as a lifetime (total) budget |
| **Start date** | Dec 5, 2026 |
| **End date** | Dec 12, 2026 (7 days) |
| **What counts as a signup** | Joining the waitlist: submitting the email form on any https://astrapath-indoornav.netlify.app/ page, which lands on the thank-you page |
| **Where we read signups from** | GA4 property "AstraPath" (account "Pola", measurement ID `G-T6NKRMZNNS`), key event `sign_up`, set up in HW6, counted once per session. Both sites send it (waitlist: `method: waitlist`; web app: `method: anonymous_id`), so someone who joins the waitlist and then opens the app in the same visit counts once. Report: Traffic acquisition, Session campaign = `pola_astrapath_ad_dec2026`, Dec 5–12. Cross-check: Netlify Forms submissions with `utm_campaign=pola_astrapath_ad_dec2026`. If the two differ, Netlify Forms wins: GA misses visitors who block it and can count a refreshed thank-you page twice. |
| **Also tracked (not part of the bar)** | App opens: after joining, the thank-you page offers "Open AstraPath in Milstein" (https://astrapath-milstein.fly.dev/). Each click sends GA4 event `open_app` (Session campaign = `pola_astrapath_ad_dec2026`). It tells us whether ad signups also want to use the live web app now. |
| **Tracking check** | We clicked through our own ad link and saw the visit and the signup arrive: **Yes** (Dec 4, 2026: opened the ad link in a private window, joined the waitlist, clicked "Open AstraPath in Milstein"; GA4 Realtime showed the visit, `sign_up` as a key event, and `open_app`. Subtract this 1 test signup from the result.) |
| **Expected clicks (platform estimate)** | 100 (update to 140 or 166 if Meta's estimate is higher prior to launch) |

## 6. The Bar

We read the result once, after the end date. Based on 100 expected clicks (2% floor vs. 8% good rate), **PASS** is 6 or more signups, **FAIL** is 3 or fewer signups, and **UNCLEAR** is 4 to 5 signups. Our prediction: **5 signups**.

| Floor vs. Good | Clicks | PASS at | FAIL at | UNCLEAR |
|---|---|---|---|---|
| 2% vs. 8% | 100 | 6 or more | 3 or fewer | 4 to 5 |
| 2% vs. 8% | 140 | 7 or more | 5 or fewer | 6 |
| 2% vs. 8% | 166 | 8 or more | 7 or fewer | none |
| 3% vs. 10% | 100 | 7 or more | 4 or fewer | 5 to 6 |
| 3% vs. 10% | 140 | 9 or more | 7 or fewer | 8 |
| 3% vs. 10% | 166 | 10 or more | 9 or fewer | none |

## 7. What We'll Do

**If PASS:** Keep running targeted campus rollout acquisition around Milstein and Columbia using the winning creative, invite waitlist signups to try the live web app (https://astrapath-milstein.fly.dev/) and give feedback, and use the conversion data in campus pilot and outreach conversations.

**If FAIL:** If click rate is low, our ad hook or campus targeting is off—tighten the hook around indoor campus navigation pain; if clicks arrive without signups (3 or fewer), the landing page or waitlist form on https://astrapath-indoornav.netlify.app/ has friction to fix before spending more.

**If UNCLEAR:** Do not increase ad spend; run 5–8 quick in-person usability tests with students using https://astrapath-indoornav.netlify.app/ to see where they drop off before joining the waitlist.

## 8. Stop Rules

The only reasons to touch the ads mid-test: tracking is broken, the ad is disapproved, or spend is running over budget. Nothing else.

## 9. Result

*Fill in after the end date.*

| | |
|---|---|
| Impressions | |
| Clicks | |
| Click rate | % |
| Signups | |
| Signup rate | % |
| Spend | $ |
| Cost per signup | $ |

**Call:** PASS / FAIL / UNCLEAR

**Did we do what section 7 said?**


