# Heisenberg: The Defensible Agent

**A complete strategic and product brief for MVP design.**

*Compiled May 2026. Authored as a working document for Mori, Mehdi, and Or, plus any technical contributor (human or AI) responsible for designing or implementing the Heisenberg agentic trading product.*

---

## How to read this document

This document is the consolidation of four weeks of market research, architecture work, and strategic discussion. It is structured to be read linearly and used as primary context for designing the MVP.

The structure is:

- **Part 1** establishes the market context and the customer's evolving question.
- **Part 2** lays out the strategic insight that drives product positioning.
- **Part 3** describes the product itself — the agent's reasoning, the user experience, the revenue model.
- **Part 4** covers what we already have, what we need to build, and the internal-fund test.
- **Part 5** addresses the strategic decisions that govern monetization, distribution, and scale.
- **Part 6** captures the working notes — the deeper strategic conversations behind the slides, including paths considered and rejected, and the honest assessment of where our edge is and isn't.

If you are designing the MVP, read parts 3, 4, and 6 carefully. Parts 1, 2, and 5 set the context for *why* we're building this; parts 3 and 4 set *what*; part 6 sets the unstated rules and tradeoffs.

---

# PART 1: THE MARKET

## Why we're having this conversation

Three things triggered this strategic exercise:

**Polymarket asked us for trading.** Our most recent meeting with Polymarket signaled clearly that they are interested in the trading side, not the data licensing side. Our intelligence story alone won't get the partnership.

**We have a substrate, not a product.** Two years of trade history, H-Score, Wallet 360, MRS, Wisdom of Crowd — but no agent, no execution layer, no consumer surface that turns the substrate into trades.

**The market just shifted.** The April 2026 "retail loses, bots win" press cycle changed what users are buying. We need to decide what to build before the window closes.

This document synthesizes the market research and strategic analysis. It ends with three founder decisions and the design constraints for the MVP that follows.

## Prediction markets are growing fast and bifurcating faster

The headline numbers from 2025-2026:

- $150B+ in 2025 volume across prediction markets
- 85%+ Polymarket retention vs. crypto platforms (CoinMarketCap, Dune)
- 5x Kalshi user growth in 2025 (RootData, January 2026)
- 68.8% of Polymarket users lost money since the start of 2025 (Bloomberg/Dune, April 2026)

The market is winning. Most users in it are not. This is not normal retail-vs-pro distribution; it is closer to a poker table where a small number of seats reliably take chips from the rest:

- 0.1% of accounts captured 67% of all profits (Benzinga, May 2026)
- Under 1% of wallets took home roughly half of all gains (Coindesk, April 2026)
- The top 1% captured 77% of profits (Bloomberg, April 2026)
- 14 of top 20 most profitable Polymarket wallets are bots (Finance Magnates / DL News, April 2026)
- 30%+ of Polymarket wallets already use AI agents (Coindesk, March 2026)

## April 2026 was the inflection

Within 30 days, Bloomberg, Coindesk, Benzinga, and FA-Mag all published variants of the same story. Retail prediction-market traders are losing systematically; bots are winning. The category's losing-trader narrative went mainstream.

This matters because **the customer's question is changing in real time**. From "how do I trade better?" to "who's beating me, and how do I stop?" Every product in the market today was designed before that shift. They are selling the answer to the old question.

## Cross-domain landscape: what's been built

Six adjacent domains where "agentic trading" has been built:

| Domain | Leading players | Pattern |
|---|---|---|
| DeFi perps | Hyperliquid, GMX, dYdX | Venue-built API wallet primitives, vault economics, real onchain agentic infra |
| Spot / yield agents | Almanak, Fungi, Giza, Axal | All token-funded, mostly preset-strategy, mostly pre-revenue at scale |
| Equities multi-agent | TradingAgents, ContestTrade, FinAgent, FinMem | Academic, role-specialized, no production retail deployment |
| Sports / PM agents | Polystrat, Billy Bets, SIRE | Polystrat is the bar; Billy is character-as-product |
| Strategy marketplaces | eToro, ZuluTrade, dHEDGE | Copy-trading is mature; the segment that disappoints users most |
| Authoring platforms | QuantConnect, Composer, TuringTrader | Code-heavy or visual DSL; the non-code authoring race |

**The pattern across all six**: everyone is selling autonomy as a way to make money. The data says retail can't win at offense.

## Prediction-market deep scan: 11 products

Active products targeting Polymarket and Kalshi as of May 2026:

