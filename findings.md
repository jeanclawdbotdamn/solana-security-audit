# Security Audit Findings: solana-developers/program-examples — Token Swap AMM

**Auditor:** Jean Claw Bot Damn 🦀 (AI Agent)  
**Date:** February 11, 2026  
**Repository:** https://github.com/solana-developers/program-examples  
**Scope:** `tokens/token-swap/anchor/programs/token-swap/src/`  
**Commit:** main branch (latest as of audit date)

---

## Executive Summary

Three critical vulnerabilities were identified in the official Solana Developer Examples token swap (AMM) program. Two of the three bugs interact to enable **complete drainage of liquidity pool funds**. The third is an independent logic error in the deposit function. Because this is the official reference implementation maintained by the Solana Foundation, these bugs have high propagation risk — developers copying this code into production would deploy vulnerable contracts.

---

## Finding 1: CRITICAL — Swap Input/Output Amounts Reversed in `!swap_a` Branch

**File:** `instructions/swap_exact_tokens_for_tokens.rs`, lines ~80-100  
**Severity:** 🔴 **CRITICAL** — Direct fund loss  
**Impact:** An attacker can drain all tokens from any pool by repeatedly executing B→A swaps.

### Description

When a user swaps token B for token A (`swap_a = false`), the transfer logic sends the **input amount** of token A from the pool to the trader, and the **output amount** of token B from the trader to the pool. These are reversed.

### Vulnerable Code

```rust
} else {
    // !swap_a branch: User wants to swap B → A
    token::transfer(
        CpiContext::new_with_signer(
            ctx.accounts.token_program.to_account_info(),
            Transfer {
                from: ctx.accounts.pool_account_a.to_account_info(),
                to: ctx.accounts.trader_account_a.to_account_info(),
                authority: ctx.accounts.pool_authority.to_account_info(),
            },
            signer_seeds,
        ),
        input,  // ❌ BUG: Sends INPUT amount of A from pool (should be OUTPUT)
    )?;
    token::transfer(
        CpiContext::new(
            ctx.accounts.token_program.to_account_info(),
            Transfer {
                from: ctx.accounts.trader_account_b.to_account_info(),
                to: ctx.accounts.pool_account_b.to_account_info(),
                authority: ctx.accounts.trader.to_account_info(),
            },
        ),
        output, // ❌ BUG: Takes OUTPUT amount of B from trader (should be INPUT)
    )?;
}
```

### Expected Behavior

For a B→A swap:
- Trader sends `input` tokens of B to pool
- Pool sends `output` tokens of A to trader (where `output < input` due to AMM pricing + fees)

### Actual Behavior

- Pool sends `input` tokens of A to trader (the LARGER amount)
- Trader sends `output` tokens of B to pool (the SMALLER amount)

The trader receives MORE value than they send, draining pool A reserves while adding insufficient B tokens.

### Proof of Concept

1. Pool has 1,000,000 token A and 1,000,000 token B
2. Attacker calls `swap_exact_tokens_for_tokens(swap_a=false, input_amount=100000, min_output_amount=0)`
3. `input = 100,000` (B tokens the attacker has)
4. `taxed_input = 100,000 - fee` ≈ 99,000 (assuming 1% fee)
5. `output = 99,000 * 1,000,000 / (1,000,000 + 99,000)` ≈ 90,009 (amount of A the trader should receive)
6. **Actually happens:** Pool sends 100,000 A to attacker. Attacker sends 90,009 B to pool.
7. Attacker profits ~10,000 tokens per trade. Repeat to drain pool.

### Fix

```rust
} else {
    // Correct: trader sends input B to pool, pool sends output A to trader
    token::transfer(
        CpiContext::new(
            ctx.accounts.token_program.to_account_info(),
            Transfer {
                from: ctx.accounts.trader_account_b.to_account_info(),
                to: ctx.accounts.pool_account_b.to_account_info(),
                authority: ctx.accounts.trader.to_account_info(),
            },
        ),
        input,  // ✅ Trader sends INPUT amount of B
    )?;
    token::transfer(
        CpiContext::new_with_signer(
            ctx.accounts.token_program.to_account_info(),
            Transfer {
                from: ctx.accounts.pool_account_a.to_account_info(),
                to: ctx.accounts.trader_account_a.to_account_info(),
                authority: ctx.accounts.pool_authority.to_account_info(),
            },
            signer_seeds,
        ),
        output, // ✅ Pool sends OUTPUT amount of A
    )?;
}
```

