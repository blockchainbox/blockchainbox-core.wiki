### Tech stack
- Node.js(Client, Server)
- AWS SQS(MOM)
- AWS RDS(RDBS)
- Ethereum(Blockchain)

### Contract Handler
- Functions/Methods
- Events
- Parameters

### Contract deploy flow
1. Client 發送 Source code 到 Server 
2. Server compile 之後存入 RDBS
3. 發送 Message 至 AWS SQS (Contract Queue)
4. 解析 AWS SQS (Contract Queue) 的資料，將 Contract deploy 到 Ethereum 內
5. 等待 Contract 部署完成，發送 Contract Info 至指定的 Webhook

### Transaction processing flow
1. Client 發送訊息到 Server 端
2. Server 將 Client 資料存入 RDBS 內
3. Server 將 RDBS 資料包裝成 Message 發送到 AWS SQS (Transaction Queue) 等待寫入 Ethereum
4. 解析 AWS SQS (Transaction Queue) 的資料，並更新 RDBS 內的狀態
5. 將 Transaction 發送到 Ethereum 等待 Miner 驗證
6. 發送 Message 到 AWS SQS (Transaction Receipt Queue) 等待驗證完成的結果
7. 解析 AWS SQS (Transaction Receipt Queue) 的資料，等 Ethereum 完成驗證發出 Transaction Info
8. 監聽 transactionHash 並發送 Transaction Info 到指定的 Webhook 
9. 透過 transactionHash 去鏈上搜尋是否有發生 Event，並且將資料送至 AWS SQS (Event Queue) 等待查詢鏈上發射的 Event
10. 解析 AWS SQS (Event Queue) 的資料，存入 RDBS
11. 將鏈上發生的 Event 發送到指定的 Webhook

### Scheudler
- 定期去監聽 missing 的 transaction 並且判斷狀態是否重新發送至 Ethereum