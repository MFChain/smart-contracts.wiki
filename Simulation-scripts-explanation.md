# Simulation scripts

The main goal of this script is providing stage by stage ico testing for integration with ico dashboard.

Let's go over all the steps.

## Ethereum test node for testrpc

Ganache testrpc was chosen for the simulation proposals.

It provides instant transaction confirmation without mining.
Also, it is a part of the truffle development suit.
For our environment docker-compose file has been prepared for fast and easily deployment of the testrpc. 
It could be found [here](https://github.com/MFChain/smart-contracts/blob/master/simulation/docker-compose.yml). 

To start testrpc you need to have docker and docker-compose installed on your machine.
Enter simulation folder and run simple command.

```docker-compose up```

## Deploy scripts

The script deploys [smart-contracts](https://github.com/MFChain/smart-contracts/wiki/MFChain-smart-contracts-for-the-ICO-and-Holder) to the testrpc with single command.

`python deploy_contracts.py`

After that, it shows contract addresses and gas was spent for each contract deploying.
```
Holder contract address: 0xd605D5EC1A7413ad209ef6CdCC694b7F5c4ebfC3
 Holder contract gas spent: 1117885
Controller contract address: 0x9E2462a445E9717c8F46610426F8919086831Bdf
 Controller contract gas spent: 3559476
Token contract address: 0x00ab8f9f865390e56ca94b62ca699747a19cf7a6
```
Moreover, it saves contracts addresses to the `deploy_info.csv` file. It is used in others script.

## Start ICO stage script

There are three possible ICO's stages:
1. Private sale ICO.
2. Presale ICO.
3. Crowdsale ICO.

To go through one to another the script was created for.

To be continued...