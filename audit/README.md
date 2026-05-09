# Audit working directory

This folder contains the source files reviewed and the findings written up for
the Kite AI Code4rena bug bounty.

## Contents

- `source/` — Solidity files for the StakingVault. **Sourced from a third-party
  GitHub mirror, not directly from `kitescan.ai`.** See
  `findings/00-AUDIT-NOTES.md` for the provenance disclaimer.
- `findings/` — Per-issue write-ups.

## Important: this is NOT a finished bounty submission

The findings in this folder are **hypotheses** generated from static reading
of the mirrored source. None are accompanied by a working PoC against the
deployed contract. The audit environment lacked network access to
`kitescan.ai`, so:

1. The local source has NOT been verified against the deployed bytecode.
2. The behavior of `IKiteStakingManager` (out of mirror scope) was inferred
   from caller-side handling, not read.
3. No fork test was run.

Before opening a Code4rena issue based on any of these notes:

- Re-fetch `audit/source/*.sol` from the Blockscout API at `kitescan.ai/api/v2/smart-contracts/<addr>`
  and `diff` against the mirror to confirm a byte-for-byte match.
- Get the `IKiteStakingManager` source (also from kitescan.ai). Verify whether
  `forceInitiateValidatorRemoval` and `completeValidatorRegistration` ever
  return native funds synchronously.
- Build a Foundry test that runs against a fork of Kite mainnet (RPC
  `https://rpc.gokite.ai`, chainID `2366`) reproducing the suggested impact.
- Cross-check against the closed issues at
  https://github.com/code-423n4/Kite-AI-bug-bounty/issues?q=is%3Aissue%20state%3Aclosed
  to confirm the finding is not already known.

## Severity self-assessment

| # | Title                                       | Severity (no PoC) | Severity (if PoC confirms) |
|---|---------------------------------------------|-------------------|----------------------------|
| 1 | Validator receive-gate asymmetry            | Low / Info        | High (stuck stake)         |
| 2 | Silent zeroing on accounting mismatch       | Info (hardening)  | Medium (paired with bug 1) |
| 3 | `removeOperator` clears exit debt           | Info              | Low                        |
| 4 | Misc observations                           | Info              | —                          |

I would not submit any of these to C4 without first running a PoC.
