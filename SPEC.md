Create a vector function that ranks startup ideas by competitive positioning quality.

Input schema:
- type: object with 'items' property
- items: array of objects with minItems: 2
- Each object has: who_are_competitors (string), what_company_will_make (string)

This is a vector function that outputs a probability distribution (array of numbers summing to ~1).

Evaluate competitive positioning across dimensions:
1. Competitive Awareness - Does the pitch acknowledge alternatives exist (not 'no competitors')?
2. Competitor Comprehension - Genuine understanding of why competitors exist and what they do well?
3. Differentiation Quality - Is differentiation strategic (business model, technology) or merely tactical (features)?
4. Differentiation Sustainability - Could the difference be easily copied, or is it structural?
5. Status Quo Awareness - Does it address competition from customer inertia (doing nothing)?

Use multiple vector.completion tasks with mapped evaluation (map: 0). Each task should use a 5-point scale. Normalize scores into a probability distribution.