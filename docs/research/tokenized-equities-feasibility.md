# Tokenized equities on Uniswap as a Sidereal substrate

Status: research memo, 2026-08-15. Companion to
[`hedera-port-feasibility.md`](./hedera-port-feasibility.md), same method.

## Verdict

**The venue is real and growing fast. The asset class is the wrong one, and not
by a narrow margin.**

Uniswap genuinely launched this: tokenized securities went live across the
Uniswap web app, wallet and API on 2026-06-12 (SpaceX, Apple, Tesla, NVIDIA and
others), reporting $9.1B of volume and 140K participating wallets in the first
days. Permissioned Pools followed on 2026-07-23 — a v4 hook letting issuers
enforce eligibility on-chain — with Securitize, Superstate and Dowgo as launch
partners. On Robinhood Chain, Uniswap v4 captures the large majority of tokenized
stock liquidity.

But **a tokenized stock is not a yield-bearing asset**, and the reason is
specific rather than philosophical: these tokens are **total-return trackers with
dividends automatically reinvested**. The yield is already inside the token.
There is no separable stream for YT to collect, and no monotone rate for SY to
read. Sidereal's model breaks at five distinct layers (§2), not one.

Separately, the permissioning problem from the Hedera memo repeats exactly:
Permissioned Pools gate **both trading and liquidity provision** by issuer
allowlist, and Uniswap's own disclosure states tokenized securities "may be
subject to issuer-imposed eligibility requirements, KYC, whitelisting, or
jurisdictional restrictions."

There is a genuinely integrable asset in this launch — **Superstate's USTB** —
and one genuinely Uniswap-shaped opportunity — **LP fee income** (§4). Neither is
the tokenized-stock thesis.

---

## 1. What Uniswap actually shipped

