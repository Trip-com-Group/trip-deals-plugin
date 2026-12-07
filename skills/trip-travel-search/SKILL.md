---
name: trip-travel-search
description: Search Trip.com for hotels and flights with the trip MCP server's search_hotels and search_flights tools. Use when the user wants to find or compare hotels for given dates, or flight fares for a route. Search only; booking happens on Trip.com.
---

# Trip.com travel search

The `trip` MCP server offers two read-only tools. Neither books anything: every
result carries a Trip.com link, and the user completes the booking there.

## When to use

- The user wants hotels in a place for specific dates: `search_hotels`.
- The user wants flight fares for a route and dates: `search_flights`.

Ask the user only for missing trip details (place, dates, number of travellers).
Fill the technical fields below yourself.

## search_hotels

Required: `head`, `destination`, `stay`.

| Field | Rule |
| --- | --- |
| `head.currency` | Three-letter code, e.g. `USD`. |
| `head.deviceType` | `Desktop` or `Mobile`. Use `Desktop` unless you know the user is on a phone. |
| `head.userCountryCode` | Two-letter country the user is in, e.g. `US`. |
| `head.pos` | Two-letter sales market, normally the same as `userCountryCode`. |
| `head.locale` | `en-US` (default) or `zh-HK`. |
| `destination.cityName` | City name. Add `countryName` when the city name is ambiguous. |
| `destination.latitude`, `destination.longitude` | Required in practice. Use well-known coordinates of the city centre, or of the landmark the user named. Do not invent coordinates for a place you cannot identify; ask the user instead. |
| `stay.checkIn`, `stay.checkOut` | `yyyyMMdd`, no separators, e.g. `20270110`. |
| `stay.roomCount` | Always `1`. |
| `stay.adults` | 1 to 8. Children go in `stay.children` as `[{"age": 7}]`, up to 3. |

Optional: `filters` (price range, star levels, hotel types, facilities), `sort`
(`by` and `order`), `page` (`index`, `size` up to 20).

Example:

```json
{
  "head": {"locale": "en-US", "currency": "USD", "deviceType": "Desktop", "userCountryCode": "US", "pos": "US"},
  "destination": {"cityName": "Tokyo", "countryName": "Japan", "latitude": 35.6812, "longitude": 139.7671},
  "stay": {"checkIn": "20270110", "checkOut": "20270112", "roomCount": 1, "adults": 2}
}
```

## search_flights

Required: `head`, `route`, `dates`, `tripType`, `cabin`, `passengers`, `limit`.

| Field | Rule |
| --- | --- |
| `head.locale`, `head.language`, `head.currency` | e.g. `en-US`, `en`, `USD`. |
| `route.departureCity`, `route.arrivalCity` | Three-letter IATA codes. City codes by default (`TYO`, `LON`); set `departureType` or `arrivalType` to `AIRPORT` when passing an airport code (`HND`). |
| `dates.departureStart`, `dates.departureEnd` | `yyyy-MM-dd`. A range of at most seven days; use the same date twice for a single day. |
| `dates.returnStart`, `dates.returnEnd` | Round trips only, same format. |
| `tripType` | `OW` one-way, `RT` round trip. |
| `cabin` | `Y` economy, `W` premium economy, `C` business, `F` first. |
| `passengers` | `adults` (1 to 9), `children`, `infants`. All three are required; pass `0` when there are none. |
| `limit` | 1 to 20. |

Optional `filters`: `nonstopOnly`, `airlineCode`, and departure or arrival time
windows per journey.

Example:

```json
{
  "head": {"locale": "en-US", "language": "en", "currency": "USD"},
  "route": {"departureCity": "SIN", "arrivalCity": "TYO"},
  "dates": {"departureStart": "2027-01-10", "departureEnd": "2027-01-12"},
  "tripType": "OW",
  "cabin": "Y",
  "passengers": {"adults": 1, "children": 0, "infants": 0},
  "limit": 5
}
```

## Presenting results

- Each tool returns a text list, one hotel or fare per line, with a Trip.com link.
  Show the link for every option you mention, exactly as returned.
- Hotel prices are reference prices. Flight fares are cached. Tell the user the
  final price and availability are confirmed on the Trip.com page.
- Note the date formats differ: hotels use `yyyyMMdd`, flights use `yyyy-MM-dd`.

## Pitfalls

- If a call returns an error naming a missing field, fix that field and retry
  once. The message says whether to ask the user.
- The server is shared and rate limited. On a rate-limit error, wait a few
  seconds before retrying, and do not fan out many searches at once.
- Do not send the user's name, email, phone or other personal details; the
  tools do not need them.
