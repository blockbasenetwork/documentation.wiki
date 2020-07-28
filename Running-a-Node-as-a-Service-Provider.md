Running a node as a SP allows you to produce sidechains for SRs in exchange for BBT. Running the node as a SP is easier than as a SR. There are less steps involved. A SP has to worry mostly about the infrastructure, and about the costs/benefits of participating on building a sidechain that has been requested.

## Sidechain participation dynamics

There are two main ways to apply to participate on producing sidechains. The first one is manual and the second one is automatic. With the manual way you can identify a sidechain that you want to participate on, read all its requirements, and decide if you want to apply or not. With the automatic way you can configure your node to be on the lookout for sidechain requests that fulfill your participation requirements. Both ways are explained further below.

### Participating on a sidechain means you have responsabilities
A sidechain request has information about the stake in BBT it requires from the providers in order to participate. This stake is a pledge in BBT as collateral that will be lost if the provider doesn't do his job right. A provider may stake more BBT than the required amount on the sidechain request. The main reason to do this is explained right below.

### Applying to participate on a sidechain doesn't mean your node will be selected
A sidechain that has been requested has a specified number of validator, history, and full nodes requested. If the number of nodes that apply to a certain position is higher than the number of requested nodes, some nodes will be left out. This process is done through a random elimination process that favors providers with the larger stake on the sidechain. The providers who are left out remain on a list of backup nodes that will start producing if one of the selected nodes leaves the network or is kicked out.

## Manually applying to participate on a sidechain
To participate on a sidechain manually the first thing you need to do is to find a sidechain that has been requested and is currently in a candidature phase. That means it is currently accepting providers to join. To participate on a sidechain manually, follow these steps:

**Start the node** (If it's not running)
1. Navigate to the folder node/BlockBase.Node

2. Open a terminal there and run the command `dotnet run --urls=http://localhost:5000` (this is just an example url, change it accordingly to your needs. For example, if you want to access it from outside the machine, you should use `dotnet run --urls=http://*:5000`)

**Find a sidechain**
Go to our [Network Tracker](https://www.blockbase.network/Tracker) online and find a sidechain that is in a candidature phase and take note of the sidechain account name.

**Apply to participate**
1. Open a browser and navigate to the link you set as parameter for urls.

2. On the upper right side of the swagger page choose the "Service Provider" API from the list of available APIs.

3. Click on `/api/Producer/RequestToProduceSidechain` then on `Try it out`.

4. Fill the fields

	4.1. `chainName`: the name of the sidechain
	4.2. `producerType`: the type of provider your node is going to be. *ProducerType may assume one of three numbers: 1, 2 and 3, which states the level of the producer. 1 is only a node that validates blocks and doesn't build the sidechain, 2 is a node that also builds the sidechain, and 3 is a node that builds the sidechain and executes the operations on a local database.*
	4.3. `stake`: the amount of stake in BBT you want to put as collateral
  
5. Click `Execute`.

## Automatically applying to participate on sidechains
If you want to fire and forget your node you can configure it to automatically apply to sidechains that fulfill your participation requirements. To do that, you need to edit the BlockBase.Node/appsettings.json file and edit the configuration below.

**Note: if you change the configurations you will need to restart the node.**

By setting any of the `IsActive` active properties to `true`, when the node starts it will automatically try to find sidechains that meet your requirements.

```js
{
  "AutomaticProduction": {
    "ValidatorNode": {
      "IsActive": false, // Determines if the automatic production as a validator node is active
      "MinBBTPerEmptyBlock": 0, // The minimum amount of BBT required per block to participate on the sidechain
      "MaxStakeToMonthlyIncomeRatio": 0, // The maximum acceptable ratio of BBT to `stake` to `average monthly income` to receive in BBT
    },
    "HistoryNode": {
      "IsActive": false, // Determines if the automatic production as a history node is active
      "MinBBTPerEmptyBlock": 0, // The minimum amount of BBT required per block to participate on the sidechain
      "MinBBTPerMBRatio": 0, // The minimum amount of BBT required per MB of data added to the block body
      "MaxStakeToMonthlyIncomeRatio": 0, // The maximum acceptable ratio of BBT to `stake` to `average monthly income` to receive in BBT
      "MaxSidechainGrowthPerMonthInMB":0 // The maximum amount in MB a sidechain may grow per month
    },
    
    "FullNode": {
      "IsActive": false, // Determines if the automatic production as a full node is active
      "MinBBTPerEmptyBlock": 0, // The minimum amount of BBT required per block to participate on the sidechain
      "MinBBTPerMBRatio": 0, // The minimum amount of BBT required per MB of data added to the block body
      "MaxStakeToMonthlyIncomeRatio": 0, // The maximum acceptable ratio of BBT to `stake` to `average monthly income` to receive in BBT
      "MaxSidechainGrowthPerMonthInMB":0 // The maximum amount in MB a sidechain may grow per month
    },
    "MaxNumberOfSidechains":0, // The maximum number of sidechains the node will work on simultaneously
    "MaxGrowthPerMonthInMB":0 // The maximum growth in MB per month that all sidechains may contribute to
  }
}
```