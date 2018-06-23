### 基本仕様

* https://eips.ethereum.org/EIPS/eip-20
* https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md

### 標準実装

* https://github.com/OpenZeppelin/openzeppelin-solidity/blob/master/contracts/token/ERC20/StandardToken.sol
* https://github.com/ConsenSys/Tokens/blob/master/contracts/eip20/EIP20.sol

#### Burn 

* https://github.com/OpenZeppelin/openzeppelin-solidity/blob/master/contracts/token/ERC20/BurnableToken.sol


```solidity
contract BurnableToken is BasicToken {

  event Burn(address indexed burner, uint256 value);

  /**
   * @dev Burns a specific amount of tokens.
   * @param _value The amount of token to be burned.
   */
  function burn(uint256 _value) public {
    _burn(msg.sender, _value);
  }

  function _burn(address _who, uint256 _value) internal {
    require(_value <= balances[_who]);
    // no need to require value <= totalSupply, since that would imply the
    // sender's balance is greater than the totalSupply, which *should* be an assertion failure

    balances[_who] = balances[_who].sub(_value);
    totalSupply_ = totalSupply_.sub(_value);
    emit Burn(_who, _value);
    emit Transfer(_who, address(0), _value);
  }
}
```

#### Mint

### Security

* https://github.com/ConsenSys/smart-contract-best-practices

### link 

* https://eips.ethereum.org/EIPS/eip-20
* https://docs.google.com/document/d/1YLPtQxZu1UAvO9cZ1O2RPXBbT0mooh4DYKjA_jp-RLM/edit
* https://github.com/ethereum/EIPs/blob/master/EIPS/eip-20.md

* https://github.com/ConsenSys/Tokens
* https://github.com/OpenZeppelin/openzeppelin-solidity
* https://openzeppelin.org/api/docs/crowdsale_Crowdsale.html


* https://medium.com/@jgm.orinoco/understanding-erc-20-token-contracts-a809a7310aa5
* https://medium.com/@jgm.orinoco/ethereum-smart-service-payment-with-tokens-60894a79f75c
  * approve, transferの解説図が良い