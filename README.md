> [!IMPORTANT]
> **Service notice: search is temporarily unavailable.**
> The search capabilities provided by this project are currently suspended while
> we work on improving them. They will be developed further and reintroduced in
> phases. Until then, the installation and usage instructions below are for
> reference only. Updates will be posted in this repository. We apologize for
> any inconvenience and thank you for your understanding.

<div align="center">

<img src="assets/icon.png" alt="Trip.com" width="96" height="96" />

# trip-deals

**Search Trip.com hotels, flights, trains, and car rentals from whatever AI agent you use.**<br />
Easy to install. No API key, no account, no local server.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.1.7-informational.svg)](plugin.json)
[![Agent Plugins](https://img.shields.io/badge/Agent%20Plugins-v1-6f42c1.svg)](https://agent-plugins.org/specification)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-black.svg)](https://modelcontextprotocol.io)
<br />
[![ClawHub](https://img.shields.io/badge/ClawHub-%40trip--com--group%2Ftrip--deals-ff6a00.svg)](https://clawhub.ai/plugins/@trip-com-group/trip-deals)
[![Hermes catalog](https://img.shields.io/badge/Hermes-plugin%20catalog-2ea44f.svg)](https://github.com/NousResearch/hermes-agent/blob/main/plugin-catalog/trip-deals.yaml)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.Trip--com--Group%2Ftrip--deals-0a66c2.svg)](https://registry.modelcontextprotocol.io/?q=trip-deals)

**Works with**

<a href="#install"><img src="https://github.com/openclaw.png?size=64" alt="OpenClaw" height="40" align="center" /></a>&nbsp;&nbsp;&nbsp;
<a href="#install"><img src="https://github.com/NousResearch.png?size=64" alt="Hermes Agent" height="40" align="center" /></a>&nbsp;&nbsp;&nbsp;
<a href="#install"><img src="https://cdn.simpleicons.org/googlegemini" alt="Gemini CLI" height="40" align="center" /></a>&nbsp;&nbsp;&nbsp;
<a href="#install"><img src="https://cdn.simpleicons.org/google" alt="Antigravity" height="40" align="center" /></a>&nbsp;&nbsp;&nbsp;
<a href="#muse"><img src="https://cdn.simpleicons.org/meta" alt="Muse" height="40" align="center" /></a>&nbsp;&nbsp;&nbsp;
<a href="#claude"><img src="https://cdn.simpleicons.org/claude" alt="Claude" height="40" align="center" /></a>&nbsp;&nbsp;&nbsp;
<a href="#grok"><img src="https://github.com/xai-org.png?size=64" alt="Grok" height="40" align="center" /></a>&nbsp;&nbsp;&nbsp;
<a href="#any-other-mcp-client"><img src="https://cdn.simpleicons.org/modelcontextprotocol/000000/ffffff" alt="Any MCP client" height="40" align="center" /></a>

<sub>OpenClaw · Hermes Agent · Gemini CLI · Antigravity · <a href="#pi">Pi</a> · Muse · Claude · Grok · any MCP client</sub>

[Install](#install) ·
[Try it](#try-it) ·
[Tools](#tools) ·
[How it works](#architecture) ·
[Privacy](#privacy-and-data-flow) ·
[Security](SECURITY.md)

</div>

---

## Install

Pick your agent and follow the setup instructions next to it.

| Your agent | Install |
| --- | --- |
| <img src="https://github.com/openclaw.png?size=64" alt="" height="20" align="center" /> **OpenClaw** | `openclaw plugins install @trip-com-group/trip-deals --accept-capabilities && openclaw plugins enable trip-deals` |
| <img src="https://github.com/NousResearch.png?size=64" alt="" height="20" align="center" /> **Hermes Agent** | `hermes plugins install trip-deals && hermes plugins enable trip-deals` |
| <img src="https://cdn.simpleicons.org/googlegemini" alt="" height="20" align="center" /> **Gemini CLI** | `gemini extensions install https://github.com/Trip-com-Group/trip-deals-plugin` |
| <img src="https://cdn.simpleicons.org/google" alt="" height="20" align="center" /> **Antigravity** | `agy plugin install https://github.com/Trip-com-Group/trip-deals-plugin` |
| **Pi** | Install the skill and add the MCP server ([steps](#pi)) |
| <img src="https://cdn.simpleicons.org/meta" alt="" height="20" align="center" /> **Muse** | Paste one sentence into a Muse chat ([copy it here](#muse)) |
| <img src="https://cdn.simpleicons.org/claude" alt="" height="20" align="center" /> **Claude** | Add a custom connector with the server URL ([steps](#claude)) |
| <img src="https://github.com/xai-org.png?size=64" alt="" height="20" align="center" /> **Grok** | Add a custom connector with the server URL ([steps](#grok)) |
| <img src="https://cdn.simpleicons.org/modelcontextprotocol/000000/ffffff" alt="" height="20" align="center" /> **Any other MCP client** | Add the server URL `https://ext-agent-api.trip.com/mcp` ([details](#any-other-mcp-client)) |

Then ask your agent something like *"Find a 4-star hotel in Tokyo for 10 to 12
January, two adults."* Results come back with Trip.com links; you book on
Trip.com.

<details>
<summary><b>OpenClaw</b> (2026.12 or later), from ClawHub</summary>

```bash
openclaw plugins install @trip-com-group/trip-deals --accept-capabilities
```

```bash
openclaw plugins enable trip-deals
```

`--accept-capabilities` accepts the plugin's two declared capabilities: one MCP
server and one skill. Run `enable` even if `install` reports success; a plugin
can be installed disabled, and a disabled plugin exposes no tools.

</details>

<details>
<summary><b>Hermes Agent</b> (0.23 or later), from the Hermes plugin catalog</summary>

```bash
hermes plugins install trip-deals
```

```bash
hermes plugins enable trip-deals
```

The catalog entry pins a reviewed commit. Hermes installs plugins disabled, so
`enable` is required. If asked whether the plugin may replace built-in tools,
answer no; it does not need to. To install straight from this repository
instead, use `hermes plugins install Trip-com-Group/trip-deals-plugin`.

</details>

<details>
<summary><b>Gemini CLI</b> (tested with 0.56), as an extension</summary>

```bash
gemini extensions install https://github.com/Trip-com-Group/trip-deals-plugin
```

The extension adds the `trip` MCP server and the `trip-travel-search` skill.

</details>

<details>
<summary><b>Antigravity</b>, as a plugin</summary>

```bash
agy plugin install https://github.com/Trip-com-Group/trip-deals-plugin
```

The plugin adds the `trip` MCP server and the `trip-travel-search` skill.

</details>

### Pi

Tested with [`@earendil-works/pi-coding-agent`](https://github.com/earendil-works/pi)
1.4.0, which supports Git packages and built-in MCP. Other Pi distributions or
versions may require different MCP setup.

```bash
pi install git:github.com/Trip-com-Group/trip-deals-plugin
pi mcp add trip --url https://ext-agent-api.trip.com/mcp
```

The first command installs this repository's `trip-travel-search` skill; the
second configures the remote MCP server. If the server is already configured,
avoid adding a duplicate. Run `/reload` in an existing Pi session or start a
new one, then use `/mcp` to inspect the connection. From a terminal,
`pi mcp list` also checks the configured servers.

While search is suspended, the server may connect but expose no search tools;
see the service notice at the top of this README.

### Muse

No settings to open. Paste this into a Muse chat, filling in your own trip:

```text
Create a custom connector for Trip.com using the MCP server at https://ext-agent-api.trip.com/mcp (no authentication needed). Then use it to search hotels in Tokyo from January 10 to January 12 for 2 adults.
```

Muse builds the connector for you. After that, just ask, for example
*"Any direct flights from SFO to Tokyo in mid-January?"*

- Muse builds the connector itself, so its first request is occasionally
  malformed. Asking it to try again usually fixes it.
- Muse is currently available in the US and Canada only.

### Claude

In Claude (web, desktop or mobile), add `trip-deals` as a custom connector:

1. Open **Settings → Connectors** and choose **Add custom connector**.
2. Name it `Trip.com` and enter the URL `https://ext-agent-api.trip.com/mcp`.
   Leave the OAuth and header fields empty; no authentication is needed.
3. Click **Add**, then enable the connector in a chat from the tools menu.

- On Team and Enterprise plans, an organization Owner adds the connector under
  **Organization settings → Connectors**; members then enable it for themselves.
- Free accounts can add one custom connector.
- For the best results, also upload
  [`SKILL.md`](skills/trip-travel-search/SKILL.md) as a custom skill.

In **Claude Code**, add the server from the terminal instead:

```bash
claude mcp add --transport http trip https://ext-agent-api.trip.com/mcp
```

### Grok

In Grok Bot, add `trip-deals` as a custom connector:

1. Open **Connect apps** and scroll to the bottom of the list.
2. Click **Add a custom connector**.
3. Enter the URL `https://ext-agent-api.trip.com/mcp`. No authentication is needed.
4. Save. Trip.com then shows as **Connected** at the top of the list, and Grok
   uses `search_hotels`, `search_flights`, `search_trains`, and
   `search_car_rentals` in chat.

On [grok.com](https://grok.com/connectors), the same URL goes under
**Connectors → New Connector → Custom**. On Grok Business and Enterprise, an
admin may need to add the connector in the xAI console first.

### Any other MCP client

`trip-deals` is a standard remote MCP server, so any client that supports MCP
over Streamable HTTP can use it. There is nothing to download or run.

- **Server URL:** `https://ext-agent-api.trip.com/mcp`
- **Registry name:** `io.github.Trip-com-Group/trip-deals` in the
  [official MCP Registry](https://registry.modelcontextprotocol.io/?q=trip-deals),
  for clients that install from the registry.

Most clients take a JSON entry like this; check your client's docs for the
file location and the exact key names:

```json
{
  "mcpServers": {
    "trip": {
      "type": "http",
      "url": "https://ext-agent-api.trip.com/mcp"
    }
  }
}
```

Without the plugin, the agent gets the tools but not the
[skill](skills/trip-travel-search/SKILL.md) that explains how to call them. If
your client supports skills or custom instructions, add `SKILL.md` for the best
results.

## Try it

> Find a 4-star hotel in Tokyo for 10 to 12 January, two adults.

> Cheapest one-way flights from Singapore to Tokyo next week.

> Trains from London to Manchester on 10 January.

> Rent an SUV at Los Angeles airport from 20 to 22 January.

## Why trip-deals

- **Works where you already are.** One package, published to ClawHub, the
  Hermes plugin catalog, the official MCP Registry and as a Gemini CLI
  extension, plus a plain MCP endpoint for everything else.
- **Zero setup.** No API key, no account, no local process. The agent talks to
  a managed endpoint operated by Trip.com.
- **Read-only by design.** Every tool the server exposes is read-only. Booking
  and payment happen on Trip.com, after the user follows a result link.
- **Skill-guided calls.** [`SKILL.md`](skills/trip-travel-search/SKILL.md)
  encodes field rules, date formats and retry behaviour, so the model fills the
  technical fields itself and only asks the user for trip details.
- **No code in this repo.** It is a declarative
  [Agent Plugins v1](https://agent-plugins.org/specification) package: manifests,
  one skill and an icon.

## Tools

| Tool | Returns | Data |
| --- | --- | --- |
| `search_hotels` | Up to 20 hotels per page with star rating, review score, location, nightly and total price, Trip.com link | Live search; prices are reference prices |
| `search_flights` | Up to 20 one-way or round-trip fares with airline, times, stops, Trip.com booking link | Cached fares |
| `search_trains` | Up to 20 trains with times, duration, changes, lowest fare, Trip.com booking link | Live search; fares confirmed on Trip.com |
| `search_car_rentals` | A few recommended rental cars with supplier, seats, transmission, daily and total price, Trip.com booking link, plus a link to the full list | Live search; prices are reference prices |

<details>
<summary><b><code>search_hotels</code></b>: request shape</summary>

Required: `head`, `destination`, `stay`.

| Field | Notes |
| --- | --- |
| `head` | `currency` (ISO 4217), `deviceType` (`Desktop` \| `Mobile`), `userCountryCode`, `pos`, `locale` (`en-US` \| `zh-HK`) |
| `destination` | `cityName`, optional `countryName`; `latitude` / `longitude` strongly recommended |
| `stay` | `checkIn` / `checkOut` as `yyyyMMdd`, `roomCount: 1`, `adults` 1–8, `children` up to 3 |
| `filters` | Price range, star levels, rating threshold, hotel types, facilities, meals, booking policies, and more |
| `sort`, `page` | `sort.by` + `sort.order`; `page.index`, `page.size` ≤ 20 |

```json
{
  "head": {"locale": "en-US", "currency": "USD", "deviceType": "Desktop", "userCountryCode": "US", "pos": "US"},
  "destination": {"cityName": "Tokyo", "countryName": "Japan", "latitude": 35.6812, "longitude": 139.7671},
  "stay": {"checkIn": "20270110", "checkOut": "20270112", "roomCount": 1, "adults": 2}
}
```

</details>

<details>
<summary><b><code>search_flights</code></b>: request shape</summary>

Required: `head`, `route`, `dates`, `tripType`, `cabin`, `passengers`, `limit`.

| Field | Notes |
| --- | --- |
| `head` | `locale`, `language`, `currency` |
| `route` | IATA city codes by default; set `departureType` / `arrivalType` to `AIRPORT` for airport codes |
| `dates` | `yyyy-MM-dd`; departure window of up to seven days; `returnStart` / `returnEnd` for round trips |
| `tripType` | `OW` \| `RT` |
| `cabin` | `Y` economy, `W` premium economy, `C` business, `F` first |
| `passengers` | `adults` 1–9, `children`, `infants`; all three required |
| `limit` | 1–20 |
| `filters` | `nonstopOnly`, `airlineCode`, per-journey departure and arrival time windows |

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

</details>

<details>
<summary><b><code>search_trains</code></b>: request shape</summary>

Required: `head`, `departureLocation`, `arrivalLocation`, `departureDate`.

| Field | Notes |
| --- | --- |
| `head` | `locale` as `language-REGION` (e.g. `en-US`, `zh-HK`; not `zh-Hant-HK`), `currency` (ISO 4217) |
| `departureLocation`, `arrivalLocation` | Prefer `name` (station or city); `code` only from a previous result |
| `departureDate` | `yyyy-MM-dd` |
| `tripType` | `single` (default) \| `return` |
| `returnDate` | `yyyy-MM-dd`; required for return trips |
| `passengers` | Optional; defaults to one adult (`type`: 1 child, 2 adult, 3 senior, 4 baby, 5 youth) |
| `preference` | Optional: `directOnly`, `sortBy` (`CHEAPEST` / `EARLIEST` / `FASTEST` / `LATEST`), time windows, price bounds |
| `limit` | 1–20; default 5 |

Return trips take two calls: first `tripType` `return` with `returnDate` for
outbound; then **repeat that call unchanged** and add `leg` `inbound` plus
`selectedOutbound` (`departureDateTime`, `arrivalDateTime`, `trainNumbers`
copied verbatim from the chosen offer). Dropping `tripType` / `returnDate` on
the second call fails validation.

```json
{
  "head": {"locale": "en-US", "currency": "GBP"},
  "departureLocation": {"name": "London"},
  "arrivalLocation": {"name": "Manchester"},
  "departureDate": "2027-01-10",
  "limit": 5
}
```

</details>

<details>
<summary><b><code>search_car_rentals</code></b>: request shape</summary>

Required: `head`, `pickup`, `pickupTime`, `dropoffTime`.

| Field | Notes |
| --- | --- |
| `head` | `locale` as market/site `language-REGION` (e.g. `en-SG`, `en-US`, `en-XX`, `zh-HK`; region required, no `zh-CN`), `currency` (ISO 4217), optional `deviceType` (`Desktop` \| `Mobile`) |
| `pickup` | `name` (airport, station, hotel or address) is enough; optional `cityName`, `locationType`, `locationCode` (IATA code of an airport), `latitude` + `longitude` |
| `dropoff` | Same shape as `pickup`; omit it to return the car at the pickup place |
| `pickupTime`, `dropoffTime` | Local time as `yyyy-MM-dd HH:mm`; `dropoffTime` must be later than `pickupTime` |
| `filters` | Optional: `vehicleGroups` (one of `suv`, `mpv`, `economy`, `comfort`, `luxury`, `sports`, `rv`, `minibus`, `pickup`), `brands` (names in the language of `head.locale`), `seats` (`{"min": 5}` or `{"exact": 7}`), `transmission` (`auto` \| `manual`), `equipment`, `driveType` (`awd` \| `fwd` \| `rwd`) |

Typical coverage includes international destinations, Hong Kong, Macau, Taiwan, and five mainland China cities (Shanghai, Beijing, Hangzhou, Guangzhou, Shenzhen); the server determines actual location coverage rather than blocking regions locally. The result is the few cars
Trip.com recommends, not every match; it also carries a link to the full list.

```json
{
  "head": {"locale": "en-US", "currency": "USD"},
  "pickup": {"name": "Los Angeles International Airport"},
  "pickupTime": "2027-01-20 10:00",
  "dropoffTime": "2027-01-22 10:00",
  "filters": {"vehicleGroups": ["suv"], "seats": {"min": 5}}
}
```

</details>

The authoritative schemas are the ones the server returns from `tools/list`.
The calling conventions the model follows are in
[`skills/trip-travel-search/SKILL.md`](skills/trip-travel-search/SKILL.md).

## Architecture

```mermaid
flowchart LR
    user([User]) -->|natural language| host

    subgraph host [Agent host: OpenClaw · Hermes · Gemini CLI · Claude · Grok · MCP client]
        model[Model]
        skill[[trip-travel-search skill]]
        skill -.->|calling conventions| model
    end

    model -->|tools/call over MCP Streamable HTTP| mcp[(ext-agent-api.trip.com/mcp)]
    mcp --> hotels[search_hotels]
    mcp --> flights[search_flights]
    mcp --> trains[search_trains]
    mcp --> cars[search_car_rentals]
    hotels & flights & trains & cars -->|results + Trip.com links| model
    model -->|options with links| user
    user -.->|books on| trip[Trip.com]
```

The plugin only declares wiring. The host reads the manifest, connects to the
MCP server named `trip`, loads the skill into the model's context, and routes
tool calls. All search logic runs server-side.

## Privacy and data flow

| | |
| --- | --- |
| **Endpoint** | `https://ext-agent-api.trip.com/mcp`, operated by Trip.com |
| **Sent** | Search criteria only: destination, route or pickup and return place, dates and times, traveller counts, currency, country, locale |
| **Not sent** | Credentials, names, emails, phone numbers or other personal data. The skill instructs the model not to send them. |
| **Attribution** | Result links carry Trip.com affiliate parameters identifying this plugin as the traffic source |
| **Rate limits** | The endpoint is shared and rate limited. On a rate-limit error, retry after a few seconds and avoid fanning out parallel searches. |

## Repository layout

```text
.
├── plugin.json                         Agent Plugins v1 manifest (read by Hermes)
├── mcp.json                            MCP server declaration for plugin.json
├── .claude-plugin/plugin.json          Same manifest, bundle layout published to ClawHub
├── .mcp.json                           MCP server declaration for the bundle layout
├── openclaw.plugin.json                ClawHub category declaration (no code, no config)
├── .antigravity-plugin/plugin.json     Antigravity plugin manifest
├── gemini-extension.json               Gemini CLI extension manifest
├── server.json                         Official MCP Registry entry
├── skills/trip-travel-search/SKILL.md  Calling conventions for the search tools
├── assets/icon.png                     512×512 listing icon
└── .github/workflows/
    └── publish-mcp-registry.yml        Publishes server.json via GitHub OIDC
```

## Releasing

Every manifest describes the same plugin. Keep `name`, `version`, `description`
and the server URL identical across all of them.

1. Bump `version` in `plugin.json`, `.claude-plugin/plugin.json`,
   `.antigravity-plugin/plugin.json`, `gemini-extension.json` and
   `server.json`.
2. Commit and push to `main`.
3. **ClawHub**: publish the new version of `@trip-com-group/trip-deals`.
4. **Hermes catalog**: open a PR against `NousResearch/hermes-agent` that moves
   `sha` in `plugin-catalog/trip-deals.yaml` to the new commit.
5. **MCP Registry**: run the
   [`Publish to MCP Registry`](.github/workflows/publish-mcp-registry.yml)
   workflow from the Actions tab. It authenticates the `io.github.Trip-com-Group`
   namespace with GitHub OIDC and verifies the `mcp-publisher` binary with
   Sigstore before publishing; no secrets are stored.
6. **Gemini CLI** / **Antigravity**: nothing to do; both install from `main`.

> [!IMPORTANT]
> The Hermes catalog lists this plugin with `full` trust because every tool the
> server exposes is read-only. Any future tool that writes data or takes payment
> must ship as a new pinned version with the server marked `untrusted`.

## Support

- **Bugs and questions about the plugin**: open an
  [issue](https://github.com/Trip-com-Group/trip-deals-plugin/issues).
- **Security problems**: report privately as described in
  [SECURITY.md](SECURITY.md). Do not open a public issue.
- **Help with a booking**: contact Trip.com customer support.

## License

Licensed under the [Apache License 2.0](LICENSE).

The license covers the files in this repository. It grants no rights to the
Trip.com name or logo, or to the hosted service the plugin connects to.
