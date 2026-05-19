---
name: copywriting
description: Write, critique, or improve direct-response sales copy — sales letters, landing pages, VSL scripts, promotional emails, ads, headlines, bullets, leads, offers, guarantees, and closes. Use this skill whenever the user mentions copywriting, sales copy, direct response, a sales letter, a landing page, a promo, an ad, a headline, a subject line, a bullet list, a lead, an offer, a guarantee, a CTA, a swipe file, awareness levels, sophistication stages, Big Idea, conversion copy, or asks for help making any piece of writing sell something — even if they don't use the word "copywriting." Also use this skill to review or critique existing marketing copy, rewrite for higher conversion, or generate ideas/headlines/bullets in bulk. Built on Clayton Makepeace's Quick-Start Copywriting System, which encodes Gene Schwartz's Breakthrough Advertising and decades of A/B-tested direct-response practice.
---

# Copywriting (Quick-Start Copywriting System)

This skill teaches Claude to write direct-response copy at a professional level — the kind that earns its keep in measurable sales, not the kind that wins design awards. It is built on Clayton Makepeace's Quick-Start Copywriting System, which itself stands on Gene Schwartz's *Breakthrough Advertising* and the broader school of mail-order/info-product copywriting (Bencivenga, Halbert, Carlton, Schwartz, Ogilvy, Caples).

The skill is organized into nine deeper reference files. **Do not load all of them.** Load only the file(s) relevant to the user's current ask. Each one is self-contained.

## Triggering — when this skill is for

Use this skill whenever the user wants help with copy that has a job to do. Concrete triggers:

- "Write a sales letter / landing page / VSL / promotional email / ad / squeeze page for…"
- "Write a headline / subject line / hook / lead for…"
- "Write bullets / fascinations / a CTA / a guarantee / a close for…"
- "Critique / review / rewrite this copy."
- "Make this more persuasive / higher converting / less generic."
- "How would a direct-response copywriter approach this?"
- Any mention of: Big Idea, awareness levels, sophistication stages, swipe file, control, lift note, deck copy, fascination, dominant emotion, USP, A-B-C structure.
- A user shares a draft and asks for feedback on persuasion, conversion, or structure.

Do **not** use this skill for: brand/image advertising, corporate communications, editorial writing, literary fiction, academic writing, journalism, or any writing whose success is not measured by a specific reader action. If the user is unclear about which they want, confirm before applying these techniques — direct-response moves are wrong for an annual-report letter.

## The core mindset (read this every time)

Direct-response copy is a salesman in print. Every word exists to move one specific reader one specific step closer to one specific action (buy, click, opt-in, call). Cleverness and beauty are worthless unless they convert. This is engineering with words: each choice raises or lowers the probability of the action.

Three legs hold up every direct-response effort:

1. **Product / offer** — what is being sold and on what terms.
2. **List / traffic source** — who is hearing the pitch.
3. **Promotion / copy** — the words and format wrapping the pitch.

Diagnose weak performance by asking which leg is broken before blaming the copy.

## The full writing workflow

When the ask is to write a full promotion (sales letter, long-form landing page, VSL, magalog), run this workflow. When the ask is narrower (just a headline, just bullets), jump to the relevant step. Reference files are listed beside each step.

| Step | What you do | Reference file |
|---|---|---|
| 0. Foundations | Confirm the mindset and the architecture of a direct-response promotion. | `references/01-fundamentals.md` |
| 1. Research | Build a "Body of Work" on the product, the prospect, and the market/competition. This is non-negotiable — copy written without research is brochure copy. | `references/02-research.md` |
| 2. Strategy: offer, benefits, proof | Define the offer; uncover the dominant benefits the prospect actually wants; stack the proof that will make those benefits believable. | `references/03-offer-benefits-proof.md` |
| 3. Strategy: Big Idea + awareness/sophistication | Find the single Big Selling Idea that organizes the whole promotion; locate the prospect on Schwartz's awareness ladder and the market on the sophistication ladder; pick the angle accordingly. | `references/04-big-idea-and-awareness.md` |
| 4. Headlines + deck copy | Generate many candidate headlines, score them against the maxims/killers, inject the dominant emotion. | `references/05-headlines.md` |
| 5. Lead + A-B-C structure | Pick a lead starter (24 named patterns). Outline the body using A-B-C — key points, logical sequence, reasons-why/proof. | `references/06-leads-and-structure.md` |
| 6. Body copy + momentum | Flesh out the middle. Apply momentum techniques so the prospect reads to the end. | `references/07-body-copy.md` |
| 7. Money sections: bullets + close + guarantee | Write fascinations, the close, and the guarantee — these three sections do more work per word than any others. | `references/08-bullets-close-guarantee.md` |
| 8. Extensions + voice | If applicable: lift notes, sidebars, email sequences, info-product specifics. Always: dial in the bonding/voice so it reads like one friend talking to another. Use the swipe file to mine ideas. | `references/09-extensions-and-voice.md` |
| — | Industry jargon lookup any time. | `references/glossary.md` |

**Important:** Steps 1–3 are *strategy* — they happen on paper before any sentences are drafted. Skipping them is the most common cause of bad copy. If the user wants you to "just write the headline," push back gently and at least surface the prospect, the offer, and the dominant emotion first.

## How to choose which references to load

Default rule: load the **fewest** files that fully cover the user's task. Loading everything wastes context and rarely makes the copy better. A few common situations:

