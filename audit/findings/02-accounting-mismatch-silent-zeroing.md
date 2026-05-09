# Finding 02 — Accounting mismatches silently zero out aggregates instead of reverting

**Status:** Hypothesis (defense-in-depth concern; exploitability requires an upstream
mismatch source).
**Suggested severity:** Low / Medium.
**Affected contract:** `StakingVaultOperations` (`_syncDelegatorState`, `_syncValidatorState`).

## Problem

Both `_syncDelegatorState` (`StakingVaultOperations.sol:719–751`) and
`_syncValidatorState` (`StakingVaultOperations.sol:760–794`) use the following
pattern when decrementing aggregate counters:

```solidity
if ($.totalDelegatedStake >= amount) {
    $.totalDelegatedStake -= amount;
} else {
    emit IStakingVaultOperations.StakingVault__AccountingMismatchDetected(
        "syncDelegatorTotalStake", amount, $.totalDelegatedStake
    );
    $.totalDelegatedStake = 0;
}
```

Same shape applied to:
- `op.activeStake` (delegator and validator paths)
- `$.totalDelegatedStake`
- `$.totalValidatorStake`

## Why this is dangerous

The counters being clamped to zero feed directly into `getTotalPooledStake`:

```solidity
// StakingVaultInternals.sol:32
uint256 totalAssets = $.vaultAccountedBalance
    + $.totalDelegatedStake
    + $.totalValidatorStake;
```

`getTotalPooledStake` is the denominator in share-price math (`_stakeToShares`,
`_sharesToStake`). If a mismatch ever occurs and a counter is zeroed:

1. `totalAssets` drops by *more than `amount`* — by the entire residual value
   the counter was holding.
2. Share price is computed off the new (smaller) `totalPooledStake`.
3. An attacker who can engineer the mismatch can deposit *immediately after*
   the zeroing event, receiving shares minted against a dramatically
   under-counted pool, then withdraw to extract value as the pool re-converges.

The standard hardening pattern in production vaults (e.g. EigenLayer Strategy,
Lido stETH) is to **revert** on accounting underflow, not to silently clamp.
Silent clamping turns a localized bug into a value-extraction primitive.

## Conditions for exploitation

This finding does not stand alone: an attacker needs to identify a *separate*
bug that lets them call into `_syncDelegatorState` or `_syncValidatorState`
with `amount > op.activeStake` (or `amount > totalDelegatedStake`). Candidates
include:

- A double-completion path on a delegation (e.g. external completion via SM
  followed by adoption + completion on the vault — the adoption path at
  `completeDelegatorRemoval` lines 393–397 calls `_recordRemovalInFlight` for
  amounts already accounted for if SM and vault state are temporarily
  inconsistent).
- An adoption path interacting with `forceInitiateDelegatorRemoval` after a
  third party already called SM directly.
- Edge cases where `delegationPrincipal` recorded at registration differs from
  what SM ultimately returns (e.g. weight quantization rounding, slashing).

I did not produce a working primitive for any of these in this review. The
finding should be paired with one of them to be promoted to a real bug bounty
submission. Without a primitive, it stands as a hardening recommendation.

## Recommendation

Replace silent clamps with reverts:

```solidity
if ($.totalDelegatedStake < amount) {
    revert IStakingVault.StakingVault__AccountingUnderflow(
        "totalDelegatedStake", amount, $.totalDelegatedStake
    );
}
$.totalDelegatedStake -= amount;
```

If the team prefers to keep the clamping behavior to avoid bricking the vault
on a bug, then **at minimum** the affected vault must:

- pause `deposit` and `requestWithdrawal` automatically when an accounting
  mismatch is detected, or
- bound the total clamp damage by also adjusting `vaultAccountedBalance`
  upward to keep `totalPooledStake` invariant.

Currently neither mitigation is in place; the mismatch event fires and the
vault keeps accepting deposits at the corrupted exchange rate.
