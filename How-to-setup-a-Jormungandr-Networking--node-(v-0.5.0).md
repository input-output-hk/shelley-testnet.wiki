# DRAFT: This information will change on the rollout

As you know the Shelley Testnet is where we are testing the functionalities that will go in the future to the Cardano Blockchain. Our latest release is Jormungandr Version 5.0. Which is a big release because it’s the first version the Jormungandr Testnode that can connect to other computers in the network. So it breaks the limits of the “self-node” or the “blockchain in a box” concepts that we were using up to this moment.

In order to have a successful release of this version we require the help of everyone in the company to test the capacity of our testnet and help us clarify the installation instructions.

So if you could please follow these instructions and let us know if you were successful or had problems. This will help us identify what problems the general public is going to have.

If you have problems with the installation instructions or any part of this process please report it in

## How to report problems / ask questions?
Please submit your questions and problems installing in [zendesk](https://iohk.zendesk.com/hc/en-us/requests/new).

## How to install Jormungandr Networking in Linux / Mac ?

1. Download version 0.5 of jormungandr.
[https://github.com/input-output-hk/jormungandr/releases/](https://github.com/input-output-hk/jormungandr/releases/)


1. Select the jormungandr-v0.5.0-x86_64-unknown-linux-gnu.tar.gz 

![img](./images/v05_releases.png)


1. Open Terminal to write commands  
`Control + Option + Shift + T`


1. Decompress the file:
`tar -xzvf  jormungandr-v0.5.0-x86_64-unknown-linux-gnu.tar.gz `


1. Then you can list the files:
`ls -lrt`

![img](./images/v05_linux_list_files.png)

1. Then download the configuration file from: node-config.yaml
```yaml
--- 
log: 
  format: plain
  level: debug
  output: stderr
p2p: 
  listen_address: /ip4/0.0.0.0/tcp/3100
  public_address: 
  topics_of_interest: 
    blocks: high
    messages: high
  trusted_peers: 
    - /ip4/3.123.177.192/tcp/3000
    - /ip4/52.57.157.167/tcp/3000
    - /ip4/3.123.155.47/tcp/3000
    - /ip4/3.115.57.216/tcp/3000
    - /ip4/3.112.185.217/tcp/3000
    - /ip4/18.139.40.4/tcp/3000
    - /ip4/18.140.134.230/tcp/3000
rest: 
  listen: "127.0.0.1:3101"
storage: /tmp/jormungandr
```

1. Now you can execute the node
```bash
./jormungandr --config ./node-config.yaml \
--genesis-block-hash 1f077794039a53309576b35dcd1121375d548db0aeb0b3770a7956cba1a44201 \
--log-level=info
```

1. Once you start the node it will look like this:

![img](./images/v05_starting_node.png)

1. End 

## How to Install Jormungandr on Windows?

1. Download version 0.5 of jormungandr.
[https://github.com/input-output-hk/jormungandr/releases/](https://github.com/input-output-hk/jormungandr/releases/)

1. Select the jormungandr-v0.5.0-x86_64-pc-windows-gnu.zip


1. Open PowerShell as Administrator


1. Decompress the file:
`expand-archive jormungandr-v0.5.0-x86_64-pc-windows-gnu.zip`


1. Then you can list the files:
`dir` 

1. Then download the configuration file from: `node-config.yaml `
Now you can execute the node
```powershell
jormungandr --config node-config.yaml 
--genesis-block-hash 1f077794039a53309576b35dcd1121375d548db0aeb0b3770a7956cba1a44201 
--log-level=info
```
1.Then you will see node running.

# Using the testnet

Now that you have successfully connected your node to the testnet you will want to use it. 
Although this information is correct, it will need to be specified for the jormungandr networking.

* [Generate an address to receive tokens from the faucet](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-send-money-from-the-faucet-to-an-account-address#creating-a-receiver-account)
* [Request tokens from faucet](https://testnet.iohkdev.io/cardano/shelley/faucet/)
* [How to delegate to a stake pool](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-create-a-Stake-Pool)

### For stakepool operators
* [How to create stakepool](https://github.com/input-output-hk/shelley-testnet/wiki/How-to-create-a-Stake-Pool)