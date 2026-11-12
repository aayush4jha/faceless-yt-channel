# AI-Assisted Production Tool Stack for a Faceless YouTube + Instagram Brand (India, solo creator, ₹5k–₹15k/month) — as of 2026-11-09

Conventions used in these notes:
- "Checked 2026-11-09" = official page fetched on that date. Everything else comes from secondary coverage, with the source's date where known.
- INR shown as given by the source. Where only a USD price exists, INR is converted at **₹88/USD** and marked "(≈₹X @88, no INR price found)". Foreign USD-billed SaaS paid with an Indian card usually also carries **18% GST plus a 2–3% forex fee**. Coverage of Claude's India pricing launch says Indian users "were billed in USD and faced a forex conversion fee typically between 2 and 3 percent along with 18 percent GST" — [Outlook Business](https://www.outlookbusiness.com/deeptech/claude-pro-now-costs-2000-in-india-as-anthropic-localises-subscription-pricing); [Business Today](https://www.businesstoday.in/technology/news/story/anthropic-introduces-india-pricing-for-claude-ai-plans-pricing-starts-at-542742-2026-07-14). The exact attribution between these two outlets was not verified by fetching either page.
- My web-search budget ran out before I could look up Jitter, Rive, Mapchart, Social Blade, Exploding Topics (official), Azure TTS, After Effects India pricing, and short-form time-per-stage data. Those are listed under Gaps.

---

## Q1. What do YouTube and Instagram officially count as acceptable AI use, and what must be disclosed?

### Takeaway
YouTube does not ban AI. Its YPP "inauthentic content" policy (renamed from "repetitious content") demonetises templated, mass-produced, low-value content, and channels using AI personas to give health, legal, finance or political advice. It explicitly allows AI for scripts and editing, and for "unique background visuals". Disclosure is required only for *realistic* synthetic or altered content. Scripts, thumbnails, captions and cloning your own voice are exempt. Instagram removes unoriginal or reposted content from recommendations, and since 30 April 2026 that covers photos and carousels as well as Reels. A voiceover, commentary, or a creative edit counts as adding originality. Changing playback speed does not.

