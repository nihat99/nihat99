# Nikhat

**Software engineer · Crypto analyst**

I build developer tools for blockchain infrastructure and contribute fixes to SDKs and node tooling. My current focus is EVM RPCs, Substrate testnets, and reproducible checks developers can run locally.

## Developer tools

| Project | What it does |
| --- | --- |
| [EVM RPC Check](https://github.com/nihat99/evm-rpc-check) | Python CLI that verifies an endpoint against the expected chain ID and genesis hash, with an optional contract bytecode check. |
| [FLOP Testnet Status](https://github.com/nihat99/flop-testnet-status) | Node.js CLI that checks testnet identity and reports the finalized block and its runtime version through read-only RPC calls. |

## Selected upstream contributions

- **Commonware Alto** · Proposed a Grafana query fix for block finalization intervals during stalls and validator restarts. Verified with six Prometheus scenarios. [PR #213](https://github.com/commonwarexyz/alto/pull/213)
- **FLOP TCLK** · Proposed Testnet and Devnet setup corrections for the FLOP settlement rail. Verified the chain identities and ran the workspace tests. [PR #257](https://github.com/flop-labs/tclk/pull/257)
- **GenLayerPY** · Proposed a fix for the `eth_estimateGas` chain ID format and added a regression test. [PR #143](https://github.com/genlayerlabs/genlayer-py/pull/143)
- **RISE Node** · Proposed clearer Docker shutdown instructions for operators moving to systemd. [PR #67](https://github.com/risechain/rise-node/pull/67)
