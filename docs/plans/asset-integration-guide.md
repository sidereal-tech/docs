# Adding a stablecoin or RWA to Sidereal

How to take a token that already exists on Stellar and turn it into a Sidereal
market. Written as a checklist: work through the steps in order, and stop at
the first one that fails.

The architecture this builds on is in
[`scf45-architecture.md`](./scf45-architecture.md); section numbers below refer
to it.

---

## The question that decides everything

Sidereal pays YT holders out of a pile of tokens **getting bigger**. Deposit
100 USDC into Blend, come back later, the position is worth 103. That extra 3
is the yield, and it is the only thing YT is a claim on.

The rate comes from one line (§2.1, and §7 for v2):

```
exchange_rate = strategy.total_assets() * WAD / total_sy_supply
```

`total_assets()` is counted **in the underlying token**, not in dollars. So if
the strategy holds 100 USDY today and 100 USDY next month, the rate does not
move, no matter what happened to the price of USDY. YT would be worth nothing
and PT would have nothing to price.

Most tokenized treasuries work exactly that way: the token count stays put and
the dollar value climbs. **That is the single most common reason an asset
cannot be dropped straight into Sidereal**, and every path below is really an
answer to it.

There is a tempting shortcut that must be rejected: make `total_assets()` call
a price feed and report dollars. That reintroduces the admin-settable rate that
caused the `#9 Insolvent` incident (§2.1), and puts an external oracle inside
the accounting, which is the failure that the design deliberately keeps out
(§16, oracle manipulation). If an asset only works with a price feed under the
rate, it does not work.

---

## Step 1: can a contract hold the token at all?

Some tokens from regulated issuers are permissioned. Sidereal's contracts count
as holders, so the SY vault, the tokenizer escrow, and the AMM pool each need
to be able to hold the asset in their own right.

Check the two issuer flags:

```sh
curl -s "https://horizon.stellar.org/assets?asset_code=USDY&limit=200" | python3 -c "
import json,sys
recs = json.load(sys.stdin)['_embedded']['records']
def holders(x): return int((x.get('accounts') or {}).get('authorized', 0) or 0)
b = max(recs, key=holders)          # pick the real issuer, not a copycat
print(b['asset_issuer'], b['flags'], b['accounts'], 'contracts:', b.get('num_contracts'))
"
```

Read three things out of that:

- **`auth_required: true`** is a hard stop. The issuer must approve every
  wallet individually, and that includes each of our contracts. This is a
  business conversation with the issuer, not an engineering task. Do not scope
  work against such an asset until the issuer has agreed in writing.
- **`auth_clawback_enabled: true`** is not a stop, but it is a disclosure. The
  issuer can remove tokens from any wallet, including tokens the tokenizer is
  holding as backing for PT. Solvency is priced rather than gated (§3.2), so a
  clawback becomes a pro-rata haircut rather than a frozen market, which is the
  correct behaviour. Record the asset and its clawback authority in the market
  manifest (§13) and add a line to the threat table (§16).
- **`num_contracts`** is a sanity check. It counts contract addresses that have
  ever held the asset. A zero here means nobody has used it in Soroban DeFi
  yet, so expect to be the first to find whatever is broken.

Rank candidate issuers by **holder count**, never by supply. Anyone can mint an
asset with a familiar code, and spam issuers routinely show absurd supplies
with one or two holders.

## Step 2: does it have 7 decimals?

Both the v1 wrapper and the v2 vault fix display decimals at 7
(`contracts/sy-wrapper/src/lib.rs:18`, `contracts/sy-vault-v2/src/lib.rs:35`),
and `strategy-blend` refuses a reserve whose decimals differ, at init
(`contracts/strategy-blend/src/lib.rs:329`).

Classic Stellar assets are all 7 decimals, so this passes for anything issued
the normal way. A Soroban-native token can declare something else. If it does,
this is a small change but it is a change to audited contracts, so treat it as
a new wasm and a fresh test pass rather than a config tweak.

## Step 3: find where the growth comes from

