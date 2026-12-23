# Best AI App Builder: Newly's Real Pricing, How Its Credits Actually Work, and When to Pick Something Else

"Best AI app builder" is a question about output, not prompts. Every tool on the market can turn a paragraph into something clickable. What separates them is what you're holding a month later: native code or a web wrapper, a database you control or one you don't, and a bill you can predict or one that surprises you at the tenth edit.

After going through Newly's own pricing page, billing documentation, FAQ, and changelog, plus independent hands-on reviews from testers who ran real builds on it, here's the short version: **Newly is the strongest pick if you want a true native iOS or Android app in real React Native code that you own outright. It's the wrong pick if you want a free trial, a web-based client portal, or a vendor with SOC 2 paperwork.**

One disclosure before anything else: the links in this article are affiliate links, and I earn a commission if you buy through them. Every price and fact below is exactly what you'd see going to Newly directly — the commission changes nothing on your bill.

## What Newly is, in one paragraph

Newly (at newly.app and in Newly for Mac) takes a plain-English description and has its AI agent build a complete native mobile app — iOS and Android — using React Native and Expo, the same stack that companies like Microsoft, Shopify, and Tesla use for their own apps. The backend (Supabase) is included, with authentication, a database, payments, real-time updates, and third-party integrations supported. The distinguishing claim, which holds up against its own documentation: you get full source code ownership, and the company explicitly markets itself as having no vendor lock-in. It's aimed at e-commerce stores, marketplaces, booking systems, fitness trackers, social apps, and similar — not at web dashboards.

If that description matches what you're trying to build, here's where to look:

