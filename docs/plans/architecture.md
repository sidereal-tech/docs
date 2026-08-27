# Sidereal: Technical Architecture (SCF #45 submission)

![Sidereal system overview: per-market contracts (gray) and the new venue layer (amber)](./assets/scf45-architecture-overview.svg)

_Figure: full-system target topology. Gray elements are v1 or external
foundations; amber elements are contracts and services._

---

## Part I: The system

### 1. System context

```mermaid
flowchart TB
    subgraph OffChain["Off-chain (today)"]
        APP["Next.js app - www.sidereal.tech"]
        SDK["TypeScript SDK"]
        HUMAN["Manual ops - observe_rate, freeze, TTL"]
    end

    subgraph Sidereal["Sidereal v1 - five Soroban contracts, immutable, Apache-2.0"]
        SY["SY Wrapper (sSY)\nCCLF...ZKUU"]
        TOK["Tokenizer\nCBMB...EHBX"]
        PT["PT Token (sPT)\nCDZ2...RMSX"]
        YT["YT Token (sYT)\nCDJI...YFRJ"]
        AMM["Time-decay AMM\nCDA4...ZVJK"]
    end

    subgraph External["External contracts"]
        USDC["Circle USDC SAC"]
        BLEND["Blend v2 FixedV2 pool"]
    end

    APP --> SDK --> RPC["Soroban RPC"] --> Sidereal
    HUMAN --> RPC
    SY -- "supply / withdraw / get_positions" --> BLEND
    SY -- "transfer" --> USDC
    TOK -- "escrow SY, read rate" --> SY
    TOK -- "mint / burn" --> PT
    TOK -- "mint / settle / consume / burn_settled" --> YT
    AMM -- "flash split / recombine" --> TOK
    AMM -- "exchange_rate" --> SY
    YT -- "observe_rate / freeze_maturity_rate" --> TOK
```

Dependencies flow downward only: the SY wrapper knows nothing of the tokenizer,
the tokenizer nothing of the AMM. The one deliberate upward edge is YT →
tokenizer, and it exists for maturity-freeze consistency (§4.4).

**Decision: five separate contracts, not one.** Each layer has a distinct trust
surface: SY custodies external positions, the tokenizer custodies escrow, the
tokens hold balances, the AMM holds pool reserves. Separate contracts make each
surface independently auditable and let the tokens gate their privileged
entrypoints on exactly one caller (the tokenizer's address, fixed at init).

**Decision: immutable contracts.** No contract has an upgrade entrypoint, a
`set_admin`, a pause, or a fee setter (verified across all five sources; the
admin-surface audit is recorded in `docs/deploy/MAINNET_PARAMETERS.md:94-101`).
The single live admin lever is `migrate_reserve_index` (§2.4). This buys
depositors a fixed trust surface at the cost of redeploy-to-fix; the curated
30-day market keeps that cost bounded.

### 2. Layer 1: SY wrapper (`contracts/sy-wrapper`)

The SY wrapper is an ERC-4626-style share vault implemented natively for
Soroban (the design is comparable to OpenZeppelin's Stellar Vault extension,
but this is an independent implementation: there is no OZ dependency in
`Cargo.lock`). It custodies USDC in a Blend v2 **plain supply** position and
issues transferable SEP-41 shares (`sSY`, 7 decimals to match USDC).

**2.1 Exchange rate is derived, never set.** Under Blend custody the rate is

```
exchange_rate = assets_under_management * WAD / total_sy_supply     (WAD = 1e18)
aum           = b_tokens * b_rate / SCALAR_12                       (Blend's own floor math)
```

(`contracts/sy-wrapper/src/lib.rs:613-633`,
`contracts/blend-adapter/src/lib.rs:129-145`). The admin rate-setter
`set_exchange_rate` returns `ReadOnlyExchangeRate` whenever a pool is
configured (`contracts/sy-wrapper/src/lib.rs:149-151`), and the deploy
pipeline refuses to record a non-Blend mainnet wrapper. **Why:** an admin-settable rate
was the root cause of the internal `#9 Insolvent` incident: a rate that can be
lowered arbitrarily can misprice every layer above it. A rate derived from the
pool's own `b_rate` moves only with accrued interest.

**2.2 Deposits mint on the credited delta, not the requested amount.** Deposit
reads the exchange rate and the Blend AUM _before_ the assets enter, supplies
to Blend, then mints shares against the _measured AUM increase_
(`contracts/sy-wrapper/src/lib.rs:504-522`). Blend's bToken mint floors in the pool's
favor, so crediting the requested amount would mint SY the position doesn't
back and tick the rate down for everyone else: repeated dust deposits would
become a slow rate-deflation attack on holders.

**2.3 Withdrawals fail closed and burn only what was delivered.** Redeem uses
Blend's `try_submit` so a pool failure surfaces as a typed
`BlendWithdrawalFailed` _before_ any share is burned; if Blend delivers less
than requested (liquidity cap), the wrapper burns proportionally fewer shares
(`contracts/sy-wrapper/src/lib.rs:561-587`). A failed withdraw can never consume SY.

**2.4 The reserve-index trap and its one admin lever.** The wrapper records the
underlying's Blend reserve index at init, cross-checked three ways (position in
`get_reserve_list`, the pool's own `get_reserve(...).config.index`, and
`decimals == 7`; `contracts/sy-wrapper/src/lib.rs:112-124`). Every AUM read re-verifies
the index and traps `InvalidBlendReserve` if the pool has reindexed
(`contracts/sy-wrapper/src/lib.rs:719-727`): pricing the wrong reserve would be worse
than halting. Because that trap alone would brick the market permanently,
`migrate_reserve_index` exists: it re-derives the index with the same
three-way check, so the strongest thing the admin can do is re-point the
wrapper at _the same USDC_ under its new slot, never a different asset
(`contracts/sy-wrapper/src/lib.rs:162-224`). This is the only post-deploy admin function
in the entire system, and it emits the system's only v1 event
(`ReserveMigrated`).

**2.5 Plain supply, never collateral.** The adapter uses Blend request type
`Supply` (0), not `SupplyCollateral` (`contracts/blend-adapter/src/lib.rs:102-106`). The
wrapper never borrows, so its position can never be seized in a liquidation:
custody risk reduces to Blend solvency itself.

**2.6 Per-holder principal tracking.** The wrapper tracks each holder's
deposited principal and moves it pro-rata on transfer (rounded down, sender
keeps the dust) so `accrued_yield(holder) = shares*rate − principal` stays
correct for both parties (`contracts/sy-wrapper/src/lib.rs:402-426`). Display-only; no
economic path reads it.

### 3. Layer 2: Tokenizer (`contracts/tokenizer`)

```mermaid
sequenceDiagram
    actor U as User
    participant SYW as SY Wrapper
    participant T as Tokenizer
    participant P as PT Token
    participant Y as YT Token

    U->>SYW: deposit(USDC amount)
    SYW->>SYW: rate & AUM before, supply to Blend
    SYW-->>U: mint SY shares (credited delta)
    U->>T: split(sy_amount)
    T->>SYW: exchange_rate() (recorded as freeze observation)
    T->>SYW: pull sy_amount into escrow
    T->>P: mint(face) [tokenizer-gated]
    T->>Y: mint(face) [tokenizer-gated, settles holder first]
    Note over T: face = floor(sy_amount * rate / WAD), asset units
```

**3.1 PT and YT are denominated in asset units, not shares.** `split` mints
`face = floor(sy_amount · rate / WAD)` of each
(`contracts/tokenizer/src/lib.rs:223-247`).
**Why:** this is what makes PT fungible across holders who split at different
rates: 1 PT is always a claim on 1 unit of USDC at maturity. Share-denominated
PT (the early prototype) silently handed YT's yield to PT.