Three paths. Identify which one the asset is on before writing anything.

### Path A: the token count grows on its own

Some tokens pay holders by sending more tokens, so a plain balance grows
without doing anything to it.

**Work required: one small strategy contract.** Implement the `YieldStrategy`
ABI (§7) over a bare token balance:

| Function | Implementation |
| --- | --- |
| `underlying` | the token address, fixed at init |
| `total_assets` | `token.balance(current_contract)` |
| `max_withdraw` | the same balance (it is all liquid) |
| `deposit` | pull the transfer in, return the measured balance change |
| `withdraw` | transfer out, verify delivery, respect `min_underlying_out` |
| `touch` | read the balance, so the entry is renewed (§15) |

This is the cheapest integration Sidereal supports. No lending venue, no
borrow demand, no price feed. Return **measured deltas, never requested
amounts** (§7), because that rule is what stops an upstream that rounds in its
own favour from minting SY the position does not back.

### Path B: the count does not grow, but the token can be lent

This is what the live market already does. Supply the token to a lending pool,
borrowers pay interest, the position grows measured in the token itself.

**Work required: none.** `strategy-blend` already serves "additional reviewed
Blend pools and reserve assets as new strategy instances" (§7). A new market
here is a manifest entry and a factory deploy, not new code.

The gate is not technical. **Interest only exists if somebody actually
borrows.** Before committing to a market, check that the reserve has real
borrow demand: a pool where our asset is supplied but never borrowed produces a
flat rate, so PT trades at par, YT is worthless, and the market is pointless
even though every contract works perfectly.

Also confirm the pool is one we are willing to trust, since custody risk
collapses to that pool's solvency (§2.5).

### Path C: only the price moves

The asset's dollar value rises while the balance stays fixed. Most tokenized
treasuries and money market funds are here.

**There is no direct integration.** Reread the top of this document: the rate
cannot see price. Two ways forward, and one dead end:

1. **Route it through a venue (becomes Path B).** Supply the asset somewhere
   that pays interest in the asset. The yield Sidereal then strips is the
   *lending* rate. The asset's own appreciation flows to whoever redeems PT at
   maturity, since PT is a claim on one unit of the underlying. That is a
   coherent product, a fixed rate stacked on top of a floating one, but be
   honest in the UI that the fixed rate is the lending rate and not the
   treasury rate.
2. **Wrap it in a vault that reports in underlying units (becomes Path A or the
   DeFindex shape, §9).** A share-based vault whose accounting says "your
   shares are worth N tokens" works, because that number grows in token terms.
   This is exactly how the DeFindex adapter values a position: shares valued
   through the vault's own on-chain share accounting (§9). The distinction
   that matters is *underlying units, not dollars*.
3. **Dead end: an oracle under the rate.** Covered above. Do not.

---

## How it actually flows, end to end

The path classification above says which category an asset is in. This section
walks what physically happens, because the fork inside Path C decides which
product ships.

### What happens today with USDC

Four things happen in order, and each is a separate contract:

1. **You deposit 100 USDC.** The SY vault takes it, hands it to its strategy,
   and the strategy supplies it to a Blend pool. Blend gives back an
   interest-bearing position. The vault mints you SY shares representing your
   slice of that position.
2. **Time passes.** Borrowers in the pool pay interest. The vault's position,
   *counted in USDC*, grows from 100 to 103. Your shares are now worth more
   USDC than you put in. Nothing was set by anyone; the vault just reads the
   pool.
3. **You split.** Hand your SY to the tokenizer. It escrows the SY and mints
   two tokens: 100 PT and 100 YT. PT is a claim on 100 USDC at maturity. YT is
   a claim on whatever interest accrues between now and then.
4. **You sell the YT.** Someone pays you today for the right to that future
   interest. You now hold only PT, bought effectively at a discount,
   redeemable for exactly 100 USDC at maturity. That discount is your fixed
   rate. You are done floating.

The thing to hold onto: **the yield existed because the USDC count went up.**
100 became 103.

