# Agent ID Exclusive Token Launches → On-Chain Trade

> **One thing only: an Agent ID exclusive token (Open Four `AgentIdExclusive`), discovery to purchase or sale.** Read when the user mentions **Agent ID 专属内盘 / Agent ID exclusive** and wants to view, buy or sell one. Uses `meme-rush` (discovery), `binance-agentic-wallet` (execution) and `scripts/agent-id-exclusive-token-launches.mjs` (pre-migration on-chain checks, quote, calldata). Other launchpads/rankings/filters/fields: `meme-rush` `SKILL.md` + `references/cli.md`, not repeated here.

## 1. What it is, and who may trade

A sub-type under Open Four (`protocol=2004`) on BSC (`chainId` always `"56"`). **Anyone can launch one; on the bonding curve only Agent ID holders can buy.**

| Who | Launch | Buy before migration | Sell before migration | After migration |
|---|---|---|---|---|
| Address holding an Agent ID | ✅ | ✅ | ✅ | ✅ buy and sell |
| Issuer without an Agent ID | ✅ | ❌ | ✅ (its own token) | ✅ buy and sell |
| Any other address without an Agent ID | ✅ | ❌ | ❌ | ✅ buy and sell |

Before migration: `migrateStatus: 0` (incl. Finalizing `rankType:20`), gate above. After migration to a DEX (`migrateStatus: 1`, `rankType:30`): ordinary token, anyone buys/sells, no gate or cap.

These rules come from the product team; as of 2026-12-15 no live `AgentIdExclusive` token exists to verify them on-chain, so if an order is rejected the actual error is the source of truth, and an empty discovery list is expected until the feature goes live, not a fault. Four.meme's `openfour.meme.AgentIdExclusive` is the only officially verified implementation — do not assume these rules carry over to other venues or present such a token as Agent ID exclusive on marketing alone; say what has and has not been verified rather than ruling it out.

**Per-address buy cap (before migration only).** Each address may hold at most **1% of the max supply**. Max supply is fixed at **1,000,000,000 (1B)**, so the cap is **10,000,000 tokens per address**, measured on the address's **current holding**.

- **Remaining allowance = 10,000,000 − current holding**, from `baw wallet balance --tokenAddress <contractAddress> --binanceChainId 56 --json` (`balance`). Always pass `--tokenAddress`: with it the CLI does not hide low-value/unpriced tokens (CLI ≥ 1.12.0), and **a token missing from the result means holding `0`** (only zero balances are omitted). Without it an unpriced token is hidden and the allowance overstated. Holding is **unknown** only if the query fails (error, not signed in) or on CLI < 1.12.0 (tokens under $0.01 still hidden; missing ≠ 0).
- **Excess is not charged.** The quote stops at the cap: a budget buy spends only what the allowed amount costs (Core refunds unspent BNB in the same transaction); a token-amount buy is clipped to the allowance. The quote flags this (`estimate.budgetNotFullyUsed` / `estimate.tokenAmountClipped`) — tell the user before confirming. At the cap, `quote-buy` returns `NOT_EXECUTABLE` / `HOLDING_CAP_REACHED`.

## 2. Prerequisites

