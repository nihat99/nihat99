# Nikhat

**Zero-knowledge and protocol security engineer**

I build tools that find bugs in cryptographic code before attackers do: under-constrained ZK circuits, encoding edge cases in curve and signature libraries, and node or SDK behavior that differs from the spec. I work mostly in Rust, Python, Noir and Solidity.

## Security tooling

| Project | What it does |
| --- | --- |
| [twinwit](https://github.com/nihat99/twinwit) | Finds twin witnesses in Noir circuits. Checks with an SMT solver whether a compiled program's outputs are uniquely determined by its inputs, and if not, returns two full witnesses as a proof of concept. Works on the ACIR that `nargo compile` already produces. |
| [zcash-crypto-fuzz](https://github.com/nihat99/zcash-crypto-fuzz) | Differential fuzzing harnesses and edge-case test vectors for Zcash cryptography (`pasta_curves`, `jubjub`, `reddsa`), checked against an independent arkworks oracle. Proposed for funding in [Zcash Community Grants #644](https://github.com/ZcashCommunityGrants/zcashcommunitygrants/issues/644). |

## Developer tools

| Project | What it does |
| --- | --- |
| [EVM RPC Check](https://github.com/nihat99/evm-rpc-check) | Verifies an RPC endpoint against the expected chain ID and genesis hash, with an optional contract bytecode check. |
| [FLOP Testnet Status](https://github.com/nihat99/flop-testnet-status) | Checks testnet identity and reports the finalized block and runtime version through read-only RPC calls. |

## Selected upstream contributions

- **RISE Node** · Reported a Docker shutdown hint that omitted the environment files operators need when moving to systemd. The maintainers shipped the corrected command. [Report in #67](https://github.com/risechain/rise-node/pull/67) · [Fix #68](https://github.com/risechain/rise-node/pull/68)
- **Sorella Angstrom** · Validate endpoint-to-builder mappings in the node delivery analyzer before it opens journal files, with CLI regression tests. [PR #686](https://github.com/SorellaLabs/angstrom/pull/686)
- **Commonware Alto** · Grafana query fix for block finalization intervals during stalls and validator restarts, verified with six Prometheus scenarios. [PR #213](https://github.com/commonwarexyz/alto/pull/213)
- **Wire Network** · Package layout checks that missed Unicode paths, and CI notifications that could wait forever for a webhook. [PR #231](https://github.com/Wire-Network/wire-tools-ts/pull/231) · [PR #2](https://github.com/Wire-Network/notification-action/pull/2)
- **GenLayerPY** · `eth_estimateGas` chain ID format fix with a regression test. [PR #143](https://github.com/genlayerlabs/genlayer-py/pull/143)
- **Symbiotic** · Pin exported logo URLs to the same Git revision as the metadata. [PR #90](https://github.com/symbioticfi/metadata-validation-scripts/pull/90)
- **Calimero** · Proposed correcting the local KV Store startup commands. Built the docs and verified the command sequence with a template fixture. [Open PR #63](https://github.com/calimero-network/documentation/pull/63)
- **Canopy** · Proposed separating the Docker localnet startup examples into copyable command blocks and checked their failure behavior with a stub Make command. [Open PR #665](https://github.com/canopy-network/canopy/pull/665)
- **Canton Quickstart** · Proposed linking the Vagrant setup from the root README and documenting the working directory for Make commands inside the VM. [Draft PR #429](https://github.com/digital-asset/cn-quickstart/pull/429)
- **Herodotus Diorama** · Proposed documenting that the staging deployment is paused, including for manual workflow runs. [Draft PR #13](https://github.com/HerodotusDev/Diorama/pull/13)
- **Taiko and Ponder** · Proposed correcting the Grafana port variable for Taiko mainnet and Hoodi, and verified the Ponder Quickstart commands from the generated project directory. [Taiko draft #34](https://github.com/taikoxyz/taiko-docs/pull/34) · [Ponder draft #2543](https://github.com/ponder-sh/ponder/pull/2543)

## Focus

Noir and Circom circuit soundness · SMT-based verification · differential fuzzing · Solidity audits with Foundry, Slither and Aderyn
