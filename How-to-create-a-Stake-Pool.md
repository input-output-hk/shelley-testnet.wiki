
Please check these links for more details on **Staking and Delegation**:
* [Staking concepts](https://input-output-hk.github.io/jormungandr/concepts/stake.html)
* [Cardano Stake Pool FAQ](https://staking.cardano.org/faq/)

### In order to create a Stake Pool you need to follow the below steps:

1. Create an Account address that will be the Stake Pool Operator/Owner
2. Generate VRF key pair
3. Generate KEY key pair
4. Create the Stake Pool certificate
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

### 2. Generate the VRF key pair
```text
POOL_VRF_SK=$(jcli key generate --type=Curve25519_2HashDH)
POOL_VRF_PK=$(echo ${POOL_VRF_SK} | jcli key to-public)
```
More details [here](https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html).

### 3. Generate the KEY key pair
```text
POOL_KES_SK=$(jcli key generate --type=SumEd25519_12)
POOL_KES_PK=$(echo ${POOL_KES_SK} | jcli key to-public)
```
More details [here](https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html).

### 4. Create the Stake Pool certificate
```text
jcli certificate new stake-pool-registration \
    --kes-key ${POOL_KES_PK} \
    --vrf-key ${POOL_VRF_PK} \
    --serial 1010101010 > stake_pool.cert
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
```
**Notes**: 
1. The above command will create a file named **stake_pool.signcert** that would contain the signed certificate.
2. Now you can retrieve your Stake Pool ID (NodeId)
```text
$ cat stake_pool.cert | jcli certificate get-stake-pool-id | tee stake_pool.id
d1199cfd9a2263b03e39aafd3a78cf26d02cc785ea9a5b6d70f346087fdd5217
```
More details [here](https://input-output-hk.github.io/jormungandr/stake_pool/registering_stake_pool.html).

### 6. Send the signed Stake Pool certificate to the blockchain 
```text
bash faucet-send-certificate.sh stake_pool.signcert ${ACCOUNT_SK}
```
**Note**: By providing the `${ACCOUNT_SK}` parameter to `faucet-send-certificate.sh` we tell the script to use the Account address to pay for the transaction fee (somebody should pay for the transaction fee).