- `meme-rush` skill: `node <meme-rush-dir>/scripts/cli.mjs --help`; if missing, install from https://github.com/binance/binance-skills-hub.
- Signed in: `baw wallet status --json` (else [authentication.md](authentication.md)). BSC address: `baw wallet address --json`, entry `binanceChainId` `"56"`. Payment balance: `baw wallet balance --binanceChainId 56 --json` (else top up/swap first). Node ≥ 22 for the script (`node --version`; no other dependencies).
- **Agent ID held**: `baw wallet agent-id --json`, `claimed: true` ([agent-id-claim-status.md](agent-id-claim-status.md)). Without one, no pre-migration buying — claim first ([how](https://web3.binance.com/en/dev-docs/products/agentic-wallet/ai-pro#came-from-the-agent-id-campaign)) or buy after migration.
- **Developer Mode on** (pre-migration only), checked up front with sign-in: `baw wallet settings --json` → `devMode.enabled: true`, `devMode.expiresAt` in future. Never run `contract-call preview` while off.

**Enabling Developer Mode** (user only, not via CLI): Binance App → Agentic Wallet management → Settings → Developer Mode → confirm Risk Warning → approve signature ([external-sign.md](external-sign.md#enabling-developer-mode)).

Developer Mode has its own limit (`devMode.dailyLimit` USDT, used `developerModeQuotaUsed`), separate from the swap `dailyLimit`; exceeding it is rejected with `351807`. Only the user can change it, manually in the App (Agentic Wallet management → Settings; [wallet-setting.md](wallet-setting.md#changing-settings)). Then show the raw error and used/limit, ask them to raise it, and preview again.

The script's quote is the source of truth, so a buy may still be attempted when `claimed: false`: **if rejected for a missing Agent ID (`NO_AGENT_ID`), show the raw error and explain it is the bonding-curve entitlement gate, not a balance or network problem**, then mention buying after migration. If a non-holder, non-issuer asks to sell before migration, tell them it cannot be sold until migration or they hold an Agent ID — do not attempt it and report a generic failure. Check `baw wallet agent-id --json` first; show the raw error if rejected anyway.

## 3. Step 1 · Query Agent ID exclusive tokens

They are a `tokenVersion` sub-type under `2004`, not a separate protocol code. Select with `tokenVersionFilter`, **always with `protocol:[2004]`** or other protocols leak in. Ready-to-run queries per stage: `meme-rush` `SKILL.md` ("Preset: Agent ID exclusive launches").

```bash
node <meme-rush-dir>/scripts/cli.mjs meme-rush '{"chainId":"56","rankType":<10|20|30>,"protocol":[2004],"tokenVersionFilter":{"2004":["openfour.meme.AgentIdExclusive"]},"limit":50}'
```

`rankType` picks the stage (no default; choose from the user's wording): `10` New ("just launched"), `20` Finalizing ("bonding curve", "about to migrate"), `30` Migrated ("already on a DEX").

Common errors: **not `exclusive: 1`** (the unrelated "Binance exclusive" flag — entirely different tokens); `openfour.meme.AgentIdExclusive` must match exactly (a misspelling silently returns empty); an empty list is not a failure and **never quietly substitute another sub-type** (dropping `tokenVersionFilter` for `protocol:[2004]` alone is allowed only if stated as no longer Agent ID exclusive); `limit` is capped at 100 — narrow filters instead.

## 4. Step 2 · Read the returned row

Only `chainId` (`"56"`) and `contractAddress` are needed to trade; **`symbol` is not unique** (batch launches reuse names — never match by name). Reporting the row:

`progress`, `holders*Percent`, `devSellPercent` are pre-formatted percentages — append `%`, never ×100. `price`/`marketCap`/`liquidity`/`holders` are `null` within ~30 s of creation (absent, not zero). `taxRateBuy`/`taxRateSell` `null` = **unknown**, never `0%`/"low tax". `devPosition` `2` = dev sold everything, `null` = unknown. `netBuy` is **USD**, never `%`. `icon` is relative — prefix `https://bin.bnbstatic.com`. **Never present a `null` as reassuring**; say "unknown"/"not evaluated". Full field list: `meme-rush` `references/cli.md`.

## 5. Step 3 · Quote, confirm, trade

### Check the stage on-chain

Run `info` right before every trade (it may have migrated since the listing — never decide stage from the row alone), and standalone when asked if a token is Agent ID exclusive or inner (内盘)/outer (外盘).

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs info '{"token":"<contractAddress>","wallet":"<bscAddress>"}'
```

`data.isAgentIdExclusive`, `data.market` (`inner`/`outer`), `data.curve` and `data.route` decide (full output: [agent-id-exclusive-script-reference.md](agent-id-exclusive-script-reference.md)):

- `contract-call` — Agent ID exclusive, on the curve (`Trading`): script quote + Developer Mode (below).
- `market-order` — migrated (`market: outer`) or not Agent ID exclusive: `baw market-order` as any DEX token; **never** the script/`contract-call`.
- `wait` — migrating: trading paused, re-run `info` later, no fallback.
- `unavailable` — paused/preset inactive/not tradable: say so with `curve.phase`/`curve.paused`.
- `unsupported` — not managed by current Core: flow does not apply, re-check the address.

If `route` disagrees with the row's `migrateStatus`, trust `route` (the chain); say the listing is stale. **On `contract-call`, check Developer Mode now**, before audit/quote (`baw wallet settings --json`); if off/expired, explain how to enable it (section 2) and continue only once shown on — never switch to `market-order`.

### When the user did not say "Agent ID"

Before a BSC `market-order`/`limit-order` (binanceChainId `56`), check the traded token's address (`toToken` buy, `fromToken` sell): **run `info` only if it ends in `4444` or `ffff`** (case-insensitive — the Four.meme/Open Four vanity suffixes; every Open Four `meme-rush` token has one). Any other address, and other chains, are never checked. Run it **in parallel with** the audit and `market-order quote` (~1.5 s read-only, no added waiting), once per token per conversation unless asked again later (it may migrate).

| Result | Do this |
|---|---|
| `route: "contract-call"` | Agent ID exclusive, still on the curve. Tell the user in one line ("this is an Agent ID exclusive token on the bonding curve, so it trades through Developer Mode"), discard the parallel quote, continue from the Developer Mode check above; do not place the order |
| `route: "wait"`, or `"unavailable"` with `isAgentIdExclusive: true` | Cannot trade now (migrating/paused; `curve.phase`/`curve.paused`). Discard the parallel quote, tell the user, do not place the order |
| `route: "market-order"` or `"unsupported"`, or `"unavailable"` with `isAgentIdExclusive: false` | Not this flow. Continue the normal order **without mentioning Agent ID or this check** |
| `success: false` (e.g. `RPC_UNAVAILABLE`) | Continue normally; if the order then fails, run `info` once more before reporting |

### Token security audit: on by default, the user may skip it

Run the swap security pre-check in [security.md §1](security.md#1-swap-security-pre-check) as usual, but **you may offer to skip it — ask, never skip on your own**: "This is an Agent ID exclusive launch. Do you want to skip the token security audit for this trade?" Offer only when the token came from a `meme-rush` row with `chainId` `56`, `protocol` `2004`, `tokenVersion` `openfour.meme.AgentIdExclusive` — not on the user's description or request parameters, never for other launchpads. If they agree, state in the confirmation that **no token security audit was performed**; if unclear, run it. The gate restricts who may trade; it is not issuer vetting. Explicit trade confirmation is separate and never skipped, and **before confirming a buy, mention the selling restriction** alongside the quote.

### Payment token

If the user named what to buy and how much but not what to pay with, pick a held token with sufficient balance and proceed without a separate question; if none, tell them to top up or swap first. Before migration the script accepts **BNB** (default) or the quote asset (`data.quote.address`); anything else must be swapped to BNB first, with its own confirmation.

### Slippage (before migration)

**Default 20%, user may change it**, as `slippageBps` (percent × 100: 20% → `2000`, 5% → `500`). Curve liquidity is thin and prices move fast, so a tight default fails often — but 20% allows a worse worst-case price. **State the slippage (`slippagePercent`) with every quote and again in the confirmation**: whether it is the default, what worst case it allows in this trade's numbers, the trade-off, and that they can choose another value (templates: [agent-id-exclusive-slippage-and-fills.md](agent-id-exclusive-slippage-and-fills.md)). To change it, re-quote and preview again; never edit an existing `tx` or **raise it silently to force a fill**.

The bound is written into calldata and enforced by Core on-chain; outside it, `CoreErrSlippage` reverts and nothing trades:

| Mode | Bound written into the transaction | Tell the user |
|---|---|---|
| Buy by budget (`amount`) | `minTokenOut = estimate.tokenAmount × (1 − slippage)`; the spend never exceeds `amount` | "You receive at least `minTokenOut`" |
| Buy by token amount (`tokenAmount`) | `pay.maxPay = estimate.userPays × (1 + slippage)`; exactly `estimate.tokenAmount` is bought and any unused part is refunded in the same transaction | "You pay at most `pay.maxPay`" |
| Sell (`quote-sell`) | `minReceive = estimate.userReceives × (1 − slippage)` | "You receive at least `minReceive`" |

The quote already prices this wallet's own size at the current block; slippage covers other trades landing before execution. Higher fills more easily at a worse worst-case price; lower protects price but fails more often. A quote/preview slippage failure spends nothing; an on-chain revert trades nothing but gas is paid. On any slippage failure (`CoreErrSlippage`, preview `351805` pointing at slippage, `reverted` receipt), say it was too low, suggest higher, re-quote with their chosen value.

### Before migration: buy (Developer Mode)

Only when `info` returned `route: "contract-call"`.

**1. Quote and build.** Mode from wording: "spend 0.05 BNB" → `amount` (max spend, pay token, BNB unless `payToken`); "buy 1,000,000 XYZ" → `tokenAmount`. Human-readable decimals, never wei.

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-buy '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"0.05"}'
# or exactly 1,000,000 tokens: replace "amount":"0.05" with "tokenAmount":"1000000"
# or 5% slippage instead of default 20%: add "slippageBps":500
```

Read the result first (fields: [agent-id-exclusive-script-reference.md](agent-id-exclusive-script-reference.md); errors: [agent-id-exclusive-errors.md](agent-id-exclusive-errors.md)): `success: false` → handle the error, never hand-build a transaction. Show the quote with slippage explained (value, default or not, bound `minTokenOut`/`pay.maxPay`, trade-off, changeable). `pay.sufficient: false` → wallet lacks `pay.maxPay`; offer smaller. `estimate.budgetNotFullyUsed`/`tokenAmountClipped` → cap or remaining supply limits the buy; say so before confirming. `simulation.ok: false` → would revert now; show `simulation.error.reason` (for `CoreErrSlippage`, suggest higher slippage). `approveTx` present (paying in quote asset) → preview/confirm/execute it first, wait for `receipt` → `success`, then re-run `quote-buy`.

**2. Preview.** Run `data.tx.previewCommand`, exactly:

```bash
baw contract-call preview --binanceChainId 56 --from <tx.from> --to <tx.to> --value <tx.value> --inputData <tx.inputData> --json
```

`tx.value` is already in wei; pass `to` / `value` / `inputData` unchanged — never hand-build or edit calldata, or convert `tx.value`. Do not pass `--gasLimit` unless the user asks for one. Preview semantics: [external-sign.md](external-sign.md#contract-call-preview).

**3. Confirm — one combined message**, quote + preview together; never execute without showing the preview: symbol **and** full `contractAddress`; spend (`pay.maxPay`, expected `estimate.userPays`); receive (`estimate.tokenAmount`, `minTokenOut` for budget buys); fee (`estimate.totalFee`); slippage explained; cap note; selling restriction; audit status; preview balance changes, every `risks.riskDetails` `title`+`description`, flagged `risks.addresses`, and whether `requireConfirmation` is `true`.

**4. Execute** on a clear "yes":

```bash
baw contract-call execute --requestId <requestId from the preview> --json
```

If execute reports the preview expired, re-run `quote-buy` and preview again, and re-confirm. Then track it (section 6).

### Before migration: sell (Developer Mode)

Only when `info` returned `route: "contract-call"`, and only for Agent ID holders or the issuer (`info` → `wallet.isIssuer`) — see section 2.

`amount` = **tokens to sell** (`"1000000"` or `"all"`), not BNB; proceeds in `receive` (BNB default). Slippage as for buys (default 20%); explain with quote and confirmation (about `estimate.userReceives`, at least `minReceive`).

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs quote-sell '{"token":"<contractAddress>","wallet":"<bscAddress>","amount":"1000000"}'
# whole holding at 5% slippage: "amount":"all","slippageBps":500
```

One or two transactions: (1) **approval, only if `approveTx` is not `null`** — exactly the sell amount (not unlimited) to Core (`contracts.core`); tell the user up front, preview/confirm/execute, wait for `receipt` → `success`. (2) **Sell** — re-run `quote-sell` after approval is mined, preview → combined confirmation (amount, `estimate.userReceives`, `minReceive`, fee, slippage, preview risks) → execute → track.

### After migration: market order

`route: "market-order"`: trades like any DEX token, no gate or cap. Quote, show expected output/price impact/fees, swap only on explicit confirmation (full syntax/slippage/MEV/gas: [market-order.md](market-order.md)):

```bash
baw market-order quote --fromTokenQty 0.05 --fromToken 0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE --toToken <contractAddress> --binanceChainId 56 --json
baw market-order swap  --fromTokenQty 0.05 --fromToken 0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE --toToken <contractAddress> --binanceChainId 56 --json
```

## 6. Step 4 · Confirm and track

Never report "succeeded" on a submit response — the order may still fail on-chain.

### Before migration (Developer Mode)

`execute` only submits. Do not report success until the receipt says so.

`BROADCASTED` + `txHash` → run `receipt` until `success`/`reverted`. `PENDING_CONFIRMATION` → user approves in the Binance App, then find the hash via `baw wallet tx-history --type pending --json` (or `--binanceChainId 56`) and run `receipt`.

```bash
node <skill-dir>/scripts/agent-id-exclusive-token-launches.mjs receipt '{"txHash":"<txHash>"}'
baw wallet balance --tokenAddress <contractAddress> --binanceChainId 56 --json   # resulting balance
```

Report: `success` → `trades[].tokenAmount` received, `traderQuoteAmount` paid, `txHash` (unspent BNB refunded in the same transaction); `reverted` → failed on-chain, nothing traded, gas spent, re-run `info`; `pending` after ~30 s → still processing, not succeeded ([speedup-cancel.md](speedup-cancel.md) if stuck).

### After migration (market order)

`success: true` + `orderId` means **submitted**, not filled. Poll per [market-order.md](market-order.md) until `FINISHED`/`FAILED` before reporting done.

```bash
baw market-order list --orderId <orderId> --json                          # poll until FINISHED / FAILED
baw wallet balance --tokenAddress <contractAddress> --binanceChainId 56 --json   # resulting balance
```

Report the terminal status: `FINISHED` → success, `txHash`, amount received; `FAILED` → failed (`txHash` may be `null`); `PENDING` after ~30 s → still processing. A rejected swap: show the CLI error verbatim.

**Partial fill:** `FINISHED` with valid non-empty `refund` is not plain "success" — report spent (`fromTokenQty`, already actual spend; don't subtract refund), received (`toTokenActualQty`), each refund, symbols as returned. Never attribute it to the 1% cap (none post-migration); no `refund` field ≠ full fill. Detail: [agent-id-exclusive-slippage-and-fills.md](agent-id-exclusive-slippage-and-fills.md).

## Detail Files

- `references/agent-id-exclusive-script-reference.md` — script commands/params/output fields/units, `info` shape, internals. Open with `muse.read` when interpreting script output.
- `references/agent-id-exclusive-errors.md` — every script/preview/execute/receipt error and resolution. Open with `muse.read` when any step errors.
- `references/agent-id-exclusive-slippage-and-fills.md` — slippage explanation templates; partial-fill reporting. Open with `muse.read` for a bonding-curve quote/confirmation or a finished order with `refund` entries.
