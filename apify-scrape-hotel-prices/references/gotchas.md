# Gotchas: scrape hotel prices (johnvc/google-hotels-search-scraper)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: about $0.02 per page of hotel search results processed, plus a $0.02 one-time setup fee per run, $0.00001 per dataset result (one result per page in search mode), and $0.00005 per GB Actor start. Prices can differ by usage tier; confirm the live price on the Store card or with `apify actors info "johnvc/google-hotels-search-scraper" --json --user-agent apify-awesome-skills/apify-scrape-hotel-prices 2>/dev/null` (look at `pricingInfo`).

Estimate before running: cost is roughly the setup fee plus `max_pages` times the per-page price. One page carries about 20 properties.

- 1 page (about 20 properties): about $0.04.
- 5 pages (about 100 properties): about $0.12.
- 25 pages across five cities: about $0.60.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

`max_pages` is the hard cost cap. The dangerous value is 0: it means fetch every available page, and a broad city query can report thousands of results (`search_metadata.total_results` came back at 15000 for a Paris test). Never run `max_pages: 0` on a city-level query without an explicit go-ahead.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty `properties` array | Query too narrow, filters too tight, or dates invalid | Broaden the query, drop filters, check `check_in_date` is future and `check_out_date` is after it. |
| Validation error on children | `children` above 0 without `children_ages` | Pass `children_ages` as a comma-separated string, for example "5,8". |
| No results with class filter on rentals | `hotel_class` combined with `vacation_rentals: true` | The schema marks them incompatible; drop one. |
| Prices look wrong for the market | Currency defaulted from country | Set `currency` explicitly (ISO 4217, like "EUR"). |
| Fewer pages than expected | Google had fewer results, or `max_pages` capped it | Check `search_metadata.pagination_limit_reached`; raise `max_pages` if true. |

## Actor-specific notes

- One dataset item per results page, not per hotel. Flatten `properties` into rows client-side.
- `check_in_date` is required whenever you search by query (`q`); autocomplete, photos, and reviews modes ignore stay dates.
- Compute on the numeric fields (`extracted_lowest`, `extracted_before_taxes_fees`, `extracted_hotel_class`); the unprefixed twins are display strings like "$171" or "4-star tourist hotel".
- Coverage varies by listing: in a 20-property test page, `description` appeared on 15, `hotel_class` on 16, `deal` on 6, the per-vendor `prices` array on 2, and `reviews_breakdown` on 18. Treat those as optional.
- `ads` (sponsored listings) ride along on every search page at no extra event cost; they have their own shape (`price`, `extracted_price`, `source`).
- `property_token` is the stable dedupe key across runs and the input for `reviews`, `photos`, and single-property detail pulls.
- `property_token` is marked secret in the input schema, so the Console masks it in saved input; passing it via API or CLI works normally.
