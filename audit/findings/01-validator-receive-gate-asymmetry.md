# Finding 01 — Asymmetric `isReceivingManagerFunds` gating between validator and delegator removal paths

**Status:** Hypothesis. Requires confirming KiteStakingManager behavior.
**Suggested severity:** Medium (would be High if SM ever returns ETH synchronously
during `forceInitiateValidatorRemoval`).
**Affected contract:** `StakingVaultOperations` (impl `0xE31b845a6898D165e3dFc2AD4C3D61fE74394817`).

## Background

The vault gates incoming native token via a transient flag:

```solidity
// StakingVault.sol:153
receive() external payable {
    if (!StakingVaultStorageLib._getStorage().isReceivingManagerFunds) {
        revert IStakingVault.StakingVault__UnauthorizedReceive();
    }
}
```

Every external call to `IKiteStakingManager` that is *expected* to potentially
return ETH must wrap the call in `isReceivingManagerFunds = true / false` AND
also capture `actualInflow = address(this).balance - balBefore` so that
`vaultAccountedBalance` is updated.

## Code paths that DO gate `receive()`

| Function (StakingVaultOperations.sol)        | Lines      |
|----------------------------------------------|------------|
| `completeValidatorRemoval`                   | 159–187    |
| `completeDelegatorRegistration`              | 293–323    |
| `initiateDelegatorRemoval`                   | 326–376    |
| `completeDelegatorRemoval`                   | 379–417    |
| `forceRemoveDelegator`                       | 420–465    |
| `harvest` / `harvestValidators` / `harvestDelegators` | 501–543 |
| `_processOperatorDelegationsForRemoval`      | 1015–1043  |

## Code paths that DO NOT gate `receive()` despite calling SM

| Function                                     | Lines      | SM call                                |
|----------------------------------------------|------------|----------------------------------------|
| `completeValidatorRegistration`              | 125–131    | `completeValidatorRegistration`        |
| `initiateValidatorRemoval`                   | 134–156    | `forceInitiateValidatorRemoval`        |
| `forceRemoveValidator`                       | 190–213    | `forceInitiateValidatorRemoval`        |
| `_processOperatorValidatorsForRemoval`       | 1097–1115  | `forceInitiateValidatorRemoval`        |

In all four, no `isReceivingManagerFunds = true` is ever set, no `balBefore /
actualInflow` is captured, and there is no `vaultAccountedBalance += inflow`.

## Why the asymmetry matters

The delegator removal path explicitly handles a "synchronous completion" case
(parent validator already terminated, so `forceInitiateDelegatorRemoval`
returns the principal immediately):

```solidity
// _processOperatorDelegationsForRemoval, ~line 1027
if (actualInflow > 0) {
    // Synchronous completion — parent validator already ended
    $.vaultAccountedBalance += actualInflow;
    ...
}
```

The fact that this code path was added only on the delegator side is consistent
with the developers knowing SM can return ETH mid-call. If
`KiteStakingManager.forceInitiateValidatorRemoval` is ever capable of
returning native funds synchronously (e.g. for an Active validator whose
weight is fully unstakable on initiation, or for slash-recovery refunds), then:

1. `_processOperatorValidatorsForRemoval` (path called by `prepareWithdrawals`):
   - SM tries to send native to vault during the call.
   - `receive()` reverts (`StakingVault__UnauthorizedReceive`).
   - SM's call reverts.
   - `_callBool` returns `false`.
   - Code at line 1112–1113: `validatorPendingRemoval[validationID] = false; emit ValidatorRemovalFailed`.
   - Validator remains un-removable from the vault via the prepare-withdrawals flow.

2. `initiateValidatorRemoval` and `forceRemoveValidator`:
   - These do NOT use `_callBool`; SM revert propagates and the whole tx reverts.
   - The operator (or vault admin) cannot remove the validator via these paths either.

3. `completeValidatorRegistration`:
   - Permissionless, but if SM ever returns even dust, the call reverts and the
     validator's registration cannot be completed via the vault. In the worst
     case the validator is stuck "PendingAdded" indefinitely on the vault's
     bookkeeping (the SM finalization happens, but the vault never confirms it
     and no events fire; validator-tracking state was already populated in
     `initiateValidatorRegistration`, so no critical state is missing on this
     path — informational only).

## Impact

**If SM never returns funds during `forceInitiateValidatorRemoval`:** no impact;
informational-only asymmetry.

**If SM does return funds in any edge case** (e.g., immediate-unstake on
slashed-then-zero-weight validator, revival path, or a future SM upgrade that
adds synchronous refunds): permanent stake lockup at the affected validator.
Funds are still recoverable via direct SM interaction by the validator owner
key, but the vault would lose accounting alignment (`totalValidatorStake`
remains incremented for stake that has already left SM).

## Recommendation

Mirror the gate already used on the delegator side:

```solidity
function initiateValidatorRemoval(bytes32 validationID) external nonReentrant onlyOperator {
    StakingVaultStorageLib.StakingVaultStorage storage $ = StakingVaultStorageLib._getStorage();
    if ($.validatorToOperator[validationID] != msg.sender) revert ...;
    if ($.validatorPendingRemoval[validationID]) revert ...;
    $.validatorPendingRemoval[validationID] = true;

    uint256 balBefore = address(this).balance;
    $.isReceivingManagerFunds = true;
    $.stakingManager.forceInitiateValidatorRemoval(validationID, false, 0);
    $.isReceivingManagerFunds = false;
    uint256 actualInflow = address(this).balance - balBefore;

    uint256 stakeAmount = $.validatorPrincipal[validationID];
    if (actualInflow > 0) {
        // Synchronous completion path
        $.vaultAccountedBalance += actualInflow;
        _syncValidatorState($, validationID, stakeAmount);
        uint256 rewards = actualInflow > stakeAmount ? actualInflow - stakeAmount : 0;
        if (rewards > 0) _splitRemovalRewards($, msg.sender, rewards);
        emit StakingVault__ValidatorRemovalCompleted(validationID, stakeAmount, rewards);
    } else {
        _recordRemovalInFlight($, msg.sender, validationID, stakeAmount, false);
        emit StakingVault__ValidatorRemovalInitiated(msg.sender, validationID);
        emit StakingVault__InFlightExitingUpdated($.inFlightExitingAmount);
    }
}
```

Apply the same to `forceRemoveValidator`, `_processOperatorValidatorsForRemoval`,
and (for safety) `completeValidatorRegistration`.

## PoC sketch (Foundry, would need fork)

```solidity
// 1. Deploy mock IKiteStakingManager that returns ETH synchronously on
//    forceInitiateValidatorRemoval. Confirm vault behavior:
// 2. operator.initiateValidatorRegistration{value: X}(...) -> ok
// 3. operator.initiateValidatorRemoval(validationID) -> EXPECT REVERT (UnauthorizedReceive)
// 4. user.requestWithdrawal(shares) -> queued
// 5. anyone.prepareWithdrawals() -> validator scan loops, _callBool returns
//    false, validator pending flag toggled back, emits ValidatorRemovalFailed
//    -> stake never freed; users cannot withdraw
```

The PoC must be replayed on a fork of Kite mainnet against the real SM to
demonstrate that real-world SM behavior triggers the issue. **If the real SM
never returns synchronous funds for this call, this finding downgrades to
informational.**