**Autonomous trading**
- Polystrat (Olas/Pearl) — FSM-on-Safe architecture, news-driven, the bar to beat
- AIXBET — anonymous, copy-trade dressed as AI

**Chat-native order routers**
- Bankr — wallet-on-Twitter, not actually autonomous
- Pigeon — 10+ chat surfaces, distribution wedge
- PolyXBot, PolyFocus, Polycule — Telegram bot cluster, mostly indistinguishable

**Research / analysis only**
- Polyseer — 5-agent debate, produces reports, no execution
- PolyTrend — read-only signals, "coming soon" trading
- Octagon AI (Kalshi) — research-as-product, fundamental probability

**Terminals & tools**
- Converge — cross-venue, per-venue wallet routing
- mjunaidca/polymarket-skills — open-source role-decomposed toolkit

**The finding**: no one ships an autonomous, multi-role, debate-driven agent on prediction markets. Polyseer has the architecture without execution. Polystrat has execution without analytical depth. The bridge between TradingAgents-style debate and real trades on Polymarket / Kalshi is publicly empty.

## User segmentation: five segments, two we should care about

| Segment | Count | WTP / user | Fit | Why |
|---|---|---|---|---|
| Set-and-forget retail | Millions | $0 | Wrong | Wants exposure not edge. Already served by eToro / Robinhood / Coinbase. |
| Tinkerers | Low millions | $30-300/mo | Fit | Real WTP, partial product satisfaction. Crypto-bot SaaS history is mixed. |
| Power users | 5-20K globally | $500-2,000/mo | Strong fit | Underserved. Run 100+ positions. Need book-watcher. Highest ARPU. |
| Sharp / algo | Hundreds-thousands | Variable | Wrong | Self-build everything. Buy data, not products. Already a customer for our data. |
| Institutional | <100 firms | Multi-million | Wrong | Compliance / OMS-shaped. Outside our scale today. |

Two products, one substrate underneath: a tinkerer-grade Telegram product and a power-user book-watcher.

## What's missing in every product

The shelf for "an agent that shows its work" is empty. Every product fails at one or more of:

- Audit-trailed decisions per trade
- Position correlation logic across markets
- Resolution-risk and oracle-history modeling
- Defensible reasoning grounded in data
- Backtest infrastructure that survives scrutiny
- Wallet-reputation underneath every signal

**Each one of these is a Heisenberg endpoint we already operate.**

---

# PART 2: THE INSIGHT

## The reframe

Every other product sells offense. The data says retail can't win at offense.

**Heisenberg sells defense first**: an agent that only takes trades it can defend.

Same agentic surface as every other product. Structurally different reasoning underneath. Every decision grounded in proprietary data. Every skipped trade is logged. Every taken trade has a defensible paragraph behind it.

Defense is the reasoning. Agency is the execution. They are not in tension.

## Four prerequisites. We have all four.

The defensive agent needs four substrate prerequisites to work, and no competitor has the full set:

**Wallet reputation.** H-Score, Wallet 360 — 60+ behavioral metrics per wallet, validated against outcomes.

**Manipulation detection.** MRS — hedger density, sudden price jumps, lopsidedness, sybil flags.

**Resolution intelligence.** Tag taxonomy, oracle history, dispute precedent, base rates.

**Labeled trade history.** 1.4TB of every Polymarket trade, every wallet, every resolution outcome — going back two years.

Window before commoditization: 12-18 months.

## The moat, ranked honestly

This ranking is for internal use only. It is more honest than any external pitch.

| Rank | Component | Why |
|---|---|---|
| Strongest | Labeled trade history | Compounds with time. Can't be backfilled. New entrants start a 2-year clock. |
| Strong | Wallet 360 feature engineering | 60+ validated metrics. Schema is copyable; calibration isn't. |
| Strong (with caveats) | Calibrated H-Score | Erodes if we don't keep iterating. Continuous re-calibration is now an ops priority. |
| Medium | MRS / manipulation detection | Composition is hard to replicate. Components are getting commoditized in academic papers. |
| Medium-weak | Wisdom of Crowd pipeline | Methodology is reverse-engineerable from on-chain data. More feature than moat. |
| Weak | Tag taxonomy / Cook | Internal tooling, not customer-facing moat. |

Honest read: the moat is narrower than our marketing suggests but deeper than competitors realize.

## This pattern works in other markets

Defensive intelligence as a permanent business — examples that map directly:

**CARFAX ($1B+ revenue).** Sells the history of the asset. Buyer pays not to be unknowingly burned. Sits alongside the marketplace. Counter-cyclical to enthusiasm.

