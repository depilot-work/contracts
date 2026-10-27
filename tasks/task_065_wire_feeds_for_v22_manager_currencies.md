# task_065 — Wire oracle feeds for the currencies of the v2.2 managers (USDS, PYUSD, USDe, PENDLE; decide SKY, 1INCH, XAUt)

Origin: quality finding `qa-workspace/quality/findings/2026-10-23-v22-managers-hold-pools-in-currencies-the-oracle-cannot-price.md` (S2).

## Symptom

The v2.2 managers created on 2026-10-22 are operated by our operator `0xD5228C948036eBe777b95f0124548882cbEF05d2`
(`authorized: true`) and driven by the LP autopilot (stablelp-ui task_193). Several of their configured pool
currencies have no feed in the network's `ChainlinkPriceOracle`. Since task_053 the operator can neither swap nor add
liquidity for such a currency, so recenter, move and allocate in those pools fail closed.

## Evidence (`oracle_status`, envelop-mcp-lp 1.4.0, source `lens`, 2026-10-23)

| Chain | Manager | Currency | on-chain `aggregator` | Chainlink USD feed on that chain (reference-data-directory, 2026-10-23) |
|---|---|---|---|---|
| 1 | `0x66607df8a51965C7C2fC7ddA8BEf1B8b95C85991`, `0x8330c4BFB80a4016246Ece8120668AAE230577d0` | USDS `0xdC035D45d973E3EC169d2276DDab16f1e407384F` | `0x0` | USDS / USD `0xfF30586cD0F29eD462364C7e81375FC0C71219b1`, published hb 82800, dec 8 |
| 1 | both | PYUSD `0x6c3ea9036406852006290770BEdFcAbA0e23A0e8` | `0x0` | PYUSD / USD `0x8f1dF6D7F2db73eECE86a18b4381F4707b918FB1`, hb 86400, dec 8 |
| 1 | `0x8330…` | USDe `0x4c9EDD5852cd905f086C759E8383e09bff1E68B3` | `0x0` | USDe / USD `0xa569d910839Ae8865Da8F8e70FfFb0cBA869F961`, hb 82800, dec 8 |
| 1 | `0x6660…` | SKY `0x56072C95FAA701256059aa122697B133aDEd9279` | `0x0` | SKY / USD `0xee10fE5E7aa92dd7b136597449c3d5813cFC5F18`, hb 86400, deviation 2 % |
| 1 | `0x6660…` | 1INCH `0x111111111117dC0aa78b770fA6A738034120C302` | `0x0` | 1INCH / USD `0xc929ad75B72593967DE83E7F7Cda0493458261D9`, hb 86400, deviation 1 % |
| 1 | `0x6660…` | XAUt `0x68749665FF8D2d112Fa859AA293F07A622782F38` | `0x0` | XAU / USD `0x214eD9Da11D2fbe465a6fc601a91E62EbEc1a0D6`, hb 86400 (base-asset feed) |
| 42161 | `0xd9c9b719a2ce51ac71996109C6f08d3e37597de8` | PENDLE `0x0c880f6761F1af8d9Aa9C466984b80DAb9a8c9e8` | `0x0` | PENDLE / USD `0x66853E19d73c0F9301fe099c324A1E9726953433`, hb 86400, dec 8 |
| 42161 | `0xd9c9…` | ESP `0x3b8db18e69d6686Ad9371A423aFe3Dd1065C94f1` | `0x0` | none, out of scope |

Live positions in these currencies:
- `0x6660…` USDT/USDS fee 5, ticks [276215, 276415], salt `0xb7b71c7a…`;
- `0xd9c9…` ETH/PENDLE fee 3000, ticks [64380, 76380], salt `0xd6dde171…`.

Config on `origin/master` (`ed4f5c3`): none of these are in `script/oracle_tokens/1.json` or
`script/oracle_tokens/42161.json`, and `script/oracle_feeds.json` has no USDS/PYUSD/USDe/SKY/1INCH/XAU rows for `"1"`
and no PENDLE for `"42161"`.

## Root cause

