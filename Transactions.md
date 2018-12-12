All communication between nodes on the debased system are transactions.  

When a transaction is sent on the debased system, it is converted to JSON and sent in a wrapper that is also in JSON.  
JSONWrapper{PublicKey, R, S, TransactionType, TransactionJSON}  
*PublicKey, R, and S are discussed on the elliptic curve page*

The use of wrappers allows messages to be quickly verified by the receiver. The entire message can have all the guarantees of ECDSA before having to build the transaction from JSON.  

The transaction types used on the debased system:  
* Transfer{ToAcctID, Ammount, FromAcctID}  
* TableCreation{TableID, Fields, Types, PermissionByTable, PermissionByAcct, FromAcctID}  
* Write{TableID, Cells, Data, FromAcctID}  
* Edit{TableID, Cells, NewDataByCell, FromAcctID}  
* Delete{TableID, Cells, FromAcctID}  
* ChangePermissions{TableID, PermissionByTable, PermissionByAcct, FromAcctID}  
* BlockGenerationBid{BidPrice, Stake, BlockNumber, EstGenTime, FromAcctID}
* GeneratedBlock{BlockHeight, CreatedBlock, UpdatedMD}
* Bet{Stake, Position, Confidence, Round, BlockHash, FromAcctID}