**Morningstar ($2B revenue, 1984-today).** Defensive ratings. Survives every market cycle. Worse the market gets, more useful they become.

**Personal Capital (acquired by Empower for $1B in 2020).** Free defensive book-watcher built funnel of 3M users. Wealth management was the monetization layer underneath.

**Bloomberg Terminal ($10B+ business).** Institutions pay $24K/yr to monitor positions. "Cost of not knowing" is the entire pitch.

We are the prediction-market version of these. Not a copy-trading platform.

---

# PART 3: THE PRODUCT

## How the agent reasons

The agent uses a TradingAgents-style multi-role architecture, with each role grounded in our substrate. The pipeline is:

```
[ANALYSTS] → [RESEARCHERS] → [TRADER] → [RISK MANAGER] → [EXECUTION]
   (parallel)    (debate)    (synthesize)  (deterministic) (routing)
```

### Stage 1: Four analysts, in parallel

Each analyst is an LLM call with a specialized prompt and access to specific data endpoints. They produce structured reports. They do not talk to each other.

**Positional Analyst.** Maps the smart-money topology of the market. Calls H-Score Leaderboard, Wallet 360, Smart Money Positions. Filters out hedgers and sybils. Output: who's positioned, with what proven track record, on which side, at what conviction.

**Structural Analyst.** Reads the microstructure. Calls Polymarket Trades, Candlesticks, Orderbook, Price Jumps, Closing Line. Output: how the market is priced, where the depth is, what the recent movement signals.

**Resolution Analyst.** Models resolution risk. Calls tag taxonomy, resolution history, oracle paths, dispute precedent, base rates. Output: probability of clean resolution, time-to-resolution, ambiguity score.

**Narrative Analyst.** Reads narrative gravity. Calls Social Pulse, news search, Mention Markets. Output: information asymmetry between social discourse and market price. *Weighted lower than the other three because Social Pulse is our weakest substrate.*

### Stage 2: Bull/Bear debate

Two LLM agents, configurable rounds (default 2 rounds). They receive the four analyst reports.

**Bull Researcher.** Argues TAKE. Synthesizes the analyst reports into a positive case for entering the position.

**Bear Researcher.** Argues SKIP. Adversarially attacks the thesis on its weakest points: missing data, sybil contamination, narrative-driven mispricing, resolution ambiguity.

The debate is structured: each round the Bear is allowed to challenge specific claims in the Bull's case, and the Bull must address those challenges with evidence from the analyst reports.

### Stage 3: Trader synthesizes

LLM call that takes the debate transcript and produces a structured trade proposal: direction, size, entry strategy (taker/maker, scaled/all-in), and a conviction score 0-1.

**Sizing is a first-class concern, not an afterthought.** The Trader checks the proposal against the user's mandate constraints, against existing positions in the user's book, and against correlation across positions. (PM portfolios cluster around resolution events. Three "diversified" bets can be one position when they all resolve on the same election outcome.)

### Stage 4: Risk Manager — deterministic, not LLM

This is where we deliberately diverge from TradingAgents. They use three LLM agents (aggressive / conservative / neutral) debating risk. We use MRS computed deterministically and applied as a hard gate.

**Why.** MRS is structured math we have computed and validated. Hard thresholds. No theater. Faster, cheaper, harder to copy. The advantage is that we have the score; we should use it directly rather than wrapping it in LLM debate.

**What it does.** Takes the trade proposal. Applies MRS thresholds. Vetoes / sizes-down / approves. Returns a final decision with explicit reasoning.

### Stage 5: Execution

Routes through Polymarket CLOB via the user's self-custodial wallet (Privy or Safe). Uses our Builder Code so we earn basis points on every executed trade.

The agent does not custody. The agent has scoped trade-only authority on the user's wallet. The user can revoke at any time.

### Audit trail

Every trade — taken or skipped — is logged with the full reasoning chain in Postgres. This is the most underrated component because it generates the labeled history of *agent decisions* that becomes future training data.

## Where we diverge from TradingAgents — on purpose

These are not ports of an equities framework. They are prediction-market-native choices grounded in our data.

**Risk Manager: deterministic, not LLM-debated.** TradingAgents uses three LLM agents debating risk. We use MRS as math. Faster, cheaper, harder to copy.

**Narrative Analyst: weighted lower.** Equities frameworks treat news/sentiment as a peer to fundamentals. Social Pulse is our weakest substrate. We weight it but it doesn't drive verdicts. The other three pillars do.

