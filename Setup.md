🚧 Setup required per your environment  👷‍♂️

## Table of contents
- [Private Key Generation](#PrivateKeyGeneration)
- [Infura](#Infura)
- [Linux](#Linux)
- [Mac](#Mac)
- [Windows](#Windows)  

# PrivateKeyGeneration

1. Navigate to [Vanity ETH](https://vanity-eth.tk/) to quickly create a `testnet` Ethereum key pair value. 
2. Scroll to the bottom, click `generate`
3. Click to show and access the `private key` value
4. Copy both the public address and private key into the `.secrets.json` file
```
    "fundAccountEthAddress": "YOUR_ETHEREUM_ADDRESS",
    "fundAccountPrivateKey": "YOUR_PRIVATE_KEY"
```

Now either grab some ropsten test ether at the [faucet](https://faucet.ropsten.be/) or send yourself some from another account.

Note: it is heavily recommended to `NOT` use this account for mainnet ether as the private key is stored unencrypted in a text file! For development purposes only!

# Infura

1. Navigate to [Infura](infura.io) to create a new account or login with your existing account.
2. If you're not already, navigate to your `Dashboard`
3. Create a new project (near the top mid of the webpage) and name it `Hopr`
4. Save your `Project ID` (aka API Key) this used in the `.secrets.json` file under the `infuraApiKey` key:string pair
```
    "infuraApiKey": "INFURA_PRODUCT_ID",
```
5. Whitelist the contract address specified in the `README` page

# Requirements

## Ubuntu Linux
TLDR: just run the following script to set everything up in on go. For the longer annotated version see the step-by-step instructions below:
```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
. ~/.bashrc
nvm install --lts
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
apt update && apt -y upgrade && apt -y install yarn
apt install -y python-minimal
apt install -y build-essential
```

The annotated version of the above script if you rather understand what you are doing:
1. Install [nvm](https://github.com/nvm-sh/nvm):
```sh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash
```
2. Refresh your `.bashrc` file which now got updated by the `nvm` installer:
```sh
. ~/.bashrc
```
Alternatively you could log out of your shell and open it again to have nvm set up.
3. Install the latest long-term support (LTS) version NodeJS:
```sh
 nvm install --lts
```
4. Make sure the latest LTS version got installed (currently v10.16.0)
```sh
node --version
````
5. Install [yarn](https://yarnpkg.com/en/docs/install):
```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
apt update && apt -y upgrade && apt -y install yarn
```
6. Install python2 (dependency for the [node-gyp](https://github.com/nodejs/node-gyp) package that a dependency requires)
```sh
apt install -y python-minimal
```
7. Install [build-essential](https://packages.ubuntu.com/xenial/build-essential)
```sh
apt install -y build-essential
```

## Mac

## Windows

The following Windows setup goes faster when one utilizes Chocolatey (a Windows Package Manager).

Required software packages:
* Git
* Node (using [NVM](https://github.com/coreybutler/nvm-windows) to install and manage node versions)
* Windows Build Tools
* Visual Studio Code (recommended or your IDE of choice)
* solc (Solidity Compiler)

### Instructions:

1. Install: [Chocolatey](https://chocolatey.org/install)
2. Install [solc](https://www.codeooze.com/blockchain/solc-hello-world/)
3. Install [VS Code](https://code.visualstudio.com/download)

Open up PowerShell or cmd:

4. Run: `choco install git.install`
5. Run: `choco install nvm` 
6. Run: `nvm install 11.3`
7. Run: `nvm use 11.3`

Verify node is working via: `node --version`.

Note: You may have to restart cmd/Powershell or refresh your environment (`refreshenv`) in between the steps above.

### Prepping Node 11.X

8. Run: `npm install --global windows-build-tools`
9. Run: `npm install --global yarn`

At this point, `yarn install` should run successfully. 

Follow the rest of the steps located in the [README](../#executing) to run Hopr



