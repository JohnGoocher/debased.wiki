Welcome to the hottest data structure. So shiny.  
***
Blockchain is a reversed linked list where each block has the hash of the previous block. This not only links a block to the one before it, but to every older block, this is because the hash of a block is generated including not only the transactions in the block, but also the hash of the previous block. Therefor each hash has roots (and bits) linking it to every older block all the way back to the origin block.  

Blockchain guarantees that older blocks are impossible to edit or delete. If one bit in any previous block changes, every newer block would have to be updated, otherwise the chain would be broken. If the chain would be broken, the update is not allowed.  

This guarantees all transactions on debased are indestructible and immutable.