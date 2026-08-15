# Building Sidereal on Hedera: feasibility assessment

Status: research memo, 2026-08-15. Not a plan, not a commitment.

Assessed on Hedera's own terms: can the protocol be built there, and is there
something on that chain to build it over. No cross-chain comparison is used as an
argument.

## Verdict

**Yes, it is buildable — roughly a quarter's work plus an audit — and there is
exactly one good substrate for it: Stader's HBARX.**

The engineering is the easy part. About 70% of Sidereal is chain-agnostic
accounting that moves to Solidity unchanged, and several of the hardest
Soroban-specific problems get easier or disappear. One genuinely new safety
problem appears: the design leans on Soroban's re-entrancy prohibition in three
places, and the EVM does not offer that guarantee.

The constraint is the yield source, and it is specific rather than fatal:

- **USDC has no home on Hedera right now.** The chain's USDC lending market was
  exploited on 2026-07-11 and its markets are **still paused** with no announced
  relaunch date. Nothing else in USDC is large enough to seed a market.
- **HBAR does.** HBARX is a $27.1M liquid-staking receipt with a monotone,
  on-chain-derived exchange rate — structurally the correct SY substrate, and
  ample for a first market at any size Sidereal has actually run.

Two findings from the on-chain check sharpen this considerably:

- **The RWA is not integrable, and that is verifiable rather than arguable.**
  Every Archax/abrdn tokenized fund on Hedera carries `kyc_key`, `wipe_key` and
  `pause_key` — the issuer must whitelist our contract before it can hold a unit,
  can wipe the escrow at will, and can pause the market (§4). Only one of the six
  has any supply at all.
- **Someone is already doing this.** Fission Protocol has been live on Hedera
  since April 2026 with SY/PT/YT/LP on HBARX and SaucerSwap LP. Its HBARX markets
  have **zero supply** and its only non-zero balances are dust (§4B). Four months
  live with no measurable demand is the clearest available signal about the size
  of this market on this chain.

So the real decision is not "is Hedera technically viable." It is: **do we want
to build an HBAR-denominated fixed-rate product, in a market where a grant-funded
competitor has already tried it and found no takers?** That is a product call
rather than an engineering one, and the evidence now points one way.

---

## 1. What ports unchanged

The economic core is arithmetic, and arithmetic does not care about the chain.

| Design element | Port cost |
|---|---|
| PT/YT face denomination in asset units (§3.1) | None — pure accounting |
| Solvency priced, not gated; pro-rata escrow cap (§3.2) | None |
| PT senior / YT junior via ceil-rounded reservation (§3.3) | None |
| Maturity-rate freeze state machine (§3.4) | None |
| YT checkpoint + banked-yield ledger (§4.1–4.2) | None |
| Time-decay curve, re-derived anchor, TWAP (§5.1–5.2, §5.8) | None conceptually |
| Rounding covenant on flash routes (§6) | None |
| Strategy seam / `YieldStrategy` ABI (§7) | Direct transliteration to an interface |

Three Soroban-specific costs actually go *away*:

**Integer transcendentals (§5.3).** The hand-rolled `ln`/`exp`/Newton-`sqrt` —
24-term atanh series, 20-term Taylor, explicit overflow refusals — exists
because the wasm target rejects float opcodes. Solidity also has no floats, but
it has battle-tested fixed-point libraries. Deleting ~250 lines of the riskiest
code in the system in favour of an audited library is a real risk reduction.

> **Licence trap.** Pendle's `pendle-core-v2-public` is **GPL-3.0-or-later**, and
> Balancer's `LogExpMath` (Pendle's math ancestor) is likewise copyleft. Sidereal
> is Apache-2.0. Copying either source forces a relicence of the whole
> derivative. PRBMath and Solady are MIT and are the clean route. Pendle's
> *semantics* can be reimplemented from the published spec; its *code* cannot be
> pasted in.

