### Scenario prerequisites:
1. the local node is started and synced to the blockchain/testnet
2. you already have an Account address with enough funds to pay for the transaction fees (> 12000 Lovelace)
3. the above account will be used as the owner of the new Stake Pool

#### Network scenario
1. download/copy the `createStakePool.sh` and `send-certificate.sh` scripts in the same location as the node-config.yaml file
2. execute the `createStakePool.sh` script with the required parameters

***

# Instructions for WINDOWS

#### 1. Download the `createStakePool.sh` and `send-certificate.sh` scripts

1.1 Open the `scripts` section from `shelley-testnet` github repository --> https://github.com/input-output-hk/shelley-testnet/tree/master/scripts

1.2 Locate the `createStakePool.sh` script on the left menu and `right click` on it; Select `Save link as` option from the right-click menu (as below);

![save_script](https://user-images.githubusercontent.com/29144964/65966283-89bb5c80-e468-11e9-83b0-1d1d96a2f484.jpg)

1.3 Save the script in the same location where you saved the node configuration (node-config.yaml) file

![select_location](https://user-images.githubusercontent.com/29144964/65966491-da32ba00-e468-11e9-95ec-24b08f8d7823.jpg)

1.4 Repeat steps 1.2 and 1.3 for the `send-certificate.sh` script

#### 2. Execute the `createStakePool.sh` script 

2.1 Open `GitBash` in the same location where you have the script and the node-config.yaml file 
- open the folder where you saved the files, right-click on the screen (on an empty space) and select `GitBash Here` --> Gitbash will open;

Execute the commands from the next steps in `GitBash` (from the location where the script is saved).

2.2 Check the parameters required by the script
```
$ bash createStakePool.sh --help
usage: createStakePool.sh <REST-LISTEN-PORT> <ACCOUNT_SK>
    <REST-PORT>   The REST Listen Port set in node-config.yaml file (EX: 3101)
    <SOURCE-SK>   The Secret key of the Source address
```

2.3 Execute the script

**Notes**: 
- In the below command, for the `--host` parameter, make sure to use the same value you used in node configuration (node-config.yaml) for the rest/listen parameter.
- Update the value of the second parameter with the Private Key of your own Account address

```
bash createStakePool.sh 3101 ed25519e_sk1nqh6fk0dm9p3tgvqcgt9had3ajn5pcmme04qp256p3g7tahxd9q9j4wgn2n250huxc5t38u0yjd9rtalrzae9t7xcwzhcz98jf4hamsgfmydk
```

2.4 Check the results

If everything is fine and you did not receive any error, the last line of the script is your `Stake Pool ID`. Now you can check if your stake pool id appears in the list of available stake pools by executing the below command. 

```
jcli rest v0 stake-pools get --host "http://127.0.0.1:3101/api"
```

Next, you can start the node as a '[leader candidate](https://input-output-hk.github.io/jormungandr/quickstart/05_leader_candidate.html)'. 

***
 
# Instructions for LINUX

#### 1. Download the `createStakePool.sh` and `send-certificate.sh` scripts

1.1 Open the `terminal` in the location where you have the rest of the files (`jcli`, `jormungandr`, `node-config.yaml, etc)

1.2 Run the below commands in order to download the `createStakePool.sh` and `send-certificate.sh` scripts into that location:

```
wget https://raw.githubusercontent.com/input-output-hk/shelley-testnet/master/scripts/createStakePool.sh
wget https://raw.githubusercontent.com/input-output-hk/shelley-testnet/master/scripts/send-certificate.sh
```

1.3 Check that the scripts were downloaded into the current location by execting `ls` command into the terminal

![saved_script](https://user-images.githubusercontent.com/29144964/66207777-4eb16700-e6bc-11e9-9b83-a55d3813b70b.jpg)

#### 2. Execute the `createStakePool.sh` script 

2.1 Change the script permissions in order to be able to execute it

```
chmod +x createStakePool.sh
chmod +x send-certificate.sh
```

2.2 Check the parameters required by the script
```
./createStakePool.sh --help
usage: ./createStakePool.sh <REST-LISTEN-PORT> <ACCOUNT_SK>
    <REST-PORT>   The REST Listen Port set in node-config.yaml file (EX: 3101)
    <SOURCE-SK>   The Secret key of the Source address
```

2.3 Execute the script

**Notes**: 
- In the below command, for the `--host` parameter, make sure to use the same value you used in node configuration (node-config.yaml) for the rest/listen parameter.
- Update the value of the second parameter with the Private Key of your own Account address

```
./createStakePool.sh 3101 ed25519e_sk1nqh6fk0dm9p3tgvqcgt9had3ajn5pcmme04qp256p3g7tahxd9q9j4wgn2n250huxc5t38u0yjd9rtalrzae9t7xcwzhcz98jf4hamsgfmydk
```

2.4 Check the results

If everything is fine and you did not receive any error, the last line of the script is your `Stake Pool ID`. Now you can check if your stake pool id appears in the list of available stake pools by executing the below command. 

```
./jcli rest v0 stake-pools get --host "http://127.0.0.1:3101/api"
```

Next, you can start the node as a '[leader candidate](https://input-output-hk.github.io/jormungandr/quickstart/05_leader_candidate.html)'.  