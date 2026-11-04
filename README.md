# SimpleSwap

Minimal automated market maker (constant-product AMM) in Solidity, with a Next.js frontend. Built on [Scaffold-ETH 2](https://scaffoldeth.io).

**Live demo:** https://simple-swap-amm-nextjs.vercel.app (Sepolia testnet)

## Contracts

| Contract | Description |
| --- | --- |
| `SimpleSwap` | Liquidity pools and swaps between two ERC20 tokens. It is also the LP token (inherits `ERC20`). |
| `TokenFactory` | Mintable ERC20 used to create the test tokens. |
| `ISimpleSwap` | Interface with the public functions. |

Main functions:

- `addLiquidity` / `removeLiquidity`: deposit a token pair at the optimal ratio and mint LP tokens, or burn them to withdraw a proportional share of the reserves.
- `swapExactTokensForTokens`: swap an exact input amount, with a minimum output amount.
- `getPrice` and `getAmountOut`: current price and swap estimate from the reserves (`amountOut = amountIn * reserveOut / (reserveIn + amountIn)`, no fee).

Every state-changing function validates its inputs, the reserves and a `deadline`.

### Sepolia deployments

| Contract | Address |
| --- | --- |
| BOOKE token | [`0x3b6BEcE5Ec2Ac59c073B085D32D0962E2911bae8`](https://sepolia.etherscan.io/address/0x3b6BEcE5Ec2Ac59c073B085D32D0962E2911bae8) |
| MIAMI token | [`0xf622c8a6634BC87C9cE4eC40C4Cf6Fccf257c9A1`](https://sepolia.etherscan.io/address/0xf622c8a6634BC87C9cE4eC40C4Cf6Fccf257c9A1) |
| SimpleSwap | [`0xb4E6d982Bb76c02a510B2144e810470bd08616Bb`](https://sepolia.etherscan.io/address/0xb4E6d982Bb76c02a510B2144e810470bd08616Bb) |

## Structure

```
packages/
  hardhat/   Contracts, deploy scripts and tests
  nextjs/    Frontend (Next.js, wagmi, viem)
```

## Run locally

Requires Node.js 20+ and Yarn.

```bash
yarn install
yarn chain     # local Hardhat node
yarn deploy    # deploy the contracts to it
yarn start     # frontend at http://localhost:3000
```

## Tests

```bash
yarn hardhat:test
```

Hardhat and Chai tests for `SimpleSwap` and `TokenFactory` (18 tests). `yarn workspace @se-2/hardhat coverage` reports coverage.

## License

MIT