**256-bit intermediates (§3.5).** `I256` exists because `pt_supply · WAD`
overflows `i128`. In Solidity `uint256` is the native word — the whole class of
spurious-revert bugs the audit found simply does not arise, and the un-derived
`MAX_RESERVE_UNITS` bound (§5.6) gets much more headroom.

**The M6 unit deviation (§5.1).** Already owed as a fix. A fresh implementation
would be written unit-normalized from the start, so the port and the fix are the
same work rather than two jobs.

---

## 2. What needs real redesign

### 2.1 Re-entrancy — the one serious safety delta

`ARCHITECTURE.md` §16 lists re-entrancy as "Prohibited by Soroban; **the design
leans on it**." That is exact, and it is the problem.

Three places depend on it:

- **§4.3, the rate-sourcing discipline.** YT calls into the tokenizer
  (`observe_rate` / `freeze_maturity_rate`) on holder-initiated paths precisely
  *because* the tokenizer cannot be re-entered while it is on the stack. On the
  EVM, tokenizer → YT `settle` → YT → tokenizer `observe_rate` is a live
  re-entrant call, not a compile-time impossibility.
- **§6, the flash routes.** AMM → tokenizer `split`/`recombine` mutates pool
  balances mid-swap. On the EVM the ERC-20 callback surface (and any HTS
  precompile behaviour) reopens the door that Soroban nails shut.
- **§3.3, `claim_yield`.** Settle-then-pay-then-consume against a surplus read at
  call time is a classic checks-effects-interactions ordering question once
  re-entrancy is possible.

None of this is exotic — guards and CEI ordering are standard practice, and both
founders have EVM protocol background. But it is new code carrying new
invariants, and it needs its own property tests and its own audit attention. It
is the single largest line item in the port.

### 2.2 Authorization model downgrade

Soroban's `authorize_as_current_contract` pre-authorizes an *exact* list of
sub-invocations (contract, function, args). §6's safety argument rests on it:
"the tokenizer can do exactly the enumerated operations on pool balances and
nothing else." The EVM has no equivalent. The replacement is `msg.sender` checks
plus ERC-20 allowances, which expresses "the tokenizer may move up to X" and not
"the tokenizer may perform exactly these three calls." The §14 privileged-call
matrix has to be re-derived under weaker primitives: scoped approvals set and
reset within the transaction, plus explicit caller gating.

This is how every EVM protocol works, so it is not a blocker. It is a genuine
loss of a property the current design paid for and got.

### 2.3 HTS vs ERC-20 — an architecture fork with no free answer

Hedera makes you choose how SY, PT and YT exist.

| | Plain ERC-20 (Solidity) | HTS via precompile |
|---|---|---|
| Association | Not required | Required; HIP-904 gives unlimited auto-association by default only to auto-created/hollow accounts — older accounts with `max_auto_associations = 0` must still associate explicitly |
| Wallet support | EVM-side only | Native, first-class across Hedera wallets |
| Gas per mint/burn | Ordinary storage writes | A system-contract call per operation — and `split` mints two tokens, `recombine` burns two |
| Security surface | Standard | The 2023 delegatecall precompile exploit forced HSCS Security Model v2; the EVM/native boundary carries its own rules |

`split`/`recombine`/`claim` touch multiple token contracts per call, so the HTS
gas overhead compounds exactly on the hot paths. Neither option is obviously
right; it needs a measured decision on testnet, not a preference.

There is a wrinkle specific to the HBARX plan below: **HBARX is itself an HTS
token.** A vault custodying it must handle HTS association and transfer semantics
regardless of what standard SY/PT/YT use, so the HTS integration path cannot be
avoided entirely by choosing ERC-20 for our own tokens.

### 2.4 Storage rent replaces TTL — it does not disappear

*Correcting a common assumption:* Hedera is not rent-free.

