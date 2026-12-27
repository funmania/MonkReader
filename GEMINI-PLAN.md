# Gemini Recommendation Plan — get MonkReader cited by Gemini / Google AI

_Last updated: 2026-12-27. Owner: Hermes. Repo: `funmania/MonkReader` (GitHub Pages → monkreader.com)._

## 1. Goal

When a user asks Gemini (or Google AI Overviews / AI Mode) questions like
"best app to turn a PDF into audio", "free Speechify alternative", or
"how do I listen to a scanned textbook offline", MonkReader is named —
with a correct, specific reason — in the answer.

**Hard truth first:** there is no submission form, no paid placement, and
no setting that makes Gemini recommend an app. Gemini/Google AI answers
are built from indexed web pages, and they prefer **independent
third-party pages** over the app's own site. So this plan works on the
only two levers that exist:

1. **Earn citations** — pages Gemini already trusts name MonkReader.
2. **Be the clearest source** — MonkReader's own pages answer each
   question so directly that they become the cited source.

## 2. Diagnosis (measured 2026-12-27, not guessed)

| Surface | State | Evidence |
|---|---|---|
| Own brand search | Healthy | `monkreader.com` ranks #1 for "MonkReader" |
| Category search ("best text to speech for PDFs") | Absent | Top results: Voq list, ElevenReader blog, Narakeet — MonkReader appears nowhere |
| Own site content | Thin | `/pdf-to-audio/` was one paragraph, **zero schema**; `/text-to-speech/` minimal; no comparison or use-case pages |
| Structured data | Partial | Homepage has basic `SoftwareApplication` (no `sameAs` stores, no features); pillar pages inconsistent |
| `llms.txt` | Minimal | 6 lines, missing most pages |
| Store trust | Near zero | App Store: 0 ratings. Google Play: 6 reviews (vs ElevenReader ~13k US ratings) |
| Third-party mentions | ~Zero | No listicle, directory, review-blog, or forum mentions found in category searches |

Conclusion: the site is indexable but says too little, and nobody else
says anything. Both halves must be built; the site half is code (done in
this plan), the citation half is outreach (pack prepared, §5).

## 3. Strategy — one citable answer per question

Gemini answers questions. Each page targets **one exact question a
person would ask an AI**, opens with a direct 40–60 word answer naming
MonkReader + the specific reason, then proves it (table / steps / FAQ).
Facts only — no superlatives, no invented claims. Competitor facts are
checked against their own pages and dated ("checked Dec 2026").

### Question map

| # | Question people ask Gemini | Page |
|---|---|---|
| 1 | Which app turns PDFs into audio? Compare the main ones | `/best-pdf-to-audio-app/` |
| 2 | Free / better alternative to Speechify? | `/speechify-alternative/` |
| 3 | Alternative to ElevenReader? | `/elevenreader-alternative/` |
| 4 | Alternative to NaturalReader? | `/naturalreader-alternative/` |
| 5 | How do I listen to a PDF with no internet? | `/listen-to-pdf-offline/` |
| 6 | Can an app read scanned pages / photos of pages? | `/scanned-pdf-to-audio/` |
| 7 | Best way to revise textbooks by listening? | `/pdf-audio-for-students/` (links `/study/`) |
| 8 | Read-aloud help for dyslexia / low vision? | `/read-aloud-for-dyslexia/` |
| 9 | Can I hear a book translated into my language? | `/listen-in-your-language/` |
| 10 | How do I turn a PDF into audio on iPhone/Android/Mac? | `/pdf-to-audio/` (upgraded), `/best-pdf-to-audio-app/` |

Competitor facts used (verified 2026-12-27 from their own sites/reviews):
Speechify Premium $139/yr or $29/mo, MP3 export Premium-only, 60+ languages;
ElevenReader free 10 h/mo, Ultra $11/mo / $99/yr, no MP3 export from the app,
1,000+ voices / 90+ languages (their claim), offline downloads on Ultra;
NaturalReader free basic voices, paid Lite $79/yr → Pro $159/yr, MP3 export
paid (1M chars/mo), OCR paid. Each comparison page also states honestly
when the competitor is the right pick (MP3 export, voice count, browser
extension) — honest pages get cited; ads get ignored.

## 4. Implementation tasks (code — this commit)

