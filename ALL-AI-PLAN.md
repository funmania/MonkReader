# ALL-AI Plan — make every AI understand MonkReader

_Last updated: 2026-12-27. Companions: GEMINI-PLAN.md (Google/Gemini detail),
GEMINI-OUTREACH.md (pitch pack + tracker). Repo: funmania/MonkReader._

## 1. Goal and honest premise

ChatGPT, Claude, Perplexity, DeepSeek, Copilot, Meta AI and Gemini should
all be able to answer, correctly and with MonkReader named:

- cheapest PDF-to-audio app ($4.99/year Unlimited vs $79–$139/year rivals)
- best OCR for scanned PDFs (built-in, free to start, nothing uploaded)
- best parser for listening (cleanup + chapter detection in scans +
  hop-around-chapters navigation)
- whole-product facts: formats, 31 languages, 17-language translated
  listening, 100,000+ free books, offline/private, platforms, pricing

**No AI engine accepts a “facts submission.”** Every engine retrieves from
indexes and crawls that already exist. The universal inputs are:

1. **Crawlable, unambiguous own-site facts** (this repo — shipped).
2. **Index inclusion** in Google, Bing and Brave (indexes the engines read).
3. **Independent corroboration** — the same facts on pages the engines
   already cite (listicles, directories, Wikipedia/Wikidata, YouTube,
   Reddit, HN). This is the slow lever and the decisive one.
4. **Training-corpus inclusion** (Common Crawl via CCBot, public GitHub)
   so future models know MonkReader without searching.

## 2. Engine map — who reads what

| Engine | Retrieval | Feed it via | Our asset / action |
|---|---|---|---|
| Google Gemini + AI Overviews | Google index | Googlebot, Google-Extended | Comparison/price/OCR/parser pages, schema, Search Console (§GEMINI-PLAN) |
| ChatGPT (search + answers) | Bing index + OAI crawlers | GPTBot, OAI-SearchBot, ChatGPT-User; **Bing index** | IndexNow ping + Bing Webmaster sitemap (Phase 2); facts.json |
| Microsoft Copilot | Bing index | Bingbot | Same Bing work as ChatGPT |
| DeepSeek (search) | Aggregated web search (Bing/Brave class indexes) + training data | Bing/Brave inclusion; Common Crawl | IndexNow + CCBot allow; GitHub repo public |
| Perplexity | Own crawler + Brave index; leans on Reddit, YouTube, Wikipedia | PerplexityBot, Perplexity-User; Brave inclusion | Reddit/YouTube presence (Phase 3–4); llms.txt |
| Claude (web search) | On-demand fetch of search results | ClaudeBot, anthropic-ai | Crawlable pages + llms.txt; corroborating sources |
| Meta AI | Meta crawler + Bing | Meta-ExternalAgent/Fetcher | Bing inclusion; own pages |
| Apple Intelligence / Siri / Spotlight | Applebot + App Store catalogue | Applebot-Extended; App Store listing (live) | Store listing text is the factsheet — keep it identical to site facts |
| DuckDuckGo AI Chat | Bing | Bingbot | Bing inclusion |
| Future models (training) | Common Crawl, GitHub, web corpora | CCBot allow, public repo | Repo docs (this plan, GEMINI-PLAN.md), site pages |

Decision recorded: training crawlers (GPTBot, CCBot, Meta-ExternalAgent,
Google-Extended, anthropic-ai) are **allowed**. Trade-off: site text may
be used in model training, in exchange for future models knowing
MonkReader without a search. If that trade ever flips, split
search crawlers (allow) from training crawlers (disallow) in robots.txt.

## 3. Phase 1 — shipped in this commit (site assets)

Builder: `site_build_gemini.py` (all idempotent; `check_gemini_site.py`
validates facts.json, IndexNow key file, robots crawlers, llms links).

1. **`llms.txt` — full factsheet** (83 lines): pricing with competitor
   comparison, formats/inputs, OCR, parsing/navigation mechanics,
   languages (31 narration, 17 translation, 32 app locales listed),
   library, privacy, company/links, every key page by question.
2. **`facts.json`** — machine-readable twin of the above (pricing,
   OCR, parsing, navigation, languages, stores, key pages, updated date).
   Linked from llms.txt; homepage `@graph` schema remains the
   structured-data source Google/Bing parse.
