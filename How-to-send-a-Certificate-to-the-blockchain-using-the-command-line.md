### Operating Systems covered by this document:
- Windows
- Linux

**Note**: If you are using Windows, we suggest to run the below commands in `Git Bash` (installed automatically with Git).

### Scenario prerequisites:
1. You already **started **the **node **(it is up and synced to the testnet)
2. You already have a **signed certificate** (Stake Pool creation or Account delegation); 
3. You already have an **account with** some **funds **in order to pay for the transaction fee;
4. For all the below commands, for `--host` parameter you need to use the port/address you configured under the node configuration file for `rest/listen` parameter;
```
rest:
  listen: "127.0.0.1:9000"
```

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
```
jcli transaction new --staging tx
```

### 2. Add funds to the transaction (for paying the transaction fees)

First, we need to check the Fees in order to know how much funds we need to add to the transaction;

- TRANSACTION_FEE = FEE_CONSTANT + FEE_COEFFICIENT + FEE_CERTIFICATE = 10000 + 50 + 1000 = 11050
- ACCOUNT_ADDR = The address of the Account that will pay for the transaction fee
```
jcli rest v0 settings get --host "http://127.0.0.1:9000/api"
block0Hash: adbdd5ede31637f6c9bad5c271eec0bc3d0cb9efb86a5b913bb55cba549d0770
block0Time: "2019-02-22T07:53:34+00:00"
consensusVersion: genesis
currSlotStartTime: ~
fees:
  certificate: 10000
  coefficient: 50
  constant: 1000
maxTxsPerBlock: 255
```
```
jcli transaction add-account ACCOUNT_ADDR 11050 --staging tx
```

### 3. Add the signed Certificate to the transaction
- CERTIFICATE_PATH = the path to the Certificate that you want to submit; If the certificate is in the same folder with the transaction, you can add only the certificate name;
```
jcli transaction add-certificate --staging tx CERTIFICATE_PATH
```
**Note**: The certificate should be added to the transaction before finalizing it.

### 4. Finalize transaction
```
jcli transaction finalize --staging tx
```

### 5. Create the witness for transaction
- Create 2 separate files (in the same folder with the transaction (tx)) and name them **witness.secret** and **witness.out**.
- Copy/paste the private key of the Account that will pay for the transaction fee into the **witness.secret** file.
- BLOCK0_HASH = the same you used to start the node (it also can be found here: `jcli rest v0 settings get --host "http://127.0.0.1:9000/api"`)
- ACCOUNT_COUNTER - can be taken from `jcli rest v0 account get` command output
- WITNESS_OUTPUT_FILE = the name/location of the **witness.out** file
- WITNESS_SECRET_FILE = the name/location of the **witness.secret** file 
```
jcli rest v0 account get ca1shtd8eeayfu8f9ugtvu7xh8axydpr6hx95ejl9y0nslvy59nth2qs79x3tx --host "http://127.0.0.1:9000/api"
---
counter: 0
delegation:
  pools: []
value: 1000
```
```
TRANSACTION_ID=$(jcli transaction id --staging tx)
jcli transaction make-witness ${TRANSACTION_ID} \
    --genesis-block-hash BLOCK0_HASH \
    --type "account" --account-spending-counter ACCOUNT_COUNTER \
    ${WITNESS_OUTPUT_FILE} ${WITNESS_SECRET_FILE}
```

### 6. Add the witness to transaction
```
jcli transaction add-witness ${WITNESS_OUTPUT_FILE} --staging tx
```

### 7. Seal transaction
```
jcli transaction seal --staging tx
```

### 8. Send transaction to node/blockchain
```
jcli transaction to-message --staging tx | jcli rest v0 message post --host "http://127.0.0.1:9000/api"
```

**Notes**: 
- In order for the transaction to be included in the blockchain, you need to wait for 1 new block to be created.
```text
jcli rest v0 message logs -host "http://127.0.0.1:9000/api"
- fragment_id: 98cba12bf70003a8944fd2f115e18b6c7400704fff66dc293546e2218769fa5f
  last_updated_at: "2019-07-25T08:27:32.026967200+00:00"
  received_at: "2019-07-25T08:27:13.324910100+00:00"
  received_from: Rest
  status:
    InABlock:
      date: "0.375"
```
- **Only for users with some bash/scripting knowledge** - you can use the below script for `sending the certificate` after updating the values of `ACCOUNT_SK` (private key of the account paying for tx fees) and `REST_URL` (rest/listen node cofing parameter) parameter - https://github.com/input-output-hk/shelley-testnet/wiki/How-to-send-a-Certificate-to-the-blockchain-using-script