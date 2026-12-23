# Hotel competitor rate watcher for n8n

An n8n workflow that checks the rates of the hotels you compete with every morning and emails you only when something moved.

![The workflow in n8n](workflow.png)

**Good to know first:** the default rate source is [my own Agoda scraper on Apify](https://apify.com/knagymate/fast-agoda-scraper), and it is paid. The workflow itself is free, and you can [use another source](#use-another-rate-source).

## What you get

An email like this (made-up hotels):

```text
Syntagma: 3 changes

Next Friday (2027-01-08), 16 hotels in Athens
  * Hotel Aster: 142 EUR -> 168 EUR (+18%, terms changed: free cancellation -> non-refundable)
  * Olive Court: sold out (was 121 EUR)
  Now: My Hotel 135 EUR, Hotel Aster 168 EUR
  Sold out: Olive Court

Wednesday in two weeks (2027-01-13), 16 hotels in Athens
  No big moves.
  Now: Olive Court 98 EUR, Hotel Aster 110 EUR, My Hotel 115 EUR

Friday in two months (2027-02-26), 16 hotels in Athens
  * Hotel Aster: 150 EUR -> 129 EUR (-14%)
  Now: Olive Court 119 EUR, Hotel Aster 129 EUR, My Hotel 140 EUR
```

Each day it looks at three stays: next Friday, the Wednesday of the week after, and a Friday about two months out. These dates stay the same from Monday to Sunday, so every day is compared with the day before. On Monday they move on by a week and the first rates are saved again.

You get an email when a watched hotel

- changed its rate by 10% or more (you choose the limit),
- sold out, or came back on sale.

The first run emails you the starting rates. If the cancellation terms of the listed rate changed too, the report says so, because a cheaper non-refundable rate is not the same offer.

## Set it up

1. In n8n, create a workflow and choose **Import from File**, then pick [`workflow.json`](workflow.json).
2. Open **Settings** and fill in:

   | Field | Meaning |
   |---|---|
   | `destination` | District or city on Agoda. A district keeps the list short and cheap. |
   | `hotels` | One hotel per line: part of its Agoda name, or its Agoda property ID. Add your own hotel too. |
   | `starRating` | Star classes to include, for example `4,5`. |
   | `maxItems` | Most hotels to fetch per stay. Keep it above the number of hotels in the list. |
   | `alertPercent` | Smallest change worth an email. |
   | `currency`, `nights`, `adults` | The stay to price. |

3. Open **Get hotel rates** and add a **Bearer Auth** credential with your [Apify API token](https://console.apify.com/settings/integrations).
4. Open **Send email**, set the addresses and your SMTP credential. Or replace it with Slack, Telegram or anything else, and use `subject` and `text`.
5. Click **Execute workflow** once and check the hotels and the city in the report. Then activate the workflow.

n8n saves the rates only when the active workflow runs on schedule. Runs you start by hand never have anything to compare with.

## What it costs

You pay for every hotel in the list, not only for the ones you watch. The default setup, 4 and 5 star hotels around Syntagma in Athens, returns 16 hotels per stay, so 48 a day. On Apify's free plan that is about $0.20 a day, or $6 a month, and the plan includes $5 of credit a month. A whole city costs much more: all 4 and 5 star hotels in Athens were 265 per stay.

## Limits

- Agoda only. Your rates on Booking.com or your own site are not checked.
- It compares the rate Agoda shows in its search results, not each room type.
- Place names can surprise you: `Plaka` finds a place on Naxos, not the one in Athens. The report names the city, so check it on the first run.

## Use another rate source

Replace **Get hotel rates** with any node that returns one item per hotel and stay with these fields:

| Field | Example |
|---|---|
| `name` | `"Astor Hotel Athens"` |
| `propertyId` | `12345` |
| `checkIn` | `"2027-01-06"` |
| `pricePerRoomPerNight` | `142.5` |
| `isSoldOut` | `false` |
| `priceCancellationPolicy` | `"FreeCancellation"`, optional |

**Pick three stays** gives it the dates in `input.checkIn` and `input.checkOut`.

## License

[MIT](LICENSE)
