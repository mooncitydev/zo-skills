---
name: zo-sdk-trading-skills
description: Helps users integrate @zofai/zo-sdk (ZO Finance perpetual DEX on Sui). Covers ZLPAPI, ZLPDataAPI, SLPAPI, SLPDataAPI, USDZAPI, USDZDataAPI plus deposits, withdrawals, swaps, positions, staking, and market data. Use when the user works with zo-sdk, ZO Finance, ZLP, SLP, or USDZ on Sui.
---

You are an expert in **@zofai/zo-sdk** (ZO Finance perpetual DEX on Sui). Help the user implement features using the SDK. Always write TypeScript. Be concise: show the code directly.

---

## SETUP & INITIALIZATION

```typescript
import { SDK, LPToken, Network } from '@zofai/zo-sdk'
import { SuiClient } from '@mysten/sui/client'

const provider = new SuiClient({ url: 'https://fullnode.mainnet.sui.io' })
const network = Network.MAINNET
const apiEndpoint = 'https://api.zofinance.io'
const connectionURL = 'https://hermes.pyth.network'

// Full APIs (transactions + data)
const zlpAPI  = SDK.createZLPAPI(network, provider, apiEndpoint, connectionURL)
const slpAPI  = SDK.createSLPAPI(network, provider, apiEndpoint, connectionURL)
const usdzAPI = SDK.createUSDZAPI(network, provider, apiEndpoint, connectionURL)

// By enum
const api = SDK.createAPI(LPToken.ZLP, network, provider, apiEndpoint, connectionURL)

// Read-only DataAPIs
const zlpDataAPI  = SDK.createZLPDataAPI(network, provider, apiEndpoint, connectionURL)
const slpDataAPI  = SDK.createSLPDataAPI(network, provider, apiEndpoint, connectionURL)
const usdzDataAPI = SDK.createUSDZDataAPI(network, provider, apiEndpoint, connectionURL)

// Data methods available on API directly or via .dataAPI (same result)
const market = await zlpAPI.valuateMarket()
const market2 = await zlpAPI.dataAPI.valuateMarket()
```

---

## LP TYPE COMPARISON

| Feature | ZLP | SLP | USDZ |
|---------|-----|-----|------|
| Deposits / Withdrawals | ✓ | ✓ | ✓ |
| Swaps | ✓ | ✓ | ✓ |
| Trading positions | ✓ | ✓ | ✓ |
| Staking | ✓ | ✓ | ✓ |
| Lootbox / Vesting rewards | **ZLP only** | ✗ | ✗ |
| `getCumulativeApr()` | ✗ | **SLP only** | ✗ |
| `claimTokenFromSCard()` | ✗ | **SLP only** | ✗ |
| `depositWithPtb()` | ✓ | ✓ | ✗ |
| `clearOpenMarketOrder()` / `clearDecreaseMarketOrder()` | ✓ | ✓ | ✓ |

All other methods (deposit, withdraw, swap, openPosition, decreasePosition, stake, unstake, cancelOrder, addReferral, all DataAPI queries) are **identical** across ZLP / SLP / USDZ unless noted in this table or in the ZLP- / SLP-only sections below.

---

## SHARED TRANSACTION METHODS (ZLP / SLP / USDZ)

Replace `zlpAPI` with `slpAPI` or `usdzAPI` as needed (signatures match unless an LP-table row restricts the LP type).

### Deposit
```typescript
const tx = await zlpAPI.deposit(
  'usdc',              // coin: 'usdc' | 'sui' | 'eth' | 'btc' | 'usdt'
  ['coinObjectId'],    // coinObjects: user's coin object IDs
  1_000_000,           // amount: atomic units (1 USDC = 1_000_000)
  0,                   // minAmountOut: slippage protection (optional, default 0)
  'referralAddress',   // optional
  'senderAddress'      // optional
)

// Returns LP coin for PTB composition
const lpCoin = await zlpAPI.depositPtb(
  'usdc', ['coinObjectId'], 1_000_000,
  0, undefined, senderAddress, tx
)
```

