# Issue #282: Precision commit-reveal v2 + unrevealed policy

## Overview
This document serves to summarize the status of Issue #282, which requested the implementation of "Commitment validation and deterministic unrevealed handling" to prevent griefing via ambiguous non-reveals in Precision mode. 

During investigation on the branch `issue-282-commit-reveal-v2`, it was verified that all the required functionality is **already present and fully implemented in the current codebase**.

## Verified Acceptance Criteria

### 1. Format checks (Invalid commits rejected)
**Status: Implemented**
The contract rejects all-zero hashes at commit time.
- File: `contracts/src/betting.rs`
- In `commit_prediction`, the function `is_zero_bytes32(&env, &hash)` is called to ensure the commitment hash is not just an all-zero placeholder. If it is, the contract correctly throws an `InvalidCommitment` error.

### 2. Salt rules docs & Entropy Enforcement
**Status: Implemented & Documented**
The entropy requirements for salts are explicitly checked in code and documented.
- **Code:** `salt_has_minimum_entropy` is enforced during the `reveal_prediction` step in `contracts/src/betting.rs` to block trivial/constant byte placeholders.
- **Docs:** The salt policies are well-documented in `PROTOCOL_SPEC.md` and explicitly noted in `CEI_AUDIT.md`.

### 3. Unrevealed policy & Conservation
**Status: Implemented**
The deterministic handling of unrevealed commitments is strictly enforced.
- File: `contracts/src/settlement_math.rs`
- In `compute_precision_payouts`, unrevealed stakes are correctly forfeited to the pot (counted as losers) if at least one valid prediction is revealed.
- If nobody reveals (all commitments remain unrevealed), the logic safely refunds all participants without locking liquidity.

### 4. Griefing Tests
**Status: Implemented**
Comprehensive tests already exist in the test suite to ensure the aforementioned policies work correctly and prevent griefing.
- The `test_commit_reveal_e2e_all_unrevealed_refunds_conservatively` test in `contracts/src/tests/commit_reveal_e2e.rs` specifically verifies the all-unrevealed refund path.
- Additional all-unrevealed handling is verified in both the `resolution.rs` and `conservation.rs` test files.

## Conclusion
Since the acceptance criteria (Invalid commits rejected, Unrevealed policy tested, User docs) were fully met by the existing implementation on `main`, no new functional code changes were necessary. The feature is already complete and robust against griefing vectors.