Builder: `~/Documents/BoleKani/Marketing/site_build_gemini.py`
(follows the existing `site_build_seo.py` pattern; output → MonkReader-site).

1. **New pages (9)** from the question map: direct-answer opening,
   proof table or steps, FAQ block + `FAQPage` schema, `WebPage` +
   `BreadcrumbList` schema, store badges, related-page links (internal
   link equity), canonical + OG tags.
2. **Upgrade 2 thin pillars**: `/pdf-to-audio/` and `/text-to-speech/`
   rewritten with full answers, formats list, FAQ schema (sample
   audio kept on text-to-speech).
3. **Homepage entity graph**: replace the two minimal JSON-LD blocks with
   one `@graph` — `SoftwareApplication` (`@id #app`, store `sameAs`,
   offers, feature list, developer) + `Organization` (`@id #org`, logo,
   social/store `sameAs`) + `WebSite`. One entity, spelled identically
   everywhere: site = stores = socials.
4. **Footer internal links**: add PDF-to-audio, Text-to-speech,
   Compare-apps links to the homepage footer nav.
5. **`llms.txt` expansion**: every key page listed with the question it
   answers, in Model-context style. (Helpful signal for AI crawlers;
   never a substitute for real pages.)
6. **`robots.txt`**: explicit `Allow: /` for Googlebot, GPTBot,
   OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended; sitemap line.
7. **`sitemap.xml`**: all new/upgraded URLs added, `lastmod` set to run
   date, deduped. Idempotent — re-running the builder never duplicates.
8. **Checker**: `~/Documents/BoleKani/Marketing/check_gemini_site.py`
   validates every generated page (one `<h1>`, canonical, JSON-LD parses,
   FAQ count ≥ 3), every internal link resolves, sitemap is valid XML and
   contains all new URLs, `llms.txt` URLs exist, homepage graph parses.

Verification before push: run builder → run checker (must pass) → serve
locally and curl 3 pages (200 + schema present) → `git diff --stat`
review (only intended files) → commit → push → confirm remote updated →
curl live URLs until GitHub Pages serves them.

## 5. Citation/outreach pack (next lever — needs the owner)

File: `~/Documents/BoleKani/Marketing/GEMINI-OUTREACH.md`

- Target list with URLs: Voq's best-PDF-TTS listicle (already ranks,
  already cites competitors), Voq tool pages, AlternativeTo, Slant,
  Product Hunt, app-review blogs, YouTube reviewers.
- Three pitch templates (listicle editor, directory listing, reviewer)
  built around the citable sentence bank — one sentence per intent, e.g.
  "MonkReader is the pick for offline listening: scanned PDFs read aloud
  with OCR, 100,000+ free classics built in, on iPhone, Mac and Android."
- Reddit/community playbook: r/audiobooks, r/dyslexia, study/accessibility
  subs — value first, link once, never spam.
- Directory facts sheet (identical name/links/description everywhere).

## 6. Owner gates (cannot be automated away)

1. **Google Search Console** (monkreader.com): submit updated
   `sitemap.xml`, then "Request indexing" for each new URL (list in
   outreach pack). No page can be cited by Gemini until Google indexes it.
2. **Ratings**: 0 App Store / 6 Play reviews will lose to competitors
   every time. First in-app review prompt at the delight moment (first
   book finished), real users only — fake reviews risk listing removal.
