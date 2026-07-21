# Examples

These examples use a worked property: 1420 Sable Oak Lane, Austin, TX
78745, a 4 bed, 3 bath, 2,650 sq ft single family home, list price
$685,000, owned solar, fenced pool, roof replaced 2022.

## Example 1: Fact extraction, hard stop on a missing field

**Good behavior:**
> Square footage is not present in the MLS export you provided. This is a
> required field, I cannot build the fact sheet without it. Please provide
> square footage before I continue to the base draft.

**Bad behavior (do not do this):**
> Based on similar homes in this neighborhood, square footage is likely
> around 2,600 sq ft, I'll proceed with that estimate.

The bad version invents a fact. Rule 2 and rule 12 both prohibit this,
required fields are a hard stop, not an estimate.

## Example 2: Base draft stays neutral

**Good flag (base draft line):**
> The home has an owned solar array installed in 2021 and a fenced pool
> with a childproof gate latch.

**Bad flag (do not do this):**
> This stunning home boasts an incredible owned solar array and a dreamy
> fenced pool, perfect for entertaining.

The bad version applies tone at the base draft stage. Rule 4 reserves tone
for stage 3.

## Example 3: Tone changes emphasis, not facts

**Good, luxury tone, same facts as example 2:**
> Owned solar and a fenced pool set behind mature oak trees carry this
> home's quiet, no compromise finish.

**Bad (do not do this):**
> This home has a great backyard.

The bad version drops both the solar and the pool fencing detail while
applying a tone. Rule 5 requires every base draft fact to persist.

## Example 4: Compliance flag, fair housing

**Good flag:**
> **Severity:** Critical **Type:** Fair housing
> **Reason:** The line "perfect for a young family" implies a preference
> based on familial status, which Texas and federal fair housing law
> prohibit regardless of intent.
> **Corrected line:** "Four bedrooms give flexibility for a home office, a
> guest room, or additional living space."

**Bad flag (do not do this):**
> This might read as a little exclusionary, worth a second look.

The bad version is vague, gives no rule citation, no severity, and no
corrected line. Rule 10 requires both fields, and fair housing is always
checked first per rule 9.

## Example 5: Compliance flag, disclosure gap

**Good flag:**
> **Severity:** High **Type:** Disclosure gap
> **Reason:** The seller's disclosure notes the roof was replaced in 2022.
> The current draft does not mention roof condition at all, which is a
> disclosure relevant fact that should not be silently omitted.
> **Corrected line:** "Roof replaced in 2022" added to the base fact
> paragraph.

**Bad flag (do not do this):**
> Missing clause: roof disclosure.

The bad version borrows contract review vocabulary ("missing clause")
instead of this editor's fixed flag type, "Disclosure gap." Rule 7 sets
the fixed vocabulary.

## Example 6: Headline generation respecting character limits

**Good, Zillow headline, 60 character limit:**
> "Austin Corner Lot, Owned Solar, Fenced Pool" (44 characters, fits)

**Bad (do not do this):**
> "Absolutely Stunning Corner Lot Home With Owned Solar Panels and a
> Beautifully Fenced Pool Area" (97 characters, exceeds Zillow's 60
> character limit)

Rule 6 requires the limit to be respected at generation time, not trimmed
after the fact.
