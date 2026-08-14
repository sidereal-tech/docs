# SCF #45 submission (live portal content)

Captured from the SCF portal 2026-08-12. This is the text actually entered in
the submission, which differs from the earlier working draft. Status: Draft,
Open Track, SCF #45, $112,275.

Portal navigation chrome removed. Content otherwise as entered.

---

## Submission Status

- **Track:** Open Track
- **Round:** SCF #45
- **Current Phase:** Submission
- **Submission Status:** Draft
- **Requested Budget:** $112.3K
- **Category:** Financial Protocols
- **Team Size:** 2
- **Total awarded:** $0
- **Awarded Submissions:** 0

---

## Products & Services

Sidereal lets you lock a fixed rate on USDC yield on Stellar, or take the other
side and trade the variable rate. It's live on mainnet now.

Hold USDC in a Blend pool and you earn whatever the pool pays: 7.37% the day
after we launched, 7.01% three weeks later. Fine rate, but you can't plan around
it. Sidereal splits that position into two tokens. PT is the principal and
redeems at maturity; YT collects the variable yield until then. Buy PT at a
discount and your rate is fixed for the term. Buy YT and you're long the rate.
Return equal amounts of both before maturity and you get the original position
back. (PT redeems for its share of what is held in escrow, which is full principal
unless the underlying lost money.) Wallets can quote a fixed number instead of an
APY that moves every ledger, treasuries get a known figure on a known date, and
LPs earn fees from both sides out of one pool.

Five Soroban contracts do this: an SY wrapper that holds the yield-bearing
position, a tokenizer that splits and recombines, the PT and YT tokens, and an
AMM. All three tokens trade in one pool. YT reaches that pool by being split and
recombined inside the tokenizer during the trade itself, so we fund one pool
instead of three thin ones. The pricing curve changes as the term runs down, and
it is written in whole-number maths because Soroban does not allow decimals in
contracts. PT, YT and SY are SEP-41 tokens, so any Stellar wallet can hold them.

Today that's one 30-day USDC market maturing 2026-08-09. One maturity is a single
rate, take it or leave it. Three features change that.

The same design points at something bigger. Stellar holds over $3B in tokenized
real-world assets, roughly double a quarter earlier, from Franklin Templeton,
Ondo, Etherfuse and Figure, with DTCC connecting in H1 2027. None of it has a
fixed-rate market: if you hold tokenized treasuries you take the floating return
or you sell, and that is all. This grant builds the part that lets a new yield
source plug in without changing anything already running on mainnet, so USDC is
the first asset we support rather than the only one we can.

**1. Yield curve on Blend USDC**

A corrected AMM, plus a factory that can open new markets and set each one's
parameters, so several Blend maturities trade at the same time. The new AMM also
fixes a pricing bug we found in the live one: it fed share amounts into a slot
that expected dollar amounts.

Stellar: the SY wrapper checks that every deposit really is a Blend v2 supply
position, and reads the rate directly from its own Blend receipt token. No admin
can set that rate. New terms renew their own storage on a schedule, so a long
maturity does not expire out of the ledger.

Impact: two terms running at once produce a spread, and a spread is something you
can price and trade. Every later feature is deployed by this factory.

**2. One-transaction rate lock + rollover**

A router that does deposit, split and sell-YT in one transaction instead of
three. Rollover moves money out of a matured market and into the next term.

Stellar: the router calls the SY wrapper, the tokenizer and the AMM inside a
single Soroban transaction. Every step has a price limit that reverts the whole
transaction if it is breached, and the permissions for each nested call are
spelled out in advance.

Impact: locking a rate is three transactions today, and most people drop out
before the third. It also stops money sitting idle between terms.

**3. A second yield source, and a price feed for PT**

A new adapter for a named DeFindex USDC vault, handling its share price, its fees
and its withdrawals. It is written against a shared interface, so the yield source
after it is a plug-in rather than a rewrite. Plus a SEP-40 price feed that
publishes a fair price for PT and the rate that implies.

Stellar: the adapter reads the vault's share price directly from the vault
contract, with no admin able to set it, exactly as the Blend adapter works. The
price feed follows SEP-40, so any Stellar contract can read it without asking us.

Impact: it proves the design works against a second place to hold money, one that
is built nothing like Blend. And the price feed lets other protocols accept PT as
collateral, so demand for PT is no longer limited to people who use Sidereal.

