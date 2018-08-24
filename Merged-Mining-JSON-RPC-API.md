In order to do merged mining, pools can use these methods:

## JSON RPC Methods

* mnr_getWork
* mnr_submitBitcoinBlock
* mnr_submitBitcoinBlockTransactions
* mnr_submitBitcoinBlockPartialMerkle

## JSON RPC API Reference

### mnr_getWork

Returns the hash of the current block for merged mining, the boundary condition to be met ("target"), parent block hash and notify flag.

Parameters
none

Returns
* `blockHashForMergedMining`: `DATA`, 32 Bytes - Hash of the RSK block that should be used for merged mining. This hash must be included after the RSKBLOCK: tag. It is a 256-bit unsigned integer represented as a hexadecimal string.
* `target`: `DATA`, 32 Bytes - Target difficulty, the solution of the current work must be smaller than or equal to the target to be a valid block. Merged mined block is considered to be solved if it's hash is below or equal this target. Target is a 256-bit unsigned integer represented as a hexadecimal string.
* `parentBlockHash`: `DATA`, 32 Bytes - Parent block hash, 256-bit unsigned integer as a hexadecimal string.
* `feesPaidToMiner`: `QUANTITY` - Fees paid to the miner in the RSK block in 1/10^18 bitcoins.
* `notify`: `Boolean` - This is a boolean flag that is used by RSK node to alert mining pools that there is a new work unit and all previous work units can be updated.


**Example**

```
//Request
curl -X POST --data '{"jsonrpc": "2.0", "id":"1", "method": "mnr_getWork", "params": [] }' -H "Content-Type:application/json" 
```

```
//Result
{
"jsonrpc":"2.0",
"id":1,
"result":
  {
  "jsonrpc":"2.0",
  "id":"1",
  "result":{
  "blockHashForMergedMining":"0x43513e9808bab44f1b4e9858ff737b226d7893d7d7ed4f92fdc885e5d0922672",
  "target":"0x5555555555555555555555555555555555555555555555555555555555555555",
  "feesPaidToMiner":"0",
  "notify":false,
  "parentBlockHash":"0x6953ed2171304931f096307ec71120da1e26d356e2aab6e7c35dbda9997d3f5e"
  }
}
```

### mnr_submitBitcoinBlock

### mnr_submitBitcoinBlockTransactions
### mnr_submitBitcoinBlockPartialMerkle