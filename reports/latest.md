# Verified Open-Source DeFi Protocols

**Snapshot:** 2026-12-23
**Sources:** `https://api.llama.fi/protocols` + GitHub REST API `/users/{org}/repos`

## Verdict Summary

- **VERIFIED** — org has at least one contract-bearing repo: **140**
- **NO_CONTRACT_REPO** — org exists but only frontend/SDK/docs detected: **56**
- **ORG_404** — declared github org returns 404: **1**

## Classification heuristic

A repo is flagged as a contract repo if any of:
- Primary language ∈ {Solidity, Vyper, Move, Cairo, Huff, FunC, Tact, Sway, Clarity, Plutus, Haskell}
- Primary language = Rust **and** name/description contains a chain keyword (cosmwasm, anchor, near, solana, terra, injective, sei, osmosis)
- Primary language = TypeScript **and** name/description mentions hardhat, foundry, or smart-contract
- Repo name contains `contracts`, `protocol`, `core`, `hardhat`, `foundry`, `cosmwasm`, or `anchor`

**Caveats:** GitHub's auto-detected primary language only; multi-language monorepos may be misclassified. Forks & archived repos are skipped. Manual spot-check is still recommended before forking or integrating with a protocol.

---

## VERIFIED — 140 protocols

| # | Protocol | TVL | Category | Chains | GitHub | Contract Repo(s) |
|---|---|---|---|---|---|---|
| 1 | **Orbit Bridge** | $4.83M | Bridge | Ripple, Binance, WEMIX +8 | [orbit-chain](https://github.com/orbit-chain) | [bridge-contract](https://github.com/orbit-chain/bridge-contract) `Solidity` ★14<br>[ethereum-orbit-dai](https://github.com/orbit-chain/ethereum-orbit-dai) `Solidity` ★5 |
| 2 | **Equilibria** | $4.81M | Yield | Ethereum, Binance, Arbitrum +7 | [eqbtech](https://github.com/eqbtech) | [equilibria-contracts](https://github.com/eqbtech/equilibria-contracts) `Solidity` ★13<br>[artmetis-contracts](https://github.com/eqbtech/artmetis-contracts) `Solidity` ★0<br>[biubiujoy-contracts](https://github.com/eqbtech/biubiujoy-contracts) `Solidity` ★0 |
| 3 | **BiFi** | $4.80M | Lending | Bifrost Network, Binance, Ethereum +2 | [bifrost-platform](https://github.com/bifrost-platform) | [BIFI](https://github.com/bifrost-platform/BIFI) `Solidity` ★28<br>[BiFi-Bifrost-Extension-Contract](https://github.com/bifrost-platform/BiFi-Bifrost-Extension-Contract) `Solidity` ★5<br>[BiFi-staking-protocol](https://github.com/bifrost-platform/BiFi-staking-protocol) `Solidity` ★10 +2 more |
| 4 | **Osmosis DEX** | $4.63M | Dexs | Osmosis | [osmosis-labs](https://github.com/osmosis-labs) | [osmosis-rust](https://github.com/osmosis-labs/osmosis-rust) `Rust` ★62<br>[beaker](https://github.com/osmosis-labs/beaker) `Rust` ★106<br>[orderbook](https://github.com/osmosis-labs/orderbook) `Rust` ★24 +2 more |
| 5 | **Belt Finance** | $4.58M | Yield | Binance, Klaytn, Heco | [BeltFi](https://github.com/BeltFi) | [belt-contract](https://github.com/BeltFi/belt-contract) `Solidity` ★29 |
| 6 | **Mezo Bridge** | $4.49M | Bridge | Ethereum | [thesis](https://github.com/thesis) | [solidity-contracts](https://github.com/thesis/solidity-contracts) `JavaScript` ★2 |
| 7 | **Harmonix Finance** | $4.22M | Yield | Hyperliquid L1, Arbitrum, Ethereum +1 | [harmonixfi](https://github.com/harmonixfi) | [core-smart-contract](https://github.com/harmonixfi/core-smart-contract) `TypeScript` ★0 |
| 8 | **Vires Finance** | $4.19M | Lending | Waves | [viresfinance](https://github.com/viresfinance) | [protocol](https://github.com/viresfinance/protocol) `` ★14 |
| 9 | **AlphaX** | $4.14M | Derivatives | Binance, Ethereum, Tron +1 | [AlphaX-Protocol](https://github.com/AlphaX-Protocol) | [AlphaX-Protocol-Contract-Tron](https://github.com/AlphaX-Protocol/AlphaX-Protocol-Contract-Tron) `JavaScript` ★1<br>[AlphaX-Protocol-Contract](https://github.com/AlphaX-Protocol/AlphaX-Protocol-Contract) `JavaScript` ★0 |
| 10 | **Superfluid** | $4.03M | Payments | Ethereum, Base, Polygon +7 | [superfluid-finance](https://github.com/superfluid-finance) | [averagex-contracts-cloned](https://github.com/superfluid-finance/averagex-contracts-cloned) `Solidity` ★7<br>[torex-basic-liquidity-mover](https://github.com/superfluid-finance/torex-basic-liquidity-mover) `Solidity` ★3 |
| 11 | **Easedefi.org** | $3.89M | Insurance | Ethereum | [EaseDeFi](https://github.com/EaseDeFi) | [arNFT](https://github.com/EaseDeFi/arNFT) `Solidity` ★7<br>[arNXMV2](https://github.com/EaseDeFi/arNXMV2) `Solidity` ★0<br>[arShield](https://github.com/EaseDeFi/arShield) `Solidity` ★0 +2 more |
| 12 | **Pickle** | $3.88M | Yield Aggregator | Ethereum, Polygon, Optimism +9 | [pickle-finance](https://github.com/pickle-finance) | [protocol](https://github.com/pickle-finance/protocol) `Solidity` ★127<br>[contracts](https://github.com/pickle-finance/contracts) `` ★153<br>[saviour-scripts](https://github.com/pickle-finance/saviour-scripts) `Solidity` ★7 +2 more |
| 13 | **EVAA Protocol** | $3.82M | Lending | TON | [evaafi](https://github.com/evaafi) | [contracts](https://github.com/evaafi/contracts) `` ★55<br>[dao-contracts](https://github.com/evaafi/dao-contracts) `` ★6 |
| 14 | **Quarry** | $3.80M | Yield | Solana | [QuarryProtocol](https://github.com/QuarryProtocol) | [carrara](https://github.com/QuarryProtocol/carrara) `Move` ★3 |
| 15 | **ICHI** | $3.45M | Liquidity Manager | Hedera, Base, Ethereum +24 | [ichifarm](https://github.com/ichifarm) | [ichi-farming](https://github.com/ichifarm/ichi-farming) `Solidity` ★7<br>[ichi-governance](https://github.com/ichifarm/ichi-governance) `Solidity` ★4<br>[ichi](https://github.com/ichifarm/ichi) `Solidity` ★3 +1 more |
| 16 | **Api3** | $3.39M | Risk Curators | Ethereum, Base | [api3dao](https://github.com/api3dao) | [oev-v1-compound-bot](https://github.com/api3dao/oev-v1-compound-bot) `Solidity` ★6<br>[contracts](https://github.com/api3dao/contracts) `TypeScript` ★16<br>[api3-contracts](https://github.com/api3dao/api3-contracts) `Solidity` ★23 +2 more |
| 17 | **Hakka Finance** | $3.34M | Derivatives | Ethereum, Binance | [hakkafinance](https://github.com/hakkafinance) | [hakka](https://github.com/hakkafinance/hakka) `Solidity` ★2<br>[blackholeswap](https://github.com/hakkafinance/blackholeswap) `Solidity` ★11<br>[BugBounty](https://github.com/hakkafinance/BugBounty) `Solidity` ★1 |
| 18 | **Troves** | $3.31M | Yield | Starknet | [trovesfi](https://github.com/trovesfi) | [ekubo-cl-vaults](https://github.com/trovesfi/ekubo-cl-vaults) `Cairo` ★0<br>[vesu-strategies](https://github.com/trovesfi/vesu-strategies) `Cairo` ★0 |
| 19 | **Stakingverse** | $3.25M | Liquid Staking | Ethereum, LUKSO | [Stakingverse](https://github.com/Stakingverse) | [pool-contracts](https://github.com/Stakingverse/pool-contracts) `Solidity` ★2 |
| 20 | **xExchange** | $3.01M | Dexs | Elrond | [multiversx](https://github.com/multiversx) | [mx-sdk-js-core](https://github.com/multiversx/mx-sdk-js-core) `TypeScript` ★73<br>[mx-chain-core-go](https://github.com/multiversx/mx-chain-core-go) `Go` ★11<br>[mx-contracts-rs](https://github.com/multiversx/mx-contracts-rs) `Rust` ★12 |
| 21 | **Stafi** | $2.90M | Liquid Staking | Ethereum, Solana, Binance +2 | [stafiprotocol](https://github.com/stafiprotocol) | [svm-staking-contracts](https://github.com/stafiprotocol/svm-staking-contracts) `Rust` ★1<br>[neutron-lsd-contracts](https://github.com/stafiprotocol/neutron-lsd-contracts) `Rust` ★0<br>[svm-lsd-contracts](https://github.com/stafiprotocol/svm-lsd-contracts) `Rust` ★0 +2 more |
| 22 | **Youves** | $2.81M | Synthetics | Tezos | [youves-com](https://github.com/youves-com) | [youves-smart-contract](https://github.com/youves-com/youves-smart-contract) `Python` ★10 |
| 23 | **Bunny** | $2.77M | Yield | Binance, Polygon | [PancakeBunny-finance](https://github.com/PancakeBunny-finance) | [qubit-finance](https://github.com/PancakeBunny-finance/qubit-finance) `Solidity` ★31<br>[Bunny](https://github.com/PancakeBunny-finance/Bunny) `Solidity` ★176<br>[PolygonBUNNY](https://github.com/PancakeBunny-finance/PolygonBUNNY) `Solidity` ★4 +1 more |
| 24 | **Hop Protocol** | $2.77M | Cross Chain Bridge | Ethereum, Optimism, Arbitrum +4 | [hop-protocol](https://github.com/hop-protocol) | [contracts](https://github.com/hop-protocol/contracts) `TypeScript` ★232<br>[messenger](https://github.com/hop-protocol/messenger) `Solidity` ★1<br>[rails](https://github.com/hop-protocol/rails) `Solidity` ★1 +1 more |
| 25 | **LlamaPay** | $2.66M | Payments | Binance, Arbitrum, Ethereum +19 | [LlamaPay](https://github.com/LlamaPay) | [llamapay](https://github.com/LlamaPay/llamapay) `Solidity` ★187<br>[llamapay-v2](https://github.com/LlamaPay/llamapay-v2) `Solidity` ★40<br>[subscription-contracts](https://github.com/LlamaPay/subscription-contracts) `TypeScript` ★4 +2 more |
| 26 | **Neverland** | $2.51M | Lending | Monad | [Neverland-Money](https://github.com/Neverland-Money) | [neverland-tokenomics](https://github.com/Neverland-Money/neverland-tokenomics) `Solidity` ★0<br>[neverland-wrapped-tokens](https://github.com/Neverland-Money/neverland-wrapped-tokens) `Solidity` ★1 |
| 27 | **CLever** | $2.44M | Yield | Ethereum | [AladdinDAO](https://github.com/AladdinDAO) | [aladdin-v3-contracts](https://github.com/AladdinDAO/aladdin-v3-contracts) `TypeScript` ★60<br>[aladdin-v2-contracts](https://github.com/AladdinDAO/aladdin-v2-contracts) `Solidity` ★4<br>[fx-protocol-contracts](https://github.com/AladdinDAO/fx-protocol-contracts) `Solidity` ★18 +2 more |
| 28 | **Badger DAO** | $2.05M | Yield Aggregator | Ethereum, Arbitrum, Polygon +2 | [Badger-Finance](https://github.com/Badger-Finance) | [strategy-convex-staking-optimizer](https://github.com/Badger-Finance/strategy-convex-staking-optimizer) `Solidity` ★9<br>[digg-core](https://github.com/Badger-Finance/digg-core) `JavaScript` ★22<br>[badger-registry](https://github.com/Badger-Finance/badger-registry) `Solidity` ★4 +2 more |
| 29 | **iAero Protocol** | $1.86M | Liquid Staking | Base | [iaeroProtocol](https://github.com/iaeroProtocol) | [ContractEventsBots](https://github.com/iaeroProtocol/ContractEventsBots) `JavaScript` ★0<br>[PerpBond](https://github.com/iaeroProtocol/PerpBond) `Solidity` ★0 |
| 30 | **STRK20** | $1.83M | Privacy | Starknet | [starkware-libs](https://github.com/starkware-libs) | [starkex-contracts](https://github.com/starkware-libs/starkex-contracts) `Solidity` ★297<br>[veedo](https://github.com/starkware-libs/veedo) `Solidity` ★80<br>[starkware-starknet-utils](https://github.com/starkware-libs/starkware-starknet-utils) `Cairo` ★4 +2 more |
| 31 | **Privacy Boost** | $1.82M | Privacy | Base, Optimism, Soneium | [sunnyside-io](https://github.com/sunnyside-io) | [privacy-boost-protocol](https://github.com/sunnyside-io/privacy-boost-protocol) `Solidity` ★15 |
| 32 | **Ledgity Yield** | $1.76M | Yield | Base, Linea, Arbitrum +2 | [LedgityLabs](https://github.com/LedgityLabs) | [ledgity-v2-contracts](https://github.com/LedgityLabs/ledgity-v2-contracts) `Solidity` ★2<br>[LDY-token](https://github.com/LedgityLabs/LDY-token) `Solidity` ★3 |
| 33 | **HiYield** | $1.73M | RWA | Avalanche, Canto | [lydialabs](https://github.com/lydialabs) | [waifu-token-hackathon](https://github.com/lydialabs/waifu-token-hackathon) `Solidity` ★0 |
| 34 | **OroSwap** | $1.72M | Dexs | ZIGChain | [oroswap](https://github.com/oroswap) | [oroswap-core](https://github.com/oroswap/oroswap-core) `Rust` ★0<br>[oro-evm](https://github.com/oroswap/oro-evm) `Solidity` ★0 |
| 35 | **Bitflow** | $1.71M | Dexs | Stacks | [BitflowFinance](https://github.com/BitflowFinance) | [bitflow-dlmm](https://github.com/BitflowFinance/bitflow-dlmm) `Clarity` ★0<br>[bitflow](https://github.com/BitflowFinance/bitflow) `Clarity` ★4 |
| 36 | **Gamma** | $1.69M | Liquidity Manager | Ethereum, Binance, Polygon +33 | [GammaStrategies](https://github.com/GammaStrategies) | [gamma-univ4-limit-order-hook](https://github.com/GammaStrategies/gamma-univ4-limit-order-hook) `Solidity` ★5<br>[GammaV2](https://github.com/GammaStrategies/GammaV2) `Solidity` ★0<br>[eulerswap-delta-neutral-strategy](https://github.com/GammaStrategies/eulerswap-delta-neutral-strategy) `Solidity` ★3 +1 more |
| 37 | **Bio Protocol** | $1.68M | Launchpad | Ethereum, Base | [bio-xyz](https://github.com/bio-xyz) | [vesting-contracts](https://github.com/bio-xyz/vesting-contracts) `Solidity` ★2<br>[token-contracts](https://github.com/bio-xyz/token-contracts) `Solidity` ★1<br>[cerebrumdao-token](https://github.com/bio-xyz/cerebrumdao-token) `Solidity` ★0 +1 more |
| 38 | **Travessia Credit** | $1.65M | RWA | Avalanche, Ethereum, Polygon +2 | [RedVeil](https://github.com/RedVeil) | [Travessia-Commodity-Tracking](https://github.com/RedVeil/Travessia-Commodity-Tracking) `Solidity` ★0<br>[FixedForexUSDC](https://github.com/RedVeil/FixedForexUSDC) `Solidity` ★0<br>[YieldForge](https://github.com/RedVeil/YieldForge) `Solidity` ★0 +2 more |
| 39 | **Astroport** | $1.59M | Dexs | Terra2, Injective, Osmosis +2 | [astroport-fi](https://github.com/astroport-fi) | [astroport-core](https://github.com/astroport-fi/astroport-core) `Rust` ★166<br>[astro-generator-proxy-contracts](https://github.com/astroport-fi/astro-generator-proxy-contracts) `Rust` ★4<br>[astroport-on-osmosis](https://github.com/astroport-fi/astroport-on-osmosis) `Rust` ★0 |
| 40 | **Reflexer** | $1.59M | CDP | Ethereum | [reflexer-labs](https://github.com/reflexer-labs) | [geb-keeper-flash-proxy](https://github.com/reflexer-labs/geb-keeper-flash-proxy) `Solidity` ★4<br>[geb-darkfix](https://github.com/reflexer-labs/geb-darkfix) `Solidity` ★1<br>[merkle-distributor](https://github.com/reflexer-labs/merkle-distributor) `Solidity` ★7 +2 more |
| 41 | **LandX Finance** | $1.58M | RWA | Ethereum | [LandXit](https://github.com/LandXit) | [land-x-smart-contracts](https://github.com/LandXit/land-x-smart-contracts) `JavaScript` ★8 |
| 42 | **OmniBTC** | $1.57M | Lending | Sui, Base, Arbitrum +5 | [OmniBTC](https://github.com/OmniBTC) | [OmniSwap](https://github.com/OmniBTC/OmniSwap) `Solidity` ★83<br>[Sui-AMM-swap](https://github.com/OmniBTC/Sui-AMM-swap) `Move` ★87<br>[OmniBridge](https://github.com/OmniBTC/OmniBridge) `Move` ★35 +2 more |
| 43 | **Umia** | $1.57M | Launchpad | Base | [umiafinance](https://github.com/umiafinance) | [attestor-core](https://github.com/umiafinance/attestor-core) `TypeScript` ★1<br>[protocol](https://github.com/umiafinance/protocol) `Solidity` ★7 |
| 44 | **Ostium** | $1.56M | Derivatives | Arbitrum | [0xOstium](https://github.com/0xOstium) | [smart-contracts-public](https://github.com/0xOstium/smart-contracts-public) `Solidity` ★14 |
| 45 | **QiDao** | $1.53M | CDP | Polygon, Base, Ethereum +11 | [0xlaozi](https://github.com/0xlaozi) | [qidao](https://github.com/0xlaozi/qidao) `Solidity` ★73 |
| 46 | **Trueo** | $1.49M | Prediction Market | Base | [trueo-protocol](https://github.com/trueo-protocol) | [trueo-contracts](https://github.com/trueo-protocol/trueo-contracts) `Solidity` ★18 |
| 47 | **INIT Capital** | $1.49M | Lending | Mantle, Blast | [init-capital](https://github.com/init-capital) | [init-capital-contracts](https://github.com/init-capital/init-capital-contracts) `Solidity` ★0<br>[init-core-public](https://github.com/init-capital/init-core-public) `` ★0 |
| 48 | **Magma** | $1.46M | Dexs | Sui | [MagmaFinanceIO](https://github.com/MagmaFinanceIO) | [magma_core_caps_interface](https://github.com/MagmaFinanceIO/magma_core_caps_interface) `Move` ★0<br>[magma_core_clmm_interface](https://github.com/MagmaFinanceIO/magma_core_clmm_interface) `Move` ★0<br>[magma-core-public](https://github.com/MagmaFinanceIO/magma-core-public) `Move` ★0 +2 more |
| 49 | **Angle** | $1.45M | CDP | Ethereum, Arbitrum, Polygon +5 | [AngleProtocol](https://github.com/AngleProtocol) | [merkl-contracts](https://github.com/AngleProtocol/merkl-contracts) `Solidity` ★90<br>[angle-core](https://github.com/AngleProtocol/angle-core) `HTML` ★91<br>[angle-multisig](https://github.com/AngleProtocol/angle-multisig) `Solidity` ★2 +2 more |
| 50 | **Kinza Finance** | $1.40M | Lending | Binance, Op_Bnb, Ethereum +1 | [Kinza-Finance](https://github.com/Kinza-Finance) | [omnichain-kBTC](https://github.com/Kinza-Finance/omnichain-kBTC) `Solidity` ★2<br>[KZA-1.0](https://github.com/Kinza-Finance/KZA-1.0) `Solidity` ★4<br>[kbBTC](https://github.com/Kinza-Finance/kbBTC) `Solidity` ★0 |
| 51 | **Yala** | $1.37M | CDP | Bitcoin, Ethereum | [yalaorg](https://github.com/yalaorg) | [yala-protocol-contracts](https://github.com/yalaorg/yala-protocol-contracts) `Solidity` ★13 |
| 52 | **Hubble** | $1.31M | CDP | Solana | [hubbleprotocol](https://github.com/hubbleprotocol) | [solana-setup-action](https://github.com/hubbleprotocol/solana-setup-action) `Rust` ★1<br>[anchor-bpf-template](https://github.com/hubbleprotocol/anchor-bpf-template) `Rust` ★1 |
| 53 | **Trisolaris** | $1.29M | Dexs | Aurora | [trisolaris-labs](https://github.com/trisolaris-labs) | [trisolaris_core](https://github.com/trisolaris-labs/trisolaris_core) `TypeScript` ★20 |
| 54 | **NFTX** | $1.28M | NFT Marketplace | Ethereum, Arbitrum | [NFTX-project](https://github.com/NFTX-project) | [nftx-protocol-v2](https://github.com/NFTX-project/nftx-protocol-v2) `Solidity` ★120<br>[nftx-protocol-v3](https://github.com/NFTX-project/nftx-protocol-v3) `Solidity` ★21<br>[nftx-protocol-v2.1](https://github.com/NFTX-project/nftx-protocol-v2.1) `Solidity` ★1 +2 more |
| 55 | **Swappi** | $1.21M | Dexs | Conflux | [swappidex](https://github.com/swappidex) | [swappi-periphery](https://github.com/swappidex/swappi-periphery) `Solidity` ★7<br>[swappi-farm](https://github.com/swappidex/swappi-farm) `Solidity` ★3<br>[swappi-core](https://github.com/swappidex/swappi-core) `TypeScript` ★5 |
| 56 | **deBridge** | $1.16M | Bridge | Ethereum, Binance, Arbitrum +3 | [debridge-finance](https://github.com/debridge-finance) | [debridge-contracts-v1](https://github.com/debridge-finance/debridge-contracts-v1) `JavaScript` ★60<br>[hardhat-debridge](https://github.com/debridge-finance/hardhat-debridge) `TypeScript` ★23<br>[de-solana-client](https://github.com/debridge-finance/de-solana-client) `Rust` ★3 +2 more |
| 57 | **MDEX** | $1.14M | Dexs | Binance, Bittorrent, Heco | [mdexSwap](https://github.com/mdexSwap) | [contracts](https://github.com/mdexSwap/contracts) `Solidity` ★135 |
| 58 | **Goldfinch** | $1.13M | Uncollateralized Lending | Ethereum | [goldfinch-eng](https://github.com/goldfinch-eng) | [mono](https://github.com/goldfinch-eng/mono) `Solidity` ★66<br>[goldfinch-contracts](https://github.com/goldfinch-eng/goldfinch-contracts) `Solidity` ★58 |
| 59 | **OpenBook** | $1.12M | Dexs | Solana | [openbook-dex](https://github.com/openbook-dex) | [openbook-v2](https://github.com/openbook-dex/openbook-v2) `Rust` ★264<br>[program](https://github.com/openbook-dex/program) `Rust` ★212 |
| 60 | **KaoyaSwap** | $1.06M | Dexs | Binance | [kaoya1125](https://github.com/kaoya1125) | [contracts](https://github.com/kaoya1125/contracts) `Solidity` ★0 |
| 61 | **CHATEAU** | $1.02M | RWA | Plasma | [chateau-capital](https://github.com/chateau-capital) | [ca](https://github.com/chateau-capital/ca) `Solidity` ★1 |
| 62 | **RealtyX** | $1.02M | RWA | Base, Plume Mainnet | [HomuraAcc](https://github.com/HomuraAcc) | [The-Realtyx-Smart-Contracts](https://github.com/HomuraAcc/The-Realtyx-Smart-Contracts) `Solidity` ★3 |
| 63 | **Angstrom** | $1.00M | Dexs | Ethereum | [SorellaLabs](https://github.com/SorellaLabs) | [l2-angstrom](https://github.com/SorellaLabs/l2-angstrom) `Solidity` ★4<br>[super-sol](https://github.com/SorellaLabs/super-sol) `Solidity` ★11 |
| 64 | **Isle Finance** | $969k | RWA | Hedera | [isle-labs](https://github.com/isle-labs) | [isle-enterprise-contract](https://github.com/isle-labs/isle-enterprise-contract) `Solidity` ★4 |
| 65 | **Wombat Exchange** | $959k | Dexs | Binance, Arbitrum, Avalanche +7 | [wombat-exchange](https://github.com/wombat-exchange) | [v1-core](https://github.com/wombat-exchange/v1-core) `Solidity` ★18 |
| 66 | **Reflect Tranches** | $958k | Yield | Solana | [palindrome-eng](https://github.com/palindrome-eng) | [contract-interfaces](https://github.com/palindrome-eng/contract-interfaces) `` ★0 |
| 67 | **Ambient** | $947k | Dexs | Scroll, Ethereum, Plume Mainnet +4 | [CrocSwap](https://github.com/CrocSwap) | [CrocSwap-protocol](https://github.com/CrocSwap/CrocSwap-protocol) `TypeScript` ★79<br>[crocswap-router-compat](https://github.com/CrocSwap/crocswap-router-compat) `Solidity` ★0 |
| 68 | **Lisk Bridge** | $944k | Canonical Bridge | Ethereum | [LiskHQ](https://github.com/LiskHQ) | [lisk-contracts](https://github.com/LiskHQ/lisk-contracts) `Solidity` ★17 |
| 69 | **Kromatika** | $930k | Dexs | Optimism, Ethereum, Arbitrum +1 | [Kromatika-Finance](https://github.com/Kromatika-Finance) | [MetaSwap](https://github.com/Kromatika-Finance/MetaSwap) `Solidity` ★0 |
| 70 | **Augur** | $920k | Prediction Market | Ethereum | [AugurProject](https://github.com/AugurProject) | [augur-core](https://github.com/AugurProject/augur-core) `TypeScript` ★585<br>[Lituus-CS](https://github.com/AugurProject/Lituus-CS) `Solidity` ★0<br>[oracle-research](https://github.com/AugurProject/oracle-research) `Solidity` ★6 |
| 71 | **Yamato Protocol** | $916k | CDP | Ethereum | [DeFiGeek-Community](https://github.com/DeFiGeek-Community) | [yamato](https://github.com/DeFiGeek-Community/yamato) `Solidity` ★4<br>[yamato-commodities](https://github.com/DeFiGeek-Community/yamato-commodities) `Solidity` ★0<br>[ve-factory](https://github.com/DeFiGeek-Community/ve-factory) `Solidity` ★1 |
| 72 | **Mitosis** | $854k | Onchain Capital Allocator | Binance, Linea, Arbitrum +9 | [mitosis-org](https://github.com/mitosis-org) | [protocol](https://github.com/mitosis-org/protocol) `Solidity` ★17<br>[dn404x](https://github.com/mitosis-org/dn404x) `Solidity` ★3<br>[protocol-dapp-template](https://github.com/mitosis-org/protocol-dapp-template) `Solidity` ★1 +1 more |
| 73 | **Nami** | $841k | Dexs | Base, Robinhood Chain, Ethereum | [namifi](https://github.com/namifi) | [Nami-Protocol](https://github.com/namifi/Nami-Protocol) `Solidity` ★0 |
| 74 | **SHUI** | $834k | Liquid Staking | Conflux | [Shui-LST](https://github.com/Shui-LST) | [shui-lsd-core](https://github.com/Shui-LST/shui-lsd-core) `Solidity` ★1 |
| 75 | **ForgeYields** | $821k | Onchain Capital Allocator | Starknet, Ethereum | [ForgeYields](https://github.com/ForgeYields) | [starknet_vault_kit](https://github.com/ForgeYields/starknet_vault_kit) `Cairo` ★11 |
| 76 | **Overtime** | $804k | Prediction Market | Arbitrum, Base, Optimism +3 | [thales-markets](https://github.com/thales-markets) | [solana-contracts](https://github.com/thales-markets/solana-contracts) `JavaScript` ★0 |
| 77 | **Ellipsis Finance** | $796k | Dexs | Binance | [ellipsis-finance](https://github.com/ellipsis-finance) | [ellipsis-v2](https://github.com/ellipsis-finance/ellipsis-v2) `Solidity` ★13 |
| 78 | **Rari Capital** | $782k | Yield Aggregator | Ethereum, Arbitrum | [Rari-Capital](https://github.com/Rari-Capital) | [nova-interfaces](https://github.com/Rari-Capital/nova-interfaces) `Solidity` ★10<br>[nova-invariants](https://github.com/Rari-Capital/nova-invariants) `Solidity` ★6<br>[fuse-v1](https://github.com/Rari-Capital/fuse-v1) `Solidity` ★2 +2 more |
| 79 | **Kai Finance** | $770k | Leveraged Farming | Sui | [kunalabs-io](https://github.com/kunalabs-io) | [sui-smart-contracts](https://github.com/kunalabs-io/sui-smart-contracts) `Move` ★87 |
| 80 | **CityCoins** | $752k | Yield | Stacks | [citycoins](https://github.com/citycoins) | [protocol](https://github.com/citycoins/protocol) `Clarity` ★7<br>[protocol-api](https://github.com/citycoins/protocol-api) `TypeScript` ★1 |
| 81 | **Mendi Finance** | $708k | Lending | Linea | [mendi-finance](https://github.com/mendi-finance) | [lending-protocol](https://github.com/mendi-finance/lending-protocol) `Solidity` ★5<br>[staking-protocol](https://github.com/mendi-finance/staking-protocol) `TypeScript` ★3 |
| 82 | **BlazeSwap** | $700k | Dexs | Flare, Songbird | [blazeswap](https://github.com/blazeswap) | [contracts](https://github.com/blazeswap/contracts) `TypeScript` ★6 |
| 83 | **DIEM Relay** | $687k | Liquid Staking | Base | [Figu3](https://github.com/Figu3) | [clear-morpho-adapter](https://github.com/Figu3/clear-morpho-adapter) `Solidity` ★0<br>[diem-relay](https://github.com/Figu3/diem-relay) `Solidity` ★0<br>[sonic-earn-recovery-system](https://github.com/Figu3/sonic-earn-recovery-system) `Solidity` ★0 +2 more |
| 84 | **Deriverse** | $685k | Dexs | Solana | [deriverse](https://github.com/deriverse) | [drv-smart-contract-common](https://github.com/deriverse/drv-smart-contract-common) `Rust` ★0 |
| 85 | **B.Protocol** | $661k | Liquidations | Ethereum, Arbitrum, Polygon +1 | [backstop-protocol](https://github.com/backstop-protocol) | [ERC-7770](https://github.com/backstop-protocol/ERC-7770) `Solidity` ★0<br>[smart-ltv](https://github.com/backstop-protocol/smart-ltv) `Solidity` ★0<br>[B.Protocol-data](https://github.com/backstop-protocol/B.Protocol-data) `TypeScript` ★0 +2 more |
| 86 | **Hyperion** | $652k | Dexs | Aptos | [Hyperionxyz](https://github.com/Hyperionxyz) | [pyth-dep](https://github.com/Hyperionxyz/pyth-dep) `Move` ★0<br>[dex-multiagent-example](https://github.com/Hyperionxyz/dex-multiagent-example) `Move` ★0<br>[hyperion-interface](https://github.com/Hyperionxyz/hyperion-interface) `Move` ★9 |
| 87 | **Suzaku** | $650k | Restaking | Avalanche | [suzaku-network](https://github.com/suzaku-network) | [suzaku-core](https://github.com/suzaku-network/suzaku-core) `Solidity` ★1<br>[suzaku-contracts-library](https://github.com/suzaku-network/suzaku-contracts-library) `Solidity` ★8<br>[suzaku-deployer](https://github.com/suzaku-network/suzaku-deployer) `Solidity` ★0 |
| 88 | **USD8** | $647k | Insurance | Ethereum | [Usd8-fi](https://github.com/Usd8-fi) | [usd8-core](https://github.com/Usd8-fi/usd8-core) `Solidity` ★1<br>[Usd8-fi-usd8-cover-score](https://github.com/Usd8-fi/Usd8-fi-usd8-cover-score) `TypeScript` ★0<br>[usd8-boosters-NFT](https://github.com/Usd8-fi/usd8-boosters-NFT) `Solidity` ★0 |
| 89 | **Lets Get HAI** | $642k | CDP | Optimism | [hai-on-op](https://github.com/hai-on-op) | [core](https://github.com/hai-on-op/core) `Solidity` ★40<br>[altar-of-rai-contracts](https://github.com/hai-on-op/altar-of-rai-contracts) `Solidity` ★0<br>[governance](https://github.com/hai-on-op/governance) `Solidity` ★0 |
| 90 | **WingRiders** | $627k | Dexs | Cardano | [WingRiders](https://github.com/WingRiders) | [launchpad-contracts](https://github.com/WingRiders/launchpad-contracts) `Haskell` ★0<br>[rapid-dex-contracts](https://github.com/WingRiders/rapid-dex-contracts) `Aiken` ★0<br>[dex-v2-contracts](https://github.com/WingRiders/dex-v2-contracts) `Haskell` ★1 +2 more |
| 91 | **10KSwap** | $599k | Dexs | Starknet | [10k-swap](https://github.com/10k-swap) | [10k_swap-contracts](https://github.com/10k-swap/10k_swap-contracts) `Cairo` ★58 |
| 92 | **BearnFi** | $589k | Yield | Binance | [bearn-defi](https://github.com/bearn-defi) | [bearn-smartcontracts](https://github.com/bearn-defi/bearn-smartcontracts) `Solidity` ★6<br>[bdex-smartcontracts](https://github.com/bearn-defi/bdex-smartcontracts) `TypeScript` ★0<br>[bvaults-smartcontracts](https://github.com/bearn-defi/bvaults-smartcontracts) `Solidity` ★0 |
| 93 | **Teller** | $582k | Lending | Base, Ethereum, Arbitrum +6 | [teller-protocol](https://github.com/teller-protocol) | [teller-protocol-v1](https://github.com/teller-protocol/teller-protocol-v1) `Solidity` ★105<br>[teller-protocol-v2](https://github.com/teller-protocol/teller-protocol-v2) `Rust` ★17<br>[teller-tx-debug-suite](https://github.com/teller-protocol/teller-tx-debug-suite) `Solidity` ★0 +2 more |
| 94 | **VETRO** | $573k | CDP | Ethereum | [vetro-protocol](https://github.com/vetro-protocol) | [vetro-contracts](https://github.com/vetro-protocol/vetro-contracts) `Solidity` ★2<br>[Safe-guard](https://github.com/vetro-protocol/Safe-guard) `Solidity` ★1 |
| 95 | **Hegic** | $547k | Options | Ethereum, Arbitrum | [hegic](https://github.com/hegic) | [contracts](https://github.com/hegic/contracts) `TypeScript` ★11<br>[old-contracts](https://github.com/hegic/old-contracts) `` ★8<br>[hegic-hardcore-beta](https://github.com/hegic/hegic-hardcore-beta) `TypeScript` ★2 +1 more |
| 96 | **KEEP Network** | $545k | Cross Chain Bridge | Ethereum | [keep-network](https://github.com/keep-network) | [hardhat-helpers](https://github.com/keep-network/hardhat-helpers) `TypeScript` ★3<br>[contracts-migrate-action](https://github.com/keep-network/contracts-migrate-action) `` ★0 |
| 97 | **VaultCraft** | $534k | Yield | Arbitrum, Ethereum, Polygon +4 | [Popcorn-Limited](https://github.com/Popcorn-Limited) | [gauges](https://github.com/Popcorn-Limited/gauges) `Solidity` ★0<br>[audit-04-24](https://github.com/Popcorn-Limited/audit-04-24) `Solidity` ★0<br>[xvcx-bridges](https://github.com/Popcorn-Limited/xvcx-bridges) `Solidity` ★0 +2 more |
| 98 | **ALEX** | $530k | Dexs | Stacks | [alexgo-io](https://github.com/alexgo-io) | [alex-v1](https://github.com/alexgo-io/alex-v1) `Clarity` ★41<br>[ord-bitcoincore-rpc](https://github.com/alexgo-io/ord-bitcoincore-rpc) `Rust` ★0<br>[alex-orderbook-public](https://github.com/alexgo-io/alex-orderbook-public) `Clarity` ★0 +2 more |
| 99 | **Dinosaur Eggs** | $504k | Dexs | Binance | [Dinosaur-eggs](https://github.com/Dinosaur-eggs) | [core](https://github.com/Dinosaur-eggs/core) `Solidity` ★24 |
| 100 | **Kaskad** | $494k | Lending | Robinhood Chain, Igra | [Kaskad-Lending](https://github.com/Kaskad-Lending) | [kaskad-nuntius-contracts](https://github.com/Kaskad-Lending/kaskad-nuntius-contracts) `Solidity` ★1<br>[kaskad-pontifex](https://github.com/Kaskad-Lending/kaskad-pontifex) `Solidity` ★0<br>[kaskad-contracts](https://github.com/Kaskad-Lending/kaskad-contracts) `Solidity` ★0 |
| 101 | **Trevee Earn** | $492k | Yield Aggregator | Sonic, Ethereum, Plasma | [Rings-Protocol](https://github.com/Rings-Protocol) | [rings-contracts](https://github.com/Rings-Protocol/rings-contracts) `Solidity` ★1<br>[rings-wrapper](https://github.com/Rings-Protocol/rings-wrapper) `Solidity` ★0 |
| 102 | **Forest Road Vault** | $489k | RWA | Ethereum | [Forest-Road-Company](https://github.com/Forest-Road-Company) | [forest-road-vault](https://github.com/Forest-Road-Company/forest-road-vault) `Solidity` ★6 |
| 103 | **Nomad** | $487k | Bridge | Ethereum, Moonbeam, Milkomeda +1 | [nomad-xyz](https://github.com/nomad-xyz) | [ExcessivelySafeCall](https://github.com/nomad-xyz/ExcessivelySafeCall) `Solidity` ★245<br>[monorepo](https://github.com/nomad-xyz/monorepo) `Solidity` ★125 |
| 104 | **King Protocol** | $481k | Liquid Restaking | Ethereum | [King-Protocol](https://github.com/King-Protocol) | [king-cross-chain](https://github.com/King-Protocol/king-cross-chain) `Solidity` ★0<br>[king-vaults](https://github.com/King-Protocol/king-vaults) `Solidity` ★0 |
| 105 | **Cover Protocol** | $481k | Insurance | Ethereum | [CoverProtocol](https://github.com/CoverProtocol) | [cover-token-mining](https://github.com/CoverProtocol/cover-token-mining) `Solidity` ★8<br>[cover-core-v1](https://github.com/CoverProtocol/cover-core-v1) `Solidity` ★19<br>[cover-rewards](https://github.com/CoverProtocol/cover-rewards) `Solidity` ★1 +1 more |
| 106 | **Zunami Protocol** | $472k | Yield Aggregator | Ethereum | [ZunamiProtocol](https://github.com/ZunamiProtocol) | [ZunamiProtocolV2](https://github.com/ZunamiProtocol/ZunamiProtocolV2) `TypeScript` ★1 |
| 107 | **WanSwap Dex** | $464k | Dexs | Wanchain | [wanswap](https://github.com/wanswap) | [wasp-assist](https://github.com/wanswap/wasp-assist) `Solidity` ★1<br>[funny-auction-contracts](https://github.com/wanswap/funny-auction-contracts) `JavaScript` ★1<br>[wanswap-hive-contracts](https://github.com/wanswap/wanswap-hive-contracts) `Solidity` ★1 |
| 108 | **Aurigami** | $450k | Lending | Aurora | [Aurigami-Finance](https://github.com/Aurigami-Finance) | [aurigami-smart-contracts](https://github.com/Aurigami-Finance/aurigami-smart-contracts) `Solidity` ★0 |
| 109 | **Meson** | $437k | Cross Chain Bridge | BSquared, Merlin, Ethereum +41 | [MesonFi](https://github.com/MesonFi) | [merlin-contracts](https://github.com/MesonFi/merlin-contracts) `Solidity` ★0 |
| 110 | **PsyOptions** | $434k | Options | Solana | [mithraiclabs](https://github.com/mithraiclabs) | [psyoracleutils](https://github.com/mithraiclabs/psyoracleutils) `Rust` ★2<br>[pyth-min](https://github.com/mithraiclabs/pyth-min) `Rust` ★0<br>[psy-macros](https://github.com/mithraiclabs/psy-macros) `Rust` ★1 |
| 111 | **WePiggy** | $434k | Lending | Ethereum, Optimism, Arbitrum +9 | [WePiggy](https://github.com/WePiggy) | [wepiggy-contracts](https://github.com/WePiggy/wepiggy-contracts) `Solidity` ★20<br>[contract_addresses](https://github.com/WePiggy/contract_addresses) `` ★0<br>[wepiggy-contracts-optimism](https://github.com/WePiggy/wepiggy-contracts-optimism) `Solidity` ★0 +1 more |
| 112 | **YFII** | $427k | Yield Aggregator | Ethereum | [yfii](https://github.com/yfii) | [yvault](https://github.com/yfii/yvault) `Solidity` ★60<br>[yficontract](https://github.com/yfii/yficontract) `JavaScript` ★16 |
| 113 | **Hemi Bridge** | $426k | Canonical Bridge | Ethereum | [hemilabs](https://github.com/hemilabs) | [fpmm](https://github.com/hemilabs/fpmm) `Solidity` ★1<br>[veHEMI](https://github.com/hemilabs/veHEMI) `Solidity` ★0<br>[hemi-token](https://github.com/hemilabs/hemi-token) `Solidity` ★0 +2 more |
| 114 | **Perpetual Protocol** | $411k | Derivatives | Optimism, Ethereum | [perpetual-protocol](https://github.com/perpetual-protocol) | [perp-curie-periphery-contract](https://github.com/perpetual-protocol/perp-curie-periphery-contract) `TypeScript` ★16<br>[lugia-contract](https://github.com/perpetual-protocol/lugia-contract) `Solidity` ★1<br>[perp-curie-contract](https://github.com/perpetual-protocol/perp-curie-contract) `TypeScript` ★87 +2 more |
| 115 | **Compound Blue** | $406k | Lending | Polygon | [papercliplabs](https://github.com/papercliplabs) | [nouns-town](https://github.com/papercliplabs/nouns-town) `Solidity` ★1 |
| 116 | **RadioShack** | $397k | Dexs | Binance, Avalanche, Polygon +5 | [radioshackswap](https://github.com/radioshackswap) | [contracts](https://github.com/radioshackswap/contracts) `Solidity` ★2 |
| 117 | **ParyonUSD** | $394k | CDP | Bitcoincash | [ParyonUSD](https://github.com/ParyonUSD) | [contracts](https://github.com/ParyonUSD/contracts) `TypeScript` ★12<br>[verify_contract_deployment](https://github.com/ParyonUSD/verify_contract_deployment) `TypeScript` ★0 |
| 118 | **Pondo Protocol** | $383k | Liquid Staking | Aleo | [ProvableHQ](https://github.com/ProvableHQ) | [dynamic-fee-uniswap-hook](https://github.com/ProvableHQ/dynamic-fee-uniswap-hook) `Solidity` ★0 |
| 119 | **ImmutableX** | $377k | NFT Marketplace | Ethereum | [immutable](https://github.com/immutable) | [imx-migration-contracts](https://github.com/immutable/imx-migration-contracts) `Solidity` ★2<br>[contracts](https://github.com/immutable/contracts) `Solidity` ★46<br>[zkevm-bridge-contracts](https://github.com/immutable/zkevm-bridge-contracts) `Solidity` ★18 +1 more |
| 120 | **MooniSwap** | $375k | Dexs | Ethereum | [1inch](https://github.com/1inch) | [aqua](https://github.com/1inch/aqua) `Solidity` ★120<br>[wdk-protocol-swidge-1inch](https://github.com/1inch/wdk-protocol-swidge-1inch) `JavaScript` ★0<br>[fusion-protocol](https://github.com/1inch/fusion-protocol) `JavaScript` ★70 +2 more |
| 121 | **yAxis** | $368k | Yield Aggregator | Ethereum | [yaxis-project](https://github.com/yaxis-project) | [yaxis-audit](https://github.com/yaxis-project/yaxis-audit) `Solidity` ★6<br>[metavault](https://github.com/yaxis-project/metavault) `Solidity` ★32 |
| 122 | **Scientix** | $366k | Synthetics | Binance | [ScientixFinance](https://github.com/ScientixFinance) | [scientix-contract](https://github.com/ScientixFinance/scientix-contract) `Solidity` ★3 |
| 123 | **Breadchain** | $350k | CDP | xDai | [BreadchainCoop](https://github.com/BreadchainCoop) | [sigstack-near](https://github.com/BreadchainCoop/sigstack-near) `Rust` ★0<br>[GrowKesennuma](https://github.com/BreadchainCoop/GrowKesennuma) `Solidity` ★0<br>[hats-delegated-security](https://github.com/BreadchainCoop/hats-delegated-security) `Solidity` ★0 +2 more |
| 124 | **88mph** | $344k | Lending | Ethereum, Fantom, Avalanche +1 | [88mphapp](https://github.com/88mphapp) | [88mph-contracts](https://github.com/88mphapp/88mph-contracts) `Solidity` ★83<br>[88mph-gauge](https://github.com/88mphapp/88mph-gauge) `Vyper` ★0<br>[Phantasm](https://github.com/88mphapp/Phantasm) `Solidity` ★0 +1 more |
| 125 | **JPEG'd** | $344k | NFT Lending | Ethereum | [jpegd](https://github.com/jpegd) | [core](https://github.com/jpegd/core) `Solidity` ★12 |
| 126 | **SOFA.org** | $338k | Options | Arbitrum, Ethereum, Binance +1 | [sofa-org](https://github.com/sofa-org) | [sofa-protocol](https://github.com/sofa-org/sofa-protocol) `TypeScript` ★10 |
| 127 | **AggreLend** | $329k | Yield Aggregator | Solana | [AggreLend](https://github.com/AggreLend) | [kamino-finance-cpi-integration](https://github.com/AggreLend/kamino-finance-cpi-integration) `Rust` ★4<br>[drift-cpi-integration](https://github.com/AggreLend/drift-cpi-integration) `Rust` ★3<br>[marginfi-integration](https://github.com/AggreLend/marginfi-integration) `Rust` ★3 +1 more |
| 128 | **Nolus Protocol** | $327k | Lending | Nolus, Solana, Neutron +1 | [nolus-protocol](https://github.com/nolus-protocol) | [nolus-core](https://github.com/nolus-protocol/nolus-core) `Go` ★62 |
| 129 | **PinkSwap** | $326k | Dexs | Binance | [pinkmoonfinance](https://github.com/pinkmoonfinance) | [pink-antibot-guide](https://github.com/pinkmoonfinance/pink-antibot-guide) `Solidity` ★52<br>[pinksale-contracts](https://github.com/pinkmoonfinance/pinksale-contracts) `Solidity` ★44 |
| 130 | **FortiFi** | $326k | Yield Aggregator | Avalanche | [0xFortiFi](https://github.com/0xFortiFi) | [Moat-Contracts](https://github.com/0xFortiFi/Moat-Contracts) `Solidity` ★0<br>[FortiFi-Foundry](https://github.com/0xFortiFi/FortiFi-Foundry) `Solidity` ★0<br>[FortiFi-Vaults](https://github.com/0xFortiFi/FortiFi-Vaults) `Solidity` ★1 |
| 131 | **Coffer Protocol** | $322k | Lending | Ethereum | [blockroad-doo](https://github.com/blockroad-doo) | [coffer-smart-contracts](https://github.com/blockroad-doo/coffer-smart-contracts) `Solidity` ★1<br>[coffer-marketplace](https://github.com/blockroad-doo/coffer-marketplace) `Solidity` ★0 |
| 132 | **Ante Finance** | $319k | Insurance | Ethereum, Binance, Avalanche +5 | [antefinance](https://github.com/antefinance) | [ante-community-tests](https://github.com/antefinance/ante-community-tests) `Solidity` ★34<br>[ante-v05-core](https://github.com/antefinance/ante-v05-core) `TypeScript` ★6<br>[ante-v06-core](https://github.com/antefinance/ante-v06-core) `TypeScript` ★1 |
| 133 | **SingularityDAO** | $316k | Yield | Ethereum, Binance | [Singularity-DAO](https://github.com/Singularity-DAO) | [hypercycle-token-contracts](https://github.com/Singularity-DAO/hypercycle-token-contracts) `JavaScript` ★0<br>[migration-contracts](https://github.com/Singularity-DAO/migration-contracts) `TypeScript` ★3<br>[sdao-token-contracts](https://github.com/Singularity-DAO/sdao-token-contracts) `Solidity` ★9 +2 more |
| 134 | **Raindex** | $309k | Dexs | Base, Robinhood Chain, Flare +6 | [rainlanguage](https://github.com/rainlanguage) | [rain.time](https://github.com/rainlanguage/rain.time) `Solidity` ★0<br>[rain.deploy](https://github.com/rainlanguage/rain.deploy) `Solidity` ★0<br>[rainlang](https://github.com/rainlanguage/rainlang) `Solidity` ★16 +2 more |
| 135 | **Cadabra Finance** | $309k | Yield Aggregator | Sonic, Binance, Arbitrum | [cadabra-finance](https://github.com/cadabra-finance) | [cadabra-contracts](https://github.com/cadabra-finance/cadabra-contracts) `Solidity` ★0 |
| 136 | **Siren** | $308k | Options | Ethereum, Polygon, Arbitrum | [sirenmarkets](https://github.com/sirenmarkets) | [core](https://github.com/sirenmarkets/core) `TypeScript` ★41 |
| 137 | **Dfyn Network** | $305k | Dexs | Polygon, Fantom, OKExChain | [dfyn](https://github.com/dfyn) | [dfyn-exchange](https://github.com/dfyn/dfyn-exchange) `Solidity` ★21<br>[dfyn-token](https://github.com/dfyn/dfyn-token) `Solidity` ★7<br>[dual-farm](https://github.com/dfyn/dual-farm) `Solidity` ★1 +2 more |
| 138 | **Geode** | $303k | Liquid Staking | Avalanche | [Geodefi](https://github.com/Geodefi) | [Portal-Eth](https://github.com/Geodefi/Portal-Eth) `Solidity` ★3 |
| 139 | **Swerve** | $301k | Dexs | Ethereum | [SwerveFinance](https://github.com/SwerveFinance) | [SwerveContracts](https://github.com/SwerveFinance/SwerveContracts) `` ★39 |
| 140 | **Unicly** | $301k | Dexs | Ethereum | [uniclyNFT](https://github.com/uniclyNFT) | [unicly-core](https://github.com/uniclyNFT/unicly-core) `Solidity` ★9 |

---

## NO_CONTRACT_REPO — 56 protocols

These protocols declare a public github org but no contract-bearing repo was detected by the heuristic. Worth manual review before assuming closed-source.

| # | Protocol | TVL | Category | Chains | GitHub |
|---|---|---|---|---|---|
| 1 | KTON | $4.61M | Liquid Staking | TON | [KTON-IO](https://github.com/KTON-IO) |
| 2 | Autofarm | $4.20M | Yield Aggregator | Binance, Polygon, Cronos +17 | [autofarmnetwork](https://github.com/autofarmnetwork) |
| 3 | Gravity Bridge | $4.00M | Bridge | GravityBridge, Ethereum | [Gravity-Bridge](https://github.com/Gravity-Bridge) |
| 4 | Mole | $3.91M | Yield | Sui, Aptos | [Mole-Fi](https://github.com/Mole-Fi) |
| 5 | Nawa Protocol | $3.90M | RWA | ZIGChain, Ethereum, CORE | [NawaTeam](https://github.com/NawaTeam) |
| 6 | Saber | $3.65M | Dexs | Solana | [saberdao](https://github.com/saberdao) |
| 7 | Bumpin Trade | $3.62M | Derivatives | Solana | [bumpin-exchange](https://github.com/bumpin-exchange) |
| 8 | WaterNeuron | $3.49M | Liquid Staking | ICP | [WaterNeuron](https://github.com/WaterNeuron) |
| 9 | Splashing Stake | $2.74M | Liquid Staking | Sei | [SplashingStaking](https://github.com/SplashingStaking) |
| 10 | LayerBank | $2.69M | Lending | RSK, Robinhood Chain, Linea +14 | [layerbank](https://github.com/layerbank) |
| 11 | Blueshift | $2.65M | Dexs | BOB, Kava, Polygon +2 | [blueshift-fi](https://github.com/blueshift-fi) |
| 12 | Indigo | $2.63M | CDP | Cardano | [IndigoProtocol](https://github.com/IndigoProtocol) |
| 13 | FluidTokens | $2.43M | Lending | Cardano | [FluidTokens](https://github.com/FluidTokens) |
| 14 | Surf Lending | $2.42M | Lending | Cardano | [flow-lending](https://github.com/flow-lending) |
| 15 | Surge Credit | $2.24M | Lending | Bitcoin, Base | [surgecredit](https://github.com/surgecredit) |
| 16 | HadronFi | $2.16M | Dexs | Solana | [Hadron-Fi](https://github.com/Hadron-Fi) |
| 17 | SUPRO Finance | $2.11M | RWA | Binance | [Supro-Finance](https://github.com/Supro-Finance) |
| 18 | ICPSwap | $1.86M | Dexs | ICP | [ICPSwap-Labs](https://github.com/ICPSwap-Labs) |
| 19 | BTCD | $1.85M | Yield | Ethereum, Arbitrum | [BTCDLabs](https://github.com/BTCDLabs) |
| 20 | Cabal | $1.79M | Governance Incentives | Initia, Cabal, Strat | [0xCabal](https://github.com/0xCabal) |
| 21 | Frontier Finance | $1.47M | Dexs | Monad, Ethereum, Base | [frontier-fi](https://github.com/frontier-fi) |
| 22 | Mountain Protocol | $1.40M | RWA | Ethereum, zkSync Era, Arbitrum +3 | [mountainprotocol](https://github.com/mountainprotocol) |
| 23 | Decentralized Euro | $1.08M | CDP | Ethereum | [d-EURO](https://github.com/d-EURO) |
| 24 | Pact | $1.01M | Dexs | Algorand | [pactfi](https://github.com/pactfi) |
| 25 | Baseline Protocol | $948k | Liquidity Manager | Ethereum, Base, Blast | [0xBaseline](https://github.com/0xBaseline) |
| 26 | Tradecraft | $835k | Dexs | Canton | [tradecraft-fi](https://github.com/tradecraft-fi) |
| 27 | Flexa | $747k | Payments | Ethereum | [flexahq](https://github.com/flexahq) |
| 28 | Bastion | $698k | Lending | Aurora | [bastionprotocol](https://github.com/bastionprotocol) |
| 29 | Moola Market | $683k | Lending | Celo | [moolamarket](https://github.com/moolamarket) |
| 30 | Reactor DEX | $681k | Dexs | Fuel | [Reactor-Fuel](https://github.com/Reactor-Fuel) |
| 31 | Ashswap | $660k | Dexs | Elrond | [ashswap](https://github.com/ashswap) |
| 32 | Saddle Finance | $644k | Dexs | Ethereum, Arbitrum, Optimism +4 | [saddle-finance](https://github.com/saddle-finance) |
| 33 | InkySwap | $641k | Dexs | Ink | [InkySwap](https://github.com/InkySwap) |
| 34 | Landshare | $621k | RWA | Binance | [ls-jordan](https://github.com/ls-jordan) |
| 35 | Tacit | $615k | Privacy | Ethereum, Base, Robinhood Chain | [src-company](https://github.com/src-company) |
| 36 | Kublerx | $591k | Dexs | Bitkub | [kublerxofficial](https://github.com/kublerxofficial) |
| 37 | xToken | $589k | Liquidity Manager | Ethereum, Optimism, Arbitrum +1 | [xtokenmarket](https://github.com/xtokenmarket) |
| 38 | Swaylend | $553k | Lending | Fuel | [swaylend](https://github.com/swaylend) |
| 39 | Archer Exchange | $547k | Dexs | Solana | [SquareRoot-Labs](https://github.com/SquareRoot-Labs) |
| 40 | TRUE DEX | $535k | Derivatives | Solana | [True-AI-Labs](https://github.com/True-AI-Labs) |
| 41 | Laine SOL | $492k | Liquid Staking | Solana | [laine-sa](https://github.com/laine-sa) |
| 42 | Honeyswap | $485k | Dexs | xDai, Polygon | [1Hive](https://github.com/1Hive) |
| 43 | Rise.rich | $484k | Launchpad | Solana | [riserich](https://github.com/riserich) |
| 44 | Turtle Club | $476k | Onchain Capital Allocator | Ethereum, Avalanche, Linea | [Turtle-DAO](https://github.com/Turtle-DAO) |
| 45 | TokenLabs | $473k | Liquid Staking | IOTA | [Tokenlabs-LLC](https://github.com/Tokenlabs-LLC) |
| 46 | Nysa | $467k | Risk Curators | Solana | [Nysa-Finance](https://github.com/Nysa-Finance) |
| 47 | Scopuly | $455k | Dexs | Stellar | [Scopuly](https://github.com/Scopuly) |
| 48 | Clipper | $449k | Dexs | Ethereum, Base, Optimism +5 | [shipyard-software](https://github.com/shipyard-software) |
| 49 | Stella | $428k | Leveraged Farming | Arbitrum | [stellaxyz](https://github.com/stellaxyz) |
| 50 | AirPuff | $417k | Leveraged Farming | Ethereum, Arbitrum, Mode +3 | [Airpuff](https://github.com/Airpuff) |
| 51 | tramplin.io | $410k | Staking Pool | Solana | [tramplin-io](https://github.com/tramplin-io) |
| 52 | Ryze Protocol | $400k | Dexs | Base | [ryze-protocol](https://github.com/ryze-protocol) |
| 53 | DefiBox | $382k | Dexs | EOS, Binance, Wax | [DefiboxTeam](https://github.com/DefiboxTeam) |
| 54 | Allstake | $331k | Restaking | Near, Ethereum, Solana | [allstake](https://github.com/allstake) |
| 55 | xSigma | $317k | Dexs | Ethereum | [xSigmaLabs](https://github.com/xSigmaLabs) |
| 56 | Presto | $310k | Risk Curators | Ethereum | [prestolabs](https://github.com/prestolabs) |

---

## ORG_404 — 1 protocols

- Beam Swap ($1.34M) — declared org: `['Merit-Circle']`