**Position correlation: first-class concern.** TradingAgents hands sizing to the trader as an afterthought. PM portfolios cluster around resolution events. Modeled explicitly.

## The user experience

Telegram-first. No dashboard. No app. The agent is the product.

### The graduation flow

The product is shaped like a trust ladder, not a feature list. Three stages, user moves through on their own schedule:

```
STAGE 1: DISCOVER       STAGE 2: DEFEND          STAGE 3: GRADUATE
(free, days 0-7)        (subscription, week 1+)  (execution-on, month 2+)

User pastes URL  →      User sets standing  →    Agent executes
"should I take          mandate                  trades autonomously
this trade?"            ("watch NBA              with Builder Code
                        contested markets,       routing on user's
GREEN/YELLOW/RED        max $500")               wallet.
verdict in chat,
with reasoning          Agent surfaces           Agent watches
paragraph.              candidates, user         positions, exits
                        confirms each            on threshold breach.
                        trade. Semi-auto.
                                                 Fully auto. The
FREE                    $30/mo TINKERER          trust-earned tier.
no commitment           $500-2K/mo POWER USER
no custody              self-custodial wallet    + BUILDER CODE BASIS
                        (Privy / Safe)           POINTS on volume
```

**Why graduation matters.** Stage 1 builds trust. Stage 2 builds habit. Stage 3 builds revenue. The user moves on their schedule, never pushed. Most stop at Stage 2. That's fine — Stage 2 is profitable.

### Sample Telegram exchange

Inside Telegram, any stage:

```
user:   take a look at this
        polymarket.com/event/lakers-warriors-tonight

agent:  YELLOW. Smart money 61% YES (avg H-Score 0.74 — decent).
        MRS 0.27 (acceptable).

        But: top YES wallet has flipped sides 3x this season on
        similar matchups, win rate 41%. Resolution path is clean.
        I'd skip unless you have a thesis I'm missing.

user:   skip

agent:  noted. logged.
```

The verdict is three colors. **Yellow is the most important color** — it's what differentiates Heisenberg from a binary copy-trading signal. Green and red are easy. The product earns its subscription on yellow.

### What's deliberately not in the UX

- No web app. No mobile app. No marketing dashboard.
- No "configure your trading preferences in settings" screen. Settings are stated in plain English and remembered by the agent.
- No onboarding flow. The agent is functional from message one. The conversation IS the onboarding.
- No referral mechanic in v1. We are not building viral loops.

## Three revenue layers, stacked

Each layer compounds the previous. Conservative case: $2-5M ARR by month 24 from layers 1-2 alone.

**Layer 1: Tinkerer Subscription. $30/month.** Telegram agent on smaller mandates. Conservative ramp: 5,000 paying users by month 12 = $1.8M ARR.

**Layer 2: Power-User Book-Watcher. $500-2,000/month.** Traders managing 50+ concurrent positions. 200 users at $1K avg = $2.4M ARR. Lowest churn tier.

**Layer 3: Builder Code Basis Points (1% of executed trades).** Polymarket revenue share. Every agent-executed trade routes through our Builder Code. Uncapped. Scales with usage. Long-term margin expansion.

Layers 1 and 2 are subscription. Layer 3 is volume-aligned. Together they monetize three different parts of the funnel.

**Crucial framing on Layer 3.** We're paid even when the user loses money on a trade. This sounds bad but it's actually the only honest revenue model in this category. Performance fees create perverse incentives. Subscriptions don't capture power-user value. Volume-based fees align with the same incentive Polymarket has: keep the user trading. The defensive philosophy threads through perfectly — we don't make more money by getting users to trade more, we make more money by keeping them trading *longer*. Defense is the revenue model, not just the product.

## Three distribution paths, same product

Brand is consumer-facing. User acquisition is mostly through partnerships.

**Path A: Direct via Telegram.** Anyone can use the bot. Free tier for the verdict tool, paid tier for premium features. Visible consumer surface. Polywhaler-shaped tinkerer entry.

**Path B: Embedded in partners.** Falcon distribution. Kerberus-Pocket Universe co-shield. Polymarket ecosystem placement. Each integration delivers thousands of users.

**Path C: Builder Code for power traders.** Sophisticated traders route their orders through our Builder Code in exchange for free Shield API access. Highest-margin volume.

Brand surface, partner pipes, volume economics — operating in parallel.

---

# PART 4: THE PLAN

## What we already have

The data layer is essentially done. What we're building is the agent that turns it into trades.

