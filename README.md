# zo-skills

Claude Code skills for building on [ZO Finance](https://zofai.io) (perpetual DEX on Sui).

## Skills

### `zo-sdk-trading-skills`

A Claude skill that provides expert guidance for the `@zofai/zo-sdk` package. Covers all major APIs for interacting with ZO Finance on Sui mainnet.

**Capabilities:**
- Setup & initialization (ZLPAPI, SLPAPI, USDZAPI, and their DataAPI variants)
- Deposits, withdrawals, and swaps (including `depositWithPtb` where the LP supports it)
- Opening and closing perpetual positions (market, limit, IOC orders)
- Leverage adjustment (pledge/redeem collateral)
- Order management (cancel single or multi orders, clear settled market-order caps)
- Staking and unstaking LP tokens
- ZLP-specific: lootboxes, vesting rewards, prize pool
- SLP-specific: cumulative APR, S-Card NFT discounts
- DataAPI: market data, fee estimation, oracle prices, position/order queries, referrals

## Usage

To use a skill, add the skill file to your Claude Code project or reference it in your session.

```
/zo-sdk-trading-skills
```

## Related

- [ZO Finance](https://zofai.io)
- [@zofai/zo-sdk](https://www.npmjs.com/package/@zofai/zo-sdk)
- [Sui Network](https://sui.io)
