## Basic requirements
### Network details

There are some basic requirements in order to be able to add a new network. This is mostly a manual process of information gathering related to a network. At least we would need to have available the following:
* Specific network information:
  * Name: We can set the name we need to identify the network.
  * chain id: Each network should have an unique Ethereum chain id. This is mandatory to be correct and consensual, as will be used across apps to identify the chain.
  * Native coin name: Name of the token used to pay for the gas fees.
  * Native coin symbol: Network token symbol.
  * Native coin decimals: Network token decimals.
  * Native coin logo: Network token image.
  * Network color: color to add to the network labels, usually corporate color. Use hex #RRGGBB .
* Compatible owner wallets: on the first iteration at least Metamask should be supported.
* Check available features: ENS lookup, SpendingLimits, Safe apps, Contract Interaction, ERC721, ERC1155.
* Enabled Safe apps (ideally at least the following two should be available):
  * TX-Builder: needs a block explorer API for ABI fetching and RPC endpoint.
  * WalletConnect: should be compatible if WalletConnect service supports the network.
* Fill the network configuration file and add it to `src/config` folder. Use any of the existent templates on `safe-react` => `src/config/networks` as model.
* Add new CI configuration. Use any of the existent Github action templates on `safe-react` => `.github/workflows/deploy-*` as model.
* Create a new google analytics tag. It should be added on CI configuration.

### Required infrastructure
This is infrastructure related. Some of this steps can’t be done by the web team, but we need to ensure all this is available in order to run an interface.
* Access node (RPC endpoint):
  * **Required.**
  * Used for blockchain communication.
  * This should be provided externally. **Can be a blocker.**
  * Some non standard responses for transaction submitting could block the network release.
* Gas price oracle:
  * **Required.** (unless is a constant value. ex: xDai)
  * To be **provided externally**.
  * Oracle API returning standard/fast/slow…
  * Check gas price oracle returned units. Use necessary factor divider to get value in Wei.
* Block explorer:
  * **Required.**
  * To be **provided externally.**
  * Explorer site URL.
  * API URL for fetching ABIs.
* Smart contracts:
  * Required to configure the `transaction-service` completely.
  * Already deployed `safe-contract` addresses can be found in https://github.com/gnosis/safe-deployments/ 
  * If not deployed request deployment or do by yourself
  * This can be done by the web team
* Backend-devops related:
  * Main domain for deployment. Provided by devops. ex: https://bsc.gnosis-safe.io/app/.
  * Production `transaction-service` for the new network https://github.com/gnosis/safe-transaction-service/
  * Production `client-gateway` for the new network https://github.com/gnosis/safe-client-gateway/
  * Add required information to the `config-service` https://github.com/gnosis/safe-config-service
### Testing resources
Some resources are necessary in order to be able to efficiently test the interface:
* Network testing funds.
  * **Required.**
  * Someone should request them to finance.
  * If not available after talking with finance, use the faucet/bridge to convert mainnet funds to specific network funds.
  * More information in how to get funds can be found here https://github.com/gnosis/safe/wiki/How-to-get-funds-for-L2-sidechains
* Create a safe where all the team can be added with funds available.
* Smart contracts for testing:
  * There is a private repo at `/wallets/gnosis-safe-qa/` with some example contracts.
  * Mintable ERC20 smart contract.
  * Mintable ERC721 smart contract.
  * Smart contract compatible with decoding.
  * More information can be found in this guide https://github.com/gnosis/safe/wiki/How-to-deploy-a-mintable-TestNFT
* Automatic scripts for populating a safe.
  * https://github.com/gnosis/safe-tasks/
* Ideally e2e tests should pass on every network.
  * https://github.com/gnosis/safe-react-e2e-tests

## Desired Requirements (2nd iteration)

### Owner wallets
Check for more compatible wallets. Each wallet should be tested individually in order to confirm it's correct behavior (Trezor, Ledger, WalletConnect, Coinbase…)

### Safe apps
Check for other safe apps that could also be ready to be used on the new network. We should validate that the safe apps behave as expected.

