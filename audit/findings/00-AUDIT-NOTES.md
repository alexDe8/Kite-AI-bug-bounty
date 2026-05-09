# Kite AI StakingVault — Audit Notes

## Scope and provenance disclaimer

**This audit was performed against an unofficial GitHub mirror, not directly against the
verified bytecode on `kitescan.ai`.** The mirror is at:

  https://github.com/Nahmstay/kite-stakingvault-source-mirror (commit on `main`, fetched 2026-05-09)

The mirror's README claims the files were copied verbatim from the Blockscout
verified-contract API for the deployed contracts:

  - Proxy:                      `0x23f7b52E2830C66f88EFc1f35b8a6a4AAe218dCA`
  - StakingVault impl:          `0x69379f875551A505d77876a9363BcDe3dfd00bbe`
  - StakingVaultOperations:     `0xE31b845a6898D165e3dFc2AD4C3D61fE74394817`
  - Chain: Kite AI mainnet (chainID 2366)

**Before any of the issues below are submitted to Code4rena, the submitter must:**

1. Re-fetch the source from `kitescan.ai/api/v2/smart-contracts/<address>` and
   diff against `audit/source/*.sol` to confirm a byte-for-byte match. The
   audit environment was network-restricted (kitescan.ai unreachable), so this
   was NOT done as part of this review.
2. Confirm `KiteStakingManager` behaviour (whether/when it returns native funds
   synchronously during `forceInitiateValidatorRemoval` and
   `completeValidatorRegistration`). Several findings hinge on this.
3. Reproduce the suggested impact in a Foundry/Hardhat fork test against the
   live contract before opening a C4 issue.

Without the StakingManager source (out of mirror scope) several behaviours are
inferred from caller-side handling. Each finding flags this where relevant.

## Files reviewed

| File | Lines |
|------|-------|
| `StakingVault.sol`                | 1,239 |
| `StakingVaultOperations.sol`      | 1,540 |
| `StakingVaultInternals.sol`       |   194 |
| `StakingVaultStorage.sol`         |   324 |
| `IStakingVault.sol`               |   779 |
| `IStakingVaultOperations.sol`     |   419 |

External imports (OpenZeppelin Upgradeable, `gokite-contracts/validator-manager`)
were NOT reviewed in source — only their interfaces as imported.

## Architectural summary

- ERC-4626-style liquid staking vault for native KITE.
- UUPS proxy + delegatecall extension (`StakingVaultOperations`) for EIP-170 fit.
- ERC-7201 namespaced storage shared between proxy and extension.
- Virtual offset (`INITIAL_SHARES_OFFSET = 1e9`) for first-depositor protection.
- `vaultAccountedBalance` is an internal balance counter, divorced from
  `address(this).balance`, to neutralize donation / selfdestruct griefing.
- `receive()` is gated by transient flag `isReceivingManagerFunds` — only inflows
  during specific manager calls are allowed.

## Findings

See:
- `01-validator-receive-gate-asymmetry.md`  (severity: Medium — depends on SM)
- `02-accounting-mismatch-silent-zeroing.md` (severity: Low/Medium — defense-in-depth)
- `03-removeOperator-debt-clear.md`          (severity: Low — governance trust)
- `04-misc-observations.md`                  (informational)

## Out of scope / not findings

- First-depositor share-price manipulation — properly mitigated by `INITIAL_SHARES_OFFSET = 1e9`
  and the `vaultAccountedBalance` design (donations don't count).
- UUPS upgrade authorization gated only on `code.length != 0` — admin trust assumption,
  documented in README, out of scope per known-issue criteria.
- `forceClaimOperatorFees` forfeiting fees on revert — design choice.
- `_callBool` swallowing revert reasons — defensive design, intentional.