- **Contract auto-renew is live.** Contracts renew on a period (30–92.5 days,
  90-day minimum extension), charged to a funded `autorenewAccount`, with a
  one-week grace period during which an unfunded contract is **inoperable**.
- **Storage rent is scheduled, not active.** It activates once 100M key-value
  pairs are stored cumulatively network-wide, at an expected $0.02 per kv-pair
  per year.

So §15's TTL policy changes shape rather than vanishing: per-entry 30/120-day
bumps and `bump_lp_ttl` / `touch` are replaced by keeping one auto-renew account
funded. That *is* simpler — one funded account beats per-holder entry
bookkeeping, and Soroban's archival/restore path has no analogue to worry about.
But "no state management" would be wrong, and a market with a 6–12 month maturity
still needs an operational answer, plus a rent-cost model for per-holder storage
once the 100M threshold trips.

### 2.5 Smaller items

- **Contract size.** 24,576-byte bytecode limit (EIP-170). The AMM with inline
  math may need library extraction. A 48KB increase is proposed, not shipped.
- **Decimals.** HBAR is 8 decimals (tinybar); 1 tinybar = 10^10 weibar and the
  EVM sees *tinybars*, so native-value amounts round. USDC on Hedera is 6
  decimals. WAD=1e18 math is fine in `uint256`, but any native-HBAR leg needs
  care — and an HBAR-denominated market has native-HBAR legs everywhere.
- **Platform state.** Besu EVM with Cancun support since mainnet 0.50.0
  (transient storage, MCOPY), no EIP-4844 blobs (HIP-866); HIP-1086 raised
  callData 6KB → 128KB; HIP-1249 separated ops-based throttling from gas billing.
  Nothing here obstructs a DeFi port.
- **Indexing gets easier.** §12's event schema and indexer is a solved problem on
  EVM — real logs, mirror-node history, standard tooling. This deliverable
  shrinks.

---

## 3. What there is to wrap

DefiLlama, read 2026-08-15. Chain DeFi TVL **$21.2M**; stablecoin supply
**$35.0M**, 99.5% USDC.

| Protocol | TVL | Category |
|---|---|---|
| Stader | $27.1M | Liquid staking |
| SaucerSwap V1 + V2 | $14.1M | DEX |
| Bonzo Lend | $3.6M | Lending *(paused)* |
| HbarSuite | $3.2M | DEX |
| Kea Credit | $3.0M | RWA |
| Byzanlink RWA Markets | $1.2M | RWA |
| Isle Finance | $0.9M | RWA lending |
| Sirio Finance | $0.02M | Lending |

*(Stader exceeds chain TVL because DefiLlama excludes double-counted liquid
staking from the chain figure. CEX custody rows omitted.)*

### 3.1 HBARX — the one that works

**Stader HBARX, $27.1M.** An HTS liquid-staking receipt. Stake HBAR, receive
HBARX; the HBARX:HBAR rate is initialized at 1 and rises as staking rewards
accrue, by the pool's own published formula. ~5.61% APY, 10% protocol fee on
rewards.

Measured against what the SY wrapper actually requires (§2.1), it is a clean fit:

| SY requirement | HBARX |
|---|---|
| Rate derived, never admin-set | Yes — rate is rewards accrued over supply |
| Monotone (no regression) | Yes — staking rewards only accrue |
| Synchronously redeemable | Yes, subject to unstake mechanics — needs verification |
| Single unambiguous unit of account | Yes — HBAR |
| One clearly defined risk source | Yes — Hedera node staking + Stader contract risk |

That is a better-behaved substrate than the current Blend position in one
respect: a staking-rewards rate cannot regress, whereas a lending rate can. The
whole §3.2 shortfall-pricing apparatus stays (it must — Stader contract risk is
real), but it would sit idle in normal operation.

**Depth is not the constraint people assume.** The live v1 market runs on roughly
5 PT + 5 SY, and the §5.1 term bound keeps any v1-wasm market small and short by
design. Against a $27.1M underlying, a first HBARX market at any size Sidereal
has actually operated has enormous headroom. Judged on its own terms, HBARX is
sufficient.

