#### Network scenario
1. download/copy the `createAddress.sh` script in the same location as the node-config.yaml file
2. create a new address

#### Scenario description

In order to create an Address, you need to:
1. create a Private key --> `ADDR_SK=$(jcli key generate --type=ed25519extended)`
2. create a Public Key for the above Private Key --> `ADDR_PK=$(echo ${ADDR_SK} | jcli key to-public)`
3. create the Address for the above Public Key:
- UTXO address --> `jcli address single ${ADDR_PK} --testing`
- Account address --> `jcli address account ${ADDR_PK} --testing`

The `createAddress.sh` script will execute all 3 above commands automatically and will return the 3 values. 

***

# Instructions for WINDOWS

#### 1. Download the `createAddress.sh` script

1.1 Open the `scripts` section from `shelley-testnet` github repository --> https://github.com/input-output-hk/shelley-testnet/tree/master/scripts

1.2 Locate the `createAddress.sh` script on the left menu and `right click` on it; Select `Save link as` option from the right-click menu (as below);

![save_script](https://user-images.githubusercontent.com/29144964/65966283-89bb5c80-e468-11e9-83b0-1d1d96a2f484.jpg)

1.3 Save the script in the same location where you saved the node configuration (node-config.yaml) file

![select_location](https://user-images.githubusercontent.com/29144964/65966491-da32ba00-e468-11e9-95ec-24b08f8d7823.jpg)

#### 2. Execute the `createAddress.sh` script 

2.1 Open `GitBash` in the same location where you have the script and the node-config.yaml file 
- open the folder where you saved the files, right click on the screen (on an empty space) and select `GitBash Here` --> Gitbash will open;

Execute the commands from the next steps in `GitBash` (from the location where the script is saved).

2.2 Check the parameters required by the script
```
$ bash createAddress.sh --help
Permitted arguments: account, utxo
```

2.3 Execute the script (create a new Account address)
```
$ bash createAddress.sh account
PRIVATE_KEY_SK: ed25519e_sk1nqh6fk0dm9p3tgvqcgt9had3ajn5pcmme04qp256p3g7tahxd9q9j4wgn2n250huxc5t38u0yjd9rtalrzae9t7xcwzhcz98jf4hamsgfmydk
PUBLIC_KEY_PK: ed25519_pk165szfu0nd37eakuurxpvmesdmss6c7fdkzmqxrs8cxnyx9rxrhsqnv7dj5
ADDRESS: ca1sh2jqf837dk8m8kmnsvc9n0xphwzrtre9kctvqcwqlq6vsc5vcw7q63gc9l
```

Now you can use the above Address to request funds from Faucet or for whatever you want.

**Note**: The blockchain still does not know of this account. In order for that to happen, the Address should be included in a transaction. 