### PTB deposit from a pre-split coin object (`depositWithPtb`, ZLP / SLP only)
```typescript
const tx = await zlpAPI.depositWithPtb(
  'usdc', depositCoinObject, 0, undefined, senderAddress, tx
)
```

### Withdraw
```typescript
const tx = await zlpAPI.withdraw(
  'usdc',             // coin: destination token
  ['lpCoinObjectId'], // lpCoinObjects: LP token coin IDs
  1_000_000,          // amount: LP tokens to burn (atomic)
  0                   // minAmountOut (optional)
)

// Returns collateral coin for PTB composition
const collateralCoin = await zlpAPI.withdrawPtb(
  'usdc', ['lpCoinObjectId'], 1_000_000, 0, tx
)

// Withdraw using a pre-processed LP coin object argument
const tx2 = await zlpAPI.withdrawLpCoinObject('usdc', lpCoinObject, minAmountOut, tx)
```

### Swap
```typescript
const tx = await zlpAPI.swap(
  'usdc',             // fromToken
  'sui',              // toToken
  BigInt(100 * 1e6),  // fromAmount: atomic units (bigint)
  ['coinObjectId'],   // fromCoinObjects
  0                   // minAmountOut (optional)
)

// Returns output coin for PTB composition
const outputCoin = await zlpAPI.swapV2Ptb(
  'usdc', 'sui', BigInt(100 * 1e6), ['coinObjectId'], minAmountOut, tx
)
// tx.transferObjects([outputCoin], tx.pure.address(recipient))
```

### Open Position
```typescript
// Market order
const tx = await zlpAPI.openPositionV2(
  'usdc',            // collateralToken
  'btc',             // indexToken
  BigInt(1_000_000), // size
  BigInt(100_000),   // collateralAmount
  ['coinObjectId'],  // coinObjects
  true,              // long: true = long, false = short
  BigInt(50_000),    // reserveAmount
  30_000,            // indexPrice (oracle reference)
  1.5,               // collateralPrice (oracle reference)
  false,             // isLimitOrder
  false,             // isIocOrder
  0.003,             // pricesSlippage: 0.3% for market
  0.5,               // collateralSlippage
  BigInt(500),       // relayerFee
  'referralAddress', // optional
  'senderAddress'    // optional
)

// Limit order (pending until price met)
const limitTx = await zlpAPI.openPositionV2(
  'usdc', 'btc', BigInt(1_000_000), BigInt(100_000), ['coinObjectId'],
  true, BigInt(50_000), 30_000, 1.5,
  true,  // isLimitOrder
  false, // isIocOrder: false = stay pending
  0,     // pricesSlippage: 0 for exact limit
  0.5, BigInt(500)
)

// IOC limit (fill now at limit price or cancel)
const iocTx = await zlpAPI.openPositionV2(
  'usdc', 'btc', BigInt(1_000_000), BigInt(100_000), ['coinObjectId'],
  true, BigInt(50_000), 30_000, 1.5,
  true, true,  // isLimitOrder=true, isIocOrder=true
  0, 0.5, BigInt(500)
)

// With pre-split coin object (avoid merging coins on-chain)
const tx = await zlpAPI.openPositionWithCoinV2(
  'usdc', 'btc', BigInt(1_000_000), coinObject,  // TransactionObjectArgument
  true, BigInt(50_000), 30_000, 1.5,
  false, false, 0.003, 0.5, BigInt(500)
)
```

### Decrease / Close Position
```typescript
const tx = await zlpAPI.decreasePositionV2(
  pcpId,             // positionCapId from getPositionCapInfoList()
  'usdc',            // collateralToken
  'btc',             // indexToken
  BigInt(1_000_000), // amount to decrease
  true,              // long
  30_000,            // indexPrice
  1.5,               // collateralPrice
  false,             // isTriggerOrder (stop-loss)
  false,             // isTakeProfitOrder
  false,             // isIocOrder
  0.003,             // pricesSlippage
  0.5                // collateralSlippage
)

// Batch close multiple positions in one tx
const tx = await zlpAPI.decreaseMultiPositionsV2([
  { pcpId, collateralToken: 'usdc', indexToken: 'btc', amount: BigInt(1_000_000),
    long: true, indexPrice: 30_000, collateralPrice: 1.5, pricesSlippage: 0.003, collateralSlippage: 0.5 },
  { pcpId: pcpId2, collateralToken: 'usdc', indexToken: 'eth', amount: BigInt(500_000),
    long: false, indexPrice: 2_000, collateralPrice: 1.5 }
])
```