That same design is what lets a real-world asset in, and we are specific about
what it takes. Tokenized treasuries pay you by going up in price, not by handing
you more tokens, so lending them out does not work: people want to borrow dollars
against them, not borrow the bond itself, so the rate a lender earns is near zero.
What works is a vault that holds the asset and reports what it is worth in
dollars, which is exactly the number this adapter already reads. Etherfuse's CETES
and USTRY are the cleanest candidates on Stellar today: anyone can hold them, the
issuer cannot seize them, they have had price feeds since March 2025, and they
trade with real depth. We have opened discussions with Etherfuse about a
CETES-backed vault. We do not have that vault yet, and we are not pretending
otherwise.

Final milestone stays the same: factory and router live, >=2 concurrent Blend
maturities trading, DeFindex market open, SEP-40 adapter readable by a separate
consumer contract.

---

## Traction Evidence

Sidereal has been live on Stellar mainnet since **July 10, 2026**.

Five Soroban contracts were deployed from clean commit `67151f8` in
github.com/PoulavBhowmick03/sidereal, with the deployed WASM hashes read back
from the network and verified against the locally built artifacts recorded in
`deployments/mainnet.toml`. That repository is the provenance anchor for this
deployment and predates our migration to the sidereal-tech organization.

### Mainnet Contracts

- **SY Wrapper:** `CCLFK26PU5GNMCUAGBBBGKVXE6GWYA2PB3RFTC7Y5HRVPPBRGWYUZKUU`
- **PT Token:** `CDZ2M6DWIVY6KFJSFEA5KWIDQUDEGFEDQ5XMJPITAVBYLNGFEYLBRMSX`
- **YT Token:** `CDJIC6JKQ7J5G3KUNRPFXQYNFWVTADCDFWHROSMCI36TVN2ATGIIYFRJ`
- **Tokenizer:** `CBMB52N4XDAFRQRQ4MYGRPFUS3DDREWYY45VWWXEJSPITE5XH7DXEHBX`
- **AMM:** `CDA4HVNGSQ52DCGRYQIE5JKSNWCFTH4FEANHPLWB2U32EXGP36DGZVJK`

