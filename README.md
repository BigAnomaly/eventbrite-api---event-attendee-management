[Eventbrite API   Event Attendee Management](https://apify.com/alizarin_refrigerator-owner/eventbrite-api---event-attendee-management?fpr=data)

Automate Eventbrite event management. List events, get attendees, manage orders, retrieve ticket classes, and sync venue data. Perfect for event marketing, attendee analytics, and ticket sales automation.

**BYOK (Bring Your Own Key)** -- you provide your own API credentials.

---

## Before You Start

This actor requires your own API credentials to fetch real data.

**Where to get your key:** Eventbrite OAuth access token (from eventbrite.com/platform)

You can test with **Demo Mode** first (free, no key needed) to see the output format before committing.

---

## Quick Start

### Test with Demo Mode (free, no API key needed)

```
{
  "demoMode": true
}
```

### Run with real data

```
{
  "demoMode": false,
  "task": "list_organization_events",
  "accessToken": "YOUR_API_KEY_HERE",
  "eventTimezone": "America/New_York",
  "eventCurrency": "USD",
  "eventOnlineEvent": false,
  "ticketFree": false,
  "venueCountry": "US",
  "maxResults": 50
}
```

---

## Input Parameters

| Parameter | Type | Default | Required | Description |
| --- | --- | --- | --- | --- |
| `task` | string | `"list_organization_events"` | Yes* | Operation to perform |
| `accessToken` | string | - | Yes* | Eventbrite OAuth access token (from eventbrite.com/platform) |
| `organizationId` | string | - | No | Eventbrite organization ID |
| `eventId` | string | - | No | Eventbrite event ID |
| `attendeeId` | string | - | No | Attendee ID for attendee operations |
| `orderId` | string | - | No | Order ID for order operations |
| `ticketClassId` | string | - | No | Ticket class ID for ticket operations |
| `venueId` | string | - | No | Venue ID for venue operations |
| `eventName` | string | - | No | Name for creating/updating event |
| `eventDescription` | string | - | No | Description for creating/updating event (HTML allowed) |
| `eventStartDate` | string | - | No | Start date/time in ISO 8601 format |
| `eventEndDate` | string | - | No | End date/time in ISO 8601 format |
| `eventTimezone` | string | `"America/New_York"` | No | Timezone for the event (e.g., America/New_York) |
| `eventCurrency` | string | `"USD"` | No | Currency for ticket prices |
| `eventOnlineEvent` | boolean | `false` | No | Is this an online event? |
| `ticketClassName` | string | - | No | Name for creating ticket class |
| `ticketQuantity` | integer | - | No | Number of tickets available |
| `ticketPrice` | integer | - | No | Price per ticket in cents (e.g., 5000 = $50.00) |
| `ticketFree` | boolean | `false` | No | Is this a free ticket? |
| `venueName` | string | - | No | Name for creating venue |
| `venueAddress` | string | - | No | Street address for venue |
| `venueCity` | string | - | No | City for venue |
| `venueRegion` | string | - | No | State or region for venue |
| `venueCountry` | string | `"US"` | No | Country code for venue (e.g., US) |
| `status` | string | - | No | Filter events by status |
| `maxResults` | integer | `50` | No | Maximum number of results to return |
| `webhookUrl` | string | - | No | URL to send results to (Zapier, Make, n8n, etc.) |
| `demoMode` | boolean | `true` | No | Run with sample data (no access token required) |

*Required when Demo Mode is off.

---

## Pricing

This actor uses **pay-per-event** billing:

| Event | Description | Price |
| --- | --- | --- |
| API Request | Each Eventbrite API request processed | $0.01 |

**Demo mode is free** -- no charges for sample data.

---

## Troubleshooting

### "API key is required"

You have Demo Mode turned **off** but didn't provide an API key. Either:

- Turn Demo Mode **on** to test with sample data
- Add your API key in the input

### "API error 403" or "Unauthorized"

Your API key is invalid, expired, or doesn't have access to this specific API endpoint. Double-check your key and account permissions.

### "API error 429" or "Rate limit"

Too many requests. Wait a minute and try again, or reduce the number of items per run.

### No results or empty dataset

Check the run log for error messages. Common causes:

- Invalid input format (check the examples above)
- API key without proper permissions
- The target data doesn't exist or is too small to track

### How do I test without an API key?

Enable **Demo Mode** in the input. This returns realistic sample data so you can verify the output format works for your workflow.

---

**Built by John Rippy | [Actor Arsenal](https://actorarsenal.com)**