# Release notes: Client Numbers View — Pilot Release 1

*Draft for PM review. Fictional example. Audience: pilot (2 commercial banking teams, Northeast: 6 RMs, 3 associates). Release date: 2026-11-16.*

## Headline
Open one screen for a client and see their balances, loans, treasury usage and open credit items, each with where it came from and when it was read.

## The problem this addresses
Preparing for a client review meant pulling numbers from four or five systems by hand. Associates cleaned core-system exports in Excel and waited 1–2 days for a treasury report. [source: 01-discovery-synthesis.md, P1] Old numbers could also slip through when a pack was copied from last quarter. [source: 01-discovery-synthesis.md, P3]

## What's new

**Find a client and open their numbers in one place.** Search for one of your clients by name and open a single view. The client name, client ID and the time of the most recent number appear at the top. [US-01]

**See balances and loans without exporting.** Each account balance and loan exposure shows its currency, amount to the cent and the time it was read from the core system. A client with no loans shows "No loans on record". [US-02]

**See treasury usage without asking for a report.** Treasury usage appears in the same view, read from the treasury portal, so you no longer need to request a report and wait. If you are not permitted to see treasury data for a client, the section says so and shows no treasury numbers. [US-03]

**See open credit items.** Each open item shows its type, amount, status, source system and the time it was read. [US-04]

**Check any number yourself.** Every number shows the system it came from, the time it was read (to the minute) and the source field or report name, within one click or tap. A number that cannot be traced to a source is not shown. It reads "Not available". [US-05]

**Know when a number is old or missing.** A number more than one business day old is labelled "Stale: last updated <date and time>". A missing number reads "Not available", never 0 or blank. A banner at the top counts and lists them, for example "2 numbers stale, 1 not available". [US-06]

**You only see your clients.** You see only clients you are assigned to. Associates assigned through two senior RMs see both RMs' clients. Each client view opened is logged for compliance. If your assignment is removed, access stops the next time you open the client. [US-08]

## Not in this release
- **Pre-filled review pack.** Not included. Keep building packs as you do today. Packs are not generated or exported from this view.
- **Automatic time and correction logging.** The pilot will use a manual time log instead.

No dates are promised for either item.

## Known issues
- **Treasury data refreshes once a day, at 07:00.** Treasury activity from today is not shown until the next refresh. The as-of time on each treasury number shows when it was read.
- **EUR currency account is shown converted to USD.** The original EUR amount and the exchange rate are not displayed yet.
- **Searching for a client you are not assigned to shows "No clients found".** This is intended, so the view does not reveal other clients' names.

## How to get help
Use the pilot support channel in Teams, staffed 8:00–18:00 ET. When you report a number you think is wrong, include the client ID, the number's label and the as-of time shown.