**3.2 Solvency is priced, not gated.** No entrypoint asserts escrow coverage.
Redemption and recombine cap the payout at the holder's pro-rata share of
escrow (`min(floor(pt·WAD/rate), floor(escrow·pt/pt_supply))`,
`contracts/tokenizer/src/lib.rs:274-289,324-331`); YT claims pay only from the surplus
above a _ceil-rounded_ PT face reservation (§3.3). **Why:** with a real Blend
rate the escrow has zero slack at mint, and Blend's floor rounding can tick the
rate down by a sub-stroop notch; an on-chain `Insolvent` gate turned that dust
into a frozen market (every claim reverting). Pendle makes the same call:
shortfalls become haircuts, not halts. The retired error code 9 stays reserved
(`contracts/tokenizer/src/lib.rs:65-67`).

**3.3 PT is senior; YT yield is junior: enforced in the claim path.**
`claim_yield` settles the holder (banking their owed yield _without_ zeroing
it), computes `surplus = max(0, escrow − ceil(pt_supply·WAD/rate))`, pays
`min(owed, surplus)`, and `consume`s exactly what it paid
(`contracts/tokenizer/src/lib.rs:360-407`). The reservation rounds **up** so PT can never
be shorted by a rounding notch. Whatever the surplus cannot cover stays banked
in the YT ledger, never overpaid, never lost. The `settle`/`consume` split on
the YT contract exists because an all-or-nothing settle could not express a
partial, surplus-capped payment (`contracts/yt-token/src/lib.rs:146-194`).

**3.4 The maturity-rate state machine.** Blend has no maturity concept: it
keeps accruing after our market expires. If redemption read a live
post-maturity rate, the _timing_ of the first post-maturity transaction would
move value between PT and YT. The tokenizer therefore freezes the **last rate
observed at or before maturity**, never a live post-maturity read:

```mermaid
stateDiagram-v2
    [*] --> Live
    Live --> Live: rate-committing tokenizer/YT op\nor observe_rate poke\n(records LastObservedRate)
    Live --> Matured: timestamp >= maturity
    Matured --> Frozen: first touch: freeze_maturity_rate poke,\nredeem, or claim (snapshots LastObservedRate\nas MaturityRate, idempotent)
    Frozen --> Frozen: all redemption & YT claims\npriced at MaturityRate forever
```

Every rate-committing tokenizer path, and every direct YT holder path via
`committing_rate` (§4.3), records an observation as a side effect (plain AMM
swaps do not: they never touch the tokenizer);
`observe_rate` is a **permissionless** poke so a keeper (or a YT holder who
wants credit up to the wire) can refresh an idle market
(`contracts/tokenizer/src/lib.rs:124-129,541-583`). The unobserved tail between the last
observation and the maturity instant deterministically favors PT, consistent
with PT seniority, and narrowable to nothing by poking. This makes keeper
automation (Part II §10) a _liveness_ optimization, not a trust requirement.

**3.5 256-bit intermediate math.** All tokenizer mul-divs route through `I256`
(`contracts/tokenizer/src/lib.rs:473-496`) because `pt_supply · WAD` can exceed i128 even
when the quotient fits: an audit-found spurious-revert class. The AMM keeps
i128 checked math instead, under explicit reserve caps whose exact bound is
still owed (§5.6).

### 4. PT and YT tokens (`contracts/pt-token`, `contracts/yt-token`)

Both are SEP-41 tokens (7 decimals, `sPT` / `sYT`) whose `mint` is gated on the
tokenizer address fixed at init (`require_auth` on the tokenizer,
`contracts/yt-token/src/lib.rs:202-224`). PT is otherwise a plain token: it deliberately
has **no** redemption-quote helper, because only the tokenizer holds the frozen
rate and escrow balance needed to quote one (`contracts/pt-token/src/lib.rs:106-110`).

**4.1 YT's yield engine: checkpoint + banked ledger.** Each holder carries a
`Checkpoint` (the rate they last settled at) and `AccruedYield` (banked SY
shares), both persistent, holder-keyed entries. Settling from checkpoint `c` to
rate `r` banks

```
owed = balance * (r − c) / c   * WAD / r      (SY shares, floor at each step)
     = balance * (1/c − 1/r) * WAD
```

(`contracts/yt-token/src/lib.rs:465-485`). **Why:** it telescopes algebraically:
settling at every transfer sums to one settle at the end, up to per-step floor
rounding whose dust always favors the escrow, so no transfer pattern can
overclaim yield (frequent settlement can only underclaim by rounding dust,
never the reverse). A naive `(r − c)` overpays whenever `c > 1`. Checkpoints
never move backward on a rate dip (`settle_into_ledger` holds them,
`contracts/yt-token/src/lib.rs:438-463`), so a regressed rate pays nothing until it
recovers past the holder's checkpoint.

**4.2 Every YT balance change settles both parties first.** Mint, transfer,
transfer_from, burn, burn_from all settle before moving balances, so a seller
keeps yield earned while holding and a buyer accrues only from the transfer
forward.

**4.3 The rate-sourcing discipline (re-entrancy-shaped design).** Soroban
prohibits re-entering a contract already on the call stack. That constraint
shapes who fetches the rate:

- Paths **through the tokenizer** (`split→mint`, `claim→settle/consume`,
  `recombine→burn_settled`): the tokenizer observes one canonical rate and
  **hands it down** as an argument. YT trusts it because those entrypoints are
  gated on the tokenizer's own auth (`contracts/yt-token/src/lib.rs:157-165`).
- Paths that enter YT **directly** (holder transfer/burn): YT calls **into the
  tokenizer**: `observe_rate` before maturity, `freeze_maturity_rate` after
  (`committing_rate`, `contracts/yt-token/src/lib.rs:353-387`). Never a raw SY read.

**Why this rule matters:** without it, a direct YT transfer could bank yield
at a rate the freeze never saw; the first post-maturity touch could then
freeze an older, lower rate, and YT's ledger would hold yield the escrow
accounting never recognized. Routing every committed rate through the
tokenizer makes "the freeze saw every rate anyone settled at" an invariant.

**4.4 Standalone YT burn may drop YT supply below PT supply, by design.** No
economic path reads YT total supply (escrow coverage, the PT-senior cap, and
pro-rata all read `pt_total_supply` only); the burner forfeits their own future
yield to escrow, favoring the senior side (`contracts/yt-token/src/lib.rs:293-311`,
`findings.md` M5).

### 5. Layer 3: Time-decay AMM (`contracts/amm`)

