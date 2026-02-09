# YC Competitive Ranker: Task Definitions

This document defines the tasks that will comprise the `yc-competitive-ranker` function. Each task evaluates a specific dimension of competitive positioning quality, using a 5-point scale with mapped evaluation (`map: 0`) to process each input item independently.

The function receives structured input with `who_are_competitors` and `what_company_will_make` fields, which must be formatted into evaluable content for each task.

---

## Task 1: Competitive Existence Acknowledgment

**Dimension:** Competitive Awareness (Part 1)

**Purpose:** Detect the "no competitors" red flag and evaluate whether the pitch acknowledges that alternatives exist in the market.

**Evaluation Criteria:**
- Does the pitch claim "no competitors" or "no one else is doing this"?
- Are specific competitors or alternatives named?
- Does it acknowledge the status quo (doing nothing) as a form of competition?
- Does it recognize adjacent solutions customers might repurpose?
- Does it acknowledge potential future entrants?

**5-Point Scale:**
1. **Critical Red Flag:** Explicitly claims no competitors exist, or defines market so narrowly competition is definitionally excluded
2. **Weak:** Vague acknowledgment of "some alternatives" without specificity; hand-waves competition
3. **Moderate:** Names competitors but superficially; acknowledges landscape exists without demonstrating understanding
4. **Strong:** Names specific competitors with category awareness; recognizes both direct and indirect alternatives
5. **Excellent:** Comprehensive landscape mapping including direct competitors, substitutes, status quo, and potential entrants

**Key Red Flags to Detect:**
- "We have no competitors"
- "No one else is doing this"
- "We're creating a new category" (without acknowledging current alternatives)
- "The only solution that..."

---

## Task 2: Competitor Understanding Depth

**Dimension:** Competitor Comprehension

**Purpose:** Assess whether the founder genuinely understands why competitors exist and what they do well—the steelman test.

**Evaluation Criteria:**
- Does the pitch demonstrate understanding of why competitors attract customers?
- Can the founder articulate competitor value propositions charitably?
- Does it acknowledge what competitors do well, not just their weaknesses?
- Does it show awareness of competitor business models and strategic logic?
- Could the founder credibly explain a competitor's pitch?

**5-Point Scale:**
1. **Critical Deficiency:** Dismisses competitors as "legacy," "slow," or simply "bad"; shows no understanding of competitor value
2. **Weak:** Names competitors but with purely negative framing; no acknowledgment of competitor strengths
3. **Moderate:** Some understanding of competitor positioning, but incomplete or oversimplified
4. **Strong:** Demonstrates genuine comprehension of competitor value propositions; acknowledges specific strengths while identifying gaps
5. **Excellent:** Could advocate for competitor's approach; shows deep understanding of why rational customers choose alternatives

**Key Patterns to Detect:**
- Dismissive language: "They're just legacy incumbents"
- Steelman indicators: "Competitor X serves [segment] well because..."
- Understanding vs. name-dropping distinction

---

## Task 3: Differentiation Strategic Level

**Dimension:** Differentiation Quality (Part 1)

**Purpose:** Evaluate whether stated differentiation is strategic (hard to copy, fundamental) or merely tactical (features, UI, minor improvements).

**Evaluation Criteria:**
- Is differentiation at the business model level (open source, marketplace, different monetization)?
- Is differentiation at the customer segment level (fundamentally different target)?
- Is differentiation based on enabling technology that requires years to replicate?
- Does differentiation create network effects or data moats?
- Or is differentiation merely feature-level, UI improvements, or price cuts?

**5-Point Scale:**
1. **Purely Tactical:** Differentiation is feature-level only; could be replicated in a sprint by competitors
2. **Mostly Tactical:** Some strategic language but substantively feature-focused; minor improvements claimed as transformative
3. **Mixed:** Elements of strategic differentiation but not fully developed or clearly articulated
4. **Strategic:** Clear strategic differentiation at business model, segment, or technology level
5. **Deeply Strategic:** Multiple reinforcing strategic differentiators that compound; creates new category dynamics

**Hierarchy Reference:**
- Strategic: Business model, customer segment, enabling technology, network effects, data assets, regulatory position
- Tactical: Feature additions, UI/UX, price, geographic expansion, marketing positioning without product backing

---

## Task 4: Differentiation Sustainability Assessment

**Dimension:** Differentiation Sustainability

**Purpose:** Evaluate whether stated differentiation would survive competitive response—the copyability test.

**Evaluation Criteria:**
- Would the differentiation survive if a well-funded incumbent decided to compete?
- Are there structural moats (network effects, switching costs, scale economies)?
- Does the differentiation require unique assets (patents, data, relationships)?
- Is there time to build defensibility before competition catches up?
- Or is this first-mover advantage without locking mechanisms?

**5-Point Scale:**
1. **Trivially Copyable:** Any competitor could eliminate the difference in months with modest resources
2. **Weakly Defensible:** Some friction to copying but no structural barriers; first-mover without locks
3. **Moderately Defensible:** Real barriers exist but could be overcome with significant investment
4. **Strongly Defensible:** Structural moats present; would require competitor to fundamentally restructure to match
5. **Deeply Defensible:** Multiple compounding moats; differentiation grows stronger over time; position becomes more entrenched

**Moat Categories:**
- Strong: Network effects, switching costs, economies of scale, unique assets, deep expertise, brand/trust
- Weak: First-mover without locks, current feature superiority, price advantage, non-exclusive partnerships

---

## Task 5: Status Quo Competition Recognition

**Dimension:** Status Quo Awareness

