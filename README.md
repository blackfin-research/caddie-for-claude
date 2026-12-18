# Caddie for Claude

Caddie sells your things on eBay for you. You take photos in the Caddie app, and Caddie identifies the item, writes the listing, prices it from real sold prices, lists it on eBay, answers buyers, handles offers and buys the shipping label. You approve the plan and ship the box.

This plugin brings your Caddie account into Claude. Ask what is waiting on you, what sold this week and what you have earned. Answer the questions Caddie asked about an item, approve a listing, change a price or your minimum, answer an offer, reply to a buyer, and mark a sold item packed or dropped off. Claude says what it is about to do and waits for your yes before anything that changes your listings or money.

## What is in it

- **The Caddie connector** (`.mcp.json`): Caddie's own server at `https://api.caddieapp.dev/mcp`. You sign in to your Caddie account with OAuth the first time Claude uses it. The plugin sends your requests to that server and nowhere else, and it runs nothing on your computer.
- **The Sell with Caddie skill** (`skills/sell-with-caddie`): how Claude should use the tools, which actions need your yes, and what is done in the Caddie app instead (photos, connecting eBay, adding a card, your ship-from address).

## What it never does

It never pays for anything from chat, never shows a buyer's name, username or address, and never takes photos. Those happen in the Caddie app or at caddieapp.dev.

You need a Caddie account. Caddie is its own service, made by Blackfin Research LLC, and lists on eBay through eBay's official API.

- Privacy: https://www.caddieapp.dev/legal/privacy
- Terms: https://www.caddieapp.dev/legal/terms
- Support: support@caddieapp.dev