One pool holds PT and SY and prices all three assets; YT trades through the
same pool via flash composition (§6). The curve is Pendle-style (Pendle V2
adapted Notional's), reimplemented in integer fixed-point with the v1 unit
deviation below.

**5.1 The curve as implemented, including a known unit deviation.** With
reserves `total_pt` (face units) and `total_sy` (shares), proportion
`p = (total_pt − net_pt) / (total_pt + total_sy)`:

```
rate_scalar(τ)   = scalar_root · YEAR / τ                  (contracts/amm/src/lib.rs:1149)
exchange_rate    = ln(p/(1−p)) / rate_scalar + rate_anchor (contracts/amm/src/lib.rs:1216-1242)
ln_implied_rate  = ln(exchange_rate) · YEAR / τ            (contracts/amm/src/lib.rs:1183-1200)
implied APY bps  = ln_implied_rate · 10⁴ / WAD             (continuously compounded)
```

`exchange_rate` is enforced ≥ 1 and the pool rejects any trade pushing `p`
above 96% (`MAX_MARKET_PROPORTION`): the curve's log term degenerates near 1.

**Known deviation from Pendle (findings.md M6, confirmed 2026-07-18):** the
curve consumes `total_sy` as raw SY _shares_ while `total_pt` is asset-unit
face. The conversion is absent at one site (`contracts/amm/src/lib.rs:799`),
where the precompute assigns `state.total_sy` straight into a field the curve
declares as `total_asset` (`contracts/amm/src/lib.rs:1216-1226`); our own
parameter naming records the mistake. Pendle's
`MarketMathCore` values the SY reserve at the index (`totalSy → asset`) before
curve math and converts outputs back. Only the YT flash routes perform that
boundary conversion in v1; the plain PT↔SY legs do not. So `exchange_rate` is a
_face-per-share_ conversion factor; its reciprocal is shares paid per unit of
PT face. At SY rate R > 1 the curve's maturity convergence pins PT face to one
SY share (= R assets) against a redemption value of one asset, an
(R−1)-bounded LP leak near maturity, and the quoted implied APY is
share-denominated, drifting from the true fixed rate as R accrues. The live v1
market is deliberately short and small: 30 days on about 5 PT + 5 SY. The
exact loss cannot be bounded from the `1.0063` initial anchor, because that
parameter is not the live SY rate. At an illustrative 8% annualized SY return,
30 days of accrual is roughly 0.66%, and a 45-day term roughly 1.0%, before
the single 10-bps PT-sale fee; actual impact must be measured from on-chain
rate observations.

The deviation scales with term and realized SY return, which sets the boundary
we operate inside. Any curated market on the v1 wasm stays inside a 45-day
term at seed sizes where the residual is measured in cents, and we publish
that exposure rather than net it out of the quoted APY. Anything longer, and specifically the
multi-month ladder the factory exists to run, waits on **the factory-built AMM
in Part II, which normalizes units per Pendle and adds non-par-rate economic
tests**. That is a hard prerequisite for the 90-day-and-beyond terms in §13,
not a preference. The deployed v1 AMM is immutable and runs out its term with
the deviation documented.

**5.2 The anchor is re-derived every trade, not stored.** Before pricing, the
pool recomputes `rate_anchor` from the _last traded implied rate_ at the
current τ (`get_rate_anchor_or_panic`, `contracts/amm/src/lib.rs:1159-1181`):

```
rate_anchor = exp(last_ln_implied_rate · τ/YEAR) − ln(p₀/(1−p₀))/rate_scalar
p₀          = total_pt / (total_pt + total_sy)     (pre-trade, i.e. net_pt = 0)
```

The log term is the same logit as §5.1 (both paths call
`log_proportion_or_panic`, `contracts/amm/src/lib.rs:1279-1287`), but the anchor is
re-derived from the _pre-trade_ pool, so its proportion carries no `net_pt`
term (`contracts/amm/src/lib.rs:1174`).

**Why:** as τ decays, a fixed anchor would make the _implied APY_ drift between
trades with no market input. Re-anchoring holds the implied rate continuous
across time decay, so only trades move it, and as `τ → 0`, `rate_scalar → ∞`
collapses the curve onto `exchange_rate = anchor → 1`. In v1's share-space
accounting (M6, §5.1) that pins PT face to one SY _share_ at maturity, which
equals asset par only at R = 1; the unit-normalized factory-built curve
converges to true asset par. `initial_anchor` seeds only the first liquidity
event; from then on the market discovers its own anchor. The per-term seeding
formula (`initial_anchor = (1+APY)^(maturity_days/365)`) is derived in
`docs/deploy/MAINNET_PARAMETERS.md:57-78`; the factory parameterizes this per
maturity in Part II.

**5.3 Integer transcendentals, because the wasm target rejects floats.**
Soroban's VM refuses float opcodes (CI enforces a no-float guard on every wasm
build). `ln` is computed by range-reducing `m·2^k` with `m ∈ [1,2)` and an
atanh series with `z = (m−1)/(m+1) ≤ 1/3` (24 terms, ~9× decay per term,
converges far past 1e-18); `exp` by `x = k·ln2 + r`, `|r| ≤ ln2/2`, 20-term
Taylor, with an explicit `k > 90` overflow refusal
(`contracts/amm/src/lib.rs:1320-1353` for `ln`,
`contracts/amm/src/lib.rs:1368-1402` for `exp`). Newton integer sqrt replaces
f64 sqrt for LP bootstrap: f64's 53-bit mantissa cannot even represent products
near WAD² (`contracts/amm/src/lib.rs:1299-1314`). This is a shipped
fixed-point implementation of a Pendle-style curve on Soroban, with the M6
unit deviation documented in §5.1.

**5.4 Exact-out is solved by binary search over the exact-in primitive**
(`contracts/amm/src/lib.rs:875-904,1008-1041`). The search accepts a candidate only if
its cost fits the input, so a locally non-monotone cost curve can only make the
result _suboptimal for the trader_, never unsafe for the pool.

**5.5 Fees.** A single `fee_bps` (mainnet: 10 bps) applies to the SY side of
every curve trade, subtracted (floor) from SY out, added (ceil) to SY in
(`contracts/amm/src/lib.rs:836-838,966-968`). YT routes pay it on their embedded PT leg.
Fees accrete to reserves, i.e. to LPs pro-rata; there is no protocol fee switch
(and no admin who could flip one).

**5.6 Reserves reconcile to real balances.** After every transfer leg, state
reserves snap to the pool's actual token balances
(`reconcile_reserves`, `contracts/amm/src/lib.rs:682-685`). Donations and rounding dust
are absorbed into LP value rather than tracked as phantom state. Amount and
reserve caps (`MAX_RESERVE_UNITS = 1e18` base units = 100B USDC at 7 decimals)
bound every i128 intermediate.

**On the provenance of those caps.** They were sized for the curve's original
f64 helpers, to hold values inside the float-safe range. The curve is integer
fixed-point now, and the caps were carried over unchanged as a conservative
product limit; the exact i128 overflow bound for the fixed-point curve has not
been re-derived (`contracts/amm/src/lib.rs:20-25` records this). They are comfortably
conservative at any realistic market size (100B USDC of reserves is far beyond
the addressable market), but the derivation is owed, and it lands with the
unit normalization in the factory-built AMM v2 (§7).

**5.7 LP mechanics.** First LP mints `sqrt(pt·sy)` shares with `MINIMUM_LIQUIDITY`
(1000) permanently locked (donation/ratio-manipulation guard); later LPs mint
`min(pt-ratio, sy-ratio)` and are charged the exact pro-rata amounts (rounded
up); `remove_liquidity` refuses to drain the final LP share
(`contracts/amm/src/lib.rs:492-585`). LP balances are persistent per-holder entries with
their own TTL (§12), plus permissionless `bump_lp_ttl`.

**5.8 TWAP: useful for display, not yet collateral-grade.** Every trade folds
the observed ln-implied-rate into an EWMA with weight `elapsed/window` (mainnet
window: 1800 s). After an idle gap ≥ one full window, the TWAP **snaps to the
new observation and re-enters warm-up** (`contracts/amm/src/lib.rs:1121-1147`). Two
constraints define what the v1 TWAP is suitable for, both addressed in grant
scope:

- **The warm-up flag expires on the clock, not on evidence.** After a snap,
  `twap_warming_up()` turns false once 30 minutes pass even if _no further
  trade occurred_, so on an idle pool the flag alone does not establish that
  the TWAP reflects sustained trading. Collateral-grade consumption therefore
  layers freshness, minimum-observation coverage, and liquidity floors on top
  of the boolean (§11) rather than relying on it alone.
