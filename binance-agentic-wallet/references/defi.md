# DeFi Commands

Query DeFi protocols, investment opportunities and the user's DeFi positions; execute DeFi transactions (deposit, redeem, LP, claim).

> **Sign-in required**: all `defi` commands need an active Agentic Wallet session. If the user is not signed in, ask them to sign in first (`auth signin`).

> **Preview before executing**: before any state-changing command (`deposit`, `redeem`, `lp-add`, `lp-remove`, `claim`), call `defi preview --action <action> ...` with the same parameters, show the estimated fee, balance changes and any warnings, and proceed only after the user confirms — unless the user explicitly asks to skip confirmation.

State-changing commands return `{ "success": true, "data": { "txHash": "0x..." } }` (`redeem` may add `redeemDelayDays`, below).

## Post-trade verification

After a successful state-changing call, backend data is not immediately consistent — the change takes time to reflect in reads.

1. **Set expectations on submit.** A returned `txHash` means only that the transaction was submitted; it may still be pending in the mempool and could still fail on-chain (revert, run out of gas, be dropped). Tell the user something like "submitted; not yet confirmed on-chain. Data may take a moment to update, ask any time to check." Do not claim the deposit / redeem / claim is complete, and do not run a verification query immediately — it will show stale data.
2. **First verification = normal query, no `--refresh`.** When the user asks to check, call `defi position` without `--refresh`; most of the time the data is already updated.
3. **If still stale**, you may call `defi position --refresh` once. Never chain `--refresh` calls back-to-back: it is server-side rate-limited and refreshes must be spaced at least several minutes apart. This is the only sanctioned exception to the "don't pass `--refresh` by default" rule.
4. **On `--refresh` rate-limit errors**: do not surface the raw error; fall back to a regular query and present what is available; tell the user data may still be syncing and to retry after a few minutes.
5. **Never claim "transaction failed" from a stale read.** A `txHash` does not prove on-chain success, and a lagging position query is not evidence of failure. If verification still shows no change, the answer is "syncing — check the block explorer for the tx's on-chain status", not "it failed".

## Display rules (all `defi` commands)

Format the fields below to exactly 2 decimal places (round half-up). Do not drop trailing zeros, switch to scientific notation, or omit the unit.

| Field kind | Examples in JSON | Render as |
|---|---|---|
| APY / APR (pre-formatted) | `apyDisplay: "4.32%"`, `"212.00%"` | quote `apyDisplay` verbatim |
| TVL (USD) | `tvl: "1187356864"`, `"2851031.25"` | `$1,187,356,864.00`, `$2,851,031.25` |
| USD values | `tokenValue`, `protocolTotalValue`, `deFiTotalValue`, `fdv`, `valueUsd` | `$57.40`, `$1,807.99` |
| Health factor | `healthRate: "1.85"` | `1.85` |
| Ratios / shares (0–1) | `ratio: "0.5"` | `50.00%` |
| Slippage (basis points) | `slippageBps: "100"` | `1.00%` |

- `apyDisplay` is pre-formatted by the backend (e.g. `"99.63%"`, `"6,800.00%"`). Quote it verbatim — never re-compute, re-round, reformat or drop the thousands separator.
- `apyBps` is the numeric APY in basis points (1 bps = 0.01%): `"9963"` = 99.63%, `"680000"` = 6,800.00%. Use it only for sorting, filtering and comparisons (e.g. "top 3 by APY") — never for display, and do not multiply, divide or convert it.
- The raw decimal `apy` field is no longer returned. For reasoning use `apyBps`; to show the user, use `apyDisplay`.
- APY/APR is base APY only — it excludes earn campaign / promotional APY, so it may differ from the protocol's official website. Mention this if the user asks why.
- At protocol level (`defi protocol-list`), APY is the max APY across all the protocol's pools / investments, not what every pool yields. Present it as "max APY" or "up to X%"; per-investment APY comes from `defi investment-list --defiProtocolId <id>`.
- `apyType` is `"APY"` (compounded) or `"APR"` (simple). It only labels the rate; the display string is still `apyDisplay`.
- Token amounts (`tokenAmount`) keep their original precision (8+ decimals); do not force 2 decimals.
- Numeric IDs (`nftId`, `tickLower`, `tickUpper`, `unlockTime`, chain IDs) are integers; never reformat.

