# Short Name

Carauction-network - A 'Hello World' example with Hyperledger Fabric Node SDK and IBM Blockchain Starter Plan

# Short Description

Learn how to use Hyperledger Fabric and invoke chaincode while storing results and data in the IBM Blockchain Starter Plan service.

# Offering Type

Blockchain

# Introduction

We have created a blockchain API is supports tracking coffee from farm to cup. In a real life example, this API can be invoked on significant events, such as when a customer is served a cup of coffee.  That cup of coffee and associated metadata could then be written to the blockchain, enabling a customer to query the blockchain to retrieve personalized data about their cup of coffee. 

# Author

Horea Porutiu

# Code

https://github.com/horeaporutiu/carauction-network

# Demo
https://www.youtube.com/watch?v=R16yLvs6Aeo

# Video
https://www.youtube.com/watch?v=3a8ElLxyQAc

# Overview

In this Code Pattern we will create a blockchain app that simulates a car auction network. In this pattern, the user will first enroll the admin user by connecting to the CA from the IBM Blockchain Starter Plan instance, and then register a user as well. After that, we will initiate the ledger, which will create a few members, and a sample car on the ledger. After that, we will make some offers for the cars, and the chaincode will check for two types of errors:

1) If the owner of the car bids on their own item
2) If the bidder has enough money in their account to make the bid

If both checks are passed, an offer is recorded on the ledger. Once the auction closes, we call the `closeBidding` transaction. That will give the car to the highest bidder, and transfer funds from the buyer to the seller. The buyer will gain ownership of the car.

To ensure that our auction has worked correctly, we can query the ledger at the end to ensure that the car has the correct owner, and that the seller has been credited the correct amount in their account.

Lastly, we will check the logs of the peers on the IBM Blockchain Starter Plan, and also view the details of the blocks to see how transactions are recorded.

When the reader has completed this Code Pattern, they will understand how to:

* Interact with IBM Blockchain Starter Plan
* Build a blockchain back-end using Hyperledger Fabric Node SDK
* Inspect and read logs from applications connected to IBM Blockchain Starter Plan

## Flow
1. User downloads IBM Blockchain Starter Plan connection profile, and adds url/secret for Certificate 
Authority
2. User enrolls admin, and registers a user
3. User installs and instantiaties carauction chaincode on the peer
4. User invokes chaincode
5. Ledger is updated, and blocks are added to the channel

## Included components
* [IBM Blockchain Starter Plan](https://console.bluemix.net/catalog/services/blockchain): Use the IBM Blockchain Platform to simplify the developmental, governmental, and operational aspects of creating a blockchain solution.

## Featured technologies
* [IBM Blockchain](https://www.ibm.com/blockchain): Blockchain is a shared, immutable ledger for recording the history of transactions.
* [Cloud](https://www.ibm.com/developerworks/learn/cloud/): Accessing computer and information technology resources through the Internet.

# Blog

https://medium.com/@horeaporutiu/hello-world-with-hyperledger-fabric-node-sdk-ibm-blockchain-starter-plan-310cb0ab51ca

# Links

* [IBM Blockchain](https://www.ibm.com/blockchain) - The homepage to learn about blockchain technology.
* [Blockchain Code Patterns](https://developer.ibm.com/code/technologies/blockchain/) - Other code patterns featuring blockchain technologies.