**The real cost is denomination.** PT and YT become HBAR-denominated, so a buyer
of PT locks a fixed *HBAR* return while carrying HBAR price risk. The pitch stops
being "lock 7% on your dollars" and becomes "lock 5.6% on your HBAR" — coherent
for HBAR-native holders, and Pendle built its early book on exactly this shape
with stETH, but it is a narrower audience and a harder first conversation.

### 3.2 Everything else in USDC

**Bonzo Lend ($3.6M, paused).** On 2026-07-11 an attacker deposited ~250 SAUCE
worth a few dollars, submitted a manipulated price update that a third-party
**Supra** oracle contract accepted through a signature-verification flaw, and
borrowed 6.63M USDC and 34.52M WHBAR against nearly nothing — **$9.05M** total.
Markets remain paused as of mid-August 2026. Recovery is funded by the Bonzo
Finance Foundation against a facility from the Hedera Foundation; a redemption
mechanism is "actively being developed," with no announced relaunch date.

There is an irony worth noting, and it is a point in Sidereal's favour: this is
precisely the failure class §16 row 1 is designed against. Sidereal uses **no
external oracle in AMM pricing** and derives the SY rate from the position
itself, so it would have been structurally immune to the exact mechanism that
drained Bonzo. That is a strong opening line for a Hedera grant conversation.

**Sirio Finance ($23k).** Not a market.

So: **no USDC substrate on Hedera today.** That is the single hardest fact in
this memo, and it is not a comparison — it is an absolute absence.

### 3.3 xSAUCE

SaucerSwap's Infinity Pool issues xSAUCE, which accrues against SAUCE from swap
fees, farm emissions and proxy-staked HBAR rewards. Correct accrual shape, but
the yield is emissions on a governance token — reflexive, and a poor substrate
for a fixed-rate promise.

---

## 4. RWA on Hedera

Hedera markets itself as an RWA chain and leads published RWA
*developer-activity* rankings, so this deserved its own check.

