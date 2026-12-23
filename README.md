# Joan Duarte

I'm Joan, from Rosario, Argentina. I build agents and data tools for the physical commodity trade, and I fix bugs in open source.

### Open tools for commodity trading

**[lc-checker](https://github.com/JoanDuarte/lc-checker)** · Python · [demo](https://lc-checker.joanduarte.workers.dev)
Reads a letter of credit the way an operations desk does. Reviews the MT700 draft, applies the MT707 amendments in order, checks the shipping documents under UCP 600 / ISBP 821, and prices presenting as-is against fixing first. On the sample trade it finds the 4 discrepancies a bank would refuse, in a fraction of a second. Rules engine, plus an MCP server.

**[grain-lineups](https://github.com/JoanDuarte/grain-lineups)** · TypeScript, Cloudflare Workers · [demo](https://grain-lineups.joanduarte.workers.dev)
Every weekday NABSA publishes the Gran Rosario vessel line-up as a PDF. This stores each edition as a version, computes what changed (sailed, new, ETA moved) and serves it as a web page, a JSON API and an MCP server for Claude.

### Open source

Bug fixes only.

- Merged: [nautilus_trader #5945](https://github.com/nautechsystems/nautilus_trader/pull/5945) (bracket entry reopening after its exits close), [Electricity Maps #9013](https://github.com/electricitymaps/electricitymaps-contrib/pull/9013) and [#9025](https://github.com/electricitymaps/electricitymaps-contrib/pull/9025) (ISO New England batteries, Bolivia's new CNDC API), [pandas_market_calendars #564](https://github.com/rsheftel/pandas_market_calendars/pull/564) (ICE early close on Juneteenth), [elevenlabs/packages #789](https://github.com/elevenlabs/packages/pull/789) (`onAudioAlignment` on the WebRTC transport)
- In review: [nautilus_trader #6013](https://github.com/nautechsystems/nautilus_trader/pull/6013) (Binance Futures orders filled during a stream gap), [Ray #69316](https://github.com/ray-project/ray/pull/69316) (datetime columns with nulls), [QuantLib #3243](https://github.com/lballabio/QuantLib/pull/3243) (barrier options priced wrong on fine grids), [Strands Agents #7231](https://github.com/strands-agents/harness-sdk/pull/7231) and five fixes to its Rust [shell](https://github.com/strands-agents/shell/pulls?q=author%3AJoanDuarte)

### Products

- **[Catherby](https://catherby.app/en)** · TypeScript, Postgres. Agents that run a farm's back office: sales, stock, partners, payroll. They ask a human before they move money. Main product of [Stevay](https://stevay.com), the software studio I run with [Franco Quattroqui](https://github.com/francoquattroqui) since 2025.
- **[Flare](https://heyflare.app)** · React Native (Expo), LiveKit, ElevenLabs. Voice-first social app on iOS and Android. #3 Product of the Day on [Product Hunt](https://www.producthunt.com/products/flare-9).
- Before: [Inception Crypto](https://instagram.com/inception.crypto) (we ran 150 Bitcoin miners), [Clikan](https://apps.apple.com/us/app/clikan-capture-your-real-life/id6754784652), [DL3ARN](https://dl3arn.vercel.app), Verelyn, Privé, Aequsy.

### How I work

With a small team of AI agents on [Orca](https://github.com/stablyai/orca). They follow [jdstack](https://github.com/JoanDuarte/jdstack), my fork of [pstack](https://github.com/backnotprop/pstack), adapted to how I work: a short spec, tests, a reviewed PR and proof that it works.

[joanduarte.com](https://joanduarte.com) · [LinkedIn](https://www.linkedin.com/in/joanduarte) · [X](https://x.com/jotyduarte)