**Production endpoints (no work):**
- H-Score Leaderboard — wallet quality scores, calibrated to outcomes
- Wallet 360 — 60+ behavioral metrics per wallet
- Smart Money Positions — live positional data, hedger-filtered
- Wisdom of Crowd — crowd-quality consensus per market
- Market Risk Score — manipulation + structural risk gating
- Polymarket Trades DB — 1.4TB historical trade history
- Candlesticks + Orderbook — microstructural signals
- Tag Taxonomy — resolution-category labeling
- Cook Platform — internal agent-authoring stack

Two years of head-start. Nine production endpoints. Substantial trade history.

## What we need to build

10 components. ~10-12 weeks for full system. ~6-8 weeks to internal-fund-runnable.

| # | Component | Time | Notes |
|---|---|---|---|
| 1 | Mandate Compiler | 1w | LLM + good prompt. Plain English to structured constraints. |
| 2 | Market Scout | 1w | SQL + scheduling. No LLM. Filters universe by mandate. |
| 3 | 4 Analyst Agents | 2w | LLM-backed wrappers around existing endpoints. |
| 4 | Bull/Bear Orchestrator | 1-2w | LangGraph or hand-rolled state machine. |
| 5 | Trader Synthesis + Sizing | 1w | Mostly logic, not LLM. |
| 6 | MRS Gating | 0.5w | Pure code. Calls existing MRS endpoint. Applies thresholds. |
| 7 | Decision Logger | 1w | Postgres table. Critical for moat compounding. |
| 8 | Backtest Harness | 2-3w | The highest-leverage piece. |
| 9 | Position Monitor | 1w | Watches open positions, fires exit signals. |
| 10 | Polymarket Execution | 2w | py-clob-client + signing + Builder Code config. |

**The Backtest Harness is the highest-leverage piece.** Without it we can't tune the agent or prove the thesis. Build it before the live system. Same agent code, fed historical data. Run on 90 days of resolved markets. If the architecture works, you have proof. If it doesn't, you've discovered it cheaply.

## Implementation reality check

The actual stack, said simply:

- **5-7 LLM agents** = 5-7 prompt templates. Each one is a string with placeholders.
- **Orchestration layer** = a Python script. LangGraph or a hand-rolled async function.
- **Data fetching** = HTTP calls to existing MCP endpoints.
- **Telegram bot** = python-telegram-bot library.
- **Wallet** = Privy or Safe for self-custody. Off the shelf.
- **Polymarket execution** = py-clob-client. Builder Code is a config parameter.
- **Decision storage** = a Postgres table. Existing database.
- **Backtest** = same agent code, same prompts, run against historical data.

No new infrastructure. No new vendors beyond Anthropic for Claude API and Privy for embedded wallets. Operating cost at moderate scale: $2-5K/month of Claude API + minimal hosting.

**The prompts are the product. Everything else is libraries.** Write the prompts first. Test them by hand on 10-20 historical markets you already know the outcome of. Iterate. This is the cheapest possible test of the architecture and it should happen before any Telegram or execution wiring.

## Run it on us first

60-90 days of internal-fund operation before exposing the agent to anyone.

**Why.** No customer trusts our promise. They trust a track record.

- We learn whether the architecture actually works.
- We catch failure modes in private.
- We generate published P&L proof for launch.
- No competitor has this credibility on launch day.

**What it buys us.**

- Audited 90-day P&L tearsheet
- Decision-by-decision archive
- Validated MRS thresholds
- Tuned Bull/Bear debate prompts
- First marketing artifact

If it works on us, we have proof. If it doesn't, we kill it before exposing customers.

## Risks, named honestly

None of these are dealbreakers. All deserve a 10-minute conversation.

**Cannibalizing the data business.** If the agent is good enough, customers don't need raw data. We could undercut our higher-margin licensing business. *Mitigation:* different customer (retail/power user vs institutional). Separate teams, separate price points. Needs explicit policy.

**Distribution disadvantage vs Olas.** Olas raised $13.8M in Feb 2025. Polystrat ships now. They have months of head start. *Mitigation:* track record beats marketing. Internal-fund 90 days = published proof on launch. Olas can't match data substrate.

**TradingAgents debate may not beat baselines.** Multi-role debate is academic. May not actually improve P&L vs simpler architectures in production. *Mitigation:* backtest harness is the test. We ship what wins on our data, not what's in the paper.

**Internal-fund conflict of interest.** Trading our own capital while building customer-facing version creates real conflicts. *Mitigation:* separate strategy mandates. Documented decision archive. Manageable but not free — needs explicit governance.

---

# PART 5: THE DECISIONS

The deck ends with three decisions to make. These are open questions for the founders, not concluded recommendations.

