# Fix Files

These files contain the corrected versions of the vulnerable source files from `solana-developers/program-examples/tokens/token-swap/anchor/`.

## Files

### `swap_exact_tokens_for_tokens.rs`
**Fixes Finding 1 + Finding 2:**
- **Lines ~80-100:** Corrected the `!swap_a` branch to properly transfer `input` B tokens from trader→pool and `output` A tokens from pool→trader (was reversed)
- **Line ~115:** Fixed invariant check to use `pool_account_a.amount * pool_account_b.amount` instead of `pool_account_a.amount * pool_account_a.amount`

### `deposit_liquidity.rs`
**Fixes Finding 3:**
- **Lines ~30-50:** Changed ratio computation from `pool_a * pool_b` (product) to `pool_a / pool_b` (proper ratio) for proportional deposit calculation

## How to Apply

Replace the files in `tokens/token-swap/anchor/programs/token-swap/src/instructions/` with these corrected versions.
