# `defi position` Field Reference

Full response structure for `defi position`. Open this when interpreting a position response field by field; the command, the refresh rule, derived insights and display rules live in `defi.md`.

## Response structure (4-layer hierarchy)

```
Response
└── deFiTotalValue  (USD total across all protocols)
└── deFiProtocolVOList[]                       ← Protocol layer
    ├── binanceChainId / protocolId / defiProtocolId / protocolName
    ├── protocolTotalValue
    ├── healthRiskThresholds  (JSON string with health-factor color thresholds for Lending)
    └── poolList[]                              ← Pool layer
        ├── bnPoolId / poolCa / poolType / poolTemplateCode
        ├── poolDetail  (feeTier, spokeName, vaultName, etc — varies by poolType)
        └── positionCollectionList[]            ← PositionCollection layer
            ├── positionCollectionId / positionCollectionTotalValue
            ├── positionCollectionDetail  (healthRate for Lending, collectionDisplayName)
            └── positionList[]                   ← Position layer
                ├── positionId / underlyingAssetName / underlyingAssetId
                ├── assetType  (null / "locked" / "farming")
                ├── investmentIds[]
                ├── positionDetail  (nftId, tickLower, tickUpper, unlockTime, ...)
                └── tokenList                    ← Token layer (grouped by type)
                    ├── supply: TokenVO[]
                    ├── borrow: TokenVO[]
                    └── reward: TokenVO[]
```

## Field reference

| Layer | Key fields | What they mean |
|---|---|---|
| Protocol | `protocolId` | Chain + version unique (e.g. `bsc_protocol_abc`, `bsc_protocol_xyz`) |
| Protocol | `defiProtocolId` | Cross-chain protocol group (e.g. `protocol_abc`, `protocol_xyz`) |
| Pool | `poolType` | `Lending` / `Liquidity Pool` / `Farming` / `Locked` / `Yield` / etc. |
| Pool | `poolTemplateCode` | Drives client rendering (e.g. `Concentrated_Liquidity_V3`, `Lending_Hub_Spoke`) |
| PositionCollection | `positionCollectionDetail.healthRate` | Lending account health factor (only present for `poolType=Lending`) |
| Position | `assetType` | `null` for normal, `"locked"`, or `"farming"` |
| Position | `tokenList.supply` / `borrow` / `reward` | Tokens grouped by direction |
| Position | `positionDetail.tickLower/tickUpper` | LP V3/V4 price range as raw ticks (no auto-conversion) |
| Position | `positionDetail.unlockTime` | Lock-end timestamp (seconds) for `Staked_Locked` pools |
| Position | `positionDetail.unlockTimeReached` | Boolean; whether `unlockTime` has passed (computed server-side). Use it directly — do not re-compute from current time. |
| Position | `positionDetail.nftId` | NFT-based LP position ID |

## How to read the response

| User question | Where to look |
|---|---|
| "What's my total DeFi value?" | `deFiTotalValue` |
| "Which protocols do I use?" | `deFiProtocolVOList[].protocolName` + `protocolTotalValue` |
| "What's my lending health factor?" | Find protocol with `poolType=Lending` → `positionCollectionDetail.healthRate`. Health < 1.5 = high risk. |
| "Show me my LP positions" | Filter pools by `poolType="Liquidity Pool"`. `positionDetail.nftId` is the NFT ID. |
| "Are any of my LPs out of range?" | `positionDetail.active`. `false` means current price is outside `tickLower..tickUpper`. |
| "What can I claim?" | `tokenList.reward[]` shows unclaimed rewards / fees |
| "What am I borrowing?" | `tokenList.borrow[]` (only present for `Lending` positions) |
| "Is this protocol supported by Binance Wallet?" | Derived insight in `defi.md` → protocol support. |
| "Any redemptions in progress?" | Derived insight in `defi.md` → redemption in progress. |
| "Anything I can claim from redemptions?" | Derived insight in `defi.md` → claimable redemption. Suggest `defi claim --claimType REDEMPTION ...`. |