The oracle is shared per chain and was wired on 2026-09-08…09-12 for the currency set of that time. The v2.2 managers
were created with a wider pool set, and the operator was assigned without extending the oracle first.

## What to do

1. `script/oracle_feeds.json`: add rows using the file's own rule, `heartbeat = publishedHeartbeat + min(2 ×
   publishedHeartbeat, 900)`. Re-verify every aggregator and published heartbeat against the reference-data-directory
   JSON when you write them, as the file's comment requires.
   - `"1"`: `USDS` (82800 → 83700), `PYUSD` (86400 → 87300), `USDe` (82800 → 83700); `XAU` only if (3) says yes.
   - `"42161"`: `PENDLE` (86400 → 87300).
2. `script/oracle_tokens/1.json` and `42161.json`: add the token addresses with the symbol key and the token's own
   ERC-20 decimals, read on-chain (`symbol()` / `decimals()`). Do not take them from this task: USDS 18, PYUSD 6,
   USDe 18, XAUt 6, PENDLE 18 are expected, not verified.
3. **Owner decision before wiring SKY, 1INCH, XAUt.** Their feeds update on 1–2 % deviation or 24 h, while
   `maxSpotDeviationBps` is 40 on mainnet. This is the cbBTC lesson in this repo (147 bps drift on a 24 h feed): the
   gate would read feed lag as pool skew and stay closed much of the time. Options: wire them and accept fail-closed,
   or remove those pools from `0x6660…` (owner action on the manager). XAUt on XAU/USD is the same trade as WBTC on
   BTC/USD, so state it in the `_comment`.
4. Owner runs `script/SetOracleFeeds.s.sol` for chains 1 and 42161. The operator cannot do this, it is owner-only.
5. `test/SetOracleFeeds.t.sol` lints the heartbeat pad, and it must stay green.

## How to verify

- `oracle_status` for `0x66607df8a51965C7C2fC7ddA8BEf1B8b95C85991` (1) and `0xd9c9b719a2ce51ac71996109C6f08d3e37597de8`
  (42161): USDS, PYUSD, USDe and PENDLE have a non-zero `aggregator` and the padded `heartbeat`.
- `propose_recenter` on salt `0xb7b71c7a…` (chain 1) and `0xd6dde171…` (chain 42161) builds a plan without a
  missing-feed revert.
- lp-monitor closes its 🔴 "no feed" for USDS (1) and PENDLE (42161).
- `forge test --match-path test/SetOracleFeeds.t.sol -vvv` green.

## Done (2026-10-27, branch `task/065-wire-v22-feeds`)

Every feed below was re-read on 2026-10-27 from the reference-data-directory JSON and on-chain (`description()`,
`decimals()`, `latestRoundData()`); token `symbol()`/`decimals()` read on-chain and match the expectations above.

| Chain | Token | Feed | published hb → written | deviation | Wired |
|---|---|---|---|---|---|
| 1 | USDS (18) | USDS / USD | 82800 → 83700 | 0.3 % | yes |
| 1 | PYUSD (6) | PYUSD / USD | 86400 → 87300 | 0.3 % | yes |
| 1 | USDe (18) | USDe / USD | 82800 → 83700 | 0.5 % | yes |
| 1 | XAUt (6) | XAU / USD | 86400 → 87300 | 0.3 % | yes, symbol `XAU` |
| 1 | SKY (18) | SKY / USD | 86400 → 87300 | 2 % | feed row only |
| 1 | 1INCH (18) | 1INCH / USD | 86400 → 87300 | 1 % | feed row only |
| 42161 | PENDLE (18) | PENDLE / USD | 86400 → 87300 | 0.5 % | yes |

Dry run of `SetOracleFeeds.s.sol` as the oracle owner `0x13B9cBcB46aD79878af8c9faa835Bee19B977D3D`: chain 1 writes 4,
16 already current; chain 42161 writes 1, 14 already current. `test/SetOracleFeeds.t.sol` 8/8.

### Why SKY and 1INCH stay unwired, and why a looser tolerance does not help

Live oracle tolerances (2026-10-27): chain 1 `0xa5A1…8f29` swap 100 / spot 40 / mid 10 bps; chain 42161
`0x4F59…e2D` 100 / 45 / 10. They are **one value per oracle contract**: `ChainlinkPriceOracle` has no per-pool or
per-currency tolerance. The only per-manager knob is `setPriceOracle`, which swaps the whole oracle for every pool of
that manager.

Pool spot vs feed-implied price, one snapshot 2026-10-27:

| Pool (manager) | fee | deviation |
|---|---|---|
| USDT/USDS (`0x6660`, `0x8330`) | 0.05 bp | −4 bps |
| PYUSD/USDS | 0.05 bp | −2 bps |
| USDe/USDC (`0x8330`) | 0.25 bp | −1 bps |
| ETH/PENDLE (`0xd9c9`, 42161) | 0.3 % | −26 bps |
| WBTC/XAUt (`0x6660`) | 0.3 % | −49 bps |
| WBTC/SKY (`0x6660`) | 1 % | −115 bps |
| 1INCH/wstETH (`0x6660`) | 1 % | +85 bps |

A 1 % pool's price legitimately sits anywhere within about ±1 % of the market (arbitrage does not pay inside the fee),
and the SKY and 1INCH feeds lag up to 2 % and 1 % before they update. To keep those two pools open an operator spot
tolerance would need ≈ 200–300 bps, and the swap check (θ = 100 bps, which a 1 % pool's fee alone uses up) would need
the same. Applied through a dedicated oracle on `0x6660` that would also loosen its liquid ETH/USDC, ETH/USDT and
WBTC pools — the H-1 skew-and-add loss scales with the spot tolerance — so it is not offered. Those two pools stay
owner-only (the owner bypasses the oracle); nothing is held in them today.

If per-pool tolerances are wanted, that is a new oracle version (a per-`PoolId` spot/swap override, owner-set and
capped by `MAX_DEVIATION_CAP`), redeployed and pointed at by `setPriceOracle` on every manager — a separate task.

### Owner runbook

```bash
cd uniswap-smart-wallet
# chain 1: USDS, PYUSD, USDe, XAUt
forge script script/SetOracleFeeds.s.sol --rpc-url mainnet \
  --sender 0x13B9cBcB46aD79878af8c9faa835Bee19B977D3D --account <oracle-owner-keystore> --broadcast