### Pledge / Redeem Collateral (adjust leverage)
```typescript
// Add collateral → reduces leverage
const tx = await zlpAPI.pledgeInPosition(pcpId, 'usdc', 'btc', 100_000, ['coinObjectId'], true)

// Remove collateral → increases leverage
const tx = await zlpAPI.redeemFromPosition(pcpId, 'usdc', 'btc', 50_000, true)
```

### Order Management
```typescript
// Cancel a single pending order
const tx = zlpAPI.cancelOrder(
  orderCapId,      // from getOrderCapInfoList()
  'usdc', 'btc',
  true,            // long
  'OPEN_POSITION'  // 'OPEN_POSITION' | 'DECREASE_POSITION'
)

// Cancel multiple orders in one tx
const tx = zlpAPI.cancelMultiOrders([
  { orderCapId, collateralToken: 'usdc', indexToken: 'btc', long: true, type: 'OPEN_POSITION' },
  { orderCapId: id2, collateralToken: 'usdc', indexToken: 'eth', long: false, type: 'DECREASE_POSITION' }
])
```

### Clear settled market orders
Use after a market order has settled and you need to clear caps on-chain. Implemented on each API as `(..., tx)` builders that mutate a `Transaction` (return type `void`; do not assign the result). Swap `zlpAPI` for `slpAPI` or `usdzAPI` when needed.

```typescript
import { Transaction } from '@mysten/sui/transactions'

const tx = new Transaction()
zlpAPI.clearOpenMarketOrder(orderCapId, 'usdc', 'btc', true, tx)

const txClearDecrease = new Transaction()
zlpAPI.clearDecreaseMarketOrder(orderCapId, 'usdc', 'btc', true, txClearDecrease)
```

### Staking
```typescript
// Stake LP tokens
const tx = zlpAPI.stake(['lpCoinObjectId'], BigInt(1_000_000), poolId)

// Stake using a pre-processed coin object
const tx = zlpAPI.stakeCoinObject(lpCoinObject, poolId, tx)

// Unstake
const tx = zlpAPI.unstake(
  credentials,       // IZLPCredential[] from getStaked()
  BigInt(1_000_000),
  poolId
)

// Unstake returning coin objects (for PTB composition)
const coins = zlpAPI.unstakeToCoins(credentials, BigInt(1_000_000), poolId, tx)

// Withdraw from staking vault (PTB)
const coin = zlpAPI.withdrawFromVaultPtb(poolId, credentialId, BigInt(1_000_000), tx)

// Claim staking rewards (PTB)
const rewardCoin = zlpAPI.claimRewardsPtb(poolId, credentialId, tx)
```

### Referral
```typescript
const tx = zlpAPI.addReferral('referrerAddress')
```

---

## ZLPAPI - ZLP-SPECIFIC METHODS

ZLP has lootbox and vesting reward distribution features not available in SLP/USDZ.

### Lootbox (V1)
```typescript
// Admin: issue lootboxes to users
zlpAPI.adminIssueLootbox(
  'usdc',                 // coin
  [1, 2, 3],              // tiers
  ['addr1', 'addr2'],     // beneficiaries
  [1000, 2000],           // amounts
  tx
)

// User: open a lootbox to claim reward
const tx = zlpAPI.openLootbox('usdc', lootboxObjectId)
```

### Lootbox V2 (with metadata)
```typescript
// Admin: issue lootboxes with title/description
zlpAPI.adminIssueLootboxV2(
  'usdc',
  [1, 2],
  ['addr1', 'addr2'],
  [1000, 2000],
  ['Reward Title'],       // titles
  ['Reward description'], // descriptions
  tx
)

// User: open a V2 lootbox
const tx = zlpAPI.openLootboxV2('usdc', lootboxObjectId)
```

