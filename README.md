# Trip.com travel search: hotels and flights for your agent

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

Requires OpenClaw 2026.12 or later, Hermes Agent 0.23 or later, or Gemini CLI.
No API key or account is needed.

### OpenClaw

Published on ClawHub as
[`@trip-com-group/trip-deals`](https://clawhub.ai/plugins/@trip-com-group/trip-deals).

```bash
openclaw plugins install @trip-com-group/trip-deals --accept-capabilities
```

```bash
openclaw plugins enable trip-deals
```

`--accept-capabilities` accepts the two things the plugin declares: one MCP
server and one skill. Run the second command even if the first reports success:
the plugin can be installed in a disabled state, and a disabled plugin gives the
agent no Trip.com tools.

### Hermes Agent

```bash
hermes plugins install Trip-com-Group/trip-deals-plugin
```

```bash
hermes plugins enable trip-deals
```

Hermes installs plugins disabled, so the second command is required. When asked
whether the plugin may replace built-in tools, answer no: it does not need to.

### Gemini CLI

```bash
gemini extensions install https://github.com/Trip-com-Group/trip-deals-plugin
```

Tested with Gemini CLI 0.56. The extension adds the `trip` MCP server and the
`trip-travel-search` skill.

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
plugin.json                          package manifest (Agent Plugins v1), read by Hermes
mcp.json                             MCP server declaration for plugin.json
.claude-plugin/plugin.json           the same manifest in the bundle layout ClawHub publishes
.mcp.json                            MCP server declaration for that layout
skills/trip-travel-search/SKILL.md   calling conventions for the two tools
assets/icon.png                      Trip.com icon shown on the ClawHub listing
openclaw.plugin.json                 ClawHub category declaration (no code, no config)
LICENSE                              Apache License 2.0
```

The two manifests and the two MCP files describe the same plugin. Keep name,
version, description and the server URL identical in both when changing them.

## Support

Open an issue in this repository for bugs and questions about the plugin. For
security problems, follow [SECURITY.md](SECURITY.md) instead of opening a
public issue. For help with a booking, use Trip.com customer support.

## License

Apache License 2.0. See [LICENSE](LICENSE).

The license covers the files in this repository. It does not grant rights to
the Trip.com name or logo, or to the hosted service the plugin connects to.
