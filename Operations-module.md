## Operations 
Operations module is responsible for reseting account and PDV rewards distribution.

#### CLI
```shell
# Reset account
decentrcli tx op reset-account [account] 
# Min gas price
decentrcli query operations min-gas-price
```
#### REST
```shell
# Reset account
curl -XPOST -s http://localhost:1317/operations/{account}/reset \
     -d '{"base_req":{"chain_id":"testnet", "from": "'$(decentrcli keys show jack -a)'"}}' > unsignedTx.json
# Min gas price
curl -XGET http://localhost:1317/operations/min-gas-price
```