| Date | What |
|---|---|
| 2026-06-12 | Tokenized securities live on Uniswap web app, wallet, API. $9.1B volume / 140K wallets in first days |
| 2026-07-23 | **Permissioned Pools** — a v4 hook: only issuer-allowlisted wallets may trade *or* provide liquidity. Partners: Securitize, Superstate, Dowgo |
| ongoing | Uniswap v4 captures the majority of tokenized-stock liquidity on Robinhood Chain (that L2's RWA value ~$70M) |

Uniswap v4 hooks support issuer-configured transfer restrictions, allowlists,
geographic gates and dynamic fees. Citi projects tokenized securities at $5.5T by
2030; Uniswap's own framing is $11T.

The infrastructure is legitimate and the distribution is the best in DeFi. The
question is entirely whether the asset fits our model.

---

## 2. Why a tokenized stock cannot be an SY

The mechanism that settles it: **dividends are automatically reinvested, net of
withholding.** Ondo and xStocks tokens are explicitly total-return trackers
mirroring price movement, dividends and corporate actions. On some
implementations the reinvestment increases the token *count*; on others the token
*value*. Either way it is embedded, not distributed.

Five failures, each independent:

**2.1 There is no separable yield stream.** YT exists to own "the variable yield
until maturity." If the dividend is already reinvested into the position, YT's
claim is on nothing that can be distinguished from capital appreciation. The
product has no second leg.

**2.2 `exchange_rate` is undefined.** SY computes
`exchange_rate = total_assets · WAD / total_sy_supply`. That needs a stable
*asset unit* as the denominator. For a tokenized share the asset unit **is** the
share, so the rate is 1.0 forever and YT accrues exactly zero. Denominate in USD
instead and the "rate" becomes the share price — which is not yield, it is market
risk, and it can fall.

**2.3 The YT engine would misbehave, not merely underperform.** §4.1 banks
`owed = balance · (1/c − 1/r) · WAD` from a monotone rate, and checkpoints
deliberately never move backward on a dip: *"a regressed rate pays nothing until
it recovers past the holder's checkpoint."* Applied to AAPL, a 20% drawdown means
YT pays nothing until the stock exceeds its prior high. That is a high-water-mark
equity derivative. It is not what anyone buying "the yield token" expects, and the
behaviour is emergent rather than designed.

**2.4 PT stops being a fixed-income instrument.** §3.1's invariant — *"1 PT is
always a claim on 1 unit of USDC at maturity"* — becomes "1 PT is a claim on 1
share." PT is then a **forward on the share price**, correctly priced by
cost-of-carry (risk-free rate less dividend yield), not as a discount to par. And
§3.2's pro-rata escrow haircut would pass the full equity drawdown to PT holders.
The code would behave exactly as specified; the product sold as "lock a fixed
rate" would have handed someone a 30% loss.

**2.5 The AMM curve produces nonsense.** §5.1–5.2 rest on PT converging to par in
a stable unit: `rate_scalar(τ)` growing as τ → 0 collapses `exchange_rate` onto
the anchor → 1, and `ln_implied_rate` is quoted as an APY. With a volatile
underlying there is no par to converge to, and the implied APY is meaningless.
This is not a parameter change; the curve's premise is absent.

**Conclusion.** PT/YT on equities is a real and old idea — it is **equity
forwards plus dividend strips**, and EUREX has traded dividend futures for years.
But it needs different pricing, different collateral logic, different disclosure
and a different risk model. It is a different protocol that happens to share a
diagram, not an adapter behind the §7 strategy seam.

---

## 3. And the permissioning repeats

The Hedera memo found that every Archax/abrdn fund token carries `kyc_key`,
`wipe_key` and `pause_key`, so the issuer must whitelist our vault and can seize
or freeze escrow. Uniswap's Permissioned Pools are the same constraint expressed
in a different primitive:

- Only issuer-allowlisted wallets may **trade or provide liquidity**. A Sidereal
  SY vault contract would need to be on that allowlist to hold or route anything.
- Uniswap's own disclosure confirms tokens may carry issuer-imposed KYC,
  whitelisting and jurisdictional restrictions.
- PT and YT trading on an open AMM to any wallet is structurally incompatible
  with a restricted underlying — the restriction has to propagate to the
  derivatives, or the derivatives become a compliance hole.

This is now the third venue where the same wall appears (Archax on Hedera, Spiko
on Stellar, Permissioned Pools on Uniswap). It is worth treating as a standing
constraint on the whole RWA thesis rather than a per-chain surprise.

---

## 4. What in this launch *is* integrable

**Superstate USTB — right shape, wrong gate.** A tokenized short-duration US
government securities fund, issued natively on Ethereum, now managed by Invesco
(renaming to the Invesco Short-Duration U.S. Government Securities Fund, same
ticker, same contracts and token address). Reported AUM ranges ~$757M–$950M
across snapshots.

Crucially: *"Return accrues as interest income, reflected in a continuously
increasing NAV per share rather than distributions. Because USTB is a NAV-bearing
token rather than a rebasing one, holder wallet balances stay constant while the
per-token dollar value rises as Treasury coupons accrue."*

That is a textbook SY substrate — derived rate, monotone, no admin setter, single
unit of account. It fails only on access: **US qualified purchasers, $100,000
minimum subscription, KYC through Parallel Markets, and an on-chain Allowlist.**

**Ondo OUSG / USDY** — comparable accrual shape, comparable restrictions (USDY
carries a Reg S wrapper for non-US retail).

**Uniswap LP fee income — the one genuinely permissionless option.** An LP
position accrues trading fees, which is real, non-reflexive yield from a
non-permissioned source. Pendle has run LP markets, and Fission on Hedera wraps
SaucerSwap LP positions exactly this way. Two hard caveats:

1. **v3/v4 positions are NFTs**, non-fungible and per-range. SY requires a
   fungible underlying, so this needs a fungible wrapper — Arrakis, Gamma, Steer
   or equivalent — and that wrapper becomes the actual integration target and the
   actual trust surface, not Uniswap.
2. **Impermanent loss means principal is not stable.** PT's "redeems for
   principal at maturity" promise inherits IL. The §3.2 shortfall machinery prices
   that correctly, but the product must be sold as such.

---

## 5. Market size

| Layer | Size |
|---|---|
| Total RWA on-chain (2026-08-13) | $38.29B |
| **Tokenized equities, live on-chain circulating value** | **~$1.07B** |
| Tokenized equities, "distributed value" headline | $2–2.5B |
| Widely quoted headline | $5.5B |
| Ondo Global Markets TVL | >$1B (~61% share, ~$653M by one measure) |
| xStocks share | ~24.65% |

Measurement varies a lot by methodology, so the honest range is **~$1.1B real
on-chain, $2.5B on looser definitions.** Growth is genuinely steep: ~$2M in June
2025 → ~$486M by Q1 2026 → $1–2.5B by mid-July 2026, and tokenized stocks passed
15% of total RWA market cap.

**Addressable for Sidereal: approximately zero.** Not because the market is small
— it is the fastest-growing RWA category — but because the asset class does not
have a yield to tokenize (§2) and the pools that hold it are gated (§3).

The adjacent, genuinely yield-bearing slice — Superstate USTB plus Ondo's
treasury products — is **$1.5B+ and structurally perfect**, and entirely
allowlisted. That is the real finding: on Uniswap, as on Hedera and Stellar, the
assets that fit our model are the ones we are not allowed to hold, and the assets
we are allowed to hold do not fit our model.

---

## 6. Recommendation

**Do not pursue tokenized equities as a Sidereal substrate.** The mismatch is
structural at five layers and no amount of adapter work reaches it. If we ever
want equity exposure, the honest product is a forward-and-dividend-strip venue,
which is a new protocol with new maths and new disclosure — a founding decision,
not a roadmap item.

**Two things worth carrying forward:**

1. **Record the permissioning constraint as a standing finding.** Three venues,
   three mechanisms (HTS `kyc_key`, Stellar issuer flags, Uniswap v4 hooks), one
   conclusion: the institutional RWA that fits our accrual model is
   allowlist-gated everywhere, and the permissionless names are correspondingly
   scarce and valuable. This is why Etherfuse and Centrifuge's deRWA line matter
   disproportionately — they are the exceptions, not the average.
2. **LP-fee SY is a real option, on any EVM chain.** If EVM expansion ever
   happens, wrapping a fungible Uniswap LP wrapper is a legitimate second yield
   source that is genuinely non-Blend and genuinely permissionless. It needs the
   IL disclosure and a wrapper-level trust review, and it is worth more thought
   than the equities angle.

---

## Sources

- [Uniswap: tokenized securities are live](https://blog.uniswap.org/tokenized-securities-are-live)
- [Businesswire: tokenized stocks, bonds and yield-bearing assets live on Uniswap](https://www.businesswire.com/news/home/20260612973450/en/Tokenized-Stocks-Bonds-and-Yield-Bearing-Assets-Like-SpaceX-Apple-Tesla-NVIDIA-and-More-Are-Now-Live-on-Uniswap)
- [CoinDesk: Uniswap pushes deeper into tokenized assets with permissioned trading pools](https://www.coindesk.com/business/2026/07/22/uniswap-pushes-deeper-into-tokenized-assets-with-permissioned-trading-pools)
- [KuCoin: Uniswap v4 launches permissioned pools for regulated tokenized assets](https://www.kucoin.com/news/flash/uniswap-v4-launches-permissioned-pools-for-regulated-tokenized-assets)
- [Cryptobriefing: Uniswap v4 dominates tokenized stock deposits on Robinhood Chain](https://cryptobriefing.com/uniswap-v4-dominates-robinhood-chain-tokenized-stocks/)
- [Ondo: tokenized stocks (total-return trackers)](https://ondo.finance/ondo-stocks)
- [Solana: Ondo Global Markets — dividends reinvested](https://solana.com/news/ondo-global-markets-tokenized-stocks-etfs-solana)
- [Cryptoadventure: tokenized stocks hit record $1.8B as Ondo and xStocks lead](https://cryptoadventure.com/tokenized-stocks-hit-record-1-8b-as-ondo-and-xstocks-lead-market/)
- [Cryptobriefing: tokenized stocks' share of RWA market cap passes 15%](https://cryptobriefing.com/tokenized-stocks-rwa-market-cap-share/)
- [Superstate: USTB](https://superstate.com/assets/ustb) and
  [Invesco USTB docs](https://docs.superstate.com/investors/tokenized-funds/available-funds/invesco-ustb)
- [RWA.xyz: USTB](https://app.rwa.xyz/assets/USTB)
- [American Banker: Invesco to manage Superstate's tokenized USTB fund](https://www.americanbanker.com/news/invesco-to-manage-superstates-tokenized-ustb-fund)
