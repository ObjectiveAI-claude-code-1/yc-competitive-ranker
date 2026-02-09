# yc-competitive-ranker

A vector function that ranks startup ideas by competitive positioning quality, comparing how well each demonstrates strategic awareness of the competitive landscape.

## Overview

This function evaluates YC-style application responses to competitive positioning questions, returning a probability distribution where higher scores indicate stronger competitive positioning quality.

## Input

The function takes an object with an `items` array containing at least 2 startup entries. Each entry has:

- `who_are_competitors`: The founder's response to "Who are your competitors?" - their analysis of the competitive landscape
- `what_company_will_make`: The founder's response to "What will your company make?" - their product/service positioning

## Output

Returns a probability distribution (array of numbers summing to ~1) representing relative competitive positioning quality across the input items.

## Evaluation Dimensions

The function evaluates competitive positioning across 8 dimensions:

### 1. Competitive Existence Acknowledgment
Detects the "no competitors" red flag and evaluates whether alternatives are acknowledged. Key red flags include "we have no competitors" or defining markets so narrowly that competition is excluded.

### 2. Competitor Understanding Depth
The steelman test - assesses genuine understanding of why competitors exist and what they do well. Distinguishes between name-dropping and true comprehension.

### 3. Differentiation Strategic Level
Evaluates whether differentiation is strategic (business model, customer segment, technology) or merely tactical (features, UI, price).

### 4. Differentiation Sustainability
The copyability test - evaluates whether differentiation would survive competitive response. Looks for structural moats vs. temporary advantages.

### 5. Status Quo Competition Recognition
Evaluates awareness of customer inertia as the invisible competitor. Strong founders understand switching costs and the 10x improvement threshold.

### 6. Differentiation-Competition Coherence
Evaluates logical alignment between competitive analysis and stated differentiation. Strong positioning addresses the gaps identified in competitors.

### 7. Competitive Framing Intellectual Honesty
Detects linguistic markers of hubris vs. humility. Dismissive language ("they're just legacy") signals weakness; honest acknowledgment of challenges signals strength.

### 8. Holistic Competitive Positioning Quality
Integrates all dimensions into an overall assessment of strategic maturity.

## Example Usage

```json
{
  "items": [
    {
      "who_are_competitors": "We have no direct competitors. No one else is doing exactly what we're doing.",
      "what_company_will_make": "We're building an AI-powered note-taking app with better features."
    },
    {
      "who_are_competitors": "Direct competitors include Notion, Roam, and Obsidian. Notion excels at team collaboration but is slow for personal knowledge management. Roam pioneered bidirectional linking but has a steep learning curve. We also compete with the status quo: people using scattered Google Docs.",
      "what_company_will_make": "We're building a note-taking tool specifically for researchers who need to connect ideas across papers. Unlike Notion (team-focused) or Obsidian (developer-focused), we integrate directly with academic databases."
    }
  ]
}
```

The second entry would score higher due to:
- Acknowledging specific competitors (vs. claiming none)
- Understanding what competitors do well
- Strategic segment differentiation (researchers)
- Addressing the status quo
- Coherent positioning that addresses identified gaps

## Scoring

Each dimension uses a 5-point scale with weighted scoring, then normalized into a probability distribution to represent relative positioning quality within the comparison set.
