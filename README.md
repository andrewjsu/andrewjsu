# Andrew Su

I build with Grok. Grok Bots handle work across my household, rentals, church operations, and small businesses.

- X: [andrewjwsu](https://x.com/andrewjwsu)
- GitHub: [andrewjsu](https://github.com/andrewjsu)

A chief-of-staff bot routes asks to specialist bots: inbox and EA, bookkeeping, cash-flow planning, archive search and research, bill pay, invoicing, prop-firm account tracking, and church work.

Every outgoing email goes through a draft I approve.

Small Python gates check the bots' work:

- A Page quality check runs before publishing.
- An approval ledger check runs before one bot acts for another.
- A draft log records outgoing drafts so nothing is sent twice.
- A connection check flags stale bank feeds.

Prop Farm is a Grok Bot and a Discord poller. It records admin facts, open payouts, and items waiting on me. Fact-check and send gates have to pass before anything is posted.

I use Grok Bot to run these bots, and Grok Build to write the skills and gates.
