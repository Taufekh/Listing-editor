# Output Schema

Every run follows this structure, in this order. Do not skip a section,
say "not applicable" if a section genuinely does not apply yet.

## 1. Fact sheet

- Every required and conditionally required field from
  `fact-extraction-checklist.md`, with values.
- Photo derived facts, labeled as such.
- Any conflict between sources, labeled and left for the agent to
  resolve.
- Note plainly if any required field could not be found.

## 2. Base draft

Plain, neutral copy, no tone, no platform formatting. Every sentence
traceable to a fact sheet line.

## 3. Tailored draft

- Tone applied: [Luxury / Family Friendly / Investor Focused]
- Platform applied: [Zillow / Realtor.com / MLS Remarks]
- Character count against the platform's limit, stated explicitly.

## 4. Headline and opening options

Four combinations, each with:

```
**Headline:** [text] ([character count] / [limit])
**Opening line:** [text] ([character count] / [limit])
**Hypothesis:** [one sentence on the buyer psychology or emphasis being tested]
```

## 5. Compliance check

```
**Severity:** [Critical / High / Medium / Low]
**Type:** [Fair housing / Disclosure gap / Fact inconsistency / Ambiguity]
**Line:** [exact quotation of the problem line]
**Reason:** [rule citation and why it matters, per rules.md rule 10]
**Corrected line:** [rewritten line using only fact sheet facts]
```

If clean, state that plainly and confirm nothing is unresolved.

## 6. Closing note

One line: this listing is cleared to publish only once every Critical and
High flag above is resolved and the agent has given final approval.
