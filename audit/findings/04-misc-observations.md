# Finding 04 — Miscellaneous observations (informational)

These are items I noticed during review that I do **not** think rise to the
level of a C4 bug bounty submission, but that the team may want to consider.
They are recorded here for completeness and to avoid wasting time
re-deriving them in future reviews.

## 4.1 — `_authorizeUpgrade` is too permissive

`StakingVault.sol:1121–1127` only checks `newImplementation.code.length != 0`.
A compromised `DEFAULT_ADMIN_ROLE` can swap in any contract. This is an
accepted UUPS pattern; defense lies in `AccessControlDefaultAdminRulesUpgradeable`
and admin-key custody. **Out of scope** per program rules ("attacks that
require full control of a trusted admin … without an underlying code
vulnerability").

## 4.2 — Cached SM settings can desync after SM upgrade

`_cacheStakingManagerSettings` (`StakingVault.sol:1148–1177`) caches
`cachedValidatorManager` and `cachedWeightToValueFactor` once at init. The
comment states these are "immutable after StakingManager init" — true today,
but an SM upgrade that changes either field would silently corrupt the
vault's view of validator stake (`getValidatorStakeAmountFromManager`
multiplies cached `weightToValueFactor` × on-chain `weight`).

There is no `refreshStakingManagerSettings` admin function. A hostile or
buggy SM upgrade has no remediation path. Consider adding one gated on
`DEFAULT_ADMIN_ROLE` with the same validation as `_cacheStakingManagerSettings`.

## 4.3 — `_callBool` swallows revert reasons

`StakingVaultOperations.sol:1468–1473`. By design, but it makes diagnosing
production incidents harder. Consider emitting a `bytes` event with the
returndata when `_callBool` returns `false`.

## 4.4 — `processEpoch` cursor (`queueProcessHead`) drifts forward only

If an epoch's withdrawals can't all be fulfilled in one call (`scanCapHit ==
true`), `queueProcessHead` advances but `lastEpochProcessed` does not. A new
withdrawal request for the same epoch from an earlier user (impossible — IDs
are sequential), or insertion of new requests while paused, doesn't apply.
However if `getAvailableStake` later increases (e.g. via harvest or
prepare), entries already passed by `queueProcessHead` are NOT reconsidered
because `startIdx = max(queueProcessHead, queueHead)` (line 503).

This is correct only because `processEpoch` takes claimable entries
**in queue order, no skipping**. The first oversized entry causes a
`scanCapHit` break (line 528) before `queueProcessHead` advances past it.
So in-order processing is preserved. No issue, but the invariant deserves
a comment.

## 4.5 — `requestWithdrawal` allows zero-stake-after-fee with fee = 0

If `withdrawalRequestFee == 0` and the user's `_sharesToStake` rounds to 0
(possible when `shares == 1` and `totalSupply >> totalStake`), the request
is enqueued with `stakeAmount = 0`. The user burns 1 share for nothing —
self-griefing, not a vuln. Adding `if (stakeAmount == 0) revert` would be
clean.

## 4.6 — `_getRedeemRequestAmount` is O(queueLen)

`StakingVault.sol:773–786`. View-only, but if an attacker spams thousands
of withdrawals (cost-bounded by `withdrawalRequestFee`), front-end calls
to `pendingRedeemRequest` / `claimableRedeemRequest` get expensive. If the
team displays these in dashboards via `eth_call`, offchain RPC providers
will start timing out. Consider an on-chain index `mapping(address =>
uint256[]) userRequests` updated on enqueue/claim.

## 4.7 — `claimableRedeemRequest` and `pendingRedeemRequest` both iterate
the full queue every call. Same O(queueLen) issue as 4.6.

## 4.8 — `forceClaimOperatorFees` forfeits to pool with no recovery

Lines 667–691. If recipient reverts on `call{value}`, fees are returned to
`vaultAccountedBalance` and the operator loses them. Documented as
intentional, but consider letting the operator recover by changing
`feeRecipient` and re-claiming **before** force-claim is invoked — i.e. force-claim
should require a cooldown after the operator's last `setOperatorFeeRecipient`
call, so an operator manager cannot grief by setting a reverting recipient
on the operator's behalf… but operator-manager doesn't control that;
`setOperatorFeeRecipient` is `msg.sender`-keyed. So this is fine. Closing.

## 4.9 — External-validator delegation reward math: validator can suppress
vault revenue by setting `delegationFeeBips` close to (but under) 100%

In `_harvestOperatorDelegators` external branch:

```
denominator = BIPS - delegationFeeBips
validatorOwnerFee = netReward * delegationFeeBips / denominator
extraProtocolFee  = validatorOwnerFee * protocolFeeBips / BIPS
```

The validator side already kept `delegationFeeBips/(BIPS) * gross` before
returning `netReward` to the vault. The "extra protocol fee" is meant to
recoup the protocol's claim against the validator's cut.

If the external validator sets `delegationFeeBips = 8000` (the maximum
allowed by `initiateDelegatorRegistration` check at line 254 due to
`MAX_PROTOCOL_FEE_BIPS = 2000` reservation), denominator = 2000, so:

- `validatorOwnerFee = netReward * 8000 / 2000 = 4 * netReward` (correct
  reverse calculation: gross = 5 * netReward, fee = 0.8 * gross = 4 * netReward).
- `extraProtocolFee = 4 * netReward * protocolFeeBips / 10000`. With
  `protocolFeeBips` capped at 2000, that's `0.8 * netReward`.

So protocol takes `protocolFee + extraProtocolFee = 0.2*netReward + 0.8*netReward
= netReward`. The vault transfers the entire net reward to the protocol fee
recipient, leaving LPs with **zero** for that delegation's rewards.

This is mathematically the result of correctly recouping protocol's share
of a 100%-boundary validator. But it means LPs delegating to a near-max-fee
external validator earn nothing — and the cap-to-`rewards` clamp at line
1256 keeps this consistent. Probably intended; consider adding a unit test
with delegationFeeBips = 7999 to verify LP rewards approach 0 monotonically
and never go negative.

## 4.10 — Missing event when `vaultAccountedBalance` adjusts due to
escrow / refund paths

For audit / monitoring, every mutation of `vaultAccountedBalance` should
emit. Today it's mutated silently in many paths. Not a vuln, but useful for
indexers to detect drift between `address(this).balance` and accounted
balance.