## Read commands

### `defi protocol-list`

List DeFi protocols with TVL and APY metrics.

```bash
baw defi protocol-list [--binanceChainId <id>] [--investType <type>] [--sortField <field>] [--sortDirection <dir>] [--page <n>] [--size <n>] --json
# e.g. baw defi protocol-list --binanceChainId 56 --investType Earn --json
```

All optional: `--binanceChainId` filters by chain (`56` = BSC); `--investType` is `Earn` or `LiquidityPool`; `--sortField` `tvl` (default) or `apy`; `--sortDirection` `DESC` (default) or `ASC`; `--page` default `1`; `--size` default `200`, max `200`. Response: `data.total` and `data.list[]` with `defiProtocolId`, `protocolName`, `description`, `protocolLogo`, `tvl`, `apyBps`, `apyDisplay`, `investType[]`, `supportedChains[]`.

### `defi protocol-info`

Detailed information about one protocol. `--defiProtocolId` is required.

```bash
baw defi protocol-info --defiProtocolId protocol_abc --json
```

Response fields: `defiProtocolId`, `protocolName`, `protocolLogo`, `description`, `websiteUrl`, `investType[]`, `supportedChains[]`, `tvl`, `tags`, `founded`, `fdv`, `totalFunding`, `socialLinks` (`x`, `discord`, `github`, `linkedin`), `team[]`, `fundRaising[]`, `securityScore`, `dimensionScores` (`codeSecurity`, `fundamentalHealth`), `highlights`, `faq[]`.

### `defi investment-list`

List investment opportunities. `--investType` is required.

```bash
baw defi investment-list --investType <type> [--defiProtocolId <id>] [--contractAddresses <addrs>] [--binanceChainId <id>] [--sortField <field>] [--sortDirection <dir>] [--page <n>] [--size <n>] --json
# e.g. baw defi investment-list --investType Earn --defiProtocolId protocol_abc --json
```

`--investType` is `Earn` or `LiquidityPool`. Optional: `--defiProtocolId`; `--contractAddresses` filters by token contract addresses (comma-separated, max 2); `--binanceChainId`; `--sortField` `apy` (default) or `tvl`; `--sortDirection` `DESC` (default) or `ASC`; `--page` default `1`; `--size` default `20`, max `100`. Response: `data.total` and `data.list[]` with `binanceChainId`, `defiProtocolId`, `protocolName`, `investmentId`, `investmentName`, `investType`, `apyType`, `apyBps`, `apyDisplay`, `tvl`.

### `defi investment-info`

Full details for one investment. `--investmentId` is required.

```bash
baw defi investment-info --investmentId 0e82... --json
```

Response adds `protocolLogo`, `investable`, `poolAddress`, `feeRate`, `assetTokenList[]`, `rewardTokenList[]`, `lpTokenList` and `borrowTokenList` (token entries carry `tokenAddress`, `tokenName`, `tokenSymbol`) to the investment-list fields.

`investable`: `true` → all operations allowed. `false` → the product is delisted; you must refuse new `deposit` / `lp-add` requests and tell the user it is delisted. Only redeem / lp-remove / claim remain available.

## `defi position`

The user's DeFi positions across all supported protocols, as a hierarchy: Protocol → Pool → PositionCollection → Position → Token.

```bash
baw defi position [--address <address>] [--binanceChainId <id>] [--defiProtocolId <id>] [--refresh] --json
baw defi position --json                                  # all positions, connected wallet
baw defi position --defiProtocolId protocol_abc --json    # one protocol
baw defi position --refresh --json                        # only on explicit refresh request
```