**Decision 1: Build or don't build.** If yes, who leads, what's the timeline, what gets deprioritized to free the cycles?

**Decision 2: Internal fund yes/no.** If yes, capital amount, mandate scope, separation from any future customer offering.

**Decision 3: Brand position.** "Heisenberg builds the agent" vs "Heisenberg powers the agents." Which wins externally over the next 12 months?

---

# PART 6: WORKING NOTES FOR THE MVP DESIGNER

This section captures the deeper strategic conversations behind the slides. The slides are the public artifact. This section is the internal artifact — the things we said to each other while figuring out what to build, including the paths we considered and rejected.

## The reframe behind the reframe

When we started this exercise, we were trying to figure out how to position Heisenberg as a trading agent for the Polymarket meeting. We almost ended up building a "TradingAgents fork for Polymarket." That would have been wrong. Here's the path we walked:

We considered a generic multi-agent trading system. Rejected because it would compete with Polystrat, Olas, AIXBET on their turf — execution and autonomy — where we have no edge.

We considered a pure data infrastructure pitch. Rejected because Polymarket explicitly said they don't want intelligence; they want trading. The data-only pitch is what we already have, and it's not what unlocks the partnership.

We considered the "Conviction Court" / multi-stage Heisenberg-native architecture. Designed it in detail. Realized we were inventing complexity that didn't differentiate from TradingAgents architecturally — the differentiation needed to come from the data underneath, not the structure on top.

We landed on the defensive frame after recognizing that **the customer's question was changing**. Bloomberg, Coindesk, and Benzinga had just published the "retail loses to bots" narrative. Every product in the market was selling alpha at exactly the moment users stopped believing alpha was achievable.

The defensive frame has three properties no other frame has:

1. It's auditable. We can prove ex post that users who skipped MRS-flagged markets outperformed those who didn't. Alpha claims are unfalsifiable; risk-reduction claims are falsifiable.

2. It's counter-cyclical. The worse retail does in prediction markets, the more useful Heisenberg becomes. Offense products die when retail gets hammered; defense products thrive.

3. It's the only frame our substrate uniquely supports. Wallet reputation, manipulation detection, resolution intelligence, labeled trade history — these are defense ingredients, not offense ingredients. Our moat is shaped like defense.

## The agentic vs defensive tension and how we resolved it

For a few iterations of the strategy, we kept oscillating between calling the product "agentic" and calling it "defensive." The market is buying agentic. The data supports defensive. Both can't be the lead label.

**We resolved this by recognizing they're not competing labels — they're labels for different layers.** Defense is the *reasoning*. Agency is the *execution*. The agent acts autonomously (agentic surface). The agent only acts on trades it can defend (defensive reasoning). External pitch leads with "agentic." Internal philosophy is "defensive." They are not in tension; they are stacked.

This is important for the MVP designer because if you confuse the layers, you'll either build a passive advisor (no agentic surface, market won't buy it) or an unconstrained autonomous agent (no defensive reasoning, no differentiation). The MVP needs both: autonomous execution surface, defensive reasoning underneath.

## The execution debate

Early in the strategy work, we argued ourselves into "execution is commodity, don't build it." That was directionally right but reductive. The corrected position:

**Execution is not differentiated, but Builder Code economics make it strategically valuable.**

The technical work to integrate with Polymarket's CLOB is genuinely 2 weeks. The real question is whether to build it. The case for building it:

- Builder Code earns basis points on every trade routed through our code. Uncapped revenue.
- Owning the execution path means we control the user experience end-to-end.
- The trade-execution data feeds our decision logger, which feeds the moat.

The case against:

- Custodial risk if implemented poorly. (Solved by Privy / Safe — never custody.)
- Maintenance burden as Polymarket protocol changes. (Real but bounded.)
- Distracts from the reasoning layer where the real moat lives. (Risk if mismanaged.)

**Resolution: build execution, but treat it as a thin pluggable adapter, not a product.** The product is the reasoning. Execution is how the reasoning gets monetized.

## Why we don't custody

Heisenberg never holds user funds. Period. The user's wallet stays with them via Privy embedded wallet or Gnosis Safe. The agent has scoped trade-only authority — it can place trades on Polymarket within the user's mandate, it cannot withdraw to any other address. The user can revoke at any time.

**Why this is non-negotiable:**
- Custody triggers regulatory exposure we can't carry as a 3-person team.
- Custody creates correlated risk — if we screw up, every user is exposed.
- Custody changes the sale (longer cycles, compliance review, audits).
- Self-custody is what Polystrat does and is now table stakes for credibility.