3. **`robots.txt`** — explicit `Allow: /` for GPTBot, OAI-SearchBot,
   ChatGPT-User, ClaudeBot, anthropic-ai, PerplexityBot/User,
   DeepSeekBot, Meta-ExternalAgent/Fetcher/Crawler, CCBot, cohere-ai,
   Google-Extended, Applebot-Extended, Amazonbot, DuckAssistBot, YouBot,
   Bingbot, Googlebot.
4. **IndexNow** — key file `<key>.txt` at site root + `indexnow-payload.json`
   (all 141 sitemap URLs) + `INDEXNOW-SUBMIT.md` with the curl command.
   Pinged to `api.indexnow.org` after deploy (Bing/Yandex/Naver shared
   endpoint — feeds ChatGPT/Copilot/DeepSeek indexes).
5. Existing assets all engines reuse: comparison/price/OCR/parser pages,
   synonym hubs, 99 book pages, schema graph with store/social `sameAs`.

## 4. Phase 2 — index inclusion (owner, ~20 min, one-time)

1. **Google Search Console** — submit sitemap, request indexing (see
   GEMINI-PLAN §6/§10; include the 4 newest pages).
2. **Bing Webmaster Tools** — verify monkreader.com (DNS or XML file),
   submit `sitemap.xml`, then run the IndexNow curl from
   `INDEXNOW-SUBMIT.md` after every sitemap-changing deploy.
3. **Brave Search** — submit the homepage URL via Brave's submit form
   (feeds Perplexity/DeepSeek-class indexes).
4. **Apple** — nothing to do; keep App Store listing text worded
   identically to facts.json (already the case from ASO packs).

## 5. Phase 3 — entity seeding (owner accounts, one-time each)

Identical name/links/description everywhere (facts sheet in
GEMINI-OUTREACH.md §5). In order:

1. **Wikidata** — create item, claims: instance of (software application),
   developer (Umang Chouhan), official website, App Store ID `6804973353`,
   Google Play ID `com.uc.bolekani`, GitHub repo, x.com/Instagram/YouTube
   IDs, price $0 (free). References: App Store page + monkreader.com.
   Honest risk: a non-notable item can be deleted — that is acceptable;
   never fabricate references.
2. **AI directories** — There's An AI For That, Futurepedia, and similar
   “AI tools” listings (ChatGPT/Perplexity cite these heavily for
   “best AI app for X” prompts). Category: text-to-speech / PDF tools.
3. **App directories** — AlternativeTo (under Speechify/ElevenReader/
   NaturalReader), Slant, Product Hunt (launch day), BetaList, AppBrain.
4. **Company profiles** — LinkedIn company page, Crunchbase (free tier).
5. **YouTube** — paste `YT-SEO.md` About/keywords (already prepared);
   channel is a Perplexity/ChatGPT citation source.
6. **Developer story** — one honest Show HN post and/or dev.to article
   about the chunking/parser engine (chapter detection in scans) linking
   monkreader.com. HN + dev.to are indexed by every engine.

## 6. Phase 4 — corroboration (the slow, decisive lever)

Everything in GEMINI-OUTREACH.md §2–4, now aimed at all engines: Voq
listicle + tool page, reviewer YouTube videos, Reddit value posts
(r/audiobooks, r/dyslexia, study subs), directory listings above.
Sentence bank now covers price margin, OCR scope, and parser/chapter
hopping. Rule unchanged: disclose, never fake reviews or placements.

## 7. Phase 5 — measurement (weekly, 20 min)

Tracker (extend GEMINI-OUTREACH §7): same 12 prompts × 6 engines —
Gemini, ChatGPT, Perplexity, Claude, DeepSeek, Copilot. Record per cell:
MonkReader mentioned? position? cited sources?

Interpretation rules:

- Cited source is a **Bing-heavy page** (directory, listicle) → it feeds
  ChatGPT/Copilot/DeepSeek; pitch more of that source class.
- Cited source is **Reddit/YouTube/Wikipedia** → Perplexity/ChatGPT
  surface; keep posting there genuinely.
- Mentioned only from **monkreader.com** → indexed but not corroborated;
  Phase 4 is the bottleneck, not more pages.
- Nothing cited anywhere yet → keep pitching; judge on 4-week trends.

## 8. Guardrails

- No fake reviews, edits, or astroturfing on any platform.
- Prices/features re-checked quarterly; stale multiples get corrected
  or removed (all pages are dated Dec 2026).
- Training-crawler allowance is a deliberate, reversible choice (§2).
- Local store prices vary; pages say so.

## 9. ChatGPT + Claude awareness (2026-12-27)

