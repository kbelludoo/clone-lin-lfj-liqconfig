# clone-lin-lfj-liqconfig

Experimental LIN clone of Trader Joe / LFJ Liquidity Book `LiquidityConfigurations`
(uint64-scale leftover of `encodeParams`/`decodeParams` as 16+16+16 pack
`id | distY<<16 | distX<<32`, leftover of `[0-24:id][24-88:distributionY][88-152:distributionX]`,
and `getAmountsAndId` as `floor(amount*dist/10000)`, leftover of Yul
`div(mul(x, dist), PRECISION)` with `PRECISION=1e18`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/lfj_liqconfig/`, `make lfj-liqconfig-proof`).

## What this is

Original LIN (`src/lin_lfj_liqconfig.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Operands are function arguments.

## What this is not

- Not mainnet bytes32 / uint256 / uint64 / uint24 / uint128 / Yul / PackedUint128Math / Encoded / PRECISION=1e18 / type(uint152).max parity
- Host Yul `div(mul)` and packed `bytes32` config are **not executed**
- PackedUint128Math leftover, Encoded leftover, BipsLibrary leftover, FeeHelper leftover and PositionInfo leftover are cloned separately
- Dist > 10000, id > 65535, uint24 id, WAD-scale operands, config > 2^48-1 and negatives fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `encode(10000, 0, 8)` unpacks `dx=10000 dy=0 id=8`
- `100%` of `10000` token X is `10000`; `0%` of token Y is `0`
- `30 bps` of `10000` is `30`
- dust `9999` at `1 bp` floors to `0` rem `9999`
- `50/50` of `10000` is `5000` / `5000`
- `25/75` of `8000` is `2000` / `6000`
- packed amounts `(1000, 2000)` with 100% X / 0% Y yield `(1000, 0)`
- reconstruction identities hold on specified vectors
- WAD / negatives / uint24 / dist>10000 / config bit 48 fail-close

## Upstream pin

- Repo: [lfj-gg/joe-v2](https://github.com/lfj-gg/joe-v2) `src/libraries/math/LiquidityConfigurations.sol`
- Commit: `067c6ccf5b8ff1526d03fa3e4c65ec45d01c1f73`
- Blob: `263db31acd3729933268d975a7c4becb180edb3a` SHA-256 `f9a185682b43b2404e4c54e53d1f5c0b53fb4fa8131d10f3f192d19146fb2be4`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
