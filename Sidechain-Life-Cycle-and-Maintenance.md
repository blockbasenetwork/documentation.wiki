A sidechain has a specific life cycle that has to be maintained by the requester node. From the configuration phase to the production phase, each one of these phases is important for a BlockBase sidechain. It's the responsibility of the requester node to move the sidechain from one phase to the next. He can't skip phases though, because those are locked inside the smart contract, and each has a calculated duration that is also enforced by the smart contract. The requester only needs to send a transaction, after each phase has ended, informing the smart contract to move to the next phase. This type of design is necessary because of the deprecation of deferred transactions on EOSIO software.

## Sidechain phases

### Configuration phase
This is the initial phase of a sidechain when a requester node requests a sidechain to the network. The node sends a sidechain request, and with it the sidechain configuration, that specifies the number and types of nodes required for the sidechain (validator, history, or full nodes), the size of blocks, the time between each block, the minimum stake required from a producer for it to participate, and the list of reserved accounts as producers.

### Candidature phase
This is the phase immediately next to the configuration. During this phase, nodes join the sidechain as candidates. At this stage they aren't yet producers on the sidechain, but are applying to be producers. The requester node can only move to the next phase when the candidature phase has received at least 70% of the requested providers as candidates. Until then, the candidates have to wait in the candidature phase.

### Node selection phase
After there are enough candidates the node selection phase starts. This selection benefits nodes that have reserved seats and nodes that have higher stakes. All candidate accounts that match reserved accounts are automatically selected. From the remaining seats, the remaining candidates will be selected through a random process that benefits the ones who have the highest stake. If there are enough seats for all candidates all of them join as producers.

### IP encryption and sharing phase
During this phase, the nodes there were selected for production will encrypt their IPs with the public keys of a subset of the network, and send those encrypted IPs to the smart contract. We do it this way so as to protect the nodes in the network from exposing their IPs to the internet. 
### IP retrieval and peer-to-peer communication phase: During this phase, the nodes retrieve other nodes IPs and decrypt them with their private key and connect to those nodes.

### Block production phase
This is the final phase of the sidechain, where the production starts and is maintained. During this phase all nodes enter into production mode, and the requester chooses the next node to produce in a round-robin fashion, enforced by the smart contract. If at this stage the sidechain still has available seats, it will then open again the candidature phase, while maintaining the production phase on. So other candidates may join the producing network. If for some reason the number of providers falls because they start leaving the network, when it reaches less than 40% of the requested providers the sidechain production phase pauses until there are enough candidates again.

## Maintenance of a sidechain
### Starting a sidechain
### Pausing a sidechain
### Ending a sidechain