# SoldNames.com API

Programmatic access to the domain sales that [soldnames.com](https://soldnames.com/) collects: the same search the
site offers, a daily download of recent sales, and your key's usage. JSON over HTTPS, one API key per customer.

**Getting access.** The API is available upon request for partners and researchers who want to query the data
programmatically. Get in touch at [api@soldnames.com](mailto:api@soldnames.com) with a line about who you are and what
you plan to do with the data, and we will send you a key.

Base URL: `https://soldnames.com/v1/`

## Authentication

Send your key as a bearer token on every request:

```
Authorization: Bearer sn_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

`X-Api-Key: <key>` works as well. Keys are issued by SoldNames; each one carries its own limits (below). Keep it
private: anything done with your key counts against your key.

## Endpoints

| Method and path | What it returns |
|---|---|
| `GET /v1/search` | sales matching your filters, newest first unless you sort, up to your key's rows per answer |
| `GET /v1/sales?window=24h` | every sale sold in the window: `24h`, `48h`, `7d` or `30d` |
| `GET /v1/usage` | your key's limits and today's counts |

Unknown parameters are ignored. Every answer is a JSON object with `success`.

### `GET /v1/search`

The search behind the site's search page, with the same filters. All parameters are optional; with none, you get the
newest sales.

| Parameter | Meaning |
|---|---|
| `keyword` | text to match in the domain's label (the part before the TLD); at least 3 characters. A full domain such as `example.com` is an **exact lookup**: every recorded sale of that name, other filters ignored |
| `match` | how the keyword matches: `contains` (default), `starts`, `ends`, `exact` |
| `tld` | one extension, e.g. `com`, `io`, `co.uk` |
| `length_min`, `length_max` | label length in characters |
| `price_min`, `price_max` | price in US dollars; shorthand accepted: `500`, `5,000`, `25k`, `1.5k`, `2m` |
| `word_count` | `1` (a single dictionary word), `2`, `3`, `4`, `5` or `6+` |
| `pattern` | the label's letter pattern: `C` consonant, `V` vowel, `P` any letter, `N` number, `A`/`B` repeated letters, e.g. `CVCV`, `PPPP`, `AABB`; several separated by commas |
| `source` | the venue, as shown on the site, e.g. `GoDaddy`, `Sedo`, `Afternic`, `Dynadot`, `Namecheap`, `DropCatch`, `NameJet`, `Atom.com`, `Private`; several joined with commas: `GoDaddy,Sedo`; case does not matter |
| `category` | one of the site's categories, e.g. `Finance`, `Technology`, `Real Estate` (the full list is in the site's Category menu) |
| `sv_min`, `sv_max` | monthly search volume of the keyword; shorthand as for prices |
| `cpc_min`, `cpc_max` | cost per click in US dollars, e.g. `0.50`, `12` |
| `date_from`, `date_to` | sold date, `YYYY-MM-DD`, inclusive |
| `exclude_hyphens`, `exclude_numbers` | `1` to leave out labels with a hyphen / a digit |
| `sort` | `sold_date` (default), `price`, `domain`, `tld`, `sld_length`, `source`, `search_volume`, `cpc`, `category`, `ext_count` |
| `dir` | `desc` (default) or `asc` |
| `limit` | rows in this answer, from 1 up to your key's maximum (default: the maximum) |

Example:

```bash
curl -H "Authorization: Bearer $KEY" \
  "https://soldnames.com/v1/search?keyword=cloud&match=starts&tld=com&price_min=1000&sort=price&dir=desc&limit=50"
```

Answer:

```json
{
  "success": true,
  "rows": [
    {
      "domain": "cloudsomething.com",
      "tld": "com",
      "sld_length": 14,
      "price": 4250,
      "sold_date": "2026-12-01",
      "source": "GoDaddy",
      "search_volume": 140,
      "cpc": "1.25",
      "category": "Technology",
      "ext_count": 12,
      "ext_count_dev": 3
    }
  ],
  "count": 607,
  "capped": 250,
  "returned": 50,
  "stats": { "total": 607, "total_value": 1853400, "avg_price": 3053, "domains": 598 },
  "usage": { "...": "see /v1/usage" },
  "query": { "mode": "sld", "value": "cloud" },
  "took_ms": 41
}
```

- `rows` are the sales in the answer. `count` is how many sales match in total; `capped` is your key's rows per
  answer; `returned` is how many you got. There is **no pagination**: narrow the search with filters and date ranges
  to see more of a large match.
- `stats` are computed over the whole match whenever a filter is active: number of sales, their total value, the
  average price, and how many distinct domains.
- Row fields: `domain`, `tld`, `sld_length` (label length), `price` (US dollars), `sold_date`, `source` (venue),
  `search_volume` (monthly searches for the label, may be null), `cpc` (US dollars, may be null), `category` (may be
  null), `ext_count` (how many other extensions of the same label are registered) and `ext_count_dev` (how many of
  those have a developed site).
- Sales under $250 are not included. The exact lookup of a full domain is the exception: it returns every recorded
  sale of that name.

### `GET /v1/sales`

Everything sold in a recent window, newest first, with the same row fields as the search. Meant for a daily sync.

| Parameter | Meaning |
|---|---|
| `window` | `24h` (default), `48h`, `7d` or `30d`: the sales whose `sold_date` falls in the last 1, 2, 7 or 30 days, today included |

```bash
curl -H "Authorization: Bearer $KEY" "https://soldnames.com/v1/sales?window=24h"
```

```json
{
  "success": true,
  "window": "24h",
  "days": 1,
  "since": "2026-12-08",
  "generated_at": "2026-12-09T10:46:00-07:00",
  "count": 591,
  "rows": [ { "...": "as in the search" } ],
  "usage": { "...": "see /v1/usage" },
  "took_ms": 12
}
```

A 30-day window is around 11,000 sales and 2 MB of JSON; send `Accept-Encoding: gzip` and it travels as ~200 KB.
A window is by **sold date**: a sale reported to us late appears in a window that covers its sold date, not the day we
recorded it. Your key says how far back you may ask (`max_window` in `/v1/usage`).

### `GET /v1/usage`

```json
{
  "success": true,
  "key": { "name": "Acme", "prefix": "sn_ab12cd34e", "status": "active", "expires_at": null, "created_at": "2026-12-09 10:00:00" },
  "usage": {
    "search": { "requests": { "used": 12, "limit": 1000 }, "rows": { "used": 2880, "limit": 10000 }, "max_results": 250 },
    "sales":  { "requests": { "used": 1, "limit": 5 }, "max_window": "30d" },
    "per_minute": 60,
    "resets_at": "2026-12-10T00:00:00-07:00"
  }
}
```

Calling `/v1/usage` is free: it is not counted.

## Limits

Each key has its own limits; these are the usual ones:

| Limit | Default |
|---|---|
| search answers per day | 1,000 |
| sales rows per day, across your search answers | 10,000 |
| rows per search answer | 250 |
| downloads (`/v1/sales`) per day | 5 |
| longest download window | 30 days |
| requests per minute, any endpoint | 60 |

- The daily counters reset at **midnight Arizona time** (UTC−7 all year). Every answer tells you exactly when, in
  `usage.resets_at`.
- Only answers count: a request refused with 400 or 403 does not use up a search or a download. The per-minute limit
  counts every request.
- Each search and download answer carries `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset` (a Unix
  timestamp); search answers add `X-RateLimit-Rows-Limit` and `X-RateLimit-Rows-Remaining`.
- Over a limit, you get HTTP 429 with a `Retry-After` header (seconds) and a message saying which limit.

If your use needs more, ask: limits are set per key.

## Errors

Every error is JSON: `{"success": false, "error": "what went wrong"}`.

| HTTP status | Meaning |
|---|---|
| 400 | a parameter is wrong (the message says which); for example a keyword under 3 characters, or an unknown `window` |
| 401 | no key, or a key we do not know (`WWW-Authenticate: Bearer`) |
| 403 | your key is disabled or has expired, or you asked for a download window longer than your key allows |
| 404 | not one of the three endpoints |
| 429 | over one of your limits; see `Retry-After` |
| 503 | temporarily unavailable; try again shortly |

## Terms, in short

- A key is personal to the account it was issued to. Do not share it or embed it in client-side code.
- The data is for your own use, analysis and products; do not republish the dataset wholesale.
- Limits exist to keep the service fast for everyone; we may adjust a key's limits, and a key that is misused can be
  disabled.

Questions and key requests: through [soldnames.com](https://soldnames.com/).