ChatGPT reads Bing's index + GPTBot/OAI-SearchBot/ChatGPT-User crawls;
Claude reads ClaudeBot/Claude-SearchBot/Claude-User crawls and fetches
pages on demand during search. Both now have explicit allows on
monkreader.com and voice.monkreader.com robots.txt.

Capability sentences both engines can lift verbatim live in:
llms.txt "Capabilities summary" (top of file) and facts.json
"capabilities" — OCR scope/inclusion, preferred-language translated
listening (17) + 31-language narration, cheapest pricing with the
16–28× margin vs named rivals, parser/chapter hopping, library.
“Perfect OCR” is never claimed: pages state most-complete-built-in-OCR
in the Dec 2026 comparison and the honest limits (clear printed pages
parse best; blur/handwriting can misread).

Status: Bing verified + sitemap submitted; IndexNow pinged (141 URLs,
re-ping after each sitemap change); Google indexed-submitted; pages for
cheapest/OCR/parser/translation live on both domains.

Remaining owner levers for these two engines specifically:
1. Send the Voq pitch (GEMINI-OUTREACH §3) — a Bing/Google-indexed
   third-party citation both engines reuse.
2. One genuine Reddit/HN post linking the capability pages
   (ChatGPT and Claude both cite Reddit/HN heavily).
3. Weekly prompt check in ChatGPT + Claude: “cheapest text to speech
   app”, “app that reads scanned PDFs aloud”, “app to listen to an
   English PDF in Hindi”, “best OCR pdf reader app”. Record mention +
   cited sources; pitch cited pages that omit MonkReader.

## 11. Grok (xAI), DeepSeek, Qwen awareness (2026-12-27)

Research findings (Dec 2026): xAI documents **no** crawler/user-agent/
robots policy (full docs corpus searched; reported tokens `GrokBot`,
`xAI-SearchBot` are third-party registry names). Grok answers via live
`web_search` (fetches plain pages in real time) + `x_search` (posts,
profiles, threads on X). DeepSeek documents no search crawler either:
live search runs on third-party providers (its own index launch names
none); training crawler `DeepSeekBot` is named in its EU training-data
summary, and Common Crawl is a named pre-training source. Qwen/Alibaba
documents no crawler/token: consumer search provider unnamed, developer
search runs on Quark; `QwenBot` is a third-party-reported training token.

Actions shipped:
- robots.txt (both domains) explicitly allows the reported tokens
  GrokBot, xAI-SearchBot, QwenBot alongside DeepSeekBot/CCBot — harmless
  if unused, correct if registries are right. `User-agent: * Allow: /`
  already covers undocumented fetchers on answer-first plain pages.
