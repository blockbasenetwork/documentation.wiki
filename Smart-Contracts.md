BlockBase uses two different smart contracts for its consensus logic. One is the operations smart contract, and the other is the token contract.

# Operations Contract

## Actions

```cpp
[[eosio::action]] void startchain(eosio::name owner, std::string publicKey);
```
Service requester runs this action to be able to start a new chain. Only runs if there isn't any chain associated with the service requester accoutn name yet.

***


```cpp
[[eosio::action]] void configchain(eosio::name owner, blockbase::contractinfo infoJson, std::vector<blockbase::reservedseat> reservedSeats, uint32_t softwareVersion, eosio::binary_extension<blockbase::blockheaders>& startingBlock);
```
Service requester runs this action to configure the chain before it starts running. All the configurations are sent through a json object. It's also possible to start a chain from a backup by sending the latest block header from the backup.
***

```cpp
[[eosio::action]] void startcandtime(eosio::name owner);
```
Action that starts the chain candidature phase.
***

```cpp
[[eosio::action]] void secrettime(eosio::name owner);
```
Action that starts the chain secret sharing phase.
***

```cpp
[[eosio::action]] void startsendtime(eosio::name owner);
```
Action that starts the chain ip address sharing phase.
***

```cpp
[[eosio::action]] void startrectime(eosio::name owner);
```
Action that starts the chain ip check and connection phase.
***

```cpp
[[eosio::action]] void startprodtime(eosio::name owner);
```
Action that starts the chain production.
***

```cpp
[[eosio::action]] void addcandidate(eosio::name owner, eosio::name candidate, std::string & publicKey, checksum256 secretHash, uint8_t producerType, uint32_t softwareVersion);
```
Service providers run this action to add their candidature to become producers in the chain.
***

```cpp
[[eosio::action]] void addsecret(eosio::name owner, eosio::name producer, checksum256 secret);
```
Service providers run this action to reveal their secret during the secret sharing phase.
***

```cpp
[[eosio::action]] void rcandidate(eosio::name owner, eosio::name name);
```
Service providers run this action to remove their candidature from the chain.
***

```cpp
[[eosio::action]] void addencryptip(eosio::name owner, eosio::name name, std::vector<std::string> encryptedIps);
```
Service providers run this action to add their own ip encrypted with the different public keys of each producer that is supposed to connect to them. The different encryptions of their ip is added in the vector "encryptedIps".
***

```cpp
[[eosio::action]] void updatekey(eosio::name owner, eosio::name producer, std::string publicKey);
```
Service providers run this action when their public key needs to be updated with a new one.
***
```cpp
[[eosio::action]] void changecprod(eosio::name owner);
```
Service requester runs this action to change the current production and start a new round of block production. When the settlement time has been reached, this action will also perform all checks for the last settlement, including checking compliant producers, warnings that need to be given or changed, producers that need to be removed, payments that need to be made, etc.
***
```cpp
[[eosio::action]] void addblock(eosio::name owner, eosio::name producer, blockbase::blockheaders block);
```
Action for the current producer to add a new block header to the chain. This action doesn't confirm the block.
***
```cpp
[[eosio::action]] void removeblisted(eosio::name owner, eosio::name producer);
```
Service requester can use this action to remove accoutns from the chain blacklist.
***
```cpp
[[eosio::action]] void stopproducing(eosio::name owner, eosio::name producer);
```
Service requester can use this action to stop chain production.
***
```cpp
[[eosio::action]] void iamready(eosio::name owner, eosio::name producer);
```
Action used by service providers when chaining the chain to signal they are ready to start production in the chain.
***
```cpp
[[eosio::action]] void resetreward(eosio::name sidechain, eosio::name claimer);
```
Action that can only be used by the token contract to reset rewards after they have been claimed.
***
```cpp
[[eosio::action]] void verifyblock(eosio::name owner, eosio::name producer, std::string blockHash);
```
Action linked to the multi signature permission "verifyblock" that is used by the service providers in the network to confirm the latest block header added to the chain as valid.
***
```cpp
[[eosio::action]] void endservice(eosio::name owner);
```
Action that can be used by the service requester to delete all tables used by the chain and end the service.
***
```cpp
[[eosio::action]] void blacklistprod(eosio::name owner);
```
Action used to add a producer to the blacklist.
***
```cpp
[[eosio::action]] void reqhistval(eosio::name owner, eosio::name producer, std::string blockHash);
```
Service requester runs this action to add a history validation request. Producers that have been requested to validate their history must do it or else they will receive a warning.
***
```cpp
[[eosio::action]] void addblckbyte(eosio::name owner, eosio::name producer, std::string byteInHex, std::vector<char> packedTransaction);
```
A service provider that has been requested to validate their stored history uses this action to add the block byte linked to the request in order for other providers to validate that the given block byte is valid.
***
```cpp
[[eosio::action]] void addhistsig(eosio::name owner, eosio::name producer, eosio::name producerToValidade, std::string verifySignature, std::vector<char> packedTransaction);
```
Used by service providers to sign a valid history request answer.
***
```cpp
[[eosio::action]] void histvalidate(eosio::name owner, eosio::name producer, std::string blockHash);
```
When enough signatures have been collected, a service provider that has a history validation request will use this action to validate the stored history.
***
```cpp
[[eosio::action]] void addaccperm(eosio::name owner, eosio::name account, std::string publicKey, std::string permissions);
```
Service requester uses this action to add accounts and keys with permissions to run queries on the BlockBase database associated with the chain.
***
```cpp
[[eosio::action]] void remaccperm(eosio::name owner, eosio::name account);
```
Action used to remove account permissions.
***
```cpp
[[eosio::action]] void addversig(eosio::name owner, eosio::name account, std::string blockHash, std::string verifySignature, std::vector<char> packedTransaction);
```
Service providers use this action to sign the latest block header added to the chain as valid.
***
```cpp
[[eosio::action]] void exitrequest(eosio::name owner, eosio::name account);
```
Service providers can use this action to make a request to exit block production. After the request has been made it will take one full day before they will exit the chain during the following settlement.
***
```cpp
[[eosio::action]] void addreseats(eosio::name owner, std::vector<blockbase::reservedseat> seatsToAdd);
```
Service requesters can use this action to add reserved seats for producers in their chain.
***
```cpp
[[eosio::action]] void rreservseats(eosio::name owner, std::vector<eosio::name> seatsToRemove);
```
Service requesters can use this action to remove reserved seats for producers in their chain.
***
```cpp
[[eosio::action]] void alterconfig(eosio::name owner, blockbase::configchange infoChangeJson);
```
Service requesters can use this action to alter the chain configurations after the chain has started running. These changes will take effect after one full day has passed and the settlement period of the chain has been reached.

