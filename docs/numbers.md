# What the numbers mean

Vibe Check never makes up a number. If a tool doesn't record something, it shows as unavailable.

| Number | What it is |
| --- | --- |
| Tokens | Input plus output. Cached tokens are part of input, and reasoning tokens are part of output, so nothing is counted twice. |
| Estimated cost | What the same tokens would cost at today's published API prices. It is not your bill, and it is not what you paid for a subscription. |
| Sessions | Conversations with recorded usage or a message from you. A subagent with its own usage counts as a session. |
| Human requests | Messages you sent, as well as they can be told apart from automatic ones. Older history can include some automatic messages. |
| Model responses | Replies from a model. One request often leads to several. |
| Average tokens per session | Tokens divided by sessions. |
| Most expensive 24 hours | The 24 hours in a row with the highest estimated cost. |

## Prices

Prices are written into the code with a date and a source, in [`lib/pricing.ts`](../lib/pricing.ts), [`lib/claude-pricing.ts`](../lib/claude-pricing.ts), [`lib/cursor-pricing.ts`](../lib/cursor-pricing.ts) and [`lib/antigravity-pricing.ts`](../lib/antigravity-pricing.ts). They change when you [update](using.md#updating), and then past usage is priced again at the new rates.

- A model with no known price is never guessed. Its tokens count towards the total and are listed as unpriced.
- Extra charges for tools or regions are not included. If the speed setting wasn't recorded, the standard price is used.
- **Cursor** routes some work to models with no public price, such as Auto and newer Composer models. Synced events use the cost Cursor reports for them. CSV rows for them stay unpriced. The price for Composer 1 comes from third-party reviews.
- **Antigravity** doesn't record cache writes, so the cost of models that charge for them can be too low. Prices for a few Gemini Flash models come from third-party price lists, because Google doesn't list them. Google doubles its prices for Gemini 3.6 and 3.8 Flash on 1 January 2027. The code switches on that date by itself, and past usage is then priced at the new rate too.

## How usage is counted

- Repeated records of the same reply are counted once.
- A conversation that was forked from another keeps its own identity, so shared history isn't counted twice.
- Lines that are damaged or half-written are skipped, and the number skipped is reported.
- Files that haven't changed are not read again.
- The tools' file formats are private and can change without notice. If one does, numbers can be missing until you update.
