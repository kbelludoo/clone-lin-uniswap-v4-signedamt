# clone-lin-uniswap-v4-signedamt

Experimental LIN clone of Uniswap v4 `SqrtPriceMath.getAmount0Delta` /
`getAmount1Delta` with signed liquidity (uint64-scale Q16 leftover).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_signedamt/`, `make uniswap-v4-signedamt-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_signedamt.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Sqrt prices and signed liquidity are function arguments.

## What this is not

- Not mainnet uint160 Q64.96 Uniswap v4 SqrtPriceMath parity
- Yul assembly, `mulmod`, `uint128`, `uint256`, `int128`, `int256`, FullMath, UnsafeMath, FixedPoint96.Q96, `unchecked`, SafeCast.toInt256 are **not executed**
- Unsigned getAmount0Delta leftover, unsigned getAmount1Delta leftover, next-from-input/output, FullMath, UnsafeMath, TickMath, TickBitmap, BitMath, LPFeeLibrary, ProtocolFeeLibrary, ParseBytes, SwapMath and LiquidityMath are cloned separately
- `sa<=0`, `sb<=0`, `L==0`, INT64_MIN and product overflow fail-close
- Upstream Solidity is **hash-pinned, not vendored** (MIT)

## Specified leftover

- `L>0` (add) returns `-ceil(unsigned Q16 amount)`
- `L<0` (remove) returns `+floor(unsigned Q16 amount)`
- Dust 1-tick at L=1000: adder pays 1, remover receives 0 (protocol-favoring rounding)
- Exact range 1.0→4.0 at L=1000: adder pays 500 token0 / 1000 token1

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/SqrtPriceMath.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `0b706ba1397d9f489cfbda35598cd82848318d1b` SHA-256 `42440c21bbab86c7eed4716b281ed5ca281cf14af8b5e06dc6dc3bc6864bcfdf`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
