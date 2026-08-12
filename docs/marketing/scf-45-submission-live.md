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
back. (PT redeems for its pro-rata share of the escrow, which is full principal
unless the underlying lost money.) Wallets can quote a fixed number instead of an
APY that moves every ledger, treasuries get a known figure on a known date, and
LPs earn fees from both sides out of one pool.

Five Soroban contracts do this: an SY wrapper holding the yield-bearing position,
a tokenizer that splits and recombines, the PT and YT tokens, and an AMM. All
three trade in one pool, YT reaching it through a flash split/recombine inside
the tokenizer, so we seed one pool instead of three thin books. The curve is
time-decaying and written in integer fixed-point because Soroban rejects
floating-point ops. PT, YT and SY are SEP-41 tokens.

Today that's one 30-day USDC market maturing 2026-08-09, with a 45-day term
queued on the same contracts. One maturity is a single rate, take it or leave it.
Three features change that.

**1. Yield curve on Blend USDC**

AMM v2 + market factory + per-term parameters so multiple Blend-backed maturities
trade at once. v2 also fixes the v1 pricing bug (curve used SY share amounts in a
slot meant for underlying units).

Stellar: SY wrapper verifies each deposit is a Blend v2 supply position and reads
the exchange rate from its own bToken via cross-contract call; no admin rate
setter. New terms schedule TTL renewal so long maturities survive archival.

Impact: concurrent terms produce a spread that can be priced and traded. Every
later feature depends on the factory.

**2. One-transaction rate lock + rollover**

Router composes deposit -> split -> sell-YT in a single transaction. Rollover
moves matured capital into the next term.

Stellar: router calls the SY wrapper, tokenizer flash split/recombine, and AMM
inside one Soroban transaction, with slippage bounds on every leg and
authorization trees covering the nested calls.

Impact: removes the three-transaction drop-off point for non-crypto-native users
and keeps capital from sitting idle between terms.

**3. DeFindex market + PT price feed**

New SY adapter for a named DeFindex USDC vault (share-price read, fees,
withdrawal). SEP-40-compatible PT oracle that publishes fair PT price and implied
rate.

Stellar: adapter reads vault share price by cross-contract call under the same
no-admin model as the Blend adapter. Oracle conforms to SEP-40 so any consumer
can read it.

Impact: tests the strategy abstraction against a custody interface that is not
Blend. The oracle lets external protocols use PT as collateral, so demand is no
longer limited to Sidereal users.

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

Checked against on-chain state in the same session, the application's displayed
implied APY of **571 basis points** matched the value read directly from the
contracts, having moved from **770 bps** as the expected consequence of
Sidereal's own YT sale shifting the pool's PT-to-SY proportion.

### Yield Accrued On-Chain

Reading the SY wrapper on **August 7, 2026**, one SY is worth **1.005636 USDC**,
meaning the wrapper has accrued **0.564%** of genuine Blend interest against its
own bToken position since deployment. No admin key can set that rate. It derives
entirely from the wrapper's own supply position in the Blend v2 pool.

### The Demand Already On Stellar

Blend's FixedV2 USDC pool held approximately **$62.9M supplied** against **$49.0M
borrowed**, at **77.9% utilization**, when we read it on August 7, 2026. Its
supply rate was **7.37%** the day after we launched, **7.01%** three weeks later,
and **6.80%** today.

That is real capital already committed to a floating rate on Stellar, with no way
to fix it, hedge it, or trade the expectation of where it goes. We are not asking
a reviewer to believe a market will appear. We are asking to build the term
structure over one that already exists and is deep.

### Testnet Validation

On **July 4, 2026**, before mainnet launch, eight autonomous agents ran four
epochs against the live testnet deployment and onboarded **13 newly created
wallets**, each transacting with its own private keys, without the deployer
identity or mocked authentication. The run produced approximately **80 confirmed
transactions** with **zero unexpected on-chain failures**.

This was synthetic quality assurance rather than organic user traction, and is
reported as such. It covered a **2,500 USDC** single-transaction deposit,
deliberately awkward values such as 123456789 base units, six expected-failure
guardrail tests, a bilateral OTC PT sale at **0.98 per unit of face value**
implying **8.37% simple APR**, and eight rapid split-and-recombine cycles that
measured rounding drift at one base unit per round trip without compounding.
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

