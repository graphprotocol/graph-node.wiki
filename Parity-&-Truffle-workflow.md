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
