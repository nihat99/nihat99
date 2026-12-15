# Nikhat

**Software engineer · Crypto analyst**

I build developer tools for blockchain infrastructure and contribute fixes to SDKs and node tooling. My current focus is EVM RPCs, Substrate testnets, and reproducible checks developers can run locally.

## Developer tools

| Project | What it does |
| --- | --- |
| [EVM RPC Check](https://github.com/nihat99/evm-rpc-check) | Python CLI that verifies an endpoint against the expected chain ID and genesis hash, with an optional contract bytecode check. |
| [FLOP Testnet Status](https://github.com/nihat99/flop-testnet-status) | Node.js CLI that checks testnet identity and reports the finalized block and its runtime version through read-only RPC calls. |

## Selected upstream contributions

- **ZKPassport** · Proposed an npm-based docs setup and aligned the minimum Node.js version with Docusaurus. Verified installation, typechecking, and the production build locally. [Draft PR #24](https://github.com/zkpassport/zkpassport-docs/pull/24)
- **Wire Network** · Proposed fixes for package layout checks that missed Unicode paths and for CI notifications that could wait indefinitely for a webhook. Verified the layout change in temporary Git repositories and the notification change against a local HTTP receiver. [Wire Tools PR #231](https://github.com/Wire-Network/wire-tools-ts/pull/231) · [Notification Action PR #2](https://github.com/Wire-Network/notification-action/pull/2)
- **Quantus Network** · Proposed documenting local indexer setup around the existing npm workflow, PostgreSQL and Hasura. Checked the configuration and ran the 269-test suite. [PR #15](https://github.com/Quantus-Network/quantus-subsquid-public/pull/15)
- **Spire Labs** · Proposed making the DA Builder sample setup reproducible. Verified that a clean clone initializes all five pinned submodules, including three nested ones. [PR #2](https://github.com/spire-labs/da-builder-sample-integration/pull/2)
- **Symbiotic** · Proposed pinning exported logo URLs to the same Git revision as the metadata. Compared exports against the previous behavior using a non-default branch fixture. [PR #90](https://github.com/symbioticfi/metadata-validation-scripts/pull/90)
- **Citrea** · Proposed aligning contributor setup with CI, including how to initialize contract dependencies and run Forge from the correct directory. [PR #3380](https://github.com/chainwayxyz/citrea/pull/3380)
- **Fhenix Docs** · Proposed fixes for a deliberate CoFHE version pin and for an MDX linter that misread nested code fences. [PR #139](https://github.com/FhenixProtocol/fhenix-docs/pull/139) · [PR #141](https://github.com/FhenixProtocol/fhenix-docs/pull/141)
- **Sorella Angstrom** · Proposed validating endpoint-to-builder mappings in the node delivery analyzer before it opens journal files. Added CLI regression tests. [PR #686](https://github.com/SorellaLabs/angstrom/pull/686)
- **Commonware Alto** · Proposed a Grafana query fix for block finalization intervals during stalls and validator restarts. Verified with six Prometheus scenarios. [PR #213](https://github.com/commonwarexyz/alto/pull/213)
- **FLOP TCLK** · Proposed Testnet and Devnet setup corrections for the FLOP settlement rail. Verified the chain identities and ran the workspace tests. [PR #257](https://github.com/flop-labs/tclk/pull/257)
- **GenLayerPY** · Proposed a fix for the `eth_estimateGas` chain ID format and added a regression test. [PR #143](https://github.com/genlayerlabs/genlayer-py/pull/143)
- **RISE Node** · Reported a Docker shutdown hint that omitted the environment files needed by operators moving to systemd. The maintainers shipped the corrected command in their follow-up. [Report in PR #67](https://github.com/risechain/rise-node/pull/67) · [Merged fix #68](https://github.com/risechain/rise-node/pull/68)
