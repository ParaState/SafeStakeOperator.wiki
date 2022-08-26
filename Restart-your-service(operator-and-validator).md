### Why?

#### Because we fix some bugs
#### Use a new contract

### Debug Range
* Generate validator id error
* Operator can't link to root node

### How?

#### For operator

* Login your server
* Set firewall rules 
![firewall rule](https://github.com/ParaState/SafeStakeOperator/blob/main/imgs/firewall_rule.png?raw=true)

* Delete some deprecated data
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

* Start your service

  ```
   sudo docker compose -f docker-compose-operator up operator -d
   // if you want to see logs(optional)
   sudo docker compose -f docker-compose-operator logs -f
  ```
  
* Get your public key

  ```
   sudo docker compose -f docker-compose-operator logs -f operator | grep "node public key" 
  ```