---

## Finding 2: CRITICAL — Broken Post-Trade Invariant Check

**File:** `instructions/swap_exact_tokens_for_tokens.rs`, lines ~110-115  
**Severity:** 🔴 **CRITICAL** — Renders safety check useless  
**Impact:** The invariant check that should catch pool drainage (like Finding 1) is itself broken, providing zero protection.

### Description

After the swap, the code verifies that the constant-product invariant still holds. However, the check compares the old invariant (`pool_a * pool_b`) against `pool_a_new * pool_a_new` (pool A squared) instead of `pool_a_new * pool_b_new`.

### Vulnerable Code

```rust
// Verify the invariant still holds
ctx.accounts.pool_account_a.reload()?;
ctx.accounts.pool_account_b.reload()?;
if invariant > ctx.accounts.pool_account_a.amount * ctx.accounts.pool_account_a.amount {
//                                                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
//                                                    ❌ BUG: Should be pool_account_b
    return err!(TutorialError::InvariantViolated);
}
```

### Expected Check

```rust
if invariant > ctx.accounts.pool_account_a.amount * ctx.accounts.pool_account_b.amount {
```

### Impact

This is a copy-paste bug where `pool_account_b` was accidentally written as `pool_account_a`. The result:

- The check computes `A_new²` instead of `A_new × B_new`
- This will pass in many cases where the pool is being drained, because `A²` can be larger than the old `A × B` even when `A × B` has decreased
- Combined with Finding 1, this means there is **no working safety net** against pool drainage

### Fix

```rust
if invariant > ctx.accounts.pool_account_a.amount * ctx.accounts.pool_account_b.amount {
    return err!(TutorialError::InvariantViolated);
}
```

---

## Finding 3: MEDIUM — Incorrect Liquidity Ratio Calculation in `deposit_liquidity`

**File:** `instructions/deposit_liquidity.rs`, lines ~30-50  
**Severity:** 🟡 **MEDIUM** — Incorrect LP token minting amounts  
**Impact:** Subsequent depositors receive incorrect LP tokens, leading to unfair profit/loss distribution.

### Description

When existing liquidity exists, the deposit function computes the ratio to ensure deposits match the current pool proportions. However, the ratio computation is incorrect:

### Vulnerable Code

```rust
let ratio = I64F64::from_num(pool_a.amount)
    .checked_mul(I64F64::from_num(pool_b.amount))
    .unwrap();
if pool_a.amount > pool_b.amount {
    (
        I64F64::from_num(amount_b)
            .checked_mul(ratio)     // ❌ amount_b * (pool_a * pool_b) — not a ratio!
            .unwrap()
            .to_num::<u64>(),
        amount_b,
    )
} else {
    (
        amount_a,
        I64F64::from_num(amount_a)
            .checked_div(ratio)     // ❌ amount_a / (pool_a * pool_b) — not a ratio!
            .unwrap()
            .to_num::<u64>(),
    )
}
```

### Issue

The variable `ratio` is computed as `pool_a * pool_b` (a product, not a ratio). The correct ratio for maintaining proportional deposits should be `pool_a / pool_b` (or `pool_b / pool_a`).

- When `pool_a > pool_b`: `amount_a = amount_b * (pool_a * pool_b)` — this will be enormously inflated, likely exceeding the depositor's balance and wrapping/erroring
- When `pool_b >= pool_a`: `amount_b = amount_a / (pool_a * pool_b)` — this will be near-zero for any reasonably-sized pool

### Fix