It is the heaviest contract work in the grant, and is first because the factory
gates everything after it: the DeFindex market (T2 Deliverable 1), the
concurrent-maturity curve (T2 Deliverable 2), and the PT oracle (T3) are all
deployed through it. The live v1 AMM that carries the unit mismatch is immutable,
and its 30-day term matures 2026-08-09, before this work begins. It runs out with
the deviation documented publicly, nothing here migrates it.

### Deliverable 1: The corrected multi-market engine behind the Blend yield curve (AMM v2 + registry + factory)

Description: Turn our single hardcoded Blend market into an enumerable set of
markets, while correcting the v1 curve's PT-asset/SY-share unit mismatch before
longer terms launch. The AMM v2 values SY reserves in underlying-asset units for
curve math and converts outputs back to shares. Registry contract lists live
markets so the SDK and app read N markets instead of one address set, factory
deploys a full PT/YT/SY/AMM series against a configured adapter with per-term
anchor parameterization.

Completion Parameters:

- Registry and factory deployed to Stellar testnet, with contract addresses and
  wasm hashes published in the public repo.
- One full PT/YT/SY/AMM series deployed through the factory against a configured
  adapter, proving the factory is generically parameterized rather than hardcoded
  to the existing market, and enumerable from the SDK.
- The app resolves its market from the registry instead of a hardcoded address
  set, verifiable at the public testnet URL.
- PT/SY quotes and executions price correctly, and PT converges to par at
  maturity, at SY exchange rates 1.0, 1.01, 1.05 and 1.1.
- Registry schema, factory interface, and the per-term anchor parameterization
  documented in the docs.

Scope boundary: the multi-maturity curve, meaning two concurrent Blend markets
trading against each other, is proven in Tranche 2 Deliverable 2, not here.

Budget: $15,950 (contracts 110h x $85 = $9,350; SDK/frontend 70h x $80 = $5,600;
QA 20h x $50 = $1,000)

### Deliverable 2: One-click fixed rate and rollover (router composing the Blend market)

Description: "lock X% fixed on your USDC" in one transaction instead of three,
plus a guided rollover so capital never sits idle between cycles. Single-
transaction USDC to PT (deposit, split, sell YT through the pool) and USDC to YT,
plus a guided rollover flow from a matured market into its successor. Includes
adding `min_sy_out` to recombine.

Completion Parameters:

- A user completes USDC to PT and USDC to YT in a single signed transaction at the
  public testnet URL.
- Rollover moves a position from a matured market into its registered successor
  end to end through the app.
- Every leg carries an enforced slippage bound. Integration tests demonstrate the
  transaction reverts when a bound is breached.
- Integration tests reconcile post-trade balances against the PT, YT and SY token
  contracts, and run in CI.

Budget: $16,050 (contracts 130h x $85 = $11,050; frontend 50h x $80 = $4,000; QA
20h x $50 = $1,000)

### Deliverable 3: Event schema and indexer for the new contracts

Description: The on-chain event stream an analytics/indexer layer needs, which v1
does not emit (v1 publishes only a reserve-migration event). Define and emit
structured swap, split/recombine, and liquidity events on the factory-built
contracts, and stand up the indexer that consumes them into a queryable store.

Completion Parameters:

- The factory-built contracts emit the documented event schema on testnet.
- The indexer ingests those events and serves a query API returning swap,
  split/recombine and liquidity history for a registered market.
- Event field definitions document how the initiating address is recorded, so
  router-composed calls attribute to the user rather than the router contract.

Budget: $5,400 (contracts 40h x $85 = $3,400 for the event schema/emission;
backend 25h x $80 = $2,000 for the indexer and Reflector cross-check)

**Tranche #1 total: $37,400**

---

## Tranche 2 (Deliverable Roadmap) - Testnet

**The yield curve and a second integration, live on testnet**

### Deliverable 1: A fixed-rate market on a named DeFindex vault

Description: One named single-strategy DeFindex USDC vault becomes a tradeable
fixed-income market, and a new venue for that vault's depositors to lock or trade
their forward yield. To be precise about what this is and isn't: DeFindex's
documented USDC strategies autocompound into Blend pools, so unless the selected
vault runs a non-Blend strategy this is a second protocol integration and a
second vault-accounting surface rather than an independent underlying yield
source. It earns its place by proving the strategy seam against a structurally
different custody interface and by reaching a distinct depositor population. The
SY wrapper adapter targets a specific named DeFindex vault, deposits custody as
vault shares via cross-contract calls, the exchange rate derives from the vault's
share price, and the vault's fee handling, rounding, and withdrawal semantics.
Same no-admin-rate-setter trust model as the Blend adapter, and the market is
instantiated through the factory.

