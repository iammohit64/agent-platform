# AgentPlatform Smart Contract

## Overview

`AgentPlatform` is a decentralized application backend built on Solidity for creating an AI agent rental marketplace. The platform allows users to rent AI agents and enables developers to deploy and monetize their own agents. All transactions are handled on-chain using a dedicated ERC20 token, ensuring transparency and automated revenue sharing.

---

## Key Features

* **ERC20 Integration:** All payments for rentals and deployment fees are processed using a custom ERC20 token, with secure transfers handled by OpenZeppelin's `SafeERC20` library.
* **Automated Revenue Sharing:** The contract automatically splits rental fees for third-party agents, distributing 85% of the revenue to the agent's owner and retaining 15% as a platform fee.
* **Decentralized Agent Registry:** Developers can pay a one-time fee to list their agents. The contract generates a unique `agentId` for each agent and permanently records ownership on the blockchain.
* **On-Chain Governance:** The contract has a designated `owner` who can manage critical settings, such as updating the platform's fee-collecting wallet address.
* **Frontend-Friendly Design:** Includes several `view` and `pure` functions that allow any user interface to read contract data (like agent owners or payment previews) for free, enhancing user experience and transparency.

---

## Core Functions

### Agent Rentals

* `rentAgent(uint256 _agentId, uint256 _amount)`
    * The primary function for users to rent any agent.
    * If `_agentId` is 0 (a platform agent), 100% of the `_amount` is transferred to the admin wallet.
    * If `_agentId` is 1 or greater, the `_amount` is automatically split between the agent's owner (85%) and the platform (15%).

### Agent Deployment

* `deployAgent(uint256 _deploymentFee)`
    * Allows developers to list a new agent on the platform.
    * The developer pays the `_deploymentFee`, which is sent to the admin wallet.
    * The contract generates and returns a new unique `agentId` and assigns the developer as its owner.