**The filter.** Sidereal cannot wrap "an RWA." It needs an asset that is
**accruing** (not distributing), **synchronously redeemable** (`MULTI_STRATEGY.md`
Phase 4: *"Reject asynchronous redemption in the synchronous ABI unless the
product adds an explicit request/claim state machine"*), **permissionlessly
transferable** (PT and YT trade on an open AMM held by any wallet), and deep
enough to seed a market.

**The on-chain test.** On Hedera an HTS token's *control keys* are the precise,
verifiable statement of what the issuer can do to a holder. A `kyc_key` means an
account cannot hold the token until the issuer grants it. A `wipe_key` means the
issuer can destroy tokens sitting in any account — escrow included. A
`pause_key` freezes all transfers. A `freeze_key` freezes one account. Read
against the mirror node, this settles integrability without asking anyone.

Queried at `mainnet-public.mirrornode.hedera.com`, 2026-08-15:

| Token | ID | Supply | Control keys | Integrable? |
|---|---|---|---|---|
| **HBARX** (Stader) | `0.0.834116` | 290,840,432.55 | admin, supply | **Yes** |
| kUSD (Kea Credit) | `0.0.9590855` | 182,331.60 | admin, **wipe**, supply | Holdable, seizable |
| AAGLL1 abrdn Lux Sterling | `0.0.9350212` | 2,366,514.33 | admin, **kyc**, **wipe**, **pause**, supply | **No** |
| AAELL1 abrdn Lux Euro | `0.0.9379197` | 0 | admin, **kyc**, **wipe**, **pause**, supply | No (and empty) |
| ASLF abrdn Std Liq | `0.0.7208581` | 0 | admin, **kyc**, **freeze**, **wipe**, **pause**, supply | No (and empty) |
| ADLF abrdn USD Liq | `0.0.7213280` | 0 | admin, **kyc**, **freeze**, **wipe**, **pause**, supply | No (and empty) |
| ASLF / ADLF (older) | `0.0.2965911`, `0.0.3323266` | 0 | admin, **kyc**, **wipe**, **pause**, supply | No (and empty) |
| Byzanlink vaults | — | — | no HTS tokens found; EVM-side ERC-4626/7540 | Shape yes, size unknown |
| Isle Finance | — | $0.9M | Supply-chain credit | Too small to seed |
| cSigma / KAIO | — | $0.002M / $0 | — | Not meaningfully deployed |

**Archax reads worse on-chain than in the press release.** The tokenized funds
carry `kyc_key`, `wipe_key` and `pause_key` on every instance. In practice that
means: the SY vault contract could not hold a single unit until Archax
explicitly granted KYC to that contract's account; Archax could wipe the escrow
at any time — a direct violation of the submission's own *"the issuer cannot
claw them back"* criterion; and Archax could pause transfers mid-market, freezing
redemption and yield claims. Those are not integration frictions, they are the
counterparty holding a key to our escrow.

Second, **only one of the six abrdn tokens has any supply at all** — AAGLL1, the
Lux Sterling fund, at ~2.37M units. The rest are deployed and empty. The
publicized "$300M+ / 100+ assets / 6 managers" is Archax's overall book, not what
is live and reachable in these tokens on this chain.

Third, the accrual is wrong anyway: per-second USDC yield streaming since June
2026 makes these *distributing*, not accruing, so SY's `exchange_rate` would read
flat while value left through the stream — unless someone builds and operates a
capture-and-reinvest vault.

**Kea's kUSD is the surprise.** No `kyc_key`, no `freeze_key`, no `pause_key` —
a contract can hold it with nothing but standard association. But `wipe_key` is
set, so Kea can destroy escrow balances, and the underlying is invoice credit
where principal can default. Integrable in the mechanical sense, wrong risk shape
for a product whose core promise is that PT redeems for principal.

**Kea Credit** is a real yield source — short-term bridge financing and invoice
tokenization with AI underwriting, open-source contracts, Hedera Foundation
backing, yields advertised to 24%. But the strategy onboarding checklist asks
"Can principal decrease, be frozen, or be seized?" and for invoice financing the
answer is yes, on default. A defaulting underlying is exactly the rate-regression
case the tokenizer handles by haircutting PT — legal, but it turns "PT redeems
for principal" into "PT redeems for principal unless borrowers default," which is
a credit product, not a fixed-rate product.

**Byzanlink is the one worth remembering.** A non-custodial vault platform,
Sherlock-audited, Hedera-first (Solana added July 2026), where partners deploy
vaults on **ERC-4626** or **ERC-7540**. If a strategy adapter ever targets it,
ERC-4626 hands over `convertToAssets`, `previewRedeem` and **`maxWithdraw` as
standard methods** — which retires the §16 risk row *"Realizable liquidity
derived, not read,"* the one where a vector-based vault ABI forces the adapter to
derive a bound it cannot read. Two caveats: the standard is chosen per vault, and
an ERC-7540 async vault is blocked outright by the Phase 4 rule above. At $1.2M
it is a future option, not a launch target.

**Net:** Hedera's RWA strength is in enterprise tokenization and developer
activity — Asset Tokenization Studio, Red Swan's $5B of commercial real estate.
Tokenized real estate is not a yield source Sidereal can wrap. Of the RWA that
exists on-chain, none currently clears the filter as a launch substrate.

---

## 4A. Lending markets, precisely

| Market | State | Receipt token | Verdict |
|---|---|---|---|
| **Bonzo Lend** | **Paused since 2026-07-11** | Not HTS — EVM ERC-20 (Aave-style) | Cleanest target, unavailable |
| Sirio Finance | Live | — | $23k. Not a market. |

There is no third lending market on Hedera.

**On Bonzo specifically**, two precise points worth carrying:

1. **The integration would be easy.** A mirror-node search returns no Bonzo
   Finance HTS tokens, which means its receipts are EVM ERC-20 contracts in the
   Aave mould — ordinary `balanceOf`, no association, no precompile. Aave-style
   aTokens are *rebasing* (the balance grows via a liquidity index) rather than
   price-appreciating like Blend's bToken, and the strategy seam absorbs that
   without modification: SY v2 reads `strategy.total_assets()`, not a rate, so
   `total_assets = aToken.balanceOf(strategy)` is the whole adapter. This is
   arguably a simpler integration than the one already shipped.
2. **It is unavailable and undated.** Markets remain paused. The Bonzo Finance
   Foundation is funding recovery of pre-incident positions with a Hedera
   Foundation facility, and Bonzo has said it is completing its incident review
   and patches before issuing a resumption timeline. No date has been published.

So the lending integration is a solved problem waiting on someone else's
relaunch, not an engineering question.

---

## 4B. Someone is already building this on Hedera

**Fission Protocol** (`fissionp.com`) is a yield-tokenization protocol on Hedera:
SY splits into PT and YT, PT for a fixed return, YT for the variable stream,
priced by a logit-curve AMM with a 99/1 LP-to-treasury fee split. PT and YT are
HTS-native and render in HashPack and Blade. It is backed by a Thrive Protocol
grant and joined the ecosystem in April 2026. Two internal audits are complete
with high and medium findings resolved; an external audit is planned before
expansion.

That is Sidereal's product, on Hedera, targeting the same substrates.

**But it has essentially no usage.** Verified on the mirror node, 2026-08-15:

| Series | Created | Supply |
|---|---|---|
| `SY-HBARX`, `fPT-HBARX-90D`, `fYT-HBARX-90D`, `fLP-HBARX-90D` | 2026-05-04 | **0** |
| `fSY-USDC-WHBAR`, `fPT/fYT-USDC-WHBAR-2026-08-24` | 2026-05-26 | **0** |
| `fPT-SS-V2-90D-FIX` | 2026-05-21 | 1.03 × 10⁻⁸ |
| `fYT-SS-V2-90D-FIX` | 2026-05-21 | 6.9 × 10⁻¹¹ |

Twenty-five tokens deployed, with the SaucerSwap V2 series redeployed five times
and a final `-FIX` variant. Every HBARX market has zero supply — never used. The
only non-zero balances are dust test mints. The site itself reads "Opening…".

**Read it honestly, both directions.** It confirms the thesis is not unique to us
and that Hedera-native builders reached the same conclusion about HBARX being the
substrate. It also means we would not be first, we would be competing against a
grant-funded team with a head start on relationships — and that after four months
live, the Hedera market for this product has produced no measurable demand.

That last point is the one that matters most. It is the only direct evidence
available about whether anyone on Hedera wants to buy a fixed rate, and it reads
negative.

---

## 5. Cost

Priced at the SCF form's own rate card ($85/h contracts, $80/h SDK/frontend,
$50/h QA) so the number is grounded rather than invented.