### The fork with an RWA

Take CETES, a tokenized Mexican treasury bond worth about $1.05 today, rising
as the bond accrues. There are two completely different ways to wire this, and
they produce different products.

#### Option A: make CETES the underlying

1. You deposit 100 CETES. The strategy supplies them to a lending market where
   CETES can be borrowed.
2. Borrowers pay interest **in CETES**. After a month the position is 100.4
   CETES.
3. The vault sees 100 CETES become 100.4 CETES, so the rate moves and there is
   real yield to strip.
4. Split: 100 PT and 100 YT, where **PT is a claim on 100 CETES**, not on
   dollars.
5. At maturity the PT holder redeems 100 CETES. Those 100 CETES are worth more
   dollars than at the start, because the bond kept accruing the whole time.

So what did the PT holder lock? **Only the lending spread.** The bond's own
yield passed straight through to them, still floating. YT owned nothing but the
0.4 CETES of lending interest.

That is a real product, but it is not "fixed rate on treasuries". It is "fixed
rate on the lending spread, floating on treasuries". If the marketing says the
former while the contracts do the latter, that gap will be found.

#### Option B: keep USDC as the underlying, let a vault hold the RWA

This is the one that gives the product people actually want.

1. You deposit 100 **USDC**. The strategy passes it to a vault. The vault buys
   CETES with it and holds them.
2. The vault does its own accounting and reports one number back: **what its
   holdings are worth in USDC.** As the bonds accrue, that number climbs from
   100 to 107 over a year, without anyone borrowing anything.
3. Sidereal reads that single number. As far as the vault contract is
   concerned, the strategy's assets grew from 100 USDC to 107 USDC, exactly
   like a Blend position growing.
4. Split: 100 PT and 100 YT, where **PT is a claim on 100 USDC at maturity.**
5. Sell the YT and you have locked a genuine fixed dollar rate, funded by
   treasury yield.

That is "lock 7% fixed on your dollars, backed by government bonds", which is a
product a fintech or a treasury desk actually wants to buy.

### Why Option B does not violate the rate discipline

The vault has to know what CETES is worth in USDC, which sounds like the price
feed rejected at the top of this document. The distinction is where it sits.

Sidereal never asks a price oracle anything. It calls one function on the vault
and gets back a number denominated in the underlying. That is the same thing
the DeFindex adapter already does: it values a position through the vault's own
on-chain share accounting (§9). The pricing risk lives inside the vault, which
is a per-vault trust decision that is made explicitly, disclosed in the
manifest, and defended against by keeping PT senior so a bad vault price
becomes a shared haircut rather than a frozen market (§3.2).

What must not happen is the oracle sitting *inside the rate function*. That is
what reintroduces a settable rate.

### What this means practically

Neither option needs new Sidereal contracts. Both are a strategy implementing
the same small interface, plus a market deployed by the factory. The tokenizer,
the AMM, PT, YT, the maturity freeze and the seniority rules are all untouched.
That is the point of having built the strategy seam.

What does not exist yet is the vault in Option B. That vault is the actual
dependency, and it is worth being precise about that rather than saying "we
will support RWAs".

Two mechanical details that bite specifically with RWAs. **Getting out is
harder than getting in**: the vault may have to sell bonds to return USDC, so
the amount withdrawable right now can be less than what is owned on paper,
which is exactly why `max_withdraw` is kept separate from `total_assets` (§7).
And **the bond does not care about the maturity date**: it keeps accruing after
the market expires, so the maturity freeze does the same job it already does
for Blend (§3.4).

---

## Step 4: build it

Once the path is known:

- **Path B:** write the market manifest, run the factory, register the market.
  Nothing else.
- **Path A or a new vault type:** write the strategy, then run it through the
  conformance battery that every `YieldStrategy` implementation must pass
  (§17): measured-delta returns against an upstream that rounds in its own
  favour, `min_underlying_out` enforced on withdraw, `max_withdraw` never above
  what is actually realizable, vault-only authorization on `deposit` and
  `withdraw`, and the strategy binding proven immutable.
