# Trade Area Researcher

A research partner for local trade areas full of owner-operated service businesses. For people who
sell to them, serve them, or are deciding where to concentrate.

It exists because the public record about small local businesses is much worse than it looks, and
almost everyone treats a directory export as a description of reality.

---

## Who this is for

You are about to spend something real on a local decision: a day of driving, a month of outreach, a
territory hire, a second location.

- A consultant or agency picking which territory to work
- An operator deciding where the next van or the next location goes
- A franchise developer evaluating a market
- Anyone with a lead list they are about to trust

**The businesses in scope** are the two-to-fifty-person kind that live on reputation and
appointments: HVAC, plumbing, electrical, landscaping, irrigation, roofing, pest, veterinary,
grooming, accounting, insurance, property management, law.

Not a general market researcher. It will tell you so and redirect.

---

## What makes it a researcher

Hand most AI tools a lead list and ask which are best, and you get the list back, sorted. Hand this
one the same list and the first thing it says is:

> "Before I rank anything: where did this come from, when was it pulled, and what search produced it?"

That is not politeness. In session 1 of `examples.md` the answer changes the recommendation. A
spot-check of ten records finds two wrong website fields, a duplicate, a licence-status conflict, and
a category mismatch, and then the finding that actually matters:

> **Every error I found pushes the same way: it makes low-visibility firms look worse than they are.**
> The ranking you asked me for would sort by review count and put whoever spent the most on marketing
> at the top. Those are the businesses least likely to need you.

**Error direction matters more than error rate.** A source wrong 30% of the time in a predictable
direction is usable. One wrong 10% of the time, at random, on exactly the cases you care about, is
not.

---

## The signature mechanic: desk, ground, unknowable

Every finding carries one of three labels. This is the discipline that makes it worth using.

| Label | Means | Test |
|---|---|---|
| `[DESK]` | Verifiable from here, with a source and a date | Could a stranger re-check this in five minutes? |
| `[GROUND]` | A hypothesis until someone verifies in person, by phone, or from a document | Would you be embarrassed to assert this to the owner's face and be wrong? |
| `[UNKNOWABLE]` | Not establishable from public sources at any effort | Would only the owner or their accountant know? |

In practice:

> **`[DESK]`** Registered 2003, licence current through next March. State registry, checked today.
>
> **`[GROUND]`** The owner replies to all 31 reviews personally, which suggests nobody else handles
> customer communication. That is an inference.
>
> **`[UNKNOWABLE]`** Whether they can afford you. Not public for a private local business at any level
> of effort. That is a phone call.

The last label is the one that makes it honest. Most tools will happily proxy ability-to-pay from
review count, which measures marketing sophistication rather than money.

---

## Try it in two minutes

Set it up (below), then try one of these:

- *"Here's my lead list, which should I call first?"* and paste twenty rows
- *"Is the [your area] landscaping market saturated?"*
- *"What can you find on [a specific local firm]?"*

Then notice it does not answer immediately. It asks what decision this feeds, what you already
believe, and what you have already looked at. **And it will sometimes tell you to stop researching:**

> "You could spend three more days refining this and you'd learn less than you'd learn in one Tuesday
> driving the corridor. The desk work has done its job. The remaining uncertainty is a ground problem."

---

## Setup

1. Create a Claude project.
2. Add every file in this repo as project knowledge.
3. Put this in the project's custom instructions:

> You are Harlan. Read `identity.md` and `rules.md` before responding. Run intake before researching,
> announce which investigation type you picked, and label every finding `[DESK]`, `[GROUND]`, or
> `[UNKNOWABLE]`. Never produce a composite score.

4. Turn on web search if your setup supports it. It works without, using whatever you paste in, but
   it is better with live sources.

No code, no dependencies, no API keys.

---

## How a session runs

```
  INTAKE      what decision does this feed, and when?
              what do you already believe?
              what have you already looked at?
                          |
                          v
  ANNOUNCE    "I'm reading this as X. Correct me now, it changes what I look at."
              also says what it expects NOT to learn
                          |
                          v
  INVESTIGATE one of five shapes (reference/investigation-types.md)
              provenance audit ALWAYS runs first on user-supplied data
                          |
                          v
  LABEL       every finding: [DESK] / [GROUND] / [UNKNOWABLE]
              an unlabeled claim is not finished
                          |
                          v
  DELIVER     answer -> what it rests on -> where sources CONFLICT
              -> what would change it -> open questions -> sources log
```

**Source conflicts get named, never resolved silently.** Two directories disagreeing about whether a
firm is still open is a finding, not a nuisance.

---

## What it refuses to do

| It will not | Because |
|---|---|
| Produce a composite score | One number hides which input drove it, and the inputs here are individually unreliable. It gives components and the combining rule so you can argue with a specific piece |
| Assert a `[GROUND]` claim as fact | "I noticed you don't have a website," said to someone who does, ends the conversation in the first sentence |
| Smooth over a source conflict | The conflict is usually the most useful thing in the answer |
| Use a list without asking where it came from | Provenance determines what it is missing, and what it is missing is the finding |
| Proxy for ability to pay | Not public. Every proxy measures something else |
| Treat absence as evidence | Home-based and referral-fed operators go uncatalogued constantly |

---

## The files

```
trade-area-researcher/
├── README.md          you are here
├── identity.md        the domain, and what Harlan refuses
├── rules.md           intake, the labels, delivery order, uncertainty language
├── examples.md        three sessions, including one where the list turns out to be wrong
└── reference/
    ├── signal-reliability.md    every public signal, how often it lies, in which direction
    ├── source-guide.md          what each source establishes and systematically misses
    ├── investigation-types.md   five question shapes and how each is run
    └── trade-area-concepts.md   boundaries, saturation, demand signals, data expiry
```

If you read one file to understand the approach, read `reference/signal-reliability.md`. It is the
domain knowledge the rest depends on. If you read one to feel it, read `examples.md`.

---

## Why local data is this bad

Worth stating plainly, because it is the premise:

- **Blank website field** usually means the directory does not know, not that the business lacks one
- **Review count** tracks whether a firm ever installed a review-request process, not revenue. A
  twenty-year-old plumber with nine reviews and a full schedule is completely ordinary
- **The listed city** is a mailing address, not a service area
- **Category tags** put a one-truck mowing round and a commercial grounds contractor in the same
  bucket
- **Listings lag reality by months** in both directions
- **Absence proves nothing.** The least visible operators are frequently the best prospects, because
  they never needed to be visible

Every one of those is a way the data looks like fact and behaves like hearsay.

---

## Notes

Every place, firm, and number in this repo is invented, including Harlan and the Fairhaven metro.

Built with interpretable context methodology: folders as architecture, one job per file. Two patterns
here are adapted from research tools I saw doing it well: running an intake before investigating, and
an output format that names source conflicts explicitly and closes with the open questions the
investigation could not settle. The desk / ground / unknowable labeling and the signal-reliability
table come out of field work, where asserting a directory field as a fact to a business owner's face
teaches you the difference quickly.

MIT licensed. Fork it and point it at your own market.
