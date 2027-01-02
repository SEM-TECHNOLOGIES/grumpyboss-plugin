---
name: sale-and-holiday-ads
description: Plan sale ads and holiday ads for a small business, from the first hint to the last day, with true prices and a real end. Use when someone has an offer, a discount, an opening, an event or a new product, or wants ads for Black Friday, Christmas, Valentine's Day, Mother's Day or another holiday.
---

# Ads for something that ends

An offer needs four short ads that follow each other, not one ad four times.

Ask in one message for what is missing: what exactly, from which day to which, how many there are, the old and the new price, and how people get it. If they have told you, begin. Look for the rest on their website with `desk_website`.

| When | What it says | For example, a made-up shoe repair shop |
| --- | --- | --- |
| One or two weeks before | The date and a hint, without the price | "Winter boots, write down the 14th." |
| The first day | Everything: what, how much, until when, how to get it | "New heels for 15 until Saturday. Bring the boots, have a coffee, take them along." |
| In the middle | One question answered, or one thing that happened | "Yes, also the pair from the cellar." |
| The last day | What ends, and at what hour | "Saturday, six o'clock. Then the machine has a rest." |

The day after comes a thank-you, and no "extended because of great demand". People remember that, and wait the next time.

Each ad gets its own line and its own photo. Show all four in one go with `desk_ads`, and say beside it on which day and at what time each one goes out. After one yes, save them with `desk_save_ads`, the `set` that `desk_ads` gave and their time zone. That puts one ad on each of the next free days, so give each its own day afterwards with `desk_update_draft`, as the skill write-ad-copy-and-headlines describes. Their pictures stay as they are. If they have pressed the button on the card, the ads are saved already, and you only move them. Without these tools, write the four ads in the chat, with the day of each.

## Which holidays?

Not all of them. Ask: would a customer expect it from this business? A florist on Mother's Day, yes. A tax office on Valentine's Day only if the joke is really good. Two holidays done well bring more than twelve greetings.

- Work out the date for their country and this year. Mother's Day, for one, isn't on the same Sunday everywhere.
- People buy before the day, so begin when they decide: a gift one to two weeks before, a table or a trip three to six, a company party two months.
- Say the last day for orders and the hours on the holiday itself, and check that Google Maps says the same.
- On days of grief or faith don't sell. Say nothing, or say when you are closed.

## Prices that are true

- An old price only if it was really asked before, and for more than a few days. In the European Union it has to be the lowest one of the last 30 days.
- "Up to 50 percent" only if a good part of the goods really has it. Name one thing with its price, that is stronger anyway.
- How many there are, if there are few: "Eleven pairs" and not "while stocks last".
- "Today only" only if it is true.

If they can't afford a discount, offer something else: first choice, a later hour, wrapping, a small thing that goes with it, or their own time.

## When it is over

Sold out early, or a date has changed? Look with `desk_overview` which drafts still wait, and change them with `desk_update_draft`. Take off those that nobody needs any more with `desk_delete_draft`, after a yes. Remind the owner to take down or correct what is already public.