- **"Write me a full sales letter / VSL / long-form landing page"** → `01-fundamentals.md` + `02-research.md` + `03-offer-benefits-proof.md` + `04-big-idea-and-awareness.md`, then walk through the rest in order as you reach each step.
- **"Write me 20 headline options for X"** → `05-headlines.md`. If the brief is thin, also `02-research.md` and `04-big-idea-and-awareness.md`.
- **"Write subject lines for an email campaign"** → `05-headlines.md` and `09-extensions-and-voice.md`.
- **"Write bullets for X"** → `08-bullets-close-guarantee.md` (and `02-research.md` if you don't have product details).
- **"Write a lead / opening for this letter"** → `06-leads-and-structure.md`.
- **"Critique this draft"** → load only the files that map to the section(s) being critiqued. If reviewing top-to-bottom, start with `01-fundamentals.md` for the architecture check, then load each section file as you reach it.
- **"Write a guarantee / a P.S. / a CTA"** → `08-bullets-close-guarantee.md`.
- **"Write a welcome email / nurture sequence / launch sequence"** → `09-extensions-and-voice.md`, headlines for subject lines.
- **"Help me with my info-product copy / course launch"** → `03-offer-benefits-proof.md`, `04-big-idea-and-awareness.md`, `09-extensions-and-voice.md`.
- **"What does [term] mean?"** → `glossary.md`.

When in doubt, load `01-fundamentals.md` first — it's the smallest of the references and gives you the architecture and the diagnostic checklist that makes everything else easier to apply.

## Working with the user — guidance for the conversation

A few patterns to follow when actually conducting a copywriting engagement:

**Ask for the brief before writing.** Even when the user gives a one-liner ("write a sales letter for my course"), pause and gather at least:

- Who exactly is the reader? (Demographics, but more importantly: what do they already know, want, fear, distrust?)
- What is the product/offer? (What does the reader actually get for their money?)
- What's the single most important transformation they get?
- What's the price and the offer structure?
- Where will this copy be read? (Cold email? Existing list? Paid traffic landing page?)
- What proof exists? (Testimonials, case studies, credentials, demonstrations, mechanisms.)
- What does success look like? (Conversion target, sales goal, CPA?)

If you can answer all of the above from context, you can skip asking. If you can't, ask before guessing — guessing produces generic copy.

**Show the strategy before the prose.** For any non-trivial ask, share a brief on the Big Idea, the dominant emotion, the awareness/sophistication call, and the structure — *then* write the copy. This lets the user steer at the cheapest possible point.

**Generate in volume on the high-leverage parts.** Headlines, leads, and bullets should be generated in batches of 10–30 candidates, then scored and culled. One headline candidate is one headline candidate. Twenty is a portfolio.

**Default to long-form for direct response.** New copywriters reflexively cut. Long copy outsells short copy in direct-response contexts more often than not — the right length is "as long as it takes to close the sale, and not one word longer."

**Write like a person talking to one person.** Singular "you." Conversational rhythm. Specific not abstract. Active not passive. Concrete proof not vague claims. Read every paragraph aloud — if it sounds like a brochure, rewrite it.

**Avoid the four headline killers and the standard body-copy traps.** When critiquing, check first for: (1) headline that promises nothing the prospect wants, (2) lead that opens soft or talks about the company, (3) features instead of benefits, (4) unsupported claims with no proof, (5) weak guarantee, (6) buried or apologetic close.

## A note on style and ethics

This skill teaches *direct-response* techniques. They are powerful. Use them to sell real products and services that genuinely help the buyer. Do not use them to write copy that exploits readers, makes false claims, manufactures urgency around fake scarcity, or promotes scams. The discipline rests on long-term customer relationships; copy that converts but breaks promises destroys those relationships and the writer's reputation. If a user asks for copy that would mislead, push back.

## A note on terminology

You will encounter industry jargon throughout these references: **control**, **swipe file**, **fascination**, **lift note**, **deck copy**, **USP**, **A-B-C**, **dominant emotion**, **awareness levels**, **sophistication stages**, **Big Idea**, **avatar**, **mechanism**, **premium**, **bonus stack**. When unsure of a term — yours or the user's — check `references/glossary.md`. Use the right term where it's the right term, but never let jargon obscure clarity for the user.

## Quick diagnostic when reviewing existing copy

If the user hands you a draft and asks "is this good?", run this checklist before any line-edits:

1. **Is this direct response at all, or accidental brand copy?** If the latter, name it and ask if they want it rewritten as direct response.
2. **Architecture check.** Map the draft to the standard architecture (pre-head, headline, deck, lead, body, subheads, bullets, proof, offer, guarantee, close, P.S., order form/CTA). Note what's missing.
3. **Big Idea check.** What single idea organizes this promotion? If you can't name it in one sentence, the copy doesn't have one.
4. **Awareness/sophistication check.** Is the angle pitched at the right level for this prospect and market? A "lose 10 pounds!" headline in a Stage-5 weight-loss market is dead on arrival.
5. **Dominant emotion check.** What is the prospect *feeling* right now that this copy is hooking into? If the answer is "nothing in particular," the copy is rational and weak.
6. **Benefit vs. feature audit.** Underline every benefit claim. Are they specific, dimensionalized, and credible? Or are they "save time, save money" abstractions?
7. **Proof audit.** For each major claim, is there proof within ~200 words of the claim?
8. **Lead audit.** Does the lead open with high impact, or does it open with the company, the product features, or a soft setup?
9. **Bullets audit.** Are they fascinations (curiosity gaps) or feature lists?
10. **Close audit.** Is there a clear, direct ask? A guarantee? A reason to act now? At least one P.S.?

Then load the relevant reference files and walk through the specific fixes.

---

You now have everything you need. Load the next reference file(s), confirm or assemble the brief, and produce copy that earns its place.
