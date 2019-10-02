### Scenario prerequisites:
1. You already **started **the **node **
2. For all the below commands, for `--host` parameter you need to use the port/address you configured under the node configuration file for `rest/listen` parameter;
```
rest:
  listen: "127.0.0.1:3101"
```

There is no specific indication saying that the node is up/down/synced but we have some options that can help us.

### The below output is a good indication that the node is ok/synced to the blockchain. 
- blockRecvCnt - the node already **received 351 blocks** 
- lastBlockHash - this is the hash of the latest block created by the blockchain
- lastBlockDate - the date of the latest block - `epoch.slot`
- lastBlockTime - the time of the latest block (**there is a time displayed**)
- uptime - the number of seconds from whe the node got started
```
jcli rest v0 node stats get --host "http://127.0.0.1:3101/api"
---
blockRecvCnt: 351
lastBlockDate: "220.1821"
lastBlockFees: 0
lastBlockHash: 13966f0025b46667f2a0ce8c13409025d10237e21b5d3f7083d3d795a9b39f2d
lastBlockHeight: "28663"
lastBlockSum: 0
lastBlockTime: "2019-09-30T08:54:17+00:00"
lastBlockTx: 0
txRecvCnt: 0
uptime: 1057
```

### The below output is a good indication that the node is **NOT** ok/synced to the blockchain. 
- **blockRecvCnt** - **0** means that no block was yet received (in **907 **seconds)
- lastBlockHash - this is the hash of the latest block created by the blockchain 
- lastBlockDate - the date of the latest block - `epoch.slot`
- **lastBlockTime** - ****the time of the latest block is not know****
- **uptime **- the number of seconds from whe **the node got started**
```
jcli rest v0 node stats get --host "http://127.0.0.1:3101/api"
---
blockRecvCnt: 0
lastBlockDate: "219.43104"
lastBlockFees: 0
lastBlockHash: 85158fddeef9f6eee220c168ad1b98856e1b161aa41c3ba96098be42efdc053b
lastBlockHeight: "28310"
lastBlockSum: 0
lastBlockTime: ~
lastBlockTx: 0
txRecvCnt: 0
uptime: 907
```

**Notes**: 
1. If you find out that your node is not working/syncing (based on the above scenarios), that means an issue is already opened and waits to be fixed. If you cannot find any opened issue (https://github.com/input-output-hk/shelley-testnet/issues), please open one [here](https://github.com/input-output-hk/shelley-testnet/issues)