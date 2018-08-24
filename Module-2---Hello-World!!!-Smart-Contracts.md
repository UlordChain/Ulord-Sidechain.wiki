## Hello World!!!
Before following the steps bellow, make sure to have truffle installed globally.

```
npm install -g truffle
```

## Creating a project
Open terminal and follow the steps bellow to create a new project named HelloWorld.
```
mkdir HelloWorld
cd HelloWorld

truffle init
```
Once the above operation is complete, you'll now have a project structure with the following items:
* contracts/: Directory for Solidity contracts
* migrations/: Directory for scriptable deployment files
* test/: Directory for test files for testing your application and contracts
* truffle.js: Truffle configuration file

![HelloWorld Smart Contract Project Structure](https://user-images.githubusercontent.com/8880395/44501071-3d76e800-a6be-11e8-920b-1c2dafd5002d.png)

Open truffle.js and edit it to use truffle in-memory blockchain:-
```
module.exports = {
  // Add the following config.
  networks: {
    development: {
      host: "localhost",
      port: 9545,
      network_id: "*" // Match any network id
    }
  }
};
```

## Creating HelloWorld contract
To create new contract run the following command on terminal:-
```
truffle create contract HelloWorld
```

This will create a new file **HelloWorld.sol** under contracts directory as shown in the image below:-
![Contact directory](https://user-images.githubusercontent.com/8880395/44501588-6f894980-a6c0-11e8-9d70-15c65c3299a5.png)

Open HelloWorld.sol to see the default contract code written in solidity:-
```
pragma solidity ^0.4.22;


contract HelloWorld {
  constructor() {
  }
}
```

Add following piece of code below the constructor:-
```
pragma solidity ^0.4.22;


contract HelloWorld {
  constructor() {
  }
  function helloWorld() returns (string){
    return "Hello World!!!";
  }
}
```

Next open 1_initial_migration.js file under migrations directory and edit it as follows:-
```
var HelloWorld = artifacts.require("./HelloWorld.sol");

module.exports = function(deployer) {
  deployer.deploy(HelloWorld);
};

```
Start the truffle in-memory blockchain:-
```
truffle develop
```
To compile a smart contract, go to the root of the directory where the project is located. On terminal run the following commands to compile and migrate the smart contract into the blockchain:-
```
truffle compile

truffle migrate --reset
```
If migrate is successful, message similar to following will be displayed:-
![Migrate Contract](https://user-images.githubusercontent.com/8880395/44503502-48834580-a6c9-11e8-91d7-4bd3087aace3.png)

Smart contract is deployed and is ready to be used on the blockchain.

[previous module](https://github.com/UlordChain/Ulord-Sidechain/wiki/Module-1---Smart-Contracts-and-DApps) | [next module](https://github.com/UlordChain/Ulord-Sidechain/wiki/Module-3---Deploy-Smart-Contract-on-Ulord-Sidechain)