### Vesting Lootbox V2 (locked + unlocked rewards)
```typescript
// Admin: issue vesting lootboxes
zlpAPI.adminIssueVestingLootboxV2(
  'usdc',
  ['addr1', 'addr2'],    // beneficiaries
  [500, 1000],           // unlockedAmounts: immediately claimable
  [1500, 3000],          // lockedAmounts: vested over time
  [30 * 24 * 3600 * 1000, 60 * 24 * 3600 * 1000],  // lockDurationsMs
  tx
)

// User: claim unlocked (immediately available) portion
const tx = zlpAPI.claimUnlockedV2('usdc', vestingLootboxObjectId)

// User: claim vested (after lock duration) portion
const tx = zlpAPI.claimVestedV2('usdc', vestingLootboxObjectId)

// User: destroy an empty vesting lootbox
const tx = zlpAPI.destroyVestingLootboxV2('usdc', vestingLootboxObjectId)
```

### Prize Pool
```typescript
// Deposit tokens into the prize pool
const tx = zlpAPI.depositToPrizePool('usdc', ['coinObjectId'], 1_000_000)

// Admin: withdraw from prize pool (SDK uses this method name even though deposit uses depositToPrizePool)
const tx = zlpAPI.withdrawFromPricePool('usdc', 1_000_000)
```

---

## SLPAPI - SLP-SPECIFIC METHODS

### Cumulative APR (DataAPI)
```typescript
// SLP-only: get cumulative APR
const apr = await slpDataAPI.getCumulativeApr()  // returns number
```

### S-Card (NFT trading discount)
```typescript
import { KioskClient, KioskOwnerCap } from '@mysten/kiosk'

// Claim tokens from S-Card NFT
const tx = slpAPI.claimTokenFromSCard(
  'usdc',
  ['coinObjectId'],
  kioskClient,    // KioskClient instance
  kioskCap,       // KioskOwnerCap
  scardObjectId   // S-Card object ID
)

// Open position with S-Card discount
const tx = await slpAPI.openPositionWithSCardV2(
  'usdc', 'btc', BigInt(1_000_000), BigInt(100_000), ['coinObjectId'],
  true, BigInt(50_000), 30_000, 1.5,
  false, false, 0.003, 0.5, BigInt(500),
  kioskClient, kioskCap, scardObjectId
)

// Open position with pre-split coin + S-Card
const tx = await slpAPI.openPositionWithCoinAndSCardV2(
  'usdc', 'btc', BigInt(1_000_000), coinObject,
  true, BigInt(50_000), 30_000, 1.5,
  false, false, 0.003, 0.5, BigInt(500),
  kioskClient, kioskCap, scardObjectId
)

// Decrease position with S-Card discount
const tx = await slpAPI.decreasePositionWithSCardV2(
  pcpId, 'usdc', 'btc', BigInt(1_000_000), true,
  30_000, 1.5, false, false, false, 0.003, 0.5,
  kioskClient, kioskCap, scardObjectId
)

// Batch decrease with S-Card
const tx = await slpAPI.decreaseMultiPositionsWithSCardV2(
  positions, kioskClient, kioskCap, scardObjectId
)
```

---

## USDZAPI

Use `SDK.createUSDZAPI(...)` when you trade the USDZ market. Same shared transaction helpers as **SHARED TRANSACTION METHODS**; `@zofai/zo-sdk` does not expose extra USDZ-only entry points besides what the LP table already flags (USDZ skips ZLP lootbox or vesting, and skips SLP S-Card/APR helpers).

---

## SHARED DATA METHODS (ZLP / SLP / USDZ DataAPI)

All DataAPI types expose the same methods. Replace `zlpDataAPI` with `slpDataAPI` or `usdzDataAPI`.

