# Hotel competitor rate watcher for n8n

An n8n workflow that checks the rates of the hotels you compete with every morning and emails you only when something moved.

![The workflow in n8n](workflow.png)

**Good to know first:** the default rate source is [my own Agoda scraper on Apify](https://apify.com/knagymate/fast-agoda-scraper), and it is paid. The workflow itself is free, and you can [use another source](#use-another-rate-source).

## What you get

An email like this (made-up hotels):

```text
Hotel rates: 3 changes

Next Friday (2027-01-08)
  * Hotel Aster: 142 EUR -> 168 EUR (+18%, terms changed: free cancellation -> non-refundable)
  * Olive Court: sold out (was 121 EUR)
  Now: My Hotel 135 EUR, Hotel Aster 168 EUR
  Sold out: Olive Court

Wednesday in two weeks (2027-01-13)
  No big moves.
  Now: Olive Court 98 EUR, Hotel Aster 110 EUR, My Hotel 115 EUR

Friday in two months (2027-02-26)
  * Hotel Aster: 150 EUR -> 129 EUR (-14%)
  Now: Olive Court 119 EUR, Hotel Aster 129 EUR, My Hotel 140 EUR
```

Each day it looks at three stays: next Friday, the Wednesday of the week after, and a Friday about two months out. These dates stay the same from Monday to Sunday, so every day is compared with the day before. On Monday they move on by a week and the first rates are saved again.

You get an email when a hotel

- changed its rate by 10% or more (you choose the limit),
- sold out, or came back on sale.

The first run emails you the starting rates. If the cancellation terms of the listed rate changed too, the report says so, because a cheaper non-refundable rate is not the same offer.

## Set it up

1. In n8n, create a workflow and choose **Import from File**, then pick [`workflow.json`](workflow.json).
2. Open **Settings** and fill in:

   | Field | Meaning |
   |---|---|
   | `hotels` | One Agoda hotel link or property ID per line, from any city. Add your own hotel too. |
   | `alertPercent` | Smallest change worth an email. |
   | `currency`, `nights`, `adults` | The stay to price. |

3. Open **Get hotel rates** and add a **Bearer Auth** credential with your [Apify API token](https://console.apify.com/settings/integrations).
4. Open **Send email**, set the addresses and your SMTP credential. Or replace it with Slack, Telegram or anything else, and use `subject` and `text`.
5. Click **Execute workflow** once and check the hotels in the report. Then activate the workflow.

n8n saves the rates only when the active workflow runs on schedule. Runs you start by hand never have anything to compare with.

## What it costs

You pay for one result per hotel and stay, sold-out hotels included. Five hotels are 15 results a day. On Apify's free plan that is about $0.07 a day, or $2 a month, and the plan includes $5 of credit a month.

## Limits

- Agoda only. Your rates on Booking.com or your own site are not checked.
- It compares the rate Agoda shows in its search results, not each room type.
- A link or ID that Agoda does not know is listed as `Not found` in the report. If nothing is found at all, you get an email about it.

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

**Pick three stays** gives it the hotels in `input.hotels` and the dates in `input.checkIn` and `input.checkOut`. To show hotels as `Not found` correctly, the source should also return the hotel's `url` if you list links instead of IDs.

## License

[MIT](LICENSE)
