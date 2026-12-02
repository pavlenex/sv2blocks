# sv2blocks

Tracks Bitcoin blocks mined with Stratum V2. The new blocks are also posted on X by [@sv2blocks](https://x.com/sv2blocks) and can be tracked on [Telegram](https://t.me/+LZeFAU3jydQxZGY0).

## Run locally

Use Node.js 22.12 or newer.

```sh
npm ci
npm run data:update
npm run dev
```

For offline development, `npm run data:sample` generates sample data. Run `npm run data:update -- --rescan` when switching back to real blocks. Use `npm run check` to run the type check and tests.

## Block detection

A block matches automatically when its coinbase has a configured tag or its pool is listed in [sv2blocks.config.json](sv2blocks.config.json). Coinbase tags are self-reported.

Job Declaration Protocol (JDP) blocks (where the miner builds the block template rather than the pool) are detected automatically from the `Sv2/<pool_tag>/<miner_tag>/` coinbase convention (see [stratum#2141](https://github.com/stratum-mining/stratum/discussions/2141), case-insensitive `sv2` or `v2` prefix with a non-empty `miner_tag`). Add confirmed blocks with unrecognized tags to `include`, false matches to `exclude`, and manually confirmed JDP blocks (with optional miner tag) to `jdp` in [data/overrides.json](data/overrides.json). DMND block 955,318 (`GM`) is included manually. Changes take effect on the next data update.

[MIT license](LICENSE)
