### Why?

#### Because we fix some bugs

### Debug Range
* Generate validator id error
* Operator can't link to root node

### How?

#### For operator

* Login your server
* Set firewall rules 
![firewall rule](https://github.com/ParaState/SafeStakeOperator/blob/main/imgs/firewall_rule.png?raw=true)
* Stop your service

  ```
  cd dvf
  sudo docker compose -f docker-compose-operator down
  ```
 

* Delete some error data

  ```
   sudo rm -rf /data/operator/ropsten/validators/
   sudo rm -rf /data/operator/ropsten/secrets/
   sudo rm -rf /data/operator/ropsten/dvf_node_db/
   
  ```

* Pull latest source code
  
  ```
  cd dvf
  git pull origin main
  
  ```

* Rebuild your operator image

  ```
  // maybe take 20 minutes
  sudo docker compose -f docker-compose-operator build operator
   
  ```

* Start your service

  ```
   sudo docker compose -f docker-compose-operator up -d
   // if you want to see logs(optional)
   sudo docker compose -f docker-compose-operator logs -f
  ```
  
* Get your public key

  ```
   sudo docker compose -f docker-compose-operator logs -f operator | grep "node public key" 
  ```
* Remove yourself from contract 

  * Click to [contract address](https://ropsten.etherscan.io/address/0xEE56aB0FfAD43e003a1c0517E6583D036A1A56b2#code)
  * Select write contract
  * Connect to your wallet address(Must be your same wallet address to execute operator registration on SafeStake network last time)
  * Fill your public key and call **deleteOperator** method
  
    > This public key is not the public key you got last step, it is the bytes hex string of it. You can get it on your last register transaction input data(decode the raw data).
    
  * Wait for the transaction to be fulfilled. 

* Register as an operator again. 
  
  * Go to [safestake web](http://testnet.safestake.xyz/) to do it


#### For Validator
 * Get your public key
   
   * Open your deposit_data.json that generated during the process of being a validator to find your validator public key
   * Go to https://ropsten.beaconcha.in/validator/your_public_key to verify if your public key is correct
   * Copy your validator public key 

 * Remove yourself from contract
 
   * Click to [contract address](https://ropsten.etherscan.io/address/0xEE56aB0FfAD43e003a1c0517E6583D036A1A56b2#code)
   * Select write contract
   * Connect to your Web3 wallet address (Must be your same wallet address to execute validator registration on SafeStake network last time)
   * Fill your public key and call **deleteValidator** method
   * Wait for the transaction to be fulfilled on Ropsten testnet and done!

 * Register as a validator again. 
   
   * Go to [safestake web](http://testnet.safestake.xyz/) to do it