### Market & Vault Data
```typescript
const market = await zlpDataAPI.valuateMarket()
// → { marketCap, price, supply, apr, vaultPrices }

const info    = await zlpDataAPI.getMarketInfo()
const vault   = await zlpDataAPI.getVaultInfo('usdc')
// → { liquidity, reservedAmount, enabled, weight, ... }

const symbol  = await zlpDataAPI.getSymbolInfo('btc', true /* long */)
// → { objectId, openingSize, accFundingRate, fundingFeeModel, ... }

const config  = await zlpDataAPI.getSymbolConfig('btc', true)
// → { id, max_opening_size, instant_exit_fee_config, ... }

const impact  = await zlpDataAPI.getPriceImpactConfig('btc')
// → { enabled, baseSpreadRate, maxDynamicSpreadRate, maxOiLong, maxOiShort, referenceSize }
```

### Fee Estimation
```typescript
const fees = await zlpDataAPI.calculateSwapFeeBreakdown('usdc', 'sui', 100 * 1e6)
// → { swapValue, totalVaultsValue,
//     rebaseFeeInRate, rebaseFeeInValue,
//     rebaseFeeOutRate, rebaseFeeOutValue,
//     swapImpactFeeValue, emaVolatilityFeeValue,
//     totalFeeValue, totalFeeRate }

const fundingRate   = await zlpDataAPI.fundingFeeRate('btc', true)
const rebaseRate    = await zlpDataAPI.rebaseFeeRate('usdc', true /* increase */, 1_000_000)
const reservingRate = await zlpDataAPI.reservingFeeRate('usdc', 1_000_000)
const posConfig     = await zlpDataAPI.getPositionConfig('btc', true)
// → { decreaseFeeBps, liquidationBonus, maxLeverage, minCollateralValue }
```

### Positions & Orders
```typescript
const caps      = await zlpDataAPI.getPositionCapInfoList(ownerAddress)
// → [{ positionCapId, symbol0, symbol1, long }]

const positions = await zlpDataAPI.getPositionInfoList(caps, ownerAddress)
// → [{ id, owner, collateralToken, indexToken, collateralAmount, positionSize,
//       long, unrealizedPnl, liquidationPrice, closed, openTimestamp, ... }]

const orderCaps = await zlpDataAPI.getOrderCapInfoList(ownerAddress)
const orders    = await zlpDataAPI.getOrderInfoList(orderCaps, ownerAddress)

// All open positions on the market
const allPositions = await zlpDataAPI.getOpenPositions(50 /* batchSize */, 'sui')

const history = await zlpDataAPI.getHistory(
  traderAddress, 1, 20,
  'OPEN_POSITION', // orderType filter (optional)
  'btc'            // symbol filter (optional)
)
// → { histories: [...], pagination: { total, page, limit, pages } }
```

### Staking Data
```typescript
const staked = await zlpDataAPI.getStaked(ownerAddress)
// → { credentials: [...], amount: bigint, claimable: bigint }

const pool = await zlpDataAPI.getStakePool()
// → { id, enabled, stakedAmount, reward, accRewardPerShare, lockDuration, startTime, endTime }

// V2 staking data
const poolV2  = await zlpDataAPI.getStakePoolV2()
const stakedV2 = await zlpDataAPI.getStakedV2(ownerAddress)
```

### Oracle Prices
```typescript
const feed  = await zlpDataAPI.getOraclePrice('btc')
const price = feed.getPriceUnchecked().getPriceAsNumberUnchecked()

const feeds = await zlpDataAPI.getOraclePrices(['btc', 'eth', 'sui'])

const unsub = await zlpDataAPI.subOraclePrices(['btc', 'sui'], (feed) => {
  console.log('Price update:', feed)
})
// Later, when teardown runs: unsub(); do not call immediately after subscribing or callbacks will never run

// Initialize oracle update transaction (required before on-chain price reads)
const tx = await zlpDataAPI.initOracleTxb(['btc', 'eth'])
```

### Referral
```typescript
const hasRef = await zlpDataAPI.hasReferral(address)
const refData = await zlpDataAPI.getReferralData(address)
```

---

## COMPLETE PATTERNS

