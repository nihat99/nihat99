# Nikhat Alekberov

**Zero-knowledge and protocol security engineer**

I build tools that find bugs in cryptographic code before attackers do: under-constrained ZK circuits, encoding edge cases in curve and signature libraries, post-quantum signature canonicality, and smart-contract access control. I work mostly in Rust, Python, Noir and Solidity.

## Security tooling

| Project | What it does |
| --- | --- |
| [eip1153-transient-invariants](https://github.com/nihat99/eip1153-transient-invariants) | Reference suite for EIP-1153 transient-storage access-control bugs: temporary permissions that become permanent, validation state leaking across operations in an AA or multicall bundle, and reentrancy-lock slot collisions. Each pattern has a vulnerable and a hardened contract, Foundry stateful invariant tests, and detector notes for Slither and Aderyn. |
| [twinwit](https://github.com/nihat99/twinwit) | Finds twin witnesses in Noir circuits. Uses an SMT solver to check whether a compiled program's outputs are uniquely determined by its inputs; if not, it returns two full witnesses as a proof of concept. Works on the ACIR that `nargo compile` already produces. |
| [zcash-crypto-fuzz](https://github.com/nihat99/zcash-crypto-fuzz) | Differential fuzzing harnesses and edge-case test vectors for Zcash cryptography (`pasta_curves`, `jubjub`, `reddsa`), checked against an independent arkworks oracle. Proposed for funding in [Zcash Community Grants #644](https://github.com/ZcashCommunityGrants/zcashcommunitygrants/issues/644). |
| [mldsa-fips204-difftest](https://github.com/nihat99/mldsa-fips204-difftest) | Cross-implementation differential tester, fuzzer and Wycheproof-style adversarial vectors for ML-DSA (NIST FIPS 204, parameter sets 44/65/87), comparing RustCrypto `ml-dsa` with `fips204`. Targets signature canonicality issues such as hint-vector encoding and response-norm bounds. |

## Developer tools

| Project | What it does |
| --- | --- |
| [EVM RPC Check](https://github.com/nihat99/evm-rpc-check) | Verifies an RPC endpoint against the expected chain ID and genesis hash, with an optional contract bytecode check. |
| [FLOP Testnet Status](https://github.com/nihat99/flop-testnet-status) | Checks testnet identity and reports the finalized block and runtime version through read-only RPC calls. |

## Upstream pull requests (open, in review)

These pull requests are open and awaiting maintainer review. None has been merged yet.

- **RISE Node** · Reported a Docker shutdown hint that omitted the environment files operators need. [PR #67](https://github.com/risechain/rise-node/pull/67) is still open; the maintainers later fixed the hint in [PR #68](https://github.com/risechain/rise-node/pull/68), which notes that it supersedes #67.
- **Sorella Angstrom** · Validate endpoint-to-builder mappings in the node delivery analyzer before it opens journal files, with CLI regression tests. [PR #686](https://github.com/SorellaLabs/angstrom/pull/686)
- **Commonware Alto** · Guard the Grafana query for block finalization intervals during stalls and validator restarts, checked with six Prometheus scenarios. [PR #213](https://github.com/commonwarexyz/alto/pull/213)
- **Wire Network** · Package layout checks that missed Unicode paths, and CI notifications that could wait forever for a webhook. [PR #231](https://github.com/Wire-Network/wire-tools-ts/pull/231) · [PR #2](https://github.com/Wire-Network/notification-action/pull/2)
- **GenLayerPY** · `eth_estimateGas` chain ID format fix with a regression test. [PR #143](https://github.com/genlayerlabs/genlayer-py/pull/143)
- **Symbiotic** · Pin exported logo URLs to the same Git revision as the metadata. [PR #90](https://github.com/symbioticfi/metadata-validation-scripts/pull/90)
- **Calimero** · Correct the local KV Store startup commands, with the command sequence checked against a template fixture. [PR #63](https://github.com/calimero-network/documentation/pull/63)
- **Canopy** · Separate the Docker localnet startup examples into copyable command blocks. [PR #665](https://github.com/canopy-network/canopy/pull/665)
- **Canton Quickstart** · Link the Vagrant setup from the root README and document the working directory for Make commands inside the VM. [Draft PR #429](https://github.com/digital-asset/cn-quickstart/pull/429)
- **Herodotus Diorama** · Document that the staging deployment is paused, including for manual workflow runs. [Draft PR #13](https://github.com/HerodotusDev/Diorama/pull/13)
- **Taiko and Ponder** · Correct the Grafana port variable for Taiko mainnet and Hoodi, and run the Ponder Quickstart commands from the generated project directory. [Taiko draft #34](https://github.com/taikoxyz/taiko-docs/pull/34) · [Ponder draft #2543](https://github.com/ponder-sh/ponder/pull/2543)

## Focus

Noir and Circom circuit soundness · SMT-based verification · differential fuzzing · post-quantum signatures (ML-DSA) · Solidity security with Foundry, Slither and Aderyn
