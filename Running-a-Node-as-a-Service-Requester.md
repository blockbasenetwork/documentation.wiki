Running a node as a SR allows you to store your data on the BlockBase Network. To do this, you have to follow the steps below.

## Step #1 - Configuring the sidechain
Before you can request the network for a new sidechain, you have to configure the parameters of the sidechain. If your node is running, you have to stop it by pressing `Ctrl+c`. After you've stopped the node, navigate back to the appsettings file on BlockBase.Node/appsettings.json . There, you need to edit the following section:

```js
{
  "RequesterConfigurations": {
  "DatabaseSecurityConfigurations": { // This section will be explained further ahead
      "Use": false,
      "FilePassword": "",
      "EncryptionMasterKey": "",
      "EncryptionPassword": ""
    },
    "SidechainPhasesTimesConfigurations": { // Leave this section as is. Each one of these phases is crucial for the bootstrap of a sidechain network, and each should be at least one minute long.
      "CandidaturePhaseDurationInSeconds": 60,
      "SecretSendingPhaseDurationInSeconds": 60,
      "IpSendingPhaseDurationInSeconds": 60,
      "IpRetrievalPhaseDurationInSeconds": 60
    },
    "ValidatorNodes": {
      "RequiredNumber": 0, // The required number of validator nodes
      "MaxPaymentPerBlock": 0, // The payment in BBT each validator node will receive when he produces a block filled to the max with transactions
      "MinPaymentPerBlock": 0 // The payment in BBT each validator node will receive when he produces a block that has no transactions
    },
    "HistoryNodes": {
      "RequiredNumber": 0, // The required number of history nodes
      "MaxPaymentPerBlock": 0, // The payment in BBT each history node will receive when he produces a block filled to the max with transactions
      "MinPaymentPerBlock": 0 // The payment in BBT each history node will receive when he produces a block that has no transactions
    },
    "FullNodes": {
      "RequiredNumber": 0, // The required number of full nodes
      "MaxPaymentPerBlock": 0, // The payment in BBT each full node will receive when he produces a block filled to the max with transactions
      "MinPaymentPerBlock": 0 // The payment in BBT each full node will receive when he produces a block that has no transactions
    },
    "MinimumProducerStake": 0, // The minimum stake each node has to provide as collateral to apply to participation
    "BlockTimeInSeconds": 60, // The time in seconds between the production of each block
    "MaxBlockSizeInBytes": 1000000, // The maximum size of a block in bytes
    "ReservedProducerSeats": ["producer1eosaccount", "producer2eosaccount"] // A list of EOS accounts you want to pre-select as service providers for your network
  }
}
```