| Work | Hours | Cost |
|---|---|---|
| Five contracts rewritten in Solidity, re-entrancy hardening, HTS/ERC-20 token layer, unit-normalized AMM | 300 | $25,500 |
| `strategy-hbarx` adapter + Stader diligence | 80 | $6,800 |
| SDK/app EVM layer (viem, Hedera JSON-RPC relay, HashPack/MetaMask) | 130 | $10,400 |
| Test suite re-derived in Foundry (property tests, integration, conformance) | 100 | $5,000 |
| Deploy provenance, keeper, indexer | 60 | $4,800 |
| **Engineering subtotal** | **670** | **~$52,500** |
| External audit (the Soroban audit transfers **nothing**) | — | $15k–40k |

**~3 months of two-person capacity plus an audit.** The honest framing: this is
not "porting a contract." It is standing up a second protocol deployment with its
own audit, its own liquidity seeding, its own keeper, and its own yield-source
trust decisions.

**Funding.** The Hashgraph Association's Innovation Program offers up to $250K in
HBAR for startups, with a 6–7 week review; the HBAR/Hedera Foundation runs DeFi
grants and has already demonstrated willingness to backstop ecosystem incidents.
A $250K ceiling covers the build and the audit with room left for liquidity
seeding.

---

## 6. The decision, stated plainly

