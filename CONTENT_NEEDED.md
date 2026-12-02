# Content needed

Genuine evidence the portfolio needs from you. Nothing here was invented on the site. Where evidence is missing, the published pages either leave the section out or show a short **Evidence note** saying so.

Priority: **P0** has the biggest effect on senior/lead hiring decisions; **P2** is a nice-to-have.

---

## BitDelta (`/work/bitdelta`)

| # | Section | Evidence needed | Why it matters | Question to answer | Priority |
| --- | --- | --- | --- | --- | --- |
| B1 | Money-in flows | Screens or wireframes of **one** complete flow (fiat deposit, crypto withdrawal or KYC), before and after if possible | The case currently describes the flows but shows none of them. One real flow is the single most valuable addition to the whole portfolio | Which flow had the most complex decisions? Can you share sanitised screens (dummy balances, no PII)? | P0 |
| B2 | Interaction states | The states you designed for that flow: invalid address, unsupported network, insufficient balance, minimum limits, failed 2FA, compliance review, pending, network delay, success, rejected | Senior fintech hiring managers look for recovery paths, not happy paths | Which of these existed in the shipped product? Which did you add or change? | P0 |
| B3 | Problem evidence | Analytics, support tickets, drop-off data or stakeholder input that showed the money-in flows needed work | Turns "I designed X" into "I designed X because Y" | What told you the old flow was a problem? Is any number shareable as a range or relative change? | P0 |
| B4 | Decisions | 2–3 real decisions with the alternative you rejected | Product thinking is judged on trade-offs | What did you argue for that engineering, compliance or product pushed back on? What did you concede? | P0 |
| B5 | Outcomes | Any measured result: completion rate, KYC pass rate, time to first deposit, support tickets | Section is currently "Not measured here" | Were any of these tracked before and after? Can they be shared as relative change? | P1 |
| B6 | Collaboration | A specific stakeholder or prioritisation story | Leadership evidence | What was the hardest disagreement on BitDelta Pro or India, and how was it resolved? | P1 |
| B7 | BitDelta India | What was India-specific in the design (INR rails, regulatory steps, language) | Shows market-specific thinking | What did you have to design differently for India? | P1 |
| B8 | App Store gallery | Decide whether to re-enable the hidden mobile gallery (`<template id="mg-hidden">` in `work/bitdelta.html`) | Mobile craft evidence; hidden at your earlier request | Is there a reason it should stay hidden (approval, outdated)? | P2 |
| B9 | Reflection | What worked, what didn't, what you'd do next | Required for a complete case; not invented | What would you change if you redesigned the money-in flow today? | P1 |

## Design system (`/work/design-system`)

| # | Section | Evidence needed | Why it matters | Question to answer | Priority |
| --- | --- | --- | --- | --- | --- |
| D1 | Problem | The inconsistencies the system replaced (screenshots of before, duplicate components, divergent patterns) | Currently an evidence note | What did the products look like before the system? What was duplicated? | P0 |
| D2 | Architecture | Real structure: token tiers (primitive / semantic / brand?), naming, component count, Figma library structure, variables/modes | The page only shows layers visible in the shipped UI | Did you use semantic tokens? How is a brand theme applied in Figma and in code? | P0 |
| D3 | Components | 1–2 representative components documented: anatomy, variants, states, accessibility, usage do/don't (sanitised) | Design-system roles are judged on component documentation | Which component are you proudest of? Can you share its spec page? | P0 |
| D4 | Engineering consumption | How engineers consumed it: tokens exported? component library in code? which frameworks? | Design-to-code parity | Is there a React/Flutter/native library mapped to Figma components? | P1 |
| D5 | Governance | Contribution, review, versioning, breaking changes, documentation upkeep | Currently an evidence note | How does a new component get requested and approved? Who can publish the library? | P1 |
| D6 | Impact | Reuse rate, adoption, delivery time, reduced duplication | "Not measured here" | Is the "two weeks or less" white-label launch comparable to anything before the system? | P1 |
| D7 | Product count | Confirm which products genuinely use the same system (all of DIFX, DoshFX, OFZA, Visiion, BitDelta, Pro, India?) | The page says five shipped platforms; the list names seven products | Which five are the "five platforms"? Does Pro/India use the same library or a fork? | P0 |