### Understanding the costs
The way you configure your sidechain request is very important. You need to understand the costs involved for you and for the service providers. If the sidechain you request demands too much from a SP and you pay too little, no SP you will want to participate in your sidechain. Inversely, if you pay too much to a SP and demand too little from him, you will be squandering resources. To get an idea of how much your sidechain will cost, [visit our sidechain costs calculator](https://blockbase.network/costs-calculator).

### Choosing the right network
The number of nodes you want for your sidechain depends on the security you need and how much you're willing to spend. As you can see in the configuration, there are three types of providers: *Validator Nodes*, *History Nodes*, and *Full Nodes*. Validator nodes **do not** need to store the whole sidechain on their side. They just help in block production. History Nodes **have to** store the whole sidechain on their side, and are checked on every settlement. Full nodes have to store the sidechain and the resulting databases from executing all operations on the sidechains. _*Full nodes are not yet fully implemented*_.

### Adding reserved seats
In some cases, it may make sense to have a preselected list of accounts that will have a reserved spot for them on the network you're requesting. This is especially useful if you want your network to be partially or fully produced by nodes you manage. To add reserved seats, add the corresponding EOS accounts to the list of `ReservedProducerSeats`. A producer that has a reserved seat may participate as a validator, history, or full node. If more producers apply than the `RequiredNumber` for that type of producer, the ones who register first will get the position and the remaining ones will be left out.

## Step #2 - Configuring the data security
BlockBase has an encryption layer built in that allows you to encrypt all your data before it is sent to the providers. You can configure the security on the appsettings file. Before you do that though, you have to consider the implications of doing so.

Storing all your encryption passwords on your appsettings file poses a security problem. Furthermore, the owner of the data may not be the requester of the sidechain, and may want to keep the encryption passwords on his side. For that reason, you may choose to leave this section unconfigured. If you choose to do so, you have to consider the following consequences:
1. That security configuration will need to be provided further ahead when you *"Set the Secret"* and that information will be stored only in memory.

2. The owner of the data will have to safely store the security configuration on another medium. **If the configuration is lost all access to all encrypted data will be lost**!

3. If the node or the machine its running on crash for some reason, when you restart the node you will have to go through the *"Set the Secret"* step again and provide the configuration information again.

4. If you choose to leave the data security on your appsettings file, when the node is restarted it can automatically *"Start the sidechain maintenance"* step because it has all the data it needs.

If you wish to keep the data security configuration on your appsettings file here BlockBase.Node/appsettings.json, find the section below and edit it.

```js
{
  "DatabaseSecurityConfigurations": {
      "Use": false, // Indicates if the security configurations here should be used or ignored
      "FilePassword": "", // Encrypts the contents of the file where the keys are going to get stored
      "EncryptionMasterKey": "", // A master key for generation of all encryption keys of all databases - you can generate one yourself with the GenerateMasterKey service
      "EncryptionPassword": "" // A initial passphrase to generate the master IV
    }
}
```

The `encryptionMasterKey` has to be encoded in a zbase32 format. We use this format mainly for readability. The key should be generated through a random process though, and we provide a service for that. To generate a masterkey, follow these steps:

**Start the node** (If it's not running)
1. Navigate to the folder node/BlockBase.Node

2. Open a terminal there and run the command `dotnet run --urls=http://localhost:5000` (this is just an example url, change it accordingly to your needs. For example, if you want to access it from outside the machine, you should use `dotnet run --urls=http://*:5000`)

**Generating a master key**
1. On the upper right side of the swagger page choose the "Service Requester" API from the list of available APIs.

2. Click on `/api/Requester/GenerateMasterKey` then on `Try it out` and then on `Execute`.

Inspect the response message.

```js
{
  "succeeded": true,
  "exception": null,
  "response": "<your master key should be here>",
  "responseMessage": "Master key successfully created. Master Key = <your master key should be here>"
}
```
3. Copy the master key and paste it on the value of the `encryptionMasterKey` on the `securityConfigurations` of the BlockBase.Node/appsettings.json file.


## Step #3 - Requesting the sidechain
After you've configured your sidechain, you can request it to the network. This will make your sidechain configuration public to all the providers on the network. To do that, follow these steps:

**Start the node** (If it's not running)
1. Navigate to the folder node/BlockBase.Node

2. Open a terminal there and run the command `dotnet run --urls=http://localhost:5000` (this is just an example url, change it accordingly to your needs. For example, if you want to access it from outside the machine, you should use `dotnet run --urls=http://*:5000`)

**Requesting the sidechain**
1. Open a browser and navigate to the link you set as parameter for urls.

2. On the upper right side of the swagger page choose the "Service Requester" API from the list of available APIs.

3. Click on `/api/Requester/RequestNewSidechain` then on `Try it out` and then on `Execute`.

## Step #4 - Starting the sidechain maintenance
After you've announced your sidechain request, now you have to participate on the maintenance of the sidechain. Your node is responsible for keeping up with the providers, for sending them transactions with the data you will want to store, and for moving forward with the lifecycle of the sidechain.

Starting the maintenance of the sidechain is a fundamental step for your network to work. If for some reason your node crashes, after restarting the node you **have to start the maintenance of the sidechain again unless you configured your data security on the appsettings file as described on the section _Configuring the data security_**.

### Start the sidechain maintenance with the security on the appsettings file
1. Open a browser and navigate to the link you set as parameter for urls.

2. On the upper right side of the swagger page choose the "Service Requester" API from the list of available APIs.

3. Click on `/api/Requester/SetSecret` then on `Try it out` and then `Execute`

4. Click on `/api/Requester/RunSidechainMaintenance` then on `Try it out` and then `Execute`

### Start the sidechain maintenance without the security on the appsettings file
If you didn't store your data security configuration on the BlockBase.Node/appsettings.json file, you will have to pass that configuration on the body of the request.

Unfortunately, for technical reasons you won't be able to do this through swagger so you will have to use an alternative method. We recommend you to use [Postman](https://www.postman.com/) for that. Follow these steps:
1. Download Postman.

2. Prepare a Post request to _`your_api_endpoint`_`/api/Requester/SetSecret/`
   
3. Copy the json content below and fill the parameters accordingly, and paste it on the body of the request. **Remember that these configurations won't be stored by the node and will have to be provided everytime the node is started. Store them safely or all your encrypted data won't be recoverable!**

```js
{
  {
  "FilePassword": "", // Encrypts the contents of the file where the keys are going to get stored
  "EncryptionMasterKey": "", // A master key for generation of all encryption keys of all databases - you can generate one yourself with the GenerateMasterKey service
   "EncryptionPassword": "" // A initial passphrase to generate the master IV
  }
```

4. Click `Send`.

5. Back on the swagger interface click on `/api/Requester/RunSidechainMaintenance` then on `Try it out` and then `Execute`

## Your node is configured and running
Your node is up and running, your sidechain has been requested to the network, and the maintenance of the sidechain is running too. Visit our [Network Explorer](https://blockbase.network/Tracker) and find your sidechain request there. Sometimes it takes a while to appear there.