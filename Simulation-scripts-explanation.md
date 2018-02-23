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

The script was created to go from one to another stage.

The simplest command could be run using the script is:

`python start_ico_stage.py -d 120 -t private_offer`

However, it takes much more arguments:
* `-a` - ICO controller address. Optional. By default takes the address from `deploy_info.csv`.
* `-t` - ICO stage. What stage ICO to start. There are 3 options: private_offer, presale, crowdsale.
* `-s` - ICO start date in Unix time. Optional. Default: now + 5 seconds.
* `-d` - ICO duration in seconds. 
* `-p` - http web3 provider. Optional. Default: http://127.0.0.1:8545
* `-r` - ICO exchange rate ETH to Token

The response of the script shows an address of the newly created ICO part and used gas.
Respose
```
private_offer address: 0xCd556eE97FA26B6f64882B1f9b7ce4AAF0F793c5
Gas used: 700180
```
Script additionaly writes a raw to `deploy_info.csv` file with an ICO stage and address.

## User simulation

The script sends ETH to currently active ICO stage. It takes the stage's address from the `deploy_info.csv` file.

Running command looks like this:

`python run_user_simulation.py`

The console response shows a stage's name and address, stage's start date, current time, stage's end time, and wallet escrow address ETH founds go to. Then there is transactions's information written.

Response looks like this:
```
Simulate private_offer with address: 0x5cdE4D31775265c6705FD56e148C6c050263cac4
Start time: 1518530783
Current time: 1518530784
End time: 1518530903
Wallet: 0xa19C02CE9b61BCC9EC0C63928b16b1DbD5aD558a
0x746a3FF841C11899160D1B9F9fb6237dB952730E sends 87 ETH
0x86932Eee561977964689625BD10E62643f6Cfc57 sends 76 ETH
...
0x65EC1F72233D159912153B769B830eb97F0155C8 sends 37 ETH
0x4c58BeD70766a6ABE9A76390dDc1890cd88BEec5 sends 49 ETH
```
During the simulation script counts how many tokens ought to be on each account balance, and writes those balances to SqLite3 DB at `account_data.db` file. This information will be used in validation script.

## Validation script

The script checks actual token accounts balances to be equal expected ones. It could be run after any ICO's stage and any user simulation.

Run validation script.

`python validate_balances.py`

Response

`Finished`

It means that everything is fine.

In case of wrong balance of any account the script prints out the account address, expected and actual values for a manual check.

# Using scripts with private network

Using testrpc do not provide such abilities as testing transaction including into the real block with delay, managing private keys, and do not show possible errors could be found using a real Ethereum's node and EVM.
So, to provide such test abilities docker image with running private network was offered.
It provides that advantages over the Ethereum's Rinkeby test network:
1. It doesn't need to ask any ETH for testing from Rinkeby miners, that could be long and annoying because we simulate a big number of users buying a lot of ETH. Any number of accounts with ETH could be initialized in genesis block in case of using a private network.
2. No synchronization time with Rinkeby is needed, that is long and power costly process.
3. Faster transaction confirmation because of no other users are trying to send transaction in our network.

## Runing simulation scripts with private network

First, it is needed to start private network with docker.
Enter the `simulation` folder and run the script.
```
cd simulation
docker-compose -f privatenet-docker-compose.yml up
```

The script builds docker image with Ethereum's private network and runs it.
It also starts mining.
Be ready for it. Also, the first block could be found with some big delay about several minutes.

Running simulation scripts for the private network should be done from the inside the docker container.
So, open the second terminal, enter the `simulation` folder and run the script.
```
docker-compose -f privatenet-docker-compose.yml exec eth_net bash
```

Now you have console inside the docker container.
Enter the simulation folder again.

Now you are able to run any simulation script as it was described above.