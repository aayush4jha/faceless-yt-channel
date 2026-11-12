# Platform Monetization Economics & Policy Rules: Faceless YouTube + Instagram (India-first, global-English comparison)

Research date: 2026-11-09. All "accessed" dates are 2026-11-09 unless stated. Reliability labels used throughout:
- **[OFFICIAL]**: platform help page, regulator text, or company press release
- **[DATASET]**: third-party dataset built from real YouTube Studio data, with disclosed sample (still subject to selection bias)
- **[EST]**: third-party estimate, SEO/creator-tool blog, or calculator with no disclosed methodology
- **[SELF-REPORT]**: creator's own claim
- **[MEDIA]**: secondary news coverage
- **[DATED]**: data older than 2024

---

## 1. YouTube long-form RPM and CPM by niche

### Takeaway
The only sample-based 2025–26 benchmark found is AIR Media-Tech's dataset: 300 channels, YouTube Studio data, May 2025–May 2026. Its median long-form RPM across channels is **$2.30**. Education & Science tops it at a **$10.22 median RPM**, and that lead comes largely from a high share of views that serve an ad (77%). Business & Finance has a median of only $2.01, but that row rests on fewer than 10 channels. The widely quoted "finance pays $15–65 CPM" ranges are advertiser-side CPM estimates with no disclosed method, not creator RPM. No reliable niche-level figures exist for history/documentary, psychology, travel or luxury.