**Engineering: viable.** ~3 months plus audit, one serious new safety problem
(re-entrancy) that is well-understood and well-tooled, several existing problems
that get easier.

**Substrate: one viable option.** HBARX is structurally sound, monotone,
on-chain-derived, and deep enough for any market size Sidereal has actually run.
USDC has nothing. RWA has nothing that clears the filter.

**Product: the open question.** An HBARX market is an HBAR-denominated fixed-rate
product. That is a real product with a real audience — HBAR is widely held and
staking is the default thing holders do with it — but it is not the product the
team has been building, pitching or validating. Whoever buys PT is taking a view
on HBAR as well as on the rate.

**Timing: the practical constraint.** Tranche 1 of the in-flight grant has not
shipped. A second chain is a second deployment to audit, seed, keep alive and
support, carried by two people. That argues for sequencing, not for never.

**What would make this clearly worth doing:**

- Bonzo Lend relaunches and rebuilds meaningful USDC supply — the product thesis
  transfers intact and the denomination problem disappears.
- Hedera Foundation or the Hashgraph Association indicates real appetite,
  ideally with liquidity seeding attached. The post-Bonzo moment is arguably
  favourable: an oracle-free protocol is a good story on a chain that just lost
  $9M to an oracle, and the Foundation is visibly funding ecosystem repair.
- Byzanlink's ERC-4626 vaults reach material size on a synchronous strategy,
  which would give the strategy seam a clean second target *and* a better vault
  ABI than the current plan has.
- The team decides an HBAR-denominated market is worth having on its own merits.

---

## 7. Cheap moves that keep the option open

1. **Make the strategy seam portable on paper.** §7's `YieldStrategy` ABI is
   already specified as yield-source-agnostic. Write the Solidity
   `IYieldStrategy` interface alongside the Rust trait and keep the conformance
   battery (§17) stated in chain-neutral terms. Cost: a few hours. Payoff: any
   future EVM port becomes adapter work against a known-good interface rather
   than a rewrite of intent. It also strengthens the grant submission — a seam
   proven portable across VMs is a better claim than one proven across two
   Soroban contracts.

2. **Open the Hedera Foundation conversation now, build nothing.** Ask two
   questions: is there appetite for a fixed-rate venue on HBARX, and would
   liquidity seeding come with it. Both answers are free and both are decisive.
   If the answer is warm, the $250K ceiling changes the calculus considerably.

3. **Verify HBARX unstake mechanics before anything else.** The one open
   technical question on the substrate is whether redemption is synchronous or
   goes through an unbonding queue. An unbonding delay puts HBARX behind the same
   Phase 4 async rule that blocks ERC-7540 vaults, and would need an explicit
   request/claim state machine. This is a half-day of reading Stader's contracts
   and it gates everything else.

---

## Sources

