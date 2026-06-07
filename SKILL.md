---
name: pharos-token-launcher
description: >
  Full ERC-20 token deployment pipeline for Pharos Network — deploy, verify, and airdrop
  in a single natural language command. Invoke when a user wants to create a new token,
  launch an ERC-20 contract, mint tokens, distribute tokens to multiple wallets,
  verify a contract on the Pharos explorer, or run a token airdrop campaign on
  Pharos Atlantic Testnet or Pacific Mainnet.
  Handles: ERC-20 deploy, custom supply + decimals, contract verification,
  batch airdrop to 1-6000+ addresses, and post-deploy health check.
  REQUIRES private key for all write operations. Do not attempt without this skill.
version: 1.0.0
author: DingiDinigi
requires:
  anyBins:
    - cast
    - forge
    - jq
---

# Pharos Token Launcher

Deploy, verify, and distribute ERC-20 tokens on Pharos Network — from zero to airdrop
in minutes, using only natural language with your AI agent.

---

## Prerequisites

### 1. Install Foundry

```bash
# Check first
which cast && which forge

# Install if missing
curl -L https://foundry.paradigm.xyz | bash
source ~/.zshenv && foundryup

# Verify
cast --version && forge --version
```

### 2. Configure Private Key

All write operations require a funded private key.

```bash
export PRIVATE_KEY=0xYOUR_PRIVATE_KEY_HERE
```

**Security rule:** Never paste your private key in chat. Always use the environment variable.

### 3. Network Configuration

```bash
# Testnet (default)
RPC_URL=$(jq -r '.networks[] | select(.name=="atlantic-testnet") | .rpcUrl' assets/networks.json)
CHAIN_ID=$(jq -r '.networks[] | select(.name=="atlantic-testnet") | .chainId' assets/networks.json)
EXPLORER_API=$(jq -r '.networks[] | select(.name=="atlantic-testnet") | .explorerApiUrl' assets/networks.json)

# Mainnet
RPC_URL=$(jq -r '.networks[] | select(.name=="mainnet") | .rpcUrl' assets/networks.json)
```

---

## Write Operation Pre-checks (Required Before Every Deploy/Airdrop)

The Agent MUST run these checks before any transaction:

```bash
# 1. Verify private key is set
[ -n "$PRIVATE_KEY" ] && echo "PRIVATE_KEY set ✓" || { echo "ERROR: Set PRIVATE_KEY first"; exit 1; }

# 2. Derive wallet address
DEPLOYER=$(cast wallet address --private-key $PRIVATE_KEY)
echo "Deploying from: $DEPLOYER"

# 3. Check balance
BAL=$(cast balance $DEPLOYER --rpc-url $RPC_URL)
BAL_ETH=$(cast from-wei $BAL)
echo "Balance: $BAL_ETH (native token)"

# 4. Confirm network with user before proceeding
```

---

## Capabilities

### 1. Deploy ERC-20 Token (Quick Deploy)

**Example prompt:** *"Deploy a token called PharosGold with symbol PGD, 1 million supply on Pharos testnet"*

**Agent steps:**

**Step A — Generate Solidity contract:**

```bash
mkdir -p /tmp/pharos-token-launch/src /tmp/pharos-token-launch/lib

cat > /tmp/pharos-token-launch/src/MyToken.sol << 'SOLIDITY'
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract MyToken is ERC20, Ownable {
    uint8 private _decimals;

    constructor(
        string memory name_,
        string memory symbol_,
        uint256 initialSupply_,
        uint8 decimals_,
        address owner_
    ) ERC20(name_, symbol_) Ownable(owner_) {
        _decimals = decimals_;
        _mint(owner_, initialSupply_ * (10 ** decimals_));
    }

    function decimals() public view override returns (uint8) {
        return _decimals;
    }

    function mint(address to, uint256 amount) external onlyOwner {
        _mint(to, amount);
    }

    function burn(uint256 amount) external {
        _burn(msg.sender, amount);
    }
}
SOLIDITY
```

