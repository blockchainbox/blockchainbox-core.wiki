## ElasticSearch

### Mapping

```
Indicis -> Databases
Tables -> Types

Rows -> Documents
Columns -> Fields
```

### Indicis
```
block, blockNumber -> blockInfo
block, blockHash -> blockInfo
transaction, transactionHash(tx) -> transactionInfo
transactionReceipt, transactionHash(tx) -> transactionReceiptInfo
*address, addressKey -- 這邊可能要記錄各種不同的狀態, address 的 transaction etc.
address, contractAddress -> 
contract, contractName
```

### Web3.js
```
blockInfo
transactionInfo
transactionReceiptInfo
```