👉 [Newly's pricing and app builder](https://newly.app/?ref=li1t)

## Every plan, price, and credit amount

Newly has no free plan. A new account starts with 0 credits, and nothing builds until credits arrive — you buy a plan, a top-up, or claim a gift. That's stated plainly in the official docs, and it's the single biggest difference between Newly and almost every competitor.

Here is the full credit ladder. Every tier gives 4 credits per $1, billed monthly, cancel anytime:

| Plan | Price per month | Credits per month | Where to buy |
| --- | --- | --- | --- |
| Newly Apex | $25 | 100 | [Start on Apex, $25/mo](https://newly.app/?ref=li1t) |
| Newly Apex | $50 | 200 | [Apex $50/mo, 200 credits](https://newly.app/?ref=li1t) |
| Extended tiers | $100 | 400 | [Buy via Billing in-app](https://newly.app/?ref=li1t) |
| Extended tiers | $200 | 800 | [Buy via Billing in-app](https://newly.app/?ref=li1t) |
| Extended tiers | $400 | 1,600 | [Buy via Billing in-app](https://newly.app/?ref=li1t) |
| Extended tiers | $800 | 3,200 | [Buy via Billing in-app](https://newly.app/?ref=li1t) |
| Extended tiers | $1,600 | 6,400 | [Buy via Billing in-app](https://newly.app/?ref=li1t) |

The public pricing page currently showcases the $25 and $50 tiers; the billing docs list the full ladder for teams that need volume. The $25 and $50 tiers include the Newly Agent, iOS and Android builds, publishing to TestFlight and the App Store and to Google Play, app landing pages and domains, and human chat support.

Five billing rules worth knowing before you click buy:

- **Plan credits don't roll over.** Whatever you don't use expires at the end of each monthly allowance; next month's arrive on schedule. Buy the smallest tier that fits one month of work, not the one that fits your ambition.
- **Top-ups exist, at a premium.** A one-time purchase from $5.80 to $2,900 buys $5 to $2,500 worth of credit, costs about 16% more per credit than plan credits, and lasts 12 months from purchase. Top-ups are spent only after your plan credits run out. Newly may require you to hold a plan before buying one-time credits.
- **Spending order is fixed:** plan credits first, then top-ups, then any credits Newly granted you. Within each kind, the soonest-expiring credits go first.
- **Only the organization owner can buy.** Admins on a project get no billing rights at all — a sensible split if you're handing build access to teammates.
- **Gift links exist.** If Newly sends you one, it's one free month of the $25 plan (100 credits), no card required, valid only for accounts without a plan, and it expires 30 days after creation. Don't count on finding one; buy on the assumption you're paying.

## How credits are actually spent — including the thing Newly's own FAQ gets wrong

This is the part most reviews skip, and it's the part that determines whether your bill makes sense.

Since September 15, 2026, Newly bills by effort, not by message. The changelog states it directly: credits follow how much work the agent does, not how many messages you send. The docs explain that every step — reading your project, writing code, building, checking the app — draws credits, so a quick question can cost a fraction of a credit while a first build or a long fix can use dozens.

Here's the wrinkle: **Newly's own FAQ still describes the retired model**, saying one AI agent run equals one credit regardless of work done. Independent reviewers flagged this discrepancy in October 2026, and the FAQ page is the one buyers land on from search. The changelog is the current truth. Treat any per-credit estimate you read on the FAQ with skepticism.

That FAQ does carry the only published build estimates — simple apps 10–30 credits, feature-rich apps 50–100, complex apps 200+ — but those numbers predate the switch to effort-based billing, so expect drift. On the $25 plan, a feature-rich build by those old figures would eat most of a month's credits.

Two honest risk warnings:

- **There is no spending cap.** The docs state there's no setting to limit how many credits your organization spends, and no per-message or per-chat cost history to reconstruct where they went. A long debugging loop can burn credits silently.
- **The rescue valve costs 16% more.** If you run dry mid-build, a top-up gets you through, but budget for it.

One behavior reported by an independent reviewer that I haven't seen elsewhere in this category: when the reviewer's prompt contained an ambiguous figure, the agent flagged it and refused to guess rather than silently resolving it. Small thing, but it's the difference between an agent you trust with specs and one you have to double-check constantly.

## What you actually own

The code is genuinely exportable, in two forms:

- **Released code:** a ZIP from Settings (described as "everything Newly builds your app from, minus the folders a fresh npm install recreates") containing the React Native project and backend code.
- **Draft code:** the CLI — `npm i -g @newly/cli`, then `newly pull <project-id>` — gets the state your chats are currently working on.

What you cannot do is push code back in. Once you take the project elsewhere and start editing, Newly can't re-import your changes. That's a one-way door, not a lock-in — but know which direction it opens before you start.

## Publishing to the App Store and Google Play

Both are supported from the $25 tier, but the developer accounts are yours to buy separately: the Apple Developer Program runs $99 a year and a Google Play developer account is a one-time $25. Domains and connected services also cost extra outside the plan.

The Apple step deserves a specific mention. To publish, Newly asks for your Apple ID and password in its own web form to create an App Store Connect API key. It states the pair is never stored and is used once, offers a "use your own Apple key instead" option for anyone unwilling to hand over credentials, and lists in full every object it will create in your Apple account — the API key, app record, bundle ID registration, capabilities, a distribution certificate, a provisioning profile, and a TestFlight group. One reviewer declined to type in the password and used the alternative. If you're uncomfortable with the trade, take the "use your own key" path; it exists for exactly this reason.

## Where the friction shows up

Three things independent testing surfaced:

- **Build times run longer than the estimates.** One reviewer timed a real build at 35 minutes 38 seconds end-to-end, against a 12-minute in-product estimate and a two-to-five-minute marketing claim. Queue time was a big part of it. Plan your afternoon, not your coffee break.
- **No SOC 2 or ISO 27001 certification appears anywhere in the public policy.** An enterprise DPA is offered on request. If your client's procurement process demands an audit report, ask before you build, not after.
- **The changelog shows active maintenance**, which cuts the other way: Android signing failures for apps named in non-Latin scripts were fixed on October 26, 2026, Apple Search Ads campaigns became manageable from inside Newly on October 24, and on October 27 the agent gained the ability to build a landing website for your app from its own code.

## Where competitors beat it — said plainly

No tool wins every scenario, and pretending otherwise is how people end up refunding. Here's where the honest answer is "not Newly":

- **Web-based client portals and business apps with user permissions.** Multiple 2027 tool roundups put Softr at the top for exactly this: it builds the database, user groups, and record-level permissions on the first pass, and visual edits don't consume AI credits. Bubble offers more front-end design freedom for complex web apps. Neither builds native mobile the way Newly does.
- **Internal tools on spreadsheet data.** Glide is built for it; its apps run in the browser and don't publish to the stores at all, which is fine for the use case.
- **Prompt-to-code web apps with a free tier to try first.** Lovable and Bolt both let you start at $0 and publish something on a free or near-free plan. Lovable's mobile output is beta and its docs list missing features like home screen widgets, Live Activities, and watch apps; its credit metering has drawn complaints for billing 0.50 credits just to turn a button gray. Still, if "try before paying" is non-negotiable, those tools win and Newly loses — there is no free way into Newly.
- **Native apps with a different tech stack.** Rork generates Swift and Kotlin, and FlutterFlow offers visual editing with exportable Flutter code. Both are legitimate alternatives if React Native isn't your preference.
- **Procurement-heavy environments.** If SOC 2 documentation is a hard requirement, look at tools that publish it.

Newly's lane is narrow but deep: a real native app, in standard React Native and Expo code, with a complete Supabase backend, that you can download, run on your own phone, and take anywhere. Base44, by comparison, puts your web app in a native web-view wrapper for the stores — an App Store listing, but not a native app. That distinction is the whole reason Newly exists.

## Who should buy, and who shouldn't

**Buy Newly if:** you're building a mobile app for the App Store or Google Play, you want production-grade native code rather than a template or webview, you're comfortable paying before your first build, and you or a developer on your side can review the source you export.

**Skip Newly if:** you need to test-drive at $0 first, you're building a web portal rather than a mobile app, or your organization requires third-party security certifications up front.

**On plan size:** start at $25 with 100 credits. Plan credits expire monthly, so an unused $50 tier is wasted money; a top-up costs only 16% more per credit when you genuinely need more mid-month. If your first build goes long, top up. If you finish with credits to spare, you've sized correctly — upgrade next month only when a project demands it.

👉 [Start building on Newly Apex, $25/month](https://newly.app/?ref=li1t)

The bottom line: most "best AI app builder" lists rank tools by how impressive the first prompt looks. The question that actually matters is what you're holding when the bill arrives — and on that question, for native mobile, Newly's answer is the cleanest in the category: real code, full ownership, no lock-in, and a pricing page that tells you the uncomfortable parts (no free tier, no rollover, no cap) instead of hiding them.