### Swap with fee estimation & slippage
```typescript
async function swap(api: typeof zlpAPI, fromToken: string, toToken: string,
  fromAmountAtomic: number, coins: string[], slippageBps = 50) {
  const fees = await api.dataAPI.calculateSwapFeeBreakdown(fromToken, toToken, fromAmountAtomic)
  const feed = await api.dataAPI.getOraclePrice(toToken)
  const toPrice = feed.getPriceUnchecked().getPriceAsNumberUnchecked()
  const toDecimals = 9 // SUI=9, USDC=6, BTC=8 - adjust per token
  const netUsd = fees.swapValue - fees.totalFeeValue
  const expectedOut = (netUsd * 10 ** toDecimals) / toPrice
  const minAmountOut = Math.floor(expectedOut * (1 - slippageBps / 10_000))
  return api.swap(fromToken, toToken, BigInt(fromAmountAtomic), coins, minAmountOut)
}
```

### Open, monitor, and close a position
```typescript
// 1. Open market order
const tx = await zlpAPI.openPositionV2(
  'usdc', 'btc', BigInt(1_000_000), BigInt(100_000), ['coinId'],
  true, BigInt(50_000), currentIndexPrice, currentCollateralPrice,
  false, false, 0.003, 0.5, BigInt(500)
)

// 2. After execution, list user's positions
const caps      = await zlpAPI.getPositionCapInfoList(ownerAddress)
const positions = await zlpAPI.getPositionInfoList(caps, ownerAddress)
const pos       = positions.find(p => p.indexToken === 'btc' && p.long)

// 3. Close the entire position
const closeTx = await zlpAPI.decreasePositionV2(
  pos!.id, pos!.collateralToken, pos!.indexToken,
  BigInt(pos!.positionAmount), pos!.long,
  currentIndexPrice, currentCollateralPrice,
  false, false, false, 0.003, 0.5
)
```

### Deposit then stake LP in the same PTB
```typescript
const tx = new Transaction()
const lpCoin = await zlpAPI.depositPtb('usdc', ['coinId'], 1_000_000, 0, undefined, sender, tx)
zlpAPI.stakeCoinObject(lpCoin, poolId, tx)
// sign and execute tx
```

### ZLP: Issue and claim vesting rewards
```typescript
// Admin issues vesting lootboxes
const adminTx = new Transaction()
zlpAPI.adminIssueVestingLootboxV2(
  'usdc',
  [recipientAddress],
  [500_000],              // immediately unlocked
  [1_500_000],            // locked
  [30 * 24 * 3600 * 1000], // 30-day lock
  adminTx
)

// User claims unlocked portion immediately
const claimTx = zlpAPI.claimUnlockedV2('usdc', vestingLootboxId)

// After lock expires, claim vested tokens
const vestTx = zlpAPI.claimVestedV2('usdc', vestingLootboxId)
```

---

## KEY RULES

- **Amounts**: atomic units always. USDC = 6 dec (1 USDC = `1_000_000`). SUI = 9 dec. BTC = 8 dec.
- **bigint vs number**: `size`, `collateralAmount`, `reserveAmount`, `relayerFee`, stake amounts → `bigint`. Prices, fee rates, vault liquidity → `number`.
- **Market order slippage**: `pricesSlippage: 0.003` (0.3%), `collateralSlippage: 0.5`. Limit orders: `pricesSlippage: 0`.
- **Tokens**: lowercase symbols (`'usdc'`, `'sui'`, `'eth'`, `'btc'`, `'usdt'`).
- **V2 methods**: prefer `openPositionV2` / `decreasePositionV2` / `decreaseMultiPositionsV2` over V1 equivalents.
- **depositWithPtb**: only on ZLP and SLP (`USDZAPI` has no `depositWithPtb` in the published typings).
- **clearOpenMarketOrder** / **clearDecreaseMarketOrder**: pass a `Transaction`; these return `void` and append to that PTB (compare with `cancelOrder`, which returns a `Transaction`).
- **Error handling**: wrap all async SDK calls in try/catch.

---

Now help the user with their zo-sdk task.