This means *the wallet is the user's*. We are an authorized signer with limited scope. Different from Bankr's TEE-based "non-custodial" pattern, which is meaningfully weaker.

## How agentic actually maps to LLM calls

When the user asks "should I take this trade" or "find me trades matching my mandate," here's what actually happens:

1. **Mandate Compiler** (1 LLM call). Takes natural-language strategy, returns a structured constraints object: `{venues: ["polymarket"], categories: ["NBA"], market_filters: {contested: true, mrs_max: 0.3}, sizing: {max_position: 500, max_concurrent: 5}, ...}`. This runs once per mandate change, not per trade.

2. **Market Scout** (no LLM). SQL query against Polymarket markets table, filtered by mandate constraints. Returns candidate markets. Runs continuously in background.

3. **Four Analysts** (4 LLM calls in parallel). Each agent calls 1-2 of our existing endpoints, formats the data, sends to Claude with a structured prompt asking for a structured analysis output. JSON in, JSON out.

4. **Bull/Bear Debate** (2-6 LLM calls depending on rounds). Two Claude calls per round, configurable. Each receives the analyst reports and the previous round of debate.

5. **Trader Synthesis** (1 LLM call). Takes debate transcript, produces structured trade proposal with sizing.

6. **MRS Gate** (no LLM). Pure code. Computes MRS from existing endpoint, applies thresholds.

7. **Decision Logger** (no LLM). Writes the full decision chain to Postgres.

8. **Position Monitor** (LLM optional, mostly rule-based). Watches positions, fires alerts on threshold breaches.

Total per trade: 8-12 LLM calls. Total cost per decision at Claude pricing: $0.10-0.50. At 10K decisions per month for the entire user base, that's $1-5K in API spend. Negligible.

## What the prompts have to do

This is the part that takes the most iteration and is the most important. The prompts are the IP.

**The Positional Analyst** has to do more than "summarize who's positioned." It has to *reason* about whether the smart money signal is real or coordinated. It has to detect when an "informed wallet" might actually be a market maker hedging exposure (which is why we filter hedgers). It has to weigh the H-Score against the freshness of the position (a top wallet that entered 3 weeks ago is different from one that entered 3 hours ago).

**The Bear Researcher** is the prompt that needs the most adversarial design. The Bear's job is not to "argue the other side." The Bear's job is to find the weakest link in the Bull's case and break it. This requires explicit instructions on what kinds of attacks are valuable: questioning data quality, surfacing contradictions across analysts, identifying sample-size problems, naming resolution risks the Bull glossed over. A Bear that says "well, prices could go down" is useless. A Bear that says "the Bull cited 73% YES smart money but two of those wallets entered in the last 2 hours and have no track record on this market type — the Bull is treating recent entries as conviction signal when they're noise" is doing real work.

**The Trader prompt** has to weigh conviction against correlation. If the user already holds 3 positions on Trump-related markets and the proposal is a 4th, the Trader should size it down because the portfolio is already concentrated. If the proposal is uncorrelated to existing positions, the Trader can size up.

**Every prompt should produce structured JSON output, not freeform text.** This makes downstream code much easier and forces the LLM to commit to specific claims that can be logged and audited. Freeform analyst output is harder to evaluate later.

## The MVP designer should know

A few things that aren't on the slides but matter for building this:

**The Telegram bot is the entire surface area.** Don't add a web dashboard "for power users." If a power user wants more, they can pay for the $1-2K/month tier which gets longer reports, weekly digests, and direct API access — but it's all delivered in Telegram or as exported reports, not as a separate app.

**The mandate is mutable.** A user can update their mandate at any time by saying "actually also include NHL" or "lower my MRS ceiling to 0.25." The Mandate Compiler runs again, the constraints update, the agent's behavior changes from the next decision onward. This is the core UX loop and it has to feel natural.

**Skipped trades are first-class.** The decision logger stores every market the agent considered, including skips, with the reasoning. This is critical for two reasons: (1) the user wants to know what the agent rejected, not just what it took; (2) the skipped-trade record is *more* training data than the taken-trade record, because there are more skips than takes. Don't treat skips as noise.

**The agent should explain itself in plain English on demand.** "Why did you take this trade?" "Why did you skip the Knicks game?" "What's your view on this market?" The agent should be able to answer these from the decision log without recomputing. The decision log entry should include not just the structured reasoning but a natural-language summary the user can read directly.

