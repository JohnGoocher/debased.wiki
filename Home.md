# How to design and build a mutual distrust computing system.  
## Remove a central authority
>A central authority requires trust and creates a single point of failure.  

Some normally trivial functions become extremely complicated without a central authority.  
* **Account Creation**  
In a **traditional system**, a new user can attempt to create a login by sending the system a username and password. The reasons this process cannot exist in a mutual distrust system are twofold, the system can deny account creation and the system can leak your validating information to other sources.  
In a **mutual distrust system**, account creation is solved by using [**Elliptic Curve Signatures**](https://github.com/JohnGoocher/debased/wiki/Elliptic-Curve-Signatures). At a high level, this allows individuals to create valid accounts locally and prove to the others that they are the owners of their account without having to provide their password to others.
* **Time-Stamping**  
In a **traditional system**, the system time is dictated by the system clock of the host server. This process is already notoriously difficult in a distributed system.  
In a **mutual distrust system**, there are two possible solutions: have the system agree on a current time (used by ethereum and bitcoin) or remove the need for timestamps (used by debased).
## Institute majority rule  
## Homeostasis


# debased architecture
a decentralized database infrastructure, that removes the need for trust.
***
### Foundation
* [Mutual Distrust](https://github.com/JohnGoocher/debased/wiki/Mutual-Distrust)
* [Decentralized](https://github.com/JohnGoocher/debased/wiki/Decentralized)
* [Proof of Stake](https://github.com/JohnGoocher/debased/wiki/Proof-of-Stake)
* [Blockchain](https://github.com/JohnGoocher/debased/wiki/Blockchain)
* [Transactions](https://github.com/JohnGoocher/debased/wiki/Transactions)
* [Elliptic Curve Signatures](https://github.com/JohnGoocher/debased/wiki/Elliptic-Curve-Signatures)
### Special Sauce
* [Collateral](https://github.com/JohnGoocher/debased/wiki/Collateral)
* [Confidence](https://github.com/JohnGoocher/debased/wiki/Confidence)
* [Double Spending](https://github.com/JohnGoocher/debased/wiki/Double-Spending)
### Problems
* [Current Limitations](https://github.com/JohnGoocher/debased/wiki/Current-Limitations)
***