# chain 42161: PENDLE
forge script script/SetOracleFeeds.s.sol --rpc-url arbitrum \
  --sender 0x13B9cBcB46aD79878af8c9faa835Bee19B977D3D --account <oracle-owner-keystore> --broadcast
```

Equivalent raw calls (`setFeed(address currency, address aggregator, uint32 heartbeat, uint8 tokenDecimals)`):

```
1     0xa5A1fF40a1F89F26Db124DC56ad6fD8aBb378f29  setFeed(0xdC035D45d973E3EC169d2276DDab16f1e407384F, 0xfF30586cD0F29eD462364C7e81375FC0C71219b1, 83700, 18)
1     0xa5A1fF40a1F89F26Db124DC56ad6fD8aBb378f29  setFeed(0x6c3ea9036406852006290770BEdFcAbA0e23A0e8, 0x8f1dF6D7F2db73eECE86a18b4381F4707b918FB1, 87300, 6)
1     0xa5A1fF40a1F89F26Db124DC56ad6fD8aBb378f29  setFeed(0x4c9EDD5852cd905f086C759E8383e09bff1E68B3, 0xa569d910839Ae8865Da8F8e70FfFb0cBA869F961, 83700, 18)
1     0xa5A1fF40a1F89F26Db124DC56ad6fD8aBb378f29  setFeed(0x68749665FF8D2d112Fa859AA293F07A622782F38, 0x214eD9Da11D2fbe465a6fc601a91E62EbEc1a0D6, 87300, 6)
42161 0x4F59E6454462C9d3851D4B4126DC200FE6209e2D  setFeed(0x0c880f6761F1af8d9Aa9C466984b80DAb9a8c9e8, 0x66853E19d73c0F9301fe099c324A1E9726953433, 87300, 18)
```

Not covered: ESP (42161) and chain 130's `0x9151…`/`0x15D0…` — Chainlink publishes no USD feed for them.
