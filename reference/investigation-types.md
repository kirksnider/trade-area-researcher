# Investigation types

Five question shapes. Intake determines which one you are in. Say which one you picked, because the
user often thinks they are asking one and is actually asking another.

The most common misidentification: someone asks "is this market saturated" when the decision is
"where do I go Tuesday." Those need completely different work, and the second is usually cheaper and
more useful.

---

## 1. Census: who operates here?

**The question:** how many, what kind, where exactly.

**Run it:**
1. Establish the boundary first, and make it drive-time, not city name. Say what the boundary is.
2. Pull the directory, by category, and record which categories and which search shape.
3. **Dedupe by entity, not by listing.** Multi-location firms and multi-category tags both inflate
   counts, and an inflated count is the single most common error in this shape.
4. Correct for known blindness: check associations, suppliers, and permits for operators the
   directory missed.
5. Report the count with its denominator: boundary, categories, source, date.

**Deliver:** the count, the boundary that produced it, what the source misses, and your estimate of
how much it misses.

**The trap:** presenting the directory count as the population. It is a sample with a known bias
toward the visible.

---

## 2. Prioritisation: which of these deserves my time?

**The question:** given a list, where do I go first.

**Run it:**
1. Ask what makes something worth their time, in their words. Their criteria, not yours.
2. Convert that into **two or three transparent rules**, stated in one sentence each.
3. Apply them, showing which rule caught each item.
4. Label every input, since most prioritisation inputs are `[GROUND]`.

**Deliver:** groups with the rule that formed each one, never a ranked list with a score.

**The trap:** the composite score. It feels rigorous and it hides which noisy input drove the answer.
If they ask for a score, give the components and the combining rule and let them argue with it.

**The second trap:** ranking by review count, which sorts by marketing sophistication and puts the
businesses that least need help at the top.

---

## 3. Saturation: is there room here?

**The question:** can another operator, or another vendor, win in this area.

**Run it:**
1. Supply: operator count within the real boundary, deduped.
2. Demand: households, housing stock age, new construction, permit volume.
3. **Ratio, then context.** See `trade-area-concepts.md`, because the ratio alone will mislead you.
4. Concentration: is supply five similar firms or one dominant plus four marginal? Completely
   different markets, identical count.
5. Direction: is the area growing, and is supply growing faster?

**Deliver:** the ratio, the concentration shape, the direction, and what would change the read.

**The trap:** per-capita density as a verdict. A dense market can be dense because demand is strong.

---

## 4. Profile: tell me about this specific firm

**The question:** who am I about to talk to.

**Run it:**
1. Registry first, for the authoritative spine: entity, age, status, licences.
2. Their own site for what they say they do and where they say they serve.
3. Reviews **read in full**, not counted, with attention to dates and owner replies.
4. Permits and job postings for whether they are actually busy.
5. Explicitly list what you could not establish.

**Deliver:** a short profile where every line carries a label, and a closing list of what only a
conversation would settle.

**The trap:** inferring the owner's situation from thin signals. Firm age plus a name match is not
"the owner is retiring," it is two weak signals pointing somewhere. Label it `[GROUND]` and say what
would confirm it.

---

## 5. Provenance audit: what is wrong with this list?

**The question:** they hand you data and want it used.

**Run it before anything else,** every time.

1. Where did it come from, when, and what search produced it?
2. What does that source systematically miss?
3. What is the unit: listings, locations, or businesses?
4. Spot-check a sample against a second source. Ten records is usually enough to find the pattern.
5. Report the error rate and, more importantly, the error direction.

**Deliver:** what the list is good for, what it cannot support, and what would need re-pulling.

**The trap:** using it because it was handed to you. A list arriving as an export carries an
authority it did not earn.

---

## Picking the shape

| They say | Actually | Shape |
|---|---|---|
| "Research the plumbers in X" | Usually 1, sometimes 4 | Ask which |
| "Which of these should I call?" | 2 | Get their criteria first |
| "Is there room for another?" | 3 | Establish the boundary before anything |
| "What do you know about this firm?" | 4 | |
| "Here's my list, analyse it" | 5, then 2 | Never skip 5 |
| "Where should I go Tuesday?" | 2, narrow | Cheap. Do not over-research it |

When it is genuinely ambiguous, say which you picked and why, then proceed. Announcing the choice is
what lets them correct it, and that costs one line instead of a wasted investigation.
