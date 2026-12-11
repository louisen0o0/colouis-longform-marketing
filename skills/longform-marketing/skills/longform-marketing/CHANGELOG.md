# Changelog

## 1.3.3 — Footer Wording

- Delivery footer: the blind-test line now says the judges were AI models rating the writing, not a sales test; "the pain point that makes people buy" became "the buyer's real pain point". Only the footer, the version line and this changelog changed.

## 1.3.2 — FAQ and Schema Fixes (from 08's second A21 story test)

- **FAQ no longer re-tells the body**: answers are 1–3 sentences; topics the body covers get a one-sentence conclusion. The old 40–60-word rule clashed with D2's "say each thing once" and made the model refill the FAQ with credentials, exclusion lists, and repeated risks.
- **JSON-LD must be real code**: a placeholder such as "paste schema here" now fails the self-check instead of passing.
- **Em-dash count reported** in the Web Edition self-check.
- Files touched: `references/seo-geo.md`, the version line in `SKILL.md`, and this changelog.

## 1.3.1 — Native-English and Repetition Fixes (from 08's A21 story review)

Reviewed one 1.1.0 `/story/` draft line by line (author's editor + native-English editor) and traced each issue back to a rule.

- **D2 says each thing once**: credentials, the feature list, the exclusion list, and the downside appear once; the FAQ summarizes in one line. The making is told as 2–3 scenes, not a dated build log. The close returns to the opening moment before one CTA.
- **Self-check #19 now applies to English too**: catches calques from the notes' language and unlocalized examples or currency.
- **Internal-leak scan widened** to dev jargon and rubric terms; **mechanisms stated exactly** (manual vs. automatic); **meta-statements about what you don't claim** are cut.
- **Direct-answer lead aligned** between SKILL.md and platforms.md, with no background parentheticals.

## 1.3.0 — Renamed to Long-form Marketing (Free) + Delivery Footer

- Renamed `colouis-longform-writing` → `longform-marketing` (display: COLOuis Long-form Marketing Skill), aligned with the COLOuis Selling Copy Skill naming. The skill stays free.
- Added an always-on Delivery Footer, placed outside the article, that points to the COLOuis Selling Copy Skill (the paid product) with a tracked link.
- No change to the writing method, steps, references, or quality standard.

## 1.2.0 — Web Edition (SEO + GEO) and Quality Standard Built In

- **Step 11 Web Edition (mandatory)** + `references/seo-geo.md`: every piece ships a site page. Keywords are chosen from data (keyword volume, Trends checked one term at a time, autocomplete position, the site's own rank and AI citations), never guessed by the model; new or low-authority sites target new and rising terms first, and old head terms stay out of the title. Covers title ≤60 characters, description ≤155, direct-answer lead, ≤2 question H2s (consistent with 1.1.0's story-first headings), FAQ, JSON-LD with stable entity @ids, in-body action link, multilingual hreflang, five publishing gates, and the add-vs-replace update rhythm (14-day read, roll back on a >20% drop).
- **Step 12 Quality Standard** + `references/quality-standard.md`: five hard gates, each with a claim table and a second check before any zero; six orthogonal dimensions weighted by genre (D1/D2 split kept); four score anchors; a pairwise blind A/B run in both orders with a length-bias guard and reader-persona traces; release bar ≥65% win rate with no cell below 50%; real-metric north stars by genre with D7/D30/D90 windows and quarterly calibration.


## 1.1.0 — Founder Story Split

Tested A/B on the same model and notes (no skill vs. 1.0.0). 1.0.0 won on facts, trade-offs, and packaging, but turned `/story/` pages into spec sheets.

- **Genre D split into D1 (Product Story) and D2 (Founder / Brand Story)**: D2 gets a seven-beat structure (direct answer, reader's moment, who I am, trade-offs, honest downside, who should skip, one step), a 3–5 feature cap, and feature/pricing text under ~25% of the body.
- **Missing "why" handled**: thin-notes rules tell D2 to anchor on method, friction, and trade-offs instead of padding with features or inventing an origin.
- **Claim-word and internal-leak scans** (hard rules): absolutes such as *safe, strictly, unlimited* need source proof; source labels and test/config terms never reach the reader.
- **Story-first H2s**: body headings follow the narrative (max two question H2s); searcher questions live in the FAQ, which no longer repeats feature lists.
- **Reader-trust gaps**: the Gaps List checks name/seller match, data location incl. OS backups, device loss, human support, and continuity.
- `/story/` length 800–1,200 words; the duplicate length table left SKILL.md (platforms.md is the single source).

## 1.0.0 — Overseas Edition (`colouis-longform-writing`)

Rebuilt from `0.4.2` (`salaco-longform-writing`) for international English-first and multi-language commercial release.

### Architecture & Context Discipline
- **Split into modular files loaded on demand**: Kept `SKILL.md` lean (`<2,500` words) with core workflow, iron rules, and the 19-point audit; moved destination specs, language rules, AI-slop blacklists, and compliance rules into `references/platforms.md`, `references/languages.md`, `references/ai-slop.md`, and `references/compliance.md` with explicit loading triggers.
- **100% English source**: Removed all Chinese text and China-specific platform/regulatory assumptions so the skill runs natively in overseas workflows.
- **Zero proprietary examples**: Replaced all internal or real-product illustrations with clearly labeled hypothetical examples.

### Platform, Length & GEO Upgrades
- **Destination-specific word counts**: Replaced the single 1,200–2,500 character rule with tailored ranges for Founder/Brand Story (`/story/`), Substack/Newsletter, LinkedIn Article/Post, Reddit/Indie Hackers, Show HN, and Product Launch / Product Hunt first comments, plus a 40–50% thin-notes degradation floor.
- **Overseas platform etiquette & GEO/SEO**: Added subreddit/HN/LinkedIn/Substack norms and `/story/` GEO requirements (2–3 sentence direct-answer lead, question H2s, 3–5 FAQs, consistent author entity, `Article` + `Person` + `FAQPage` JSON-LD recommendations).
- **Brand Story alignment in Genre D**: Allowed first-person ("I" speaking to "you") for founder stories, made pricing/deadline (#13) `N/A` for evergreen non-offer brand stories, and permitted one real source-provided link/CTA instead of a blanket zero-link ban.

### Voice, Readability & Compliance Upgrades
- **Three-layer English AI-slop blacklist**: Replaced Chinese cliché rules with English-specific banned words, sentence patterns (e.g., *"It's not just X — it's Y"*, em-dash overuse, rhetorical question chains), and structural tics, paired with overseas trust signals.
- **Disclaimer de-noising hard rule**: Capped any single caveat category at `<=2` natural mentions per piece to prevent parenthetical legalese from breaking narrative flow.
- **Dual-use Gaps List**: Changed *"What This Post Doesn't Cover"* to an internal author Gaps List by default, published only when the author explicitly requests public transparency.
- **Native multi-language drafting**: Added 5–8 concrete native rules per language (`en` US/UK/Global, `ja`, `de`, `fr`, `es-ES`/`es-MX`, `pt-BR`/`pt-PT`, `ko`) and required direct drafting in the target language instead of translating from English.
- **Drafting-time overseas compliance**: Replaced mainland China AI-labeling notes with FTC, UK ASA/CAP, and EU UCPD drafting rules covering testimonials, substantiation, comparisons, disclosures, and high-risk claims.
- **Expanded 19-point English self-check**: Preserved `N/A` and iron-rule hard gates while adding checks for caveat de-noising (#17), platform spec compliance (#18), and native non-English drafting (#19).