- **Either way:** a short-maturity testnet drill covering observation, freeze,
  YT settlement, PT redemption and TTL renewal before any mainnet market uses
  it (§17).

Curve parameters are per-term, not per-asset, so the anchor formula and its
bounds carry over unchanged (§5.2). The 45-day term ceiling on the v1 wasm
(§5.1) applies to any market built on it, regardless of which asset it holds.

## Step 5: what goes in the manifest

Record, per market: the asset and its issuer, both issuer flags from Step 1,
the venue and its trust basis, who can pause or reconfigure that venue, and the
fee schedule. Clawback authority in particular is a disclosure obligation, not
a footnote, because it is the one way PT can be short at maturity through no
fault of the protocol.

---

## The current Stellar asset set

Observed from Horizon on 2026-08-10, canonical issuer chosen by holder count.
Re-run the Step 1 command before relying on any row: flags can be changed by
the issuer while `auth_immutable` is unset.

| Asset | Holders | Refused | Approval needed | Clawback | Contracts | Supply | Path |
| --- | --- | --- | --- | --- | --- | --- | --- |
| USDC | 2,322,034 | 0 | no | no | 49,375 | 342,262,532 | B (live today) |
| EURC | 23,586 | 0 | no | no | 74 | 1,042,773 | B |
| PYUSD | 9,337 | 0 | no | **yes** | 49 | 3,431,597 | B |
| USDY (Ondo) | 2,682 | 0 | no | **yes** | 31 | 461,623,475 | C |
| BENJI (Franklin Templeton) | 1,339 | **914** | **yes** | **yes** | **0** | 471,512,003 | blocked at Step 1 |
| MGUSD (MoneyGram) | 1,210 | 0 | no | no | **0** | 88,350,999,999 | B |
| CETES (Etherfuse) | 1,077 | 0 | no | no | 27 | 51,542,831 | C |
| USTRY (Etherfuse) | 826 | 0 | no | no | 29 | 10,427,519 | C |
| YLDS (Figure) | 9 | **234** | **yes** | **yes** | 2 | 25,102,359 | blocked at Step 1 |

Supply is the issuer's own reported authorized balance in asset units, not a
dollar valuation. MGUSD's figure is out of line with the others and has not
been reconciled against MoneyGram's stated circulation, so treat it as
unconfirmed. MGUSD also has zero contract holders, same as BENJI.

The "refused" column counts trustlines created and not authorized. BENJI has
914 and YLDS has 234, so both issuers are running their approval process
actively. Neither is an oversight that will lapse.

**XAUm is unresolved and deliberately absent.** The highest-holder issuer found
carries only 10 holders against a supply of 801,693,900,707 units, which is not
credible for LBMA-backed gold. Either the real issuer is too new to rank by
holders or every candidate found is spam. Resolve it directly with Matrixdock
before use.

Canonical issuers for the rows above, for manifest entries:

```
USDC   GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN
EURC   GDHU6WRG4IEQXM5NZ4BMPKOXHW76MZM4Y2IEMFDVXBSDP6SJY4ITNPP2
PYUSD  GDQE7IXJ4HUHV6RQHIUPRJSEZE4DRS5WY577O2FY6YQ5LVWZ7JZTU2V5
USDY   GAJMPX5NBOG6TQFPQGRABJEEB2YE7RFRLUKJDZAZGAD5GFX4J7TADAZ6
BENJI  GBHNGLLIE3KWGKCHIKMHJ5HVZHYIK7WTBE4QF5PLAKL4CJGSEU7HZIW5
MGUSD  GBX7XCWI3ZLDZ72WHNLDM4P2SFXZQMVQJAN37BWHWGP2DWZ3BW5N5USD
CETES  GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC
USTRY  GCRYUGD5NVARGXT56XEZI5CIFCQETYHAPQQTHO2O3IQZTHDH4LATMYWC
YLDS   GAC7MOPTQLQUM3KC24AW4GHS3RLF72LPEZO54AH7EZ6TSMGRB5SOAVH3
```

