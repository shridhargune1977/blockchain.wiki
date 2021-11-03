# Problem

With a lot of hype around cryptocurrencies there is craze and FOMO feeling among new participants. With a fast pace of changes and new assets/business models being built in web3 world, its very difficult to determine value of these assets even for experienced professionals with previous finance or investment knowledge. The risk levels would be different for participants coming from diverse backgrounds. There is a need to get curated information with risk level tagged. It would help a large number of folks to participate in this new frontier of web3 based on their risk apatite and aligned to their financial goals.

# Proposed Solution
An interactive interface for web3 investors that allows them to build and track virtual diversified portfolios depending on risk appetite. The first phase will be reading the prices and storing the baskets. Providing interactive / Gamified approach of collaboration to make entire process very easy. 
In future we plan to build capability to actually execute those buy/sell instructions by adding wallet and an app.   

### The assets or business models we can target in initial phase - 
* Investments in tokens of L1/L2 blockchains
* Staking, lending  
* Investments in NFTs
* Investments in DAOs

[Solution overview](https://drive.google.com/file/d/1yTdIo7aEPUER3bbApjH0Zbf4FcMd2riH/view?usp=sharing)

The idea is to leverage Chainlink's feeds to get prices for various assets. The core logic will be to tag the risk around these assets. For the initial phase we would use valuation framework from few sites like Ark. User will be able to view various rooms in a game fashion tied to risk levels. Within the room they will be able to see various assets and their prices along with other attributes. There will be few system defined baskets for illustrations. Users can create their own or look at other baskets created by community members. May we can give collaboration feature to update basket as group. Consider a subreddit or discord community creating a basket as they speak.   

## Technology Stack

Front End - React JS for web, Unity based gaming UI for product selection (subject to feasibility) and React Native for Mobile App
Integration Layer - Chainlink, Node js, Solidity
Moralis would be used as development framework. More about Moralis from their [documentation](https://docs.moralis.io/introduction/readme)

Think Firebase of crypto. Moralis provides managed backend for blockchain projects. Automatically syncing the balances of your users into the database, allowing you to set up on-chain alerts, watch smart contract events, build indexes, and so much more. All features are accessed through an easy-to-use SDK. All features Moralis provides are cross-chain by default.