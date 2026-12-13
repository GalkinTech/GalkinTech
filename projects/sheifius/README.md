# Shefius · A virtual waiter for restaurants and bars

**English** · [Русский](README.ru.md) · *2026*

Shefius lets guests order and pay at the table when they’re ready. At busy times, the paid order is already in the point-of-sale (POS) system, giving waiting staff more time to serve food and help guests.

A guest scans the QR code for their table and opens the Telegram bot or the restaurant’s web widget. They can name dishes, ask for a recommendation or change their order by voice or text. The agent checks the menu, shows the items and total, and provides a payment link. Once the payment provider confirms payment, Shefius sends the order and the prepaid amount to the POS against the correct table.

[Try the demo (in Russian)](https://shefius.gomvp.site) · [Watch the ordering demo with English subtitles](shefius.en.mp4)

## What the guest and the cashier see

| The guest adds a second cup | The cashier sees the paid item |
| --- | --- |
| ![The widget shows two cups of tea for ₽300](cart.png) | ![iikoFront shows a ₽150 black tea and a balance of zero](iiko.jpg) |
| In the widget demo, two teas cost ₽300. The guest can change the quantity before paying. | In a separate test, a guest paid ₽150 for one tea in Telegram. Order 2 appeared at table 2 in iikoFront with ₽0 left to pay. |

I checked the same sequence on an **r_keeper** test system. After a YooKassa payment, order 3.1 appeared at table 3. The POS recorded the ₽50 prepayment once, leaving a balance of ₽0.

## How the systems connect

![C4 system context. A guest orders through Shefius and pays the payment provider. Shefius verifies the payment and sends the paid order to the restaurant POS.](context.en.svg)

For the prototype, I connected **YooKassa via MCP**, **iiko via iikoCloud** and **r_keeper via White Server**. Robokassa, a different payment provider or another POS system would each need a separate adapter. For a new location using a supported system, we configure its merchant account, menu, tables and external payment type.

## Deployment options

| Where Shefius runs | What the restaurant needs |
| --- | --- |
| **On our infrastructure** | The administrator issues an MCP token for the restaurant’s YooKassa merchant account and shares POS integration access over a secure channel. Together we choose a menu and table, connect the bot or widget and check the first order. Payments go to the restaurant’s merchant account. |
| **On your infrastructure** | The service can run on a restaurant server or in its cloud. The application, order database and access keys stay in the customer’s environment. For a pilot, we agree on access to the POS, the payment service and the chosen communication channel. |

[Discuss a restaurant pilot (in Russian)](https://shefius.gomvp.site/pilot/) · [← All projects](../../README.md)