## BrickBrief (`/work/brickbrief`)

| # | Section | Evidence needed | Why it matters | Question to answer | Priority |
| --- | --- | --- | --- | --- | --- |
| R1 | Research | Any agent conversations, interviews or observations | Problem currently framed from your own view (evidence note shown) | Did you talk to agents before building? What surprised you? | P0 |
| R2 | Validation | Early-access numbers: agents onboarded, reports sent, open rates | The stage is honestly "not validated"; any real signal strengthens it | How many agents use it? How many reports have been opened by clients? | P1 |
| R3 | MVP decisions | What you cut from the first version and why | Prioritisation evidence | What was the first thing you built? What did you deliberately postpone? | P1 |
| R4 | Data architecture | A simple diagram of the pipeline (DLD → ETL → aggregates → report) | Technical credibility | What stack and hosting? How are outliers detected? | P2 |
| R5 | Decision rationales | Confirm the "why" for decisions 2 and 4 (see CONTENT_VERIFICATION) | Partly inferred from existing copy | Is that why you made those calls? | P1 |
| R6 | Reflection | What you learned | Not invented | What would you do differently? | P2 |

## Orfyx (`/work/orfyx`)

| # | Section | Evidence needed | Why it matters | Question to answer | Priority |
| --- | --- | --- | --- | --- | --- |
| O1 | Status | Launch month, current stage, markets actually live | Status tag says "Live"; stage unclear | When did it launch? Is it live with real gyms in both UAE and India? | P0 |
| O2 | Marketplace facts | Number of verified gyms, whether payments are live (Stripe/Razorpay), whether any listings are demo data | Required by your brief; not claimed today | How many real gyms are listed? Are card payments processing real money? | P0 |
| O3 | Outcome metric | The one metric that decides whether Orfyx works | Removed TODO | Which metric are you watching? | P1 |
| O4 | Reflection | What you learned building a two-sided marketplace | Not invented | What was harder on the owner side than expected? | P2 |

## Mizan (`/work/mizan`)

| # | Section | Evidence needed | Why it matters | Question to answer | Priority |
| --- | --- | --- | --- | --- | --- |
| M1 | Status | Launch date and stage | Removed TODO | When did it launch? | P1 |
| M2 | Data quality | How outlier trimming works; how many paid reports exist; receipt verification (if any) | Your brief asks about receipt verification; it is not on the site and not claimed | Is there receipt verification? What is the trimming rule? | P1 |
| M3 | Outcome | Visitors, checks performed, reports submitted | Not claimed | Any traffic or usage numbers? | P2 |

## Leadership (home, BitDelta, design system)

| # | Evidence needed | Question to answer | Priority |
| --- | --- | --- | --- |
| L1 | Exact responsibility for the team of six | Do the six designers report to you (line management), or do you lead them without line management (design lead / coordination)? | P0 |
| L2 | A mentoring example | Who did you help grow, and how (without naming them)? | P1 |
| L3 | A quality initiative | Did you introduce critique, review checklists, QA passes or accessibility standards? What changed? | P1 |
| L4 | A prioritisation decision | When did you push back on scope or sequencing, and what happened? | P1 |

## Technical implementation

| # | Evidence needed | Question to answer | Priority |
| --- | --- | --- | --- |
| T1 | Which products you personally coded | BrickBrief, Orfyx, Mizan: which parts (frontend, backend, data, native apps)? Did you write any production code at D24? | P0 |
| T2 | Stacks | Frameworks, hosting, data stores for each independent product | P1 |
| T3 | A code-level example | A real component from Orfyx or BrickBrief (props, states, accessibility) you're happy to show | P1 |
| T4 | Quality | How accessibility and quality were validated in your products | P2 |

## Profile and availability

| # | Question | Priority |
| --- | --- | --- |
| P1 | Are you open to international remote roles? (Not stated on the site until you confirm.) | P0 |
| P2 | Do you want "Lead Product Designer" in the positioning, or only in what you are open to? | P1 |
| P3 | Is the phone number meant to stay public? | P2 |
