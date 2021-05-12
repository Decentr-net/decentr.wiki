## PDV 
Personal Data Value.

#### CLI
```shell
# Reset account
decentrcli tx pdv reset-account [account] 
```
#### REST
```shell
# Reset account
curl -XPOST -s http://localhost:1317/pdv/{account}/reset \
     -d '{"base_req":{"chain_id":"testnet", "from": "'$(decentrcli keys show jack -a)'"}}' > unsignedTx.json
```
