# Greeter Smart Contract

A simple Solidity smart contract that stores and manages greeting messages on the blockchain.

## Overview

The Greeter contract is a basic smart contract written in Solidity that demonstrates fundamental blockchain concepts including state storage, constructor initialization, and public functions for reading and writing data.

## Features

- **Initialize with Custom Greeting**: Set an initial greeting message when deploying the contract
- **Update Greeting**: Change the greeting message at any time
- **Read Greeting**: Retrieve the current greeting message

## Contract Details

- **License**: UNLICENSED
- **Solidity Version**: ^0.8.13
- **Contract Name**: `Greeter`

## Functions

### `constructor(string memory _initialGreeting)`
Initializes the contract with a greeting message.
- **Parameters**: 
  - `_initialGreeting`: The initial greeting message to store

### `setGreeting(string memory _newGreeting)`
Updates the stored greeting message.
- **Access**: Public
- **Parameters**: 
  - `_newGreeting`: The new greeting message to store

### `greet()`
Returns the current greeting message.
- **Access**: Public
- **View Function**: Does not modify state
- **Returns**: The current greeting message as a string

## Usage Example

```solidity
// Deploy the contract with an initial greeting
Greeter greeter = new Greeter("Hello, World!");

// Read the greeting
string memory currentGreeting = greeter.greet(); // Returns "Hello, World!"

// Update the greeting
greeter.setGreeting("Hello, Blockchain!");

// Read the updated greeting
currentGreeting = greeter.greet(); // Returns "Hello, Blockchain!"
```

## Deployment

### Using Foundry

```bash
# Install Foundry if you haven't already
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Initialize a Foundry project (if needed)
forge init

# Compile the contract
forge build

# Deploy to a local network
forge create Greeting.sol:Greeter --constructor-args "Hello, World!"

# Deploy to a testnet (e.g., Base Sepolia)
forge create Greeting.sol:Greeter \
  --constructor-args "Hello, World!" \
  --rpc-url $BASE_SEPOLIA_RPC_URL \
  --private-key $PRIVATE_KEY
```

### Using Remix

1. Go to [remix.ethereum.org](https://remix.ethereum.org)
2. Create a new file named `Greeting.sol`
3. Paste the contract code
4. Compile using Solidity ^0.8.13
5. Deploy with your desired initial greeting message

## Testing

Example test in Foundry:

```solidity
// test/Greeter.t.sol
pragma solidity ^0.8.13;

import "forge-std/Test.sol";
import "../src/Greeting.sol";

contract GreeterTest is Test {
    Greeter public greeter;

    function setUp() public {
        greeter = new Greeter("Hello, Test!");
    }

    function testInitialGreeting() public {
        assertEq(greeter.greet(), "Hello, Test!");
    }

    function testSetGreeting() public {
        greeter.setGreeting("New Greeting");
        assertEq(greeter.greet(), "New Greeting");
    }
}
```

## Security Considerations

⚠️ **Note**: This is a simple educational contract. In production:
- Consider adding access control for `setGreeting` function
- Validate input strings for length and content
- Add events for state changes
- Consider gas optimization for string storage

## License

This project is unlicensed. Please review and add appropriate licensing before production use.

## Contributing

Feel free to submit issues and enhancement requests!

## Contact

For questions or feedback, please open an issue in this repository.