- **The flag is consumed by the yield-choice helper, not yet by every page.**
  The trade and pool pages currently render implied APY without the warm-up
  qualifier (`findings.md` M2, observed on mainnet in the 2026-07-11 usage
  log). Display-only: swaps price off live reserves, so no funds are at risk.
  The analytics deliverable renders warm-up states explicitly, and extending
  the same treatment to the trade and pool pages is the M2 item.

Context: the Feb 2026 YieldBlox incident on Stellar was an oracle
manipulation. Native TWAP is the right substrate for the SEP-40 oracle in
Part II, but only with the §11 guards layered on.

### 6. The YT flash routes (single liquidity book)

The pool holds only PT and SY, yet quotes YT bidirectionally: YT trades are
composed _atomically through the tokenizer_ inside one transaction. One seeded
pool therefore serves all three markets, instead of fragmenting liquidity
across PT/SY, YT/SY, and PT/YT books.

**Buy YT (`swap_sy_for_yt`, `contracts/amm/src/lib.rs:397-448`):**

```mermaid
sequenceDiagram
    actor B as Buyer
    participant A as AMM pool
    participant T as Tokenizer
    participant S as SY token
    participant Y as YT token

    B->>A: swap_sy_for_yt(sy_in, min_yt_out)
    A->>S: exchange_rate() (same source tokenizer uses)
    A->>A: binary-search yt_out#59; curve books PT-in trade
    A->>S: pull buyer's sy_in
    Note over A,T: authorize_as_current_contract:<br/>tokenizer.split(amm, shares) + sy.transfer(amm→tokenizer)
    A->>T: split(amm, ceil(yt_out·WAD/rate))
    T->>S: pull shares into escrow
    T-->>A: mint PT + YT to pool
    A->>Y: transfer yt_out to buyer
    Note over A: PT stays in pool (the curve bought it)#59;<br/>over-minted dust pair stays pool-side
```

**Sell YT (`swap_yt_for_sy`, `contracts/amm/src/lib.rs:450-490`):** symmetric: the pool
books a PT-out trade, pulls the seller's YT, pre-authorizes
`tokenizer.recombine(amm, yt_in, yt_in)` plus the PT/YT burns it performs on
pool balances, recombines pool PT + seller YT into SY, pays the seller
`sy_value − sy_cost`, keeps the spread.

**The rounding covenant.** Shares into a split are rounded **up**
(`ceil(face·WAD/rate)`) so the tokenizer's floored mint always covers the
quoted amount; shares out of a recombine are budgeted **down**
(`floor(face·WAD/rate)`) mirroring the tokenizer's own floor. Up to one face
unit of matched PT+YT dust per buy stays in pool custody: the trader never
receives it, so rounding cannot be farmed against LPs; if the recombine
delivers less than budget the escrow is genuinely short and the swap **fails
closed** rather than paying the seller from LP funds
(`contracts/amm/src/lib.rs:426-428,478-485`). Accepted v1 posture, bounded by
integration tests (`ARCHITECTURE.md` §4.3).

**Why flash composition is safe here:** Soroban gives transaction-level
atomicity (no separate flash-loan primitive to secure) and prohibits
re-entrancy, and the pre-authorized sub-invocation list (§11) means the
tokenizer can do _exactly_ the enumerated operations on pool balances and
nothing else.

---

## Part II: What this grant builds

Numbering continues; everything below is new scope. The deliverable-to-tranche
mapping and budgets live in the SCF form; this part is the _how_.

### 7. Market factory, registry, and the strategy seam

**The trigger for an on-chain registry.** `MULTI_STRATEGY.md` (decision 5)
deliberately deferred an on-chain registry "until there is a concrete
permissionless-discovery requirement." The grant scope _is_ that requirement:
with N concurrent maturities, the SDK, the analytics indexer, the keeper, and
the PT oracle all need one authoritative, on-chain enumeration of live markets;
a reviewed-manifest flow cannot serve contracts. The manifest pipeline
(`deployments/markets/<network>/<id>.toml`) remains as the human-audited
provenance layer; the registry is its on-chain projection.

**Registry (new contract).** Stores one record per market:

```
MarketRecord {
  market_id: u32,
  sy: Address, tokenizer: Address, pt: Address, yt: Address, amm: Address,
  adapter_kind: Symbol,       // "blend" | "defindex"
  underlying: Address,
  maturity: u64,
  status: MarketStatus,       // Announced | Live | Matured | Retired
}
```

Reads are permissionless (`markets()`, `market(id)`, `live_markets()`);
writes are factory-only. Registration is append-only; `status` is the only
mutable field, and it moves monotonically forward. The v1 market is
back-registered at genesis so consumers see one uniform list.

**Factory (new contract).** Holds the uploaded wasm hashes of the five market
contracts and deploys a full series atomically:

```mermaid
flowchart TB
    GOV["Multisig admin"] -->|"create_market(params)"| F["Factory"]
    F -->|"deployer().with_current_contract(salt)"| D1["SY vault v2 + strategy"]
    F --> D2["Tokenizer"]
    F --> D3["PT token"]
    F --> D4["YT token"]
    F --> D5["AMM"]
    F -->|"initialize each with cross-wired addresses,\nmaturity, per-term anchor"| D1 & D2 & D3 & D4 & D5
    F -->|"register(record)"| R["Registry"]
    F -.->|"emits MarketCreated"| IDX["Indexer"]
```

Deployment uses Soroban's deployer with a deterministic salt
(`market_id ‖ adapter_kind ‖ maturity`), so addresses are predictable. The
target is creation and initialization in one transaction; whether six
deploys-plus-inits fit Soroban's per-transaction resource limits is an open
implementation question to be measured early in T1, and the fallback is a
two-phase deploy with an atomicity guard: the registry records a market only
after every contract of the series is initialized and cross-checked, so a
partial series can never appear live. Per-term curve parameterization applies
the anchor formula from §5.2: the factory takes a target APY and term,
computes `initial_anchor`, and rejects parameter sets outside the v1
validation bounds (the same `initialize` checks at `contracts/amm/src/lib.rs:150-170`
remain the last line of defense).

**The factory-built AMM is v2 of the curve, not a redeploy of v1's wasm.** It
carries the M6 unit normalization (§5.1): SY reserves valued at the index
inside the curve, trade outputs converted back to shares, per Pendle's
`MarketMathCore`. Gate: the 10,000-case AMM property test re-run with its SY
fixture seeded at non-par rates (R ∈ {1.0, 1.01, 1.05, 1.1}), direct PT↔SY
quote/execution tests at each rate, plus a maturity-convergence test
asserting PT → asset par. This is a hard prerequisite for maturities longer
than the current 30 days.

**The factory-built tokenizer generalizes the junior-yield split.** v1's
`claim_yield` pays `min(owed, surplus)` against a surplus computed from escrow
at call time (§3.3), so a surplus too small to cover every claimant is
allocated in claim order: no yield is lost, and PT seniority holds regardless
of ordering because the ceil-rounded reservation is order-independent. v2 adds
an **aggregate banked-yield ledger**: the tokenizer tracks total outstanding
banked yield, so a constrained surplus divides pro-rata across claimants
rather than by arrival. Same posture as §3.2 (shortfalls are haircuts, not
halts), extended to the junior side. Gate: a property test over randomized
claim orderings asserting that the payout vector is invariant to permutation
of claim order.

**What the factory does _not_ get:** any lever over live markets. Once
initialized, a market is exactly as immutable as v1; the factory admin can
create new markets and advance registry status, nothing else. This preserves
the v1 trust surface while making deployment repeatable.

