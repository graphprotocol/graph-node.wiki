# Getting Started

For the ETHBerlin hackathon, we are providing hosted graph nodes that you can deploy subgraphs to, so that their data is indexed. This means you will not need to run your own [Graph node](https://github.com/graphprotocol/graph-node) unless you want to experiment with it locally.

To get started:

1. Decide what you want to name your subgraph (e.g. `my-subgraph`) and request an API key for this name from us via the `#hackathon` channel on our [Discord](https://discord.gg/vtvv7FP).
2. Create a subgraph by following the [Getting Started guide](https://github.com/graphprotocol/graph-node/blob/master/docs/getting-started.md). You can use the [Decentraland subgraph](https://github.com/graphprotocol/decentraland-subgraph) as an example.
3. Use the [Graph CLI](https://github.com/graphprotocol/graph-cli) (e.g. via scripts in `package.json`) to deploy your subgraph to one of the hosted nodes. The following command builds and deploys the subgraph continuously as you are making changes to it:
   ```sh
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
   E.g. to deploy to hackathon-node-01 (35.242.224.197), use the following command:
   ```sh
   graph \
       --watch \
       --verbosity debug \
       --node http://35.242.224.197:8020/ \
       --ipfs /ip4/35.242.224.197/tcp/8030 \
       --subgraph-name my-subgraph \
       --api-key $GRAPH_NODE_API_KEY \
       deploy \
       subgraph.yaml
   ```
4. It may take a while to reindex after a (re)deploying. Feel free to poke us about the status of that in `#hackathon` 😉.
5. Use the subgraph via its GraphQL API. The following URLs are provided for this:
   - `$GRAPH_NODE/your-subgraph-name` - GraphQL HTTP endpoint + GraphiQL 
   - `$GRAPH_NODE:8001/your-subgraph-name` - GraphQL over WebSocket subscription endpoint

## Available hackathon nodes

* hackathon-node-01: 35.242.224.197
  - http://35.242.224.197/ - GraphQL over HTTP + GraphiQL
  - ws://35.242.224.197:8001/ - GraphQL over WebSocket
  - http://35.242.224.197:8020/ - Graph Node management API
  - `/ip4/35.242.224.197/tcp/8030` - IPFS node
* hackathon-node-02: 35.198.181.248
  - http://35.198.181.248/ - GraphQL over HTTP + GraphiQL
  - ws://35.198.181.248:8001/ - GraphQL over WebSocket
  - http://35.198.181.248:8020/ - Graph Node management API
  - `/ip4/35.198.181.248/tcp/8030` - IPFS node
* hackathon-node-03: 35.198.160.154
  - http://35.198.160.154/ - GraphQL over HTTP + GraphiQL
  - ws://35.198.160.154:8001/ - GraphQL over WebSocket
  - http://35.198.160.154:8020/ - Graph Node management API
  - `/ip4/35.198.160.154/tcp/8030` - IPFS node
* hackathon-node-04: 35.198.138.48
  - http://35.198.138.48/ - GraphQL over HTTP + GraphiQL
  - ws://35.198.138.48:8001/ - GraphQL over WebSocket
  - http://35.198.138.48:8020/ - Graph Node management API
  - `/ip4/35.198.138.48/tcp/8030` - IPFS node
* hackathon-node-05-rinkeby:
  - http://35.242.254.171/ - GraphQL over HTTP + GraphiQL
  - ws://35.242.254.171:8001/ - GraphQL over WebSocket
  - http://35.242.254.171:8020/ - Graph Node management API
  - `/ip4/35.242.254.171/tcp/8030` - IPFS node
