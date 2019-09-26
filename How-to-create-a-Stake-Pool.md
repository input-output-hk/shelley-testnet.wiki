
Please check these links for more details on **Staking and Delegation**:
* [Staking concepts](https://input-output-hk.github.io/jormungandr/concepts/stake.html)
* [Cardano Stake Pool FAQ](https://staking.cardano.org/faq/)

### Scenario prerequisites:
#### Single node scenario
1. execute bootstrap script -> `bash bootstrap -g -s 2 -e 200`
2. start the node
#### Network scenario
1. start your node by providing at least 1 valid trusted-peer
```
jormungandr ---config nodeconfig.yaml --genesis-block-hash 875f778274389cc09474b7ec75a60503aca681dfb15abad1d58ae476977c009f
```

### In order to create a Stake Pool you need to follow the below steps:

1. Create an Account address that will be the Stake Pool Operator/Owner
2. Generate VRF key pair
3. Generate KEY key pair
4. Create the Stake Pool certificate using above VRF and KEY public keys
5. Sign the Stake Pool certificate with the Stake Pool Owner private key
6. Send the signed Stake Pool certificate to the blockchain 

### 1. Create an Account address that will be the Stake Pool Operator/Owner
```text
ACCOUNT_SK=$(jcli key generate --type=ed25519extended)
ACCOUNT_PK=$(echo ${ACCOUNT_SK} | jcli key to-public)
ACCOUNT_ADDR=$(jcli address account ${ACCOUNT_PK} --testing)
```
More details [here](https://input-output-hk.github.io/jormungandr/jcli/address.html).

- ACCOUNT_SK = the private key of the Account.
- ACCOUNT_PK = the public key of the Account.
- ACCOUNT_ADDR = the address of the Account.

**Note**: check the Address was correctly created: `echo ACCOUNT_ADDR: ${ACCOUNT_ADDR}`

### 2. Generate the VRF key pair
```text
POOL_VRF_SK=$(jcli key generate --type=Curve25519_2HashDH)
POOL_VRF_PK=$(echo ${POOL_VRF_SK} | jcli key to-public)

echo POOL_VRF_PK: ${POOL_VRF_PK}
```
More details [here](https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html).

### 3. Generate the KES key pair
```text
POOL_KES_SK=$(jcli key generate --type=SumEd25519_12)
POOL_KES_PK=$(echo ${POOL_KES_SK} | jcli key to-public)

echo POOL_KES_PK: ${POOL_KES_PK}
```
More details [here](https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html).

### 4. Create the Stake Pool certificate using above VRF and KEY public keys
```text
jcli certificate new stake-pool-registration \
    --kes-key ${POOL_KES_PK} \
    --vrf-key ${POOL_VRF_PK} \
    --owner ${ACCOUNT_PK} \
    --start-validity 0  \
    --management-threshold 1 \
    --serial 1010101010 > stake_pool.cert

cat stake_pool.cert
```
**Notes**: 
1. The certificate is what will be sent to the blockchain in order to register yourself, to the other participants of the blockchain, as a stake pool.
2. The above command will create a file named **stake_pool.cert** that would contain the certificate.

More details [here](https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html).

### 5. Sign the Stake Pool certificate with the Stake Pool Owner private key

**Note**: We need to sign the Stake Pool certificate with the Stake Pool Operator/Owner private key

```text
STAKE_KEY=${ACCOUNT_SK}
echo ${STAKE_KEY} > stake_key.sk

cat stake_pool.cert | jcli certificate sign stake_key.sk > stake_pool.signcert

cat stake_pool.signcert
```
**Notes**: 
1. The above command will create a file named **stake_pool.signcert** that would contain the signed certificate.
2. Now you can retrieve your Stake Pool ID (NodeId)
```text
cat stake_pool.cert | jcli certificate get-stake-pool-id | tee stake_pool.id
d1199cfd9a2263b03e39aafd3a78cf26d02cc785ea9a5b6d70f346087fdd5217
```
More details [here](https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html).

### 6. Send the signed Stake Pool certificate to the blockchain 
```text
bash faucet-send-certificate.sh stake_pool.signcert
```
**Notes**: 
1. By not providing any parameter to `faucet-send-certificate.sh` we tell the script to use the Faucet address to pay for the transaction fee (somebody should pay for the transaction fee).
2. In order for the transaction to be included in the blockchain, you need to wait for 1 new block to be created.
3. More details about the `faucet-send-certificate.sh` can be found [here.](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-send-a-Certificate-to-the-blockchain-using-the-faucet-send-certificate.sh-script)
```text
$ jcli rest v0 message logs -host "http://127.0.0.1:8443/api"
---
- fragment_id: 98cba12bf70003a8944fd2f115e18b6c7400704fff66dc293546e2218769fa5f
  last_updated_at: "2019-07-25T08:27:32.026967200+00:00"
  received_at: "2019-07-25T08:27:13.324910100+00:00"
  received_from: Rest
  status:
    InABlock:
      date: "0.375"
```

### 7. Retrieve your stake pool id (NodeId)
```
cat stake_pool.cert | jcli certificate get-stake-pool-id | tee stake_pool.id
ea830e5d9647af89a5e9a4d4089e6e855891a533316adf4a42b7bf1372389b74
```

### 8. Check that your Stake Pool appears in the list of available stake pools
```
$ jcli rest v0 stake get --host "http://127.0.0.1:9000/api"
---
epoch: 31117
stake:
  dangling: 0
  pools:
    - - ec1edd225a8955f2f38ba2a7eac7d55c6b23401c45dd96e94ce9d95a987fb420
      - 10000000000000
    - - 69e052e7e05577248e4f6134b94d5fa270f7981ba58100f9af90c668c44fdf13
      - 10000000000000
    - - 9bed8a1e1b2707dd67e3c170ac1f65122752e1e0d7096ddfc1b152939b98b365
      - 10000000000000
    - - 1e6d44a104f93ed1f912e216af7c841020db5788b4f929559d7a5e441f9a733e
      - 10000000000000
    - - 7149327a8f175ec578a50c4a27bcadc7d8d4b5d576fd2b413c73b10ce788cfab
      - 10000000000000
    - - ea830e5d9647af89a5e9a4d4089e6e855891a533316adf4a42b7bf1372389b74
      - 0
    - - aff85e2539f230f549961ce9d1821426dd17556624fac178cee9b5fdc3b37719
      - 10000000000000
    - - 02ca4ce7c8704a6d25430ff4c3fd2d6539e0c6cc616769eb4406ab89f4a3bbbe
      - 10000000000000
```

### Final notes:
1. Now you can delegate the stake of different accounts to the new Stake Pool ID but it will be effective starting with next epoch.
2. Next, you can create the `node_secret.yaml` as in [here](https://input-output-hk.github.io/jormungandr/quickstart/04_leader_candidate.html) and start the node using the provided `genesis-hash` in order to be able to create blocks when your stake pool is winning the right to do it.
```
jormungandr --genesis-block-hash asdf1234... --config config.yaml --secret node_secret.yaml
```
