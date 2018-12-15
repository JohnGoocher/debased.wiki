Account nonce (used in Ethereum): a transaction counter in each account. This prevents replay attacks where a transaction sending eg. 20 coins from A to B can be replayed by B over and over to continually drain A's balance.  
This also forces transactions from the same account to be processed in order. This solves the issue of double spending and allows users to be confident their accounts will be in the state they intent before a transaction goes through, even if the system has not processed all of them yet.  

The issue with forcing every transaction from an account to be processed in order arises when a transaction becomes "stuck". This can happen when a transactions maximum cost allowed it too high, it will never be added to a block. This effectively freezes the account.

To combat this, an account can create a transaction with the same nonce of the stuck transaction. This provides the system an alternative transaction to use, allowing the account to become unfrozen.

Problem: Requires extra record keeping when using the liquid, illiquid balance tracking proposed earlier. The illiquid balance is taken (on the local node) from the liquid balance when a transaction is received. In order to support both systems, a log would need to be kept of the stake/transaction the illiquid balance refers too.