All optional: `--address` queries a specific address (default: the user's wallet); `--binanceChainId` and `--defiProtocolId` filter. `--refresh` force-refreshes past the cache. Do not pass it by default — only when the user explicitly asks to refresh / sync / reload / get the latest on-chain positions, or per the post-trade verification flow above.

Key fields: `deFiTotalValue` is the USD total across protocols; each protocol entry has `protocolName`, `protocolTotalValue`, `protocolId` (chain + version unique, e.g. `bsc_protocol_abc`) and `defiProtocolId` (cross-chain group, e.g. `protocol_abc`). Pools carry `poolType` (`Lending`, `Liquidity Pool`, `Farming`, `Locked`, `Yield`, etc.) and `poolTemplateCode` (client rendering, e.g. `Concentrated_Liquidity_V3`, `Lending_Hub_Spoke`). `positionCollectionDetail.healthRate` is the lending health factor (Lending pools only). A position's `assetType` is `null` (normal), `"locked"` or `"farming"`; `tokenList` groups tokens into `supply`, `borrow` (Lending only) and `reward` (unclaimed rewards / fees). In `positionDetail`: `nftId` is the NFT-based LP position ID; `tickLower`/`tickUpper` are raw LP V3/V4 ticks with no auto-conversion, and `active: false` means the current price is outside that range; `unlockTime` is the lock-end timestamp in seconds for `Staked_Locked` pools, and `unlockTimeReached` is computed server-side — use it directly, do not re-compute from the current time.

Derived insights (not in the response; compute at render time):

- **Protocol supported by Binance Wallet**: reuse `defi protocol-list` results already in the current conversation — a position's `defiProtocolId` among them means supported. Do not auto-invoke `defi protocol-list` just to check this. If it has not run this session and the user explicitly asks, suggest they run it to get the supported set.
- **Redemption in progress**: `poolType="Staked"` and `assetType="locked"` and `positionDetail.unlockTime` set and `unlockTimeReached=false`. Show `unlockTime` so the user knows when funds will be claimable.
- **Claimable redemption**: same, with `unlockTimeReached=true`. Tell the user they can call `defi claim --claimType REDEMPTION ...`.

Display: always show contract addresses alongside token symbols (symbols can be spoofed); group by `protocolName` (one `defiProtocolId` may span several `protocolId`s); warn if any Lending collection has `healthRate < 1.5`, but don't auto-act; don't fabricate tick-to-USD price conversions — convert only if the user explicitly asks. Numeric formatting follows the display rules above.

## Write commands

`--gasLevel` on every write command is optional: `LOW` / `MEDIUM` (default) / `HIGH`. Amounts are in human-readable units (e.g. `1.5`).

### `defi deposit`

Deposit / stake / supply assets to a protocol.

```bash
baw defi deposit --investmentId <id> --tokenAddress <address> --amount <amount> [--gasLevel <level>] --json
# e.g. baw defi deposit --investmentId 0e82... --tokenAddress 0x55d398326f99059fF775485246999027B3197955 --amount 1.5 --json
```

Required: `--investmentId` (from `investment-list`), `--tokenAddress`, `--amount`.

### `defi redeem`

Redeem / unstake / withdraw assets from a protocol.

```bash
baw defi redeem --investmentId <id> --tokenAddress <address> [--amount <amount>] [--ratio <ratio>] [--gasLevel <level>] --json
```

Required: `--investmentId`, `--tokenAddress`, and exactly one of `--amount` or `--ratio` (ratio in `(0, 1]`; the two are mutually exclusive).

The response may include `redeemDelayDays`, a list of strings. Empty or absent → one-shot redeem, funds credit as soon as the tx confirms. Present and non-empty → the protocol imposes a lock-up before funds are claimable: a single value or repeated values mean a fixed wait (`["7", "7"]` = mature 7 days after submission); two distinct values are a range (`["7", "15"]` = mature somewhere between 7 and 15 days after submission). Tell the user funds will be claimable after that delay and that they must call `defi claim --claimType REDEMPTION --redemptionId <id> ...` later to actually withdraw.

Two-phase flow for delayed protocols (e.g. 7-day unstake): phase 1, `defi redeem` returns `txHash` and `redeemDelayDays` and the position enters redemption-in-progress (see derived insights); phase 2, after the delay the position becomes claimable and the user must explicitly call `defi claim --claimType REDEMPTION --redemptionId <id> ...` to receive the funds. No delay → single-step, no phase 2.

### `defi lp-add`

Add liquidity to an LP position (create new or top up existing).

> **You name one token; the wallet debits both.** An LP position needs both pool tokens, but `lp-add` takes one `--tokenAddress` + `--amount` and does not swap the input into the paired token. The user must already hold both tokens in the correct ratio for the chosen price range.

```bash
baw defi lp-add --investmentId <id> --tokenAddress <address> --amount <amount> [--nftId <nftId>] [--priceRange <percent>] [--tickLower <tick>] [--tickUpper <tick>] [--slippageBps <bps>] [--gasLevel <level>] --json
```

Required: `--investmentId`, `--tokenAddress`, `--amount` (amount of the specified token only, not the combined total). Provide exactly one position source: `--nftId` tops up an existing V3/V4 LP NFT; `--priceRange` opens a new position centered on the current pool price, as a percent (`5` = ±5%); or `--tickLower` + `--tickUpper` open a new position at raw int24 ticks aligned to the pool's tickSpacing. `--slippageBps` defaults to `auto` = 1% (100 bps); otherwise an integer `1`–`4999` (`500` = 5%).

### `defi lp-remove`

Remove liquidity from an LP position.

```bash
baw defi lp-remove --investmentId <id> --nftId <nftId> --ratio <ratio> [--slippageBps <bps>] [--gasLevel <level>] --json
```

Required: `--investmentId`, `--nftId`, `--ratio` in `(0, 1]` (`"1"` removes the full position). `--slippageBps` as in `lp-add`.

### `defi claim`

Claim LP fees, protocol/investment rewards, or matured redemptions.

```bash
baw defi claim --claimType <type> [--investmentId <id>] [--defiProtocolId <id>] [--nftId <nftId>] [--redemptionId <id>] [--tokenAddress <address>] [--gasLevel <level>] [--binanceChainId <id>] --json
```

`--claimType` is required: `REWARD_PROTOCOL` / `REWARD_INVESTMENT` / `LP_FEE` / `REDEMPTION`. Required parameters depend on the type: `--investmentId` for `REWARD_INVESTMENT`, `LP_FEE` and `REDEMPTION`; `--defiProtocolId` for `REWARD_PROTOCOL`; `--nftId` for `LP_FEE`; `--redemptionId` for `REDEMPTION` — it is the `positionDetail.positionIndex` returned by `defi position`. Optional: `--tokenAddress` limits the claim to one token; `--binanceChainId` defaults to `56` and is only needed when `--investmentId` is absent (i.e. `REWARD_PROTOCOL`).

### `defi preview`

Preview a DeFi transaction without broadcasting; returns estimated gas, balance changes and warnings.

```bash
baw defi preview --action <action> [--investmentId <id>] [--tokenAddress <address>] [--amount <amount>] [--ratio <ratio>] [--nftId <nftId>] [--priceRange <percent>] [--tickLower <tick>] [--tickUpper <tick>] [--slippageBps <bps>] [--claimType <type>] [--defiProtocolId <id>] [--gasLevel <level>] [--binanceChainId <id>] --json
# e.g. baw defi preview --action DEPOSIT --investmentId 0e82... --tokenAddress 0x55d3... --amount 1.5 --json
```

`--action` is required: `DEPOSIT` / `REDEEM` / `LP-ADD` / `LP-REMOVE` / `CLAIM`. All other parameters match the corresponding action command above.

Response fields: `balanceChange[]` gives per-token expected balance changes — `amount` is signed (positive = inflow to the user, negative = outflow) and `valueUsd` is the absolute USD value, always non-negative; render as before/after balance impact. `feeAndContract.estimatedNetworkFee` is the estimated gas, its `amount` in the chain's native gas token (`tokenSymbol`, e.g. BNB). `feeAndContract.interactWith.address` is the smart contract the main tx will call; show it for transparency. `warnings[]` are non-blocking pre-flight warnings (e.g. health factor); surface all of them before the user confirms.

## Detail Files

- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-response-examples.md` — full example JSON for every `defi` command (protocol, investment, position, state-changing, preview). Open with `muse.read` when you need an exact response field name or shape.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-position-fields.md` — full `defi position` response tree, layer-by-layer field reference, and the user-question-to-field map. Open with `muse.read` when interpreting a position response field by field.
