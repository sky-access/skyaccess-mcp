# SkyAccess plugin

SkyAccess is the world's largest empty leg marketplace by listing volume. This plugin connects Claude to the hosted SkyAccess MCP server, so it can search 5,000+ live empty leg flights from 900+ FAA Part 135 (and international equivalent) certified charter operators, often 25 to 75% below a comparable full charter. It also returns indicative charter price estimates and a booking link the traveler can open.

## What it adds

- The MCP server `skyaccess`: remote, Streamable HTTP, no account or sign-up.
- The skill `empty-legs`, which tells Claude when to use each tool and how to present prices and booking links.

The plugin runs nothing on your machine and starts no local server.

## Tools

| Tool | Type | What it does |
|---|---|---|
| `search_empty_legs` | Read-only | Searches live empty leg flights by route, dates, passengers and price ceiling. Returns up to 5 flights with whole-aircraft price, aircraft and a booking link. |
| `get_flight` | Read-only | Re-reads one flight by id, or says it is no longer available. |
| `booking_handoff` | Read-only | Returns the SkyAccess booking page link for a flight. The traveler reviews and books on the page. |
| `get_charter_estimate` | Read-only | Returns an indicative USD price range per aircraft category for a full charter. |
| `list_routes` | Read-only | Lists popular routes with the lowest empty leg price currently listed on each. |
| `request_booking` | Write | Sends the traveler's name, email and trip details to SkyAccess so a specialist can reply by email. It takes no payment and creates no booking. |
| `submit_feedback` | Write | Sends the SkyAccess team a short note about how the connector worked. |

Prices are for the whole aircraft, in USD. Taxes and fees are shown at checkout.

## What it sends

The read-only tools send only search terms (route, dates, passengers, price ceiling, flight id) to SkyAccess. `request_booking` is the only tool that sends personal data: the traveler's name and email, the trip details and any notes go to SkyAccess so a specialist can reply. `submit_feedback` sends only the note Claude writes about the connector. The plugin stores nothing.

The privacy policy, terms of service and support links are in the plugin's listing.

## License

MIT. See the repository's LICENSE file.