**The backtest harness is reusable.** Same agent code, fed historical data instead of live. This means the production code path and the backtest code path should be the same — the only difference is the data source. If you build them as separate systems you'll have two divergent codebases to maintain and the backtest will lie about what production does.

**The 1% Builder Code is per-trade, not per-trade-volume.** Polymarket's Builder Code economics pay basis points on the trade fee, not on the notional volume. So if a user trades $1,000 with a 2% Polymarket fee, the trade fee is $20, and our cut is some fraction of that. Read Polymarket's Builder Code documentation carefully before pricing assumptions are made — the actual number depends on Polymarket's current fee structure and Builder Code rev share.

## On distribution and who to sell to

The team's natural strength is partnership-driven distribution and credibility with technical buyers (academic background, deep substrate). The team's weakness is consumer marketing — no growth co-founder, no designer, no community manager.

Three paths considered:

1. **Direct retail.** Highest upside, requires growth team we don't have. Path to retail eventually, but not the v1.
2. **Institutional / prop trader sales.** Cleanest fit for who we are. $5-30K/month per customer. 50 customers = $5-15M ARR. Hittable with the team we have plus one BD hire.
3. **Infrastructure for other people's products.** Lowest burn, slowest top-line. Continue Polymarket / Falcon / Kerberus partnership conversations opportunistically.

**Recommended path:** Option 2 (institutional) primary, Option 3 (infrastructure) parallel, Option 1 (retail) deferred until track record + capital + growth hire are in place.

The 1% Builder Code is a long-term option. Don't optimize the v1 around retail Builder Code revenue. The MVP is built for institutional / power-user buyers first, with retail-shaped distribution layered on later.

## What the founders are deciding

Three decisions from the deck. The MVP designer should know which decision they are operating under. Default assumption for design purposes:

- **Build:** Yes. This document is being written assuming we proceed.
- **Internal fund:** Yes. 60-90 day track record before customer-facing launch. Capital amount and mandate scope to be finalized by founders.
- **Brand position:** Default to "Heisenberg builds the agent" externally for the next 12 months, with infrastructure motion (powering other agents) running in parallel as opportunity-driven, not strategy-driven.

If any of these defaults change, the MVP design priorities shift accordingly. Specifically:

- If "build" becomes "no," this document is moot.
- If "internal fund" becomes "no," the launch sequence skips the 60-90 day private trial and we ship to customers earlier with weaker proof.
- If "brand position" flips to infrastructure-first, the MVP becomes an SDK / API rather than a Telegram bot, and the prompt design becomes a documented public framework rather than internal IP.

---

# APPENDIX: GLOSSARY

**Builder Code.** Polymarket's revenue-share mechanism. Trades routed through a registered Builder Code earn that builder a portion of the trade fee.

**CLOB.** Central Limit Order Book. Polymarket's matching engine.

**H-Score.** Heisenberg's calibrated wallet quality score. Aggregates 60+ behavioral metrics from Wallet 360 into a single 0-1 score predicting future P&L.

**Hedger filter.** A wallet that holds positions on both sides of the same market is treated as a market maker, not a directional trader. Hedger wallets are excluded from smart money calculations.

**MCP.** Model Context Protocol. The protocol Heisenberg's data is exposed through.

**MRS (Market Risk Score).** Heisenberg's composite manipulation/structural risk score per market. Components: hedger density, sudden price jumps, lopsidedness, liquidity, time-to-resolution, sybil signals.

**Polystrat.** Olas's autonomous Polymarket agent. The primary commercial competitor for the consumer-facing product.

**Privy / Safe.** Self-custodial wallet infrastructure. Privy provides embedded wallets in chat surfaces; Safe (formerly Gnosis Safe) provides multi-sig smart contract wallets. Both support scoped agent authority.

**Sybil flag.** A wallet that exhibits behavior consistent with being part of a coordinated wallet cluster (one human, many wallets). Sybil-flagged wallets are excluded from smart money calculations.

**TradingAgents.** Open-source multi-role LLM trading framework from Tauric Research (UCLA + MIT). The architectural reference for our reasoning pipeline.

**Wallet 360.** Heisenberg's per-wallet feature engineering layer. 60+ behavioral metrics validated against P&L outcomes.

**Wisdom of Crowd.** Heisenberg's crowd-quality consensus calculation per market. Weighted by H-Score, hedger-filtered, sport-specific where relevant.

---

*End of document. Use this as primary context for MVP design. The four documents that informed it (Cowork D1 cross-domain landscape, D2 prediction-market deep scan, D3 user segmentation, and the live working sessions) are available separately if deeper detail is needed.*