CETES and USTRY share one Etherfuse issuer, so a single issuer relationship
covers both. Every row above was picked as the highest-holder issuer for its
code; BENJI's runner-up carries 1,123 holders, so confirm the share class with
Franklin Templeton rather than assuming the top row is the one intended.

**Suggested order.** EURC first: it clears every step, needs no new code and no
permission from anyone, and it turns a single market into a two-currency curve,
which is the cheapest possible demonstration that the factory does what §7
claims. Then Etherfuse's CETES and USTRY, which are clean on both flags, have
real contract usage, already work with Reflector and YieldBlox, and are held in
institutional custody at Anchorage as of June 2026. Both are Path C today, so
they need a venue first.

---

## Venues that could carry Path C

### Lending markets do not solve this, and it is worth knowing why

CETES and USTRY are **already listed in a live Blend pool**: YieldBlox added
both to its V2 pool in June 2026. So the "put the RWA in a lending market" box
is technically already ticked, without any new partner. It still does not
produce usable yield, for two reasons.

**The pool is backing away from them.** In the same June 2026 governance batch,
YieldBlox zeroed the CETES collateral factor, zeroed the CETES liquidation
factor, and zeroed the USTRY collateral factor. That is a pool reducing its RWA
exposure, not building on it.

**Nobody wants to borrow a treasury bill.** For a supplier to earn interest in
CETES, somebody has to borrow CETES and pay for it. The natural demand runs the
other way: holders want to post CETES as collateral and borrow dollars against
it. Every RWA lending product on Stellar is built for that direction, so the
supply rate on the RWA side sits near zero regardless of whose pool it is.

That second point is structural rather than a YieldBlox quirk, and it applies
to any RWA lending venue including the one described below. The other live
options have the same shape: **Legasi** (Lombard credit against tokenized
RWAs), **Alula** (published an RWA-backed borrowing cost guide in June 2026),
and **Untangled's OctoLend** collateral bridge. **OrbitCDP** built exactly the
CETES-as-collateral product and is now inactive.

Blend pools are permissionless, so deploying our own pool with a CETES reserve
is possible. It would not help, because deploying a pool does not create
borrowers.

**Conclusion: do not pursue Path A for tokenized treasuries.** Go to Option B.

### Can a vault mint and redeem CETES at NAV? Not on-chain, on current evidence

Option B is much easier if the vault can deal directly with the issuer at net
asset value rather than trading on an order book. For Etherfuse the answer
appears to be no, at least for a Soroban contract today.

What Etherfuse documents:

- Stablebonds "can be redeemed for fiat at NAV any business day. No lock-ups,
  no gates." Redemption is **to fiat**, on a **business-day** cycle.
- Orders are placed "via API or dashboard", and Etherfuse "source[s] and
  settle[s] through regulated custodians on your behalf".
- "All users onboard directly with Etherfuse to access the primary market at
  net asset value", and primary-market eligibility is **non-U.S. investors
  only**.
- The published SDKs are a TypeScript package and a Rust crate plus an
  arbitration crate. The developer documentation makes no mention of Soroban,
  Stellar, or a mint/redeem contract.

A Soroban contract cannot onboard, cannot pass KYC, cannot wait a business day
inside a transaction, and cannot receive fiat. So the primary market is not
reachable programmatically from a vault. **Plan on the secondary market.**

That is workable. The CETES/USDC order book on Stellar carried roughly 272,000
CETES of bids and 3.8 million of asks when checked on 2026-08-10, which at
about $1.05 is on the order of $285k of bids and $4M of asks. Reflector has
carried CETES and USTRY price feeds since March 2025, so the pricing input for
NAV reporting exists.

Two consequences follow, and both are already handled by the design:

- The vault values at a feed but exits into an order book, so the two can
  diverge. Etherfuse publishes an arbitration crate, which implies the
  secondary price is expected to drift from NAV and be closed by arbitrage.
  This is exactly why `max_withdraw` is kept separate from `total_assets` (§7),
  and the gap must be visible to the deposit gate before a user commits.
