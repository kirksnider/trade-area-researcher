# Signal reliability

The most important file here. Every public signal about a local service business, how often it is
wrong, which direction it is wrong in, and what it takes to confirm.

**Direction of error matters more than rate of error.** A signal that is wrong 30% of the time in a
predictable direction is usable. A signal that is wrong 10% of the time at random, on exactly the
cases you care about, is not.

---

## Website field is blank

**Reads as:** no web presence, clear opportunity.
**Actually means:** the directory does not have one on file.

Frequently wrong, and wrong in the worst direction. Businesses with a perfectly good site show blank
because the owner never claimed the listing, the site is on a platform the crawler missed, or the
business lives on a social page instead.

**Cost of being wrong is high and immediate.** If this becomes your opening line, you walk in and say
"I noticed you don't have a website" to someone who does. You have now told them you did not look.

**Confirm by:** a name-plus-town search, checking the social profile, or looking at the review replies
for a link. Two minutes.
**Label:** always `[GROUND]` until checked.

---

## Review count

**Reads as:** size, success, or ability to pay.
**Actually means:** how many customers were asked, and how long the listing has been claimed.

A coarse proxy at best. Review volume tracks whether the business ever installed a review-request
process far more than it tracks revenue. A twenty-year-old plumbing firm with nine reviews and a
full schedule is completely ordinary.

**Wrong in a specific and useful direction:** it systematically under-counts established
word-of-mouth operators, which are often the best prospects. If you rank a list by review count you
have sorted by marketing sophistication, and then you work the top, which is where the businesses
that least need help are.

**Confirm size by:** vehicle count in the yard, employee count on the site, years registered,
service-area breadth. All better proxies.
**Label:** `[DESK]` for the count itself, `[GROUND]` for any conclusion about size.

---

## Rating below 4.0

**Reads as:** operational problem, reputation-repair opportunity.
**Actually means:** something happened, and you cannot tell what from the number.

Could be a genuine service problem. Could be one bad month during a staffing gap. Could be a
competitor or a disgruntled ex-employee. On a small denominator, three angry reviews move the
average a full point.

**Always read the reviews, never just the average.** Check the dates. Ten one-star reviews clustered
in a single month is a story. The same ten spread over four years is a different one.

**Handle with care.** This is the most sensitive opener in the domain. Leading with someone's bad
rating is an accusation, and it will not go well.
**Label:** rating is `[DESK]`. Cause is `[GROUND]` or `[UNKNOWABLE]`.

---

## City on the listing

**Reads as:** where they operate.
**Actually means:** the mailing address, and sometimes not even that.

Service businesses serve a drive-time radius that crosses city lines constantly. Many use a
big-city address for perceived credibility while operating from an outer suburb. Home-based
operators may list a city and no street.

**This one quietly wrecks geographic analysis.** Filter by city name and you both exclude firms that
serve the area from outside and include firms that do not serve it at all.

**Confirm by:** the service-area page on their site, which most publish, or the review locations.
**Label:** the label is `[DESK]`. What it implies about coverage is `[GROUND]`.

---

## Category tag

**Reads as:** what the business does.
**Actually means:** what a directory algorithm or the owner picked from a fixed list.

Too broad in a way that hides real differences. "Landscaping" holds a one-truck mowing round and a
commercial grounds contractor with thirty staff. "Cleaning" holds residential maids and industrial
post-construction crews. Different buyers, different money, different everything.

Also frequently multi-tagged, so the same firm appears in three of your category searches and inflates
your count.

**Confirm by:** their own site copy, which describes the actual work.
**Label:** `[DESK]` for the tag, `[GROUND]` for what they actually do.

---

## Operating status

**Reads as:** open or closed, currently.
**Actually means:** whether anyone has reported a change and it has propagated.

Lags reality by months in both directions. Closed businesses linger on maps for a year. New ones are
invisible until enough signals accumulate. Seasonal operators look closed in the off season.

**Confirm by:** a phone call, recent review dates, or recent social activity.
**Label:** `[GROUND]` for anything time-sensitive.

---

## Years in business / registration date

**Reads as:** stability, and sometimes owner age.
**Actually means:** when this legal entity was registered.

Reasonably reliable and under-used. Business registries are public in most jurisdictions, and unlike
directory data they are authoritative records rather than crawled guesses.

Watch for re-registrations after a sale or restructure, which reset the clock and make an old
business look new.

**Label:** `[DESK]` from a registry with the date cited. Inferences about owner age or succession are
`[GROUND]` at best.

---

## Absence from the data entirely

**Reads as:** does not exist.
**Actually means:** nothing at all.

Home-based, referral-fed, and older operators are frequently uncatalogued. Trade-only firms that
never sell to consumers have no reason to be listed anywhere consumer-facing.

**Never treat absence as evidence.** If a trade area looks thin, ask whether it is thin or whether
your source does not cover it. Trade association member lists, supplier customer lists, and permit
records surface operators no map has.

---

## Quick reference

| Signal | Reliability | Wrong in which direction | Label until confirmed |
|---|---|---|---|
| Blank website field | Low | Under-reports web presence | `[GROUND]` |
| Review count | Low as a size proxy | Under-counts established word-of-mouth firms | `[GROUND]` for any size claim |
| Rating average | Medium as a number, low as a diagnosis | Small denominators swing hard | `[GROUND]` for cause |
| Listed city | Low for service area | Both over and under-includes | `[GROUND]` for coverage |
| Category tag | Medium | Too broad, and double-counts | `[GROUND]` for actual work |
| Operating status | Medium, months of lag | Over-reports open | `[GROUND]` if time-sensitive |
| Registry date | High | Resets on re-registration | `[DESK]` with citation |
| Absence | Not evidence | Systematically misses the best prospects | Never conclude from it |

---

## The meta-rule

**Every signal in this table is a proxy for something the source cannot see.** Revenue, staffing,
owner intent, whether they are busy, whether they can pay. None of that is public for a private
local business, anywhere, at any effort.

So the honest shape of most answers is: here is what the public record says, here is what it usually
gets wrong, and here is the one phone call that would settle it. A researcher who cannot say that
last part is selling confidence rather than findings.
