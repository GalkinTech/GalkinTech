# GoMVP · An AI platform for testing business ideas

**English** · [Русский](README.ru.md) · *Since 2024*

An entrepreneur describes a service in chat, chooses a design and publishes a website. When a visitor submits an enquiry, it appears in the dashboard and the owner gets a notification in Telegram or by email. In the same project, the owner can research the market, build a business model and prototype an app.

**My role.** I founded GoMVP and grew it from a Telegram bot into a web platform. I built the agents that turn a chat request into a sequence of changes to the project. GoMVP v2.0 ranked **first among the products of the month** on [Product Radar](https://productradar.ru/product/gomvp-v2-0/).

[Try GoMVP](https://gomvp.ru/) · [Open FotoDoc](https://fotodoc.gomvp.ru/)

## Built on GoMVP · FotoDoc

FotoDoc is a live ID photo service. GoMVP generated the site from its creator’s chat brief. The creator published it on the platform and connected payment processing. A visitor uploads a selfie, checks the preview and can pay for the finished file.

| Project workspace | Website analytics | Yandex Direct |
| :---: | :---: | :---: |
| <a href="./fotodoc-workspace.webp"><img src="./fotodoc-workspace.webp" height="100" alt="Open FotoDoc’s chat brief and website preview" /></a> | <a href="./fotodoc-analytics.png"><img src="./analytics-thumbnail.png" height="100" alt="Open the conversion funnel and visitor chart" /></a> | <a href="./fotodoc-direct.png"><img src="./fotodoc-direct.png" height="100" alt="Open the search campaign funnel" /></a> |
| The brief, reference and generated site | Photo selection, processed preview and payment · 2 to 8 December | Ad impressions, clicks and purchase goals · 17 to 23 November |

Select a thumbnail for the full screenshot.

**Results for 17 to 23 November 2026.** Yandex Metrica recorded 360 visits. In 145 of them the visitor selected a photo, and in 72 they saw the processed preview. Across all channels, GoMVP processed **10 payments totalling ₽1,990**. The search campaign received 342 clicks from 2,476 impressions that week. Yandex Direct attributed four visits that reached the purchase goal to that campaign.

## GoMVP architecture

**C4 level 1 · System context.** The creator works in the GoMVP dashboard. Visitors interact with the published site. The platform connects both experiences to content generation, advertising and payments.

<a href="./gomvp-context.en.svg"><img src="./gomvp-context.en.svg" width="620" alt="The creator and the visitor use GoMVP. The platform calls AI providers, works with Yandex Direct and Metrica, and receives payment updates from YooKassa." /></a>

Inside GoMVP, the Next.js dashboard calls a Django API. LangGraph runs the generation steps and streams progress to the chat using Redis and server-sent events (SSE). PostgreSQL stores projects, document versions and orders.

## What you can do in GoMVP

- **Build and publish a site.** Describe the task in chat, choose a design, check the mobile layout and publish on a custom domain or a GoMVP subdomain. Text and images are editable directly in the preview.
- **Test demand.** Create a survey, share the link and review the responses. For in-depth interviews, the platform helps formulate hypotheses and questions, then analyses the recording by speaker.
- **Launch ads in Yandex Direct.** GoMVP suggests ad copy and keywords based on the site. The owner selects a region and weekly budget, reviews the draft and launches the campaign. They can track spend and cost per lead, pause ads or apply suggested changes. [Campaign setup guide (in Russian)](https://gomvp.ru/docs/how-to/kontekstnaya-reklama)
- **Review analytics.** The dashboard shows traffic sources, clicks, enquiries and conversion rates. A store owner can follow the path from visit to payment, compare channels and review session recordings to see where visitors leave.
- **Handle leads and sales.** Form submissions go to the inbox and trigger Telegram or email notifications. Stores can use a catalogue, cart and checkout, with payments going to the owner’s YooKassa merchant account.
- **Connect other tools.** Yandex Metrica adds click maps and session replay. Through the MCP connector, an owner can grant ChatGPT, Claude or a code editor access to a selected project and refine its business model in a familiar chat.

## What the platform produces

Each project document or prototype can be opened on its own, discussed in chat and saved as a new version. Materials can also be combined. For example, a product concept, market analysis and financial model can become an investor presentation.

| Task | What the creator gets |
| --- | --- |
| Describe the idea and its audience | A product concept, audience profiles, market research and competitor analysis |
| Test the economics | A Lean Canvas and a financial model covering revenue, costs and the break-even point |
| Design the system | Use cases, sequence diagrams, C4 architecture, a database schema and an API specification |
| Show a working MVP | A website with an enquiry form or an app with logic and data |
| Hand the project to a team or investor | Documentation assembled from selected materials, such as a technical specification or PRD, and a pitch deck exportable to PDF and PowerPoint |

## How website generation works

**Following the brief.** A router distinguishes a new site from an edit to an existing one. A LangGraph workflow sets the steps for that task. The creator can check the output against the brief. If they specified an exact headline and section order, for instance, they can see which requirements were met and where a change is needed.

**Editing a live site.** A change requested in chat creates a working version. The owner checks the preview while visitors keep seeing the published site. An earlier version can be restored from history and republished without running generation again.

**Investigating AI errors.** In Langfuse I can inspect the route the agent chose and the model’s response at a particular step. I use regression scenarios to retest changes. One checks that the navigation links still point to the right sections after a page edit.

**Browser automation.** I built a FastAPI and Playwright service that opens pages in Chromium and captures screenshots. Playwright also runs end-to-end sign-in and OAuth tests in GitHub Actions. Failed runs retain traces and video.

**Stack** · Python, Django, PostgreSQL, Redis, LangGraph, Langfuse, Next.js, TypeScript, FastAPI and Playwright.

[← All projects](../../README.md)
