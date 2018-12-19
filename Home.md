# How to design and build a [**mutual distrust**](https://github.com/JohnGoocher/debased/wiki/Mutual-Distrust) computing system.  
## Remove the Central Authority
>A central authority requires trust and creates a single point of failure.  

Some normally trivial functions become extremely complicated in a [**decentralized**](https://github.com/JohnGoocher/debased/wiki/Decentralized) system.  
* **Account Creation**  
In a **traditional system**, a new user can attempt to create a login by sending the system a username and password. The reasons this process cannot exist in a mutual distrust system are twofold, the system can deny account creation and the system can leak your validating information to other sources.  
In a **mutual distrust system**, account creation is solved by using [**elliptic curve signatures**](https://github.com/JohnGoocher/debased/wiki/Elliptic-Curve-Signatures). At a high level, this allows individuals to create valid accounts locally and prove to the others that they are the owners of their account without having to provide their password to others.
* **Time-Stamping**  
In a **traditional system**, the system time is dictated by the system clock of the host server. This process is already notoriously difficult in a distributed system.  
In a **mutual distrust system**, there are two possible solutions: have the system agree on a current time (used by ethereum and bitcoin) or remove the need for timestamps (used by debased).
* **Updating the System State**  
In a **traditional system**, the host/owner can change any information and rules in the system by directly modifying the system.  
In a **mutual distrust system**, every change must be agreed upon by the users. This is discussed in the next section "Institute Majority Rule".
## Institute Majority Rule  
Motivating example: [byzantine generals problem](https://medium.com/all-things-ledger/the-byzantine-generals-problem-168553f31480 "Medium article")  (the decentralized system equivalent of the dinning philosophers in resource allocation). [Implications](https://en.wikipedia.org/wiki/Byzantine_fault_tolerance "Wikipedia").  
  
In gist, byzantine fault tolerance is the percentage of agents that can be "bad actors" before a decentralized system is compromised. Majority rule enables the maximum byzantine fault tolerance of 50%  
  
Currently, there are two widely trusted methods to accomplish consensus
* **Proof of Work**  
A proof of work is a piece of data which is difficult (costly, time-consuming) to produce but easy for others to verify and which satisfies certain requirements. Producing a proof of work can be a random process with low probability so that a lot of trial and error is required on average before a valid proof of work is generated<sup>[1](https://en.bitcoin.it/wiki/Proof_of_work "Bitcoin wiki")</sup>.
* **Proof of Stake**  
An agent is chosen to publish a piece of data. There are a variety of implementations for the agent choosing process. The published data must then be verified by the system as whole through a voting process. A more in-depth explanation is available for [proof of stake](https://github.com/JohnGoocher/debased/wiki/Proof-of-Stake).
## Homeostasis  
> The tendency toward a relatively stable equilibrium between interdependent elements  

In order to enable homeostasis, agents engaging in good behavior need to be rewarded and agents engaging in bad behavior need to be punished.  
* **Promoting Good Behavior**  
Pay agents for their contributions to the system.
* **Deterring Bad Behavior**  
Make it costly.  
Currently, the most widely used deterrent for bad behavior hinges upon making believable (hard/costly to identify) bad behavior computationally difficult to produce.  
I argue that this implementation can fail based on the composition of external systems. For instance, distributed denial of service attack prevention relies upon this deterrent method. Yet, DDoS attacks still occur because the sheer value of hamstringing a system can be astronomically high in both corporate and tradition warfare. My proposed solution to this is the [collateral](https://github.com/JohnGoocher/debased/wiki/Collateral) system.
* **Updates**  
The final component of homeostasis is adaptability.  
**Small updates** can be rolled out in "soft-forks" which are updated versions that are still compatible with the older version, but what happens when a fundamental component of the system need to be revised?  
**Large updates** can be implemented by creating a new version that operates separately from the old system or by holding a vote. If the vote passes, the entire system protocol is updated and if an agent attempts to uses the previous system rules they are considered "bad actors" and reprimanded.
***
## The debased system architecture
a decentralized database infrastructure, that removes the need for trust.
  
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