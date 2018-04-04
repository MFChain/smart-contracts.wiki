# MFChain smart contracts
MFChain contracts are:

* ICO_controller
* ICO_crowdsale
* Holder
* [Token](https://github.com/MFChain/smart-contracts/wiki/ERC223-realization)

# ICO_controller
Aims of the contract are:
1. Add/remove accounts from the whitelist. (only whitelisted accounts are able to buy tokens).
2. Add reward for devs
3. Count amount of account's spent eth for ICOs.
4. Refund user's ether in case ICOs haven't reached softcup.
5. Release Devs and Marketing tokens on a random date.
6. Create ICO contracts with custom parameters.

# ICO_crowdsale
It is standard ICO contract with some additional features.
1. Check at ICO_controller contract, if an account that is going to buy token is whitelisted.
2. Ability to burn some tokens.

# Holder
It is multiowned contract that holds 50% of reached during ICOs ether. It releases funds only if all(or some of) ownders confirm release.

# Smart-contracts flow
1. The Holder and ICO_controller contracts are deployed.(ICO_controller creates token contract inside).
2. ICO_controller generates random dates for dev and marketing tokens release.
3. Devs reward could be added after ICO_controller initializing and till last ICO is finished.
4. Add/remove account from whitelist could be done at any time.
5. Contract owner can run startPrivateOffer function at any time. The function takes start and end ICO time, a rate of exchange ETH to token.
6. Contract owner can run startPreSaleIco function only after the private offering has been finished. The function takes start and end ICO time, a rate of exchange ETH to token. This function also burns all the left after private offer tokens.
7. Contract owner can run startCrowdsale function only after the Presale ICO has been finished. The function takes start and end ICO time, a rate of exchange ETH to token. This function also burns all the left after Presale ICO tokens.
8. Contract owner can run finishCrowdsale function only after the ICO has been finished. This function burns all the left after ICO tokens, unspent reward tokens. After that it sends 50% of earned ETH to the escrow account and other 50% to Holder contract, moves tokens to the incentive program support, and holds marketing and devs tokens till random dates.
9. Holder account escrow 60% and 40% percents of ETH only after several accounts accepted it.