Completion Parameters:

- The named-vault-backed market is live on Stellar testnet, deployed through the
  factory.
- The full lifecycle (deposit, split, trade, claim, recombine, redeem) passes the
  same integration suite as the Blend market.
- The market is enumerable from the registry alongside the Blend markets and is
  tradeable.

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

- Two Blend USDC maturities are live simultaneously on testnet, both enumerable
  from the registry.
- Both are tradeable in the app, and the maturity selector shows a distinct
  implied APY per term.
- The spread between the two terms is readable from the SDK and from the indexer
  query API.

Budget: $10,700 (contracts 60h x $85 = $5,100; frontend 70h x $80 = $5,600)

### Deliverable 3: Autonomous market operations

Description: Markets that run without a human at the maturity boundary, which is
the prerequisite for operating many markets at once instead of one. This automates
the duties that are manual today: pre-maturity `observe_rate`, post-maturity
`freeze_maturity_rate`, and LP TTL keepalive, across all registered markets.
`observe_rate` is already permissionless, so this is a public keeper plus
alerting, not a trust change.

Completion Parameters:

- The keeper runs unattended against testnet markets through a full maturity
  boundary.
- `observe_rate`, `freeze_maturity_rate` and TTL keepalive fire on schedule across
  every registered market without manual intervention.
- Missed-duty alerting delivers to Discord, demonstrated against a deliberately
  stalled duty.

Budget: $5,300 (contracts 40h x $80 = $3,200; infra $2,100)

### Deliverable 4: The fixed-vs-floating decision screen

Description: The chart a user actually decides on, implied fixed rate against
realized floating APY over time. The fixed-versus-floating call is exactly this
comparison, and today there is no screen for it. A stats page built on the T1 D3
event stream plus the observation and TWAP state the contracts record: underlying
APY vs implied APY over time, TVL, pool composition, days to maturity, per-wallet
positions. History accrues from the point the new contracts are deployed and start
emitting events, since v1 did not emit these events and there is no
pre-deployment history to backfill. Also fixes the known display issue where
implied APY renders as confident during TWAP warm-up.

Completion Parameters:

- The analytics page is live against testnet markets at the public URL, populated
  from the T1 D3 indexer from deployment forward.
- Implied APY and realized underlying APY are plotted on the same time axis for
  each registered market.
- TWAP warm-up states render as warming rather than as a confident rate,
  demonstrated on a freshly deployed market.
- Per-wallet position and TVL figures reconcile against on-chain contract
  balances.

Budget: $5,250 (frontend 60h x $80 = $4,800; infra $450)

### Deliverable 5: On-chain monitoring plan and corresponding threat model

Description: A STRIDE threat model covering the five contract types (SY wrapper,
tokenizer, PT, YT, AMM) and both adapter surfaces (Blend and DeFindex), plus an
on-chain monitoring plan built on SDF's builder template. Trigger thresholds are
set against baselines observed on testnet during this tranche rather than
estimated. Existing material feeds this directly.

Completion Parameters:

- STRIDE threat model completed for the SY wrapper, tokenizer, PT, YT and AMM
  contracts and for both the Blend and DeFindex adapters, using SDF's template.
- On-chain monitoring plan completed, and every registered contract address
  inventoried in the system scope.
- Each monitoring rule carries a monitor ID traceable to a specific threat in the
  register, and every alert shipped in Deliverable 3 maps to one.
- Trigger thresholds are derived from observed testnet baselines.

Budget: $3,000 (contracts 20h x $85 = $1,700; QA $500)

**Tranche #2 total: $38,700**

---

## Tranche 3 (Deliverable Roadmap) - Mainnet

**Mainnet launch and the collateral flywheel**

### Deliverable 1: Mainnet launch of the full multi-market venue

Description: Everything above, live on mainnet. Deploy the factory, registry,
router, keeper targets, at least two concurrent Blend markets and the
DeFindex-backed market to mainnet from a clean tagged commit, verify all wasm
hashes against on-chain code, and publish the manifest as done for v1 in
`deployments/mainnet.toml`. The first mainnet series launches at 14 and 45 days
specifically so the 14-day series matures inside the tranche window and makes a
real mainnet rollover provable.

