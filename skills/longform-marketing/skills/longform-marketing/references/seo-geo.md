# Web Edition: SEO + GEO (Step 11 — Mandatory for Every Piece)

Every piece ships with a **Web Edition**: the version that lives on the author's own site and can be found by search engines and quoted by AI assistants (ChatGPT, Perplexity, Gemini, Google AI Overviews). A newsletter, LinkedIn article, or Reddit post that never reaches a page on the author's site earns nothing after the first week.

The Web Edition reuses the draft. It never adds facts that are not in the source notes.

---

## Part 1: Pick the Target Query from Data, Not from the Model

The model does **not** choose keywords. It does two things only: list candidates from the four sources below, and check that the chosen phrasing reads naturally in the target language.

### 1.1 Four free sources
1. **Search volume**: a keyword planner's monthly volume. Without one, use Google Trends relative interest.
2. **Google Trends, one term at a time**: record (a) how many of the last 52 weeks had any searches and (b) the 90-day direction. Never batch a small term with a big term: the small one gets rounded down to 0.
3. **Google autocomplete**: does the term appear, and at which position, for the target language and country?
4. **The site's own position**: the term's current ranking (top 100), and whether any AI assistant already cites the site for it.

**If you can browse, check the sources. If you cannot, output a candidate table with the four source columns left blank and tell the author how to fill them. Never invent search volume, trend direction, or ranking.**

### 1.2 New and low-authority sites: claim new terms first
A new or low-authority site cannot win page one for old, established head terms. Choose the primary query in this order:
1. **New terms**: appeared in the last 1–2 years, or clearly rising over the last 90 days (Trends "Breakout" or rising related queries, new autocomplete phrasings, terms tied to new tools or behaviors), and the top 10 results are not yet dominated by strong sites.
2. **Long-tail combinations**: a new term plus what the author actually does, with an autocomplete or Trends hit.
3. **Old head terms**: use them only in the meta description or where they occur naturally in the body. Never make one the title's main term.

### 1.3 Classify every candidate
- **Valid**: meets any one of: autocomplete position ≤5; searched in ≥40 of the last 52 weeks with relative interest ≥5; rising over the last 90 days; the site already ranks 1–30; an AI assistant already cites the site.
- **Invalid**: no signal on any source.
- **Pending**: everything else.

Pick the primary query only from **Valid**. Add 3–5 related reader questions, using the new-term phrasing first.

---

## Part 2: Write the Web Edition

1. **Title tag**: at most 60 characters. Put the strongest valid new term first, then `| Brand`.
2. **Meta description**: at most 155 characters, written as one plain sentence: who, what, and what the reader gets. An old head term may appear here naturally.
3. **H1 and slug**: the H1 says the same thing as the title. The slug is short, lowercase, hyphenated, and ends with a trailing slash. Leave existing URLs as they are; only new pages follow this format.
4. **Direct-answer lead (the core of GEO)**: the first 2–3 sentences answer the primary query outright (who made it, what it does, and where the data lives or why it can be trusted), so an AI assistant can quote them verbatim. No warm-up and no background parentheticals.
5. **Headings**: keep the narrative H2s the genre needs. At most two H2s may be phrased as searcher questions; the other questions go in the FAQ. Each section opens with its conclusion.
6. **Quotable facts**: write key facts as standalone sentences (number + scope + date) that make sense when quoted out of context. Add a one-line definition ("X is …") wherever a term needs one.
7. **FAQ**: 3–5 questions a searcher would type, using the new-term phrasing. Answer each in 1–3 sentences. If the body already covers a topic, give only the conclusion in one sentence; never re-tell credentials, the feature list, the who-should-skip list, or a risk the body already explains. Never pad an answer to reach a length. Add no new facts. If you cannot find 3 questions the body does not already answer at length, ship 3 short ones; do not fill.
8. **Structured data: output the actual JSON-LD code** in one ```json block, filled with this piece's real values. A note such as "paste schema here" or a description of what the code would contain does not count; it fails the self-check:
   - `Article` (or `BlogPosting`): headline, author (`Person`, spelled the same way everywhere), datePublished, dateModified, publisher (`Organization` with one stable `@id` used site-wide);
   - `FAQPage`: matches the visible FAQ word for word;
   - a product or app page also gets its own type (e.g., `SoftwareApplication`, `MobileApplication`, `Product`), using only properties found in the notes;
   - never emit duplicate blocks of the same type.
9. **In-body action link**: one contextual link inside the body to the product or next step. A footer link does not count.
10. **Internal and external links**: suggest 2–3 internal links to pages the author has named. External links may point only to sources in the notes. When the piece is cross-posted (Substack, Medium, LinkedIn), say that the cross-post's canonical should point back to the Web Edition.
11. **Multilingual**: one page per language, each drafted natively (see `languages.md`). Write the title and description in each market's own phrasing; never translate them. Pages link to each other with hreflang, and each page's canonical points to itself.
12. **Images**: write alt text that describes the image. Never stuff keywords into it.

---

## Part 3: Five Publishing Gates (Author Checklist Before the Page Goes Live)

- **G1 Index consistency**: the page is listed in `sitemap.xml` and in `llms.txt` (the AI-readable site index). Off-topic pages carry `noindex, follow` and are absent from both files.
- **G2 URL consistency**: the canonical URL is identical to the sitemap entry. Every hreflang target exists.
- **G3 Entity consistency**: the organization and author each use one `@id` and one spelling across the whole site.
- **G4 Structured data**: the types are correct, there are no duplicate blocks, and the FAQ schema matches the page.
- **G5 Page hygiene**: no leftover HTML comments, no glued words in headings (for example `</span><span>` with no space between), and an in-body action link is present.

---

## Part 4: Updating a Page That Is Already Live

- **Additions** can ship at any time: new FAQ questions, structured data, sameAs links, llms.txt entries, new articles.
- **Replacements** go out one batch at a time: swapping the main term in the title, description, or H1. Read the results 14 days after launch. If daily average traffic falls more than 20% below the pre-change baseline, restore the previous version.
- **New-term radar**: once a week, check Trends for breakout terms and autocomplete for new phrasings. Use a new term first as a new FAQ question or a new article (an addition). Promote it to the title (a replacement) only after it performs.

---

## Web Edition Self-Check (Append to the Main Self-Check)
- Primary query is from **Valid** and is not an old head term.
- No invented search data.
- Title ≤60 characters; description ≤155.
- Lead answers the query directly.
- No more than 2 question H2s; the FAQ matches the schema.
- FAQ answers are 1–3 sentences each, and none re-tells something the body already explains (count: each credential, list, and risk appears in full only once across body + FAQ).
- A ```json block with real JSON-LD is present. A placeholder or description of the code = **fail**, never pass.
- Em-dash count in the body is reported; more than one per ~300 words = rewrite those sentences.
- Author and organization entities are consistent.
- In-body action link is present.
- G1–G5 are listed for the author.