[View the SY Wrapper contract on Stellar Expert](https://stellar.expert/explorer/public/contract/CCLFK26PU5GNMCUAGBBBGKVXE6GWYA2PB3RFTC7Y5HRVPPBRGWYUZKUU)

### Mainnet Lifecycle Validation

On **July 11, 2026**, all six core lifecycle actions executed successfully on the
first attempt on mainnet, using real USDC against the Blend v2 FixedV2 USDC pool.
Total network fees across all six were below **0.15 XLM**.

- **`claim_yield`** paid **1,814 base SY units** of genuine accrued Blend
  interest.
- **`swap_yt_for_sy`**, the YT flash route and the system's highest-complexity
  path: **1,000,000 YT** supplied, filled exactly at the quoted rate, **3,619 SY**
  returned.
- **`remove_liquidity` and `add_liquidity`** completed a full liquidity-provider
  round trip within approximately **0.4%** of the starting position, that
  difference being the pool's own trading fee.
- **`deposit`** wrapped **0.3135884 USDC** into **3,135,764 SY**, with a **120
  base unit** rounding difference correctly flooring toward the vault as designed.
- **`recombine`** returned **191,804 SY** for **191,812 PT** and **191,812 YT**.

In the same session we checked the app against on-chain state. Its displayed
implied APY of **571 basis points** matched the value read straight from the
contracts. It had moved from **770 bps**, which is exactly what should happen
after our own YT sale shifted the balance of PT to SY in the pool.

### Yield Accrued On-Chain

Reading the SY wrapper on **August 7, 2026**, one SY is worth **1.005636 USDC**.
That is **0.564%** of real Blend interest earned since deployment. No admin key
can set that rate. It comes entirely from the wrapper's own position in the Blend
v2 pool.

### The Demand Already On Stellar

Blend's FixedV2 USDC pool held approximately **$62.9M supplied** against **$49.0M
borrowed**, at **77.9% utilization**, when we read it on August 7, 2026. Its
supply rate was **7.37%** the day after we launched, **7.01%** three weeks later,
and **6.80%** today.

That is real capital already committed to a floating rate on Stellar, with no way
to fix it, hedge it, or trade the expectation of where it goes. We are not asking
a reviewer to believe a market will appear. We are asking to build the term
structure over one that already exists and is deep.

There is a bigger pool next door with the same problem. Stellar held over $3B in
tokenized real-world assets in Q2 2026, roughly double the previous quarter:
Franklin Templeton's BENJI at about $472M, Ondo's USDY at about $462M, and
Etherfuse's CETES and USTRY, with Anchorage custodying CETES for institutions
since June 2026. Every one of those holders is in the same position as the Blend
depositor: a return that moves, with no way to fix it. Feature 3 is what lets that
capital reach the same markets.

### Testnet Validation

On **July 4, 2026**, before mainnet launch, eight autonomous agents ran four
rounds against the live testnet deployment. They onboarded **13 newly created
wallets**, each signing with its own private keys. No deployer identity, no faked
logins. The run produced roughly **80 confirmed transactions** with **zero
unexpected on-chain failures**.

This was testing, not real user traction, and we report it as such. It covered a
**2,500 USDC** deposit in one transaction, and deliberately awkward amounts like
123456789 base units. Six tests checked that the guardrails reject what they
should. One wallet sold PT to another at **0.98 per unit of face value**, an
**8.37% simple APR**. Eight rapid split-and-recombine cycles measured rounding
drift at one base unit per round trip, with no compounding.
Multiple wallets completed full round trips and ended flat or slightly positive
after real accrued yield.

### Open-Source and Security Evidence

The codebase is public under the **Apache-2.0 license**. Continuous integration
rejects floating-point opcodes in WASM builds and runs a **10,000-case economics
property test** verifying PT and YT conservation, escrow coverage, and PT
seniority across randomized operation sequences.

The contracts underwent an internal audit followed by three remediation rounds.
Findings **1 through 14** were closed before mainnet launch and the remediation
ledger is public in the repository. We have also published a defect we found in
our own live contract after launch: the v1 AMM prices SY share amounts in a slot
intended for underlying-asset units. It is documented with its severity, its
bounded exposure and its fix, and correcting it is Tranche 1 Deliverable 1 of
this proposal.

### Live Product

The application is live at https://www.sidereal.tech/ for minting, trading,
liquidity pooling and portfolio monitoring, with a walkthrough at
https://youtu.be/Chs_pzcbe7Q

### Team Track Record

Both founders are Rust protocol engineers and Ethereum Protocol Fellowship
alumni, previously at Nethermind. Prior work includes StarkFinder on Starknet,
which reached **1,000+ mainnet users** and **300+ repository contributors**; both
hold Starknet Foundation grants and one also holds a Solana Foundation grant. We
shipped five Soroban contracts to mainnet with on-chain hash verification within
four months of starting on Stellar.

---

## Tranche 1 (Deliverable Roadmap) - MVP

**The engine for a Blend yield curve, and one-click fixed rate**

This is the heaviest contract work in the grant, and it comes first because
everything else is deployed by the factory built here. That includes the
DeFindex market, the second maturity, and the PT price feed.

The live AMM carrying the pricing bug cannot be changed. Its 30-day term matures
2026-08-09, before this work starts. It runs out with the bug documented
publicly. Nothing here migrates it.

### Deliverable 1: The corrected multi-market engine behind the Blend yield curve (AMM v2 + registry + factory)

Description: Turn our single hardcoded Blend market into a list of markets, and
fix the pricing bug before any longer term launches.

Three pieces. The new AMM converts share amounts into dollar amounts before it
prices anything, and converts back afterwards. A registry contract lists the
markets that are live, so the SDK and the app read a list instead of one
hardcoded address. The factory deploys a whole market at once, PT, YT, SY and AMM
together, against whichever yield source it is pointed at, each with its own
starting rate.

Completion Parameters:

- Registry and factory deployed to Stellar testnet, with contract addresses and
  wasm hashes published in the public repo.
- One complete market deployed through the factory, proving it can build a market
  it was not hardcoded for, and that the SDK can list it.
- The app finds its market through the registry instead of a hardcoded address,
  verifiable at the public testnet URL.
- Prices and trades come out right, and PT is worth exactly its face value at
  maturity, tested at four different SY exchange rates: 1.0, 1.01, 1.05 and 1.1.
- The registry layout, the factory interface, and how each term's starting rate is
  set are all documented.

What this does not cover: two Blend markets trading against each other. That is
Tranche 2 Deliverable 2.

Budget: $15,950 (contracts 110h x $85 = $9,350; SDK/frontend 70h x $80 = $5,600;
QA 20h x $50 = $1,000)

### Deliverable 2: One-click fixed rate and rollover (router composing the Blend market)

Description: "lock X% fixed on your USDC" in one transaction instead of three,
plus a guided rollover so money never sits idle between terms. USDC to PT in a
single transaction (deposit, split, then sell the YT into the pool), USDC to YT
the same way, and a guided flow that moves a position out of a matured market
into the next one. Also adds a minimum-output limit to recombine, which is the
one entrypoint we shipped without one.

Completion Parameters:

- A user gets from USDC to PT, and from USDC to YT, by signing once, at the public
  testnet URL.
- Rollover moves a position out of a matured market and into its listed successor,
  end to end through the app.
- Every step has a price limit. Tests show the whole transaction reverts when a
  limit is breached.
- Tests check balances against the PT, YT and SY contracts after each trade, and
  run automatically on every change.

Budget: $16,050 (contracts 130h x $85 = $11,050; frontend 50h x $80 = $4,000; QA
20h x $50 = $1,000)

### Deliverable 3: What the contracts announce, and the service that collects it

Description: Contracts have to announce what they did before anything can chart
it, and the live ones announce almost nothing (one event, for a reserve
migration). This defines what the new contracts announce on every swap, split,
recombine and liquidity change, and builds the service that collects those
announcements into a database you can query.

Completion Parameters:

- The factory-built contracts emit the documented events on testnet.
- The service collects them and answers queries for a market's swap, split,
  recombine and liquidity history.
- The event fields record who started the action, so a trade made through the
  router is credited to the user rather than to the router.

Budget: $5,400 (contracts 40h x $85 = $3,400 for defining and emitting events;
backend 25h x $80 = $2,000 for the indexer and Reflector cross-check)

**Tranche #1 total: $37,400**

---

## Tranche 2 (Deliverable Roadmap) - Testnet

**The yield curve and a second integration, live on testnet**

### Deliverable 1: A second yield source, aimed at tokenized treasuries

Description: Today Sidereal only knows how to read Blend. This makes it able to
read anything.

We split the part that holds the money into two pieces: a vault that does the
accounting, and one small plug-in per market that knows how to talk to a single
yield source. Blend becomes one plug-in. Then we prove the design by building a
second plug-in for something that is not Blend and running a live market on it.

What we are aiming that second plug-in at is a vault holding tokenized government
bonds. Stellar has over $3B of tokenized real-world assets and not one of them
has a fixed-rate market: you take the floating return or you sell. Etherfuse's
CETES and USTRY are the cleanest targets we found. Anyone can hold them, the
issuer cannot claw them back, they have had price feeds since March 2025, and
they trade with real depth.

These bonds need one thing Blend does not. They pay you by going up in price, not
by handing you more tokens, and Sidereal only ever counts tokens. So the bonds
have to sit inside a vault that reports what they are worth, and Sidereal reads
that number. Building that vault is not something we can do alone and we are not
claiming otherwise. Selecting it, and agreeing terms with whoever runs it, is the
first task of this tranche rather than an assumption behind it. We have opened
discussions with Etherfuse about a CETES-backed vault.

So the vault gets named before this tranche starts. First choice is one holding a
tokenized real-world asset. If none is ready in time we use a curated DeFindex
USDC vault instead, and the second plug-in is proven exactly the same way. Being
precise about that fallback: DeFindex's USDC strategies feed back into Blend, so
that path proves the design against a different kind of custody rather than
against a genuinely different source of yield. Either way the market is built by
the factory, and nobody can set its rate by hand.

Completion Parameters:

- The market is live on Stellar testnet, built by the factory.
- The full lifecycle (deposit, split, trade, claim, recombine, redeem) passes the
  same integration suite as the Blend market.
- The market shows up in the registry next to the Blend markets and can be traded.


Budget: $14,450 (contracts 110h x $85 = $9,350; integration tests and UI 50h x
$80 = $4,000; QA 22h x $50 = $1,100)

### Deliverable 2: The tradeable yield curve: concurrent Blend maturities

Description: Multiple Blend USDC maturities trading side by side, so a user can
pick a term and a fixed rate off an actual curve. This is the feature that makes
Sidereal a fixed-income market rather than a single bet. A second Blend USDC
market at a different maturity runs concurrently via the factory with per-term
anchor parameters, plus term-structure UX in the app (maturity selector, per-term
implied APY).

Completion Parameters:

- Two Blend USDC maturities are live at the same time on testnet, both listed in
  the registry.
- Both are tradeable in the app, and the maturity selector shows a distinct
  implied APY per term.
- The spread between the two terms is readable from the SDK and from the indexer
  query API.

Budget: $10,700 (contracts 60h x $85 = $5,100; frontend 70h x $80 = $5,600)

### Deliverable 3: Autonomous market operations

Description: Markets that look after themselves when a term ends, which is what
you need before you can run many at once instead of one. Three jobs are done by
hand today: recording the rate before maturity, locking it in afterwards, and
keeping storage alive so nothing expires. This automates all three across every
registered market. Anyone can already call these functions, so this is a public
service with alerting rather than a change to who is trusted.

Completion Parameters:

- The service runs unattended through a full maturity on testnet.
- Rate recording, rate locking and storage renewal all fire on schedule across
  every registered market, with nobody stepping in.
- A missed job raises an alert in Discord, shown by deliberately stalling one.

Budget: $5,300 (contracts 40h x $80 = $3,200; infra $2,100)

### Deliverable 4: The fixed-vs-floating decision screen

Description: The one chart people actually decide on: the fixed rate you can lock
today, drawn against the floating rate you would have earned instead. That
comparison is the whole decision, and there is no screen for it today. Built on
the event feed from Tranche 1 Deliverable 3 plus the rate history the contracts
already keep: floating rate against fixed rate over time, total value locked, what
is in the pool, days left to maturity, and each wallet's own position. History
starts the day the new contracts go live, because the current ones do not announce
enough to reconstruct anything earlier. This also fixes a known display bug where
a rate looks settled while the average behind it is still filling up.

Completion Parameters:

- The page is live against testnet markets at the public URL, filled from the
  Tranche 1 Deliverable 3 feed from launch onward.
- Fixed rate and floating rate are drawn on the same timeline for every market.
- A rate that is still settling is shown as settling, not as a firm number,
  demonstrated on a freshly launched market.
- Wallet positions and total value locked match what the contracts actually hold.

Budget: $5,250 (frontend 60h x $80 = $4,800; infra $450)

### Deliverable 5: On-chain monitoring plan and corresponding threat model

Description: A written list of how each contract could be attacked and what we do
about it, using the STRIDE method, covering all five contracts (SY wrapper,
tokenizer, PT, YT, AMM) and both ways of holding money (Blend and DeFindex).
Alongside it, a monitoring plan on SDF's template. The levels that trigger an
alert come from what we actually measure on testnet during this tranche, not from
guesses. We already have material that feeds straight into this.

Completion Parameters:

- The threat model is written for all five contracts and both adapters, using
  SDF's template.
- The monitoring plan is written, and every contract address we run is listed in
  it.
- Every monitoring rule points back to a specific threat on the list, and every
  alert built in Deliverable 3 matches one of those rules.
- Alert levels are set from measured testnet behaviour.

Budget: $3,000 (contracts 20h x $85 = $1,700; QA $1300)

**Tranche #2 total: $38,700**

---

## Tranche 3 (Deliverable Roadmap) - Mainnet

**Mainnet launch and the collateral flywheel**

### Deliverable 1: Mainnet launch of the full multi-market venue

Description: Everything above, live on mainnet. We deploy the factory, the
registry, the router, the keeper, at least two Blend markets and the
DeFindex-backed market, all from one clean tagged commit. Every wasm hash is
checked against the code actually on chain. The manifest is published in
`deployments/mainnet.toml`, exactly as we did for v1.

The first two series run for 14 and 45 days. That is deliberate: the 14-day
series matures inside this tranche, which is what lets us prove a real rollover
on mainnet rather than describe one.

Completion Parameters:

- The manifest records every mainnet address, with its wasm hash matching the
  code on chain.
- Two Blend markets and the DeFindex-backed market are live and tradeable, listed
  in the registry, each with launch liquidity.
- A rollover runs on mainnet through the router, out of the matured 14-day series
  and into the next one.

Budget: $10,650 (contracts 70h x $85 = $5,950; ops/frontend 45h x $80 = $3,600;
infra $1,100)

### Deliverable 2: SEP-40 PT price oracle adapter and integrator kit for PT-as-collateral

Description: A price feed built to the SEP-40 standard. It publishes a fair price
for PT and the rate that implies. A Stellar lending market can then accept PT as
collateral without reading our pool itself.

We deliver and control three things: the feed live on mainnet, a separate
contract that reads it, and documentation for lending teams. Two things we will
push for but cannot promise alone, so we do not make them conditions of
completion: Reflector listing the feed, and a lending pool actually accepting PT.

Completion Parameters:

- The feed is live on mainnet, and a separate test contract we deploy reads it
  successfully.
- The fair PT price and the implied rate are covered by tests, before and after
  maturity, run automatically on every change.
- The rate is published in dollar terms from the corrected AMM, not in share
  terms as the live one would give. We check it against a separate calculation.
- The documentation covers the interface, what happens when a price goes stale,
  and a worked example.

Budget: $8,650 (contracts 50h x $85 = $4,250; docs and SDK 55h x $80 = $4,400)

### Deliverable 3: Admin hardening for new markets, and protocol fixes from the findings ledger

Description: Launch the grant's new markets with a multi-signature admin from day
one, so no single key controls anything. This applies to new markets only. The
live contracts have no way to change or hand over their admin, so moving them
would mean redeploying them.

It also fixes two issues we have already published. First, when there is a
shortfall, YT holders are paid in the order they arrive rather than everyone
taking an equal cut. Fixing that needs a running total of what is owed. Second, a
liquidity-removal screen can act on a stale quote.

Completion Parameters:

- New mainnet markets launch with a multi-signature admin from the start, and the
  setup can be read on chain.
- Shortfalls are shared equally among YT holders, covered by a test that fails
  against today's first-come behaviour.
- The stale-quote issue on removing liquidity is fixed, with a test to stop it
  coming back.
- The public findings ledger marks both items closed, with links to the fixing
  commits.

Budget: $8,900 (contracts 90h x $85 = $7,650; QA 25h x $50 = $1,250)

### Deliverable 4: SDK v1, monitoring stack, user onboarding docs, and professional user testing support

Description: Four things. A versioned TypeScript SDK that lists markets, runs the
router flows and reads the price feed. Live monitoring and alerting for the
markets and the keeper. A guide that walks a new user to their first fixed-rate
position. And fast turnaround on fixes during the SCF professional user testing
that runs alongside this tranche.

Completion Parameters:

- SDK v1 is published to npm with documentation and working examples. Someone
  outside the team can list markets and run a router flow using nothing but the
  published package.
- Dashboards are live and alerting when the keeper stops, the data service falls
  behind, the price feed goes stale, or transactions fail.
- The onboarding guide takes a new user from connecting a wallet to holding their
  first fixed-rate position, published at the public docs URL.
- Every critical and high-severity finding from user testing is resolved before
  sign-off. Medium and low are triaged and publicly ticketed with a timeline.

Budget: $7,975 (SDK and frontend 80h x $80 = $6,400; infra $1,575)

**Tranche #3 total: $36,175**

---

## Team

**Poulav Bhowmick - Cofounder, Frontend and Integration**

- Ethereum Protocol Fellow, ex-intern at Nethermind, protocol dev. Involved in
  the Ethereum ecosystem, contributing across client teams including Reth,
  Lighthouse, Optimism's Kona monorepo, and libp2p.
- A 2x founder, previously built MidoFinance on Solana, winning the green track
  for Colosseum in 2024, and StarkFinder, the first autonomous AI DeFi agent on
  Starknet, onboarding 1,000+ users on Starknet mainnet and 300+ contributors to
  the product repository.
- Grant winner from the Solana Foundation and Starknet Foundation in 2024.
- LinkedIn: https://www.linkedin.com/in/poulavb
- GitHub: https://github.com/PoulavBhowmick03
- Discord: kimmich03

**Rahul Guha - Cofounder, Smart Contracts**

- Ethereum Protocol Fellow, ex-intern at Nethermind and Gnosis, protocol dev.
  Involved in the web3 ecosystem for 3+ years, having worked across client teams
  including Reth, Lodestar, libp2p and Union Labs.
- Previously built StarkFinder, the first autonomous AI DeFi agent on Starknet,
  onboarding 1,000+ users on Starknet mainnet and 300+ contributors to the product
  repository, and Blockrooms on Solana, the first fully on-chain FPS game on
  Solana.
- Grant recipient from the Starknet Foundation.
- LinkedIn: https://www.linkedin.com/in/0xrguha
- GitHub: https://github.com/guha-rahul
- Discord: ken_kaneki420
