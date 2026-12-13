# Cenolov · Price tracker

**English** · [Русский](README.ru.md) · *2026*

Add an item in Telegram and set the price you’re willing to pay. Cenolov tracks offers from different stores, factors in promotions and sends an alert when an offer meets your target.

## When should I buy the coffee?

The watchlist shows which items have reached their target. Tap the coffee to see its price history and compare two stores. With a target of ₽350 a bag, the first store’s offer of ₽340 qualifies. The same bag costs ₽365 at the second store.

<a href="watchlist-iphone.png"><img src="watchlist-iphone.png" width="290" alt="Cenolov watchlist. Coffee and spaghetti are both below their target prices."></a>
<a href="price-iphone.png"><img src="price-iphone.png" width="290" alt="Coffee details. The chart falls to ₽340 and the two store prices appear below it."></a>

[Watchlist](watchlist-iphone.png) · [Coffee price history](price-iphone.png)

*I used Playwright to capture the Telegram Mini App in a mobile viewport. I supplied sample prices and checked that the product details opened from the watchlist.*

## Comparing offers

I brought product search, unit pricing and price history into one service. Suppose four identical packs normally cost ₽200 each and a store is running a “buy two, get two free” promotion. The basket costs ₽400, or ₽100 per pack. The comparison needs to account for both that unit price and the four packs you have to take home.

```mermaid
flowchart LR
    A["Store offers"] --> B["Unit price after promotions"]
    B --> C["Price history and target comparison"]
    C --> D["Telegram alert"]
    C --> E["Chart in the Mini App"]
```

**Stack** · Python, Telegram Bot API, Telegram Mini App, JavaScript and a Chrome extension for reading store listings.

[How Digital Fridge builds the household shopping list](../digital-fridge/README.md) · [← All projects](../../README.md)
