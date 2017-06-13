## Preamble

    EIP: <to be assigned>
    Title: Token standard for upgradeable and modular tokens
    Author: christopher@expanse.tech
    Type: Standard Track
    Category ERC
    Status: Draft
    Created: 2017/06/13

## Simple Summary
The idea is to abstract user balances away from the token's business logic making the tokens upgradeable, and opens the door for modular functionality to be added over time.

## Abstract
As it stands now, if any ERC20 tokens were to encounter any sort of fatal flaw, ever balance on that token would be at risk and recovering from the flaw would be cumbersome at best. This ERC proposes a way to accomplish the tasks below by abstracting the user balances away from the business logic.

 - Makes tokens upgradeable
 - Allows for modular functionality
 - Creates a way to insulate user balances from exploitable code 

## Motivation
Protecting consumers from potential exploits.

## Specification

## Balances.sol
#### Global Vars
`address public root`

the root address is an account with special privileges, most importantly setting whether a module can or cannot manipulate the balance mappings.

#### Mappings
`mapping(address=>uint) public balances`

Stores a user's balances.

`mapping(address=>bool) public modules`

Stores modules.

*Note:* We could create a module struct to store more data than just bool, but for simplicity module accounts are either active or they aren't.

`mapping(address=>mapping(address=>uint)) public allowed`

Gives other users allowances over people's balances.

#### Methods
#### Events

## Test Cases
Test cases for an implementation are mandatory for EIPs that are affecting consensus changes. Other EIPs can choose to include links to test cases if applicable.

## Implementation
The implementations must be completed before any EIP is given status "Final", but it need not be completed before the EIP is accepted. While there is merit to the approach of reaching consensus on the specification and rationale before writing code, the principle of "rough consensus and running code" is still useful when it comes to resolving many discussions of API details.

## Copyright
Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