**SY v2 + the strategy seam.** New markets replace v1's Blend-specific wrapper
(§2) with two contracts: a yield-source-agnostic `sy-vault-v2` and one immutable
strategy instance behind a common ABI (`MULTI_STRATEGY.md` decisions 1–4). The
`YieldStrategy` surface is deliberately small: two identity reads
(`underlying`, `vault`), two valuation reads (`total_assets`, `max_withdraw`),
two value-moving calls (`deposit` and `withdraw`, the latter bounded by
`min_underlying_out`), and a `touch` keepalive, because a balance and a
liquidity bound are all the SY vault needs a yield source to express. This
seam makes a second yield source an adapter rather than a fork of the vault.

**Decision: the ABI returns measured deltas, never requested amounts.**
`deposit` and `withdraw` report the actual change in assets, and both accept
calls only from the SY vault fixed at initialization. This promotes §2.2's
credited-delta rule from a Blend implementation detail to the seam's contract:
every future adapter inherits it instead of re-deriving it, so an upstream
that floors in its own favor can never mint SY the position does not back.

**Decision: `max_withdraw` is separate from `total_assets`.** v1 needed no such
split (a plain-supply Blend position is realizable up to pool liquidity), but a
vault holding illiquid legs mid-rebalance can value assets it cannot presently
pay out. Collapsing the two would let a market quote a redemption it cannot
honor; keeping them apart makes the gap visible to the SDK, the keeper, and the
deposit gate before a user commits.

**The vault's rate stays derived, never set.** SY v2 keeps §2.1's discipline
with the Blend-specific term abstracted away:

```
exchange_rate = strategy.total_assets() * WAD / total_sy_supply
```

Deposits price against pre-deposit assets and the measured balance change, and
mint no fewer than the caller's `min_sy_out`. Withdrawals burn SY before the
strategy call, verify the underlying actually delivered to the vault, and
enforce `min_underlying_out`: a failed check reverts the entire transaction
rather than settling a short delivery. There is still no rate setter anywhere,
so the `#9 Insolvent` root cause (§2.1) cannot re-enter through a new adapter.

**Everything above SY is unchanged.** The tokenizer and AMM never learn whether
a market is Blend- or DeFindex-backed; they call SY. That is precisely why
§3.2–3.3's seniority and shortfall machinery is adapter-agnostic
by construction, and why a new yield source needs no new settlement logic.

**Bindings are immutable, custody is isolated.** The strategy address, the
underlying, and the upstream protocol addresses are fixed at initialization
(decision 2): a new strategy means a new market, never a swap under live
depositors. Each strategy instance owns only its own market's external
position, so one upstream failure cannot reach another market's funds
(decision 4). No dynamic cross-strategy allocator is in scope: that needs
allocation governance, loss accounting, and withdrawal ordering, and is a later
product (decision 6).

**`strategy-blend` is an extraction, not a rewrite.** It carries v1's proven
custody path behind the seam: plain supply only (§2.5), a config-pinned pool and
validated reserve index, managed assets as idle underlying plus the bToken
position at Blend's live `b_rate` (§2.1), argument-pinned authorization trees
with balance-change verification, and reserve-index recovery constrained to
another slot for the _same_ underlying (§2.4). `touch` exists so valuation,
deposit, and withdrawal each renew the upstream persistent entry (§15). Gate on
first use: equivalence tests against the live v1 wrapper over identical Blend
state (rate growth, withdrawal liquidity, reserve reindexing, decimals, and
rounding boundaries). The same wasm then serves additional reviewed Blend pools
and reserve assets as new strategy instances.

The v1 market itself is **not migrated**: it runs unchanged to its 2026-08-09
maturity, any further market on the v1 wasm stays inside the term bound in
§5.1, and every v2 market deploys at new addresses.

### 8. Router: one-transaction fixed rate, and rollover

Today "lock a fixed rate" is two to three separate user transactions
(deposit then swap SY→PT; or deposit, split, sell YT), and exiting at maturity
is another multi-step flow. The router collapses entry and exit into single
transactions:

- **Zap to PT (fixed rate):** `USDC → deposit → swap_sy_for_pt → PT to user`
- **Zap to YT (yield exposure):** `USDC → deposit → swap_sy_for_yt → YT to user`
- **Exit / at maturity:** `redeem_at_maturity` (or `recombine`) `→ SY redeem →
USDC to user`
- **Rollover:** exit market N and enter market N+1 in one transaction, going
  through the underlying (each market has its own SY, so USDC is the bridge
  asset).

```mermaid
sequenceDiagram
    actor U as User
    participant R as Router
    participant S1 as Market N (matured)
    participant S2 as Market N+1 (live)

    U->>R: rollover(n, n_plus_1, pt_amount, min_pt_out)
    Note over U,R: user authorizes one USDC/PT movement to router#59;<br/>router acts as holder for the intermediate legs
    R->>S1: redeem_at_maturity → SY_N → redeem → USDC
    R->>S2: deposit USDC → SY_N+1 → swap_sy_for_pt
    R->>U: PT_N+1 (>= min_pt_out or revert)
```

**Auth pattern (proposed default).** The router follows the AMM's own
custody-hop pattern: the user authorizes a single transfer of the input asset
to the router; the router then acts as `from` for every intermediate leg,
pre-authorizing each sub-invocation with `authorize_as_current_contract`
exactly as `flash_split`/`flash_recombine` do (§11). The alternative (the user
signing the full sub-invocation tree) makes wallet prompts unreadable and
couples the client to router internals. The custody hop is transient (one
transaction, atomic revert), and the router holds no balances between
transactions. This stands unless we decide to require full user-signed trees.

**Slippage bounds on every leg.** The router threads a `min_out` through each
step, and, per the known findings item, adds `min_sy_out` to `recombine` on
the new tokenizer wasm, closing the one entrypoint v1 shipped without a bound
(deliberately, since nothing composed on it then; the router is exactly the
composer that makes it necessary, `ARCHITECTURE.md` §3).

**Rollover calendar constraint.** A mainnet rollover is only provable inside
the grant window if series N matures before the Tranche 3 date. The term
ladder (§13) must schedule the first grant-built series short-dated enough,
otherwise the acceptance criterion falls back to
testnet-proven rollover plus mainnet router deployment, as stated in the form.

### 9. DeFindex adapter: the second yield source

A new strategy contract (`strategy-defindex`) implements the §7 `YieldStrategy`
ABI over **one named, curated, single-strategy DeFindex USDC vault**. The seam
is the whole point: this section is an adapter, and nothing above SY changes to
accommodate it.

**What we are integrating against.** DeFindex is PaltaLabs' tokenized-vault
layer on Soroban, live on mainnet, and SDF's own composability writeup positions
it as the abstraction layer wallets and fintechs use to reach Blend and other
strategies. Vaults are deployed through a factory, so "a DeFindex vault" is an
instance rather than a single protocol address. The contracts now live at
`github.com/defindex-io/stellar-contracts`, split out of the
`paltalabs/defindex` monorepo, which was archived on 2026-07-01. OtterSec
audited the monorepo's factory, vault, and strategies programs at commit
`cde2493` (engagement 2025-02-07 to 2025-03-10, 16 findings including a
critical precision-loss issue in the bRate calculation, exactly the
upstream-accounting risk class the seam's measured-delta rule exists to
contain); confirming what that audit still covers after the split is part of
adapter diligence, not an assumption we make.

