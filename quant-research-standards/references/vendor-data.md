# Vendor data

Read this when the code calls an external data API or loads a vendor file: prices, macro series, filings, fundamentals, calendars. It adds to SKILL.md; cache keys and dtype checks are in `python-standards` (references/data.md) and are not repeated.

Vendor behavior quoted here (FRED, SEC EDGAR) was read from the vendors' own documentation in November 2026. Limits and defaults change: re-read the vendor page before relying on a number.

## Identifiers
- Verify every series id or ticker against the live source before it enters a catalog, and verify it by what the source says it is (title, units, frequency, tenor), not by a 200 response. A wrong id usually returns valid data for something else.
- Record the proof with the id: date checked, status, observation count, the source's title.
- Get ids from the source's own search, lookup or metadata endpoint. Do not guess them, recall them, or take them from a web page.
- "Not found" has more than one cause: a wrong id, a dataset the credentials are not entitled to, or the wrong endpoint. Before concluding the id is wrong, request a control id known to exist in that same dataset. If the control fails too, the problem is access.
- "Could not check" (a rate limit, a timeout) is not "does not exist". Retry it; never record it as a refutation.
- One catalog key maps to one source series. Reject a duplicate key at load instead of letting the later one overwrite the earlier one's provenance.
- Clean identifiers read from files: strip whitespace and `\r` (a trailing carriage return turns a valid symbol into a 400), and handle non-ASCII symbols before using them in file names.
- Classification codes and tickers have versions (occupation and industry classifications are revised; funds are renamed). Joining two sources needs the same version or a crosswalk.
- Do not replace a working series with an unverified one.
- **Why**: a series assumed to be the 10-year tenor was the 5-year, and both returned 200; guessed ids were stored as high-confidence facts; a 400 caused by entitlement was first treated as a wrong id.
- **Verification**: a catalog check fetches every id, compares the source's title, units and frequency with the catalog entry, and prints PASS or FAIL per id. After a join across sources, print the match rate.

## Availability and coverage
- Decide whether a series covers a period from its data rows, not from the notes on its page.
- Documented non-publication is expected-missing: name it in the code with its reason. Any other missing series is an error.
- Before building a bulk pipeline for a hard case (delisted instruments, deep history), make one request to the simple endpoint for a known hard case. It may already be covered.
- Compare what came back with what was asked: number of series, first and last date of each.
- **Why**: a page note said a series was discontinued over a span where the file had values; a bulk download built to recover delisted instruments turned out to duplicate what three requests to the ordinary endpoint returned.
- **Verification**: the loader prints requested and received counts and date ranges and fails on an unexplained difference.

## Field semantics
- Sign conventions differ between sources. In us-gaap, capital expenditure (`PaymentsToAcquirePropertyPlantAndEquipment`) is a positive amount; other vendors report it negative. Normalize the sign once at ingestion and assert it, or free cash flow adds capex instead of subtracting it.
- Fiscal-period tags describe the filing, not only the fact. In SEC company facts, one `end` date can carry a three-month, a year-to-date and an annual value that differ only in `start`, and `fp == "FY"` also labels quarterly breakouts disclosed in an annual report. Select annual values by the tag and by period length (`end - start` of about one year; 52- and 53-week years differ by a week). Balance-sheet (instant) facts have no `start`; join them on `end`.
- The `filed` date is the availability date for point-in-time work. The SEC frames API returns, per entity, the fact that was "last filed" for a calendar period, so it is as revised, and it matches periods to calendar quarters and years within a tolerance: do not use it as a point-in-time source.
- Concept tags change. Revenue appears under `Revenues` for some filers and `RevenueFromContractWithCustomerExcludingAssessedTax` for others; capex moved between tags for some. Read each field through one function that picks, per period, the alias with the most recent filing. A fixed priority order serves decade-old values from a retired tag.
- The SEC XBRL APIs include only standard taxonomies; a line a company reports under its own extension tag is absent, not zero.
- A total that is missing may be derived from an accounting identity (liabilities = assets - equity); mark it as derived.
- Check units and scale from the metadata: percent or fraction, units or millions, index base period, currency.
- Seasonally adjusted components need not sum to the seasonally adjusted total, because each series can be adjusted on its own. Test accounting identities on unadjusted data, or with a stated relative tolerance.
- Vendor floats carry representation noise (149.3000030517578 for 149.30). Compare at the precision the number is quoted to.
- **Why**: free cash flow was inflated by a capex sign; a filter on `fp == "FY"` alone lets quarterly values into an annual series; a happy-path test went on passing with an empty result after a period filter was added; an exact comparison against vendor floats failed every time.
- **Verification**: on one real payload per vendor, assert the sign, unit and period length of every field used; reconcile one entity by hand against the source document.

