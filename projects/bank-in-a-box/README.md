# Bank-in-a-Box

**English** · [Русский](README.ru.md) · *2025*

I built a three-bank sandbox for VTB’s API hackathon. Teams could get a customer’s consent to access accounts, make transfers and check how the balances changed. I published the bank template on GitHub so participants could deploy their own instance.

[Source code and setup instructions](https://github.com/GalkinTech/bank-in-a-box) · [My engineering write-up on VTB’s blog (in Russian)](https://habr.com/ru/companies/vtb/articles/985546/)

## Testing a transfer between banks

An app gets a test customer’s consent, reads their accounts and initiates a transfer. After the transfer, it can read the balances again to verify the result. Teams used this environment to build a single financial profile across banks and services that work with transaction histories.

[![Architecture of a participant’s bank, including its customer and banker interfaces, API services and database](bank-structure.en.svg)](bank-structure.en.svg)

## How much traffic the sandbox handled

| At launch | Over the month |
| --- | --- |
| Three banks, 9,300 test customers and about one million generated transactions | Participants made about 1.5 million API calls |

I released the template for a single bank as a standalone public repository. It includes a customer portal, a banker’s dashboard, and APIs for accounts, consent, payments and banking products.

**Stack** · Python, FastAPI, PostgreSQL, SQLAlchemy, Docker Compose and Open Banking APIs.

[Component and data diagrams in the source repository](https://github.com/GalkinTech/bank-in-a-box/tree/main/docs/diagrams) · [← All projects](../../README.md)
