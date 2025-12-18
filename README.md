# TP 8: Hello World DApp (Flutter & Ethereum/Truffle)

This project is a practical guide for developing a simple decentralized application (DApp), connecting a mobile user interface developed in **Flutter** to an **Ethereum Smart Contract** deployed locally via **Truffle** and **Ganache**.

## 🎯 TP Objectives

*   Set up the Blockchain development environment (Node.js, Truffle, Ganache).
*   Create and initialize a project combining Flutter and Truffle.
*   Write and compile a simple smart contract in Solidity (`HelloWorld.sol`).
*   Deploy the contract on the personal Ganache blockchain via a migration script.
*   Write and run unit tests for the contract with Truffle.
*   Link the smart contract to the Flutter application using the `web3dart` library.
*   Create a Flutter user interface to interact with the contract state (read and write).

## 🛠️ Prerequisites

Make sure you have the following tools installed:

1.  **Node.js**
2.  **Flutter** (for mobile development).
3.  **Truffle**
4.  **Ganache** (Personal Ethereum Blockchain)

### 1. Installing Truffle

Once Node.js is installed, you can install Truffle globally:

```bash
npm install -g truffle
```

### 2. Installing Ganache

Download Ganache, the personal blockchain used for Ethereum development and testing.

## ⚙️ Project Setup

### 1. Project Creation

1.  Create a basic Flutter project:
    ```bash
    flutter create hello_world
    cd hello_world
    ```
2.  Initialize Truffle in the Flutter project directory:
    ```bash
    truffle init
    ```

### 2. Contract Structure (`contracts/HelloWorld.sol`)

The smart contract serves as the *back-end* logic and stores a simple variable `yourName`.

Create the file `contracts/HelloWorld.sol`:

```solidity
pragma solidity ^0.5.9;

contract HelloWorld {
    string public yourName;

    // Constructor: Initializes yourName to "Unknown" upon deployment
    constructor() public {
        yourName = "Unknown";
    }

    // Function: Sets a new value for yourName
    function setName(string memory nm) public {
        yourName = nm;
    }
}
```

### 3. Compilation and Migration

1.  **Compilation**:
    ```bash
    truffle compile
    ```

2.  **Migration Script** (`migrations/2_deploy_contracts.js`):
    ```javascript
    const HelloWorld = artifacts.require("HelloWorld");

    module.exports = function (deployer) {
      deployer.deploy(HelloWorld);
    };
    ```

3.  **Ganache Configuration**:
    Modify `truffle-config.js` to point to the correct host/port of Ganache (e.g., 7545).

4.  **Migration**:
    ```bash
    truffle migrate
    ```

### 4. Tests

Create the file `test/helloWorld.js`:

```javascript
const HelloWorld = artifacts.require("HelloWorld");

contract("HelloWorld", () => {
  it("Hello World Testing", async () => {
    const helloWorld = await HelloWorld.deployed();
    await helloWorld.setName("User Name");
    const result = await helloWorld.yourName();
    assert(result === "User Name");
  });
});
```

Run the tests:

```bash
truffle test
```

## 📱 Flutter Application (DApp)

The Flutter DApp uses the `web3dart` library.

### 1. Dependencies (`pubspec.yaml`)

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^4.3.3
  web3dart: ^1.2.3
  http: ^0.12.2
  web_socket_channel: ^1.2.0

flutter:
  assets:
    - src/artifacts/HelloWorld.json
```

### 2. Logic and UI

*   **ContractLinking**: Manages the connection to Ganache and contract calls.
*   **HelloUI**: Interface to display and modify the name.

## ▶️ Execution

1.  Launch Ganache.
2.  Migrate the contract.
3.  Launch the Flutter app:
    ```bash
    flutter run
    ```
