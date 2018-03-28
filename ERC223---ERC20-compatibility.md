The [ERC20](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md) defines following token interface:

```
// ----------------------------------------------------------------------------
// ERC Token Standard #20 Interface
// 
// ----------------------------------------------------------------------------
contract ERC20Interface {
    function totalSupply() public constant returns (uint);
    function balanceOf(address tokenOwner) public constant returns (uint balance);

    function transfer(address to, uint tokens) public returns (bool success);

    function allowance(address tokenOwner, address spender) public constant returns (uint remaining);
    function approve(address spender, uint tokens) public returns (bool success);
    function transferFrom(address from, address to, uint tokens) public returns (bool success);

    event Transfer(address indexed from, address indexed to, uint tokens);
    event Approval(address indexed tokenOwner, address indexed spender, uint tokens);
}
```

The user-to-user transfer flow is simple: we call `transfer` method on the token contract to move tokens to another address.

The problem is is that we can (mistakenly) specify the contract address as a receiver where the contract is not aware about tokens. 

In this case the tokens will be lost. They will be associated with the contract address without possibility to access them.

To make tokens transfer to the contract safe, we can use the `approve` / `transferFrom` flow.

First, we call `token.approve(contract, amount)` to allow the tokens to be taken by the contract, then we notify the contract (for example, call `contract.deposit(user, amount)` and then the contract transfers the tokens by calling `token.transferFrom(user, contract, amount)`.

This way, we are sure that the contract is aware about the tokens and the transfer itself is triggered from the contract side.

This still doesn't solve the `ERC20` issue: the tokens can be mistakenly transferred to the contract address using the `transfer` call.

The [ERC223](https://github.com/ethereum/EIPs/issues/223) solves this issue: if we detect that the token is being transferred to the contract address, we call `contract.tokenFallback` method on the contract to confirm that the tokens are expected.

If contract doesn't have such a method or the call fails, the transfer is interrupted.

The `ERC223` defines following token and receiving contract interfaces:

```
contract ERC223Interface {
    uint public totalSupply;
    function balanceOf(address who) constant returns (uint);
    function transfer(address to, uint value);
    function transfer(address to, uint value, bytes data);
    event Transfer(address indexed from, address indexed to, uint value, bytes indexed data);
}

contract ERC223ReceivingContract { 
    /**
     * @dev Standard ERC223 function that will handle incoming token transfers.
     *
     * @param _from  Token sender address.
     * @param _value Amount of tokens.
     * @param _data  Transaction metadata.
     */
    function tokenFallback(address _from, uint _value, bytes _data);
}
```

The token interface is actually simpler than in `ERC20`, as there is no need in `approve` / `transferFrom` flow.
The `transfer` can be used in all cases (it is safe to use it with contracts too).

This way, the recommended ERC223 implementation (https://github.com/Dexaran/ERC223-token-standard/tree/Recommended) only has `transfer` method (no `approve` / `transferFrom`).

Our implementation is based on the [Aragon`s implementation](https://github.com/aragon/ERC23) to have both `ERC20` compatibility and `ERC223` safety.

When the `transfer` flow is used to transfer tokens to the contract, we call the `contract.tokenFallback` to make sure the contract expects the tokens.
And we also support the `approve` / `transferFrom` flow for ERC20-based scenarios.

References:

- [ERC20](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md)
- [OpenZeppelin ERC20 implementation](https://github.com/OpenZeppelin/zeppelin-solidity/blob/master/contracts/token/ERC20/StandardToken.sol)
- [ERC223](https://github.com/ethereum/EIPs/issues/223)
- [The recommended ERC223 implementation](https://github.com/Dexaran/ERC223-token-standard/tree/Recommended)
- [Aragon's ERC223 implementation](https://github.com/aragon/ERC23) and [A copy in Dexaran's repository](https://github.com/Dexaran/ERC223-token-standard/tree/Arago)
- [The `ERC20_compatible` branch in the Dexaran's repository](https://github.com/Dexaran/ERC223-token-standard/tree/ERC20_compatible)