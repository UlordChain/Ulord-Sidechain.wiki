This article describes all the fields available in the configuration file. A sample configuration file can be found [here](https://github.com/UlordChain/Ulord-Sidechain/blob/master/uscj-core/src/main/resources/config/usc-sample.conf).

## Index
* [peer](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#peer)
* [database](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#database)
* [vm](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#vm)
* [sync](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#sync)
* [rpc](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#rpc)
* [wallet](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#wallet)
* [scoring](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#scoring)
* [miner](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#miner)
* [blockchain.config.name](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#blockchainconfigname)
* [bind_address](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#bind_address)
* [public.ip](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#publicip)
* [genesis](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#genesis)
* [transaction.outdated](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#transactionoutdated)
* [play.vm](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#playvm)
* [hello.phrase](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#hellophrase)
* [details.inmemory.storage.limit](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#detailsinmemorystoragelimit)
* [solc.path](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#solcpath)
* [prune](https://github.com/UlordChain/Ulord-Sidechain/wiki/USC-node-Config-file#prune)

## peer
* `peer.discovery.enabled = [true/false]` enables the possibility of being discovered by new peers.
* `peer.discovery.ip.list = ["<ip address>", <ip address>]` a list of peers to discover.
Peers must have their `discovery.enabled` option set to `true`. 

| Network | Ip Address |
| --- | --- |
| TestNet | testnet.usc.ulord.one:58858 |
| MainNet | |

* `peer.active = []` (can be empty), this field is used to connect to specific nodes.
* `peer.trusted = []` (can be empty), a list of peers whose incoming connections are always accepted from.
* `peer.port` the port used by the peer to listen to incoming connections. Default port for USC network:

| Network | `peer.port` |
| --- | --- |
| RegTest | 30305 |
| TestNet | 58585 |
| MainNet | 5858 |

* `peer.connection.timeout = number (seconds)` defines in seconds the timeout for trying to connect to a peer. Suggested value: `2`

* `channel.read.timeout` = number (seconds) specifies how much time you will wait for a message to come before closing the channel. Suggested value: `30`.
peer.privateKey = hash a securely generated private key unique for your node that must be set.
peer.networkId = int is the number of the network to connect to. It's important to maintain these numbers. It identifies the network you are going to connect to. For a regtest private network, you should use always the same (not necessary 34567). USC networks Ids:


| Network | `peer.networkId` |
| --- | --- |
| Regtest | 34567 |
| TestNet | 779 |
| MainNet | 775 |


* `peer.maxActivePeers` = int is the max number of active peers that your node will maintain. Suggested value: 30.

* `peer.p2p.eip8` = bool forces peer to send handshake message in the format defined by [EIP-8](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-8.md).

## database
Describes where the blockchain database is stored.

* `database.dir = path` path where the database is stored, eg: "/root/usc/database".
* `database.reset = [true/false]` resets de database when application starts if it is set to true.

## vm

Enabling `vm.structured` will log all the calls to the VM in the local database, this means, all the contract executions (opcodes). When testing, using this module is the only way to see Exceptions.

* `trace = [true/false]` enables the `vm.structured`.
* `dir = foldername` the directory where calls are saved.
* `compressed = [true/false]` compress data when enabled. `initStorageLimit = int` the storage limit.
An example:

```
vm.structured {
    trace = false
    dir = vmtrace
    compressed = true
    initStorageLimit = 10000
}
````
## sync
Options related to syncing the blockchain:

* `sync.enabled = [true/false]` enables the blockchain synchronization. Should be set to `true` to keep the node updated.
* `sync.max.hashes.ask = int` determines the max amount of blocks to sync in a same batch. The synchronization is done in batches of blocks. Suggested value: `10000`.
* `sync.peer.count = int` minimum peers count used in syncing. Sync may use more peers than this value but always trying to get at least this number from discovery. However, it will continue syncing if it's not reached.
* `sync.timeoutWaitingPeers = int (seconds)` timeout to start to wait for syncing requests.
* `sync.timeoutWaitingRequests = int (seconds)` expiration time in minutes for peer status.
* `sync.maxSkeletonChunks = int` maximum amount of chunks included in a skeleton message.
* `sync.shunkSize = int` amount of blocks contained in a chunk, **must be** `192` or **a divisor of** `192`.

An example:

```
sync {
    enabled = true
    max.hashes.ask = 10000
    peer.count = 10
    expectedPeers = 5
    timeoutWaitingPeers = 1
    timeoutWaitingRequest = 30
    expirationTimePeerStatus = 10
    maxSkeletonChunks = 20
    chunkSize = 192
}
```
## rpc
Describes the configuration for the RPC protocol.

* `rpc.providers = []` lists the different providers (up to this moment, just web). `rpc.providers.web` has a global setting for every web provider, cors.
    * `rpc.providers.web.cors = domain` restricts the RPC calls from other domains. Default value is localhost.
* `rpc.providers.web` options:
    * `rpc.providers.web.http` defines http configuration:
        * `rpc.providers.web.http.enabled = [true/false]` enables this web provider. Default value is true.
        * `rpc.providers.web.http.port = port` is the HTTP-RPC server listening port. By default USC uses `58858`.
        * `rpc.providers.web.http.bind_address = address` is the HTTP-RPC server listening interface. By default USC uses `localhost`.
        * `rpc.providers.web.http.hosts = []` is the list of node's domain names or IPs.
    * `rpc.providers.web.ws` defines web sockets configuration:
        * `rpc.providers.web.ws.enabled = [true/false]` enables this web provider. Default value is true.
        * `rpc.providers.web.ws.port = port` is the WS-RPC server listening port. By default USC uses `58859`.
        * `rpc.providers.web.ws.bind_address = address` is the WS-RPC server listening interface. By default USC uses `localhost`.
* `rpc.modules` lists of different RPC modules. If a module is not in the list and enabled, its RPC calls are discard. Examples:

```
modules = [
    { name: "eth", version: "1.0", enabled: "true" },
    { name: "net", version: "1.0", enabled: "true" },
    { name: "rpc", version: "1.0", enabled: "true" },
    { name: "web3", version: "1.0", enabled: "true" },
    { name: "evm", version: "1.0", enabled: "true" },
    { name: "sco", version: "1.0", enabled: "true" },
    { name: "txpool", version: "1.0", enabled: "true" },
    { name: "personal", version: "1.0", enabled: "true" }
]
```

It is possible to enable/disable particular methods in a module.

```
{
    name: "evm",
    version: "1.0",
    enabled: "true",
    methods: {
        enabled: ["evm_snapshot", "evm_revert"],
        disabled: [ "evm_reset", "evm_increaseTime"]
    }
}
```

USC has implemented an RPC miner module. To use it, you have to include:

```
{ name: "mnr", version: "1.0", enabled: "true" }
```

## wallet
You can store your accounts on the node to use them to sign transactions. However, it is not secure to use a wallet in a public node.

```
wallet {
    enabled = true
    accounts = [
        {
            "publicKey" : "<PUBLIC_KEY>"
            "privateKey" : "<PRIVATE_KEY>"
        }
    ]
}
```
## scoring

coring is the way the node 'punishes' other nodes when bad responses are sent. Punishment can be done by node id or address.

* `scoring.nodes.number = int` number of nodes to keep scoring.
* `scoring.nodes.duration` and `scoring.addresses.duration` initial punishment duration (in minutes). Default is `10`.
* `scoring.nodes.increment` and `scoring.addresses.increment` punishment duration increment (in percentage). Default is `10`.
* `scoring.nodes.maximum` maximum punishment duration (in minutes). Default is `0`.
* `scoring.addresses.maximum` maximum punishment duration (in minutes). Default is `1 week`.
An example:

```
scoring {
    nodes {
        number: 100
        duration: 12
        increment: 10
        maximum: 0
    }
    addresses {
        duration: 12
        increment: 10
        maximum: 6000
    }
}
```
## miner
## blockchain.config.name
## bind_address
## public.ip
## genesis
## transaction.outdated
## play.vm
## hello.phrase
## details.inmemory.storage.limit
## solc.path
## prune