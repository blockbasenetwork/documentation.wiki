BlockBase uses two different smart contracts for its consensus logic. One is the operations smart contract, and the other is the token contract.

# Operations Contract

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

# Token Contract