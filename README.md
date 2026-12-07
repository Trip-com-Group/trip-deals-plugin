# Trip.com plugin for AI agents

Search Trip.com hotels and flights from your agent. The plugin is an
[Agent Plugins v1](https://agent-plugins.org/specification) package: it connects
the agent to Trip.com's hosted MCP server and ships a skill that teaches the
agent how to call it. It contains no code.

| Tool | What it does |
| --- | --- |
| `search_hotels` | Hotels for a destination and dates, with star rating, review score, reference price and a Trip.com link. |
| `search_flights` | Cached one-way or round-trip fares for a route, with airline, times, stops and a Trip.com booking link. |

Both tools only search. Booking and payment happen on Trip.com after the user
follows a link.

## Install

OpenClaw:

```bash
openclaw plugins install clawhub:<package-name>
```

Hermes Agent (plugins are disabled until you enable them):

```bash
hermes plugins install trip-deals
```

```bash
hermes plugins enable trip-deals
```

No API key or account is needed.

## Try it

- "Find a 4-star hotel in Tokyo for 10 to 12 January, two adults."
- "Cheapest one-way flights from Singapore to Tokyo next week."

## What the plugin connects to

All requests go to `https://ext-agent-api.trip.com/mcp` (Streamable HTTP),
operated by Trip.com. The agent sends the search criteria: destination or route,
dates, traveller counts, currency and country. The plugin sends no credentials
and asks for no personal details.

Links in the results carry Trip.com affiliate tracking parameters that identify
this plugin as the traffic source.

The endpoint is shared by all users and rate limited. A rate-limit error means
the shared quota is busy; retry after a few seconds.

## Contents

```
plugin.json                          package manifest
mcp.json                             MCP server declaration
skills/trip-travel-search/SKILL.md   calling conventions for the two tools
```

## Support

Open an issue in this repository.

## License

Apache License 2.0. See [LICENSE](LICENSE).

The license covers the files in this repository. It does not grant rights to
the Trip.com name or logo, or to the hosted service the plugin connects to.
