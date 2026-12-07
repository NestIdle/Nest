# Nest

Non-custodial yield vaults on Robinhood Chain. Every depositor gets an isolated vault that only their wallet controls, earning from Morpho lending and Uniswap V3 liquidity.

Live site: https://www.nestidle.xyz

## Contracts (Robinhood Chain, id 4663)

| Contract | Address |
| --- | --- |
| Nest Vault Factory | `0xA21c00958DC35176b1BFD2288Cf412015Ebe3cdA` |
| MorphoStrategy | `0x34D874c88de578cd9F50D72e07F2f0B7043C8AAc` |
| LPStrategy | `0xFe8deDfF254150f8194f9D0680e39c3093E247bB` |
| $NEST token | `0x1B196B8857d45257e16B350eE7F8Cd47775A50BA` |

Factory and strategy source is verified on Sourcify (exact match). The contracts are not upgradeable. Strategy approvals, cap changes and executor rotation wait out a 2-day timelock.

## $NEST

$NEST launched on the Pons bonding curve. Vaults earn airdrop points ($1 deposited = 10 points, time-weighted while funds stay deposited). The top 50 of the leaderboard share 10,000,000 $NEST by rank, and every eligible point converts at 1 point = 100 $NEST.

100% of $NEST creator fees go to buybacks and refilling the reward pool.

## This repo

Static site. `index.html` is the whole app (no build step), `img/` holds the artwork and icons, and `terms.html`, `privacy.html`, `risk.html`, `docs.html`, `blog.html` are redirect pages to the matching in-app views.

Deploy: drag the folder (or a zip of it) onto Vercel Drop to Deploy, project `nest`.

## Facts

- 0% protocol fee: no deposit, withdrawal or performance fee. Users pay only Robinhood Chain gas.
- Six profiles: Conservative, Cautious, Balanced, Growth, Advanced, Aggressive. Deployment caps 20/35/50/65/80/95%.
- Minimum deposit: 0.001 ETH or 1 USDG.
- Withdrawals can never be paused. Pausing new deposits is the only instant admin action.
- Yield is variable and never guaranteed.

Built by Quiver.
