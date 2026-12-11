# Platform Specifications & GEO/SEO Guide

Load this reference when formatting a piece for a specific overseas platform or website `/story/` page.

## 1. Word Count & Structure Matrix

| Destination | Standard Length | Thin-Notes Floor (40–50%) | Key Format Rules |
|---|---|---|---|
| **Founder / Brand Story (`/story/`)** | 800–1,200 words | 350–550 words | GEO lead block, story H2s, 3–5 FAQs, schema note |
| **Substack / Newsletter** | 1,000–2,500 words | 450–1,100 words | Title + Subtitle + Preview Text trio; scannable subheads |
| **LinkedIn Article** | 600–1,200 words | 280–550 words | Clear headline, short paragraphs, concrete takeaway |
| **LinkedIn Post** | <=1,300 characters | 500–650 chars | First 2 lines carry the full hook before "see more"; generous whitespace |
| **Reddit / Indie Hackers Post** | 300–700 words | 150–320 words | Story and lessons first; peer tone; max 1 link if allowed |
| **Show HN** | <=300 words | 120–150 words | Pure facts, architecture, and trade-offs; zero marketing adjectives |
| **Product Launch / Product Hunt First Comment** | 150–400 words | 80–180 words | Why it exists, what it does/refuses to do, invite candid feedback |

## 2. Website Founder / Brand Story (`/story/`) — SEO & GEO Checklist

When writing a `/story/` page meant to earn search visibility and AI-search citations (Google AI Overviews, Perplexity, ChatGPT, Gemini):

1. **Direct-Answer Lead (First 2–3 Sentences)**: Answer **who built it**, **what it does**, and **where data lives or why the creator is credible** in plain prose, with no background parentheticals, so readers and AI engines get the summary at once.
2. **Story-First H2 Headings**: Write H2s as narrative shifts, decisions, or reader tensions (e.g., *"Why one missing cost breaks the nightly math"*). Use at most two natural question H2s in the body; keep the searcher's direct questions (*"Who built this?"*, *"Where is my data?"*, *"Who should skip it?"*) for the FAQ.
3. **Consistent Author Entity (E-E-A-T Experience Signal)**: Spell the author's public name identically throughout the page, author bio, and structured data. Never switch between nicknames, pen names, or inconsistent transliterations.
4. **End-of-Page FAQ (3–5 Questions)**: The searcher's exact questions (who made it, where data lives, what it won't do, how to start). Answers 1–3 sentences, grounded in the body, no new claims, no repeated feature lists.
5. **Structured Data Recommendation**: Include a brief implementation note at the bottom of the delivery (for the site owner/developer) recommending JSON-LD with:
   - `Article` (linking `author` and `about` to stable `@id`s)
   - `Person` (consistent author name, public `url`, and verified `sameAs` profiles only)
   - `FAQPage` (matching the visible FAQ text verbatim)

## 3. Platform Etiquette

### Reddit
- **Read subreddit rules first**: Every subreddit enforces its own self-promotion ratio and link policy.
- **Story before product**: Lead with the concrete problem, experiment, or lesson. Mention the product in a single understated sentence—never pitch.
- **Link discipline**: Default to zero links unless the subreddit explicitly permits them; if permitted, include at most **one** link (prefer `/story/` or a free resource over a hard checkout page).
- **Close with a genuine peer question**, not a sales CTA.

### Hacker News (Show HN)
- **Strict <=300 words** for the founder's opening comment.
- **Facts and trade-offs only**: Explain what you built, why existing options fell short technically, what you deliberately left out, and known limitations.
- **Zero marketing language**: Strip all hype, growth-hack phrasing, exclamation marks, and promotional adjectives.

### LinkedIn
- **LinkedIn Post (<=1,300 chars)**: Line 1 is the hook; Line 2 creates tension or stakes so readers tap *"see more"*. Use 1–2 sentence paragraphs with clear line breaks.
- **LinkedIn Article (600–1,200 words)**: Open with a concrete scenario or hard number, avoid corporate buzzwords, and end with one grounded discussion question or single source-backed link.

### Substack / Newsletter
- Deliver the **Three-Piece Packaging Trio**:
  1. **Title** (clear tension or specific takeaway)
  2. **Subtitle** (expands the scope or reader stake in <=120 chars)
  3. **Preview Text** (the inbox snippet that completes the hook without repeating the title)
- Keep paragraphs 2–4 lines for mobile email reading; use subheadings every 250–350 words to signal a shift in scene or argument.

### Product Launch / Product Hunt First Comment
- Open with the real trigger behind building the product (one concrete frustration).
- State clearly what the product does **and** what it deliberately does not do.
- Invite specific critique (e.g., *"Where did it break on your use case?"*) rather than asking for upvotes.