## Tables

These are the tables used by the operations contract:

_**Producers**_
```cpp
struct [[eosio::table]] producers {
    eosio::name key;
    std::string public_key;
    uint8_t producer_type;
    uint64_t work_duration_in_seconds;
    uint64_t sidechain_start_date_in_seconds;
    bool is_ready_to_produce;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("producers"), producers> producersIndex;
```
Table used to store the current producers working on the chain and related info.

***

_**Candidates**_
```cpp
struct [[eosio::table]] candidates {
    eosio::name key;
    std::string public_key;
    uint8_t producer_type;
    checksum256 secret_hash;
    checksum256 secret;
    uint64_t work_duration_in_seconds;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("candidates"), candidates> candidatesIndex;
```
Table used to store the current candidates wanting to join the chain.

***

_**Reserved Seats**_
```cpp
struct [[eosio::table]] reservedseat {
    eosio::name key;
    uint8_t producer_type;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("reservedseat"), reservedseat> reservedseatIndex;
```
Info for producers who have reserved seats in the chain production.

***

_**Block Headers**_
```cpp
struct [[eosio::table]] blockheaders {
    std::string producer;
    std::string block_hash;
    std::string previous_block_hash;
    uint64_t last_trx_sequence_number;
    uint64_t sequence_number;
    uint64_t timestamp;
    uint64_t transactions_count;
    std::string producer_signature;
    std::string merkletree_root_hash;
    bool is_verified;
    bool is_latest_block;
    uint64_t block_size_in_bytes;
    uint64_t primary_key() const { return sequence_number; }
};
typedef eosio::multi_index<eosio::name("blockheaders"), blockheaders> blockheadersIndex;
```
Stores the latest block headers of the producing chain.

***

_**Client**_
```cpp
struct [[eosio::table]] client {
    eosio::name key;
    std::string public_key;
    eosio::binary_extension<uint64_t> sidechain_creation_timestamp;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("client"), client> clientIndex;
```
Info on the account that created and owns the chain.

***

_**IP Addresses**_
```cpp
struct [[eosio::table]] ipaddress {
    eosio::name key;
    std::string public_key;
    std::vector<std::string> encrypted_ips;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("ipaddress"), ipaddress> ipsIndex;
```
Stores the encrypted ip addresses of the participating producers so peers can connect to other peers.

***
_**Contract State**_
```cpp
struct [[eosio::table]] contractst {
    eosio::name key;
    bool has_chain_started;
    bool is_configuration_phase;
    bool is_candidature_phase;
    bool is_secret_sending_phase;
    bool is_ip_sending_phase;
    bool is_ip_retrieving_phase;
    bool is_production_phase;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("contractst"), contractst> stateIndex;
```
Stores the current state of each phase of the chain.

***
_**Contract Information**_
```cpp
struct [[eosio::table]] contractinfo {
    eosio::name key;
    uint64_t max_payment_per_block_validator_producers;
    uint64_t max_payment_per_block_history_producers;
    uint64_t max_payment_per_block_full_producers;
    uint64_t min_payment_per_block_validator_producers;
    uint64_t min_payment_per_block_history_producers;
    uint64_t min_payment_per_block_full_producers;
    uint64_t min_candidature_stake;
    uint32_t number_of_validator_producers_required;
    uint32_t number_of_history_producers_required;
    uint32_t number_of_full_producers_required;
    uint32_t candidature_phase_duration_in_seconds;
    uint32_t secret_sending_phase_duration_in_seconds;
    uint32_t ip_sending_phase_duration_in_seconds;
    uint32_t ip_retrieval_phase_duration_in_seconds;
    uint32_t candidature_phase_end_date_in_seconds;
    uint32_t secret_sending_phase_end_date_in_seconds;
    uint32_t ip_sending_phase_end_date_in_seconds;
    uint32_t ip_retrieval_phase_end_date_in_seconds;
    uint32_t block_time_in_seconds;
    uint32_t num_blocks_between_settlements;
    uint64_t block_size_in_bytes;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("contractinfo"), contractinfo> infoIndex;
```
Stores all the configurations of the chain.

