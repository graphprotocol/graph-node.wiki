# Getting Started

For the ETHSanFrancisco hackathon there are a few ways in which you can use the Graph Node. 

## Run your own Graph Node
To run your own [Graph Node](https://github.com/graphprotocol/graph-node) locally, please follow the instructions in [Getting Started](https://github.com/graphprotocol/graph-node/blob/master/docs/getting-started.md). There are a few different tools you can use together with The Graph, such as Parity and Infura. We’ve provided a preconfigured [Docker image](https://github.com/graphprotocol/graph-node-docker/tree/ethsf) that you’ll need to pass a few environment variables to for connecting to IPFS/Postgres and Infura. 

## Use hosted Graph Nodes
We provided a few hosted graph nodes that you can deploy subgraphs to, so that their data is indexed. They let you connect to mainnet, Ropsten, Rinkeby, and Kovan.

To get started:
1. Decide what you want to name your subgraph (e.g. my-subgraph) and request an API key for this name from us via the #hackathon channel on our [Discord](https://discord.gg/vtvv7FP).
2. Create a subgraph by following the [Subgraph Guide](https://github.com/graphprotocol/graph-node/blob/master/docs/getting-started.md#3-defining-the-subgraph). You can use the [Adchain subgraph](https://github.com/graphprotocol/adchain-subgraph) as an example.
3. Use the [Graph CLI](https://github.com/graphprotocol/graph-cli) (e.g. via scripts in package.json) to deploy your subgraph to one of the hosted nodes. The following command builds and deploys the subgraph continuously as you are making changes to it:
  ```
  graph \
    --watch \
    --verbosity debug \
    --node $GRAPH_NODE_MANAGEMENT \
    --ipfs $GRAPH_NODE_IPFS \
    --subgraph-name my-subgraph \
    --api-key $GRAPH_NODE_API_KEY \
    deploy \
    subgraph.yaml
  ```
4. It may take a while to reindex after a (re)deploying. Feel free to poke us about the status of that in #hackathon 😉.
5. Use the subgraph via its GraphQL API. The following URLs are provided for this:
   1. `$GRAPH_NODE/your-subgraph-name` - GraphiQL playground
   2. `$GRAPH_NODE/your-subgraph-name/graphql` - GraphQL HTTP endpoint
   2. `$GRAPH_NODE:8001/your-subgraph-name` - GraphQL over WebSocket subscription endpoint

If you have any questions - ping us on Discord at https://discordapp.com/invite/vtvv7FP