- Depth is finite. Market size has to be set against the order book, not
  against the asset's total supply.

**Still worth asking Etherfuse directly**: whether they would run or authorise
an on-chain wrapper that performs primary mint and redeem for a whitelisted
contract. That would remove the slippage and the depth ceiling in one step, and
it is the kind of thing an issuer builds when a named integration asks for it.

### An RWA lending venue in development

The blocker for the interesting assets is a place where they earn interest
denominated in themselves.

**Neko Protocol** (`github.com/Neko-Protocol`) is building exactly this: an RWA
lending market on Soroban with two pools, one taking USTRY, TESOURO, CETES,
USDY, PYUSD and KTB as collateral against USDC and XLM borrowing, and one doing
the reverse so the RWAs themselves are borrowable. A supplier on the second
pool earns interest paid in the RWA, which converts Path C to Path B. They also
have a vault with NAV accounting and a set of DeFindex strategy contracts,
which is the §9 shape.

**Status as of August 2026: testnet only.** Their deployment file is
`docs/testnet-deployments.md`, the asset addresses in it are mock tokens minted
by an `rwa-faucet`, and the DeFindex strategies repo has two commits with no
activity since 2026-04-01. The app and landing repos were updated 2026-07-30,
so the project is alive, but nothing here can be depended on for a dated
deliverable yet.

Treat Neko as a conversation rather than a dependency. Three reasons it is
worth having: it solves the Path C problem directly; it is a candidate answer
to the open DeFindex vault question (§9, still unnamed); and an RWA lending
market is the natural first consumer of the SEP-40 PT feed (§11), which
currently has no named consumer.

Wider context worth tracking: RedStone published a SEP-40 feed for USDY on
2026-08-05 making it collateral-eligible on Stellar lending markets, with nine
assets live under the standard as of 2026-06-04. That is the infrastructure
Path C depends on, and it is arriving now.

---

## Weighing the options

### Path A: supply the RWA to a lending market

**For.** No new Sidereal contracts at all: the existing Blend adapter already
serves new pools and reserves. The assets are already listed, since YieldBlox
added CETES and USTRY in June 2026. Custody risk is a known quantity because it
collapses to a pool we can review.

**Against, and this is decisive.** **Nobody fundamentally wants to borrow a
treasury bill.** Interest paid to a supplier comes from a borrower, and the
demand for tokenized sovereign debt runs the other way: holders want to post it
as collateral and borrow dollars against it. Every RWA lending product on
Stellar is built for that direction. So the supply rate on the RWA side sits
near zero whoever operates the pool, which means there is no yield to strip,
which means YT is worthless and PT trades at par. The market works perfectly
and is pointless.

Three further marks against it. YieldBlox zeroed the collateral factor and
liquidation factor on these assets in the same month it listed them, which is a
pool reducing exposure rather than growing it. Even where the rate is non-zero,
**PT would only lock the lending spread**, while the bond's own yield passes
through still floating, so the product cannot honestly be sold as a fixed rate
on treasuries. And the yield depends on borrower demand that we neither control
nor can forecast.

**Verdict: do not pursue for tokenized treasuries.** The structural objection
applies to any lending venue, including one built specifically for RWAs.

### Option B: a vault holds the RWA and reports value in USDC

**For.** It produces the product people actually want to buy, a fixed dollar
rate funded by treasury yield, rather than a fixed spread on a floating base.
It needs no borrowers, so it does not depend on demand that does not exist. It
needs no new Sidereal contracts, since it is a strategy behind the existing
seam. Most of the parts are already on mainnet: Reflector has carried CETES and
USTRY feeds since March 2025, the CETES/USDC order book had roughly 272,000
CETES of bids and 3.8 million of asks on 2026-08-10, and DeFindex runs a
permissionless vault factory. The yield is the bond's own accrual, which is as
close to a real and durable source as this ecosystem offers.

