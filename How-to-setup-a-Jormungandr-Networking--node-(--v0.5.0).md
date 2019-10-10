As you know the Shelley Testnet is where we are testing the functionality that will go in the future to the Cardano Blockchain. Our latest release is Jormungandr Version 0.5.6. Which is a big release because it’s the first version the Jormungandr Testnode that can connect to other computers in the network. So it breaks the limits of the “self-node” or the “blockchain in a box” concepts that we were using up to this moment.

In order to have a successful release of this version we require the help of everyone in the community to test the capacity of our testnet and help us clarify the installation instructions.

So if you could please follow these instructions and let us know if you were successful or had problems. This will help us identify what problems the general public is going to have.

If you have problems with the installation instructions or any part of this process please report it in

## How to report problems / ask questions?
Please submit your questions related to documentation and technical problems to GitHub [shelley-testnet](https://github.com/input-output-hk/shelley-testnet/issues).


## Installation instructions
* for linux and mac
* for windows

### How to install Jormungandr Networking in Linux / Mac

1. Download version 0.5 or later of jormungandr.
[https://github.com/input-output-hk/jormungandr/releases/](https://github.com/input-output-hk/jormungandr/releases/) and select the *jormungandr-v0.5.0-x86_64-unknown-linux-gnu.tar.gz*

2. Extract the files, either use the terminal or the UI/Files 

- using the command line: `tar -xvzf jormungandr-v0.5.5-x86_64-unknown-linux-gnu.tar.gz`
- using the UI: you can use the User Interface and the mouse to navigate where you saved the archive (as default in Downloads), create a new folder, copy the archive into the new folder and extract it by `right-click/extract here`

3. Then you can list the files (if you are in command line): `ls -lrt`

![img](./images/v05_linux_list_files.png)

4. Create the configuration file: `node-config.yaml` in any plain text editor and save it to the **same folder** as `Jormungandr` and `jcli`

- from terminal (create the new file): `touch node-config.yaml`
- use the UI to copy/paste the below lines into the `node-config.yaml` file

```yaml
log:
  format: "plain"
  level: "info"
  output: "stderr"
p2p:
  listen_address: "/ip4/0.0.0.0/tcp/3100"
  public_address:
  topics_of_interest:
    blocks: "high"
    messages: "high"
  trusted_peers:
    - "/ip4/3.123.177.192/tcp/3000"
    - "/ip4/3.123.155.47/tcp/3000"
    - "/ip4/52.57.157.167/tcp/3000"
    - "/ip4/3.112.185.217/tcp/3000"
    - "/ip4/18.140.134.230/tcp/3000"
    - "/ip4/18.139.40.4/tcp/3000"
    - "/ip4/3.115.57.216/tcp/3000"
rest:
  listen: "127.0.0.1:3101"
storage: "/tmp/jormungandr"
```

5. In terminal, go to the directory where you extracted the files so you can execute the node
```bash
./jormungandr --config ./node-config.yaml --genesis-block-hash adbdd5ede31637f6c9bad5c271eec0bc3d0cb9efb86a5b913bb55cba549d0770
```

6. Once you start the node it will look like this:

![img](./images/v05_starting_node.png)

7. Let the node run for a couple of minutes and [check if the node is synced to the blockchain](https://github.com/input-output-hk/shelley-testnet/wiki/How-do-I-know-that-my-node-is-in-%60sync%60)

**Note**: You will need to open a new `terminal` console (in the same location with the rest of the above files) in order to execute `jcli commands`.

***

### How to Install Jormungandr on Windows

1. Download the latest version of jormungandr (> v0.5.0)
[https://github.com/input-output-hk/jormungandr/releases/](https://github.com/input-output-hk/jormungandr/releases/)

2. Download the jormungandr-v_x.y.z_-x86_64-pc-windows-gnu.zip

3. Decompress the file in a new folder

4. Create the configuration file: `node-config.yaml` in any plain text editor (notepad, etc.) and save it to the same folder as `Jormungandr` and `jcli`

```yaml
---
log:
  format: plain
  level: info
  output: stderr
p2p:
  listen_address: /ip4/0.0.0.0/tcp/3100
  public_address:
  topics_of_interest:
    blocks: high
    messages: high
  trusted_peers: [/ip4/3.123.177.192/tcp/3000,
                  /ip4/3.123.155.47/tcp/3000,
                  /ip4/52.57.157.167/tcp/3000,
                  /ip4/3.112.185.217/tcp/3000,
                  /ip4/18.140.134.230/tcp/3000,
                  /ip4/18.139.40.4/tcp/3000,
                  /ip4/3.115.57.216/tcp/3000]
rest:
  listen: "127.0.0.1:3101"
```

5. Start the node(using CMD or PowerShell) by executing the below command in the **same location** where all 3 files were saved.
```powershell
./jormungandr --config node-config.yaml --genesis-block-hash adbdd5ede31637f6c9bad5c271eec0bc3d0cb9efb86a5b913bb55cba549d0770
```

After the node will start, it should look like below:

![started_node](https://user-images.githubusercontent.com/29144964/66194902-303c7300-e69e-11e9-87ac-e5631e8ae47a.jpg)

6. Let the node run for a couple of minutes and check if it is [`synced` to the blockchain](https://github.com/input-output-hk/shelley-testnet/wiki/How-do-I-know-that-my-node-is-in-%60sync%60)

**Note**: You will need to open a new `cmd`, `PowerShell` or `GitBash` console (in the same location with the rest of the above files) in order to execute `jcli commands`.

***

#### Note on antivirus software

Some antivirus software is detecting jormungandr and jcli as a virus.
This due to the fact that is a binary downloaded from the internet and your antivirus is trying to protect you from malicious executables.
In this case, you just need to create an exception for jormungandr and it will continue to work.
Or wait a couple of days and we will have chocolatey installers that are going to be signed and then the flag will disappear.


***

# Using the testnet

Now that you have successfully connected your node to the testnet you will want to use it.
Although this information is correct, it will need to be specified for the jormungandr networking.

## Generate an address (to receive funds)

Now we are going to create an address that will receive funds from the faucet. 

You can create it manually, using the below steps in `GitBash` (installed automatically with `git`), or [with the script](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-create-a-new-Address-using-script).

<a id="code-snippet--creating-receiver-account"></a>
```bash
jcli key generate --type=Ed25519Extended > receiver_secret.key
cat receiver_secret.key | jcli key to-public > receiver_public.key
jcli address account --testing $(cat receiver_public.key) | tee receiver_account.txt
```

```text
ta1s5gpyg7tnvzjyq0t46xehcu5h2k2rwkjmgladja9ahlljygz0azcwvd45x2
```

With the Account address, we can now receive and send tokens.

**Note**: For sending funds/tokens from one account, you will need the `private key` of the account so make sure to save it for future use.

## Request tokens from the faucet
Now that you have an address
1. Go to the faucet page:  https://testnet.iohkdev.io/shelley/tools/faucet/
1. Copy/paste the address you generated before

> A faucet is an account that is used to disperse tokens so that the community can use them in the testnet.

## Checking the address balance
Let's check the balance of the receiver account

<a id="code-snippet--receiver-account-balance"></a>
```bash
jcli rest v0 account get ACCOUNT_ADDRESS -h  http://127.0.0.1:3101/api
```

```text
---
counter: 0
delegation: ~
value: 1000
```

We see that we have the 1,000 tokens we sent and that the account is not delegating its stake.

## Transfer tokens between addresses

Obviously one of the first things you want to do with a blockchain is to send and receive tokens.
So create another address, or ask a friend for their address, and exchange tokens between each other.

You can use [this tutorial](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-send-funds-using-s) for sending funds between addresses. 

## Delegate your stake

Now that you have seen your addresses are able to send and receive tokens. You can delegate your stake (not your tokens) to a stake pool.

You can use the below commands (in `GitBash`) or [this script](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-delegate-Account's-stake-using-script).

```bash
    ACCOUNT_SK=$(cat receiver_secret.key)
    STAKE_POOL_ID= $(cat stake_pool.id) <--- get this from an stake pool operator

    ACCOUNT_PK=$(echo ${ACCOUNT_SK} | jcli key to-public)
    ACCOUNT_ADDR=$(jcli address account --testing $ACCOUNT_PK)

    SK_TMP=stake_key.sk.${ACCOUNT_ADDR}

    echo ${ACCOUNT_SK} > ${SK_TMP}
    jcli certificate new stake-delegation ${STAKE_POOL_ID} ${ACCOUNT_PK} | \
         jcli certificate sign ${SK_TMP}
    rm ${SK_TMP}

    ./jcli certificate new stake-delegation ${STAKE_POOL_ID} ${ACCOUNT_PK} | jcli certificate sign ${SK_TMP}
```

## Check that your stake is delegated

In the same way that you check your balance, you can see where your stake is delegated.
So use the same instructions and verify that the delegate parameter is

```bash
jcli rest v0 account get ACCOUNT_ADDRESS -h  http://127.0.0.1:3101/api
```

```yaml
---
counter: 0
delegation: ~ # Here you should see the stake pool ID
value: 1000
```

## Setting a stake pool operator

As we know a stake pool aggregates the stake (not the coins) of several individuals participating in the network.
A stake pool operator is a highly technical job, that requires system administration skills so read the following summaries under that assumption.

Creating a stake pool is as simple as:
* creating a certificate, where you claim you are a stake pool.
* Registering it on the blockchain
* Getting others to delegate their stake to you.
* Make sure your node is running when it's your turn to validate a block.

Follow the tutorial: [How to create a Stake Pool using script](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-create-a-Stake-Pool-using-script)

### Share your stake pool id.

Once you have created the stake pool. You will have a `stake_pool.id` file and you can share that file with people who are part of the testnet and they can use it to delegate stake to you.

They just need to follow the instruction in the section *Delegate your stake*.

### Setup your node to be available on the network

Finally, as a stake pool operator, you need to make sure your node (i.e. your server) is discoverable by the network.
That is done by changing the parameter `public_adress` in the config.yaml file in your node.
Your server must be discoverable from the public internet.
This could be achieved in several ways:

* You could set up your node in a colocation facility
* You could use a virtual server in a cloud provider
* You could use a computer in your home if you set up port forwarding on your home router and open the required ports on the local firewall
