# HoliGreet · Birthday greetings bot

**English** · [Русский](README.ru.md) · *2024-2026*

When a friend’s birthday is coming up, HoliGreet sends a Telegram reminder. In the same chat you can describe the greeting you have in mind, or send a photo and choose a style for a card. I built a Mini App for people who want finer control over the wording or want to share a gift list.

**[Open @HolidayGreetings_bot in Telegram](https://t.me/HolidayGreetings_bot)**

## A birthday message for one person

Suppose it’s my friend Anya’s birthday. We paint watercolours together. Last time we went out sketching, the ducks chased away all the birds we were trying to draw. Here’s what I could ask in the chat.

> Write a short birthday message for my friend Anya. Mention our sketching trip to the lake and suggest we go again on Saturday.

In the Mini App I can enter her name, the occasion, our relationship and the story in my own words. I can copy the result, shorten it or ask for more humour.

<a href="form-iphone.png"><img src="form-iphone.png" width="275" alt="Greeting form for Anya, with her birthday, our friendship and the memory of painting by the lake."></a>
<a href="greeting-iphone.png"><img src="greeting-iphone.png" width="275" alt="Birthday message inviting Anya back to the lake. Buttons underneath can shorten it, add humour or make it more formal."></a>

The example on the right reads: “Happy birthday, Anya! Remember unpacking our paint boxes by the lake, only for the ducks to chase off all our ‘models’? Here’s to more mornings like that, with paint on your fingers, a flask within reach and time to sit and draw. Same again on Saturday? I’ll bring the coffee.”

## A card and a gift for the same birthday

For the card, I can describe two paint boxes by the water, a flask and Anya’s open sketchbook, then choose an illustration style. In Telegram I can also send my own photo and ask the bot to turn it into a watercolour.

Anya can share her wish list with a link. A guest can see that someone has reserved the travel brush and the sketchbook is still available. After signing in, they can reserve a gift.

<a href="postcard-iphone.png"><img src="postcard-iphone.png" width="275" alt="Card design form with the lakeside scene and a choice of illustration styles."></a>
<a href="wishlist-iphone.png"><img src="wishlist-iphone.png" width="275" alt="Anya’s birthday wish list. The watercolour sketchbook is available and the travel brush is reserved."></a>

*Screenshots from a local instance of the Mini App. Anya, her greeting and her wish list are demonstration data.*

## How it works

I connected the Telegram bot and the web interface to a shared API. The bot accepts messages and photos, while the Mini App sends structured greeting options. The server calls OpenAI for text or images. PostgreSQL stores birthdays, wish lists and reservations. A separate worker checks the calendar and sends reminders through Telegram.

**Stack** · Python, pyTelegramBotAPI, FastAPI, SQLAlchemy, PostgreSQL, Next.js, React and the OpenAI API.

[← All projects by Alex Galkin](../../README.md)