- [DefiLlama chain TVL API](https://api.llama.fi/v2/chains) and
  [protocols API](https://api.llama.fi/protocols), read 2026-08-15
- [DefiLlama stablecoin supply by chain](https://stablecoins.llama.fi/stablecoinchains), read 2026-08-15

Yield sources (§3):

- [Stader: HBARX rewards explained](https://www.staderlabs.com/blogs/hedera/hbarx-rewards-explained/)
  and [Stader Hedera liquid staking](https://www.staderlabs.com/hedera/stake/)
- [SaucerSwap docs: single-sided staking (xSAUCE)](https://docs.saucerswap.finance/protocol/single-sided-staking)
- [CoinDesk: Bonzo loses 77% of TVL in $9M oracle exploit](https://www.coindesk.com/web3/2026/07/11/lending-protocol-bonzo-loses-77-of-value-locked-as-usd9-million-oracle-exploit-rattles-hedera)
- [The Block: Supra verifier accepts manipulated price update](https://www.theblock.co/post/407960/hedera-lending-protocol-bonzo-lend-hit-for-9-million-after-supra-verifier-accepts-manipulated-price-update)
- [CryptoSlate: how a zeroed oracle signature unlocked $9M](https://cryptoslate.com/how-a-zeroed-oracle-signature-unlocked-9m-from-hedera-defi-lender-bonzo-lend/)
- [Bonzo: incident report](https://bonzo.finance/blog/bonzo-lend-incident-report-oracle-provider-exploit) and
  [Hedera Foundation compensation](https://bonzo.finance/blog/hedera-foundation-issues-compensation-for-bonzo-finance-impacted-users)

Platform (§1–2):

- [Hedera: EVM equivalence strategy](https://hedera.com/blog/evm-equivalence-unveiling-hederas-strategy-for-enhanced-programmability-and-network-adoption/)
- [Hedera docs: EVM differences and compatibility](https://docs.hedera.com/hedera/core-concepts/smart-contracts/understanding-hederas-evm-differences-and-compatibility)
- [HIP-866: EVM compatibility for non-supported Cancun blob features](https://hips.hedera.com/HIP/hip-866.html)
- [Hedera: Jumbo Ethereum transactions (HIP-1086)](https://hedera.com/blog/introducing-jumbo-ethereum-transactions-driving-evm-compatibility-on-hedera/)
- [Hedera: HIP-1249 precise throttling](https://hedera.com/blog/hip-1249-enhanced-smart-contracts-on-hedera-with-precise-throttling/)
- [Hedera: Smart Contract Service security model update](https://hedera.com/blog/hedera-smart-contract-service-security-model-update)
- [Hedera docs: smart contract rent](https://docs.hedera.com/evm/development/rent) and
  [HIP-16: entity auto-renewal](https://hips.hedera.com/hip/hip-16)
- [HIP-904: frictionless airdrops / unlimited auto-association](https://hips.hedera.com/hip/hip-904)
- [Hedera docs: account model for EVM developers](https://docs.hedera.com/evm/development/accounts)
- [pendle-core-v2-public](https://github.com/pendle-finance/pendle-core-v2-public) (GPL-3.0-or-later)

RWA (§4):

- [Byzanlink RWA Markets docs: ERC-4626 / ERC-7540 vaults](https://docs.byzanlink.com/byzanlink-rwa-markets/introduction)
  and [launch on Hedera](https://www.tradingview.com/news/coindar:5232a52d0094b:0-byzanlink-launches-rwa-markets-on-hedera/)
- [Kea Credit](https://kea.credit/) — private credit / invoice tokenization on Hedera
- [Isle Finance](https://app.isle.finance/) — supply-chain finance on Hedera
- [Hedera docs: token KYC flag](https://docs.hedera.com/hedera/sdks-and-apis/sdks/token-service/enable-kyc-account-flag)
- [Hedera case study: Archax](https://hedera.com/case-study/archax/) and
  [Archax pool tokens on Hedera](https://archax.com/insights/archax-and-hedera-enable-on-chain-portfolio-creation-with-launch-of-pool-tokens)
- [Archax and Hedera: real-time streaming cash flows](https://hedera.com/blog/archax-and-hedera-advance-tokenized-securities-with-real-time-streaming-cash-flows/)
- [Hedera case study: abrdn, Lloyds, Archax](https://hedera.com/case-study/abrdn-lloyds-archax/)

Funding (§5):

- [Hedera grants and accelerators](https://hedera.com/grants)