Completion Parameters:

- The deployment manifest records every mainnet contract address with its wasm
  hash verified equal to the on-chain code.
- At least two concurrent Blend markets and the DeFindex-backed market are live
  and tradeable on mainnet, enumerable from the registry, each seeded with launch
  liquidity.
- A rollover executes on mainnet through the router from the matured 14-day series
  into its successor.

Budget: $10,650 (contracts 70h x $85 = $5,950; ops/frontend 45h x $80 = $3,600;
infra $1,100)

### Deliverable 2: SEP-40 PT price oracle adapter and integrator kit for PT-as-collateral

Description: A SEP-40-compatible oracle adapter that exposes a fair PT price and
implied rate, so a Stellar lending market can price PT as collateral without
reading our pool directly. What we deliver and control: the SEP-40 adapter on
mainnet, consumable by a separate consumer contract, and integrator documentation
for lending teams. What we pursue but cannot unilaterally guarantee, and therefore
do not list as acceptance criteria: a Reflector listing of the feed, and any
lending pool actually adding PT as a reserve.

Completion Parameters:

- The SEP-40 PT oracle adapter is live on mainnet and is read successfully by a
  separate consumer test contract we deploy.
- The read surface, fair PT price and implied rate, is covered by tests at and
  after the maturity boundary, running in CI.
- The adapter returns an asset-denominated implied rate from the corrected v2
  curve, not v1's share-denominated one, verified against an independent
  calculation.
- Integrator documentation for lending teams covers the oracle interface,
  staleness semantics, and a worked integration example.

Budget: $8,650 (contracts 50h x $85 = $4,250; docs and SDK 55h x $80 = $4,400)

### Deliverable 3: Admin hardening for new markets, and protocol fixes from the findings ledger

Description: Deploy the grant's new markets with a multisig admin from
initialization. The v1 contracts have no `set_admin` or transfer entrypoint, so v1
itself cannot be migrated to multisig without redeployment. Also implements the
two documented findings: (a) the YT fairness gap where junior YT claimants receive
a shortfall surplus first-come rather than pro-rata, which requires an aggregate
banked-yield ledger, and (b) the stale-quote `remove_liquidity` UX fix.

Completion Parameters:

- New mainnet markets are deployed with a multisig admin from initialization, with
  the configuration readable on chain.
- The YT pro-rata shortfall distribution is implemented and covered by a test that
  fails against the current first-come behavior.
- The stale-quote `remove_liquidity` issue is fixed and covered by a regression
  test.
- The public findings ledger marks both items closed, with links to the fixing
  commits.

Budget: $8,900 (contracts 90h x $85 = $7,650; QA 25h x $50 = $1,250)

### Deliverable 4: SDK v1, monitoring stack, user onboarding docs, and professional user testing support

Description: A versioned TypeScript SDK covering registry enumeration, router
flows, and oracle reads; production monitoring and alerting for the keeper and the
markets; user-facing onboarding documentation for a first fixed-rate position; and
fixes and support turnaround during the SCF professional user testing that
accompanies this tranche.

Completion Parameters:

- SDK v1 is published to npm with documentation and runnable examples, and a third
  party can enumerate markets and execute a router flow from the published package
  alone.
- Monitoring dashboards are live and alerting on keeper liveness, indexer lag,
  oracle staleness and failed transactions.
- User onboarding documentation walks a new user from wallet connection to a first
  fixed-rate position, published at the public docs URL.
- All critical- and high-severity findings from professional user testing are
  resolved before tranche sign-off; medium and low are triaged and publicly
  ticketed with a stated timeline.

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
- https://www.linkedin.com/in/poulavb
- https://github.com/PoulavBhowmick03

**Rahul Guha - Cofounder, Smart Contracts**

- Ethereum Protocol Fellow, ex-intern at Nethermind and Gnosis, protocol dev.
  Involved in the web3 ecosystem for 3+ years, having worked across client teams
  including Reth, Lodestar, libp2p and Union Labs.
- Previously built StarkFinder, the first autonomous AI DeFi agent on Starknet,
  onboarding 1,000+ users on Starknet mainnet and 300+ contributors to the product
  repository, and Blockrooms on Solana, the first fully on-chain FPS game on
  Solana.
- Grant recipient from the Starknet Foundation.
- https://www.linkedin.com/in/0xrguha
- https://github.com/guha-rahul
