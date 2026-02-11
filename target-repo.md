# Target Repository

## Primary Target: `solana-developers/program-examples` — Token Swap AMM

- **Repository:** https://github.com/solana-developers/program-examples
- **Specific Program:** `tokens/token-swap/anchor/`
- **Language:** Rust (Anchor framework)
- **Stars:** ~3,000+
- **Maintainer:** Solana Foundation / Solana Developers
- **Deployed Program ID:** `AsGVFxWqEn8icRBFQApxJe68x3r9zvfSbmiEzYFATGYn`

## Why This Target

1. **High Impact:** This is the **official Solana developer examples repository**, maintained by the Solana Foundation. Developers worldwide copy this code as a starting template for building AMMs and DEXes on Solana.
2. **Real Usage:** With ~3,000+ stars, this is one of the most referenced Solana codebases. Vulnerabilities here propagate to every project that forks or copies the example.
3. **No Formal Audit:** Being example code, it has not undergone formal security auditing, yet developers treat it as "reference implementation."
4. **Critical Vulnerability Found:** Multiple critical bugs in the swap logic that would allow **complete pool drainage** if deployed as-is.

## Secondary Review: `me-foundation/vetoken`

- **Repository:** https://github.com/me-foundation/vetoken
- **Program:** Vote-escrow staking for Token/Token22
- **Deployed on Mainnet:** `veTbq5fF2HWYpgmkwjGKTYLVpY6miWYYmakML7R7LRf`
- **Finding:** Missing access control in `init_distribution` (Medium severity)

## Audit Methodology

1. Source code review of all instruction handlers
2. Account validation analysis (signer checks, PDA derivation, owner checks)
3. Arithmetic safety review (overflow, precision loss, rounding)
4. Business logic analysis (invariant checks, state transitions)
5. Common Solana vulnerability pattern matching
