## This article was **deprecated**. Please check the updated version [here](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-send-a-Certificate-to-the-blockchain-using-script).


***


The `faucet-send-certificate.sh` script is automatically generated when you execute the `bootstrap` script.

**Notes**:
1. Make sure to have `faucet-send-certificate.shtempl` and `faucet-send-money.shtempl` files in the same location with the bootstrap file when executing the bootstrap.
2. Make sure to use the latest version of all 3 scripts.

### Script scope
The `faucet-send-certificate.sh` script will add an `existing signed Certificate` (Stake Pool creation or Account delegation) to a transaction and send it to the blockchain.

### Script usage
```text
faucet-send-certificate.sh <CERTIFICATE-PATH> [ACCOUNT-SOURCE-SK]
```
- CERTIFICATE-PATH - the signed certificate file/path
- ACCOUNT-SOURCE-SK - this parameter is optional; if it is provided, the Account with the specified private key will pay for the transaction fee, otherwise, the fee will be paid by the Faucet.

### Scenario prerequisites:
1. You already started the node (that is up and running)
2. You already have a signed certificate (Stake Pool creation or Account delegation); 

### Scenario workflow
1. Create transaction
2. Add funds to transaction (for paying the transaction fees)
3. Add the signed Certificate to transaction
4. Finalize transaction
5. Create the witness for transaction
6. Add the witness to transaction
7. Seal transaction
8. Send transaction to node/blockchain

### 1. Create transaction
```text
$CLI transaction new --staging ${STAGING_FILE}
```

### 2. Add funds to transaction (for paying the transaction fees)
```text
ACCOUNT_AMOUNT=$((${FEE_CONSTANT} + ${FEE_COEFFICIENT} + ${FEE_CERTIFICATE}))
$CLI transaction add-account "${FAUCET_ADDR}" "${ACCOUNT_AMOUNT}" --staging "${STAGING_FILE}"
```

### 3. Add the signed Certificate to transaction
```text
$CLI transaction add-certificate --staging ${STAGING_FILE} $(cat ${CERTIFICATE_PATH})
```
**Note**: it is important that the certificate is added to the transaction before finalizing it.

### 4. Finalize transaction
```text
$CLI transaction finalize --staging ${STAGING_FILE}
```

### 5. Create the witness for transaction
```text
TRANSACTION_ID=$($CLI transaction id --staging ${STAGING_FILE})
WITNESS_SECRET_FILE="witness.secret.$$"
WITNESS_OUTPUT_FILE="witness.out.$$"
printf "${FAUCET_SK}" > ${WITNESS_SECRET_FILE}

$CLI transaction make-witness ${TRANSACTION_ID} \
    --genesis-block-hash ${BLOCK0_HASH} \
    --type "account" --account-spending-counter "${FAUCET_COUNTER}" \
    ${WITNESS_OUTPUT_FILE} ${WITNESS_SECRET_FILE}
```

### 6. Add the witness to transaction
```text
$CLI transaction add-witness ${WITNESS_OUTPUT_FILE} --staging "${STAGING_FILE}"
```
### 7. Seal transaction
```text
$CLI transaction seal --staging "${STAGING_FILE}"
```

### 8. Send transaction to node/blockchain
```text
$CLI transaction to-message --staging "${STAGING_FILE}" | $CLI rest v0 message post -h "${REST_URL}"
```

**Note**: In order for the transaction to be included in the blockchain, you need to wait for 1 new block to be created.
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