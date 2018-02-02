A link to a description of the standard ERC223: [ERC223](https://github.com/ethereum/EIPs/issues/223)

Despite the fact that the author of the standard is Dexaran ( dexaran@ethereumclassic.org), the recommended implementation of which he wrote is different from this standard.

The standard indicates that:
> IMPORTANT: This function must be named tokenFallback and take parameters address, uint256, bytes

But in the recommended implementation has a method to specify a different name for this function.

In this regard, we took the implementation of [Aragon](https://github.com/aragon/ERC23/blob/master/contracts/implementation/Standard223Token.sol) which is more compliant