***
_**Configuration Change**_
```cpp
struct [[eosio::table]] configchange {
    eosio::name key;
    uint64_t max_payment_per_block_validator_producers;
    uint64_t max_payment_per_block_history_producers;
    uint64_t max_payment_per_block_full_producers;
    uint64_t min_payment_per_block_validator_producers;
    uint64_t min_payment_per_block_history_producers;
    uint64_t min_payment_per_block_full_producers;
    uint64_t min_candidature_stake;
    uint32_t number_of_validator_producers_required;
    uint32_t number_of_history_producers_required;
    uint32_t number_of_full_producers_required;
    uint32_t block_time_in_seconds;
    uint32_t num_blocks_between_settlements;
    uint64_t block_size_in_bytes;
    uint64_t config_changed_time_in_seconds;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("configchange"), configchange> configchgIndex;
```
When a configuration change is requested for a chain currently running, the changes will be stored in this table temporarily until enough time has passed to apply the changes.

***
_**BlackList**_
```cpp
struct [[eosio::table]] blacklist {
    eosio::name key;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("blacklist"), blacklist> blacklistIndex;
```
Accounts stored in this table won't be able to join the chain as producers.

***
_**Blocks Count**_
```cpp
struct [[eosio::table]] blockscount {
    eosio::name key;
    uint8_t num_blocks_failed;
    uint8_t num_blocks_produced;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("blockscount"), blockscount> blockscountIndex;

```
Stores the number of blocks a producer has produced and failed in the current running round.

***
_**Current Producer**_
```cpp
struct [[eosio::table]] currentprod {
    eosio::name key;
    eosio::name producer;
    uint64_t production_start_date_in_seconds;
    bool has_produced_block;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("currentprod"), currentprod> currentprodIndex;
```
Stores information on the producer who has the turn of producing a block.

***
_**Pending Rewards**_
```cpp
struct [[eosio::table]] pendingrewards {
    eosio::name key;
    uint64_t reward;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("rewards"), pendingrewards> rewardsIndex;
```
Stores the reward producers haven't claimed yet.

***
_**History Validation**_
```cpp
struct [[eosio::table]] histval {
    eosio::name key;
    std::string block_hash;
    std::vector<eosio::name> signed_producers;
    std::vector<std::string> verify_signatures;
    std::vector<char> packed_transaction;
    std::string block_byte_in_hex;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("histval"), histval> histvalIndex;
```
Auxiliary table to let producers check between themselves if producers who have pledged to keep the history of the chain stored are able to validate that it is being stored.

***
_**Accounts Permissions**_
```cpp
struct [[eosio::table]] accperm {
    eosio::name key;
    std::string public_key;
    std::string permissions;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("accperm"), accperm> accpermIndex;
```
Stores which accounts and keys have permissions of running transactions on the chain.

***
_**Verify Signatures**_
```cpp
struct [[eosio::table]] verifysig {
    eosio::name key;
    std::string block_hash;
    std::string verify_signature;
    std::vector<char> packed_transaction;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("verifysig"), verifysig> verifysigIndex;
```
Auxiliary table that stores producer signatures for the latest block.

***
_**Version**_
```cpp
struct [[eosio::table]] version {
    eosio::name key;
    uint32_t software_version;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("version"), version> versionIndex;
```
Stores the minimum software version needed by the nodes in order to be producers in this chain.

***
_**Warnings**_
```cpp
struct [[eosio::table]] warnings {
    uint64_t key;
    eosio::name producer;
    uint8_t warning_type;
    uint64_t warning_creation_date_in_seconds;
    uint64_t producer_exit_date_in_seconds;
    uint64_t primary_key() const { return key; }
    uint64_t by_exit_time() const { return producer_exit_date_in_seconds; }
};
typedef eosio::multi_index<eosio::name("warnings"), warnings, 
indexed_by<"byexittime"_n, const_mem_fun<warnings, uint64_t, &warnings::by_exit_time>>> warningsIndex;
```
Stores warnings for producers who have failed to produce blocks or validate their stored history.

***
_**Add Block Check**_
```cpp
struct [[eosio::table]] blockcheck {
    eosio::name key;
    std::string block_hash;
    uint64_t timestamp;
    uint64_t primary_key() const { return key.value; }
};
typedef eosio::multi_index<eosio::name("blockcheck"), blockcheck> blockcheckIndex;
```
Auxiliary table to check the time when the latest block was added.

***

# Token Contract