### Cited Findings
- **[DATASET] AIR Media-Tech median long-form RPM by niche.** Data covers 300 channels it works with (10K–50M subscribers, 13 niches) over 3,595 channel-months, May 2025–May 2026, using verified Studio RPM/CPM/ad-load/monetized-playback data. Page last updated 01 Jul 2026. Each entry gives median RPM, P25–P75 range, median Studio CPM, and views needed per $1,000:
  - Education & Science: **$10.22** (P25–P75 $2.31–$19.50), Studio CPM $5.91, ~98,000 views per $1,000
  - Transport†: $5.69, CPM $5.88
  - Lifestyle: $2.98, CPM $5.32
  - News & Politics†: $2.60, CPM $4.51
  - Entertainment: **$2.43** ($0.88–$5.02), CPM $3.98, ~412,000 views per $1,000
  - Crafting: $2.39
  - Gadgets & Tech: **$2.33** ($0.70–$3.71), CPM $5.73, ~430,000 views per $1,000
  - Music: $2.28
  - Food†: $2.25
  - Gaming: $2.05
  - Business & Finance†: **$2.01** ($0.73–$5.17), CPM $4.84, ~498,000 views per $1,000
  - Health & Sport: median **$1.23** (quartiles $0.72 / $1.53)
  - Kids & Teens: median $0.33
  - † = fewer than 10 channels, which AIR calls "directional."
  - Source: [AIR Media-Tech, "YouTube RPM in 2026: real data from 300 channels"](https://air.io/en/air-data-findings/how-much-does-youtube-really-pay-in-2026-real-rpm-data-from-300-channels)
- **[DATASET] Share of views that show an ad ("monetized playback") drives RPM as much as CPM does.** Education & Science 77%, Lifestyle 61%, Business & Finance 56%, Entertainment 55%, Health & Sport 44%, Gadgets & Tech **34%**, Kids 32%; pooled median 53%. Ads per monetized view: Education 1.84, Tech 1.71, Entertainment 1.64, Finance 1.39; pooled ~1.55. AIR's explanation: Tech's Studio CPM of $5.73 is near the top of the table, but its RPM is only $2.33 because only 34% of views serve an ad — [AIR Media-Tech (updated 01 Jul 2026)](https://air.io/en/air-data-findings/how-much-does-youtube-really-pay-in-2026-real-rpm-data-from-300-channels)
- **[DATASET] Overall long-form median RPM is $2.30 per 1,000 views** (~$2,300 per million views). This covers 300 channels, May 2025–May 2026. The monthly median ranged from $1.56 (January) to $2.35 (November), which shows a Q4 ad-season peak and a January trough — [AIR Media-Tech, "YouTube Monetization Statistics 2026" (updated 1 Oct 2026)](https://air.io/en/air-data-findings/youtube-monetization-statistics-2026)
- **[EST] Published advertiser-CPM ranges with no disclosed methodology or sample**, as compiled by OutlierKit:
  - Virlo (published 13 Apr 2026): personal finance **$15–25**, investing/stock market **$20–40**, tech reviews $10–18
  - OutlierKit's own guide (unsourced): personal finance & investing $18–45, business & entrepreneurship $14–35, AI & technology $8–20, legal & tax education $15–40
  - OutlierKit notes that many tables label CPM as RPM, that sample sizes aren't disclosed, that geography isn't held constant, that "no tool can measure another channel's RPM," and that TubeAnalytics removed its niche RPM table (checked 28 Sep 2026) — [OutlierKit, "YouTube RPM Benchmarks by Niche"](https://outlierkit.com/resources/youtube-rpm-benchmarks/)
- **[EST] Search-surfaced finance CPM claims vary widely**: $25–65, $15–50, $18–45, with finance RPM of $8–18. Many of these pages are published by sellers of YouTube or finance courses — [vidIQ niche guide](https://www.vidiq.com/blog/post/most-profitable-youtube-niches); [OutlierKit](https://outlierkit.com/blog/highest-paying-youtube-niches); [Travelpayouts](https://www.travelpayouts.com/blog/YouTube-cpm-rates/?noamp=mobile). Figure-to-page mapping comes from search snippets, not full fetches.
- **[OFFICIAL/EST] RPM is the creator's net after YouTube's cut, measured across all views**, including views with no ad. RPM also includes Premium, memberships, Supers and Super Thanks revenue. YouTube's long-form ad cut is cited as 45% (creator keeps 55%) — [AIR Media-Tech](https://air.io/en/air-data-findings/youtube-monetization-statistics-2026); [OutlierKit](https://outlierkit.com/resources/youtube-rpm-benchmarks/). The official long-form 55% term page was not fetched in this research.

### Inferences
- For scenario modelling, use RPM bands rather than CPM. A defensible base case for a global-English faceless channel is roughly $2–3 RPM (AIR all-niche median), with education/science-style explainers as the upside case at ~$5–10+. Finance should not be modelled at the "$15–65 CPM" headlines, because these are advertiser CPMs before YouTube's cut and before the ~50% of views that serve no ad.
- AIR's sample is MCN-managed channels of unknown geography, so its medians probably mix Western and emerging-market audiences. They should not be treated as India-audience RPMs (see Section 2).
- Formats with high monetized-playback rates do best on RPM: longer, advertiser-safe education content with mid-rolls. Faceless explainer formats (science, history, psychology, business case studies) map most closely onto AIR's "Education & Science" category.

### Gaps
- No sample-based RPM data found specifically for **history/documentary, psychology, travel, luxury, "facts" or AI-tools** niches. AIR's buckets don't split these out, and the only published ranges are undisclosed estimates.
- vidIQ, TubeBuddy and Social Blade do not publish verified RPMs. Social Blade's earnings ranges are known to be modelled estimates, but its disclaimer page was not fetched here.
- No 2025–26 Influencer Marketing Hub niche RPM table was verified.

---

## 2. YouTube RPM/CPM by audience country, and Hindi vs English for Indian viewers

### Takeaway
Audience country dominates earnings. AIR's June 2025 study (3,000+ channels) puts advertiser CPM at **$14.67 for the US and $13.30 for Australia versus $0.74 for India**, a roughly 20x gap. For Shorts, AIR's undisclosed-method figures put US RPM at **$0.328 vs India at $0.008** (~40x). No verified Indian-creator disclosure of Hindi vs English RPM was found. All Hindi-vs-English RPM figures in circulation are SEO-blog estimates claiming English earns ~2–3x Hindi.

### Cited Findings
- **[DATASET] CPM by country (advertiser rates before YouTube's share; June 2025 study of 3,000+ channels):** US **$14.67**, Australia **$13.30**, Switzerland $12.98, **India $0.74**, Pakistan $0.53, Bangladesh $0.53. No UK or Canada figure was given — [AIR Media-Tech, YouTube Monetization Statistics 2026 (updated 1 Oct 2026)](https://air.io/en/air-data-findings/youtube-monetization-statistics-2026)
- **[EST] Shorts RPM by country:** USA **$0.328**, UK $0.166, Brazil $0.045, Philippines $0.023, **India $0.008** per 1,000 views. AIR also says "Shorts are still floating around $0.01 to $0.30 in most countries." No sample or method is disclosed — [AIR Media-Tech, Shorts RPM article (last updated 12 Aug 2025)](https://air.io/en/monetization/is-shorts-monetization-worth-the-effort-for-small-and-mid-sized-channels)
- **[EST] Country long-form RPM ranges from a vendor guide:** Australia $8–13.50, US $7.50–12, Germany $6–10.50, India "under $1." Another guide says India and the Philippines "often have RPMs below $1.50 for the same content." No methodology is disclosed — [Fluxnote, RPM by country](https://fluxnote.io/guides/youtube-rpm-by-country); [AIR 1M views article](https://air.io/en/monetization/how-much-does-youtube-pay-for-1-million-views)
- **[EST, LOW RELIABILITY] India ₹ RPM estimates from SEO/creator-tool blogs.** None of these pages disclose a sample, and the figure-to-page attribution comes from search snippets. A full fetch of the Fluxnote India-niche page returned only an index with no numbers. Figures in circulation:
  - ₹10–40 RPM for entertainment, ₹80–250 for finance
  - "General Hindi content" at INR 40–80 RPM, with finance-targeted content at INR 200–500
  - Hindi tech at ₹20–35
  - Claims that English content from Indian creators earns "2–3x" or "2–4x" the RPM of Hindi content; another source says only "20–40% more"
  - A Hindi-finance example of INR 1–3 lakh per 1M views vs INR 4–8 lakh for English finance aimed at NRIs (illustrative, not reported)
  - Sources: [upgrowth.in](https://upgrowth.in/youtube-cpm-overview-highest-paying-niches/); [Fluxnote India RPM](https://fluxnote.io/guides/youtube-rpm-india-2026); [Fluxnote India tech](https://fluxnote.io/guides/youtube-rpm-india-tech-niche-2026); [Bosswallah](https://bosswallah.com/blog/creator-hub/youtube-channel-earnings-the-hidden-truth-behind-creator-income-in-2025); [vidIQ Hinglish India guide (2026)](https://vidiq.com/blog/post/Youtube-par-paise-kaise-milte-hain-india-guide)
- **[EST] Unverified creator anecdote:** an unnamed Indian creator who pivoted from lifestyle to personal finance saw CPM "jump from roughly $3 to $29." There is no name and no Studio evidence — surfaced via [upgrowth.in](https://upgrowth.in/youtube-cpm-india-guide-2026/) search results. Treat this as unusable.
- **[EST] Counter-claim on reach:** one blog claims well-produced Hindi tech content reaches "3–5x the audience" of English tech content in India, so total revenue can favour Hindi even when RPM favours English. This is unverified — [upgrowth.in](https://upgrowth.in/youtube-cpm-in-india-complete-guide/)
- **[OFFICIAL] Indian creators' content is consumed abroad.** YouTube CEO Neal Mohan said content from Indian channels was watched for **45 billion hours by viewers outside India** in the prior year. Coverage differs on whether this means 2024 or 2023. Speech at WAVES, Mumbai, 1 May 2025 — [YouTube Official Blog](https://blog.youtube/news-and-events/neal-mohan-creator-economy-waves-2025/); [Tubefilter](https://www.tubefilter.com/?p=186130)

### Inferences
- The key variable is **viewer geography, not language per se**. An English-language channel watched mostly by Indians will earn India-level CPMs, while English content that pulls US/UK/Canada/Australia viewers can earn ~10–20x more per view (AIR CPM ratio of ~20x for US vs India).
- **Illustrative arithmetic.** Assumptions: ~₹85–90/USD, an assumption not sourced here, and RPMs taken from the estimates above. ₹10 lakh/month is about $11–12K/month.
  - At an India-audience long-form RPM of ~$0.30–0.80, that target needs on the order of **15–40M long-form views/month**.
  - At a US-heavy education RPM of ~$5–10, it needs roughly **1.1–2.4M views/month**.
  - At India Shorts RPM of $0.008, ad revenue alone would need over 1 billion Shorts views/month, which is not viable.
- Hindi/Hinglish channels compete in a larger domestic pool (Section 7) but monetize at India CPMs. English-global channels compete in a crowded global pool but monetize at Tier-1 CPMs. The strategist should build separate scenarios for India-audience and Tier-1-audience view mixes, not separate scenarios by language.

### Gaps
- **No verified Indian creator disclosure** of YouTube Studio RPM (₹ per 1,000 views) comparing Hindi vs English content was found. All Hindi/English RPM ratios above are unverified blog estimates.
- No reliable 2025–26 UK or Canada long-form RPM/CPM figure was found. The only Canada number surfaced was a 2024 CPM in a travel blog, which was not used.
- AIR's country CPM table is advertiser CPM and is not broken out by niche or language.

---

## 3. YouTube Shorts revenue sharing

### Takeaway
Shorts revenue is pooled. Shorts Feed ad revenue in each country forms a Creator Pool (less music costs), which is split by each creator's share of engaged views, and creators keep **45%**. Shorts pay **3–14% of long-form RPM** in nearly every niche. In India the reported Shorts RPM is ~$0.008–0.02. **From 1 Feb 2027, a channel needs 10M qualified Shorts views in the last 90 days to earn from the Shorts pool at all.**

### Cited Findings
- **[OFFICIAL] How the pool works.** Ad revenue "viewed between videos in the Shorts Feed" is pooled monthly. Shorts with no music send all associated revenue to the Creator Pool. With one track, half goes to the pool; with two tracks, one third. Creators receive a share of each country's pool in proportion to their share of engaged views from monetizing creators, and keep **45%** of their allocation "regardless if music was used or not." YouTube's worked example: $100,000 in pooled revenue gives a $90,000 Creator Pool; a creator with 1% of views is allocated $900 and receives $405 — [YouTube Help, YouTube Shorts monetization policies](https://support.google.com/youtube/answer/12504220)
- **[OFFICIAL] Ineligible views** include "non-original Shorts, such as unedited clips or compilations with no original content added," artificial views, and views of Shorts that conflict with advertiser-friendly guidelines. Creators must accept the Shorts Monetization Module, and views before acceptance don't count — [YouTube Help](https://support.google.com/youtube/answer/12504220)
- **[OFFICIAL] Dated changes on the same page:**
  - "Starting February 1, 2027," creators need **at least 10 million qualified Shorts views in the last 90 days** to earn Shorts Feed revenue.
  - From the same date, ads targeted at groups of five or fewer channels can earn direct revenue, with creators keeping 45% of net.
  - Creators also receive 45% of net YouTube Premium (including Premium Lite) revenue allocated for Shorts.
  - Source: [YouTube Help](https://support.google.com/youtube/answer/12504220)
- **[MEDIA] Existing partners are grandfathered** for YPP entry but must keep 10M Shorts views per rolling 90 days to keep receiving Shorts Feed revenue — [Influencer Marketing Hub](https://influencermarketinghub.com/youtube-raising-monetization-expanding-how-creators-can-earn/); [ppc.land](https://ppc.land/youtube-cuts-shorts-pay-for-channels-under-10m-views-from-february-2027/)
- **[OFFICIAL/MEDIA] View counting changed on 31 March 2025.** A Shorts "view" now counts every time a Short starts or replays. The old metric was renamed **"engaged views"** and still governs YPP eligibility and Shorts revenue sharing. Announced 26 Mar 2025 — [TechCrunch](https://techcrunch.com/2025/03/26/youtube-is-changing-how-youtube-shorts-views-are-counted); [Digital Music News](https://www.digitalmusicnews.com/2025/03/27/how-does-youtube-shorts-count-views-2025/)
- **[OFFICIAL] Shorts Feed watch hours do not count** toward the 4,000-hour YPP threshold — [YouTube Help, YPP overview](https://support.google.com/youtube/answer/72851)
- **[DATASET] Shorts vs long-form** (274 channels, 3,044 channel-months, 12 months):
  - Shorts paid **3–14% of long-form RPM** in almost every niche.
  - Shorts RPM ranged from **$0.02 to $1.48** per 1,000 views depending on niche.
  - Most channels needed **11,000–34,000 Shorts views to match 1,000 long-form views**.
  - For most channels, Shorts were **<2% of total revenue**.
  - Source: [AIR Media-Tech (updated 1 Oct 2026)](https://air.io/en/air-data-findings/youtube-monetization-statistics-2026)
- **[EST] India Shorts RPM estimates:**
  - $0.008 per 1,000 (AIR, Aug 2025; no method) — [AIR](https://air.io/en/monetization/is-shorts-monetization-worth-the-effort-for-small-and-mid-sized-channels)
  - $0.008 for an India-dominated audience — [Dynamoi](https://dynamoi.com/learn/youtube-music-promotion/youtube-shorts-music-monetization-statistics.html.md)
  - $0.01–0.02 — [Fluxnote](https://fluxnote.io/guides/youtube-shorts-rpm-india-2026)
  - $0.02–0.10, i.e. "Rs 3,000–12,000 per 1M Shorts views" (blog estimate) — [upgrowth.in](https://upgrowth.in/youtube-monetization-2026/)
  - Physics Wallah's guide says YouTube publishes no fixed Shorts payout — [PW](https://www.pw.live/earners/exams/youtube-shorts-monetization-india-requirements-earnings)

### Inferences
- For an India-audience faceless brand, **Shorts ad revenue is close to zero** (on the order of ₹700–1,700 per million views at $0.008–0.02 RPM). Shorts should be modelled as a funnel to long-form, Instagram and sponsorships, not as a revenue line.
- The Feb 2027 rule adds an **all-or-nothing cliff**: a channel that falls below 10M Shorts views per 90 days gets no Shorts pool revenue. Small, new channels launching in 2027 effectively earn nothing from Shorts until they reach scale.
- Music use doesn't reduce a creator's allocation directly, but it does shrink the overall pool. Using original or AI-generated non-music audio keeps the pool larger. Ownership of AI music must be checked against the "altered or synthetic" rules (Section 5).

### Gaps
- YouTube does not publish country-level Shorts pool sizes, and there are no official Shorts RPM figures by country.
- No verified Indian creator Studio screenshot of Shorts RPM was found.

---

## 4. YouTube Partner Program eligibility and fan-funding revenue shares

### Takeaway
Today, the ad-revenue tier requires 1,000 subscribers plus 4,000 watch hours in 12 months or 10M Shorts views in 90 days. A lower fan-funding/Shopping tier at 500 subscribers **is available in India**. From **1 Feb 2027**, new applicants need **8,000 watch hours or 20M Shorts views**. Fan-funding features (memberships, Super Chat/Stickers/Thanks) are widely reported to pay creators **70% net**, but this was not verified on an official page.

### Cited Findings
- **[OFFICIAL] Current ad-revenue YPP thresholds** (either one):
  - "1,000 subscribers with 4,000 qualified watch hours in the last 12 months," or
  - "1,000 subscribers with 10 million qualified Shorts views in the last 90 days."
  - Meeting a threshold does not guarantee acceptance: there is a channel review, and the channel must have no active Community Guidelines strikes.
  - Channels may lose monetization after 6+ months without uploads or Posts-tab activity.
  - Source: [YouTube Help, YPP overview & eligibility](https://support.google.com/youtube/answer/72851)
- **[OFFICIAL] Expanded YPP (fan funding + Shopping):** 500 subscribers and 3 valid public uploads in the last 90 days, plus either 3,000 qualified watch hours in 12 months or 3M qualified Shorts views in 90 days. **India is on the list** of countries where it is available — [YouTube Help, Overview of the expanded YPP](https://support.google.com/youtube/answer/13429240)
- **[MEDIA] 2027 change:** from **1 Feb 2027**, new applicants need 1,000 subscribers plus **8,000 qualified watch hours (365 days) or 20M qualified Shorts views (90 days)**.
  - Existing partners are grandfathered.
  - The 500-subscriber fan-funding tier is unchanged.
  - Reportedly announced ~10 Aug 2026. YouTube cited 200B+ daily Shorts views and 1B+ daily hours of TV watch time as context.
  - Sources: [Influencer Marketing Hub](https://influencermarketinghub.com/youtube-raising-monetization-expanding-how-creators-can-earn/); [The Next Web](https://thenextweb.com/news/youtube-partner-program-doubles-entry-requirements-2027); [Relevant Audience](https://www.relevantaudience.com/youtube/youtube-partner-program-thresholds-double-february-2027/); [Net Influencer](https://www.netinfluencer.com/youtube-raises-bar-for-new-creators-to-join-partner-program-tightens-shorts-payout-threshold/); [vidIQ](https://vidiq.com/blog/post/youtube-partner-program-changes-2027/)
  - YouTube's official Shorts page independently confirms the Feb 1, 2027 Shorts-revenue 10M-view rule — [YouTube Help](https://support.google.com/youtube/answer/12504220)
  - The official YPP page fetched on 2026-11-09 did not yet show the 8,000-hour figure.
- **[MEDIA] vidIQ reports a 90-day window** for channels that fall below requirements to restore active status: 1,000 watch hours in 365 days or 1M Shorts views in 90 days — [vidIQ](https://vidiq.com/blog/post/youtube-partner-program-changes-2027/)
- **[EST] Fan-funding shares:** memberships, Super Chat, Super Stickers and Super Thanks share a **70/30 split** under the Commerce Product Module, calculated **after local taxes and app-store fees**. Sources conflict on whether payment-processing fees come out of YouTube's 30%. Fan-funding features need the creator to be 18+ — [Influencer Marketing Hub](https://influencermarketinghub.com/youtube-memberships-supers/); [AIR glossary](https://air.io/en/youtube-glossary/what-are-youtube-channel-memberships)
- **[OFFICIAL] India payouts context:** YouTube paid "more than INR 21,000 Crores to creators, artists, and media companies across India in the last 3 years" (~$2.5B) and committed "over INR 850 Crores" over the next two years.
  - Over 100M Indian channels uploaded content in the prior year.
  - 15,000+ Indian channels have more than 1M subscribers.
  - Neal Mohan at WAVES, Mumbai, 1 May 2025.
  - Sources: [YouTube Official Blog](https://blog.youtube/news-and-events/neal-mohan-creator-economy-waves-2025/); [Google India Blog](https://blog.google/intl/en-in/products/platforms/youtubes-india-bet-inr-21000-crore-paid-out-to-indian-creators-commits-inr-850-crores-to-power-indias-creator-nation/); [Business Standard (1 May 2025)](https://www.business-standard.com/entertainment/youtube-paid-21-000-crore-to-indian-creators-over-the-last-three-years-125050100859_1.html)

### Inferences
- **Timing matters.** A new channel that reaches 1,000 subscribers and 4,000 hours **before 1 Feb 2027 (~12 weeks from today)** gets in under the old bar. After that it needs 8,000 hours, roughly double the time-to-monetization for long-form. This argues for prioritising watch-time-heavy long-form early.
- ₹21,000 crore over 3 years averages about ₹7,000 crore/year across all Indian partners, including media companies and music labels. This total is not a per-creator benchmark.
- Fan-funding (memberships) works poorly for faceless, persona-less brands. It is a secondary lever at best.

### Gaps
- The official YouTube page stating the 55% long-form and 70% fan-funding shares (the YPP terms / Commerce Product Module) was not fetched. Treat 70% as reported, not verified.
- No official YouTube Help text for the 8,000-hour/20M rule was retrieved. It is confirmed by multiple outlets plus the official Shorts page's 10M rule.

---

## 5. YouTube "inauthentic content", reused content, AI disclosure, and 2025–26 enforcement against AI slop and faceless channels

### Takeaway
On **15 July 2025** YouTube renamed "repetitious content" to **"inauthentic content"**, explicitly listing "AI-generated content made with generic or unoriginal templates giving the impression of mass production" as non-monetizable. Enforcement is **channel-level**. Enforcement in 2026 has been real:
- 16 large AI-slop channels (35M subs) were removed in January 2026.
- A Google ML system reportedly terminated ~130,000 spam channels in six months.
- Neal Mohan named reducing AI slop a 2026 priority.

Disclosed, labelled AI use is **not** penalised in itself. Faceless creators report collateral demonetization.

### Cited Findings
- **[OFFICIAL] YouTube channel monetization policies** (dated notice 15 Jul 2025; the section heading still reads "Generic or Repetitive Content"). Verbatim:
  - "channels where content feels interchangeable from video to video are not allowed to monetize."
  - "your channel shouldn't have content that appears to be produced using a template or where each video doesn't deliver creative, educational, or other value to the viewer."
  - Not allowed:
    - "Image slideshows, templated storylines, or scrolling text with minimal or no narrative, commentary, or educational value"
    - "AI-generated content made with generic or unoriginal templates giving the impression of mass production without adding the creator's original, authentic insights or perspective"
    - "Videos where characters are put in the same situation over and over again with the same outcome"
  - Allowed: "Same intro and outro for your videos, but the bulk of your content is different"; a series with recurring characters; reviews where "each video has a distinct storyline, focus, or concept."
  - Source: [YouTube Help, YouTube channel monetization policies](https://support.google.com/youtube/answer/1311392)
- **[OFFICIAL] Reused content (same page):**
  - "Our reused content policy applies to your channel as a whole… if we cannot clearly tell that you made the content, monetization may be removed from your entire channel."
  - "This policy applies even if you have permission from the original creator."
  - It is "separate from YouTube's Copyright enforcement… not based on copyright, permission, or fair use."
  - Not allowed: "Content that exclusively features readings of other materials you did not originally create, like text from websites or news feeds"; "Short videos you compiled from other social media websites"; "Clips of moments from your favorite show edited together with little or no narrative."
  - Allowed: critical reviews with clips, rewritten dialogue/voiceover, "Edited footage from other creators where you add a storyline and commentary."
  - Reviewers check videos, channel description, titles and descriptions.
  - Source: [YouTube Help](https://support.google.com/youtube/answer/1311392)
- **[MEDIA] YouTube framed the July 2025 change as a minor update.** It renamed and clarified an existing policy and kept the same enforcement criteria. Examples YouTube cited included narrated-story channels with only superficial differences between videos, and slideshow channels with identical narration — [Social Samosa](https://www.socialsamosa.com/news-2/youtube-clarifies-monetisation-policy-targeting-inauthentic-content-9493155); [Gulf News](https://gulfnews.com/technology/youtube-updates-monetisation-policies-ai-and-repetitive-content-ban-begins-july-15-1.500192660); [Search Engine Journal](https://www.searchenginejournal.com/youtube-targets-mass-produced-content-in-monetization-update/550337/)
- **[OFFICIAL] Altered or synthetic content disclosure.**
  - Creators must disclose realistic content that is AI-generated or meaningfully altered when it:
    - "Makes a real person appear to say or do something they didn't do"
    - "Alters footage of a real event or place"
    - "Generates a realistic scene that didn't actually occur"
    - "Creates music that's the main focus of the video"
  - No disclosure is needed for:
    - Clearly unrealistic content
    - "Production assistance, like using generative AI tools to create or improve a video outline, script," plus thumbnails, titles and infographics
    - Beauty filters and colour fixes
    - "Idea generation"
  - "Disclosing AI content alone won't limit a video's audience or impact its eligibility to earn money."
  - "Creators who consistently choose not to disclose… may be subject to manual application of a label, or penalties," including removal or YPP suspension.
  - Source: [YouTube Help, Disclosing use of altered or synthetic content](https://support.google.com/youtube/answer/14328491)
- **[MEDIA] Neal Mohan's 2026 annual letter (Jan 2026)** named managing low-quality "AI slop" as a priority. It said **over 1M channels used YouTube's AI creation tools daily in December 2025**, and warned that "It's becoming harder to detect what's real and what's AI-generated" — [Variety Australia](https://au.variety.com/2026/digital/news/youtube-channels-using-ai-tools-reduce-slop-neal-mohan-letter-32190/); [eWeek](https://www.eweek.com/news/youtube-ai-slop-crackdown-creators/)
- **[MEDIA] January 2026 terminations.** YouTube acted against **16 AI-slop channels with ~35M combined subscribers and 4.7B lifetime views**, estimated to earn ~$10M/year. Sources differ on how many were terminated outright versus wiped of content. The action was taken under spam/inauthentic-content rules. The list came from Kapwing's study of top slop channels — [The Next Web (15 Jun 2026)](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage); [inkl](https://www.inkl.com/news/is-youtube-finally-cracking-down-on-ai-16-channels-with-35-million-subs-just-got-wiped-out)
- **[MEDIA] December 2025:** fake-AI-movie-trailer channels Screen Culture and KH Studio were reportedly terminated — [Slashdot (18 Dec 2025)](https://tech.slashdot.org/story/25/12/18/1941231/)
- **[MEDIA, reporting a Google research paper] Bulk enforcement:** a Google ML system ("S-CTS") that targets coordinated spam networks reportedly terminated **~130,000 channels in ~50,000 clusters over six months** — [Fstoppers](https://fstoppers.com/artificial-intelligence/how-google-machine-terminated-130000-ai-slop-youtube-channels-six-months-903645); [Outlook Respawn](https://respawn.outlookindia.com/gaming/gaming-news/google-ai-spam-system-terminated-130k-channels-in-six-months)
- **[MEDIA] Other reported 2026 signals:**
  - In **March 2026** YouTube began testing a viewer pop-up asking how much a video resembles "AI slop" on a 5-point scale.
  - YouTube moved toward **automatic AI labelling** using C2PA metadata and SynthID, with permanent labels for content made with its own tools (Veo).
  - Channel-level patterns across recent uploads can demonetize a whole channel. The "last 30 uploads" figure is a TNW claim, unverified.
  - A Hollywood Reporter quote via TNW: a 1.7M-subscriber creator said faceless creators doing similar content are "most of them" getting demonetized. Some faceless operators reportedly hire cheap on-camera hosts via Fiverr/Upwork.
  - Source: [The Next Web (15 Jun 2026)](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage)
- **[MEDIA] Marketers broadly welcome the crackdown, while creators are concerned** — [Digiday](https://digiday.com/media/youtubes-ai-slop-crackdown-has-creators-concerned-marketers-cheering)
- **[MEDIA] Kapwing study (Nov 2025)**, cited secondhand: 278 AI-slop channels with ~63B views. Of the first 500 videos recommended to a new account, ~21% were classified as AI slop — [OutlierKit](https://outlierkit.com/resources/youtube-ai-slop-crackdown-2026/); [The Next Web](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage)

### Inferences
- The policy targets **templated, interchangeable, low-value output**, not faceless or AI-assisted production as such. The strongest defences are:
  - Materially varied topics
  - Original scripting and a clear point of view or analysis
  - A distinctive narrator voice/persona
  - Visible editorial value: research, data, original graphics
  - Correct use of the synthetic-content toggle whenever realistic AI visuals depict real people or events
- Because enforcement is channel-wide, one templated sub-series (e.g., mass "facts" Shorts) can put the whole channel's long-form monetization at risk. Keep any experimental or high-volume formats on a separate channel.
- AI voice narration over stock or AI visuals is not banned. "Content that exclusively features readings of other materials you did not originally create" is non-monetizable, so scripts must be original, not rewritten articles or news feeds.

### Gaps
- No official YouTube statement quantifying faceless-channel demonetizations was found. Collateral-damage claims are anecdotal.
- The Google S-CTS paper itself was not fetched, so the figures are secondhand.
- YouTube has not officially confirmed that its algorithm "favours on-camera hosts." This is commentary (TNW).

---

## 6. Instagram monetization in India, originality rules, Edits and Trial Reels

### Takeaway
For an India-based creator, Instagram's direct payouts are thin. **Gifts** have been available in India since **May 2023**. **Subscriptions** status in India is unclear: it was tested in 2022, India was not in the July 2023 expansion, and some 2026 third-party guides list India. No evidence was found that **Reels ad revenue share or Reels Play bonuses** are generally available in India. The realistic Instagram revenue line for India is brand deals and affiliate income. Meta extended its **originality** rules on **30 April 2026**: accounts that mostly repost unoriginal photos/carousels/Reels lose recommendation eligibility.

### Cited Findings
- **[MEDIA] Gifts launched in India in 2023.** Fans buy "Stars" in-app and send them on Reels — [Telangana Today](https://telanganatoday.com/instagram-introduces-gifts-new-editing-features-on-reels-in-india); [ThePrint](https://theprint.in/tech/meta-adds-new-tools-to-help-content-creators-make-money-on-instagram/1194392)
- **[EST] Thresholds and country lists (third-party guide citing the Instagram Help Centre, ~Oct 2026):**
  - Gifts require **500 followers** and pay **US$0.01 per Star**.
  - Subscriptions require a professional account with **10,000+ followers**, age 18+.
  - The guide says Subscriptions and Gifts are each listed for 49 countries, including India.
  - Source: [Lilach Bullock](https://www.lilachbullock.com/instagram-creator-monetization-by-the-numbers/). Not verified against Meta's own pages; other blogs disagree.
- **[MEDIA] Subscriptions history:**
  - Tested in India in early 2022, with a teased price point of Rs 89/month — [Editorji (2022)](https://www.editorji.com/story/instagram-begins-testing-subscription-features-in-india-1643019632330); [TechRadar India](https://techradar.com/in/news/instagram-teases-subscription-model-at-rs89-per-month) **[DATED]**
  - The July 2023 expansion covered Australia, Brazil, Canada, France, Germany, Italy, Japan, Mexico, Spain and the UK. **India was not listed** — [Telangana Today (25 Jul 2023)](https://telanganatoday.com/instagram-subscriptions-expanding-to-more-countries) **[DATED]**
- **[EST] Bonuses are invite-only**, so whether they are available by country isn't visible publicly — [Lilach Bullock](https://www.lilachbullock.com/instagram-creator-monetization-by-the-numbers/)
- **[OFFICIAL] Originality, Instagram Creators blog, 30 Apr 2026:**
  - Accounts posting unoriginal photo or carousel content "will no longer be shown in places where we suggest content." This extends the Reels originality protections introduced in 2024.
  - Original content is content you created yourself or that reflects your unique perspective. Heavily edited third-party content can qualify if it adds meaningful value (unique text, creative graphics with new information, Remix).
  - Recommendation eligibility can be restored if a substantial share of recent posts is original over a **30-day** period. Appeals go through **Account Status**.
  - Source: [Instagram Creators blog](https://creators.instagram.com/blog/rewarding-original-creators-on-instagram)
- **[MEDIA] Coverage of the April 2026 change:**
  - Accounts that "primarily share content they didn't create, or haven't meaningfully transformed" won't be recommended to non-followers. Distribution to followers is unchanged.
  - Instagram says ~75% of US recommendations now come from original posts.
  - Watermarks, minor crops or basic reposts are unlikely to count as original. Mosseri said aggregators are "an important part of the ecosystem" but must adapt by adding commentary or voiceover, or using repost/collab tools.
  - Sources: [Tubefilter (30 Apr 2026)](https://tubefilter.com/2026/04/30/instagram-removes-algorithm-recommendations-repost-content-aggregator); [PetaPixel (30 Apr 2026)](https://petapixel.com/2026/04/30/new-instagram-policies-target-reposted-content/); [exchange4media](https://www.exchange4media.com/influence-zone-news/push-for-original-content-signals-bigger-reset-in-creator-economy-154828.html)
- **[MEDIA, DATED] The original 2022 ranking change:** Mosseri announced on 20 Apr 2022 that Instagram would favour original content and down-rank aggregators. He conceded "We build classifiers to predict how likely something is to be original, but that's not knowing" — [Tubefilter (21 Apr 2022)](https://www.tubefilter.com/2022/04/21/instagram-adam-mosseri-algorithm-change-original-content/); [Engadget](https://www.engadget.com/instagrams-algorithm-overhaul-will-reward-original-content-and-penalize-aggregators-130018977.html)
- **[MEDIA] Edits app:** Instagram's standalone, free video editor (a CapCut rival) launched **22–23 April 2025** on iOS/Android after a January 2025 announcement. Features include green screen, cutouts, AI animation of stills, watermark-free export, and 10-minute in-app capture. Mosseri said it's "more for creators than casual video makers" — [PetaPixel (22 Apr 2025)](https://petapixel.com/2025/04/22/instagrams-capcut-competitor-edits-is-now-available/); [Business Today (23 Apr 2025)](https://www.businesstoday.in/technology/news/story/instagram-launches-edits-app-promises-more-ai-tools-and-creator-focused-features-473253-2025-04-23)
- **[MEDIA] Trial Reels:** launched **Dec 2024** after testing from May 2024. Reels are shown to non-followers first and kept off the grid, with insights within ~24h and an option to auto-publish winners. Access later widened to public accounts with 1,000+ followers (mid-2025) — [PetaPixel (13 Dec 2024)](https://petapixel.com/2024/12/13/instagram-launches-trial-reels-so-you-can-test-content-with-non-followers); [Social Samosa](https://www.socialsamosa.com/news-2/instagram-introduces-wider-access-trial-reels-9493132); [BetaNews (14 Jul 2025)](https://betanews.com/2025/07/14/instagram-opens-up-trial-reels-feature-to-more-creators/)
- **[MEDIA] Instagram dominates India ad inventory.** It took **65% of India's digital ad impressions in 2025**, versus 14% for Facebook and **8% for YouTube** (TAM AdEx). This is an impressions share, not spend — [exchange4media](https://www.exchange4media.com/digital-news/instagram-accounts-for-65-of-indias-digital-ad-impressions-in-2025-tam-adex-152603.html)

### Inferences
- Instagram in India should be modelled as a **distribution and brand-deal asset**, not a platform payout. Gifts are small, tip-like income. Meta's 65% share of ad impressions shows that brands spend on Instagram, which is why sponsorships, not platform revenue share, are the monetisation route there.
- A faceless Instagram page must be built on **original creation**: original scripts, voiceover, custom graphics. Repurposed or aggregated clips now cost reach to non-followers. Cross-posting your own YouTube content is original, but reposting others' content is not.
- Trial Reels are a low-risk way to A/B test hooks, language (Hindi vs English vs Hinglish) and formats with non-followers before committing.

### Gaps
- **Could not verify on an official Meta page** whether Instagram Subscriptions is live in India as of Nov 2026, or whether any Reels ads revenue share or bonus programme is open to Indian creators. The Instagram Help Centre country lists were not retrieved.
- No reliable data on typical Gifts earnings per view in India.

---

## 7. Audience-market sizing: YouTube/Instagram users in India, Hindi vs English consumption, purchasing power

### Takeaway
India is YouTube's largest audience, at roughly **500M+ ad-reachable users** (518M per a Statista/DataReportal series, April 2026), versus ~250M in the US. Instagram reaches ~480M. Hindi accounts for **~40–45% of total mobile content consumption** (Nielsen, March 2025). The only YouTube-specific language split found is an older Google survey: **54% prefer Hindi vs 16% English**. Monetizable purchasing power is concentrated in a **~140M-person "India 1" consuming class**.

### Cited Findings
- **[EST, based on DataReportal/Kepios] YouTube ad audience in India:** **518M as of April 2026**, the largest of any platform in India. Other 2026 roundups cite ~500M, and an earlier DataReportal-based figure was **491M vs the US at 253M** — [Statista](https://www.statista.com/statistics/280685/number-of-monthly-unique-youtube-users/); [DataReportal Digital 2026 India](https://datareportal.com/reports/digital-2026-india) (the page did not render; figures are via secondary roundups); [Business Today (4 Oct 2026)](https://www.businesstoday.in/technology/news/story/digital-surge-china-india-top-2026-social-media-rankings-which-platforms-rule-559387-2026-10-04)
- **[EST] Instagram ad reach in India:** ~**481M** (+22.9% YoY), second behind YouTube. Gender split reported as Instagram ~70% male, YouTube ~61% male. These figures are from secondary roundups and don't sum cleanly — [GrabOn](https://www.grabon.in/indulge/tech/social-media-statistics/); [WsCube Tech](https://www.wscubetech.com/blog/social-media-platforms/)
- **[MEDIA, Nielsen data] Hindi share:** Nielsen's Mobile Audience Measurement (March 2025) puts **Hindi at 40–45% of total consumption**. Individual regional languages are each ~8–10%. This covers all mobile consumption, not YouTube alone — [Mint (June 2025), via Magzter](https://www.magzter.com/stories/newspaper/Mint-Hyderabad/REGIONAL-CONTENT-GAINS-GROUND-ON-OTT-EVEN-AS-HINDI-LEADS)
- **[OFFICIAL survey, DATED: likely pre-2024] Google survey of Indian online video viewers:** 54% preferred Hindi videos, 16% English, 7% Telugu, 6% Kannada, 5% Tamil, 3% Bengali — [tvnews4u](https://www.tvnews4u.in/?p=2256963)
- **[OFFICIAL] Scale of Indian creator supply:** 100M+ Indian channels uploaded in the prior year, and 15,000+ have over 1M subscribers (Neal Mohan, 1 May 2025) — [YouTube Official Blog](https://blog.youtube/news-and-events/neal-mohan-creator-economy-waves-2025/)
- **[MEDIA, citing Blume Ventures Indus Valley Annual Report 2025 (Feb 2025)] Consuming class:**
  - "India 1" is ~**140M people (~10% of population), ~30M households**, described as having annual incomes above ~$14,000. It is backed by an "aspirant" segment.
  - ~**1 billion Indians have little or no discretionary spend**.
  - Per-capita consumption was $1,493 in 2023.
  - The consuming class is "deepening, not widening."
  - Sources: [Business Standard (28 Feb 2025)](https://www.business-standard.com/india-news/india-wealth-gap-consumption-study-2025-blume-125022800468_1.html); [The News Minute](https://www.thenewsminute.com/news/indias-main-consuming-class-is-10-of-population-rest-have-no-income-to-spend); [Scroll](https://scroll.in/latest/1079648/scroll_in)

### Inferences
- **Hindi/Hinglish addresses the largest reachable Indian pool:** a plurality of consumption, and 3x+ the English preference in Google's older survey. **English-India targets the smaller but richer India-1 segment**, which is more valuable to sponsors in finance, tech, D2C and edtech, even though AdSense CPMs are still India-level. **English-global targets Tier-1 CPMs** (Section 2) but faces far more competition.
- **Hinglish** (Hindi speech, English terms and on-screen text) may capture both Hindi-belt reach and urban India-1 viewers. This is an inference; no direct data on Hinglish audience size was found.

### Gaps
- **No 2025–26 YouTube-specific breakdown** of Indian watch time by language (Hindi vs English) was found from Google/YouTube, KPMG or FICCI-EY.
- No source directly links English-content viewership in India to household income. The purchasing-power profile above is inferred from Blume's consuming-class data.
- DataReportal's India 2026 page could not be rendered, so its headline figures are via secondary roundups.

---

## 8. India digital advertising market and YouTube's share

### Takeaway
India's ad market is about **₹1.5–2.0 trillion** (definitions differ by source), and digital is **63–68%** of it. FICCI-EY puts 2025 digital ads at **₹947B (+26%)**. WPP Media forecasts total 2026 ad revenue at **₹2.0T (+8.8%)**, with digital at **68.1%**. Dentsu-e4m puts **online video at 28%** of digital spend (2025), rising to 29% in 2026. No public source breaks out YouTube's own India ad revenue.

### Cited Findings
- **[OFFICIAL press release] FICCI-EY M&E Report 2026 (released 24 Mar 2026; 2025 data):**
  - M&E sector **₹2.78T (+9%)**. Digital media is the largest segment, crossing ₹1T.
  - Digital advertising **₹947B (+26%)**, **63% of ad revenue**.
  - Total advertising ₹1.5T (+13–13.5%), 0.41% of GDP.
  - SME/long-tail advertisers contributed ₹363B of digital ads from over 1M advertisers.
  - E-commerce/point-of-sale ads ₹220B (+50%).
  - Digital subscriptions ₹163B (+60%).
  - CTV ~40M units.
  - Forecast: ₹3.3T by 2028 (>7% CAGR).
  - The release does not mention YouTube, creator-economy size or regional-language numbers.
  - Source: [EY India press release](https://www.ey.com/en_in/newsroom/2026/03/india-s-media-and-entertainment-sector-grew-9-percent-to-inr-2-point-78-trillion-in-2025-driven-by-digital-and-live-experiences-ficci-ey-report); [News on AIR (24 Mar 2026)](https://www.newsonair.gov.in/indias-media-entertainment-sector-hits-%E2%82%B92-78-trillion-digital-media-crosses-%E2%82%B91-trillion-minister-ashish-shelar/)
- **[OFFICIAL agency forecast] WPP Media "This Year Next Year" India:**
  - February 2026 edition: 2026 ad revenue **₹2,01,891 crore (+9.7%)** — [WPP Media (19 Feb 2026)](https://www.wppmedia.com/news/wpp-media-india-tyny-report); [exchange4media](https://www.exchange4media.com/advertising-news/wpp-media-india-tyny-report-ad-growth-estimated-at-97-in-2026-152137.html)
  - June 2026 midyear revision: **$22.5B (₹2.0T), +8.8%**.
    - Digital (including digital extensions of traditional media) **68.1%** of the total.
    - "Social and other digital" ~₹73,800 crore (+13.2%).
    - Commerce-led ads +29% to $3.9B.
    - TV −6.8%.
    - Sources: [WPP Media (15 Jun 2026)](https://www.wppmedia.com/news/this-year-next-year-india-midyear-2026); [exchange4media](https://www.exchange4media.com/advertising-news/indias-ad-market-to-touch-rs-2-lakh-cr-in-2026-wpp-155485.html)
- **[OFFICIAL agency report] Dentsu-e4m Digital Advertising Report 2026 (Feb 2026):**
  - Digital ad spend crossed **₹71,000 crore**, seen reaching ₹98,000 crore by 2027.
  - In 2025, social media was **29% (~₹21,057 cr)** and online video **28% (~₹20,004 cr)** of digital spend.
  - Online video is projected to reach 29% by end-2026 and overtake social by 2027.
  - No YouTube-specific share is given.
  - Sources: [Social Samosa](https://www.socialsamosa.com/report/digital-becomes-indias-largest-ad-channel-dentsu-report-11067359); [exchange4media](https://www.exchange4media.com/digital-news/online-video-to-capture-29-share-of-digital-ad-spend-by-2026-dentsu-e4m-report-151569.html); [MediaNews4U (18 Feb 2026)](https://www.medianews4u.com/digital-ad-spends-cross-%E2%82%B971000-crore-seen-touching-%E2%82%B998000-crore-by-2027-dentsu-report/)
- **[MEDIA, TAM AdEx] Ad impressions in 2025:** Instagram 65%, Facebook 14%, YouTube 8% of India's digital ad impressions — [exchange4media](https://www.exchange4media.com/digital-news/instagram-accounts-for-65-of-indias-digital-ad-impressions-in-2025-tam-adex-152603.html)

### Inferences
- **Sources conflict on digital ad size** (FICCI-EY ₹94,700 cr for 2025 vs Dentsu ₹71,000+ cr) because their definitions differ: FICCI-EY includes e-commerce/retail media and SME long-tail. Pick one source per model and cite it consistently.
- Online video (~₹20,000 cr, which includes YouTube, OTT ads and other video) is a large and growing pool. India's low CPMs reflect huge inventory supply (500M+ users) relative to ad spend: ~₹1–2T of total ad spend over a very large audience.
- The fastest growth is in **commerce/retail-media and performance** ad formats. Those budgets are captured by Amazon, Flipkart and quick-commerce apps rather than creator AdSense, which favours **affiliate and commerce integrations** over pure AdSense for an Indian creator.

### Gaps
- **No public figure for YouTube/Google's India ad revenue or YouTube's share** of Indian digital ad spend was found. Google India's RoC filings were not researched.
- KPMG India M&E 2025/2026 report figures were not retrieved.

---

## 9. Tax and regulatory basics for an Indian YouTube/Instagram creator (GST, TDS, US withholding, ASCI, SEBI, MeitY AI-labelling rules)

### Takeaway
- **AdSense income** from Google's foreign entity is generally treated as a zero-rated export of services; creators file a GST LUT (Form RFD-11).
- **US-viewer earnings** carry US withholding: 15% under the India-US treaty with valid tax info, or up to 24% of *worldwide* YouTube earnings if no tax info is filed.
- **Brand deals** attract TDS (194J on fees, 194R on retained products over ₹20,000/year).
- **ASCI** requires disclosure labels and, for finance/health, upfront qualifications; stock/investment content requires SEBI registration.
- **SEBI's 2024–25 rules** bar regulated entities (brokers, AMCs, exchanges) from associating with unregistered finfluencers, which removes the richest finance sponsor pool for an unregistered channel.
- **India's IT Rules amendment** (effective 20 Feb 2026) mandates labelling of synthetic media.

### Cited Findings
- **[OFFICIAL] US withholding on YouTube earnings:**
  - With valid tax info, "tax withholding rates are between 0–30% on earnings you get from U.S. viewers."
  - Google's own example: "India and the U.S. have a tax treaty relationship that reduces the tax rate to 15%."
  - Without tax info, "Google may be required to deduct up to 24% of your total earnings worldwide."
  - "Only the portion of your earnings from viewers in the United States will be subject to tax withholding."
  - Source: [YouTube Help, US tax requirements for YouTube earnings](https://support.google.com/youtube/answer/10391362)
- **[EST, tax-advisory blogs] Indian-side treatment:**
  - US tax withheld is claimed as a foreign tax credit by filing **Form 67** with the ITR.
  - AdSense paid by a foreign Google entity is treated as **export of services (zero-rated)**. Creators file a **Letter of Undertaking (Form GST RFD-11)** and invoice Google without GST. Domestic supplies attract **18% GST** if registered.
  - Sources: [ClearTax](https://cleartax.in/s/gst-on-youtube-income); [BankBazaar](https://www.bankbazaar.com/tax/gst-on-youtube-income.html); [Jurishour](https://www.jurishour.in/columns/gst-income-google-adsense-youtube-blogging/)
- **[MEDIA/EST] Section 194R:** brands must deduct **10% TDS on non-cash benefits** (e.g., free products kept by the influencer) when the total exceeds **₹20,000 in a financial year**. Products returned after promotion are not covered — [Business Standard (23 Jun 2022)](https://www.business-standard.com/amp/article/pf/no-more-freebies-doctors-influencers-liable-to-10-tds-122062301240_1.html) **[DATED, but the law is in force]**; [Tax2Win](https://tax2win.in/guide/tds-free-gifts-social-media-influencers)
- **[EST] Section 194J:** cash fees for influencer/professional services carry **10% TDS**. RSM's rate chart lists the annual threshold rising from ₹30,000 to **₹50,000 effective 1 Apr 2025** (Budget 2025), though some blogs still cite ₹30,000 — [RSM India TDS rate chart](https://www.rsm.global/india/insights/tax-insights/tds-rate-chart)
- **[OFFICIAL] ASCI "Guidelines for Influencer Advertising in Digital Media"** (signed 17 Aug 2023; text extracted from ASCI's PDF):
  - **Material connection** includes "monetary or other compensation, free products with or without any conditions attached including those received unsolicited, discounts, gifts… media barters… or any family or employment relationship."
  - **Permitted labels:** Advertisement, Ad, Sponsored, Collaboration, Partnership, Employee, Free gift, Instagram "Paid Partnership" tag, Affiliate, and YouTube's "Includes Paid Promotion" tag. Labels must be in English or the ad's language, and "should not be buried in a group of hashtags or links."
  - **Video label duration:** at least 3 seconds for videos of 15 seconds or less; one third of the length for videos between 15 seconds and 2 minutes; for longer videos, "the entire duration of the section in which the promoted brand… [is] mentioned." Live streams must announce it at the start and end.
  - **Virtual influencers** ("fictional computer generated 'people' or avatars"): "must additionally disclose to consumers that they are not interacting with a real human being. This disclosure must be upfront and prominent."
  - **BFSI:** "In the area of BFSI related to stock or investments, they should be registered with SEBI and their SEBI registration number should be stated with their name & qualifications. For other financial advice… IRDAI insurance license, CA, CS etc."
  - **Health/nutrition:** medical degree, nurse, nutritionist, dietician, physiotherapist, psychologist, etc. Qualifications must be "Superimposed on the visuals prominently and upfront, or mentioned as the opening remark in videos."
  - Responsibility sits with both advertiser and influencer.
  - Source: [ASCI guidelines PDF (Aug 2023)](https://www.ascionline.in/wp-content/uploads/2023/08/GUIDELINES-FOR-INFLUENCER-ADVERTISING-IN-DIGITAL-MEDIA.pdf)
- **[OFFICIAL, not readable] Updated ASCI guidelines (April 2025):** a newer consolidated ASCI Influencer Guidelines PDF exists (file dated 8 Apr 2025), but it is image-based and its text could not be extracted — [ASCI (Apr 2025)](https://www.ascionline.in/social/wp-content/uploads/2025/04/ASCI-Influencer-Guidelines.pdf)
- **[OFFICIAL DRAFT] ASCI draft guidelines on labelling synthetically generated content in advertising (8 May 2026):** still a draft, not final — [ASCI draft PDF](https://www.ascionline.in/wp-content/uploads/2026/05/asci-ai-labelling-guidelines.pdf)
- **[EST, law-firm blog]** reports that 2026 ASCI updates require virtual/AI influencer posts to carry both an AI disclosure and a paid-content disclosure, with AI-assisted monitoring by ASCI's National Advertising Monitoring Service. Not verified against ASCI's text — [Sansa Legal](https://www.sansalegal.com/post/asci-influencer-advertising-guidelines-2026-disclosure-rules-for-paid-content-and-ai-influencers)
- **[MEDIA] SEBI finfluencer restrictions:**
  - The SEBI board approved, on **27 Jun 2024**, a bar on regulated entities associating with unregistered finfluencers. The bar carves out entities that give no advice and certain platforms.
  - SEBI subsequently issued a circular (reported **22–23 Oct 2024**) directing regulated entities such as exchanges, clearing corporations and depositories to **end contracts with unregistered finfluencers within 3 months**.
  - A **29 Jan 2025** clarification defined "association" broadly.
  - Sources conflict on whether the Aug 2024 instrument was a consultation paper or notified regulations.
  - Sources: [Outlook Business](https://www.outlookbusiness.com/markets/sebi-directs-regulated-entities-to-sever-ties-with-finfluencers-in-3-months); [Inc42](https://inc42.com/?p=464760); [Legal500](https://www.legal500.com/developments/thought-leadership/securities-law-update-sebi-imposes-restrictions-on-intermediaries-and-finfluencers/); [YourStory (Jan 2025)](https://yourstory.com/2025/01/sebi-tightens-grip-on-unregistered-financial-advisors); [NLIU Law Review](https://nliulawreview.nliu.ac.in/blog/sebis-crackdown-on-finfluencers-a-legal-)
- **[OFFICIAL via legal/media] MeitY IT (Intermediary Guidelines and Digital Media Ethics Code) Amendment Rules 2026:**
  - Notified ~**10 Feb 2026** and effective **20 Feb 2026**, following a draft from October 2025.
  - They define "synthetically generated information" as audio/visual content computer-created or altered to appear real; text-only content is excluded.
  - Such content must carry **prominent labels** (and reportedly provenance metadata).
  - Large platforms must verify user declarations, including with automated tools. Takedown timelines are shortened.
  - Sources: [Business Today (10 Feb 2026)](https://www.businesstoday.in/technology/story/govt-tightens-rules-on-ai-generated-content-mandates-labels-and-faster-takedowns-515505-2026-02-10); [Khaitan & Co](https://www.khaitanco.com/thought-leadership/MeitY-notifies-the-IT-Amendment-Rules-2026); [Bar & Bench](https://www.barandbench.com/amp/story/news/law-policy/centre-amends-it-rules-to-regulate-ai-generated-content-takedown-timelines-reduced)

### Inferences
- **Finance niche in India:** without SEBI registration (RA/IA), a channel cannot give stock or investment advice under ASCI rules. SEBI regulated entities (brokers, AMCs, exchanges) also cannot sponsor unregistered finfluencers. The highest-CPM sponsor category is therefore largely closed. A faceless finance channel would need to stay in **non-advisory education** (concepts, history, economics) and pursue non-SEBI-regulated sponsors such as fintech apps, credit cards (RBI-regulated) and edtech. This needs legal review, because SEBI's "association" definition is broad.
- **AI-assisted production triggers three overlapping disclosure regimes:**
  - YouTube's synthetic-content toggle, for realistic AI depictions
  - India's IT Rules 2026 labelling, enforced via platforms
  - ASCI's virtual-influencer disclosure, if an AI persona fronts brand deals

  Building labelling into the production SOP from day one is cheaper than retrofitting it.
- **US-audience English channels** will see ~15% withheld on the US-viewer portion if tax info is filed. Failing to file risks 24% on *all* earnings, a material hit to scenario margins.

### Gaps
- **GST registration threshold** for service providers (commonly cited at ₹20 lakh aggregate turnover) and the place-of-supply test for AdSense as an export were not verified against CBIC primary text in this research. The figures above rely on tax-advisory blogs.
- The **194J ₹50,000 threshold** needs confirmation against the Finance Act 2025 or a CBDT notification.
- The **exact SEBI circular numbers and text**, and any carve-out for pure investor-education content, were not verified on sebi.gov.in.
- The April 2025 ASCI consolidated guidelines and any finalised 2026 AI-labelling rules could not be read. The Aug 2023 text is the latest verified primary text.
- Equalisation Levy and the Indian income-tax treatment of AdSense (business income, presumptive taxation under 44ADA/44AD) were not researched.
