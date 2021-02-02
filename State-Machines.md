The source code for each of the state machines responsible for keeping a BlockBase node running can be found in the BlockBase.Runtime project, inside the Requester/StateMachine and Provider/StateMachine folders.

## Requester State Machines

### Peer Connection State Machine

This state machine controls are the connections to the peers in the network, sending ping messages to the connected peers, detecting failed and dead connections and recovering them when possible.

### Sidechain Maintainer State Machine

This state machine controls all the non-production phases of the sidechain, checking when it's time to open a candidature and go through all the relevant phases in order to get new providers into production. It also controls the multisig authorizations used in the consensus.

### Sidechain Production State Machine

This state machine controls the production of the sidechain, checking when it's time to change rounds and update relevant authorizations.

## Provider State Machines