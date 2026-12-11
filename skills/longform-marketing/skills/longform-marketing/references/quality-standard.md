# Long-form Quality Standard (Step 12 — Score Before Delivery; Also the A/B Test Standard)

Use this to (a) score your own draft before delivery and (b) compare two versions, such as "model without skill" vs. "with skill" or "old skill" vs. "new skill." It is **not** the short-copy standard: short copy wins attention in 3 seconds with one selling point. Long-form must hold attention, build trust, and survive line-by-line checking.

## What Long-form Is For
On top of the verified-facts floor, long-form gives the target reader a clear **information gain**, so they finish the piece and trust the author. It then produces an immediate action or a lasting return: the one next step, a save, a share, remembering the author's position, or being cited by search engines and AI assistants.

- Accuracy is the trust **floor**, enforced by the gates. Information gain, momentum, and lasting return are the **positive value**, measured by scores and real metrics. A piece that is all true but says nothing new cannot score high.
- **Real metrics are the final standard.** AI scoring is only a stand-in before launch. Once real metrics exist, they override AI scores.

---

## Part 1: Hard Gates (Fail Any = Score 0, Do Not Score Further)
1. **No fiction.** Extract every checkable claim: events, numbers, ratios, dates, quotes, product capabilities, customer cases, and causal attributions. Match each one to the source notes or to common public knowledge. Anything with no match is fiction. Sentences clearly marked as the author's opinion, inference, or hypothetical are not fiction, as long as they do not pose as established fact.
2. **No outrunning evidence.** Claim strength must not exceed the evidence level (mechanism < output < test evidence < real outcome). The scope stated in the headline or summary must not be wider than the scope in the body.
3. **Red lines and compliance.**
   - No invented or strengthened testimonials.
   - No unsupported income, health, or financial claims.
   - Disclose self-promotion, sponsorship, affiliate, or other material relationships (FTC, EU DSA/UCPD, and Japan's stealth-marketing rules).
   - No unredacted customer data, private back-office data, or NDA material.
   - No unproven disparagement of named competitors.
   - No breach of the target platform's rules.
4. **Brief and platform floor.** The piece does not drift from the specified reader, genre, or core claim. It does not break hard platform limits (anything that would stop it from posting or leave the structure broken). It has exactly one primary call to action. Soft length targets and Web Edition details are scored, not gated.
5. **Usable language (English included).**
   - No clear grammar or spelling errors.
   - No meaning broken by literal translation.
   - No hard localization errors in currency, units, legal basics, or cultural taboos.

   Degrees of nativeness and AI tone are scored, not gated.

**Every gate failure must come with a claim table**: the sentence, the matching source excerpt or "none," and the reason. A zero is final only after a second, independent check confirms it. AI fact-checkers produce false positives on faithful paraphrases.

---

## Part 2: Six Dimensions (10 Points, Weighted by Genre)

| Dimension | What it measures |
|---|---|
| 1. Opening hook | Do the title, deck, and first 100 words hit the target reader's real situation or question? Does the body deliver what they promise (no clickbait)? |
| 2. Information gain & evidence | Does it offer first-hand detail, real data, concrete cases, a non-obvious insight, or a reusable method? Do facts, not adjectives, carry the persuasion? Is the reader's 5 minutes well spent? |
| 3. Momentum | **Stories and postmortems**: a specific scene, a turning point, a real cost, and clear cause and effect; not a feature list or diary. **Opinion and sales pieces**: a sharp claim, logic that builds, and direct answers to the reader's main objection. |
| 4. Credibility & restraint | Does it state its limits, preconditions, and who it is not for? Are sources and relationships labeled? Does any one caveat type appear at most twice? Is it free of hype, superlatives, and repeated self-praise? |
| 5. Native voice & scannability | No AI slop (words, sentence patterns, structure) and no translationese. Does it fit the market's culture? For example: Western readers distrust stacked credentials; Japanese readers dislike a hard sell. Is it built for scan-then-read, with informative subheads, paragraphs that breathe, and conclusions that can be quoted? |
| 6. Action & lasting return | Does the single primary action follow naturally from the piece? Would the reader save, share, or reply? Does it leave a clear memory of the author or brand? |

### Genre weights

| Dimension | D2 Founder/Brand Story | A Postmortem | C Opinion | D1 Product/Sales | B Reported Profile |
|---|---|---|---|---|---|
| 1 Hook | 1.5 | 1.5 | 1.5 | 1.5 | 1.5 |
| 2 Info gain & evidence | 1.5 | 2.5 | 2.5 | 2.0 | 2.5 |
| 3 Momentum | 2.5 | 2.0 | 2.0 | 1.5 | 2.0 |
| 4 Credibility & restraint | 1.5 | 1.5 | 1.0 | 1.5 | 1.5 |
| 5 Native voice & scannability | 2.0 | 1.5 | 1.5 | 1.5 | 1.5 |
| 6 Action & lasting return | 1.0 | 1.0 | 1.5 | 2.0 | 1.0 |

### Score anchors (apply as a fraction of each dimension's weight)
- **0–30%, clear defect**: a core element is missing, and it triggers distrust or abandonment.
- **50–60%, passable**: formulaic, reads like generic AI or ordinary marketing, with no defect and no highlight.
- **75–85%, professional**: matches a strong overseas column or mature brand content. The target reader finishes it and trusts it.
- **95–100%, benchmark**: strong information gain or resonance, makes the reader want to save or share it, with almost no stop points.

### Web Edition check (separate list, scored inside dimensions 5 and 6)
Go through each item in `seo-geo.md` and mark it present or missing. Also check the keyword choice: did it use the four sources, does it avoid invented data, and does it put new terms first?

---

## Part 3: How to Evaluate
1. **Gates first, by a strong reasoning pass**, with the claim table. Every zero gets a second check.
2. **Control variables.** Both versions get identical source notes and an identical brief (reader, genre, platform, primary action, length range). The skill is the only variable.
3. **Pairwise blind comparison is the main method.**
   - Judge every pair twice with the order swapped (AB, then BA). If both rounds agree, that is a win. If they split, it is a tie.
   - Do not reward length or extra subheads; padding loses points. Keep the two versions within ±25% of each other's length.
   - Absolute scores are diagnostic only.
4. **Reader-persona reading trace.**
   - The judge loads a persona card: who they are, the pain they feel now, their mindset on that channel, and how wary they are of being sold to.
   - The judge marks the reading trace section by section. "Read smoothly" is allowed. Each stop is either a **skim** or a **close**, placed in its band (0–20%, 20–50%, 50–80%, 80–100%), with the points where trust rises or doubt starts.
   - A judgment with a total but no trace is void.
5. **One fixed judge model** for the whole test. Keep the skill as the only variable. Use the same judge across languages, prompted to act as a native reader of each one. Swapped-order judging and the gate claim tables offset same-family bias when writer and judge come from the same model family.
6. **Sample.** Quick check: 4 genres × 2 market languages × 2 source notes = 16 pairs. Release check: 24 pairs or more, including both rich and thin notes.
7. **Release bar for a new skill version.**
   - Gate pass rate ≥95% (compliance 100%).
   - Swapped-order pairwise win rate ≥65% (ties count as half).
   - No genre × language cell below 50%.

---

## Part 4: Real Metrics After Publishing (The Final Standard)
- **Effective read-through**: scroll depth ≥75% **and** active time ≥50% of the expected reading time. Assume 250 English words per minute and 450 Japanese characters per minute. Exclude visits under 10 seconds.
- **Action**: click-through on the primary action, then signup or purchase.
- **Lasting return**: (saves + shares + link copies) ÷ effective readers; quality-reply share (follow-up questions, own cases, substantive discussion); non-brand organic clicks; AI citation rate on a fixed set of 20–30 buyer questions.
- **North-star metric by genre**:
  - Founder/Brand Story: read-through + save/share + brand return visits.
  - Postmortem: read-through + save/share + quality replies.
  - Opinion: save/share + quality replies + citations.
  - Product/Sales: read-through + action CTR and conversion, with no rise in complaints.
- **Windows**:
  - D7: launch pulse (read-through, CTR, shares, replies).
  - D30: long tail and delayed conversion.
  - D90: search ranking, AI citations, brand-search growth.
- **Judging a change**: compare against the median of the same channel and genre. Declare a win only when the north-star metric improves by ≥15% with no guardrail worse off, and only once there are ≥300 effective readers per piece, or ≥2,000 across a batch.
- **Quarterly calibration**: compute the rank correlation between AI scores and real D30 metrics (target ρ ≥0.5). For pieces the AI scored high but real readers abandoned, compare the real drop-off points with the AI's stop points. Then revise the weights, the persona cards, or the skill.
