# Nikhat Alekberov

**Zero-knowledge and protocol security engineer**

I build tools that find bugs in cryptographic code before attackers do: under-constrained ZK circuits, encoding edge cases in curve and signature libraries, post-quantum signature canonicality, and smart-contract access control. I work mostly in Rust, Python, Noir and Solidity.

## Security tooling

| Project | What it does |
| --- | --- |
| [miden-pqc-difftest](https://github.com/nihat99/miden-pqc-difftest) | 4-way differential tester and live MASM verifier soundness harness for Miden VM's FIPS 204 ML-DSA (44/65/87) stack (`miden-crypto`, `miden-core-lib`, `miden-processor` MASM verifiers) cross-checked against `fips204` and `ml-dsa`, with advice-stack prover-fraud tests, verbatim NIST ACVP and C2SP/Wycheproof isolating vectors, and an X25519 small-order probe. |
| [mldsa-fips204-difftest](https://github.com/nihat99/mldsa-fips204-difftest) | Cross-implementation differential tester, fuzzer and Wycheproof-style adversarial vectors for ML-DSA (NIST FIPS 204, parameter sets 44/65/87), comparing RustCrypto `ml-dsa` with `fips204`. Targets signature canonicality issues such as hint-vector encoding and response-norm bounds. |
| [eip1153-transient-invariants](https://github.com/nihat99/eip1153-transient-invariants) | Reference suite for EIP-1153 transient-storage access-control bugs: temporary permissions that become permanent, validation state leaking across operations in an AA or multicall bundle, and reentrancy-lock slot collisions. Each pattern has a vulnerable and a hardened contract, Foundry stateful invariant tests, and detector notes for Slither and Aderyn. |
| [twinwit](https://github.com/nihat99/twinwit) | Finds twin witnesses in Noir circuits. Uses an SMT solver to check whether a compiled program's outputs are uniquely determined by its inputs; if not, it returns two full witnesses as a proof of concept. Works on the ACIR that `nargo compile` already produces. |
| [zcash-crypto-fuzz](https://github.com/nihat99/zcash-crypto-fuzz) | Differential fuzzing harnesses and edge-case test vectors for Zcash cryptography (`pasta_curves`, `jubjub`, `reddsa`), checked against an independent arkworks oracle. Proposed for funding in [Zcash Community Grants #644](https://github.com/ZcashCommunityGrants/zcashcommunitygrants/issues/644). |

## Developer tools

| Project | What it does |
| --- | --- |
| [EVM RPC Check](https://github.com/nihat99/evm-rpc-check) | Verifies an RPC endpoint against the expected chain ID and genesis hash, with an optional contract bytecode check. |
| [FLOP Testnet Status](https://github.com/nihat99/flop-testnet-status) | Checks testnet identity and reports the finalized block and runtime version through read-only RPC calls. |

## Upstream pull requests

### Merged

- **AppliedPQC awesome-pqc** · Added [mldsa-fips204-difftest](https://github.com/nihat99/mldsa-fips204-difftest) to the **Test vectors and conformance** section. [PR #99](https://github.com/AppliedPQC/awesome-pqc/pull/99)

### Open

These pull requests are open and awaiting maintainer review.

- **Commonware** · Gate `aws-lc-rs` / `aws-lc-sys` on `std` across `commonware-cryptography`, `ml-dsa`, and `ml-kem` so `no_std` + `alloc` builds on x86_64 and AArch64 use pure-Rust backends (fixes audit issues `#6648` and `#6649`). [PR #6760](https://github.com/commonwarexyz/monorepo/pull/6760)
- **TACEO co-snarks** · Match Circom 2.x shift semantics for negative and `> usize::MAX` shifts across `plain`, `rep3`, and `shamir` MPC VM drivers (BN254 and BLS12-381). [PR #640](https://github.com/TaceoLabs/co-snarks/pull/640)
- **OpenVM** · Make recursion trace generation and proofs deterministic across runs and CPU/GPU backends by canonically ordering trace records and comparing canonical field elements. [PR #3222](https://github.com/openvm-org/openvm/pull/3222)
- **Fhenix** · Bump default `revokerData` past `revokeAllAt` after `revokeAllExisting`, so newly created ACPs are not immediately treated as revoked. [cofhesdk PR #597](https://github.com/FhenixProtocol/cofhesdk/pull/597)
- **Fhenix** · Add paginated enumeration to `ACPShareRegistry` and cap `sharesFor`, preventing unbounded reads from breaking incoming-share discovery. [cofhe-contracts PR #215](https://github.com/FhenixProtocol/cofhe-contracts/pull/215)
- **Pod Network** · Ceiling-align sell limit prices to the tick in the TypeScript SDK, and decode node `CommitteeResponse` and plain `eth_getLogs` payloads in the Rust SDK. [PR #401](https://github.com/podnetwork/pod-sdk/pull/401) · [PR #402](https://github.com/podnetwork/pod-sdk/pull/402)
- **ZisK** · Emit `halt_with_error` instead of panicking on disabled RISC-V extension encodings and trailing incomplete 32-bit parcels in `riscv2zisk` when ELFs have separate `PT_LOAD` segments. [PR #1596](https://github.com/0xPolygonHermez/zisk/pull/1596)

## Focus

Noir and Circom circuit soundness · SMT-based verification · differential fuzzing · post-quantum signatures (ML-DSA) · Solidity security with Foundry, Slither and Aderyn