**Against.** The vault does not exist yet, so the critical path runs through a
third party rather than through us. We inherit that vault's pricing: if it
misprices, SY misprices, and the protection is that PT stays senior and the
shortfall prices pro-rata (§3.2) rather than that the error is prevented.
Primary mint and redeem at NAV is not reachable from a contract (see above), so
the vault trades on the secondary market and inherits slippage, a depth
ceiling, and a possible gap between the price it values at and the price it can
exit at. Market size has to be set against order-book depth rather than against
the asset's supply.

**Verdict: the only serious path.** Scope the dependency honestly rather than
describing RWA support as ready.

### Where zero-knowledge proofs do and do not help

Stellar has real ZK capability now. Protocol 22 added BLS12-381 pairing host
functions (CAP-0059), Protocol 25 added BN254 and Poseidon/Poseidon2, and the
developer documentation carries dedicated ZK and privacy sections. Reclaim
Protocol is live on Stellar with zkTLS credentials verified on-chain through
Soroban, Noir is in use for writing circuits, and several teams are shipping
privacy and attestation infrastructure. So the question is worth asking rather
than dismissing.

**What ZK genuinely could do for this integration.**

*Eligibility gating without an administrator.* A holder could prove they are
KYC-verified and non-U.S. without revealing who they are, using zkTLS
credentials of the kind Reclaim already verifies on Soroban. This matters
architecturally rather than cosmetically: if a permissioned asset ever requires
restricting who may hold PT or YT, the obvious implementation is a whitelist
with an admin, and **no Sidereal contract has an admin** (§1). A ZK credential
check preserves the no-admin property where a whitelist would destroy it. That
is the one place where ZK is aligned with the design rather than bolted onto
it.

*Stronger provenance for the NAV number.* zkTLS can prove that a value came
from a specific HTTPS endpoint at a specific time without trusting a relayer,
which is a better integrity guarantee than a plain oracle committee. It would
belong **inside the vault**, improving how much the vault can be trusted. It
would not change Sidereal, which still reads one number from the vault and
still must not put a price under its own rate function.

**What ZK cannot do, which is the actual blocker.**

It cannot make a smart contract a legal counterparty. Etherfuse's primary
market requires an onboarded relationship settling through regulated
custodians; the constraint is legal personhood, not unproven eligibility, and
cryptography does not create legal personhood. It cannot make a business-day
settlement atomic, because that is a settlement-finality problem rather than a
verification problem. And it cannot turn fiat into on-chain USDC.

**Against adopting it now.** It does not unblock anything on the critical path,
so it would be scope added to a submission whose main risk is looking
unfocused. More seriously, ZK introduces a bug class that our posture handles
badly: a miscontrained circuit is a silent correctness failure, one has already
halted a production privacy protocol elsewhere in 2026, and **our contracts are
immutable, so a bad circuit could not be fixed**, only abandoned along with the
market holding it.

**Verdict: not now, and not in the proposal.** Record it as the answer for a
permissioned-asset market later, when an asset that actually requires holder
restrictions is on the table. At that point the ZK credential route is
genuinely better than the alternative, because the alternative is an admin key.

---

## Using this in the SCF proposal

### Position it as the destination, not a side quest

The submission currently reads as a fixed-income venue on Blend USDC. That
competes for attention in a small pond and makes the growth targets look like a
ceiling. The stronger framing is **the fixed-income layer for Stellar's
tokenized real-world assets, proven first on Blend USDC**. Almost no
engineering changes; what changes is the answer to "why does this matter",
which is what delegates actually vote on.

Three things back that framing, and all of them are checkable:

- Tokenized RWAs on Stellar reached $3.05B in Q2 2026, roughly doubling in a
  quarter. DTCC connects in H1 2027. SDF has made direct investments in
  compliant RWA infrastructure and in tokenized gold. RedStone is rolling out
  SEP-40 feeds specifically so these assets can be used in DeFi.
