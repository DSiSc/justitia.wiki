# Justitia
Justitia is constructed on high performance and flexibility which encapsulates changes in a variety of ways and new technology, which enabling pluggable modular design pattern.
# Justitia Consensus Algorithms
More recent consensus algorithms, whether HashGraph, Casper, Tendermint, or DPOS BFT all adopt long-established principles of Paxos and related consensus algorithms. Under these models it is possible to reach unambiguous finality under all network conditions so long as more than 2/3 of participants are honest. 

Obviously, we adopt DPOS BFT as our basic consensus algorithm. while in our consensus algorithm which is pluggable, you can make strategies based on different scenarios by configuration. Justitia consensus algorithms can be simply divided into three parts, which are participates, role and consensus. Participates delimiting the scope of consensus, role assigning roles for participates and consensus launching and reaching consensus.

Lest's test the justitia from functional perspective.

# Functional Testing
## Normal Scenarios Testing
In this scenario, you need just starting system and sending transactions by our scripts as [README.md](https://github.com/DSiSc/justitia/blob/master/README.md) described.
For example, you have four nodes which is A, B, C and D, so you can run justitia with the following command at the same time or with random order:

```
$ go run main.go
```
then you can send transactions and observe running statues by our browser.
## Abnormal Scenario Testing
In this scenario, we assume you system is running healthly. 