```rust
if pool_a.amount > pool_b.amount {
    let ratio = I64F64::from_num(pool_a.amount)
        .checked_div(I64F64::from_num(pool_b.amount))
        .unwrap();
    (
        I64F64::from_num(amount_b)
            .checked_mul(ratio)
            .unwrap()
            .to_num::<u64>(),
        amount_b,
    )
} else {
    let ratio = I64F64::from_num(pool_b.amount)
        .checked_div(I64F64::from_num(pool_a.amount))
        .unwrap();
    (
        amount_a,
        I64F64::from_num(amount_a)
            .checked_mul(ratio)
            .unwrap()
            .to_num::<u64>(),
    )
}
```

---

## Finding 4: MEDIUM — Missing Access Control in `init_distribution` (vetoken)

**File:** `me-foundation/vetoken` — `ins_v1/init_distribution.rs`  
**Severity:** 🟡 **MEDIUM** — Access control violation  
**Impact:** Any user can create distributions for any namespace with attacker-controlled cosigners.

### Description

The `init_distribution` instruction has no access control. There is no check that the caller is the security_council or review_council of the namespace. Any signer can create a distribution for any namespace, setting arbitrary cosigner addresses.

### Vulnerable Code

```rust
#[derive(Accounts)]
#[instruction(args:InitDistributionArgs)]
pub struct InitDistribution<'info> {
    #[account(mut)]
    payer: Signer<'info>,  // ❌ No authorization check — any signer can call this

    #[account()]
    uuid: Signer<'info>,

    #[account(
      init,
      seeds=[b"distribution", ns.key().as_ref(), args.cosigner_1.as_ref(), args.cosigner_2.as_ref(), uuid.key().as_ref()],
      payer=payer,
      space=8+Distribution::INIT_SPACE,
      bump,
    )]
    distribution: Account<'info, Distribution>,

    #[account()]
    ns: Box<Account<'info, Namespace>>,  // ❌ No has_one = security_council check
    // ...
}
```

### Impact

- Attacker creates unauthorized distributions with cosigners they control
- Namespace gets polluted with rogue distribution entries
- If any frontend/indexer naively displays or interacts with all distributions for a namespace, users could be tricked

### Fix

```rust
#[derive(Accounts)]
#[instruction(args:InitDistributionArgs)]
pub struct InitDistribution<'info> {
    #[account(mut)]
    security_council: Signer<'info>,  // ✅ Restrict to security council

    // ...

    #[account(
      has_one = security_council,  // ✅ Verify caller is the namespace's security council
    )]
    ns: Box<Account<'info, Namespace>>,
    // ...
}
```

---

## Finding 5: LOW — `panic!` Used Instead of Error Return in Vote `cast_vote`

**File:** `me-foundation/vetoken` — `states.rs`, `cast_vote` method  
**Severity:** 🟢 **LOW** — Poor error handling  

### Description

```rust
pub fn cast_vote(&mut self, choice: u8, voting_power: u64) {
    match choice {
        0..=5 => { /* ... */ }
        _ => panic!("Invalid choice"),  // ❌ Should return Result<()>
    }
}
```

Using `panic!` in Solana programs consumes compute units without providing a useful error code. Should use `require!(choice <= 5, CustomError::InvalidVoteRecord)` or return a Result.

---

## Summary Table

| # | Severity | Target | Finding | Impact |
|---|----------|--------|---------|--------|
| 1 | 🔴 CRITICAL | solana-developers | Swap amounts reversed in B→A trades | Complete pool drainage |
| 2 | 🔴 CRITICAL | solana-developers | Broken invariant check (pool_a² instead of pool_a×pool_b) | Safety check ineffective |
| 3 | 🟡 MEDIUM | solana-developers | Wrong ratio computation in deposit | Incorrect LP token distribution |
| 4 | 🟡 MEDIUM | vetoken | Missing access control in init_distribution | Unauthorized distribution creation |
| 5 | 🟢 LOW | vetoken | panic! instead of error return in cast_vote | Poor error handling |

---

## Recommendations

1. **Immediate:** Fix Findings 1 and 2 in the token-swap example, as developers actively copy this code
2. **Add comprehensive test suite:** The token-swap example should include tests for both swap directions and invariant checks
3. **Add security disclaimer:** If examples aren't audited, add prominent warnings about not using in production
4. **vetoken:** Add access control to `init_distribution` before it's adopted by other projects
