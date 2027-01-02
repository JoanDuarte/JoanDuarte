# Joan Duarte

[joanduarte.com](https://joanduarte.com) · [LinkedIn](https://www.linkedin.com/in/joanduarte) · [X](https://x.com/jotyduarte)

I run [Stevay](https://stevay.com/en), a software studio. We build custom software and AI agents for companies in agriculture, industry, retail and construction. I talk to the customers and lead engineering, from the first meeting to production.

### How I work

With a team of AI agents on [Orca](https://github.com/stablyai/orca). They follow [jdstack](https://github.com/JoanDuarte/jdstack), [pstack](https://github.com/backnotprop/pstack) adapted to how I work: a short spec, tests, a reviewed PR and proof that it works.

### Stevay's Products

- **[Catherby](https://catherby.app/en)** · TypeScript, Postgres. Agents that run a farm's back office: sales, stock, partners, payroll. They ask a human before they move money.
- **[Flare](https://heyflare.app)** · React Native (Expo), LiveKit, ElevenLabs. Voice-first social app on iOS and Android. #3 Product of the Day on [Product Hunt](https://www.producthunt.com/products/flare-9).
- **[Verelyn](https://verelyn.com)** (closed in 2026) · TypeScript, Postgres, MCP. A newsroom of AI agents built around one reader. They compared every report of the same event and sent a briefing at 7 am with its sources.

### Stevay's Clients

- **[RiderX Motos](https://riderxmotos.com)** · Motorcycle dealership. CRM, online store and ads.
- **[Serrat](https://serratsrl.com.ar)** · Car parts factory. We automated its purchase and sales orders.
- **Puerto Femos** · Industrial belts. We automated how belts are cut and made to order.
- **[La Cortinería](https://lacortineriadeco.com)** · Made-to-measure curtains. The system that runs its sales: supplier prices, quotes, orders, a WhatsApp agent and QR payments.
- **[Duamak](https://duamak.com.ar)** · Construction company. Website, ERP integration, ads, and a WhatsApp agent that answers every lead they bring.
- **[ObraYa](https://obraya.ar)** · For an architect. Contractors describe a job on WhatsApp and get a quote to approve.

Before Stevay: [Inception Crypto](https://instagram.com/inception.crypto) (we ran 150 Bitcoin miners) and [DL3ARN](https://dl3arn.vercel.app) (verifiable academic credentials).

### Open source

I like helping fix bugs in projects I use or find interesting. 56 fixes merged in 8 projects:

- [Strands Agents](https://github.com/strands-agents/shell) · AWS's SDK for AI agents · [2 fixes](https://github.com/strands-agents/shell/pulls?q=is%3Apr+is%3Amerged+author%3AJoanDuarte)
- [Orca](https://github.com/stablyai/orca) (YC W22) · app for running AI agents · [38 fixes](https://github.com/stablyai/orca/pulls?q=is%3Apr+is%3Amerged+author%3AJoanDuarte)
- [LiteLLM](https://github.com/BerriAI/litellm) (YC W23) · one API for every AI model · [4 fixes](https://github.com/BerriAI/litellm/pulls?q=is%3Apr+is%3Amerged+mentions%3AJoanDuarte)
- [EigenPal](https://github.com/eigenpal/docx-editor) (YC W26) · Word editor for the web · [6 fixes](https://github.com/eigenpal/docx-editor/pulls?q=is%3Apr+is%3Amerged+author%3AJoanDuarte)
- [ElevenLabs](https://github.com/elevenlabs/packages) · voice AI · [1 fix](https://github.com/elevenlabs/packages/pulls?q=is%3Apr+is%3Amerged+author%3AJoanDuarte)
- [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) · trading engine · [2 fixes](https://github.com/nautechsystems/nautilus_trader/pulls?q=is%3Apr+is%3Amerged+author%3AJoanDuarte)
- [Electricity Maps](https://github.com/electricitymaps/electricitymaps-contrib) · live carbon data for grids · [2 fixes](https://github.com/electricitymaps/electricitymaps-contrib/pulls?q=is%3Apr+is%3Amerged+author%3AJoanDuarte)
- [pandas_market_calendars](https://github.com/rsheftel/pandas_market_calendars) · exchange calendars · [1 fix](https://github.com/rsheftel/pandas_market_calendars/pulls?q=is%3Apr+is%3Amerged+author%3AJoanDuarte)

### Open tools for commodity trading

**[lc-checker](https://github.com/JoanDuarte/lc-checker)** · Python · [demo](https://lc-checker.joanduarte.workers.dev)\
Reads a letter of credit the way an operations desk does. Reviews the MT700 draft, applies the MT707 amendments in order, checks the shipping documents under UCP 600 / ISBP 821, and prices presenting as-is against fixing first. On the sample trade it finds the 4 discrepancies a bank would refuse, in a fraction of a second. Rules engine, plus an MCP server.

**[grain-lineups](https://github.com/JoanDuarte/grain-lineups)** · TypeScript, Cloudflare Workers · [demo](https://grain-lineups.joanduarte.workers.dev)\
Every weekday NABSA publishes the Gran Rosario vessel line-up as a PDF. This stores each edition as a version, computes what changed (sailed, new, ETA moved) and serves it as a web page, a JSON API and an MCP server for Claude.

### For fun

**[home-lights](https://github.com/JoanDuarte/home-lights)** · Python, YOLO\
A camera sees where I am in my room, two bulbs follow, and they learn when I correct them by hand.

**[astringent](https://github.com/JoanDuarte/astringent)** · Blood\
Shortens a prompt before you send it to an AI model, so you pay for fewer tokens. It's Microsoft's LLMLingua-2 in one small program that runs on a Mac, with no Python and no API key.
