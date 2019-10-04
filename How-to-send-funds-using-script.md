### Scenario prerequisites:
1. the local node is started and synced to the blockchain/testnet
2. you already have an Account address with enough funds to pay for the transaction fees and transfers (> 20000 Lovelace)

#### Network scenario
1. download/copy the `send-money.sh` script in the same location as the node-config.yaml file
2. create a new Account address using the `createAddress.sh` script
3. send some funds from the initial Account address (source) to the newly created Account address (destination)

***

# Instructions for WINDOWS

#### 1. Download the `send-money.sh` script

1.1 Open the `scripts` section from `shelley-testnet` github repository --> https://github.com/input-output-hk/shelley-testnet/tree/master/scripts

1.2 Locate the `send-money.sh` script on the left menu and `right click` on it; Select `Save link as` option from the right-click menu (as below);

![save_script](https://user-images.githubusercontent.com/29144964/65966283-89bb5c80-e468-11e9-83b0-1d1d96a2f484.jpg)

1.3 Save the script in the same location where you saved the node configuration (node-config.yaml) file

![select_location](https://user-images.githubusercontent.com/29144964/65966491-da32ba00-e468-11e9-95ec-24b08f8d7823.jpg)

1.4 Repeat steps 1.2 and 1.3 for `send-money` script 

#### 2. Create a new Account address using the `createAddress.sh` script 

Create a new Account address following the instructions from [here](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-create-a-new-Address-using-script).


#### 3. Send funds from source Account to destination Account using the `send-money.sh` script 

3.1 Open `GitBash` in the same location where you have the script and the node-config.yaml file 
- open the folder where you saved the files, right-click on the screen (on an empty space) and select `GitBash Here` --> Gitbash will open;

Execute the commands from the next steps in `GitBash` (from the location where the script is saved).

3.2 Check the parameters required by the script
```
$ bash send-money.sh --help
usage: send-money.sh <ADDRESS> <AMOUNT> <REST-LISTEN-PORT> <SOURCE-SK>
    <ADDRESS>     Address where to send the funds
    <AMOUNT>      Amount to be sent (in lovelace) - tx fees will be paid by the source address
    <REST-LISTEN-PORT>   The REST Listen Port set in node-config.yaml file (EX: 3101)
    <SOURCE-SK>   The Secret key of the Source address
```

3.3  Send funds between the 2 accounts using the script

**Note**: In the below commands, for the `--host` parameter, make sure to use the same value you used in node configuration (node-config.yaml) for the rest/listen parameter.

The below command will send `1000` Lovelace from the source account to the newly created one 

```
bash send-money.sh ca1sh2jqf837dk8m8kmnsvc9n0xphwzrtre9kctvqcwqlq6vsc5vcw7q63gc9l 1000 3101 ed25519e_sk1nqh6fk0dm9p3tgvqcgt9had3ajn5pcmme04qp256p3g7tahxd9q9j4wgn2n250huxc5t38u0yjd9rtalrzae9t7xcwzhcz98jf4hamsgfmydk
```

3.4 Check the results
```
jcli rest v0 account get ca1sh2jqf837dk8m8kmnsvc9n0xphwzrtre9kctvqcwqlq6vsc5vcw7q63gc9l --host "http://127.0.0.1:3101/api"
---
counter: 0
delegation:
  pools: []
value: 1000
```

***

# Instructions for LINUX

#### 1. Download the `send-money.sh` script

1.1 Open the `terminal` in the location where you have the rest of the files (`jcli`, `jormungandr`, `node-config.yaml, etc)

1.2 Run the below command in order to download the `send-money.sh` script into that location:

```
wget https://raw.githubusercontent.com/input-output-hk/shelley-testnet/master/scripts/send-money.sh
```

1.3 Check that the script was downloaded into the current location by execting `ls` command into the terminal

![save_send_money](https://user-images.githubusercontent.com/29144964/66210885-840d8300-e6c3-11e9-9775-7ecb4e7395be.jpg)


#### 2. Create a new Account address using the `createAddress.sh` script 

Create a new Account address following the instructions from [here](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-create-a-new-Address-using-script).


#### 3. Execute the `send-money.sh` script 

3.1 Change the script permissions in order to be able to execute it

```
chmod +x send-money.sh
```

3.2 Check the parameters required by the script
```
./send-money.sh --help

usage: ./send-money.sh <ADDRESS> <AMOUNT> <REST-LISTEN-PORT> <SOURCE-SK>
    <ADDRESS>     Address where to send the funds
    <AMOUNT>      Amount to be sent (in lovelace) - tx fees will be paid by the source address
    <REST-LISTEN-PORT>   The REST Listen Port set in node-config.yaml file (EX: 3101)
    <SOURCE-SK>   The Secret key of the Source address

```

3.3 Send funds between the 2 accounts using the script

**Note**: In the below commands, for the `--host` parameter, make sure to use the same value you used in node configuration (node-config.yaml) for the rest/listen parameter.

The below command will send `1000` Lovelace from the source account to the newly created one 

```
./send-money.sh ca1sh2jqf837dk8m8kmnsvc9n0xphwzrtre9kctvqcwqlq6vsc5vcw7q63gc9l 1000 3101 ed25519e_sk1nqh6fk0dm9p3tgvqcgt9had3ajn5pcmme04qp256p3g7tahxd9q9j4wgn2n250huxc5t38u0yjd9rtalrzae9t7xcwzhcz98jf4hamsgfmydk````

3.4 Check the results

```
./jcli rest v0 account get ca1sh2jqf837dk8m8kmnsvc9n0xphwzrtre9kctvqcwqlq6vsc5vcw7q63gc9l --host "http://127.0.0.1:3101/api"
---
counter: 0
delegation:
  pools: []
value: 1000
```