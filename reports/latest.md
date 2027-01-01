# Verified Open-Source DeFi Protocols

**Snapshot:** 2027-01-01
**Sources:** `https://api.llama.fi/protocols` + GitHub REST API `/users/{org}/repos`

## Verdict Summary

- **VERIFIED** — org has at least one contract-bearing repo: **140**
- **NO_CONTRACT_REPO** — org exists but only frontend/SDK/docs detected: **50**
- **ORG_404** — declared github org returns 404: **2**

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
| 1 | **Equilibria** | $4.97M | Yield | Ethereum, Binance, Arbitrum +7 | [eqbtech](https://github.com/eqbtech) | [equilibria-contracts](https://github.com/eqbtech/equilibria-contracts) `Solidity` ★13<br>[artmetis-contracts](https://github.com/eqbtech/artmetis-contracts) `Solidity` ★0<br>[biubiujoy-contracts](https://github.com/eqbtech/biubiujoy-contracts) `Solidity` ★0 |
| 2 | **Mezo Bridge** | $4.75M | Bridge | Ethereum | [thesis](https://github.com/thesis) | [solidity-contracts](https://github.com/thesis/solidity-contracts) `JavaScript` ★2 |
| 3 | **Belt Finance** | $4.70M | Yield | Binance, Klaytn, Heco | [BeltFi](https://github.com/BeltFi) | [belt-contract](https://github.com/BeltFi/belt-contract) `Solidity` ★29 |
| 4 | **Orbit Bridge** | $4.68M | Bridge | Ripple, Binance, WEMIX +8 | [orbit-chain](https://github.com/orbit-chain) | [bridge-contract](https://github.com/orbit-chain/bridge-contract) `Solidity` ★14<br>[ethereum-orbit-dai](https://github.com/orbit-chain/ethereum-orbit-dai) `Solidity` ★5 |
| 5 | **Harmonix Finance** | $4.67M | Yield | Hyperliquid L1, Arbitrum, Ethereum +1 | [harmonixfi](https://github.com/harmonixfi) | [core-smart-contract](https://github.com/harmonixfi/core-smart-contract) `TypeScript` ★0 |
| 6 | **Osmosis DEX** | $4.65M | Dexs | Osmosis | [osmosis-labs](https://github.com/osmosis-labs) | [osmosis-rust](https://github.com/osmosis-labs/osmosis-rust) `Rust` ★62<br>[beaker](https://github.com/osmosis-labs/beaker) `Rust` ★106<br>[orderbook](https://github.com/osmosis-labs/orderbook) `Rust` ★24 +2 more |
| 7 | **Wildcat Protocol** | $4.50M | Uncollateralized Lending | Ethereum, Plasma | [wildcat-finance](https://github.com/wildcat-finance) | [v2-protocol](https://github.com/wildcat-finance/v2-protocol) `Solidity` ★5<br>[collateral-contract](https://github.com/wildcat-finance/collateral-contract) `Solidity` ★1<br>[credit-default-swaps](https://github.com/wildcat-finance/credit-default-swaps) `Solidity` ★0 +2 more |
| 8 | **Vires Finance** | $4.39M | Lending | Waves | [viresfinance](https://github.com/viresfinance) | [protocol](https://github.com/viresfinance/protocol) `` ★14 |
| 9 | **AlphaX** | $4.15M | Derivatives | Binance, Ethereum, Tron +1 | [AlphaX-Protocol](https://github.com/AlphaX-Protocol) | [AlphaX-Protocol-Contract-Tron](https://github.com/AlphaX-Protocol/AlphaX-Protocol-Contract-Tron) `JavaScript` ★1<br>[AlphaX-Protocol-Contract](https://github.com/AlphaX-Protocol/AlphaX-Protocol-Contract) `JavaScript` ★0 |
| 10 | **Easedefi.org** | $4.04M | Insurance | Ethereum | [EaseDeFi](https://github.com/EaseDeFi) | [arNFT](https://github.com/EaseDeFi/arNFT) `Solidity` ★7<br>[arNXMV2](https://github.com/EaseDeFi/arNXMV2) `Solidity` ★0<br>[arShield](https://github.com/EaseDeFi/arShield) `Solidity` ★0 +2 more |
| 11 | **Superfluid** | $3.94M | Payments | Ethereum, Base, Polygon +7 | [superfluid-finance](https://github.com/superfluid-finance) | [averagex-contracts-cloned](https://github.com/superfluid-finance/averagex-contracts-cloned) `Solidity` ★7<br>[torex-basic-liquidity-mover](https://github.com/superfluid-finance/torex-basic-liquidity-mover) `Solidity` ★3 |
| 12 | **Quarry** | $3.85M | Yield | Solana | [QuarryProtocol](https://github.com/QuarryProtocol) | [carrara](https://github.com/QuarryProtocol/carrara) `Move` ★3 |
| 13 | **Troves** | $3.77M | Yield | Starknet | [trovesfi](https://github.com/trovesfi) | [ekubo-cl-vaults](https://github.com/trovesfi/ekubo-cl-vaults) `Cairo` ★0<br>[vesu-strategies](https://github.com/trovesfi/vesu-strategies) `Cairo` ★0 |
| 14 | **EVAA Protocol** | $3.70M | Lending | TON | [evaafi](https://github.com/evaafi) | [contracts](https://github.com/evaafi/contracts) `` ★55<br>[dao-contracts](https://github.com/evaafi/dao-contracts) `` ★6 |
| 15 | **Pickle** | $3.59M | Yield Aggregator | Ethereum, Polygon, Optimism +9 | [pickle-finance](https://github.com/pickle-finance) | [protocol](https://github.com/pickle-finance/protocol) `Solidity` ★127<br>[contracts](https://github.com/pickle-finance/contracts) `` ★153<br>[saviour-scripts](https://github.com/pickle-finance/saviour-scripts) `Solidity` ★7 +2 more |
| 16 | **Hakka Finance** | $3.53M | Derivatives | Ethereum, Binance | [hakkafinance](https://github.com/hakkafinance) | [hakka](https://github.com/hakkafinance/hakka) `Solidity` ★2<br>[blackholeswap](https://github.com/hakkafinance/blackholeswap) `Solidity` ★11<br>[BugBounty](https://github.com/hakkafinance/BugBounty) `Solidity` ★1 |
| 17 | **ICHI** | $3.31M | Liquidity Manager | Hedera, Base, Ethereum +24 | [ichifarm](https://github.com/ichifarm) | [ichi-farming](https://github.com/ichifarm/ichi-farming) `Solidity` ★7<br>[ichi-governance](https://github.com/ichifarm/ichi-governance) `Solidity` ★4<br>[ichi](https://github.com/ichifarm/ichi) `Solidity` ★3 +1 more |
| 18 | **Stakingverse** | $3.23M | Liquid Staking | Ethereum, LUKSO | [Stakingverse](https://github.com/Stakingverse) | [pool-contracts](https://github.com/Stakingverse/pool-contracts) `Solidity` ★2 |
| 19 | **xExchange** | $2.99M | Dexs | Elrond | [multiversx](https://github.com/multiversx) | [mx-sdk-js-core](https://github.com/multiversx/mx-sdk-js-core) `TypeScript` ★73<br>[mx-chain-core-go](https://github.com/multiversx/mx-chain-core-go) `Go` ★11<br>[mx-contracts-rs](https://github.com/multiversx/mx-contracts-rs) `Rust` ★12 |
| 20 | **Youves** | $2.90M | Synthetics | Tezos | [youves-com](https://github.com/youves-com) | [youves-smart-contract](https://github.com/youves-com/youves-smart-contract) `Python` ★10 |
| 21 | **Bunny** | $2.83M | Yield | Binance, Polygon | [PancakeBunny-finance](https://github.com/PancakeBunny-finance) | [qubit-finance](https://github.com/PancakeBunny-finance/qubit-finance) `Solidity` ★31<br>[Bunny](https://github.com/PancakeBunny-finance/Bunny) `Solidity` ★176<br>[PolygonBUNNY](https://github.com/PancakeBunny-finance/PolygonBUNNY) `Solidity` ★4 +1 more |
| 22 | **Hop Protocol** | $2.80M | Cross Chain Bridge | Ethereum, Optimism, Arbitrum +4 | [hop-protocol](https://github.com/hop-protocol) | [contracts](https://github.com/hop-protocol/contracts) `TypeScript` ★232<br>[messenger](https://github.com/hop-protocol/messenger) `Solidity` ★1<br>[rails](https://github.com/hop-protocol/rails) `Solidity` ★1 +1 more |
| 23 | **Stafi** | $2.45M | Liquid Staking | Ethereum, Solana, Binance +2 | [stafiprotocol](https://github.com/stafiprotocol) | [svm-staking-contracts](https://github.com/stafiprotocol/svm-staking-contracts) `Rust` ★1<br>[neutron-lsd-contracts](https://github.com/stafiprotocol/neutron-lsd-contracts) `Rust` ★0<br>[svm-lsd-contracts](https://github.com/stafiprotocol/svm-lsd-contracts) `Rust` ★0 +2 more |
| 24 | **STRK20** | $2.41M | Privacy | Starknet | [starkware-libs](https://github.com/starkware-libs) | [starkex-contracts](https://github.com/starkware-libs/starkex-contracts) `Solidity` ★297<br>[veedo](https://github.com/starkware-libs/veedo) `Solidity` ★80<br>[starkware-starknet-utils](https://github.com/starkware-libs/starkware-starknet-utils) `Cairo` ★4 +2 more |
| 25 | **Neverland** | $2.38M | Lending | Monad | [Neverland-Money](https://github.com/Neverland-Money) | [neverland-tokenomics](https://github.com/Neverland-Money/neverland-tokenomics) `Solidity` ★0<br>[neverland-wrapped-tokens](https://github.com/Neverland-Money/neverland-wrapped-tokens) `Solidity` ★1 |
| 26 | **CLever** | $2.34M | Yield | Ethereum | [AladdinDAO](https://github.com/AladdinDAO) | [aladdin-v3-contracts](https://github.com/AladdinDAO/aladdin-v3-contracts) `TypeScript` ★60<br>[aladdin-v2-contracts](https://github.com/AladdinDAO/aladdin-v2-contracts) `Solidity` ★4<br>[fx-protocol-contracts](https://github.com/AladdinDAO/fx-protocol-contracts) `Solidity` ★18 +2 more |
| 27 | **LlamaPay** | $2.21M | Payments | Binance, Arbitrum, Ethereum +19 | [LlamaPay](https://github.com/LlamaPay) | [llamapay](https://github.com/LlamaPay/llamapay) `Solidity` ★187<br>[llamapay-v2](https://github.com/LlamaPay/llamapay-v2) `Solidity` ★40<br>[subscription-contracts](https://github.com/LlamaPay/subscription-contracts) `TypeScript` ★4 +2 more |
| 28 | **Badger DAO** | $2.12M | Yield Aggregator | Ethereum, Arbitrum, Polygon +2 | [Badger-Finance](https://github.com/Badger-Finance) | [strategy-convex-staking-optimizer](https://github.com/Badger-Finance/strategy-convex-staking-optimizer) `Solidity` ★9<br>[digg-core](https://github.com/Badger-Finance/digg-core) `JavaScript` ★22<br>[badger-registry](https://github.com/Badger-Finance/badger-registry) `Solidity` ★4 +2 more |
| 29 | **SUPRO Finance** | $2.11M | RWA | Binance | [Supro-Finance](https://github.com/Supro-Finance) | [supro-bsc-contracts](https://github.com/Supro-Finance/supro-bsc-contracts) `Solidity` ★0 |
| 30 | **iAero Protocol** | $2.00M | Liquid Staking | Base | [iaeroProtocol](https://github.com/iaeroProtocol) | [iaero-contracts](https://github.com/iaeroProtocol/iaero-contracts) `Solidity` ★0<br>[ContractEventsBots](https://github.com/iaeroProtocol/ContractEventsBots) `JavaScript` ★0<br>[PerpBond](https://github.com/iaeroProtocol/PerpBond) `Solidity` ★0 |
| 31 | **Bio Protocol** | $1.76M | Launchpad | Ethereum, Base | [bio-xyz](https://github.com/bio-xyz) | [vesting-contracts](https://github.com/bio-xyz/vesting-contracts) `Solidity` ★2<br>[token-contracts](https://github.com/bio-xyz/token-contracts) `Solidity` ★1<br>[cerebrumdao-token](https://github.com/bio-xyz/cerebrumdao-token) `Solidity` ★0 +1 more |
| 32 | **Privacy Boost** | $1.75M | Privacy | Base, Optimism, Soneium | [sunnyside-io](https://github.com/sunnyside-io) | [privacy-boost-protocol](https://github.com/sunnyside-io/privacy-boost-protocol) `Solidity` ★15 |
| 33 | **HiYield** | $1.73M | RWA | Avalanche, Canto | [lydialabs](https://github.com/lydialabs) | [waifu-token-hackathon](https://github.com/lydialabs/waifu-token-hackathon) `Solidity` ★0 |
| 34 | **Ledgity Yield** | $1.73M | Yield | Base, Linea, Arbitrum +2 | [LedgityLabs](https://github.com/LedgityLabs) | [ledgity-v2-contracts](https://github.com/LedgityLabs/ledgity-v2-contracts) `Solidity` ★2<br>[LDY-token](https://github.com/LedgityLabs/LDY-token) `Solidity` ★3 |
| 35 | **Gamma** | $1.68M | Liquidity Manager | Ethereum, Binance, Polygon +33 | [GammaStrategies](https://github.com/GammaStrategies) | [gamma-univ4-limit-order-hook](https://github.com/GammaStrategies/gamma-univ4-limit-order-hook) `Solidity` ★5<br>[GammaV2](https://github.com/GammaStrategies/GammaV2) `Solidity` ★0<br>[eulerswap-delta-neutral-strategy](https://github.com/GammaStrategies/eulerswap-delta-neutral-strategy) `Solidity` ★3 +1 more |
| 36 | **Reflexer** | $1.67M | CDP | Ethereum | [reflexer-labs](https://github.com/reflexer-labs) | [geb-keeper-flash-proxy](https://github.com/reflexer-labs/geb-keeper-flash-proxy) `Solidity` ★4<br>[geb-darkfix](https://github.com/reflexer-labs/geb-darkfix) `Solidity` ★1<br>[merkle-distributor](https://github.com/reflexer-labs/merkle-distributor) `Solidity` ★7 +2 more |
| 37 | **Api3** | $1.67M | Risk Curators | Ethereum, Base | [api3dao](https://github.com/api3dao) | [oev-v1-compound-bot](https://github.com/api3dao/oev-v1-compound-bot) `Solidity` ★6<br>[contracts](https://github.com/api3dao/contracts) `TypeScript` ★16<br>[api3-contracts](https://github.com/api3dao/api3-contracts) `Solidity` ★23 +2 more |
| 38 | **Travessia Credit** | $1.66M | RWA | Avalanche, Ethereum, Polygon +2 | [RedVeil](https://github.com/RedVeil) | [Travessia-Commodity-Tracking](https://github.com/RedVeil/Travessia-Commodity-Tracking) `Solidity` ★0<br>[FixedForexUSDC](https://github.com/RedVeil/FixedForexUSDC) `Solidity` ★0<br>[YieldForge](https://github.com/RedVeil/YieldForge) `Solidity` ★0 +2 more |
| 39 | **OroSwap** | $1.61M | Dexs | ZIGChain | [oroswap](https://github.com/oroswap) | [oroswap-core](https://github.com/oroswap/oroswap-core) `Rust` ★0<br>[oro-evm](https://github.com/oroswap/oro-evm) `Solidity` ★0 |
| 40 | **LandX Finance** | $1.59M | RWA | Ethereum | [LandXit](https://github.com/LandXit) | [land-x-smart-contracts](https://github.com/LandXit/land-x-smart-contracts) `JavaScript` ★8 |
| 41 | **QiDao** | $1.57M | CDP | Polygon, Base, Ethereum +11 | [0xlaozi](https://github.com/0xlaozi) | [qidao](https://github.com/0xlaozi/qidao) `Solidity` ★73 |
| 42 | **OmniBTC** | $1.56M | Lending | Sui, Base, Arbitrum +5 | [OmniBTC](https://github.com/OmniBTC) | [OmniSwap](https://github.com/OmniBTC/OmniSwap) `Solidity` ★84<br>[Sui-AMM-swap](https://github.com/OmniBTC/Sui-AMM-swap) `Move` ★87<br>[OmniBridge](https://github.com/OmniBTC/OmniBridge) `Move` ★35 +2 more |
| 43 | **Rakurai** | $1.54M | Liquid Staking | Solana | [rakurai-io](https://github.com/rakurai-io) | [anchor](https://github.com/rakurai-io/anchor) `Rust` ★0 |
| 44 | **Bitflow** | $1.54M | Dexs | Stacks | [BitflowFinance](https://github.com/BitflowFinance) | [bitflow-dlmm](https://github.com/BitflowFinance/bitflow-dlmm) `Clarity` ★0<br>[bitflow](https://github.com/BitflowFinance/bitflow) `Clarity` ★4 |
| 45 | **Ostium** | $1.53M | Derivatives | Arbitrum | [0xOstium](https://github.com/0xOstium) | [smart-contracts-public](https://github.com/0xOstium/smart-contracts-public) `Solidity` ★14 |
| 46 | **INIT Capital** | $1.50M | Lending | Mantle, Blast | [init-capital](https://github.com/init-capital) | [init-capital-contracts](https://github.com/init-capital/init-capital-contracts) `Solidity` ★0<br>[init-core-public](https://github.com/init-capital/init-core-public) `` ★0 |
| 47 | **Umia** | $1.46M | Launchpad | Base | [umiafinance](https://github.com/umiafinance) | [attestor-core](https://github.com/umiafinance/attestor-core) `TypeScript` ★1<br>[protocol](https://github.com/umiafinance/protocol) `Solidity` ★7 |
| 48 | **Angle** | $1.43M | CDP | Ethereum, Arbitrum, Polygon +5 | [AngleProtocol](https://github.com/AngleProtocol) | [merkl-contracts](https://github.com/AngleProtocol/merkl-contracts) `Solidity` ★91<br>[angle-core](https://github.com/AngleProtocol/angle-core) `HTML` ★91<br>[angle-multisig](https://github.com/AngleProtocol/angle-multisig) `Solidity` ★2 +2 more |
| 49 | **Yala** | $1.43M | CDP | Bitcoin, Ethereum | [yalaorg](https://github.com/yalaorg) | [yala-protocol-contracts](https://github.com/yalaorg/yala-protocol-contracts) `Solidity` ★13 |
| 50 | **Kinza Finance** | $1.39M | Lending | Binance, Op_Bnb, Ethereum +1 | [Kinza-Finance](https://github.com/Kinza-Finance) | [omnichain-kBTC](https://github.com/Kinza-Finance/omnichain-kBTC) `Solidity` ★2<br>[KZA-1.0](https://github.com/Kinza-Finance/KZA-1.0) `Solidity` ★4<br>[kbBTC](https://github.com/Kinza-Finance/kbBTC) `Solidity` ★0 |
| 51 | **Trisolaris** | $1.39M | Dexs | Aurora | [trisolaris-labs](https://github.com/trisolaris-labs) | [trisolaris_core](https://github.com/trisolaris-labs/trisolaris_core) `TypeScript` ★20 |
| 52 | **NFTX** | $1.36M | NFT Marketplace | Ethereum, Arbitrum | [NFTX-project](https://github.com/NFTX-project) | [nftx-protocol-v2](https://github.com/NFTX-project/nftx-protocol-v2) `Solidity` ★121<br>[nftx-protocol-v3](https://github.com/NFTX-project/nftx-protocol-v3) `Solidity` ★21<br>[nftx-protocol-v2.1](https://github.com/NFTX-project/nftx-protocol-v2.1) `Solidity` ★1 +2 more |
| 53 | **Hubble** | $1.31M | CDP | Solana | [hubbleprotocol](https://github.com/hubbleprotocol) | [solana-setup-action](https://github.com/hubbleprotocol/solana-setup-action) `Rust` ★1<br>[anchor-bpf-template](https://github.com/hubbleprotocol/anchor-bpf-template) `Rust` ★1 |
| 54 | **Magma** | $1.30M | Dexs | Sui | [MagmaFinanceIO](https://github.com/MagmaFinanceIO) | [magma_core_caps_interface](https://github.com/MagmaFinanceIO/magma_core_caps_interface) `Move` ★0<br>[magma_core_clmm_interface](https://github.com/MagmaFinanceIO/magma_core_clmm_interface) `Move` ★0<br>[magma-core-public](https://github.com/MagmaFinanceIO/magma-core-public) `Move` ★0 +2 more |
| 55 | **Trueo** | $1.21M | Prediction Market | Base | [trueo-protocol](https://github.com/trueo-protocol) | [trueo-contracts](https://github.com/trueo-protocol/trueo-contracts) `Solidity` ★18 |
| 56 | **deBridge** | $1.20M | Bridge | Ethereum, Binance, Arbitrum +3 | [debridge-finance](https://github.com/debridge-finance) | [debridge-contracts-v1](https://github.com/debridge-finance/debridge-contracts-v1) `JavaScript` ★60<br>[hardhat-debridge](https://github.com/debridge-finance/hardhat-debridge) `TypeScript` ★23<br>[de-solana-client](https://github.com/debridge-finance/de-solana-client) `Rust` ★3 +2 more |
| 57 | **Swappi** | $1.19M | Dexs | Conflux | [swappidex](https://github.com/swappidex) | [swappi-periphery](https://github.com/swappidex/swappi-periphery) `Solidity` ★7<br>[swappi-farm](https://github.com/swappidex/swappi-farm) `Solidity` ★3<br>[swappi-core](https://github.com/swappidex/swappi-core) `TypeScript` ★5 |
| 58 | **Reflect Tranches** | $1.18M | Yield | Solana | [palindrome-eng](https://github.com/palindrome-eng) | [contract-interfaces](https://github.com/palindrome-eng/contract-interfaces) `` ★0 |
| 59 | **MDEX** | $1.15M | Dexs | Binance, Bittorrent, Heco | [mdexSwap](https://github.com/mdexSwap) | [contracts](https://github.com/mdexSwap/contracts) `Solidity` ★135 |
| 60 | **OpenBook** | $1.13M | Dexs | Solana | [openbook-dex](https://github.com/openbook-dex) | [openbook-v2](https://github.com/openbook-dex/openbook-v2) `Rust` ★265<br>[program](https://github.com/openbook-dex/program) `Rust` ★212 |
| 61 | **KaoyaSwap** | $1.08M | Dexs | Binance | [kaoya1125](https://github.com/kaoya1125) | [contracts](https://github.com/kaoya1125/contracts) `Solidity` ★0 |
| 62 | **Astroport** | $1.07M | Dexs | Terra2, Injective, Osmosis +2 | [astroport-fi](https://github.com/astroport-fi) | [astroport-core](https://github.com/astroport-fi/astroport-core) `Rust` ★166<br>[astro-generator-proxy-contracts](https://github.com/astroport-fi/astro-generator-proxy-contracts) `Rust` ★4<br>[astroport-on-osmosis](https://github.com/astroport-fi/astroport-on-osmosis) `Rust` ★0 |
| 63 | **Goldfinch** | $1.07M | Uncollateralized Lending | Ethereum | [goldfinch-eng](https://github.com/goldfinch-eng) | [mono](https://github.com/goldfinch-eng/mono) `Solidity` ★66<br>[goldfinch-contracts](https://github.com/goldfinch-eng/goldfinch-contracts) `Solidity` ★58 |
| 64 | **Angstrom** | $1.03M | Dexs | Ethereum | [SorellaLabs](https://github.com/SorellaLabs) | [l2-angstrom](https://github.com/SorellaLabs/l2-angstrom) `Solidity` ★4<br>[super-sol](https://github.com/SorellaLabs/super-sol) `Solidity` ★11 |
| 65 | **CHATEAU** | $1.02M | RWA | Plasma | [chateau-capital](https://github.com/chateau-capital) | [ca](https://github.com/chateau-capital/ca) `Solidity` ★1 |
| 66 | **RealtyX** | $1.02M | RWA | Base, Plume Mainnet | [HomuraAcc](https://github.com/HomuraAcc) | [The-Realtyx-Smart-Contracts](https://github.com/HomuraAcc/The-Realtyx-Smart-Contracts) `Solidity` ★3 |
| 67 | **Isle Finance** | $971k | RWA | Hedera | [isle-labs](https://github.com/isle-labs) | [isle-enterprise-contract](https://github.com/isle-labs/isle-enterprise-contract) `Solidity` ★4 |
| 68 | **Augur** | $969k | Prediction Market | Ethereum | [AugurProject](https://github.com/AugurProject) | [augur-core](https://github.com/AugurProject/augur-core) `TypeScript` ★585<br>[Lituus-CS](https://github.com/AugurProject/Lituus-CS) `Solidity` ★0<br>[oracle-research](https://github.com/AugurProject/oracle-research) `Solidity` ★6 |
| 69 | **Yamato Protocol** | $968k | CDP | Ethereum | [DeFiGeek-Community](https://github.com/DeFiGeek-Community) | [yamato](https://github.com/DeFiGeek-Community/yamato) `Solidity` ★4<br>[yamato-commodities](https://github.com/DeFiGeek-Community/yamato-commodities) `Solidity` ★0<br>[ve-factory](https://github.com/DeFiGeek-Community/ve-factory) `Solidity` ★1 |
| 70 | **Kromatika** | $953k | Dexs | Optimism, Ethereum, Arbitrum +1 | [Kromatika-Finance](https://github.com/Kromatika-Finance) | [MetaSwap](https://github.com/Kromatika-Finance/MetaSwap) `Solidity` ★0 |
| 71 | **Lisk Bridge** | $949k | Canonical Bridge | Ethereum | [LiskHQ](https://github.com/LiskHQ) | [lisk-contracts](https://github.com/LiskHQ/lisk-contracts) `Solidity` ★17 |
| 72 | **Wombat Exchange** | $933k | Dexs | Binance, Arbitrum, Avalanche +7 | [wombat-exchange](https://github.com/wombat-exchange) | [v1-core](https://github.com/wombat-exchange/v1-core) `Solidity` ★18 |
| 73 | **Mitosis** | $877k | Onchain Capital Allocator | Binance, Linea, Arbitrum +9 | [mitosis-org](https://github.com/mitosis-org) | [protocol](https://github.com/mitosis-org/protocol) `Solidity` ★17<br>[dn404x](https://github.com/mitosis-org/dn404x) `Solidity` ★3<br>[protocol-dapp-template](https://github.com/mitosis-org/protocol-dapp-template) `Solidity` ★1 +1 more |
| 74 | **Tacit** | $871k | Privacy | Ethereum, Base, Robinhood Chain | [src-company](https://github.com/src-company) | [tacit-v2](https://github.com/src-company/tacit-v2) `Solidity` ★4 |
| 75 | **ForgeYields** | $840k | Onchain Capital Allocator | Starknet, Ethereum | [ForgeYields](https://github.com/ForgeYields) | [starknet_vault_kit](https://github.com/ForgeYields/starknet_vault_kit) `Cairo` ★11 |
| 76 | **Overtime** | $833k | Prediction Market | Base, Arbitrum, Optimism +3 | [thales-markets](https://github.com/thales-markets) | [solana-contracts](https://github.com/thales-markets/solana-contracts) `JavaScript` ★0 |
| 77 | **Nami** | $828k | Dexs | Base, Robinhood Chain, Ethereum | [namifi](https://github.com/namifi) | [Nami-Protocol](https://github.com/namifi/Nami-Protocol) `Solidity` ★0 |
| 78 | **SHUI** | $825k | Liquid Staking | Conflux | [Shui-LST](https://github.com/Shui-LST) | [shui-lsd-core](https://github.com/Shui-LST/shui-lsd-core) `Solidity` ★1 |
| 79 | **Ellipsis Finance** | $795k | Dexs | Binance | [ellipsis-finance](https://github.com/ellipsis-finance) | [ellipsis-v2](https://github.com/ellipsis-finance/ellipsis-v2) `Solidity` ★13 |
| 80 | **Rari Capital** | $767k | Yield Aggregator | Ethereum, Arbitrum | [Rari-Capital](https://github.com/Rari-Capital) | [nova-interfaces](https://github.com/Rari-Capital/nova-interfaces) `Solidity` ★10<br>[nova-invariants](https://github.com/Rari-Capital/nova-invariants) `Solidity` ★6<br>[fuse-v1](https://github.com/Rari-Capital/fuse-v1) `Solidity` ★2 +2 more |
| 81 | **Mendi Finance** | $733k | Lending | Linea | [mendi-finance](https://github.com/mendi-finance) | [lending-protocol](https://github.com/mendi-finance/lending-protocol) `Solidity` ★5<br>[staking-protocol](https://github.com/mendi-finance/staking-protocol) `TypeScript` ★3 |
| 82 | **CityCoins** | $733k | Yield | Stacks | [citycoins](https://github.com/citycoins) | [ccip028](https://github.com/citycoins/ccip028) `Clarity` ★0<br>[protocol](https://github.com/citycoins/protocol) `Clarity` ★7<br>[protocol-api](https://github.com/citycoins/protocol-api) `TypeScript` ★1 |
| 83 | **USD8** | $678k | Insurance | Ethereum | [Usd8-fi](https://github.com/Usd8-fi) | [usd8-core](https://github.com/Usd8-fi/usd8-core) `Solidity` ★1<br>[Usd8-fi-usd8-cover-score](https://github.com/Usd8-fi/Usd8-fi-usd8-cover-score) `TypeScript` ★0<br>[usd8-boosters-NFT](https://github.com/Usd8-fi/usd8-boosters-NFT) `Solidity` ★0 |
| 84 | **Deriverse** | $668k | Dexs | Solana | [deriverse](https://github.com/deriverse) | [drv-smart-contract-common](https://github.com/deriverse/drv-smart-contract-common) `Rust` ★0 |
| 85 | **B.Protocol** | $668k | Liquidations | Ethereum, Arbitrum, Polygon +1 | [backstop-protocol](https://github.com/backstop-protocol) | [ERC-7770](https://github.com/backstop-protocol/ERC-7770) `Solidity` ★0<br>[smart-ltv](https://github.com/backstop-protocol/smart-ltv) `Solidity` ★0<br>[B.Protocol-data](https://github.com/backstop-protocol/B.Protocol-data) `TypeScript` ★0 +2 more |
| 86 | **BlazeSwap** | $666k | Dexs | Flare, Songbird | [blazeswap](https://github.com/blazeswap) | [contracts](https://github.com/blazeswap/contracts) `TypeScript` ★6 |
| 87 | **Lets Get HAI** | $660k | CDP | Optimism | [hai-on-op](https://github.com/hai-on-op) | [core](https://github.com/hai-on-op/core) `Solidity` ★40<br>[altar-of-rai-contracts](https://github.com/hai-on-op/altar-of-rai-contracts) `Solidity` ★0<br>[governance](https://github.com/hai-on-op/governance) `Solidity` ★0 |
| 88 | **Suzaku** | $638k | Restaking | Avalanche | [suzaku-network](https://github.com/suzaku-network) | [suzaku-core](https://github.com/suzaku-network/suzaku-core) `Solidity` ★1<br>[suzaku-contracts-library](https://github.com/suzaku-network/suzaku-contracts-library) `Solidity` ★8<br>[suzaku-deployer](https://github.com/suzaku-network/suzaku-deployer) `Solidity` ★0 |
| 89 | **Hyperion** | $636k | Dexs | Aptos | [Hyperionxyz](https://github.com/Hyperionxyz) | [pyth-dep](https://github.com/Hyperionxyz/pyth-dep) `Move` ★0<br>[dex-multiagent-example](https://github.com/Hyperionxyz/dex-multiagent-example) `Move` ★0<br>[hyperion-interface](https://github.com/Hyperionxyz/hyperion-interface) `Move` ★9 |
| 90 | **WingRiders** | $631k | Dexs | Cardano | [WingRiders](https://github.com/WingRiders) | [launchpad-contracts](https://github.com/WingRiders/launchpad-contracts) `Haskell` ★0<br>[rapid-dex-contracts](https://github.com/WingRiders/rapid-dex-contracts) `Aiken` ★0<br>[dex-v2-contracts](https://github.com/WingRiders/dex-v2-contracts) `Haskell` ★1 +2 more |
| 91 | **10KSwap** | $616k | Dexs | Starknet | [10k-swap](https://github.com/10k-swap) | [10k_swap-contracts](https://github.com/10k-swap/10k_swap-contracts) `Cairo` ★58 |
| 92 | **Forest Road Vault** | $606k | RWA | Ethereum | [Forest-Road-Company](https://github.com/Forest-Road-Company) | [forest-road-vault](https://github.com/Forest-Road-Company/forest-road-vault) `Solidity` ★6 |
| 93 | **VETRO** | $601k | CDP | Ethereum | [vetro-protocol](https://github.com/vetro-protocol) | [vetro-contracts](https://github.com/vetro-protocol/vetro-contracts) `Solidity` ★2<br>[Safe-guard](https://github.com/vetro-protocol/Safe-guard) `Solidity` ★1 |
| 94 | **BearnFi** | $587k | Yield | Binance | [bearn-defi](https://github.com/bearn-defi) | [bearn-smartcontracts](https://github.com/bearn-defi/bearn-smartcontracts) `Solidity` ★6<br>[bdex-smartcontracts](https://github.com/bearn-defi/bdex-smartcontracts) `TypeScript` ★0<br>[bvaults-smartcontracts](https://github.com/bearn-defi/bvaults-smartcontracts) `Solidity` ★0 |
| 95 | **KEEP Network** | $576k | Cross Chain Bridge | Ethereum | [keep-network](https://github.com/keep-network) | [hardhat-helpers](https://github.com/keep-network/hardhat-helpers) `TypeScript` ★3<br>[contracts-migrate-action](https://github.com/keep-network/contracts-migrate-action) `` ★0 |
| 96 | **Teller** | $569k | Lending | Base, Ethereum, Arbitrum +6 | [teller-protocol](https://github.com/teller-protocol) | [teller-protocol-v1](https://github.com/teller-protocol/teller-protocol-v1) `Solidity` ★106<br>[teller-protocol-v2](https://github.com/teller-protocol/teller-protocol-v2) `Rust` ★17<br>[teller-tx-debug-suite](https://github.com/teller-protocol/teller-tx-debug-suite) `Solidity` ★0 +2 more |
| 97 | **Hegic** | $569k | Options | Ethereum, Arbitrum | [hegic](https://github.com/hegic) | [contracts](https://github.com/hegic/contracts) `TypeScript` ★11<br>[old-contracts](https://github.com/hegic/old-contracts) `` ★8<br>[hegic-hardcore-beta](https://github.com/hegic/hegic-hardcore-beta) `TypeScript` ★2 +1 more |
| 98 | **VaultCraft** | $534k | Yield | Arbitrum, Ethereum, Polygon +4 | [Popcorn-Limited](https://github.com/Popcorn-Limited) | [gauges](https://github.com/Popcorn-Limited/gauges) `Solidity` ★0<br>[audit-04-24](https://github.com/Popcorn-Limited/audit-04-24) `Solidity` ★0<br>[xvcx-bridges](https://github.com/Popcorn-Limited/xvcx-bridges) `Solidity` ★0 +2 more |
| 99 | **ALEX** | $533k | Dexs | Stacks | [alexgo-io](https://github.com/alexgo-io) | [alex-v1](https://github.com/alexgo-io/alex-v1) `Clarity` ★41<br>[ord-bitcoincore-rpc](https://github.com/alexgo-io/ord-bitcoincore-rpc) `Rust` ★0<br>[alex-orderbook-public](https://github.com/alexgo-io/alex-orderbook-public) `Clarity` ★0 +2 more |
| 100 | **Nomad** | $509k | Bridge | Ethereum, Moonbeam, Milkomeda +1 | [nomad-xyz](https://github.com/nomad-xyz) | [ExcessivelySafeCall](https://github.com/nomad-xyz/ExcessivelySafeCall) `Solidity` ★245<br>[monorepo](https://github.com/nomad-xyz/monorepo) `Solidity` ★125 |
| 101 | **Dinosaur Eggs** | $504k | Dexs | Binance | [Dinosaur-eggs](https://github.com/Dinosaur-eggs) | [core](https://github.com/Dinosaur-eggs/core) `Solidity` ★24 |
| 102 | **Trevee Earn** | $500k | Yield Aggregator | Sonic, Ethereum, Plasma | [Rings-Protocol](https://github.com/Rings-Protocol) | [rings-contracts](https://github.com/Rings-Protocol/rings-contracts) `Solidity` ★1<br>[rings-wrapper](https://github.com/Rings-Protocol/rings-wrapper) `Solidity` ★0 |
| 103 | **Aurigami** | $494k | Lending | Aurora | [Aurigami-Finance](https://github.com/Aurigami-Finance) | [aurigami-smart-contracts](https://github.com/Aurigami-Finance/aurigami-smart-contracts) `Solidity` ★0 |
| 104 | **Cover Protocol** | $480k | Insurance | Ethereum | [CoverProtocol](https://github.com/CoverProtocol) | [cover-token-mining](https://github.com/CoverProtocol/cover-token-mining) `Solidity` ★8<br>[cover-core-v1](https://github.com/CoverProtocol/cover-core-v1) `Solidity` ★19<br>[cover-rewards](https://github.com/CoverProtocol/cover-rewards) `Solidity` ★1 +1 more |
| 105 | **Zunami Protocol** | $480k | Yield Aggregator | Ethereum | [ZunamiProtocol](https://github.com/ZunamiProtocol) | [ZunamiProtocolV2](https://github.com/ZunamiProtocol/ZunamiProtocolV2) `TypeScript` ★1 |
| 106 | **Kaskad** | $478k | Lending | Robinhood Chain, Igra | [Kaskad-Lending](https://github.com/Kaskad-Lending) | [kaskad-nuntius-contracts](https://github.com/Kaskad-Lending/kaskad-nuntius-contracts) `Solidity` ★1<br>[kaskad-pontifex](https://github.com/Kaskad-Lending/kaskad-pontifex) `Solidity` ★0<br>[kaskad-contracts](https://github.com/Kaskad-Lending/kaskad-contracts) `Solidity` ★0 |
| 107 | **King Protocol** | $469k | Liquid Restaking | Ethereum | [King-Protocol](https://github.com/King-Protocol) | [king-cross-chain](https://github.com/King-Protocol/king-cross-chain) `Solidity` ★0<br>[king-vaults](https://github.com/King-Protocol/king-vaults) `Solidity` ★0 |
| 108 | **Kai Finance** | $463k | Leveraged Farming | Sui | [kunalabs-io](https://github.com/kunalabs-io) | [sui-smart-contracts](https://github.com/kunalabs-io/sui-smart-contracts) `Move` ★87 |
| 109 | **Hemi Bridge** | $449k | Canonical Bridge | Ethereum | [hemilabs](https://github.com/hemilabs) | [fpmm](https://github.com/hemilabs/fpmm) `Solidity` ★1<br>[veHEMI](https://github.com/hemilabs/veHEMI) `Solidity` ★0<br>[hemi-token](https://github.com/hemilabs/hemi-token) `Solidity` ★0 +2 more |
| 110 | **PsyOptions** | $439k | Options | Solana | [mithraiclabs](https://github.com/mithraiclabs) | [psyoracleutils](https://github.com/mithraiclabs/psyoracleutils) `Rust` ★2<br>[pyth-min](https://github.com/mithraiclabs/pyth-min) `Rust` ★0<br>[psy-macros](https://github.com/mithraiclabs/psy-macros) `Rust` ★1 |
| 111 | **YFII** | $435k | Yield Aggregator | Ethereum | [yfii](https://github.com/yfii) | [yvault](https://github.com/yfii/yvault) `Solidity` ★60<br>[yficontract](https://github.com/yfii/yficontract) `JavaScript` ★16 |
| 112 | **WanSwap Dex** | $428k | Dexs | Wanchain | [wanswap](https://github.com/wanswap) | [wasp-assist](https://github.com/wanswap/wasp-assist) `Solidity` ★1<br>[funny-auction-contracts](https://github.com/wanswap/funny-auction-contracts) `JavaScript` ★1<br>[wanswap-hive-contracts](https://github.com/wanswap/wanswap-hive-contracts) `Solidity` ★1 |
| 113 | **Perpetual Protocol** | $412k | Derivatives | Ethereum, Optimism | [perpetual-protocol](https://github.com/perpetual-protocol) | [perp-curie-periphery-contract](https://github.com/perpetual-protocol/perp-curie-periphery-contract) `TypeScript` ★16<br>[lugia-contract](https://github.com/perpetual-protocol/lugia-contract) `Solidity` ★1<br>[perp-curie-contract](https://github.com/perpetual-protocol/perp-curie-contract) `TypeScript` ★87 +2 more |
| 114 | **Raindex** | $403k | Dexs | Base, Robinhood Chain, Flare +6 | [rainlanguage](https://github.com/rainlanguage) | [rain.pyth.deploy](https://github.com/rainlanguage/rain.pyth.deploy) `Solidity` ★0<br>[rain.time](https://github.com/rainlanguage/rain.time) `Solidity` ★0<br>[rain.deploy](https://github.com/rainlanguage/rain.deploy) `Solidity` ★0 +2 more |
| 115 | **ImmutableX** | $396k | NFT Marketplace | Ethereum | [immutable](https://github.com/immutable) | [imx-migration-contracts](https://github.com/immutable/imx-migration-contracts) `Solidity` ★2<br>[contracts](https://github.com/immutable/contracts) `Solidity` ★46<br>[zkevm-bridge-contracts](https://github.com/immutable/zkevm-bridge-contracts) `Solidity` ★18 +1 more |
| 116 | **MooniSwap** | $394k | Dexs | Ethereum | [1inch](https://github.com/1inch) | [limit-order-protocol](https://github.com/1inch/limit-order-protocol) `JavaScript` ★317<br>[aqua](https://github.com/1inch/aqua) `Solidity` ★120<br>[wdk-protocol-swidge-1inch](https://github.com/1inch/wdk-protocol-swidge-1inch) `JavaScript` ★0 +2 more |
| 117 | **RadioShack** | $394k | Dexs | Binance, Avalanche, Polygon +5 | [radioshackswap](https://github.com/radioshackswap) | [contracts](https://github.com/radioshackswap/contracts) `Solidity` ★2 |
| 118 | **Cadabra Finance** | $391k | Yield Aggregator | Sonic, Binance, Arbitrum | [cadabra-finance](https://github.com/cadabra-finance) | [cadabra-contracts](https://github.com/cadabra-finance/cadabra-contracts) `Solidity` ★0 |
| 119 | **Compound Blue** | $380k | Lending | Polygon | [papercliplabs](https://github.com/papercliplabs) | [nouns-town](https://github.com/papercliplabs/nouns-town) `Solidity` ★1 |
| 120 | **yAxis** | $368k | Yield Aggregator | Ethereum | [yaxis-project](https://github.com/yaxis-project) | [yaxis-audit](https://github.com/yaxis-project/yaxis-audit) `Solidity` ★6<br>[metavault](https://github.com/yaxis-project/metavault) `Solidity` ★32 |
| 121 | **Pondo Protocol** | $368k | Liquid Staking | Aleo | [ProvableHQ](https://github.com/ProvableHQ) | [dynamic-fee-uniswap-hook](https://github.com/ProvableHQ/dynamic-fee-uniswap-hook) `Solidity` ★0 |
| 122 | **SOFA.org** | $367k | Options | Arbitrum, Ethereum, Binance +1 | [sofa-org](https://github.com/sofa-org) | [sofa-protocol](https://github.com/sofa-org/sofa-protocol) `TypeScript` ★10 |
| 123 | **Scientix** | $365k | Synthetics | Binance | [ScientixFinance](https://github.com/ScientixFinance) | [scientix-contract](https://github.com/ScientixFinance/scientix-contract) `Solidity` ★3 |
| 124 | **JPEG'd** | $365k | NFT Lending | Ethereum | [jpegd](https://github.com/jpegd) | [core](https://github.com/jpegd/core) `Solidity` ★12 |
| 125 | **88mph** | $354k | Lending | Ethereum, Fantom, Avalanche +1 | [88mphapp](https://github.com/88mphapp) | [88mph-contracts](https://github.com/88mphapp/88mph-contracts) `Solidity` ★83<br>[88mph-gauge](https://github.com/88mphapp/88mph-gauge) `Vyper` ★0<br>[Phantasm](https://github.com/88mphapp/Phantasm) `Solidity` ★0 +1 more |
| 126 | **Breadchain** | $349k | CDP | xDai | [BreadchainCoop](https://github.com/BreadchainCoop) | [sigstack-near](https://github.com/BreadchainCoop/sigstack-near) `Rust` ★0<br>[GrowKesennuma](https://github.com/BreadchainCoop/GrowKesennuma) `Solidity` ★0<br>[hats-delegated-security](https://github.com/BreadchainCoop/hats-delegated-security) `Solidity` ★0 +2 more |
| 127 | **ParyonUSD** | $348k | CDP | Bitcoincash | [ParyonUSD](https://github.com/ParyonUSD) | [verify_contract_deployment_v1](https://github.com/ParyonUSD/verify_contract_deployment_v1) `TypeScript` ★0<br>[contracts_v1](https://github.com/ParyonUSD/contracts_v1) `TypeScript` ★12 |
| 128 | **Coffer Protocol** | $342k | Lending | Ethereum | [blockroad-doo](https://github.com/blockroad-doo) | [coffer-smart-contracts](https://github.com/blockroad-doo/coffer-smart-contracts) `Solidity` ★1<br>[coffer-marketplace](https://github.com/blockroad-doo/coffer-marketplace) `Solidity` ★0 |
| 129 | **Siren** | $338k | Options | Ethereum, Polygon, Arbitrum | [sirenmarkets](https://github.com/sirenmarkets) | [core](https://github.com/sirenmarkets/core) `TypeScript` ★41 |
| 130 | **Ante Finance** | $338k | Insurance | Ethereum, Binance, Avalanche +5 | [antefinance](https://github.com/antefinance) | [ante-community-tests](https://github.com/antefinance/ante-community-tests) `Solidity` ★34<br>[ante-v05-core](https://github.com/antefinance/ante-v05-core) `TypeScript` ★6<br>[ante-v06-core](https://github.com/antefinance/ante-v06-core) `TypeScript` ★1 |
| 131 | **PinkSwap** | $334k | Dexs | Binance | [pinkmoonfinance](https://github.com/pinkmoonfinance) | [pink-antibot-guide](https://github.com/pinkmoonfinance/pink-antibot-guide) `Solidity` ★52<br>[pinksale-contracts](https://github.com/pinkmoonfinance/pinksale-contracts) `Solidity` ★44 |
| 132 | **Nolus Protocol** | $333k | Lending | Nolus, Solana, Neutron +1 | [nolus-protocol](https://github.com/nolus-protocol) | [nolus-core](https://github.com/nolus-protocol/nolus-core) `Go` ★63 |
| 133 | **AggreLend** | $331k | Yield Aggregator | Solana | [AggreLend](https://github.com/AggreLend) | [kamino-finance-cpi-integration](https://github.com/AggreLend/kamino-finance-cpi-integration) `Rust` ★4<br>[drift-cpi-integration](https://github.com/AggreLend/drift-cpi-integration) `Rust` ★3<br>[marginfi-integration](https://github.com/AggreLend/marginfi-integration) `Rust` ★3 +1 more |
| 134 | **Gain Protocol** | $328k | Ponzi | Binance | [gainprotocolai](https://github.com/gainprotocolai) | [gain-protocol](https://github.com/gainprotocolai/gain-protocol) `Solidity` ★1 |
| 135 | **FortiFi** | $322k | Yield Aggregator | Avalanche | [0xFortiFi](https://github.com/0xFortiFi) | [Moat-Contracts](https://github.com/0xFortiFi/Moat-Contracts) `Solidity` ★0<br>[FortiFi-Foundry](https://github.com/0xFortiFi/FortiFi-Foundry) `Solidity` ★0<br>[FortiFi-Vaults](https://github.com/0xFortiFi/FortiFi-Vaults) `Solidity` ★1 |
| 136 | **Unicly** | $318k | Dexs | Ethereum | [uniclyNFT](https://github.com/uniclyNFT) | [unicly-core](https://github.com/uniclyNFT/unicly-core) `Solidity` ★9 |
| 137 | **reBase** | $318k | Farm | Solana | [rebasedag](https://github.com/rebasedag) | [rebase-protocol](https://github.com/rebasedag/rebase-protocol) `Python` ★0 |
| 138 | **Dfyn Network** | $312k | Dexs | Polygon, Fantom, OKExChain | [dfyn](https://github.com/dfyn) | [dfyn-exchange](https://github.com/dfyn/dfyn-exchange) `Solidity` ★21<br>[dfyn-token](https://github.com/dfyn/dfyn-token) `Solidity` ★7<br>[dual-farm](https://github.com/dfyn/dual-farm) `Solidity` ★1 +2 more |
| 139 | **Swop** | $306k | Dexs | Waves, UNIT0 | [swopfi](https://github.com/swopfi) | [swopfi-smart-contracts](https://github.com/swopfi/swopfi-smart-contracts) `` ★11 |
| 140 | **SingularityDAO** | $301k | Yield | Ethereum, Binance | [Singularity-DAO](https://github.com/Singularity-DAO) | [hypercycle-token-contracts](https://github.com/Singularity-DAO/hypercycle-token-contracts) `JavaScript` ★0<br>[migration-contracts](https://github.com/Singularity-DAO/migration-contracts) `TypeScript` ★3<br>[sdao-token-contracts](https://github.com/Singularity-DAO/sdao-token-contracts) `Solidity` ★9 +2 more |

---

## NO_CONTRACT_REPO — 50 protocols

These protocols declare a public github org but no contract-bearing repo was detected by the heuristic. Worth manual review before assuming closed-source.

| # | Protocol | TVL | Category | Chains | GitHub |
|---|---|---|---|---|---|
| 1 | KTON | $4.40M | Liquid Staking | TON | [KTON-IO](https://github.com/KTON-IO) |
| 2 | Autofarm | $4.28M | Yield Aggregator | Binance, Polygon, Cronos +17 | [autofarmnetwork](https://github.com/autofarmnetwork) |
| 3 | Gravity Bridge | $4.10M | Bridge | GravityBridge, Ethereum | [Gravity-Bridge](https://github.com/Gravity-Bridge) |
| 4 | Mole | $3.91M | Yield | Sui, Aptos | [Mole-Fi](https://github.com/Mole-Fi) |
| 5 | Nawa Protocol | $3.91M | RWA | ZIGChain, Ethereum, CORE | [NawaTeam](https://github.com/NawaTeam) |
| 6 | Saber | $3.68M | Dexs | Solana | [saberdao](https://github.com/saberdao) |
| 7 | Bumpin Trade | $3.64M | Derivatives | Solana | [bumpin-exchange](https://github.com/bumpin-exchange) |
| 8 | WaterNeuron | $3.42M | Liquid Staking | ICP | [WaterNeuron](https://github.com/WaterNeuron) |
| 9 | Blueshift | $2.77M | Dexs | BOB, Kava, Polygon +2 | [blueshift-fi](https://github.com/blueshift-fi) |
| 10 | Indigo | $2.73M | CDP | Cardano | [IndigoProtocol](https://github.com/IndigoProtocol) |
| 11 | Splashing Stake | $2.67M | Liquid Staking | Sei | [SplashingStaking](https://github.com/SplashingStaking) |
| 12 | LayerBank | $2.63M | Lending | RSK, Robinhood Chain, Linea +14 | [layerbank](https://github.com/layerbank) |
| 13 | FluidTokens | $2.51M | Lending | Cardano | [FluidTokens](https://github.com/FluidTokens) |
| 14 | Surge Credit | $2.41M | Lending | Bitcoin, Base | [surgecredit](https://github.com/surgecredit) |
| 15 | Surf Lending | $2.32M | Lending | Cardano | [flow-lending](https://github.com/flow-lending) |
| 16 | HadronFi | $2.15M | Dexs | Solana | [Hadron-Fi](https://github.com/Hadron-Fi) |
| 17 | BTCD | $1.85M | Yield | Ethereum, Arbitrum | [BTCDLabs](https://github.com/BTCDLabs) |
| 18 | ICPSwap | $1.80M | Dexs | ICP | [ICPSwap-Labs](https://github.com/ICPSwap-Labs) |
| 19 | Cabal | $1.74M | Governance Incentives | Initia, Cabal, Strat | [0xCabal](https://github.com/0xCabal) |
| 20 | Frontier Finance | $1.48M | Dexs | Monad, Ethereum, Base | [frontier-fi](https://github.com/frontier-fi) |
| 21 | Mountain Protocol | $1.40M | RWA | Ethereum, zkSync Era, Arbitrum +3 | [mountainprotocol](https://github.com/mountainprotocol) |
| 22 | Pact | $1.06M | Dexs | Algorand | [pactfi](https://github.com/pactfi) |
| 23 | Decentralized Euro | $1.04M | CDP | Ethereum | [d-EURO](https://github.com/d-EURO) |
| 24 | Flexa | $783k | Payments | Ethereum | [flexahq](https://github.com/flexahq) |
| 25 | Tradecraft | $735k | Dexs | Canton | [tradecraft-fi](https://github.com/tradecraft-fi) |
| 26 | Bastion | $732k | Lending | Aurora | [bastionprotocol](https://github.com/bastionprotocol) |
| 27 | Reactor DEX | $681k | Dexs | Fuel | [Reactor-Fuel](https://github.com/Reactor-Fuel) |
| 28 | Saddle Finance | $669k | Dexs | Ethereum, Arbitrum, Optimism +4 | [saddle-finance](https://github.com/saddle-finance) |
| 29 | Ashswap | $648k | Dexs | Elrond | [ashswap](https://github.com/ashswap) |
| 30 | Moola Market | $647k | Lending | Celo | [moolamarket](https://github.com/moolamarket) |
| 31 | Landshare | $621k | RWA | Binance | [ls-jordan](https://github.com/ls-jordan) |
| 32 | InkySwap | $614k | Dexs | Ink | [InkySwap](https://github.com/InkySwap) |
| 33 | xToken | $604k | Liquidity Manager | Ethereum, Optimism, Arbitrum +1 | [xtokenmarket](https://github.com/xtokenmarket) |
| 34 | Swaylend | $575k | Lending | Fuel | [swaylend](https://github.com/swaylend) |
| 35 | Kublerx | $571k | Dexs | Bitkub | [kublerxofficial](https://github.com/kublerxofficial) |
| 36 | Baseline Protocol | $569k | Liquidity Manager | Ethereum, Base, Blast | [0xBaseline](https://github.com/0xBaseline) |
| 37 | Archer Exchange | $544k | Dexs | Solana | [SquareRoot-Labs](https://github.com/SquareRoot-Labs) |
| 38 | Rise.rich | $526k | Launchpad | Solana | [riserich](https://github.com/riserich) |
| 39 | Laine SOL | $507k | Liquid Staking | Solana | [laine-sa](https://github.com/laine-sa) |
| 40 | Turtle Club | $470k | Onchain Capital Allocator | Ethereum, Avalanche, Linea | [Turtle-DAO](https://github.com/Turtle-DAO) |
| 41 | Honeyswap | $463k | Dexs | xDai, Polygon | [1Hive](https://github.com/1Hive) |
| 42 | Clipper | $456k | Dexs | Ethereum, Base, Optimism +5 | [shipyard-software](https://github.com/shipyard-software) |
| 43 | AirPuff | $442k | Leveraged Farming | Ethereum, Arbitrum, Mode +3 | [Airpuff](https://github.com/Airpuff) |
| 44 | Stella | $437k | Leveraged Farming | Arbitrum | [stellaxyz](https://github.com/stellaxyz) |
| 45 | tramplin.io | $419k | Staking Pool | Solana | [tramplin-io](https://github.com/tramplin-io) |
| 46 | Ryze Protocol | $409k | Dexs | Base | [ryze-protocol](https://github.com/ryze-protocol) |
| 47 | Nysa | $402k | Risk Curators | Solana | [Nysa-Finance](https://github.com/Nysa-Finance) |
| 48 | DefiBox | $379k | Dexs | EOS, Binance, Wax | [DefiboxTeam](https://github.com/DefiboxTeam) |
| 49 | Allstake | $355k | Restaking | Near, Ethereum, Solana | [allstake](https://github.com/allstake) |
| 50 | xSigma | $317k | Dexs | Ethereum | [xSigmaLabs](https://github.com/xSigmaLabs) |

---

## ORG_404 — 2 protocols

- AbstraDEX ($317k) — declared org: `['AbstraDex']`
- Beam Swap ($1.31M) — declared org: `['Merit-Circle']`