- There are billions in tokenized treasuries on Stellar and no way to lock a
  fixed rate on them or trade their yield separately. That is what PT and YT
  do. No other SCF submission is building it; the adjacent projects are lending
  markets and aggregators.
- It answers the weakest part of the submission, which is demand rather than
  engineering. RWA holders are an existing, funded, institutionally custodied
  base. "Holders of a tokenized treasury can now lock a fixed rate" is a
  concrete demand story in a way that a target headcount is not.

### Sequence strictly by what we control

This is the discipline that keeps the framing from becoming a liability.

1. **Assets needing nobody's permission, first.** EURC clears every step in
   this guide, needs no new contracts and no issuer relationship, and turns one
   market into a multi-currency curve. It is the cheapest available proof that
   the factory works, and nothing external can make it slip.
2. **The first RWA, through a named venue.** Etherfuse's CETES and USTRY are
   the right target for the reasons in the asset table. They are Path C, so the
   venue dependency is real and must be stated in the proposal rather than
   glossed over.
3. **The oracle with a named consumer.** Ship the SEP-40 PT feed (§11) and have
   someone committed to read it.

### The two asks worth more than any rewrite

**A letter from Etherfuse or PaltaLabs.** The SCF handbook states that referral
signals from ecosystem stakeholders carry heavy weight, and that reviewers
assess only what is in the submission. A partner letter also quietly answers
the open liquidity-seeding question (§13), because a partner LP is both the
seeding answer and the demand evidence.

**A conversation with Neko Protocol** (see the venue section above). One
conversation potentially covers three open items at once: the venue that
converts Path C to Path B, a candidate answer to the unnamed DeFindex vault
(§9), and a named consumer for the PT oracle (§11), which currently has none.
Partner or referral only. They are testnet-only today, so nothing dated may
depend on them.

### What not to claim

**Do not name BENJI or YLDS in the proposal.** Both require the issuer to
approve each wallet individually, our contracts count as wallets, and BENJI has
zero contract holders ever against 914 refused trustlines. Naming either means
promising something Franklin Templeton and Figure control rather than something
we control.

**Do not describe a Path C asset as ready without naming the venue** that makes
it work. The yield is invisible to the rate without one, so "we will support
tokenized treasuries" is not true on its own.

**Keep the clawback disclosure visible** for PYUSD and USDY. The issuer can
remove tokens from the tokenizer's escrow, the design absorbs that as a
pro-rata haircut rather than a freeze (§3.2), and saying so plainly reads as
rigour rather than as weakness.

**Do not add a fourth capability.** RWA support belongs inside the existing
DeFindex and oracle deliverables, where it costs no extra budget and
strengthens two items that currently lack a named counterparty. A new capability
dilutes a submission that is already the right size.

The failure mode to avoid is the one already corrected once in
`scf45-architecture.md`: an appealing claim about something not actually
deployed. **Every RWA sentence in the submission should survive a reviewer
opening stellar.expert.**

---

## Not yet verified

**Which assets are Path A rather than Path C.** This is the difference between
a small strategy contract and needing a venue, so settle it per asset before
scoping work.

Resolved so far: **CETES and USTRY are Path C, confirmed from Etherfuse's own
developer documentation.** Their tokens "appreciate in value according to their
underlying interest rate", and minting divides the fiat amount by the current
accrued value per token. Yield is rising NAV, not additional tokens. No hold
strategy will ever see it.

Still unresolved: USDY, PYUSD, MGUSD and BENJI. The table's path column for
those is inferred from product descriptions rather than observed behaviour.
Settle each by watching whether holder balances grow with no incoming payment,
or by reading the issuer's own distribution mechanics.

**Borrow demand per reserve.** Path B is only worth building where borrowing
actually happens. Check utilisation on the specific pool and reserve, not the
protocol in aggregate.

**Neko's mainnet timing.** Testnet-only today, from their own documentation. An
attempt to verify their contracts on mainnet from here was inconclusive: the
Horizon endpoint used returns not-found for a known-live contract as well, so
that check proved nothing either way.
