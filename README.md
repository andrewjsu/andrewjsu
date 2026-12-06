# Andrew Su

Anaheim, CA, open to remote work. [X](https://x.com/andrewjwsu) · [LinkedIn](https://www.linkedin.com/in/andrewsu93/)

## What I'm building with Grok

I run a household, a portfolio of 20+ rental units across Michigan, Ohio and Indiana with four property managers, operations for my church, and a couple of small businesses. The coordination load was the real bottleneck, so I built a team of Grok Bots to carry it with me.

A chief-of-staff bot takes my requests and routes each one to the specialist that owns it: inbox, bookkeeping, cash-flow planning, archive search and research, bill pay, invoicing, church work, and a Discord bot that tracks my prop-firm accounts.

Day to day, they triage my inbox, keep my books and cash-flow plan current, line up bills and invoices for my approval, track the rentals and church work, and find any document I need, so my time goes to decisions instead of follow-up.

The design principle is simple: the bots supply judgment, and code enforces the rules. Nothing goes out under my name until I approve the draft. Small Python checks cover the rest. A page can't publish until it passes a quality check, one bot can't act for another without a logged approval, every draft is logged so nothing is sent twice, and a recurring check flags bank feeds that have stopped syncing.

The bots run on Grok Bot, and I write their skills and checks with Grok Build.

## Background

I came to engineering through go-to-market, not a CS degree. I spent over a decade in sales engineering and customer success, working with executives and ops teams to find the real problem and match the right tool to it. I taught myself to build along the way, and now I work as a forward deployed engineer on enterprise accounts, helping large teams put AI into their day-to-day work.

## Praxwise

Praxwise is my consulting practice, and I work as a fractional CTO for the businesses I partner with. I'm not a vendor who hands off a tool and leaves. I join the team, learn how the business actually runs, and take shared ownership of the outcomes the owners care about.

What I bring goes beyond AI expertise. I sit between the business side and the technical side: I can talk margins, bids, and fulfillment with an owner in the morning and design the system that moves those numbers in the afternoon. Every build starts from a business objective, and the agents and automations follow from it, with code and a person in the loop before anything goes out.

For a regional glass and glazing company, I built a bid estimator that lives in the estimator's Google Sheet, backed by a Cloud Run API and PostgreSQL. It collects job documents from Gmail and Drive, uses Vertex AI to pull out findings, and holds them for review before they can change the bid. On the live pilot, measured bid reads dropped from about a minute to a few seconds.

For an apparel company, I built warehouse tooling that turns pick tickets and factory packing lists into carton audit sheets and stickers, plus a Cloud Run service that uses Vertex AI to draft tech packs from source files, with Python checks before anything is mailed.

Client work stays in private repos. I'm glad to walk through a demo or an architecture overview.

## Tools

- Building: Grok Build, Cursor, Codex, Claude Code
- Running agents: Grok Bot, with Python checks and a shared approval log
- Models: Grok, Claude, GPT, Gemini

## Open to

Enterprise AI, solutions engineering, technical go-to-market, roles focused on putting agents into production, and fractional CTO or advisory work with owner-led businesses.