## Time
- Vendor timestamps are often UTC. A US release at 08:30 Eastern is 12:30 UTC in summer and 13:30 UTC in winter, and an event near midnight UTC falls on a different local date, possibly a different week. Convert first, then derive the date and the bucket.
- A date sent to an API is a date on the vendor's clock. "Today" in UTC can be tomorrow where the vendor is, and a request for a vintage dated tomorrow is refused.
- A default response is the latest vintage. FRED's real-time period defaults to today, which returns values as revised; ask for history as it was known with `realtime_start` / `realtime_end` or `vintage_dates`.
- A published series can skip a period. Compute changes by date (SKILL.md, *Period arithmetic by date*).
- **Why**: a calendar's times turned out to be UTC, which moves an event near midnight to another local day or week; a vintage date computed in UTC was tomorrow at the vendor and was refused, which only a live run showed; a "12-month" change spanned 13 months because one month was never published.
- **Verification**: a test with an event at 23:30 UTC asserts its local date and week; a live probe is run once near the vendor's midnight, or the date sent is computed in the vendor's time zone and asserted.

## Transport
- Every call has an explicit timeout. `requests` waits indefinitely without one.
- Retry 429 and 5xx with backoff, honor `Retry-After`, and throttle below the documented limit. FRED allows up to 120 requests per minute before answering 429. SEC EDGAR allows 10 requests per second and asks automated clients to declare a User-Agent; what goes in that header is the user's decision, so ask.
- Know the worst case before quoting one: multiply through every retry layer (the HTTP client, your loop, an orchestrator that reruns the step). Only a wall-clock deadline is a bound.
- A call that still fails is reported, never dropped. The output names the missing series and marks the run incomplete; two runs are comparable only when both received the same set.
- HTTP client exceptions print the full URL, query string included. When the key travels as a query parameter, `str(exc)` leaks it into logs and traces. Raise an error without the URL at the source and scrub again at the logging boundary; either one alone gets bypassed.
- In a fallback chain, an empty but valid response is a miss, and each provider path is tested by forcing the route to it. Default routing hides bugs that live only in the fallback.
- **Why**: a 429 dropped after the last retry made a series go missing, and results flipped between runs with no code change; a quoted worst-case wait was wrong four times running because retry layers were left out; HTTP error text was found to include the full keyed URL.
- **Verification**: grep HTTP calls for `timeout=`; a test injects a 429 and asserts the series is listed as missing and the run is flagged; a test raises an HTTP error from a URL holding a fake key and asserts the key is absent from the message and the log.

## Cached history
- Cache keys follow `python-standards` (references/data.md, *Caches*). A time-series cache also records the date range it holds: fresh is not complete.
- When a request starts earlier than the cached range, fetch the missing span and merge it (`combine_first`); do not return the cache.
- **Why**: a cache keyed only on freshness silently truncated history when a later run asked for an earlier start.
- **Verification**: fill the cache from a late start, request an earlier one, and assert the first date returned is the earlier one.

## Fixtures and live probes
- Build fixtures from a real payload's shape: time zone, dtypes, null markers, every field the code filters on, and series whose date indexes differ from one another.
- Assert on the values the code produces, not only on the shape of the result.
- Run one live probe on the real query before trusting a parser, and a small pilot before any bulk or paid batch. Read each negative result by hand before believing it.
- A payload copied from a live run into the repository is a publication. Remove third-party text and licensed figures before it is committed, and check the vendor's terms on redistribution.
- **Why**: fixtures passed and live data broke, repeatedly — duplicate rows, unexpected flags, a renamed source, a tz-naive index, series on different calendars; a fixture taken from a live run carried a third party's data into the repository.
- **Verification**: at least one test per source runs on a captured real payload; the pilot's output is read before the batch starts.
