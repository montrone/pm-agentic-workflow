# In-app guidance: Client Numbers View (Pilot Release 1)

*Draft for PM review. Fictional example. Copy is under 25 words each.*

| Placement (screen, element) | Trigger | Copy | Story |
|---|---|---|---|
| Client search, search box | First visit | Search your clients by name. You only see clients assigned to you. | US-01, US-08 |
| Client search, results area | No match | No clients found | US-01, US-08 |
| Client view, direct link | Not assigned | You do not have access to this client | US-08 |
| Client view, whole page | All sources unreachable | Source systems unavailable. Try again later | US-01 |
| Client view, header | First visit | Every number shows where it came from and when it was read. Open any number to check it. | US-05 |
| Loans section | Empty state | No loans on record | US-02 |
| Balances section, EUR account row | Always (known limit) | Shown converted to USD. The EUR amount and exchange rate are not shown yet. | US-02 |
| Balances or loans section | Core system error or timeout | Not available. Core system did not respond | US-02 |
| Treasury section, header | First visit | Treasury data refreshes once a day at 07:00. Today's activity is not shown. | US-03 |
| Treasury section | No permission | You do not have access to treasury data for this client | US-03 |
| Treasury section | Portal unreachable | Not available. Treasury portal did not respond. The rest of the view still loads. | US-03 |
| Credit items section | Empty state | No open credit items | US-04 |
| Credit items section | Source unreachable | Not available. The other sections still load. | US-04 |
| Any number, source details | Click or tap | System, time read and source field. Compare with the source if unsure. | US-05 |
| Any number | Stale (over 1 business day) | Stale: last updated <date and time> | US-06 |
| Any field | Missing or untraceable | Not available | US-05, US-06 |
| Top banner | Any stale or unavailable number | <n> numbers stale, <n> not available. Check these before the meeting. | US-06 |
| Client view | Reload after source change | Showing the latest value and time read. | US-06 |

*Note: the PRD gives no exact "Not available" reason text for credit items (US-04), so the wording above is a draft. Confirm with engineering.*
