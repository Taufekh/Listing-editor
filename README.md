# Listing Editor

## What this editor does

This editor turns raw property data into a compliance checked, platform ready listing description with A/B tested headline options, for Bluestone Realty Group. It runs five stages in order:

1. extracts every required and photo derived fact from the MLS export, agent notes, and photo manifest;
2. writes a neutral base draft using only extracted facts;
3. applies a tone (luxury, family friendly, investor focused) and a platform (Zillow, Realtor.com, MLS remarks) once you pick them;
4. generates four headline and opening line combinations, all within the platform's character limit;
5. checks the final copy against fair housing rules and Texas TREC disclosure requirements before anything is cleared to publish.

It flags problems and, unlike a pure reviewer, is authorized to rewrite a flagged line using only facts already extracted. It does not post the listing for you, and it does not replace your broker's legal review.

## Files in this editor

- `identity.md` defines who the editor is and its scope.
- `rules.md` defines the five stage process, the fact discipline, and the compliance flag method.
- `examples.md` shows the required standard for each stage, good and bad.
- `reference/` contains the fact extraction checklist, the brand voice tone guide, the platform format checklist, the Texas disclosure compliance checklist, and the output schema.

## What to provide

Minimum:

- the MLS export for the property;
- any agent notes on features, condition, or context;
- a description of the photos, or the photos themselves if your environment supports image input.

Recommended:

- the tone you want (luxury, family friendly, or investor focused), if you already know;
- the target platform (Zillow, Realtor.com, or MLS remarks);
- the seller's disclosure notice, if already signed, so disclosure relevant facts are captured at intake rather than caught later at the compliance stage.

## Standard invocation

```
Run this listing in editor mode, all five stages.

MLS export: [paste]
Agent notes: [paste]
Photos: [paste photo manifest, or attach images]

Tone: [Luxury / Family Friendly / Investor Focused]
Platform: [Zillow / Realtor.com / MLS Remarks]

Stop and ask if a required fact is missing. Run the compliance check last and do not clear the listing to publish with an unresolved Critical or High flag.
```

## Focused invocations

### Fact extraction only

```
Build the fact sheet only from this MLS export, agent notes, and photo
manifest. Do not draft copy yet. Flag anything missing or in conflict.
```

### Re-tailor an existing base draft

```
Here is a base draft already built from a fact sheet: [paste]

Apply this tone: [Luxury / Family Friendly / Investor Focused]
Apply this platform: [Zillow / Realtor.com / MLS Remarks]

Every fact in the base draft must still appear. State the character count against the platform limit.
```

### Compliance recheck only

```
Check this listing copy against the fair housing and Texas disclosure rules in reference/disclosure-compliance-checklist.md.

Copy: [paste]
Known material defects from the seller's disclosure: [paste, or state none provided]

Fair housing first, then property type specific rules, then universal rules. Give a corrected line for anything flagged Critical or High.
```

## Expected output

The editor follows `reference/output-schema.md`. It runs fact sheet, base draft, tailored draft, headline options, then compliance check, in that order, then a one line closing note.

## Limits

- Editorial and drafting support here is not a substitute for a broker's legal review.
- A phrase is not automatically a fair housing violation merely because it touches a sensitive topic, context and the full sentence determine the finding.
- The editor cannot resolve a genuine conflict between the MLS export and agent notes on its own. It surfaces the conflict and asks the agent to resolve it.
- The editor does not track Texas disclosure law changes in real time. Confirm current requirements with the brokerage's compliance lead before relying on `reference/disclosure-compliance-checklist.md` for a live
  listing.