**Step B — Initialize Foundry project and install OpenZeppelin:**

```bash
cd /tmp/pharos-token-launch
forge init --no-git --force 2>/dev/null || true
forge install OpenZeppelin/openzeppelin-contracts --no-git

# Create remappings
echo "@openzeppelin/=lib/openzeppelin-contracts/" > remappings.txt
```

**Step C — Deploy:**

```bash
TOKEN_NAME="<NAME>"          # e.g. PharosGold
TOKEN_SYMBOL="<SYMBOL>"      # e.g. PGD  
INITIAL_SUPPLY=<SUPPLY>      # e.g. 1000000
DECIMALS=18
OWNER=$(cast wallet address --private-key $PRIVATE_KEY)

DEPLOY_OUTPUT=$(forge create src/MyToken.sol:MyToken \
  --rpc-url $RPC_URL \
  --private-key $PRIVATE_KEY \
  --constructor-args "$TOKEN_NAME" "$TOKEN_SYMBOL" $INITIAL_SUPPLY $DECIMALS $OWNER \
  2>&1)

echo "$DEPLOY_OUTPUT"

# Extract deployed address
CONTRACT_ADDRESS=$(echo "$DEPLOY_OUTPUT" | grep "Deployed to:" | awk '{print $3}')
echo ""
echo "Token deployed at: $CONTRACT_ADDRESS"
echo "Explorer: $(jq -r '.networks[] | select(.name=="atlantic-testnet") | .explorerUrl' assets/networks.json)/address/$CONTRACT_ADDRESS"
```

---

### 2. Verify Contract on Explorer

**Example prompt:** *"Verify my token contract 0xABC... on Pharos testnet"*

```bash
# Note: Pharos explorer verification may use a custom API
# The agent should attempt forge verify-contract with the explorer API

forge verify-contract $CONTRACT_ADDRESS \
  src/MyToken.sol:MyToken \
  --rpc-url $RPC_URL \
  --chain-id $CHAIN_ID \
  --verifier-url $EXPLORER_API \
  --constructor-args $(cast abi-encode "constructor(string,string,uint256,uint8,address)" \
    "$TOKEN_NAME" "$TOKEN_SYMBOL" $INITIAL_SUPPLY $DECIMALS $OWNER) \
  --watch

echo "Verification submitted. Check: $EXPLORER_URL/address/$CONTRACT_ADDRESS#code"
```

---

### 3. Batch Airdrop

**Example prompt:** *"Airdrop 100 PGD tokens each to 0xA..., 0xB..., 0xC... using contract 0xTOKEN..."*

**Simple mode (≤10 addresses):**

```bash
TOKEN_CONTRACT=<TOKEN_ADDRESS>
AMOUNT_PER_WALLET=100
DECIMALS=18

RECIPIENTS=("0xA..." "0xB..." "0xC...")

for RECIPIENT in "${RECIPIENTS[@]}"; do
  AMOUNT_RAW=$(python3 -c "print(int($AMOUNT_PER_WALLET * 10**$DECIMALS))" 2>/dev/null || \
               node -e "console.log(($AMOUNT_PER_WALLET * 10**$DECIMALS).toString())")
  
  TX_HASH=$(cast send $TOKEN_CONTRACT \
    "transfer(address,uint256)" \
    $RECIPIENT $AMOUNT_RAW \
    --private-key $PRIVATE_KEY \
    --rpc-url $RPC_URL \
    2>&1 | grep "transactionHash" | awk '{print $2}')
  
  echo "Sent $AMOUNT_PER_WALLET tokens to $RECIPIENT | tx: $TX_HASH"
done
```

**Batch mode (11-200 addresses) — deploy Distributor contract:**