### Cited Findings
**YouTube inauthentic content (official Help Center, checked 2026-11-09)**
- Rename: "We are also renaming this policy from 'repetitious content' to 'inauthentic content.'" The page shows a last-updated reference of 15 July 2025 for the rename — [YouTube Help: Channel monetization policies](https://support.google.com/youtube/answer/1311392)
- Definition: "Generic or repetitive content includes content that looks like it's made with a template, or that may feel repetitive to viewers after watching several videos in a row from the same channel." — [YouTube Help](https://support.google.com/youtube/answer/1311392)
- Allowed: "Same intro and outro for your videos, but the bulk of your content is different"; "a series following a set of characters across episodes… but in which each video has a distinct storyline, focus, or concept." — [YouTube Help](https://support.google.com/youtube/answer/1311392)
- Not allowed: "Image slideshows, templated storylines, or scrolling text with minimal or no narrative, commentary, or educational value"; "AI-generated content made with generic or unoriginal templates giving the impression of mass production without adding the creator's original, authentic insights or perspective." — [YouTube Help](https://support.google.com/youtube/answer/1311392)
- AI explicitly allowed: "If you use automated tools or templates to help create your content, the final product must still demonstrate your creative vision and provide educational or entertainment value." Allowed examples include "using AI to visualize a unique character and narrative you invented" and "using AI to edit your video scripts or generate a unique background visual for your content." — [YouTube Help](https://support.google.com/youtube/answer/1311392)
- Not allowed under "Unsatisfying or off-putting": "videos that stitch together unrelated or inconsistent AI clips to surprise or shock viewers"; "realistic visuals tricking viewers into believing a fake celebrity death or natural disaster has occurred." — [YouTube Help](https://support.google.com/youtube/answer/1311392)
- AI personas on sensitive topics: "channels that use AI-generated personas to deliver information on sensitive topics… presents itself as a human expert providing advice to viewers on topics such as health, legal issues, finances, or politics… channels uploading this content will not be allowed to monetize." Examples given: an AI "doctor", "AI-generated podcast hosts offering financial guidance", and AI personas giving legal advice. — [YouTube Help](https://support.google.com/youtube/answer/1311392)
- Reused content that is not allowed includes "Content that exclusively features readings of other materials you did not originally create, like text from websites or news feeds" and "Short videos you compiled from other social media websites." Allowed: "Edited footage from other creators where you add a storyline and commentary." — [YouTube Help](https://support.google.com/youtube/answer/1311392)
- The July 2026 rewording split the guidance into three categories: generic/repetitive, unsatisfying/off-putting (a new label), and AI personas on sensitive topics. Tubefilter describes this as a communications update rather than new rules, and the article names no demonetised channels — [Tubefilter, 13 Jul 2026](https://www.tubefilter.com/2026/07/13/youtube-inauthentic-content-monetization-policy-update/)
- YouTube says using AI does not by itself affect monetization eligibility. Reviews look at the channel as a whole, and creators can reapply after 90 days — [TechRepublic](https://techrepublic.com/article/news-youtube-ai-video-monetization-rules)

**YouTube AI disclosure (official Help Center, checked 2026-11-09)**
- "We require creators to disclose AI-generated or altered content that seems realistic." This covers content that "Makes a real person appear to say or do something they didn't do", "Alters footage of a real event or place", "Generates a realistic scene that didn't actually occur", or "Creates music that's the main focus of the video." — [YouTube Help: Disclosing altered or synthetic content](https://support.google.com/youtube/answer/14328491)
- No disclosure needed for: non-realistic AI content; minor aesthetic edits; "Production assistance, like using generative AI tools to create or improve a video outline, script"; thumbnails, titles, infographics; caption creation; idea generation; and **cloning your own voice for voice-overs or dubs**. — [YouTube Help](https://support.google.com/youtube/answer/14328491)
- The label goes in the player for photorealistic AI content or AI music, and in the expanded description for other cases. YouTube may auto-label content made with its own tools or carrying C2PA metadata. Disclosing does not by itself limit audience or monetization. — [YouTube Help](https://support.google.com/youtube/answer/14328491)

**Instagram originality**
- On 30 April 2026 Instagram extended its unoriginal-content penalty from Reels to photos and carousels. Accounts that repost "too many" become ineligible for algorithmic recommendations, though followers still see their posts. No numeric threshold was published — [Tubefilter, 30 Apr 2026](https://tubefilter.com/2026/04/30/instagram-removes-algorithm-recommendations-repost-content-aggregator); [PetaPixel](https://petapixel.com/2026/04/30/new-instagram-policies-target-reposted-content/)
- Instagram says creators make reposted material "unmistakably theirs" by "layering in a perspective, joke, or context that wasn't there before." Its originality examples include humour, social commentary, unique text, creative edits and **voiceover**. Changing a video's speed, or adding a screenshot of the original poster's name, is not enough — [Tubefilter](https://tubefilter.com/2026/04/30/instagram-removes-algorithm-recommendations-repost-content-aggregator)
- Mosseri's framing is to give more distribution to the original creator than to reposters. Originality is estimated from posting history and other signals — [Buffer (quoting Mosseri)](https://buffer.com/resources//instagram-algorithms/)
- The "10+ reposts in 30 days" exclusion rule circulating in marketing blogs is **unverified**, with no Instagram document found — [Milled/PostPlanner](https://milled.com/postplanner/igs-new-30-day-rule-will-kill-50-of-accounts-ejL99Dh0UIX5mqVE)

### Inferences
- An original script, the creator's own (or own-cloned) narration, and a distinct concept per video satisfy both platforms. The YouTube page explicitly blesses AI-assisted scripts and AI-generated background visuals.
- The riskiest formats for this client are slideshow or stock-montage Shorts with generic TTS, "reading the news" formats, and finance/health explainers fronted by an AI persona presenting as an expert. Finance and health niches should use the creator's own voice and avoid presenting a synthetic "expert".
- Disclosure is required when Veo/Kling b-roll looks realistic and depicts real places or events, for example a "realistic" reconstruction of a real disaster in a documentary. Stylised or animated AI visuals do not need it.

### Gaps
- No Meta or Instagram help-centre page with exact originality thresholds was retrieved. The figures come from Tubefilter and PetaPixel reporting of an Instagram blog post.
- I did not find whether Instagram penalises other apps' watermarks. The Tubefilter article is silent on watermarks and AI content.

---

## Q2. Is there evidence of faceless or AI channels being demonetised or terminated in 2025–2026?

### Takeaway
Yes, but the documented actions target mass-produced AI operations rather than faceless channels as such. The clearest confirmed action is YouTube terminating 16 AI-heavy channels in January 2026 (35M subscribers combined). Creators report that some honest faceless channels are being caught as collateral, but there is no official data on that.

### Cited Findings
- January 2026: YouTube terminated 16 channels under the inauthentic content policy, with 35 million subscribers and 4.7 billion lifetime views between them, estimated to earn about $10M a year — [The Next Web, 15 Jun 2026](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage)
- Creator Doctor NOS (1.7M subscribers) told The Hollywood Reporter: "the people who do the same content as me without their face in it, most of them are getting demonetised." — [The Next Web](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage)
- TNW reports that enforcement works at channel level: patterns across a creator's last 30 uploads can strip monetisation from the whole channel. YouTube's position (paraphrased in the article, not directly quoted) is that it is not banning AI and that AI-labelled videos are not penalised — [The Next Web](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage)
- Context: a Kapwing study classed about 21% of the first 500 videos recommended to a new account as "AI slop". YouTube began testing a five-point viewer rating pop-up in March 2026 — [The Next Web](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage)
- December 2025: fake AI movie-trailer channels Screen Culture and KH Studio (over 2M subscribers combined) were terminated. This was reported by secondary sources in search results; I did not fetch the primary report — [OutlierKit](https://outlierkit.com/blog/youtube-ai-crackdown)
- A Bible-story channel (588k subscribers, about $30k/month) was reportedly fully demonetised for "inauthentic and mass-produced content". This comes from secondary SEO coverage and is **unverified** — [Lets Data Science](https://letsdatascience.com/news/youtube-cracks-down-on-faceless-creators-monetization-e3bb5892)
- Coverage notes YouTube's trust and safety lead did not define how much repetition triggers demonetisation — [TechRepublic](https://techrepublic.com/article/news-youtube-ai-video-monetization-rules)

### Inferences
- Because enforcement is channel-level, a few templated "filler" Shorts can endanger long-form revenue too. The 2–3 pieces a day should each have a distinct angle, not a reskinned template.

### Gaps
- No official YouTube count of demonetisations, and no named, verified case of a faceless *human-made* channel wrongly demonetised and then reinstated.

---

## Q3. Category 1 — Topic research tools (Perplexity, ChatGPT, Claude, Gemini/NotebookLM, Google Trends, Exploding Topics, AnswerThePublic)

### Takeaway
**Google AI Pro (₹1,950/month, official INR price)** is the best value research hub for an Indian creator. It bundles Gemini Deep Research, NotebookLM with higher limits, Veo/Flow credits and 5 TB storage, and Jio users on ₹349+ 5G plans can get 18 months free. Perplexity's Airtel freebie is closed to new users. Exploding Topics and AnswerThePublic are optional extras with unclear or conflicting pricing.

### Cited Findings
| Tool | Price (India) | Free tier / notes | Source |
|---|---|---|---|
| Google AI Plus | ₹399/mo | 200 Flow credits; 400 GB; 2x free usage | [gemini.google/in/subscriptions, checked 2026-11-09](https://gemini.google/in/subscriptions/) |
| Google AI Pro | ₹1,950/mo | 1,000 Flow credits/mo; 4x free usage; "Gemini Notebook" (NotebookLM) at 5x previous limits; 5 TB; YouTube Premium Lite | [gemini.google/in/subscriptions](https://gemini.google/in/subscriptions/); [techmitra, 15 Jul 2026 snapshot](https://techmitra.in/?p=23359) |
| Google AI Ultra | ₹6,500/mo (5x Pro) or ₹19,500/mo (20x Pro) | 10,000 or 25,000 Flow credits | [gemini.google/in/subscriptions](https://gemini.google/in/subscriptions/) |
| Jio offer | 18 months of AI Pro free (valued at ₹35,100) | Jio unlimited 5G plan ₹349+, open to all users over 18, claimed in MyJio, once per number; still described as active in late Oct 2026 | [techmitra](https://techmitra.in/?p=23359); [echai.ventures](https://echai.ventures/how-founders-use-ai/choosing-an-assistant/what-do-these-ai-plans-cost-in-india-and-are-the-free-jio-and-airtel-offers-still-running) |
| Perplexity Pro | $20/mo (≈₹1,760 @88); no INR recurring billing | Airtel free-year offer closed to new sign-ups 16 Jan 2026; earliest users losing access by Aug 2026 | [echai.ventures](https://echai.ventures/how-founders-use-ai/choosing-an-assistant/what-do-these-ai-plans-cost-in-india-and-are-the-free-jio-and-airtel-offers-still-running); [TechCrunch, 18 Aug 2026](https://techcrunch.com/2026/08/18/perplexitys-free-ai-offer-left-it-with-millions-more-users-in-india/); [Business Today](https://www.businesstoday.in/amp/technology/news/story/from-free-for-a-year-to-card-on-file-how-airtel-and-perplexitys-ai-bundle-is-testing-consumer-trust-510521-2026-01-12) |
| ChatGPT / Claude | See Q5 | — | — |
| AnswerThePublic | Conflicting: Starter $6.66/mo, Growth $32.66, Business $66 (2026 review), vs "from $99/mo" (GetApp) | Freemium | [BloggersPassion](https://bloggerspassion.com/answer-the-public-review/); [GetApp](https://www.getapp.com/marketing-software/a/answerthepublic) |
| Exploding Topics | **Unverified.** One Feb 2026 blog lists only a $249 Business tier | — | [search result summary; no official page retrieved] |

- AI Pro storage went from 2 TB to 5 TB in April 2026 at the same price — [Business Today](https://www.businesstoday.in/amp/technology/story/google-upgrades-ai-pro-plan-with-expanded-storage-and-new-features-523688-2026-04-02)
- The official India page names models such as "Gemini 4 Argon" and offers "Veo 3.1 Lite free for a limited time" on AI Pro. It gives no numeric Veo or image quotas — [gemini.google/in/subscriptions](https://gemini.google/in/subscriptions/)

### Inferences
- **Recommendation:** Google AI Pro for Deep Research and NotebookLM source-grounding (free via Jio if eligible), plus free Google Trends and YouTube's own Ask Studio. Skip paid Exploding Topics and AnswerThePublic at this budget.

### Gaps
- Google Trends being free and Exploding Topics' official pricing were not verified; search budget was exhausted.
- NotebookLM free-tier limits were not retrieved.

---

## Q4. Category 2 — YouTube trend/keyword discovery & analytics (vidIQ, TubeBuddy, Viewstats, 1of10, Social Blade, YouTube Studio)

### Takeaway
YouTube Studio's native tools are changing: the Inspiration tab is being deprecated from August 2026 in favour of the AI assistant Ask Studio, and the Research tab is a small experiment. Among paid tools, **TubeBuddy Pro (~$12/mo annual)** or **vidIQ Boost (~$16.58/mo annual)** fit the ₹10k tier. Viewstats Pro ($39.99–49.99) and 1of10 are outlier-research luxuries for the ₹15k tier. All third-party prices conflict across sources.

### Cited Findings
- YouTube Help: "Starting in August 2026, we are gradually deprecating the Inspiration tab. To brainstorm content ideas, use Ask Studio in YouTube Studio." — [YouTube Help: Inspiration tab](https://support.google.com/youtube/answer/15575509)
- The Research tab, which shows other creators' videos with outlier multipliers and a "Watched by my viewers" filter, is "an experiment with a small number of users" with no wider rollout announced (YouTube spokesperson) — [Tubefilter, 5 Aug 2026](https://www.tubefilter.com/2026/08/05/youtube-research-tab-outlier-multipliers-viewer-comparison-data/)
- Ask Studio is an AI chat assistant that analyses channel data for comment insights, performance and ideas. Earlier coverage said it was limited to English and US creators — [Social Media Today](https://www.socialmediatoday.com/news/youtube-ask-studio-ai-chatbot-explainer-analytics/803682/)
- **vidIQ:** Boost is $19/mo monthly or $199/yr (≈$16.58/mo); some sources say $39/mo monthly. Max is $39/mo annual ($468/yr) or $49 monthly. The official page renders prices client-side, so these are unverified — [1of10 blog](https://1of10.com/blog/vidiq-pricing/); [OutlierKit](https://outlierkit.com/resources/vidiq-pricing/)
- **TubeBuddy:** Pro $12/mo and Legend $27/mo billed annually, per OutlierKit citing TubeBuddy. The pricing page shows local currency outside the US and has a "Special Pay-As-You-Go Pricing for Creators in India" heading, but no INR figures were found — [OutlierKit](https://outlierkit.com/resources/tubebuddy-pricing/); [1of10](https://1of10.com/blog/tubebuddy-pricing-review/)
- **Viewstats (MrBeast's):** free account; Pro $49.99/mo or $479.88/yr (≈$39.99/mo); Business from $249/mo. The official plans page showed a placeholder price — [OutlierKit](https://outlierkit.com/resources/viewstats-pricing/); [viewstats.com/plans](https://www.viewstats.com/plans)
- **1of10:** conflicting. Its own July 2026 page lists Basic $29/mo ($349/yr) and Pro $69/mo ($828/yr); OutlierKit (a competitor) reports a Sept 2026 repricing to Free / $19 Basic / $89 Pro — [1of10 review](https://1of10.com/blog/1of10-review/); [OutlierKit](https://outlierkit.com/resources/1of10-pricing/)

### Inferences
- **Recommendation:** ₹5k tier: free vidIQ/TubeBuddy extension tiers plus YouTube Studio/Ask Studio. ₹10k tier: TubeBuddy Pro or vidIQ Boost (≈₹1,050–1,460 @88 + GST). ₹15k tier: add Viewstats Pro or 1of10 Basic for outlier-based topic selection, which suits documentary concepts.

### Gaps
- Social Blade pricing was not retrieved (search budget exhausted).
- No confirmed INR prices for any of these tools.

---

## Q5. Category 3 — Scriptwriting LLMs (ChatGPT Go/Plus, Claude Pro, Gemini AI Pro): India pricing

### Takeaway
All three have INR pricing. **ChatGPT Go at ₹399** is the cheapest capable option. **Google AI Pro at ₹1,950** doubles as the research, video and image hub. **Claude Pro at about ₹2,000/month (annual) or ₹2,399 (monthly)** is the premium writing choice. ChatGPT Plus is ₹1,999. Free promos (ChatGPT Go free year, Perplexity via Airtel) are closed to new claimants. Jio's Gemini Pro offer is still running.

### Cited Findings
| Plan | India price | Notes | Source |
|---|---|---|---|
| ChatGPT Go | ₹399/mo incl. GST; UPI supported | At launch (Aug 2025, GPT-5): 10x free-tier messages, 10x image generations, 10x file uploads, 2x memory. No Deep Research, Agent, Connectors or legacy models | [TechCrunch, 18 Aug 2025](https://techcrunch.com/2025/08/18/openai-launches-a-sub-5-chatgpt-plan-in-india); [Business Today](https://www.businesstoday.in/technology/news/story/openai-announces-chatgpt-go-in-india-for-rs399-a-month-heres-what-you-get-489989-2025-08-19) |
| ChatGPT Go free-year promo | Ended 21 Jan 2026 per echai; a yingtu.ai claim of free until Dec 2026 is unverified | — | [echai.ventures](https://echai.ventures/how-founders-use-ai/choosing-an-assistant/what-do-these-ai-plans-cost-in-india-and-are-the-free-jio-and-airtel-offers-still-running) |
| ChatGPT Plus | ₹1,999/mo (one source says ₹1,990) | Pro ₹19,900/mo | [search summaries of Indian coverage, e.g. Smartprix](https://us.smartprix.com/bytes/openai-launches-chatgpt-go-in-india-for-just-rs-399-per-month/) |
| Claude Pro | ₹2,000/mo billed annually (₹24,000/yr) or ₹2,399 month-to-month per most outlets; one outlet says ₹2,033.05 + GST monthly; App Store ₹1,999 | INR pricing launched ~13–14 Jul 2026; Max ₹11,999/mo; UPI reportedly absent | [Outlook Business](https://www.outlookbusiness.com/deeptech/claude-pro-now-costs-2000-in-india-as-anthropic-localises-subscription-pricing); [Business Today, 14 Jul 2026](https://www.businesstoday.in/technology/news/story/anthropic-introduces-india-pricing-for-claude-ai-plans-pricing-starts-at-542742-2026-07-14); [NewKerala](https://www.newkerala.com/news/a/anthropic-localises-claude-pricing-india-pro-rs-2033-466.htm); [Kingy.ai (App Store)](https://kingy.ai/?p=933347) |
| Google AI Pro | ₹1,950/mo (official) | See Q3 | [gemini.google/in/subscriptions](https://gemini.google/in/subscriptions/) |

### Inferences
- **Recommendation:** ₹5k tier: Google AI Pro (or free via Jio) plus ChatGPT Go at ₹399 as a second drafting voice. ₹10k–15k tiers: add Claude Pro (₹2,000 annual) as the primary long-form script editor, keeping Gemini for research and Veo.
- Whichever model drafts, YouTube's policy text rewards "original, authentic insights or perspective". Scripts should carry the creator's own research notes, opinions and structure, with the LLM used for editing and tightening.

### Gaps
- I did not check output-ownership or commercial-use clauses in the OpenAI, Anthropic and Google consumer terms.
- No current OpenAI page confirming Go's 2026 limits.

---

## Q6. Category 4 — AI voiceover (ElevenLabs, Murf, WellSaid, Play.ht, Google/Azure TTS, Sarvam Bulbul, Smallest.ai) and audience reaction

### Takeaway
**ElevenLabs Creator ($22/mo; ~121 min; Professional Voice Cloning of your own voice; commercial licence)** is the default for English and the best way to clone the creator's own voice. YouTube explicitly exempts own-voice cloning from AI disclosure. For Hindi and Hinglish, **Sarvam Bulbul** is far cheaper: ₹30 per 10k characters (v3) or ₹20 per 10k (V4 Flash). Competitor benchmarks rank it ahead of ElevenLabs on Indian prosody and code-switching. **Play.ht is dead** (shut down 31 Dec 2025). Free ElevenLabs output has no commercial licence. There is no YouTube-specific retention study on AI voices; radio research shows listeners rate AI voices on par until told, then trust drops.

### Cited Findings
**ElevenLabs (official, checked 2026-11-09)** — [elevenlabs.io/pricing](https://elevenlabs.io/pricing)
| Plan | Price | Credits/mo (≈TTS min) | Cloning | Commercial |
|---|---|---|---|---|
| Free | $0 | 10,000 (~10 min); 3 Studio projects; no rollover | — | Not licensed (per third-party guides) |
| Starter | $6/mo ($1 first month); $5/mo annual | 30,000 (~30 min) | Instant | Yes |
| Creator | $22/mo ($11 first month); $18.33/mo annual | 121,000 (~121 min) | Instant + Professional | Yes |
| Pro | $99/mo; $82.50 annual | 600,000 (~600 min) | Yes | Yes |
- INR: none listed on the page. Starter ≈₹528 and Creator ≈₹1,936 (@88, no INR price found; plus GST).
- Free plan has no commercial licence. Paid plans roll unused credits over for up to two months (capped at 2x the monthly quota). Some guides say the commercial licence covers audio generated while the subscription is active — [BIGVU guide](https://bigvu.tv/blog/elevenlabs-pricing-2026-plans-credits-commercial-rights-api-costs/); [Dupple](https://dupple.com/learn/is-elevenlabs-free)

**Hindi/Hinglish quality**
- A third-party benchmark ranks Sarvam Bulbul first on code-switching and ElevenLabs second. It notes ElevenLabs shows "slightly American-English-influenced prosody on Hindi sentences" — [caller.digital Indic TTS benchmark 2026](https://caller.digital/blog/indic-tts-benchmark-bulbul-elevenlabs-sarvam-google-ai4bharat-2026)
- Sarvam (vendor) claims leadership on Hinglish but concedes ElevenLabs v3 leads on full-band audio quality — [Sarvam Bulbul v3 blog](https://www.sarvam.ai/blogs/bulbul-v3)
- Anecdotal (Reddit, Apr 2026): a cloned Hinglish voice drifted under ElevenLabs v3. A commenter says v2 is more stable for Hinglish cloning — [Reddit snapshot](https://reddit.sentinel-team.org/posts/1skmj4d/snapshots/2026-04-17T16%3A12%3A04.397573Z)

**Other voice tools**
| Tool | Price | Commercial / notes | Source |
|---|---|---|---|
| Sarvam Bulbul v3 (API) | ₹30 per 10k characters (beta), or ₹3.00/₹2.85/₹2.70 per 1k on PAYG/Pro/Growth | Indian languages; per-character billing; ₹100 free credits for new users (secondary) | [Sarvam docs pricing](https://docs.sarvam.ai/api-reference-docs/pricing); [sarvam.ai/api-pricing](https://sarvam.ai/api-pricing); [InVideo blog](https://invideo.io/blog/sarvam-bulbul-indian-tts/) |
| Sarvam Bulbul V4 Flash | ₹20 per 10k characters | — | [Sarvam TTS page](https://www.sarvam.ai/text-to-speech) |
| Murf Creator | $19/mo annual or $29 monthly (third-party; others say $23–26) | 24 hrs/yr of generation; commercial rights (not resale); free plan cannot export and has no commercial rights | [Smallest.ai blog](https://smallest.ai/blog/murf-ai-pricing-plans-cost-what-you-get-in-2026); [DEV](https://dev.to/techsifted/murf-ai-pricing-2026-free-vs-creator-vs-business-tiers-5d2j) |
| WellSaid | Restructured June–July 2026: Starter $10, Pro $33, Business $160 (third-party); old ~$50 Creator retired | — | [WellSaid help](https://help.wellsaid.io/hc/en-us/articles/52476451642003-Understanding-June-2026-Pricing-and-Plan-Changes); [CostBench](https://costbench.com/changelog/wellsaid-labs-plan-added-2026-07/) |
| Play.ht | **Shut down.** Meta hired the PlayAI team (Jul 2025); API stopped 26 Jul 2025; service closed 31 Dec 2025 with accounts and voice clones deleted | Avoid | [aicomparison.ai](https://aicomparison.ai/murf-ai-vs-playht/); [Notevibes](https://notevibes.com/alternative/play-ht) |
| Google Cloud TTS | Chirp 3 HD $30 per 1M characters; Neural2 $16/1M; Standard/WaveNet $4/1M (4M free/mo); third-party says first 1M Chirp chars free | Developer API | [Google Cloud TTS pricing](https://cloud.google.com/text-to-speech/pricing?hl=de); [Developers Digest](https://www.developersdigest.tech/models/speech/google-cloud) |
| Smallest.ai (Waves) | Character-based PAYG; tier prices conflict ($9 Pro vs $49 Personal) | — | [Smallest.ai blog](https://smallest.ai/blog/text-to-speech-api-pricing-and-latency-compared) |

**Audience reaction / policy**
- Policy: cloning your own voice for voiceovers or dubs needs no AI disclosure — [YouTube Help](https://support.google.com/youtube/answer/14328491)
- Crowd React Media radio study (2026, 1,326 US listeners aged 18–45, clips under 30 s): AI and human voices rated nearly identically in blind tests. After the reveal, 20% of those who heard AI rated it less favourably, with objections centred on trust and authenticity rather than sound quality. The study is contested by radio professionals — [Barrett Media, 14 Jul 2026](https://barrettmedia.com/2026/07/14/crowd-react-media-study-divided-radio/)
- Vocal Image (UK/US): "passive rejection", where approval drops once listeners identify a voice as synthetic — [IT Brief](https://itbrief.co.uk/story/uk-listeners-spot-ai-voices-faster-trust-them-less)

### Inferences
- **Volume estimate (assumption):** 2 Shorts/day × ~45 s ≈ 45 min/month, plus ~4 long-form × 12 min ≈ 50 min, plus ~30% retakes ≈ **~125 min/month**. That is roughly ElevenLabs Creator (121 min plus rollover), not Starter (30 min).
- **Sarvam cost estimate (assumption ~6 characters per word):** ~125 min ≈ 19k words ≈ 115k characters ≈ **₹345/month at ₹30/10k**, or ~₹230 on V4 Flash.
- **Recommendation:** If the creator is willing to record, recording their own voice (or cloning it via ElevenLabs Creator) is the strongest originality and authenticity signal. English: ElevenLabs Creator. Hindi/Hinglish: Sarvam Bulbul API, tested against an ElevenLabs v2 clone. ₹5k tier: Sarvam PAYG or ElevenLabs Starter plus self-recording.

### Gaps
- Azure TTS pricing not retrieved.
- No YouTube-specific retention data on AI vs human narration.
- I did not check Sarvam's commercial-use terms for TTS output.

---

## Q7. Category 5 — AI video generation (Veo 3/3.1, Sora 2, Runway, Kling, Hailuo, Pika, Luma, YouTube Shorts Veo)

### Takeaway
**Sora is no longer an option.** OpenAI shut the app and web experience on 26 Apr 2026 and the API on 24 Sep 2026. **Veo via Google AI Pro** is the cheapest route (1,000 Flow credits/month), with an India-specific catch: Flow automatically adds a *visible* watermark for users in India unless they are on AI Ultra 20x (₹19,500/month). **Free Veo 3 Fast inside YouTube Shorts** (480p, ~8 s) works for Shorts b-roll. For watermark-free commercial b-roll, **Runway Standard ($12–15)** or **Kling Standard (~$10)** are the budget picks. Luma Lite is personal-use only.

### Cited Findings
**Google Veo / Flow**
- Official India prices and Flow credits: AI Plus ₹399 (200 credits), AI Pro ₹1,950 (1,000), Ultra ₹6,500 (10,000) or ₹19,500 (25,000) — [gemini.google/in/subscriptions](https://gemini.google/in/subscriptions/)
- Flow Help (checked 2026-11-09): "A visible watermark will be applied automatically for users in India, South Korea, and Vietnam" who are not on the Google One AI Ultra 20x Plan. All Flow outputs (Veo, Omni, Nano Banana) carry invisible SynthID. "Google won't claim ownership over that content." — [Flow Help](https://support.google.com/flow/answer/16353333?hl=en)
- Gemini app: AI Pro is reported at up to 3 videos/day with Veo 3.1 Fast and Ultra at 5/day (third-party reporting of Google help docs) — [Android Authority](https://www.androidauthority.com/ai-pro-veo-3-fast-daily-generations-3565685/)
- Flow credit costs per third-party sources: Veo 3.1 Fast ≈20 credits per generation and Quality ≈100, so 1,000 credits ≈ 50 Fast or 10 Quality generations (≈16 or ≈3 usable clips assuming 3 attempts each). Figures conflict — [Hooked](https://www.hooked.so/compare/veo-3-pricing); [Atlas Cloud](https://www.atlascloud.ai/blog/tips/veo-3.1-ai-video-generator-free-or-paid)
- YouTube Shorts: "Veo 3 Fast… in YouTube Shorts for millions of creators and users, for free." 480p with sound, via the Create button and sparkle icon — [YouTube blog, Made on YouTube 2025](https://blog.youtube/news-and-events/generative-ai-creation-tools-made-on-youtube-2025/); [TechCrunch](https://techcrunch.com/2025/09/16/youtube-announces-new-generative-ai-tools-for-shorts-creators). India was listed among launch markets in some coverage, but others omit it, so this is conflicting — [BestMediaInfo](https://bestmediainfo.com/mediainfo/mediainfo-digital/google-integrates-veo-3-ai-video-generator-into-youtube-shorts-10471567)

**Sora 2 — discontinued**
- OpenAI Help Center: Sora web/app ended 26 Apr 2026; API discontinued 24 Sep 2026; exports via sora.chatgpt.com/sunset — [OpenAI Help](https://help.openai.com/en/articles/20001152-sora-discontinuation); [The Decoder](https://the-decoder.com/openai-sets-two-stage-sora-shutdown-with-app-closing-april-2026-and-api-following-in-september/)
- Announced 24 Mar 2026. India never got official app access — [CBS News](https://www.cbsnews.com/news/sora-ai-openai-discontinues); [pc-tablet](https://pc-tablet.com/?p=73308)

**Runway (official, checked 2026-11-09)** — [runway.com/pricing](https://runway.com/pricing)
| Plan | Price | Credits | ≈Video |
|---|---|---|---|
| Free | $0 | 125 one-time | limited models |
| Standard | $15/mo; $12 annual | 625/mo | ~52 s Gen-4.5 or ~104 s Gen-4 Turbo; "No watermarks" |
| Pro | $35/mo; $28 annual | 2,250/mo | ~187 s Gen-4.5 / ~375 s Gen-4 Turbo; 1 voice clone |
| Max | $95/mo; $76 annual | 9,500/mo | ~791 s Gen-4.5 |
- The pricing page does not state commercial-use terms.

**Kling, Hailuo, Luma, Pika (third-party; conflicting)**
| Tool | Entry paid plan | Commercial use | Source |
|---|---|---|---|
| Kling | Standard ~$10/mo (or $6.99 intro) for 660 credits; Pro ~$37 (3,000) | Paid plans: watermark removal plus commercial use. Free (~66 daily credits) is branded and restricts commercial use | [eesel.ai](https://eesel.ai/blog/kling-ai-pricing); [Magic Hour](https://magichour.ai/blog/kling-ai-pricing) |
| Hailuo (MiniMax) | Standard $14.99 for 1,000 credits (citing official terms), or $7.99–9.99 promo; Max $199.99 | Paid: no watermark, commercial; free: no commercial | [Atlas Cloud](https://www.atlascloud.ai/blog/guides/hailuo-ai-pricing-cost); [Aireiter](https://aireiter.com/blog/hailuo-ai-pricing) |
| Luma | Lite $9.99 is **personal use only with a non-removable watermark** (official licensing page); Plus ~$29.99 needed for commercial | Plus+ | [Luma licensing](https://lumalabs.ai/learning-hub/licensing); [Magic Hour](https://magichour.ai/blog/luma-dream-machine-pricing) |
| Pika | $10–$95/mo across five plans; Starter $10 | Not verified | [Magic Hour](https://magichour.ai/blog/pika-labs-pricing) |

### Inferences
- **Recommendation:** ₹5k tier: free Veo 3 Fast in Shorts plus the AI Pro Flow credits for stylised (non-realistic) inserts, accepting the visible watermark or cropping and compositing it sensibly. ₹15k tier: add Runway Standard (₹1,056 @88 annual) or Kling Standard for clean commercial b-roll.
- AI video should be the minority of a documentary's visuals. Stitched AI clips with no narrative are named as non-monetisable.
- A visible "Veo" watermark on b-roll inside a polished documentary may read as low-effort to viewers. Whether cropping it is permitted under Google's terms was not checked.

### Gaps
- No official Kling or Hailuo pricing page was successfully fetched.
- Runway's commercial terms were not checked.
- Whether Veo-in-Shorts output carries a visible watermark in India was not confirmed.

---

## Q8. Category 6 — Stock footage & music (Storyblocks, Envato, Artlist, Motion Array, Pexels/Pixabay, YouTube Audio Library, Epidemic Sound): price and Content ID safety

### Takeaway
**Storyblocks has official INR pricing:** Unlimited All Access ₹2,000/month billed annually, covering footage, music and SFX with unlimited downloads. That makes it the cleanest single subscription for an Indian creator. **Epidemic Sound (~$9.99/month annual)** is the safest music option, because linking your channel clears Content ID claims and videos uploaded while subscribed stay cleared forever. Envato's help centre warns Indian bank cards may fail on recurring subscriptions. The **YouTube Audio Library is free and Content ID-safe**. Pixabay and Pexels are free but claims can still occur, so keep licence certificates.

### Cited Findings
| Service | Price | What's included | Content ID / licence | Source |
|---|---|---|---|---|
| Storyblocks Essentials | ₹1,400/mo billed annually | Video, images; **no music/SFX** | Page links "YouTube Claim Support" but does not state terms | [storyblocks.com/pricing, checked 2026-11-09](https://www.storyblocks.com/pricing) |
| Storyblocks Unlimited All Access | ₹2,000/mo billed annually | Video (HD–8K), templates, music, SFX, AI voiceover, 4,500 AI credits/mo; unlimited downloads; individual licence | as above | [Storyblocks](https://www.storyblocks.com/pricing) |
| Storyblocks Small Business | ₹2,670/mo annual | under 50 employees | — | [Storyblocks](https://www.storyblocks.com/pricing) |
| Envato | $16.50/mo annual; ~$33 monthly (≈₹1,452 / ₹2,904 @88) | Unlimited stock downloads | Help centre: may be unable to process new or recurring subscriptions for Indian bank cards due to RBI recurring-payment rules | [Footage Secrets](https://www.footagesecrets.com/buyers-guide/envato-elements-pricing/); [Envato Help](https://help.elements.envato.com/hc/en-us/articles/4408165799577-Why-can-t-I-subscribe-to-Envato-from-India) |
| Artlist Music & SFX Social | $9.99/mo annual, $14.99 monthly | Music + SFX; one channel per platform; no client work or ads | "Clearlist" keeps channels cleared during subscription; content published after it lapses isn't covered | [JoinSecret](https://www.joinsecret.com/artlist/pricing); [Wyzowl](https://wyzowl.com/artlist-review/) |
| Artlist Max Social | $29.99/mo annual | Music + footage + templates | as above | [JoinSecret](https://www.joinsecret.com/artlist/pricing) |
| Epidemic Sound Creator | $9.99/mo annual, $17.99 monthly (third-party); unverified INR ₹199–299 from a coupon site | Music + SFX; unlimited downloads; free trial; no free tier | Linking channel/video clears claims; videos uploaded during an active subscription "cleared to monetize forever"; dispute within 5 days | [Epidemic pricing](https://www.epidemicsound.com/pricing/); [GrabOn](https://www.grabon.in/epidemic-sound-coupons/); [Epidemic Help: claim types](https://help.epidemicsound.com/hc/en-us/articles/26251656597650-Types-of-Copyright-Claims-on-YouTube); [Epidemic Help: why claim](https://help.epidemicsound.com/hc/en-us/articles/26253712691730-Why-was-a-Content-ID-claim-received-from-Epidemic-Sound) |
| YouTube Audio Library | Free | Music + SFX | "Copyright-safe music and sound effects downloaded from the Audio Library won't be claimed by a rights holder through the Content ID system." Some tracks require attribution | [YouTube Help](https://support.google.com/youtube/answer/3376882) |
| Pixabay | Free; no attribution | Photos, video, music | Prohibits standalone redistribution, commercial use of recognisable trademarks, immoral or misleading use of recognisable people; user must check third-party rights. Some composers register tracks in Content ID, so download the licence certificate for disputes | [Pixabay licence summary, checked 2026-11-09](https://pixabay.com/service/license-summary/); [HelloThematic](https://hellothematic.com/best-free-youtube-music-websites/) |
| Pexels | Free; no attribution | Photos, video | Identifiable people "may not appear in a bad light"; no implied endorsement; no unaltered resale | [Pexels licence, checked 2026-11-09](https://www.pexels.com/license/) |

- YouTube: claimed music is governed by the copyright holder's policies — [YouTube Help: Restrictions on claimed music](https://support.google.com/youtube/answer/6364458)

### Inferences
- **Recommendation:** ₹5k tier: YouTube Audio Library + Pexels/Pixabay + Canva Pro stock. ₹10k tier: Storyblocks Unlimited All Access at ₹2,000 (INR billing avoids the forex and Envato card issues). ₹15k tier: add Epidemic Sound Creator for Content ID-cleared music on both YouTube and Instagram.
- For documentaries, licensed stock alone reads as "reused" unless narrated and edited with a storyline. The YouTube policy explicitly allows reused footage with storyline and commentary.

### Gaps
- Motion Array pricing was not retrieved.
- Artlist's and Epidemic's official INR prices are unverified (Artlist's page returned 403).
- Storyblocks' Content ID clearance mechanism (its claim-support page) was not read.

---

## Q9. Category 7 — Editing, motion graphics and data-viz (DaVinci Resolve, Premiere, CapCut, Descript, Filmora, Canva, Adobe Express, After Effects, GeoLayers, Flourish, Datawrapper)

### Takeaway
**DaVinci Resolve (free)** is the core editor at every tier. Studio is a one-time $295. **CapCut is not legally available in India** (blocked since 2020 and absent from the Indian app stores), so do not build the workflow on it. **Canva Pro at ~₹500/month (or ~₹4,000–4,500/year)** covers thumbnails, simple motion graphics and the Instagram design layer. Adobe (Premiere or Photoshop single app ~₹1,675/month on annual plans, per a reseller) is an upgrade, not a necessity. For documentary maps and charts: Datawrapper (free with attribution) and Flourish (free, public projects). GeoLayers needs After Effects.

### Cited Findings
| Tool | Price | Notes | Source |
|---|---|---|---|
| DaVinci Resolve 20 | Free; Studio $295 one-time (≈₹25,960 @88, no INR price found) | Free version has no watermark. Third-party sources say it caps at 4K/60fps and some AI features are Studio-only (unverified) | [Digital Camera World](https://www.digitalcameraworld.com/tech/software/davinci-resolve-20-is-here-a-major-update-to-professional-video-editing-platform-thats-still-free); [Post Magazine](https://www.postmagazine.com/Press-Center/Daily-News/2025/Blackmagic-Design-releases-V-20-of-DaVinci-Resol.aspx); [Activepieces](https://www.activepieces.com/blog/davinci-resolve-pricing-free-vs-studio-cost-2026) |
| Premiere Pro (India) | ~₹1,675/mo single app on annual plan; CC All Apps ~₹3,276/mo annual or ~₹4,150 monthly (reseller) | An Adobe India snippet showed "733.96/mo incl. GST", which is unclear and unverified | [Cloudfy (reseller)](https://cloudfysystems.com/blog/adobe-premiere-pro-pricing-india); [Cloudfy CC 2026](https://cloudfysystems.com/blog/adobe-creative-cloud-pricing-india-2026) |
| CapCut | **Unavailable in India** | Blocked since 2020; not on Google Play, Apple App Store or CapCut's site in India. Hooked disputes that it was on the June 2020 list of 59 apps, but it is blocked either way. Using a VPN doesn't change legal status | [Kripesh Adwani](https://kripeshadwani.com/how-to-use-capcut-in-india/); [Hooked](https://www.hooked.so/guides/is-capcut-getting-banned); [FluxNote](https://fluxnote.io/guides/capcut-alternative-india) |
| Descript (official, checked 2026-11-09) | Free $0 (1 media hr, 720p, watermark, 100 one-time AI credits); Hobbyist $16/$24; Creator $24/$35; Business $50/$65 (lower figure likely annual) | Creator: 30 media hrs, 800 AI credits, 4K, custom voice clones | [descript.com/pricing](https://www.descript.com/pricing) |
| Filmora Advanced | ~$59.99–69.99/yr; older India listings ₹2,299–3,399/yr | ~1,000 AI credits/mo; auto-renew on by default | [Techjockey](https://www.techjockey.com/detail/wondershare-filmora); [TechRadar](https://techradar.com/computing/creative-software/wondershare-filmora-ai-video-editor-2026-review); [CostBench](https://costbench.com/software/video-editing/filmora/) |
| Canva Pro (India) | ₹500/mo or ₹4,000/yr (several sources); ₹4,500/yr per a May 2026 page; Pro Lite ₹199/mo or ₹1,590/yr | Official page blocked fetch; unverified | [techmitra](https://techmitra.in/what-is-canva-features-pricing-and-ai-explained/); [ProductGrowth](https://productgrowth.in/tools/design/canva/) |
| Adobe Express Premium | ₹398.84/mo usual price (Airtel gave a free year) | 250 generative credits/mo | [NewsBytes](https://www.newsbytesapp.com/news/science/airtel-is-offering-free-one-year-adobe-express-premium-to-users/story) |
| Photoshop (India) | ~₹1,675/mo single app annual; Photography plan (PS + Lightroom) ~₹1,050/mo annual (reseller) | — | [Cloudfy](https://cloudfysystems.com/blog/adobe-photoshop-pricing-india) |
| GeoLayers 3 (After Effects plugin) | Upgrade from v2 $205; new-licence price not shown in results | Commercial use tied to a Mapdata subscription (forum); needs After Effects | [aescripts](https://aescripts.com/geolayers/) |
| Datawrapper | Free: create, publish, embed, export PNG "without limits"; "Created with Datawrapper" attribution | — | [Datawrapper Academy](https://www.datawrapper.de/academy/datawrapper-pricing) |
| Flourish | Free plan: public projects only; paid removes branding (Publisher ~$999/mo, conflicting) | — | [Toolradar](https://toolradar.com/tools/flourish/pricing) |

### Inferences
- **Recommendation:** Resolve (free) for long-form, plus Canva Pro for Shorts and Reels graphics, thumbnails and Instagram carousels. Consider Descript Creator at the ₹15k tier for text-based editing and captions. Adobe only if the creator already knows After Effects (needed for GeoLayers maps).
- For documentary maps without After Effects: Datawrapper locator maps and Flourish exported as PNG or screen-recorded, animated in Resolve.

### Gaps
- Jitter, Rive and Mapchart pricing; After Effects India price; Motion Array; Resolve free vs Studio feature list from Blackmagic's own page. All left unresearched after the search budget ran out.
- Datawrapper and Flourish commercial-use terms for monetised video were not confirmed.

---

## Q10. Category 8 — Captions, subtitles and repurposing (Submagic, Captions.ai, Opus Clip, Vizard, Descript, CapCut, YouTube auto-dubbing)

### Takeaway
**YouTube auto-dubbing expanded to all creators in Feb 2026** (about 27 languages including Hindi; Expressive Speech in 8 languages including Hindi), which gives free multi-language reach. For animated short-form captions, **Submagic Starter ($12/mo annual, 15 videos)** or **Opus Clip Starter ($15/mo)** are the budget options. Opus's free plan watermarks animated captions. CapCut auto-captions are not an option in India.

### Cited Findings
- **Opus Clip (official, checked 2026-11-09):** Free $0 (animated caption templates watermarked, 3-day storage and export, up to 1080p, no scheduler); Starter $15/mo (posts to YT Shorts, TikTok, IG; no scheduler); Pro $29/mo (scheduler across YT, IG, FB, LinkedIn, X and more); Business custom — [opus.pro/pricing](https://www.opus.pro/pricing)
- **Submagic:** Starter $19 monthly or $12/mo yearly (15 videos/mo, clips up to 2 min, 1080p, no watermark); Pro $39 or $23 yearly (40 videos, up to 5 min, Storyblocks b-roll); Business $69 or $41 (100 videos). The Magic Clips add-on is unverified — [Hooked](https://www.hooked.so/compare/submagic-pricing); [Submagic pricing page](https://www.submagic.co/pricing?via=paul28)
- **Captions (Mirage):** Max $24.99/mo; the $9.99 Pro tier may have been removed mid-2026; free-plan watermark disputed — [Hooked](https://www.hooked.so/compare/captions-ai-pricing); [Toolsurf](https://www.toolsurf.com/captions-pricing-2026/)
- **Vizard:** free plan exists; paid pricing unclear (custom, or $29–49 per a competitor) — [Toolradar](https://toolradar.com/tools/vizard/pricing)
- **Descript:** captions included in its plans (see Q9) — [Descript](https://www.descript.com/pricing)
- **YouTube auto-dubbing:** expanded to all users and creators around 4–5 Feb 2026, about 27 languages. Expressive Speech is available in 8 languages including Hindi. Viewers can choose the original audio, and creators can upload their own dubs or turn auto-dubbing off. Lip-sync is being tested — [India TV News](https://www.indiatvnews.com/technology/news/youtube-auto-dubbing-feature-expands-to-all-users-now-supports-27-languages-2026-02-05-1029070); [Social Samosa](https://www.socialsamosa.com/news-2/youtube-expands-auto-dubbing-tests-lip-sync-11077978); [Google India blog](https://blog.google/intl/en-in/products/platforms/unlocking-a-global-audience-with-auto-dubbing/)
- Own-voice dubs need no AI disclosure — [YouTube Help](https://support.google.com/youtube/answer/14328491)

### Inferences
- **Recommendation:** ₹5k tier: Resolve/Canva captions plus YouTube auto-captions and auto-dubbing. ₹10k tier: Submagic Starter (≈₹1,056 @88). ₹15k tier: Submagic Pro, or Opus Clip Pro if a built-in scheduler is wanted.
- Auto-clipping long-form into Shorts is fine, since it is the creator's own content, but each clip needs a standalone hook to avoid feeling templated.

### Gaps
- No official Captions or Vizard pricing pages fetched.
- I did not confirm whether DaVinci Resolve's free version includes auto-subtitles.

---

## Q11. Category 9 — Thumbnails (Photoshop, Canva, Midjourney, Ideogram, Nano Banana, ChatGPT images, YouTube Test & Compare)

### Takeaway
At this budget, **Canva Pro plus Nano Banana (in Google AI Pro, ~100 Pro images/day reported)** covers thumbnails. Midjourney Basic ($10) adds style, with commercial rights on all paid plans for businesses under $1M revenue. Ideogram is strong for text-in-image. **YouTube's built-in Test & Compare (now A/B Testing)** tests up to 3 thumbnails or titles for free.

### Cited Findings
- **Midjourney:** Basic $10, Standard $30, Pro $60, Mega $120/mo; 20% off annual. All paid plans include commercial rights, but companies with gross revenue over $1M must use Pro or Mega. No free tier — [Krater](https://krater.ai/blog/midjourney-pricing); [eesel.ai](https://eesel.ai/blog/midjourney-pricing)
- **Ideogram:** free tier; Plus ~$16–20/mo (conflicting); Ideogram says it does not restrict rights in outputs on any plan, including free — [CostBench](https://www.costbench.com/compare/ideogram-vs-midjourney/); [GPTPrompts](https://gptprompts.ai/ai-pricing/ideogram-pricing)
- **Nano Banana Pro (Gemini):** free users get about 2 images/day (cut from 3), falling back to Nano Banana 2. AI Pro gets about 100/day, though reports drop to 15–25 at peak. Google has moved to compute-based limits that refresh every 5 hours up to a weekly cap — [Lets Data Science](https://letsdatascience.com/news/google-cuts-free-nano-banana-pro-image-generation-to-two-ima-175236df); [Zenken guide](https://ai.zenken.co.jp/en/post/gemini-image-guide/); [9to5Google, 4 Jul 2026](https://9to5google.com/2026/07/04/gemini-app-free-plus-pro-features/)
- Flow-generated Nano Banana images in India also get an automatic visible watermark (unless on Ultra 20x) — [Flow Help](https://support.google.com/flow/answer/16353333?hl=en)
- **ChatGPT Go:** 10x the free tier's image generations (launch claim) — [TechCrunch](https://techcrunch.com/2025/08/18/openai-launches-a-sub-5-chatgpt-plan-in-india)
- **Photoshop:** see Q9 (~₹1,050/mo Photography plan via reseller) — [Cloudfy](https://cloudfysystems.com/blog/adobe-photoshop-pricing-india)
- **YouTube Test & Compare:** up to 3 variants of thumbnail, title, or both; titles added from mid/late 2025; desktop Studio; reportedly requires advanced features; winner chosen by watch-time share over up to ~14 days (secondary) — [Tubefilter](https://www.tubefilter.com/?p=187324); [1of10 guide](https://1of10.com/blog/how-to-ab-test-youtube-thumbnails/)

### Inferences
- **Recommendation:** Canva Pro plus Gemini (Nano Banana) for all tiers. Note that images generated in the Gemini app, as opposed to Flow, may not carry the Flow visible watermark; this is unverified. Add Midjourney Basic at the ₹15k tier only if a distinctive illustrated style is part of the brand. Always run Test & Compare on long-form.

### Gaps
- No official YouTube Help page for Test & Compare eligibility.
- Whether Gemini-app images get a visible watermark in India (versus Flow) was not confirmed.

---

## Q12. Category 10 — Scheduling and publishing (YouTube Studio, Meta Business Suite, Buffer, Metricool, Later)

### Takeaway
Free native tools are enough: YouTube Studio scheduling plus **Meta Business Suite (free, schedules Reels)**. If one dashboard is wanted, **Buffer Free (3 channels, 10 queued posts each)** or **Metricool Free (1 brand, 20 posts/month)** work. Later has no free plan, only a 14-day trial.

### Cited Findings
- **Buffer (official, checked 2026-11-09):** Free, up to 3 channels and 10 scheduled posts per channel (slots reopen after publishing). Essentials $5/channel/mo, or $60/channel/yr billed yearly. YouTube Shorts and Instagram business/creator accounts support auto-publishing — [buffer.com/pricing](https://buffer.com/pricing)
- **Metricool (official, checked 2026-11-09):** Free, 1 brand, 20 scheduled posts/month, 30 days of analytics, 5 competitor profiles. Starter from $20/mo annual or $25 monthly; Advanced $53 or $67 (excl. VAT) — [metricool.com/pricing](https://metricool.com/pricing/)
- **Later:** Starter plan plus 14-day trial; a vendor blog says the free plan ended in 2024; GetApp still lists "Free" (conflicting) — [Later](https://later.com/pricing/?frame=0); [PostEverywhere](https://posteverywhere.ai/blog/later-alternatives)
- **Meta Business Suite:** free, no post cap; feed posts and Reels can be scheduled up to 75 days ahead (third-party) — [Lilach Bullock](https://www.lilachbullock.com/best-free-instagram-scheduling-tools-small-accounts/)
- **Opus Clip Pro ($29)** includes a multi-platform scheduler — [Opus](https://www.opus.pro/pricing)

### Inferences
- **Recommendation:** ₹0 at all tiers: YouTube Studio plus Meta Business Suite. Buffer or Metricool free only if a unified calendar is wanted.

### Gaps
- No official YouTube Studio or Meta help page fetched. YouTube's native scheduling is well known but uncited here.

---

## Q13. Category 11 — Project management and research database (Notion, Airtable, Google Sheets)

### Takeaway
**Notion Free** (unlimited pages and blocks) or **Google Sheets** is sufficient. Airtable Free caps at about 1,000 records per base, which a 2–3-posts-a-day pipeline will exceed within a year.

### Cited Findings
- Airtable Free: 1,000 records per base, 5 editors, 1 GB attachments, 100 automation runs/month, 1,000 API calls/month. One source claims a cut to 750 (unverified) — [Dupple](https://dupple.com/learn/is-airtable-free)
- Notion Free: unlimited pages and blocks; 5 MB upload limit; no hard database record cap, though performance may degrade beyond a few thousand rows — [Jetadmin](https://www.jetadmin.io/blog/airtable-vs-notion/amp/); [Dupple compare](https://dupple.com/compare/airtable-vs-notion)

### Inferences
- **Recommendation:** Notion Free as the content calendar, script repository and source log (store citations per video, which also documents "original research" if a monetisation review happens). Google Sheets for analytics exports. AI Pro's 5 TB covers asset storage.

### Gaps
- No official Notion, Airtable or Google pricing pages fetched.

---

## Q14. How long does a solo creator take per stage: 60-second Short vs 10–15 min documentary?

### Takeaway
There is no credible, independently measured data. Available figures come mostly from AI-tool vendors. The most defensible range for a narrated, archive-heavy faceless documentary is **about 10–20+ hours for early videos and several hours once a system is in place**, with visual sourcing and editing the biggest stages. Vendor claims of under 60 minutes assume heavy automation and templated formats, which is exactly what YouTube's inauthentic-content policy targets.

### Cited Findings
- VidRush (a vendor) puts archive-heavy documentaries at the top of a 10–20 hour range, and admits it found only three creators who had timed a full video — [VidRush](https://vidrush.ai/blog/why-faceless-youtube-videos-take-10-hours)
- A breakdown for an 11-minute solo documentary totals about 16–28 hours, which is why such channels post weekly or fortnightly. This appeared in search-result summaries of faceless-documentary guides; exact attribution not verified by fetch — [OutlierKit documentary teardown](https://outlierkit.com/resources/faceless-business-documentary-channels/)
- Visual sourcing often takes 2–3 hours per 10-minute video. Editing is cited as ~65% of post-production time. A benchmark puts a first faceless video at 6–12 hours and 2–3 hours once learned (vendor, attribution unverified) — [GoFaceless](https://www.gofaceless.ai/blog/time-to-create-faceless-youtube-video)
- Vendor claims: 45–90 minutes once familiar (Pictory) and under 60 minutes (FluxNote) — [Pictory](https://pictory.ai/blog/faceless-youtube-channel-ai); [FluxNote](https://fluxnote.io/guides/how-to-make-faceless-youtube-videos-fast)

### Inferences
- **Working assumptions for planning (not sourced):** a 60-second Short might take roughly 45–75 minutes (research and hook 10–15, script 10, VO 5–10, visuals and edit 20–30, captions, thumbnail and upload 10). A 12-minute documentary might take about 8–12 hours with AI assistance (research 2–3, script 2, VO 0.5–1, visuals 2–3, edit 2–3, thumbnail and packaging 0.5–1).
- With 2–3 hours a day (~60–90 hours/month), producing 2–3 *quality* pieces daily is not realistic if one is a documentary. A plausible cadence is 1–2 Shorts/Reels a day plus one long-form every 1–2 weeks, with Shorts cut from long-form research. The report writer should present this as an inference.

### Gaps
- No credible independent time-and-motion study or named experienced creator's per-stage timings were found.
- I could not run a Shorts-specific timing search because the search budget was exhausted.

---

## Q15. Data for costing three budget tiers (≈₹5k, ≈₹10k, ≈₹15k per month)

### Takeaway
A compliant, quality-first stack fits in about ₹5k by leaning on Google AI Pro (free via Jio if eligible), DaVinci Resolve Free, Canva Pro, free libraries and a mid-tier voice plan. About ₹10k adds Claude Pro, Storyblocks (INR-billed) and a YouTube analytics tool. About ₹15k adds Content ID-cleared music, watermark-free AI b-roll, a captioning or repurposing tool and outlier research.

### Cited Findings (unit prices; see sections above for sources)
| Item | Monthly cost used | Basis |
|---|---|---|
| Google AI Pro | ₹1,950 (₹0 via Jio 18-month offer) | official INR — [gemini.google/in](https://gemini.google/in/subscriptions/) |
| ChatGPT Go | ₹399 incl. GST | [TechCrunch](https://techcrunch.com/2025/08/18/openai-launches-a-sub-5-chatgpt-plan-in-india) |
| Claude Pro | ₹2,000 (annual) / ₹2,399 (monthly) | [Business Today](https://www.businesstoday.in/technology/news/story/anthropic-introduces-india-pricing-for-claude-ai-plans-pricing-starts-at-542742-2026-07-14) |
| ElevenLabs Starter / Creator | $6 (≈₹528) / $22 (≈₹1,936) @88, plus GST | [ElevenLabs](https://elevenlabs.io/pricing) |
| Sarvam Bulbul v3 | ₹30 per 10k chars (≈₹345/mo at ~115k chars, assumption) | [Sarvam docs](https://docs.sarvam.ai/api-reference-docs/pricing) |
| Canva Pro | ₹500 monthly (₹333–375 if annual) | [techmitra](https://techmitra.in/what-is-canva-features-pricing-and-ai-explained/); [ProductGrowth](https://productgrowth.in/tools/design/canva/) |
| DaVinci Resolve | ₹0 | [Digital Camera World](https://www.digitalcameraworld.com/tech/software/davinci-resolve-20-is-here-a-major-update-to-professional-video-editing-platform-thats-still-free) |
| Storyblocks Unlimited All Access | ₹2,000 (annual billing) | [Storyblocks](https://www.storyblocks.com/pricing) |
| Epidemic Sound Creator | $9.99 annual (≈₹879 @88) | [Epidemic](https://www.epidemicsound.com/pricing/) (price via third-party) |
| TubeBuddy Pro / vidIQ Boost | $12 (≈₹1,056) / ~$16.58 (≈₹1,459) annual | [OutlierKit](https://outlierkit.com/resources/tubebuddy-pricing/); [1of10](https://1of10.com/blog/vidiq-pricing/) |
| Viewstats Pro | $39.99 annual (≈₹3,519) | [OutlierKit](https://outlierkit.com/resources/viewstats-pricing/) |
| Submagic Starter / Pro | $12 / $23 annual (≈₹1,056 / ₹2,024) | [Hooked](https://www.hooked.so/compare/submagic-pricing) |
| Opus Clip Starter / Pro | $15 / $29 (≈₹1,320 / ₹2,552) | [Opus](https://www.opus.pro/pricing) |
| Runway Standard | $12 annual / $15 monthly (≈₹1,056 / ₹1,320) | [Runway](https://runway.com/pricing) |
| Kling Standard | ~$10 (≈₹880) | [eesel.ai](https://eesel.ai/blog/kling-ai-pricing) |
| Midjourney Basic | $10 (≈₹880) | [Krater](https://krater.ai/blog/midjourney-pricing) |
| Descript Creator | $24 annual (≈₹2,112) | [Descript](https://www.descript.com/pricing) |
| Free layer | ₹0: YouTube Audio Library, Pexels/Pixabay, Veo 3 Fast in Shorts, YouTube auto-dubbing, Test & Compare, Meta Business Suite, Buffer/Metricool free, Notion free, Datawrapper/Flourish free | see Q8–Q13 |

### Inferences (illustrative tier builds for the report writer; USD items @₹88, GST excluded unless noted)
- **≈₹5k tier (~₹4.8k–5.3k):** Google AI Pro ₹1,950 + ElevenLabs Creator ≈₹1,936 (or self-record or own-clone; swap to Sarvam ≈₹350 for Hindi) + Canva Pro ₹500 + ChatGPT Go ₹399 ≈ **₹4,785**, before ~18% GST on ElevenLabs (≈₹350). If the Jio offer applies, the ₹1,950 is freed up for Storyblocks Essentials (₹1,400) or ElevenLabs headroom.
- **≈₹10k tier (~₹9.5k–10.5k):** the ₹5k stack minus ChatGPT Go, plus Claude Pro ₹2,000 + Storyblocks Unlimited All Access ₹2,000 + TubeBuddy Pro ≈₹1,056 ≈ **₹9,442**, plus GST on the USD items.
- **≈₹15k tier (~₹14k–15.5k):** the ₹10k stack plus Epidemic Sound Creator ≈₹879 + Runway Standard ≈₹1,056 (or Kling Standard ≈₹880) + Submagic Starter ≈₹1,056 + Midjourney Basic ≈₹880 + vidIQ Boost swap or Viewstats Pro (≈₹1,460–3,520) ≈ **₹13.8k–15.9k** including GST estimates.
- Using INR-billed services (Google AI Pro, ChatGPT Go, Claude, Storyblocks, Canva, Sarvam) avoids forex fees and Indian card recurring-mandate failures such as Envato's. That is a practical selection criterion for this client.

### Gaps
- Exact GST treatment per vendor is not confirmed (some INR prices include GST, others do not).
- Several USD prices are third-party and conflicting (vidIQ, TubeBuddy, Kling, Hailuo, Artlist, Epidemic). Verify at checkout from India.
- Not researched because the search budget ran out: Jitter, Rive, Mapchart, Social Blade, Exploding Topics (official), Azure TTS, After Effects India, Motion Array, Shorts-specific timing data.
