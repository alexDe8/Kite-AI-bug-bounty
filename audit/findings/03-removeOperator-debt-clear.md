# Finding 03 — `removeOperator` clears `operatorExitDebt` without compensation

**Status:** Confirmed by code reading.
**Suggested severity:** Low (governance trust concern; not a self-contained vuln).
**Affected contract:** `StakingVaultOperations.removeOperator` (lines 583–614).

## Code

```solidity
function removeOperator(address operator) external onlyOperatorManager {
    StakingVaultStorageLib.StakingVaultStorage storage $ = StakingVaultStorageLib._getStorage();
    IStakingVault.Operator storage op = $.operators[operator];

    if (!op.active) revert ...;
    if ($.operatorValidators[operator].length() > 0) revert ...;
    if (op.activeStake > 0 || $.operatorDelegations[operator].length() > 0) revert ...;
    if (op.accruedFees > 0) revert ...;

    // Clean up exit debt (prevents corruption on re-addition)
    uint256 exitDebt = $.operatorExitDebt[operator];
    if (exitDebt > 0) {
        $.totalExitDebt -= exitDebt;
        delete $.operatorExitDebt[operator];   // <-- silently forgiven
    }
    ...
}
```

## Why this matters

`operatorExitDebt` is an accumulating record of how much liquidity an operator
*failed* to deliver during `prepareWithdrawals`. The freeze-threshold logic in
`_checkDebtFreeze` uses it to halt new stake deployment by an underwater
operator until they pay it down (see `DEBT_FREEZE_THRESHOLD_BIPS = 5000`).

By design, debt is supposed to be paid down only via the contribution-vs-base-share
arithmetic at the bottom of `_selectAndRemoveStake`
(`StakingVaultOperations.sol:931–960`).

`removeOperator` lets the `OPERATOR_MANAGER_ROLE` simply erase the debt by
removing and re-adding the operator. Concretely:

1. Operator A racks up large `operatorExitDebt` (e.g. consistently misses
   their share of withdrawal liquidity for several epochs).
2. Operator manager waits until A organically exits all positions
   (`activeStake == 0`, no validators, no delegations, `accruedFees == 0`).
   This is feasible during a quiet period, or by force-exiting positions via
   the admin's `forceRemoveValidator` / `forceRemoveDelegator`.
3. Operator manager calls `removeOperator(A)`. `operatorExitDebt[A] = 0`.
4. Operator manager calls `addOperator(A, allocationBips, A)`. A is back with
   a clean slate.

There is no slashing, no fine, no event of "debt forgiven" beyond the implicit
loss embedded in `OperatorRemoved`.

## Real impact

The debt is not directly tied to a fund balance — it is an accounting score.
LP funds are not stolen by clearing it. However:

- Debt was the only on-chain record of operator misbehavior. Clearing it
  removes the protocol's leverage to require remediation before the operator
  is allowed to redeploy capital.
- An operator manager that wishes to favor an operator (collusion, or single
  multisig signer) can do so opaquely.
- LPs who chose to deposit because the operator's debt looked *low* relative
  to allocation could be misled if debt is periodically reset.

This is a centralization / governance trust issue, not a Critical/High in the
C4 sense. Likely classified as informational unless the team disagrees about
operator-manager privileges.

## Recommendations

Three options of decreasing strictness:

1. **Disallow removal while `operatorExitDebt > 0`.** Operator manager must
   force-pay-down the debt by routing extra withdrawal pressure to that
   operator until debt clears. (Strongest fix; matches the spirit of the
   freeze threshold.)

2. **Carry debt forward as a global ledger entry.** When removing an operator,
   transfer their debt to a "phantom operator" or to `totalExitDebt` only,
   keyed by the operator address, so re-addition does not reset the score.

3. **Add a pause window: emit `OperatorDebtForgiven` and require a
   default-admin co-sign with `AccessControlDefaultAdminRulesUpgradeable`
   delay** so LPs can react / withdraw before re-addition.
