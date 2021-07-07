# How to add a new network
## Basic requirements
### Network details

There are some basic requirements in order to be able to add a new network. This is mostly a manual process of information gathering related to a network. At least we would need to have available the following:
* Network info:
  * Name: We can set the name we need to identify the network.
  * chain id: Each network should have an unique Ethereum chain id. This is mandatory to be correct and consensual, as will be used across apps to identify the chain.
  * Native coin name: Token used to pay for the gas fees.
  * Native coin symbol: Token symbol.
  * Native coin decimals: Token decimals.
  * Native coin logo: Token Image.
  * Network color: color to add to the network labels, usually corporate color. Use hex #RRGGBB .
* Compatible owner wallets: at least Metamask should be supported.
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
  * **Required**
  * Used for blockchain communication 
  * This should be provided externally (can be a blocker)
  * Some non standard responses for transaction submitting could block the network release
* Gas price oracle:
  * **Required** (unless is a constant value. ex: xDai)
  * To be **provided externally**
  * Oracle API returning standard/fast/slow…
  * Check gas price oracle returned units. Use necessary factor divider to get value in Wei
* Block explorer:
  * **Required**
  * To be **provided externally**
  * Explorer site URL
  * API URL for fetching ABIs
* Smart contracts (addresses are necessary to deploy the services):
  * Deployed safe-contract addresses. Can be found in https://github.com/gnosis/safe-deployments/ 
  * If not deployed request deployment or do by yourself
  * This can be provided by the team
* Backend-devops related:
  * Main domain for deployment. Provided by devops. ex: https://bsc.gnosis-safe.io/app/.
  * Production service links (transaction service, client-gateway service)
  * Add required information to the `config-service` https://github.com/gnosis/safe-config-service

