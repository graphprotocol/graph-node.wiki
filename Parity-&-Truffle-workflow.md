## Running Graph Node with parity dev chain and truffle
### Install Parity
`$ bash <(curl https://get.parity.io -L)`
### Install Truffle
```
$ npm uninstall -g truffle
$ npm install -g truffle@beta
```

#### 1. Make a few parity accounts by running this command multiple times and using the same password
```
$ parity account new --chain dev
```
**NOTE**: It will print out the accounts in your terminal. Store them somewhere or keep the terminal tab open. 

#### 2. Create a text file with your password, and save it somewhere, for example on your Desktop (password.txt)
#### 3. Run parity with unlocked accounts that you created:
```
$ parity --config dev --unsafe-expose --jsonrpc-cors="all" --unlock [account1],[account2],[account3] --password ~/Desktop/password.txt --jsonrpc-apis="db,eth,net,web3,personal"
```
**NOTE**: If you want to run parity on a different port
```
$ parity --config dev --unsafe-expose --jsonrpc-cors="all" --unlock account1,account2,account3 --password ~/Desktop/password.txt --jsonrpc-port 7545
```
#### 4. Edit the truffle.js file, inside of the parity configuration object, and add { from: ‘account1’ } → the ‘account’ one is one of the accounts you unlocked - and you need to have enough Ether on that account to deploy the contract. It should look like this:
```
parity: 
  {
      host: '127.0.0.1',
      port: 8545,
      network_id: '*',
      gas: 6000000,
      from: '0xd49c572ab93dcc58627a70420763de4bdb74d6e8'
    }
```
#### 5. Open another tab and compile your contracts:
```
$ truffle compile
```
### ADD SOME ETHER - there are 2 ways to do this
#### 6.1. Open the MetaMask extension, and import the parity accounts so we can add some Ether. 
* Use import JSON file instead of private key
* When it opens the finder window, go to: Home → Library → Application Support → io.parity.ethereum → keys → Development Chain and there is the keychain file in the format UTC--2018-10-04T03-29-29Z-asdfasdfasdfasdfasd…. Select that file
* Repeat the above until you imported all the accounts that you created
* From the default parity account in MetaMask (0x00a329c0648769A73afAc7F9381E08FB43dBEA72) send some Ether to the accounts you just imported
#### 6.2 Through CLI
* Add this flag when starting parity: `--jsonrpc-apis="eth,net,web3,personal"`
* Access truffle console by running: 
```$ truffle console --network parity```
and run the following command to unlock the Parity default account: 
`> web3.eth.personal.unlockAccount('0x00a329c0648769A73afAc7F9381E08FB43dBEA72', '')`
After that transfer the money from the unlocked default account, to one of the accounts you created in the first step by running: `> web3.eth.sendTransaction({from: '0x00a329c0648769A73afAc7F9381E08FB43dBEA72', to:'0x115175A43a06Ca83aE31beDD780b1DE53F46550A', value: 100000000000000000000000})`
* NOTE: If you are unable to run those commands, try  
`> web3.personal.unlockAccount('0x00a329c0648769A73afAc7F9381E08FB43dBEA72', '')`
#### 7.  Run migrations to deploy the contracts:
`$ truffle migrate --network parity`

Now all contracts are deployed to parity dev chain, and we can run the subgraph. Before that, don’t forget to:
→ Copy the contract address that shows in your terminal after you ran truffle migrations (for a particular contract), and paste it into the subgraph.yaml file under { source: address: } for that contract. For example:
```
source:
    address: "0xF0909E9C610dC497260eB0729D181275251B467b"
    abi: Auction
```
#### 9. Open up another terminal tab and access the graph-node. Run:
```
$ cargo run -p graph-node --release -- \                                                                        
  --postgres-url postgresql://[ADMIN]@localhost:5432/subgraph-name \
  --ethereum-rpc parity:http://127.0.0.1:8545 \
  --ipfs 127.0.0.1:5001
```
#### 10. Open up a terminal tab and access your subgraph. Run:
```
$ yarn codegen
$ yarn deploy
```
* NOTE: Don’t forget to start IPFS in a separate tab (`$ ipfs daemon`)