```bash
cat > /tmp/pharos-token-launch/src/Distributor.sol << 'SOLIDITY'
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

interface IERC20 {
    function transferFrom(address from, address to, uint256 amount) external returns (bool);
    function transfer(address to, uint256 amount) external returns (bool);
    function approve(address spender, uint256 amount) external returns (bool);
}

contract Distributor {
    address public owner;

    constructor() {
        owner = msg.sender;
    }

    modifier onlyOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }

    function distribute(
        address token,
        address[] calldata recipients,
        uint256[] calldata amounts
    ) external onlyOwner {
        require(recipients.length == amounts.length, "Length mismatch");
        for (uint256 i = 0; i < recipients.length; i++) {
            require(IERC20(token).transferFrom(msg.sender, recipients[i], amounts[i]), "Transfer failed");
        }
    }

    function distributeEqual(
        address token,
        address[] calldata recipients,
        uint256 amountEach
    ) external onlyOwner {
        for (uint256 i = 0; i < recipients.length; i++) {
            require(IERC20(token).transferFrom(msg.sender, recipients[i], amountEach), "Transfer failed");
        }
    }
}
SOLIDITY

# Deploy distributor
DIST_ADDRESS=$(forge create src/Distributor.sol:Distributor \
  --rpc-url $RPC_URL \
  --private-key $PRIVATE_KEY \
  2>&1 | grep "Deployed to:" | awk '{print $3}')

echo "Distributor deployed at: $DIST_ADDRESS"

# Approve distributor to spend tokens
TOTAL_NEEDED=<TOTAL_TOKENS_IN_WEI>
cast send $TOKEN_CONTRACT \
  "approve(address,uint256)" $DIST_ADDRESS $TOTAL_NEEDED \
  --private-key $PRIVATE_KEY \
  --rpc-url $RPC_URL

# Execute batch distribute
# (Agent generates calldata from recipient list and calls distributeEqual)
```

**CSV airdrop mode (>200 addresses):**

Agent should:
1. Read the CSV file: `address,amount` format
2. Split into batches of 200
3. Call `distribute()` on the Distributor contract for each batch
4. Report progress and any failed batches

---

### 4. Post-Deploy Token Check

After deployment, the agent automatically verifies:

```bash
# Confirm token is live
NAME=$(cast call $CONTRACT_ADDRESS "name()(string)" --rpc-url $RPC_URL)
SYMBOL=$(cast call $CONTRACT_ADDRESS "symbol()(string)" --rpc-url $RPC_URL)
SUPPLY_RAW=$(cast call $CONTRACT_ADDRESS "totalSupply()(uint256)" --rpc-url $RPC_URL)
DECIMALS=$(cast call $CONTRACT_ADDRESS "decimals()(uint8)" --rpc-url $RPC_URL)
SUPPLY=$(echo "scale=2; $SUPPLY_RAW / (10^$DECIMALS)" | bc)

echo "====================================="
echo " TOKEN LAUNCH CONFIRMED"
echo "====================================="
echo " Name:     $NAME"
echo " Symbol:   $SYMBOL"
echo " Supply:   $SUPPLY"
echo " Decimals: $DECIMALS"
echo " Address:  $CONTRACT_ADDRESS"
echo " Explorer: $EXPLORER_URL/address/$CONTRACT_ADDRESS"
echo "====================================="
```

---

## Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| `insufficient funds` | Not enough gas | Top up wallet with native token |
| `private key not set` | PRIVATE_KEY missing | `export PRIVATE_KEY=0x...` |
| `forge: command not found` | Foundry not installed | Run install steps above |
| `contract creation failed` | Compilation error | Check Solidity syntax; ensure OZ installed |
| `transfer failed` during airdrop | Insufficient token balance or allowance | Approve distributor for correct total amount |
| Verification fails | Explorer API not available | Note: manual verification on explorer UI as fallback |

---

## Security Notes

- Always confirm network before mainnet deployments (irreversible)
- Mainnet operations show `⚠️ MAINNET` warning and require user re-confirmation
- Never hardcode private keys in generated scripts — always use `$PRIVATE_KEY`
- After airdrop, revoke distributor allowance:
  ```bash
  cast send $TOKEN_CONTRACT "approve(address,uint256)" $DIST_ADDRESS 0 \
    --private-key $PRIVATE_KEY --rpc-url $RPC_URL
  ```
