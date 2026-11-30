<pre>
  MEP: 20
  Title: Tokens on MST Chain
  Status: Enabled
  Type: Standards
  Created: 2024-10-03
</pre>

# MEP-20: Tokens on MST Chain

- [MEP-20: Tokens on MST Chain](#mep-20-tokens-on-mst-chain)
  - [1. Summary](#1--summary)
  - [2. Abstract](#2--abstract)
  - [3. Motivation](#3--motivation)
  - [4. Status](#4--status)
  - [5. Specification](#5--specification)
    - [5.1 Token](#51-token)
      - [5.1.1 Methods](#511-methods)
        - [5.1.1.1 name](#5111-name)
        - [5.1.1.2 symbol](#5112-symbol)
        - [5.1.1.3 decimals](#5113-decimals)
        - [5.1.1.4 totalSupply](#5114-totalsupply)
        - [5.1.1.5 balanceOf](#5115-balanceof)
        - [5.1.1.6 transfer](#5116-transfer)
        - [5.1.1.7 transferFrom](#5117-transferfrom)
        - [5.1.1.8 approve](#5118-approve)
        - [5.1.1.9 allowance](#5119-allowance)
      - [5.1.2 Events](#512-events)
        - [5.1.2.1 Transfer](#5121-transfer)
        - [5.1.2.2 Approval](#5122-approval)
    - [5.2 Implementation](#52-implementation)
  - [6. License](#6--license)

## 1.  Summary
This MEP proposes an interface standard to create token contracts on MST Chain.

## 2.  Abstract
The following standard defines the implementation of APIs for token smart contracts. It is proposed by deriving the ERC20 protocol of Ethereum and provides the basic functionality to transfer tokens, and allow tokens to be approved so they can be spent by another on-chain third party.

## 3.  Motivation
A standard interface allows any tokens on MST Chain to be used by other applications: from wallets to decentralized exchanges in a consistent way. This standard is compatible with [ERC20](https://eips.ethereum.org/EIPS/eip-20), and additionally makes `symbol` and `decimals` required so that tokens can be displayed consistently across applications.

## 4.  Status
This MEP is already implemented.

## 5.  Specification

### 5.1 Token

**NOTES**:
- The following specifications use syntax from Solidity **0.5.16** (or above)
- Callers MUST handle false from returns (bool success). Callers MUST NOT assume that false is never returned!

####  5.1.1 Methods

##### 5.1.1.1 name
```
function name() public view returns (string)
```
- Returns the name of the token - e.g. "MyToken".
- **OPTIONAL** - This method can be used to improve usability, but interfaces and other contracts MUST NOT expect these values to be present.

##### 5.1.1.2 symbol
```
function symbol() public view returns (string)
```
- Returns the symbol of the token. E.g. “HIX”.
- This method can be used to improve usability.
- **NOTE** - This method is optional in EIP20. In MEP20, this is a required method. Tokens which don’t implement this method are not MEP20-compliant.

##### 5.1.1.3 decimals
```
function decimals() public view returns (uint8)
```
- Returns the number of decimals the token uses - e.g. 8, means to divide the token amount by 100000000 to get its user representation.
- This method can be used to improve usability.
- **NOTE** - This method is optional in EIP20. In MEP20, this is a required method. Tokens which don’t implement this method are not MEP20-compliant.

##### 5.1.1.4 totalSupply
```
function totalSupply() public view returns (uint256)
```
- Returns the total token supply.

##### 5.1.1.5 balanceOf
```
function balanceOf(address _owner) public view returns (uint256 balance)
```
- Returns the account balance of another account with address `_owner`.

##### 5.1.1.6 transfer
```
function transfer(address _to, uint256 _value) public returns (bool success)
```
- Transfers `_value` amount of tokens to address `_to`, and MUST fire the Transfer event. The function SHOULD throw if the message caller’s account balance does not have enough tokens to spend.
- **NOTE** - Transfers of 0 values MUST be treated as normal transfers and fire the Transfer event.

##### 5.1.1.7 transferFrom
```
function transferFrom(address _from, address _to, uint256 _value) public returns (bool success)
```
- Transfers `_value` amount of tokens from address `_from` to address `_to`, and MUST fire the Transfer event.
- The transferFrom method is used for a withdraw workflow, allowing contracts to transfer tokens on your behalf. This can be used for example to allow a contract to transfer tokens on your behalf and/or to charge fees in sub-currencies. The function SHOULD throw unless the `_from` account has deliberately authorized the sender of the message via some mechanism.
- **NOTE** - Transfers of 0 values MUST be treated as normal transfers and fire the Transfer event.

##### 5.1.1.8 approve
```
function approve(address _spender, uint256 _value) public returns (bool success)
```
- Allows `_spender` to withdraw from your account multiple times, up to the `_value` amount. If this function is called again it overwrites the current allowance with `_value`.
- **NOTE** - To prevent attack vectors like the one [described here](https://docs.google.com/document/d/1YLPtQxZu1UAvO9cZ1O2RPXBbT0mooh4DYKjA_jp-RLM/) and [discussed here](https://github.com/ethereum/EIPs/issues/20#issuecomment-263524729), clients SHOULD make sure to create user interfaces in such a way that they set the allowance first to 0 before setting it to another value for the same spender. THOUGH The contract itself shouldn’t enforce it, to allow backwards compatibility with contracts deployed before.

##### 5.1.1.9 allowance
```
function allowance(address _owner, address _spender) public view returns (uint256 remaining)
```
- Returns the amount which `_spender` is still allowed to withdraw from `_owner`.

#### 5.1.2 Events

##### 5.1.2.1 Transfer
```
event Transfer(address indexed _from, address indexed _to, uint256 _value)
```
- **MUST** trigger when tokens are transferred, including zero value transfers.
- A token contract which creates new tokens SHOULD trigger a Transfer event with the `_from` address set to 0x0 when tokens are created.

##### 5.1.2.2 Approval
```
event Approval(address indexed _owner, address indexed _spender, uint256 _value)
```
**MUST** trigger on any successful call to `approve(address _spender, uint256 _value)`.

### 5.2 Implementation

Because MEP20 is compatible with ERC20, any ERC20 implementation that also implements `symbol` and `decimals` is MEP20-compliant. Different implementations have different trade-offs, from gas saving to improved security.
A widely used reference implementation is [OpenZeppelin ERC20](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC20/ERC20.sol).

## 6.  License

The content is licensed under [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