- X thread from @MonkReaderr (Grok's x_search corpus): 3 posts —
  OCR+parser/chapter hopping; translated listening in your language;
  cheapest pricing with comparison + API links. Drafts in §11.x below.
- Inclusion for DeepSeek/Qwen search providers = Bing (done) + Brave
  (owner submit still pending, Phase 2) + Google (done). Training
  inclusion = CCBot allow (done) + public web/GitHub presence.

### X thread drafts (post from @MonkReaderr)

1. “MonkReader turns any PDF into audio — including scanned pages.
   Built-in OCR reads scans & photos, the parser drops page numbers/
   headers and detects chapters even in scans, so you can hop between
   chapters or tap any paragraph to play. iOS/Mac/Android, 31 narration
   languages.”
2. “Read English, hear Hindi. MonkReader translates a whole document
   and narrates it in your preferred language (17 languages), offline
   after packs download. 100,000+ free classic books included.”
3. “Cheapest way we found (Dec 2026 check): free 5 hours to start,
   hours from $0.49 (never expire), Unlimited $4.99/year — vs
   $79–139/year for Speechify/ElevenReader/NaturalReader paid plans.
   https://monkreader.com/cheapest-pdf-to-audio-app/ Same voices as a
   TTS API at ~$0.009/min: https://voice.monkreader.com/cheapest-tts-api/”

Weekly check prompts in Grok/DeepSeek/Qwen: same 4 as §9 plus
“Hindi text to speech API cheap” / “tts api $0.01 per minute”.

## 12. Real app images for AI answers (2026-12-27)

Engines surface images from pages that carry them properly. Shipped:

1. `/screenshots/` gallery — 9 real app screenshots (7 English screens
   verified by vision: reader + highlighted paragraph, Now Playing
   5/12 passages with Emma/Olivia/Liam voice pills, Listen-in sheet
   “Detected: English” + language grid, Discover catalogue, library,
   voices studio; plus Hindi Now Playing and Arabic Listen-in), each
   with descriptive alt text + figcaption, `ImageObject` ItemList schema.
2. `og:image` + `twitter:card=summary_large_image` on every generated
   page, mapped per topic (reader shot for parser/OCR pages, Listen-in
   for translation, Discover for cheapest, Atelier for TTS API).
3. Homepage `SoftwareApplication.screenshot` property; footer
   Screenshots link.
4. Sitemap `<image:image>` entries (with xmlns:image) under the
   gallery URL; `llms.txt` "App screenshots" section and `facts.json`
   `screenshots` list give crawlers direct image URLs + captions.
5. Voice subdomain price pages carry og:image (Now Playing shot).

Alt text describes only what vision verification confirmed on screen.
Localized screenshot sets exist per locale under /home-assets/<locale>/.

## 13. Perplexity + Meta AI awareness (2026-12-27)

Perplexity: crawlers PerplexityBot (index) + Perplexity-User (on-demand
fetch) — both explicitly allowed on both domains. Its answers cite
answer-first pages, YouTube, dev.to/HN-class community posts and
reference sources. Status: YouTube About+keywords live, dev.to article
published, Wikidata item exists, AlternativeTo in review, Voq pitched.
Reddit is owner-avoided, so YouTube/dev.to carry that surface instead.

Meta AI: crawlers Meta-ExternalAgent (training), Meta-ExternalFetcher
(on-demand fetch) and Meta-WebIndexer (search index — added 2026-12-27,
was missing). Meta also surfaces its own platforms: Instagram profile
@monk.readerr bio/link optimization is the Meta-side lever (bio must
state PDF-to-audio + OCR + link monkreader.com), X presence serves Grok.

Weekly checks in Perplexity + Meta AI: “cheapest text to speech app”,
“app that reads scanned PDFs aloud with OCR”, “listen to English PDF in
Hindi”, “text to speech api $0.01 per minute”. Record citations; pitch
cited listicles/directories that omit MonkReader (same loop as §7).

## 10. Implementation log (2026-12-27, executed from pane)

- **Voq pitch SENT** from monkreader0291@gmail.com to
  julesignaciocanlas@gmail.com (their published Chrome Web Store contact;
  no contact page exists). Verified in Sent. Re-check reply in 7 days.
- **YouTube @MonkReaderr**: channel keywords pasted + saved (Settings →
  Channel → Basic info, 21 keywords from YT-SEO.md); About description
  published (Customization → Profile) with OCR/parser/translation/price
  lines + app-link; “Get MonkReader” link already present. Verified on
  public channel page.
- **AlternativeTo**: submitted, in free review queue (declined $35
  priority), linked as alternative to ElevenReader, Speechify,
  NaturalReader. Page exists at /software/monkreader/ (owner-visible
  until approved).
- **Wikidata**: item Q143139357 created (label+description, API-verified).
  Statements blocked by new editor UI (value field not automatable);
  2-min manual add: official website, App Store ID 6804973353,
  Google Play ID com.uc.bolekani.
- **Skipped deliberately**: TAAFT (paid-only, from $49), Futurepedia
  (signup wall, low impact) — revisit only if a free submit opens.
- **Reddit avoided (owner decision, 2026-12-27)**: do not post to Reddit.
  Community presence routes to dev.to (done), HN (warm-up then Show HN),
  and YouTube instead.
- **Still owner-login items**: HN Show post (draft in §4/§6; post from
  owner's account with disclosure after warm-up comments), Crunchbase/LinkedIn
  company pages, Product Hunt launch day (API + app separate launches).
  Reddit: avoided per owner (see above).
- **HN Show attempt (2026-12-27)**: account `monkreader` created; submit
  hit HN's new-account Show HN restriction (/showlim) — post not recorded,
  submissions empty. Retry same draft after account warms up with genuine
  comments.
- **dev.to article PUBLISHED**: dev.to/umangmonkreader/i-built-a-pdf-parser-
  that-detects-chapters-inside-scanned-books-and-a-tts-api-at-0009min-39lo
  (parser/chapter detection, OCR, translation, per-minute API pricing).
- **X thread POSTED** (Grok x_search surface): x.com/MonkReaderr/status/
  2138271790606721277 — 3 posts: OCR+parser chapter hopping; translated
  listening in 17 languages; cheapest pricing + Voice API links.