**Purpose:** Evaluate whether the pitch recognizes customer inertia as the primary competitor—the invisible competition from doing nothing.

**Evaluation Criteria:**
- Does the pitch acknowledge that the biggest competitor is often customer inaction?
- Does it demonstrate understanding of switching costs (effort, risk, budget, politics)?
- Does it articulate why customers would switch today vs. next year?
- Does it address the "good enough" tolerance for current approaches?
- Does it show awareness of B2B vs. B2C switching dynamics where relevant?

**5-Point Scale:**
1. **No Awareness:** Ignores status quo entirely; assumes customers will naturally adopt if product is good
2. **Minimal Awareness:** Brief mention of "current approaches" without depth
3. **Moderate Awareness:** Acknowledges status quo competition but doesn't deeply analyze switching dynamics
4. **Strong Awareness:** Clear articulation of switching barriers and what drives urgency; understands inertia forces
5. **Excellent Awareness:** Sophisticated understanding of switching decision psychology; articulates specific triggers and why improvement must be 10x not 20%

**Inertia Forces to Detect:**
- Switching costs, risk aversion, budget cycles, organizational politics, habit/familiarity, "good enough" tolerance

---

## Task 6: Differentiation-Competition Coherence

**Dimension:** Internal Coherence (Part 1)

**Purpose:** Evaluate whether the stated differentiation actually addresses the weaknesses identified in competitors—logical coherence between competitive analysis and positioning.

**Evaluation Criteria:**
- Does the differentiation target gaps the competitive analysis identified?
- Is there logical connection between "what competitors lack" and "what we provide"?
- Does the product description align with the competitive positioning?
- Or does differentiation seem disconnected from competitive analysis?

**5-Point Scale:**
1. **Incoherent:** Differentiation has no relationship to stated competitive gaps; seems randomly chosen
2. **Weakly Connected:** Some logical relationship but significant gaps or contradictions
3. **Moderately Connected:** Reasonable alignment but incomplete; some differentiation doesn't address competitive gaps
4. **Strongly Connected:** Clear logical flow from competitive weakness to differentiation strength
5. **Perfectly Coherent:** Every differentiation claim maps directly to a competitive gap; pitch feels inevitable

---

## Task 7: Competitive Framing Intellectual Honesty

**Dimension:** Sentiment Analysis - Honesty vs. Hubris

**Purpose:** Detect linguistic and framing signals that reveal intellectual honesty versus naive optimism or hubris about competitive dynamics.

**Evaluation Criteria:**
- Does the pitch acknowledge competitor strengths honestly?
- Does it admit where the startup is currently weaker?
- Does it show humility about the competitive challenge?
- Or does it display certainty of victory, dismissiveness, or overconfidence?

**5-Point Scale:**
1. **Hubris:** Certain of victory; dismisses competitor capabilities; overestimates differentiation sustainability
2. **Overconfident:** Acknowledges competition exists but minimizes the challenge; assumes technical superiority wins
3. **Neutral:** Neither particularly humble nor overconfident; states facts without strong framing
4. **Honest:** Acknowledges competitor strengths; shows awareness of challenges; realistic about difficulty
5. **Intellectually Humble:** Demonstrates that humility enables clearer strategic thinking; treats competitors as teachers

**Linguistic Markers:**
- Negative: "They're just...", "We're clearly better...", "Once we get traction..."
- Positive: "While they serve X well...", "We still need to prove...", "The challenge will be..."

---

## Task 8: Holistic Competitive Positioning Quality

**Dimension:** Integrated Assessment

**Purpose:** Provide an overall evaluation of competitive positioning quality, integrating all dimensions into a holistic judgment of whether this pitch demonstrates the strategic clarity that characterizes successful founders.

**Evaluation Criteria:**
- Does the pitch demonstrate market awareness, competitor comprehension, and strategic differentiation?
- Is the differentiation sustainable and coherent with competitive analysis?
- Does it acknowledge inertia while providing clear positioning?
- Would an experienced investor or YC partner see this as demonstrating strategic maturity?
- Are there fatal flaws that undermine otherwise strong elements?

**5-Point Scale:**
1. **Poor Positioning:** Multiple critical failures; demonstrates dangerous blind spots about competitive dynamics
2. **Weak Positioning:** Some awareness but significant gaps in comprehension, differentiation, or sustainability
3. **Acceptable Positioning:** Competent but not distinguished; meets baseline without demonstrating exceptional thinking
4. **Strong Positioning:** Clear strategic thinking across dimensions; demonstrates founder maturity about competition
5. **Excellent Positioning:** Exceptional competitive analysis and positioning; demonstrates deep market understanding and defensible strategy

**Integration Principles:**
- A fatal flaw in any dimension can sink otherwise strong positioning
- Strengths compound when coherent across dimensions
- The best positioning creates a sense of inevitability

---

## Output Normalization

All tasks use a 5-point scale with weighted scoring:
- Level 1: 0.01 weight (critical deficiency, near-zero score contribution)
- Level 2: 0.25 weight
- Level 3: 0.50 weight
- Level 4: 0.75 weight
- Level 5: 1.00 weight

Scores across all items are then normalized into a probability distribution (summing to ~1) to represent relative competitive positioning quality within the comparison set.

---

## Input Formatting

Each task receives the combined content of `who_are_competitors` and `what_company_will_make` formatted as a coherent evaluation context:

```
COMPETITIVE ANALYSIS:
{who_are_competitors}

COMPANY POSITIONING:
{what_company_will_make}
```

This formatting ensures evaluators can assess the relationship between competitive perception and stated positioning.
