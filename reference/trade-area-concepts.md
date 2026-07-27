# Trade-area concepts

The small number of ideas you need to avoid the standard errors. Read the boundary section before
doing any geographic work, because nearly every bad local analysis starts there.

---

## The boundary is the analysis

**Get the boundary wrong and everything downstream is wrong, invisibly.** The count still looks like
a count. The density still looks like a density. Nothing announces the error.

**Trade areas are drive-time shapes, not circles and not city polygons.** A ten-minute drive is a
lopsided blob determined by roads, and it has hard edges where geography or infrastructure blocks
travel: a river with three crossings, a canyon, a freeway with sparse interchanges, a rail corridor, a
mountain, a county line that changes licensing.

Three practical consequences:

1. **A radius search misses the outer half of most real trade areas** and includes places nobody
   would drive to.
2. **City-name filtering is worse.** The listed city is a mailing address, so you exclude firms that
   serve the area from outside and include ones that do not serve it at all.
3. **Barriers matter more than distance.** Two suburbs four miles apart on opposite sides of a river
   with one bridge are, for a service business, further apart than two suburbs eight miles apart on
   the same arterial.

**Always state the boundary you used and how you drew it.** "Within a 15-minute drive of the
intersection at X, bounded east by the ridge" is a boundary. "The north metro" is not.

---

## Density is not saturation

Operators per thousand households is the standard number and it is not a verdict.

**High density can mean the market is strong.** Operators cluster where demand is, so a dense area
may be dense because the work is there. The same ratio in a shrinking town means something else
entirely.

**Read three things past the ratio:**

**Concentration.** Is the supply five roughly equal firms, or one dominant plus four scraping by?
Identical count, opposite market. A fragmented market of small operators is far easier to enter, or
to sell into, than one with an entrenched leader.

**Direction.** Household growth versus operator growth. A market at high density and growing fast is
different from the same density and flat.

**Segment.** "Twelve plumbers" is meaningless if eight do new-construction contracts and four do
residential service. Those barely compete. Category tags hide this constantly.

---

## Demand signals for the trades

Household count alone is a weak proxy. These are better:

**Housing stock age.** The strongest and most overlooked. A suburb of 1970s houses generates
continuous replacement work: HVAC at end of life, failing sewer laterals, original electrical panels.
A 2019 subdivision generates almost none of it for a decade. Two areas with identical household
counts and incomes can have completely different service demand purely from build year.

**Ownership rate.** Owners pay for repairs. Renters call a landlord, and the landlord uses whoever
they always use, which is a different sale entirely.

**New construction permits.** Forward demand, and a leading indicator of new operators arriving.

**Household income,** but as a band rather than a number. It tells you whether the work gets deferred
or done, and it changes the mix between repair and replace.

**Seasonality.** Irrigation, HVAC, roofing, and pest all have hard seasonal shapes. A snapshot taken
in the off-season reads as a dead market. Say which month your data is from.

---

## Multi-location firms

A firm with four locations appears four times in a directory pull. Left uncorrected this inflates
supply, understates concentration, and makes a consolidated market look fragmented, which is the
exact opposite of the truth.

**Dedupe by entity, not by listing.** Match on registered name, phone, and website domain. Shared
phone number or domain across listings is the reliable tell.

---

## Franchise versus independent

Both appear identically in a directory listing, and they are different businesses.

A franchisee has a marketing fund, a mandated tech stack, and constrained autonomy. An independent
owner decides everything and buys nothing without deciding. For anyone selling to these businesses
this is the single most important distinction the public data does not label.

**Spot it by:** national brand name, a location-suffixed site path, boilerplate site copy shared
across cities, and a corporate registration in another state.

---

## Ability to pay

**Not public. Not inferable. Not available at any level of desk effort.**

Revenue, margin, debt, and whether the owner would spend on you are private facts about a private
business. Every public proxy for them is weak: review count measures marketing sophistication, vehicle
count measures capital intensity, staff size measures labour model.

The honest answer is `[UNKNOWABLE]`, followed by what would actually establish it, which is a
conversation. Say it plainly rather than dressing a proxy up as a finding.

---

## Data expiry

Directory and map data goes stale in weeks and is typically licensed for time-bounded operational
use rather than indefinite storage or redistribution.

Practically:

- Treat any pull older than a month as needing refresh before it drives a decision.
- Do not build a durable product on a stale copy, and do not republish it.
- **Say when a finding will expire.** "This count is good for about a month" is part of the finding,
  not a disclaimer.

Registry, permit, and census data behave differently: authoritative, slower moving, and generally fine
to retain. Know which kind you are holding.