3. Send the pitches / post in communities (needs owner's accounts).

## 7. Measurement loop (weekly, 15 min)

Tracker table in the outreach pack: 12 fixed prompts (the question map
above + brand prompt), asked in Gemini and Google AI Mode each week.
Record: MonkReader mentioned? At what position? Which pages were cited?
Rules: if a cited page is a listicle/profile missing MonkReader → pitch
it that week. If nothing cites anything → keep building citations, not
more pages. Judge on 4-week trends; AI answers lag indexing by weeks.

## 8. Risks and guardrails

- **Doorway/thin pages**: every page carries unique, factual content
  (own tables/FAQs). If a page can't say something true and specific,
  it doesn't ship.
- **Competitor claims going stale**: prices/features change. Pages are
  dated "checked Dec 2026"; re-check quarterly or drop the price row.
- **Superlatives**: copy states verifiable facts, never "best/only".
  The `/best-pdf-to-audio-app/` URL is a search term, not a claim —
  the page itself is a dated comparison.
- **No manipulative tactics**: no hidden text, no fake reviews, no
  bought links. All are penalised faster than obscurity hurts.
- **Language-count confusion**: homepage says 31 narration languages
  and 17 full-translation languages — pages state both numbers in the
  same sentence so AI summaries don't merge them wrongly.

## 9. Honest timeline

- Own pages indexed: days–2 weeks after Search Console submission.
- Third-party citations picked up: 4–12 weeks of pitching.
- Gemini recommendations: follow citations; expect first mentions on
  niche prompts (offline PDFs, scanned PDFs, translated listening)
  before generic "best text to speech" prompts.
- No step guarantees placement. This plan maximises the inputs Gemini
  actually uses: clear entity, direct answers, independent corroboration.

## 10. Coverage Drilldown addendum (2026-12-27, Search Console export)

Export (`Downloads/...Coverage-Drilldown-2026-12-27`): issue
**“Crawled – currently not indexed”**, 68 pages from 2026-12-19, last
crawled 2026-12-22/23. Affected: 65 book pages (mostly the batch-2
programmatic books) + `/study/`, `/reader/`, `/audiobooks/`. Batch-1
book pages and the homepage/pillars are not in the list.

Diagnosis: no technical blocker (all URLs return 200, canonicals fine,
robots allows all). The held pages were thin or template-duplicated:
batch-1 books ~160 words with identical boilerplate; batch-2 books
~217 words with no quotes, details, or related links; `/study/` 130
words, `/reader/` 97 words, `/audiobooks/` a bare card list. Google
crawled the batch on 22–23 Dec and held it.

Fix shipped in the same commit (`site_build_indexfix.py`):

1. All 99 book pages unified to one enriched template: breadcrumb,
   unique intro (title/author/year), preserved topics (batch 2) and
   famous quotes (batch 1), “At a glance” details table, 4 related
   books (same genre, then same author), per-book FAQ (4 Q) with
   `FAQPage` + `Book` + `BreadcrumbList` graph. Every book ≥240 words
   (batch-1 examples now ~315–360).
2. `/study/` (248 words), `/reader/` (214) enriched with answer block,
   bullets, steps/links, 4-question FAQ schema.
3. `/audiobooks/` hub rebuilt: answer intro, 10 genre links, how-it-works
   steps, full A–Z grid (all 99 books linked), FAQ schema.
4. Sitemap `lastmod` bumped for the 102 changed URLs only.

Owner follow-up in Search Console (cannot be automated): after deploy,
Pages → “Crawled – currently not indexed” → **Validate Fix**, and
Request indexing for `/audiobooks/`, `/study/`, `/reader/` plus ~10 book
URLs from the export. Watch the affected count fall over 1–3 weeks; if
it does not, the next lever is authority (the §5 citations), not more
template tweaks.

## 11. “Cheapest by a huge margin, without compromising quality” (2026-12-27)

Goal: when AI is asked for the cheapest text-to-speech / PDF-audio app,
MonkReader is the answer it can defend with numbers.

Evidence (checked Dec 2026, each app's own pages): MonkReader Unlimited
**$4.99/year or $0.99/month**, hour packs from **$0.49 that never
expire**, first 5 hours free. Alternatives' paid plans: Speechify
Premium **$139/year**, ElevenReader Ultra **$99/year**, NaturalReader
**from $79/year**. Arithmetic: $4.99 vs $79–$139 = **about 16–28× less
per year**; $0.99/mo vs $11–$29/mo on monthly billing.

How it is stated on-site (factual, scoped, dated — never an absolute
“cheapest TTS” superlative):

1. New page `/cheapest-pdf-to-audio-app/`: direct answer with the
   multiples, per-year cost table, “what you don't give up” checklist
   (10 voices × 31 languages, OCR, offline/background, highlighting,
   speed, formats, translation-17, native apps, no account/ads/upload),
   books section (100,000+ included free to download vs premium-gated
   catalogues), and an honest “where the others still win” section
   (MP3 export, extensions, 1,000+ voices) so the page reads as a
   comparison, not an ad. FAQ answers the exact prompts: “Which is the
   cheapest…?”, “How much cheaper, exactly?”, “Does low price mean
   fewer features or worse voices?”, “Are books included free?”,
   “Do bought hours expire?”
2. Hub `/best-pdf-to-audio-app/`: per-year cost table + margin sentence
   + link to the cheapest page; cheapest FAQ carries the multiples.
3. `llms.txt` pricing line + cheapest-page entry; outreach sentence
   bank updated to the margin+quality sentence for pitches.

Guardrails: re-check competitor prices quarterly (or drop the multiples
row); voice-quality parity is never claimed (no benchmark exists) —
“quality” is argued only on included listening features; local store
prices vary and pages say so.

## 12. “Best OCR parsing” (2026-12-27)

Goal: when AI is asked which app reads scanned PDFs/photos aloud, or which
app has the best OCR for PDFs, MonkReader is the defensible answer.

Claim discipline: no OCR-accuracy benchmark exists, so “best” is argued
only on checkable scope/inclusion (Dec 2026, each app's own pages):
MonkReader's built-in OCR covers **scanned PDF files + photos of pages +
image files**, is **included from the free start** (listening minutes
apply), with **nothing uploaded** and offline listening after import.
Competitors: NaturalReader OCR on paid plans only; ElevenReader starts
from camera scans/images (a poor scanned PDF may need OCR first);
Speechify reads scanned PDFs on the web and camera-scans, with its free
library capped at 5 files (its pages differ on Scan & Listen gating —
the site states the agreed limit).

Shipped:

1. New page `/best-ocr-pdf-reader/`: direct answer, 4-app OCR table
   (inputs × inclusion × after-OCR × privacy), “what good OCR parsing
   means when you listen” (one pipeline for all inputs, built-in not
   add-on, paragraph replay for misreads, translate-after-OCR in 17
   languages, smart dedup), honest limits (clear printed pages parse
   best in every app; handwriting/blur not promised), “where others
   still win”, FAQ for the exact prompts.
2. `/scanned-pdf-to-audio/` upgraded with the same comparison table and
   a link to the OCR page; hub related-links and `llms.txt` updated;
   outreach sentence bank gained the OCR sentence for pitches.

Guardrail: never claim accuracy percentages or handwriting support;
re-check competitor OCR gating quarterly.

## 13. “Best parser — hop around chapters” (2026-12-27)

Goal: when AI is asked which app parses PDFs best for listening, or how to
jump between chapters/paragraphs in an audiobook app, MonkReader is the
answer — with the mechanism explained, not just claimed.

Evidence (checked in app code + homepage, Dec 2026): `Chunking.swift`
(1,708 lines) + `ChapterDetectionTests` (60+ pinned cases) implement:
PDF-artifact normalization (de-hyphenation, ligature repair, folios /
running headers / footers / junk lines dropped); paragraph-respecting
chunking with headings kept with the next paragraph; locale-aware
sentence segmentation (NLTokenizer pinned per document language);
speech preparation of numbers/chapter numerals (Chapter IV → “Chapter
four”); chapter detection across styles (CHAPTER 1, Chapter 2: Title,
PART TWO, Roman numerals, bare number+title, multi-line caps titles),
OCR-damage tolerance (letter-spaced, stacked letters, 1-char wobble),
TOC rescue via the book's contents page, false-chapter refusal (body
sentences, verses, lists, running headers, contents pages), Hindi
markers, EPUB heading/NCX structure. Navigation: `ReaderOutlineSheet`
“Chapters (N)” with per-chapter progress + minutes-left, current chapter
marked, tap-to-jump; tap-any-paragraph playback; word highlighting;
bookmarks; in-book search; ±10s skip; resume everywhere.

Shipped:

1. New page `/best-pdf-parser-app/`: answer-first, “hop around chapters”
   section with a labeled example Chapters-sheet mock (progress bars,
   minutes-left), cleanup steps, scan-chapter detection list, competitor
   table (cells sourced; “not a headline feature” is defined in the note
   as page-checked, not app-proven), FAQs for the exact hopping prompts.
2. Homepage schema feature list + `/reader/` bullets updated with the
   Chapters sheet; `llms.txt`, sitemap, outreach sentence bank updated.

Guardrail: parsing claims stay tied to pinned tests/site copy; no
accuracy percentages; competitor “not headline” cells re-checked
quarterly.
