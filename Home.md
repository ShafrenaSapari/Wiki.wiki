# Deploy Smart Contract with Embark
This guide will walk you through on how to deploy Smart contract with Embark.


## Install
To deploy Ethereum node with Chainstack, install these application on to your local machine.
1. [Node](https://gist.github.com/d2s/372b5943bce17b964a79)
2. [Geth](https://geth.ethereum.org/downloads/)
3. [IPFS](https://docs.ipfs.io/introduction/install/#installing-from-a-prebuilt-package)


## Create a project on Chainstack
1. Sign in to your [Chainstack account](https://console.chainstack.com/projects) and click on +Create project.
![Sign in to Chainstack](https://github.com/ShafrenaSapari/Wiki/blob/master/1.png)

2. Next, 
name the project.
Select [Public Chain](https://docs.chainstack.com/projects/public-chain) for this project. Adding a project description is optional. Click Create.
![Sign in to Chainstack](https://github.com/ShafrenaSapari/Wiki/blob/master/2.png)

3. Upon set up, do take note of the endpoints.
![Sign in to Chainstack](https://github.com/ShafrenaSapari/Wiki/blob/master/3.png)



## Installing Embark
1. Install [Embark](https://embark.status.im/docs/installation.html#Installing-Embark) on to your local machine.

2. Before running Embark, open blockchain.js to input the endpoints from Chainstack by replacing localhost




```  
module.exports = {
  // applies to all environments
  default: {
    enabled: true,
    rpcHost: "localhost", // HTTP-RPC server listening interface (default: "localhost")
    rpcPort: 8545, // HTTP-RPC server listening port (default: 8545)
    rpcCorsDomain: { // Domains from which to accept cross origin requests (browser enforced). This can also be a comma separated list
      auto: true, // When "auto" is true, Embark will automatically set the cors to the address of the webserver
      additionalCors: [] // Additional CORS domains to add to the list. If "auto" is false, only those will be added
    },
    wsRPC: true, // Enable the WS-RPC server
    wsOrigins: { // Same thing as "rpcCorsDomain", but for WS origins
      auto: true,
      additionalCors: []
    },
    wsHost: "localhost", // WS-RPC server listening interface (default: "localhost")
    wsPort: 8546 // WS-RPC server listening port (default: 8546)
```
4. Embark will proceed to build like so:
![Sign in to Chainstack](https://github.com/ShafrenaSapari/Wiki/blob/master/5.gif)