**We pin the DeFindex ABI; we do not build against SEP-56 yet.** Stellar has a
[Tokenized Vault Standard](https://github.com/stellar/stellar-protocol/blob/master/ecosystem/sep-0056.md)
that would be the natural target, but as of 2026-08 it is **Draft, v0.1.2**, and
the deployed DeFindex vault implements none of its surface: no `query_asset`, no
`convert_to_assets`, no `preview_*`, no `max_withdraw`, no `redeem`. The live
interface is vector-based
(`deposit(amounts_desired, amounts_min, from, invest)`,
`withdraw(withdraw_shares, min_amounts_out, from)`) with valuation through
`get_asset_amounts_per_shares` and `fetch_total_managed_funds`. So
`strategy-defindex` pins a specific DeFindex ABI version behind our own
`YieldStrategy` seam (§7), which is where the impedance mismatch gets absorbed.
The deployed vault also exposes no `max_withdraw` equivalent, so
realizable-liquidity reporting has to be derived rather than read, and that
derivation is a named risk in §16. If SEP-56 stabilizes and DeFindex adopts it,
the seam is where we would switch, with no change above SY.

**Yield-source correlation, stated plainly.** DeFindex's documented USDC
strategies are Blend Autocompound over the Fixed and Etherfuse pools, both of
which route to Blend. Non-Blend strategy implementations exist in the repo
(Soroswap, XYcloans, fixed-APR, hodl), but they are not the documented USDC
path. A DeFindex-backed market is therefore a **second protocol integration and
a second vault-accounting surface, not an independent underlying yield source**,
unless the selected vault runs a non-Blend strategy. We would rather state that
than let a reviewer discover it. The integration still earns its place: it
proves the strategy seam against a second, structurally different custody
interface, and DeFindex's vault depositors are a distinct user population.

- `deposit`: transfer the underlying into the vault via its deposit entrypoint
  and receive vault shares; return the measured increase in managed assets
  (same balance-delta discipline as Blend custody, §2.2).
- `total_assets`: the strategy's vault-share balance valued through the vault's
  own on-chain share accounting, the same derived-not-admin-set rate model as
  `b_rate` (§2.1). **Unclaimed or unsold reward tokens are excluded.** Counting
  them would price SY off assets the vault cannot presently redeem, and would
  move the exchange rate on a claim's _timing_ rather than on accrual, the same
  class of timing-driven value transfer the maturity freeze exists to kill (§3.4).
- `withdraw`: burn exactly the vault shares required, pass DeFindex's own
  minimum-out through, verify the underlying actually delivered to the SY
  vault, and respect `min_underlying_out`.
- `max_withdraw`: realizable underlying liquidity, honestly distinct from
  `total_assets` (DeFindex strategies may hold illiquid legs mid-rebalance).

**Why one _named_ vault, not "any DeFindex vault":** DeFindex vaults carry
configurable roles (vault manager, rebalance manager, emergency manager, fee
receiver), upgradeable strategies, and per-vault fee schedules. Those are
per-vault trust decisions, not interface details, so the adapter pins one
vault whose role-holders, fee schedule, strategy composition, and withdrawal
behavior are documented and tested, and each additional vault is a new
strategy instance through the same audited seam (exactly the
one-strategy-per-market rule). The DeFindex integration inherits every
tokenizer protection automatically: if the vault's share price regresses, PT
stays senior and the shortfall prices pro-rata; that machinery (§3.2–3.3) is
adapter-agnostic by construction.

**Single-asset vaults only in v1.** DeFindex supports multi-asset vaults; the
adapter deliberately excludes them so SY has one unambiguous unit of account. A
basket-backed SY would make `exchange_rate` a _valuation_ rather than a
reading, and PT's "1 PT is a claim on 1 unit of USDC at maturity" invariant
(§3.1) would inherit that valuation's error bars. Multi-asset support is a
later product decision, not a parameter.

**On-chain state is the only source of truth.** DeFindex exposes deposit,
withdrawal, balance, rebalance, rescue, and pause operations as Soroban
contracts, and also an off-chain API. Every value-moving path and every
valuation reads the contracts; an API response is never treated as protocol
accounting. It may inform monitoring and UI, nothing that moves funds.

**Fail-closed gates apply to deposits, not to claims.** A paused strategy, a
stale valuation, an unexpected asset count, or withdrawal liquidity below the
market's configured floor blocks _new deposits_ and raises a keeper alert
(§10). The asymmetry is deliberate and follows §3.2: gating the redemption and
claim paths is exactly what turned sub-stroop rounding dust into a frozen
market in v1, so shortfalls stay priced pro-rata and it is the entrance that
closes. The vault's role-holders, fee schedule, strategy allocation, and
upgrade policy are recorded in the market manifest (§13) as a disclosure
obligation; pause state and realizable liquidity are read on-chain at runtime
by the gate above.

**Which vault.** Because DeFindex deploys vaults through a factory, the target
is selected from its deployed set rather than being a protocol-level constant.
Selection criteria: single- or conservative-strategy USDC vault;
Blend-underlying strategies acceptable, with the risk correlation against market
family A disclosed rather than treated as a blocker; named role-holders across
the vault manager, rebalance manager, emergency manager, and fee receiver
slots; and withdrawal liquidity adequate for the market size. We name the vault
and record its role, fee, and upgrade posture in the market manifest before the
T2 deliverable is scoped, in coordination with PaltaLabs. The choice does not
reach the strategy ABI: it is a trust and liquidity decision behind a seam that
is specified and tested either way.

### 10. Keeper automation

The duties that are standing human obligations today
(`docs/deploy/PROVENANCE.md`): pre-maturity `observe_rate`, post-maturity
`freeze_maturity_rate`, and TTL keepalive (`bump_ttl`, `bump_lp_ttl`, and the
strategy `touch`). All are **already permissionless by design** (§3.4), so the
keeper is a liveness service, not a trusted party: anyone can run a second one.
Implementation: a scheduled service driving the SDK against
`registry.live_markets()`, with per-market schedules derived from maturity
(observation cadence tightens near maturity; freeze fires immediately after),
Discord alerting on missed duties, and a public runbook. The registry lets one
keeper scale to N markets.

### 11. SEP-40 PT price oracle adapter

A new, team-owned contract exposing the SEP-40 oracle interface
(`lastprice(asset) → PriceData{price, timestamp}`, `decimals()`, plus the
standard metadata) for PT, per registered market.

**Pricing method (proposed default).** Discount PT off the pool TWAP, not the
spot curve. Units matter here, and the oracle depends on the unit-normalized
AMM v2 (§7): its TWAP'd implied rate is asset-denominated, unlike v1's
share-denominated one (M6).

```
pt_price_underlying = 1 / exp(twap_ln_implied_rate · τ / YEAR)   (PT in underlying units)
pt_price_sy_shares  = pt_price_underlying · WAD / sy_exchange_rate (divide by R for shares)
USD quotation       = pt_price_underlying × the USDC/USD reference (the Reflector
                      depeg feed below); underlying ≈ USD only while the peg holds
```

At and after maturity the answer pins to what redemption _actually pays_,
including the pro-rata shortfall haircut: PT = 1 underlying only while the
escrow covers PT supply at the frozen rate; under a shortfall the oracle
quotes `min(1, escrow_value/pt_supply)` per PT, where `escrow_value` is the
escrow valued in _underlying_ (`escrow_shares · rate / WAD`), not raw shares:
reading it as shares misprices by a factor of the SY rate.
`contracts/tokenizer/src/lib.rs:317-337` is the payout it must mirror.

**Collateral-grade guards: the boolean is not enough (§5.8).** The oracle
returns no `PriceData` unless _all_ of: (a) not warming up; (b) **freshness**:
the AMM's `last_observation` is younger than a configured max age; (c)
**coverage**: a minimum number of distinct observations inside the current
window (AMM v2 tracks an observation counter; v1 does not, another reason the
oracle targets factory-built markets); (d) **liquidity floor**: pool reserves
above a configured minimum, so a dust pool cannot price collateral. A lending
market must see "no price," never a confident wrong one.

Alternatives considered: a raw spot curve read is manipulable in one trade,
so it's rejected; an external median with Reflector feeds adds a dependency
the consumer can layer on themselves instead. TWAP-discounting with the four
guards stands unless we specify a composite.

What we control ends at the SEP-40 surface: a **separate consumer test
contract we deploy** proves third-party readability on mainnet. Reflector
publication of this feed and any lending market listing PT as a reserve are
downstream third-party steps (pursued, not grant acceptance criteria).
Reflector price feeds _are_ consumed on our side, strictly as USDC
depeg/staleness monitoring on the underlying, since Reflector does not expose
Blend bToken or DeFindex share rates.

### 12. Event schema and indexer

v1 emits exactly one event type (`ReserveMigrated`, §2.4): sufficient for an
immutable single market, but no basis for analytics. Every factory-built
contract emits a structured event schema:

| Contract         | Events (the emitting contract address identifies the market; the indexer resolves address → market_id through the registry, since events themselves carry no market_id field)                   |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| SY vault v2      | `Deposited{from, assets, shares}`, `Redeemed{from, shares, assets}`                                                                                                                              |
| Tokenizer        | `Split{from, sy_in, face}`, `Recombined{from, face, sy_out}`, `RedeemedAtMaturity{from, face, sy_out}`, `YieldClaimed{holder, paid, still_banked}`, `RateObserved{rate}`, `MaturityFrozen{rate}` |
| AMM              | `Swapped{from, route, amount_in, amount_out, ln_implied_rate}`, `LiquidityAdded{from, pt, sy, lp}`, `LiquidityRemoved{...}`                                                                      |
| Factory/Registry | `MarketCreated{record}`, `StatusChanged{market_id, status}`                                                                                                                                      |

```mermaid
flowchart LR
    C["Factory-built contracts\n(emit events)"] -->|"RPC getEvents"| IX["Indexer\n(Postgres + API)"]
    IX --> AN["Analytics UI:\nimplied vs realized APY, TVL,\npool composition, positions"]
    IX --> KP["Keeper scheduling\n+ missed-duty alerts"]
    RF["Reflector USDC feed"] -->|"depeg / staleness check"| IX
    RG["Registry"] -->|"market enumeration"| IX
```

History accrues from each contract's deployment forward: there is no
pre-deployment history to backfill, and the v1 market's activity remains
reconstructible only from transaction metas, which is out of scope. The
"implied vs realized APY" chart (the fixed-vs-floating decision itself) comes
from `Swapped.ln_implied_rate` against the SY rate series in `RateObserved`.

### 13. Deployment topology and operations

**Pipeline (unchanged discipline, now factory-shaped):** clean tagged commit →
reproducible build → wasm hashes uploaded → factory deploy → read-back
verification of on-chain code hashes → manifest recorded in
`deployments/markets/`, the same provenance flow that produced
`deployments/mainnet.toml` for v1.

**Admin custody:** the factory/registry admin and every new market's admin
slot is a **multisig from initialization**. The v1 contracts have no admin
transfer entrypoint: admin auth appears at exactly three sites in `sy-wrapper`
and nowhere else in the system: `initialize_blend`
(`contracts/sy-wrapper/src/lib.rs:110`, one-shot, guarded by `AlreadyInitialized`),
`set_exchange_rate` (`:145`, inert under Blend custody per §2.1), and
`migrate_reserve_index` (`:184`, the one live lever, §2.4). So v1 remains
single-key with that one constrained lever until it retires at maturity;
hardening lands where it can, on everything new. Multisig composition is
still open: 2-of-3 with both founders plus one cold key is the conventional
shape, with signers and threshold to be fixed before the factory deploys.

**TTL under long maturities.** The 30/120-day bump policy (§15 below) covers
markets up to ~120 days between touches; a 6–12-month market adds scheduled
`ExtendFootprintTTLOp` renewals to the keeper's duty roster, plus the
strategy-level `touch` rule for upstream position entries
(`MULTI_STRATEGY.md` §TTL).

**Term ladder and first-series maturity (open).** The form's T3 rollover
criterion needs the first grant-built mainnet series to mature before the
tranche date (§8). The working proposal is to launch series at 14 and 45 days
on mainnet deploy so the 14-day series yields an in-window rollover, then
settle into a 30/90-day steady-state ladder; final terms and the target APYs
that seed each anchor are not yet fixed.

**Liquidity seeding (open).** Who seeds each mainnet market and at what size
(founder capital and/or a named partner LP) is not yet fixed; seeding is not
SCF-funded, and the form needs a liquidity note carrying the answer before
submission. This is also the demand-evidence item: a partner LP commitment
here is worth more than any wording change.

---

## Part III: Cross-cutting

### 14. Authorization trees

Soroban's auth model is capability-shaped: a contract pre-authorizes the exact
sub-invocations (contract, function, args) a callee may perform with its
authority, via `authorize_as_current_contract`. The complete privileged-call
matrix:

| Caller → Callee                                         | Entrypoint                             | Gate                                                                                                                                            |
| ------------------------------------------------------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Tokenizer → PT/YT                                       | `mint`                                 | `config.tokenizer.require_auth()`; address fixed at init                                                                                        |
| Tokenizer → YT                                          | `settle`, `consume`, `burn_settled`    | same                                                                                                                                            |
| AMM → Tokenizer                                         | `split`, `recombine` (flash routes)    | pool authorizes itself as `from`; pre-authorizes the SY pull / PT+YT burns the tokenizer performs on pool balances (`contracts/amm/src/lib.rs:1076-1119`) |
| YT → Tokenizer                                          | `observe_rate`, `freeze_maturity_rate` | permissionless (deliberately)                                                                                                                   |
| SY wrapper → Blend                                      | `submit`                               | wrapper is direct invoker; supply pre-authorizes the nested USDC transfer (`contracts/sy-wrapper/src/lib.rs:739-788`)                                     |
| Admin → SY wrapper                                      | `migrate_reserve_index`                | admin auth + three-way reserve re-derivation                                                                                                    |
| **New:** Multisig → Factory                             | `create_market`, status moves          | multisig auth                                                                                                                                   |
| **New:** SY vault v2 → Strategy                         | `deposit`, `withdraw`                  | strategy gates on the vault address fixed at init; vault pre-authorizes the underlying-transfer leg; returns are measured deltas (§7)           |
| **New:** Strategy → Blend pool / DeFindex vault         | supply, withdraw                       | strategy is the direct invoker; argument-pinned sub-invocation trees, balance change verified (§7, §9)                                          |
| **New:** Router → SY/Tokenizer/AMM                      | zap/rollover legs                      | custody-hop + `authorize_as_current_contract` per leg (§8)                                                                                      |
| **New:** anyone → Oracle, Registry reads, Keeper duties, strategy `touch` | n/a                    | permissionless                                                                                                                                  |

Everything else (transfers, approvals, holder burns, deposits, swaps) is
holder-authorized SEP-41 surface. There are no other privileged paths.

### 15. Storage and TTL model

| Class      | Entries                                                                                           | Policy                                                                                                                                                                                                                    |
| ---------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Instance   | each contract's `Config` + small state (AMM `State`, tokenizer rate observations, total supplies) | bump to 120 days when within 30 (`extend_ttl` on every touch)                                                                                                                                                             |
| Persistent | token balances, YT `Checkpoint`/`AccruedYield`, SY `Principal`, AMM `LpBalance`                   | per-entry 30/120-day bumps on write; permissionless `bump_lp_ttl`; on lapse Soroban _archives_ (never deletes) and `RestoreFootprintOp` recovers at the transaction layer                                                 |
| Temporary  | token allowances                                                                                  | TTL explicitly extended to the allowance's own `expiration_ledger` at write (`contracts/yt-token/src/lib.rs:599-629` and equivalents in PT/SY); without this, allowances would archive at the network minimum long before expiring |

**Why per-holder persistent entries (not instance maps):** instance storage is
one entry with a size cap read on every invocation; holder-keyed persistent
entries scale in number of holders and carry their own TTLs. This is the same
reasoning as `contracts/amm/src/lib.rs:646-649`.

**Upstream entries are not ours to bump.** A strategy's position inside a Blend
pool or a DeFindex vault is _that_ protocol's persistent entry, renewable only
by touching it. `touch` exists for exactly this (§7): it is permissionless, and
valuation, deposit, and withdrawal each renew the entry as a side effect, so an
actively traded market keeps itself alive and only an idle one depends on the
keeper (§10). Deployment scripts read current network TTL settings and reject a
market whose maturity plus redemption window cannot be covered by the configured
renewal policy.

### 16. Threat model summary

| Threat                                      | Design answer                                                                                                                                                                                                                                      |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Oracle/price manipulation (YieldBlox-class) | No external oracle in AMM pricing; SY rate derived from positions. The SEP-40 adapter additionally requires warm-up expiry, fresh observations, minimum in-window coverage, and a liquidity floor (§5.8, §11)                                      |
| Admin rug / key compromise                  | No upgrade, pause, fee, or rate levers exist; the single admin call can only re-point at the same asset (§2.4); new-market admin is multisig                                                                                                       |
| Rate deflation via deposit rounding         | Mint on measured AUM delta (§2.2)                                                                                                                                                                                                                  |
| Flash-route rounding farming                | Ceil-in/floor-out covenant; dust stays pool-side; fail-closed on short recombine (§6)                                                                                                                                                              |
| Escrow shortfall races                      | Priced pro-rata, PT senior with ceil reservation; no first-redeemer advantage (§3.2–3.3); v1 allocates a constrained junior surplus in claim order with no yield lost and PT unaffected, generalized to pro-rata by the factory-built tokenizer's aggregate banked-yield ledger (§7)                                             |
| Curve unit deviation (M6)                   | v1: share-space curve creates an (R−1) gap near maturity; the live pool is short and small, but exact impact requires on-chain rate observations. Factory AMM v2 normalizes units per Pendle with non-par-rate economic tests as a gate (§5.1, §7) |
| Maturity-timing value transfer              | Last-observed-rate freeze machine; permissionless pokes; unobserved tail deterministically favors the senior side (§3.4)                                                                                                                           |
| Re-entrancy                                 | Prohibited by Soroban; the design leans on it (rate hand-down discipline, §4.3)                                                                                                                                                                    |
| Blend/DeFindex reconfiguration              | Fail-closed index verification on every read; constrained migration; per-market strategy isolation (§2.4, §9)                                                                                                                                      |
| Strategy swapped under live depositors      | Strategy address, underlying, and upstream addresses immutable after init; a new yield source is a new market, never a rebinding (§7)                                                                                                              |
| Adapter over-valuation (rewards, illiquid legs) | `total_assets` excludes unclaimed and unsold rewards; `max_withdraw` kept separate from `total_assets`; deposits gate on pause, staleness, asset count, and a liquidity floor (§7, §9)                                                         |
| Realizable liquidity derived, not read           | The deployed DeFindex vault exposes no `max_withdraw`, so `strategy-defindex` derives that bound from vault accounting rather than reading it, and a derivation can be wrong in a way a direct read cannot. It therefore feeds only the deposit gate, never a redemption or claim path (§3.2, §9); the conformance battery asserts `max_withdraw` never exceeds realizable liquidity (§17), and the pinned ABI version is recorded in the market manifest (§13) |
| Upstream API treated as accounting          | Every valuation and value-moving path reads Soroban contract state; API responses inform monitoring and UI only (§9)                                                                                                                               |
| State archival                              | TTL policy + keeper + documented restore path (§15)                                                                                                                                                                                                |
| Wasm/float nondeterminism                   | No-float CI guard; integer-only transcendentals (§5.3)                                                                                                                                                                                             |

### 17. Testing and verification posture

Carried from v1 and extended per deliverable: the 10,000-case economics
property test (PT+YT conservation, escrow coverage, seniority under random
op sequences), per-contract unit suites, integration suites that reconcile
balances against the token contracts (the same suite gates the DeFindex
adapter as gated Blend), the no-float CI guard, persona-based test epochs
(findings 1–14 closed pre-launch), and on-chain wasm-hash verification at
every deploy. The factory adds an equivalence gate: a factory-deployed Blend
market must pass the identical integration suite as the hand-deployed v1
before any mainnet use. The AMM v2 additionally reruns the 10,000-case AMM
property suite at non-par SY rates and adds direct PT↔SY quote/execution plus
maturity-convergence assertions (§7); the current rate-1.0 property suite and
non-par flash-route dust tests do not cover M6.

**The strategy seam adds a conformance battery.** One suite runs against _every_
`YieldStrategy` implementation: measured-delta returns under an upstream that
floors in its own favor, `min_underlying_out` enforcement on withdraw,
`max_withdraw` never exceeding realizable liquidity, vault-only authorization on
`deposit`/`withdraw`, and immutability of the strategy binding. A third adapter
is then gated by the same battery that gated the second. On top of it,
`strategy-blend` carries a v1/v2 equivalence gate over identical Blend state
(rate growth, withdrawal liquidity, reserve reindexing, decimals, and rounding
boundaries, §7), and `strategy-defindex` adds paused-vault, stale-valuation,
and short-liquidity drills asserting that deposits close while redemption stays
priced pro-rata (§9). Short-maturity testnet drills exercise each new adapter
through observation, freeze, YT settlement, PT redemption, and TTL renewal
before any mainnet market uses it.

### 18. Settled scope and open parameters

Settled by the form's own deliverables:

- On-chain registry (§7): confirmed as the manifest pipeline's on-chain
  projection; `MULTI_STRATEGY.md` decision 5 said "when a concrete requirement
  exists," and N-market operation is that requirement. Registry + factory is
  the form's D1.
- Multisig admin exists (§13): the form's D3 completion criterion is "multisig
  admin live on mainnet."

Open, with proposed defaults recorded inline:

1. Named DeFindex vault (§9): criteria listed. The adapter pins a DeFindex ABI
   version behind the §7 strategy seam rather than SEP-56, which is still
   Draft v0.1.2 and unimplemented by the deployed vault. The specific vault is
   a trust and liquidity choice behind that seam, settled with PaltaLabs
   before T2 opens, including whether we integrate an existing partner vault
   or a dedicated one.
2. PT oracle pricing method (§11). Proposed: TWAP-discounting with the four
   guards.
3. Term ladder + first mainnet series maturity (§13). Proposed: 14/45-day
   launch pair, then 30/90 steady state; constrains the T3 rollover proof.
4. Liquidity seeding source and size per market (§13); the form needs a
   liquidity note carrying the answer.
5. Multisig signers and threshold (§13). Proposed: conventional 2-of-3.
6. Router auth pattern (§8). Proposed: AMM-style custody hop.

---

_Every Part-I claim traces to contract source in `sidereal-tech/contracts` at
commit `c254635` (file:line cited inline, paths relative to the repository
root). That repository was extracted from the Sidereal monorepo on 2026-07-13,
which rewrote commit hashes; `c254635` is the extracted counterpart of monorepo
commit `67151f8`, and the two trees are identical. References to
`deployments/mainnet.toml`, `docs/deploy/`, and `docs/plans/` track the default
branch rather than that commit: `MAINNET_PARAMETERS.md` and `MULTI_STRATEGY.md`
both postdate it. Part II follows `docs/plans/MULTI_STRATEGY.md` where it
decides, and says so where it departs (§7). Diagrams are Mermaid and render on
GitHub._
