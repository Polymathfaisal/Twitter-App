# Twitter Application
![image](https://github.com/Polymathfaisal/Twitter-App/assets/116913225/d484d430-81dd-4a42-b9e9-b044d5369f03)
# Decentralized Twitter Application

## About the Project

I developed this project to build a simple decentralized version of Twitter using blockchain technology.

The application allows users to connect their Ethereum wallet through MetaMask and interact with a smart contract deployed on the Ethereum Sepolia test network.

Users can publish tweets, view tweets posted by different wallet addresses, and delete their own tweets.

Unlike a traditional application where posts are stored in a centralized database, this project stores tweet information using an Ethereum smart contract.

I used React.js to develop the frontend and Solidity to write the smart contract. I also used Hardhat for smart contract development, testing, and deployment.

## Project Objectives

The main objectives of this project are:

- To understand how decentralized applications (DApps) work.
- To connect a React application with an Ethereum wallet.
- To develop and deploy a smart contract using Solidity.
- To store and retrieve tweet information from the blockchain.
- To allow users to manage their own tweets through wallet authentication.
- To understand how frontend applications communicate with blockchain networks.

## Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Solidity | Writing the smart contract |
| Ethereum | Blockchain network |
| MetaMask | Connecting users' wallets |
| Hardhat | Smart contract development and testing |
| Ethers.js | Connecting React with Ethereum |
| Material-UI | User interface components |
| CSS | Styling the application |
| Sepolia Testnet | Smart contract deployment and testing |
| Chai | Smart contract testing |

## Main Features

### 1. Connect MetaMask Wallet
Users can connect their MetaMask wallet to the application.

The application checks whether the user is connected to the Sepolia test network before allowing access to the main interface.

### 2. Publish Tweets
Users can write a message and publish it through the application.

The tweet is submitted to the Twitter smart contract. The connected wallet address is stored as the owner of that tweet.

### 3. View All Tweets
The application retrieves tweets from the deployed smart contract.

Users can view tweets published by different wallet addresses.

### 4. Delete Your Own Tweets
Users can delete tweets associated with their connected wallet address.

The smart contract checks tweet ownership before allowing the deletion operation.

Deleted tweets are excluded from the results returned by the smart contract.

### 5. Blockchain-Based Storage
Tweet information is stored in the Ethereum smart contract.

The application uses Ethers.js to communicate with the deployed contract.

### 6. Twitter-Like Interface
I designed the frontend with a familiar social media layout.

It contains a sidebar, tweet feed, tweet creation section, and widgets.

## How the Application Works

1. The user opens the application.
2. The user connects a MetaMask wallet.
3. The application checks the connected Ethereum network.
4. The user accesses the main interface when connected to Sepolia.
5. The user writes a tweet and submits it.
6. The smart contract stores the tweet and the wallet address of its owner.
7. The frontend retrieves and displays tweets from the contract.
8. A user can delete their own tweet through the smart contract.

## Smart Contract Details

The project contains a Solidity smart contract named `TwitterContract.sol`.

The contract manages tweet creation, retrieval, and deletion.

The main functions are:

| Function | Description |
|---|---|
| `addTweet()` | Adds a new tweet to the blockchain |
| `getAllTweets()` | Returns all tweets that have not been deleted |
| `getMyTweets()` | Returns active tweets belonging to the connected wallet |
| `deleteTweet()` | Allows the owner to mark their tweet as deleted |

The smart contract also contains events:

- `AddTweet`: Emitted when a tweet is created.
- `DeleteTweet`: Emitted when a tweet is deleted or its deletion status is changed.

## Project Structure

```text
Twitter-App/
│
├── client/
│   ├── public/
│   │
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   │   ├── Feed.js
│   │   ├── Feed.css
│   │   ├── Post.js
│   │   ├── Post.css
│   │   ├── TweetBox.js
│   │   ├── TweetBox.css
│   │   ├── Sidebar.js
│   │   ├── Sidebar.css
│   │   ├── SidebarOption.js
│   │   ├── Widgets.js
│   │   ├── Widgets.css
│   │   ├── avatar.js
│   │   ├── config.js
│   │   │
│   │   └── utils/
│   │       └── TwitterContract.json
│   │
│   └── package.json
│
├── server/
│   ├── contracts/
│   │   └── TwitterContract.sol
│   │
│   ├── scripts/
│   │   └── deploy.js
│   │
│   ├── test/
│   │   └── TwitterContractTest.js
│   │
│   ├── hardhat.config.js
│   └── package.json
│
└── README.md
```

## How to Run the Project Locally

### Prerequisites

Before running the project, install:

- Node.js and npm
- MetaMask browser extension
- Git
- An Ethereum Sepolia testnet wallet with test ETH

### Step 1: Clone the Repository

```bash
git clone https://github.com/Polymathfaisal/Twitter-App.git
```

Move into the project directory:

```bash
cd Twitter-App
```

### Step 2: Install Frontend Dependencies

```bash
cd client
npm install
```

### Step 3: Start the Frontend

```bash
npm start
```

The React application will normally open at:

```text
http://localhost:3000
```

### Step 4: Configure the Blockchain Environment

Open the server directory:

```bash
cd ../server
npm install
```

Create a `.env` file inside the `server` directory.

Add the following variables:

```env
ALCHEMY_SEPOLIA_URL=YOUR_ALCHEMY_SEPOLIA_URL
ACCOUNT_PRIVATE_KEY=YOUR_WALLET_PRIVATE_KEY
ETHERSCAN_API_KEY=YOUR_ETHERSCAN_API_KEY
```

Replace the placeholder values with your own credentials.

Never upload your private key or `.env` file to GitHub.

### Step 5: Compile the Smart Contract

From the `server` directory, run:

```bash
npx hardhat compile
```

### Step 6: Run Smart Contract Tests

```bash
npx hardhat test
```

### Step 7: Deploy the Smart Contract

After configuring the Sepolia network, run:

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

After deployment, update the contract address in:

```text
client/src/config.js
```

Also make sure the contract ABI in `client/src/utils/TwitterContract.json` corresponds to the deployed contract.

## What I Learned

While developing this project, I learned:

- How decentralized applications work.
- How to write smart contracts using Solidity.
- How to connect MetaMask with a React application.
- How to interact with Ethereum using Ethers.js.
- How to deploy smart contracts using Hardhat.
- How to store and retrieve information from a blockchain.
- How to implement wallet-based ownership checks.
- How to write and execute smart contract tests.

## Future Improvements

Some improvements I would like to make in the future:

- Add user profiles with usernames and profile pictures.
- Implement a proper like and comment system.
- Add follow and unfollow functionality.
- Improve the search functionality.
- Add image and media support for tweets.
- Improve the user interface and overall experience.
- Add more smart contract security checks.

## Author

**Mohd Faisal**

GitHub: https://github.com/Polymathfaisal

---

This project was developed as a learning project to understand the practical implementation of blockchain technology, smart contracts, and decentralized applications using React and Ethereum.
