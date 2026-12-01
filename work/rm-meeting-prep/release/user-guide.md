# User guide: Client Numbers View (Pilot Release 1)

*Draft for PM review. Fictional example. Describes only what ships on 2026-11-16.*

Plain terms: **As-of time** is when a number was last read from its source system. **Stale** means the as-of time is more than one business day old.

## How to prepare for a client review

### 1. Open the client
1. Go to the client search and type part of the client's name, for example "Acme".
2. Select the client from the results.

**What you see:** the client view. At the top are the client name, client ID and the as-of time of the most recent number.

**If something is wrong**
- *"No clients found":* the client is not assigned to you, or the name is misspelled. Check the spelling. If the client should be yours, ask your team lead to check your assignment. The view will not show other clients.
- *"You do not have access to this client"* (opening a direct link): you are not assigned to this client.
- *"Source systems unavailable. Try again later":* no source system answered. No numbers are shown. Select retry. If it persists, contact pilot support.

### 2. Read balances and loan exposure
**What you see:** one line per deposit account and per loan, each with currency, amount to the cent, source ("Core system") and as-of time.

- A client with no loans shows **"No loans on record"**. That is different from a loan of zero.
- The EUR currency account is shown **converted to USD**. The EUR amount and exchange rate are not shown yet. If you need them for the meeting, get them from the core system.
- If the core system does not respond within 10 seconds, these sections show **"Not available"** with the reason "Core system did not respond". No older number is shown in its place.

### 3. Read treasury usage
**What you see:** treasury usage fields with the source "Treasury portal" and an as-of time.

- Treasury data refreshes **once a day at 07:00**. Treasury activity from today is not included. If the client may have traded today, check with the treasury team.
- *"You do not have access to treasury data for this client":* you are not permitted to see it. No treasury numbers appear. Ask your team lead or compliance.
- *"Not available":* the treasury portal did not respond. The rest of the view still loads. Reload later.

### 4. Read open credit items
**What you see:** each open item with type, amount, status, source system and as-of time. If there are none, the section reads **"No open credit items"**.

### 5. Check that each number is right
1. Look at the banner at the top. If it says something like "2 numbers stale, 1 not available", it lists each one.
2. For any number, open its source details (one click or tap). You see the system, the as-of time and the source field or report name.
3. For a stale or unavailable number, get a current value from the source system before using it with a client.
4. To pick up a change made in the source after you opened the view, reload the view. You see the new value and as-of time.

**Missing or stale:**
| What you see | What it means | What to do |
|--------------|---------------|-----------|
| "Stale: last updated <date and time>" | The number is more than one business day old | Check the source system before relying on it |
| "Not available" | The number is missing, could not be traced to a source, or the source did not respond | Read the reason shown. Reload. If it persists, contact pilot support |
| Banner count at the top | How many numbers need attention | Work through the list in the banner |

### 6. Build your pack
Packs are **not** created from this view in this release. Build your pack as you do today, and copy numbers from the view, keeping the as-of times. Do not copy numbers marked stale or not available without checking them.

### 7. Log your time
The pilot uses a **manual time log**. Your pilot lead will tell you how to fill it in.

## Getting help
Pilot support channel in Teams, 8:00–18:00 ET. Include the client ID, the number's label and its as-of time.
