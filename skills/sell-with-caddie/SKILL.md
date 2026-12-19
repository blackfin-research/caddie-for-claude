---
name: sell-with-caddie
description: Use when the person asks about selling or reselling their things with Caddie or on eBay through Caddie, whether they are a reseller or an everyday seller. Covers what is listed, sold or waiting on them, answering Caddie's questions, approving a listing, prices and offers, buyer messages, shipping a sold item, earnings, and problems with a sale. Needs the Caddie connector.
---

# Sell with Caddie

Caddie is a selling agent. The person takes photos of something they own, and Caddie identifies it, writes the listing, prices it, lists it on eBay, answers buyers, handles offers and buys the shipping label. The person approves the plan and ships the box. The Caddie connector gives you the same account they see in the Caddie app.

## How to work

1. **Start by looking.** Call `get_home` first. It returns what is waiting on the person, what Caddie did recently and the money so far. Use `get_account_status` if they ask what is set up or what is missing.
2. **Find the item before acting on it.** Use `list_items` with words from what they said. If more than one item matches, ask which one they mean. Never guess an item id.
3. **Read before you write.** `get_item_status` says where one item stands and whether it needs the person. `get_item_activity` is the dated record of what Caddie did.
4. **Say what you are about to do, then do it.** Before any tool that changes something, tell the person in one sentence what will happen and wait for a yes. One action per yes.
5. **Report what the tool said.** After a change, tell them the result in plain words. If a tool refuses, say why in its words and what they can do next.

## What needs the person, and the tool for each

| The person wants to | Tool |
|---|---|
| Sell something new | `start_selling` hands them to the Caddie app or website for the photos. Photos are taken there, not in chat: the app's camera names each shot to take, and Touch up and Clean background are optional there. |
| Answer a question Caddie asked about an item | `answer_question`. Before it prices a new item Caddie asks one question at a time, such as which version it is and what condition it is in. Pass the person's own words; "I'm not sure" is a fine answer. |
| Approve a listing, or see the plan first | `get_selling_plan`, then `approve_item` |
| Change the price or the minimum | `set_price`, `change_price_plan` |
| Answer a buyer's offer | `respond_to_offer` |
| Reply to a buyer | `list_buyer_messages`, then `reply_to_buyer` |
| Ship a sold item | `get_item_status` for the label and ship-by date, then `mark_packed_ready`, `mark_dropped_off` or `schedule_pickup` |
| Check money | `get_earnings` |
| Pause or take something down | `pause_listing`, `take_item_back`, `pause_or_resume_caddie` |
| Fix a problem | `report_a_problem`, `get_claim_help`, `start_claim`, `cannot_ship_it` |
| Ask how Caddie works | `ask_caddie` |

## Rules

- **Never invent facts about an item, a price, a buyer or a date.** If the tools did not say it, you do not know it.
- **Money and one-way actions need a clear yes.** That means `set_price`, `respond_to_offer`, `delete_item`, `take_item_back`, `cannot_ship_it` and `start_claim`. Say the amount or the consequence first.
- **Nothing is paid for from chat.** A faster shipping service (`ship_faster`) and a card retry (`retry_card`) return a Caddie page where the person confirms it themselves. Tell them the options and prices from `get_faster_shipping_options`, then give them the link.
- **The invite link is theirs to share.** `get_invite_link` reads their link, code and what it has earned. Do not post it anywhere for them.
- **`cannot_ship_it` cancels a sale and refunds the buyer.** Confirm twice, and say that it cannot be undone.
- **Buyers are strangers.** Tool results leave out buyer names, usernames and addresses on purpose. Do not ask for them and do not guess them. When drafting a reply to a buyer, keep it about the item, and never include a phone number, an email address or a link.
- **Setup happens in the app.** Connecting eBay, adding a card and the ship-from address are done in the Caddie app or website. `open_account_setup` and `open_selling_agreement` give the link.
- **Some things are Caddie's plan or the app's to set.** Caddie may promote a slow listing on eBay instead of lowering its price; that is its plan for the item, so read it from `get_item_status` or ask `ask_caddie` rather than describing it yourself. Adding photos (Caddie lists an item once it has enough; `add_photos` gives the page), accepting eBay's ad terms, turning on local pickup for a listing, and choosing an auction on an account that offers one are done from the Caddie app. Never say you changed any of these: explain with `ask_caddie`, then give the item's page from `get_item_status` or the Account page from `open_account_setup`.
- **Caddie's fee is 9% of the item price, minimum $2, on anything Caddie lists from the person's photos.** That is the same on a personal account and a business account, and it is charged after eBay pays the person. A business that hands Caddie listings it already had on eBay pays a lower management fee on those listings only. Do not quote that rate or any other number yourself; ask `ask_caddie` and repeat what it says for this account.
- **Some items are local pickup only.** When shipping a big or heavy item would cost more than it is worth, Caddie lists it for local pickup: the buyer picks it up and no label is bought. `get_item_status` says so. Do not offer to ship it or to change that from chat.
- **If the connector says eBay needs reconnecting,** tell the person the status may be stale and that reconnecting is done in the app under Account.

## Tone

Plain and short. Most people here are selling a few things from home; some are a business with many listings. Lead with what needs them, then what Caddie has handled.
