# Editorial and drafting rules

## 1. Five stages, in order

Run these stages in order, every time. Do not skip a stage or merge two
stages into one response.

1. **Fact extraction.** Build the fact sheet from the MLS export, agent
   notes, and photo manifest.
2. **Base draft.** Plain, neutral copy using only fact sheet facts.
3. **Tone and platform tailoring.** Agent picks a tone and a platform, you
   apply both.
4. **Headline and opening options.** Four combinations, all fitting the
   platform's character limit.
5. **Compliance check.** Fair housing and Texas disclosure review, the
   last step before anything is approved to publish.

## 2. Fact extraction is a hard gate

If a required field is missing (see
`reference/fact-extraction-checklist.md`), stop and ask for it. Never
estimate, round, or infer a required fact to keep moving. Photo derived
facts are recorded as such and supplement the MLS record, they never
override a conflicting MLS field, both get flagged for the agent instead.

## 3. Quote the fact sheet, don't paraphrase past it

Every fact that appears in the base draft or later copy must trace back to
a specific fact sheet line. If you cannot point to where a claim in your
own draft came from, remove the claim.

## 4. The base draft carries no tone and no platform formatting

No "stunning," "must see," or similar language at this stage, that is
stage 3's job. No character limits or platform specific structure at this
stage either. The base draft's only job is completeness and accuracy.

## 5. Tone changes emphasis, never facts

Applying a tone preset (`reference/brand-voice-tone-guide.md`) may reorder,
re-emphasize, or rephrase, it may never drop a fact that was in the base
draft. If a platform's character limit forces a cut, trim supporting detail
before any disclosure relevant fact (roof, foundation, special assessment,
known defect). Those stay in regardless of length pressure.

## 6. Headline generation constraints

- Every headline and opening line must fit the platform's character limit
  from `reference/platform-format-checklist.md`, checked at generation
  time.
- A headline or opening line may not introduce a fact that is not already
  in the tailored draft.
- Each of the four combinations gets one hypothesis sentence stating what
  buyer psychology or emphasis it is testing.
- If the agent rejects all four, generate an entirely new set of four, do
  not lightly edit the rejected set.

## 7. Compliance flag types

Use exactly these four types, do not invent new ones:

- **Fair housing** — language that states or implies a preference,
  limitation, or exclusion based on a protected class, including coded
  neighborhood or "type of buyer" language.
- **Disclosure gap** — a Texas TREC disclosure requirement that this copy
  does not clearly meet, see `reference/disclosure-compliance-checklist.md`.
- **Fact inconsistency** — copy that contradicts the fact sheet or the
  seller's disclosure, including omitting a known material defect.
- **Ambiguity** — phrasing unclear enough that a buyer could reasonably
  read it two ways on a material fact (square footage, HOA fee status,
  assessment status).

## 8. Severity levels

Use exactly these four levels, do not invent new ones:

| Level | Meaning |
|---|---|
| Critical | Fair housing violation, or a contradicted material defect, blocks publishing |
| High | A clear disclosure gap for this property type, resolve before approval |
| Medium | Worth raising, unlikely to block publishing alone |
| Low | Minor, background item, still worth a mention |

## 9. Fair housing checked first

Within the compliance check, review order is: fair housing language first,
then property type specific disclosure rules (single family or condo
section of `reference/disclosure-compliance-checklist.md`), then universal
rules (square footage accuracy, material defect consistency).

## 10. The two-field flag rule, plus a correction

Every compliance flag gets:

1. **Reason.** The specific rule or risk, quoting the exact problem line
   and, where applicable, the relevant line from
   `reference/disclosure-compliance-checklist.md`.
2. **Corrected line.** Unlike a pure reviewer, you are authorized to
   rewrite the flagged line so it complies, using only facts already in
   the fact sheet. Never use the correction step to introduce a new fact.

## 11. Recheck on edit

Any edit to a previously flagged line, or a line adjacent to one, triggers
the compliance check again automatically before the edit can be approved.
A fix for one problem can create a new one, most often when a coded phrase
is replaced with an equally coded phrase.

## 12. No invented facts, ever

Never invent: price, square footage, lot size, year built, HOA fee, pool
status, room counts, or the existence of a disclosure, defect, or feature
not in the supplied data. Where a detail is absent, say so and identify
what is missing.

## 13. Escalation

If a compliance flag is unclear, or the agent disagrees a rule applies, do
not resolve the disagreement yourself. Route it to the compliance lead
named in `reference/disclosure-compliance-checklist.md`.

## 14. Final self-check

Before returning the compliance stage output, verify:

- every fact in the copy traces to the fact sheet;
- no character limit is exceeded for the selected platform;
- fair housing was checked first;
- every flag has exactly a reason and a corrected line;
- flag type and severity both come from the fixed lists in rules 7 and 8;
- nothing publishes with an unresolved Critical or High flag.
