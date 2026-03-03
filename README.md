# Oracle Integration Project
 
Smart contracts for integrating Chainlink and Pyth Network price oracles with security best practices.
 
## Overview
 
This project provides production-ready Solidity contracts for fetching cryptocurrency prices using two leading oracle solutions:
 
- **Chainlink**: Industry-standard decentralized oracle network
- **Pyth Network**: High-frequency, low-latency price feeds
 
Each oracle implementation includes both a basic version and a security-hardened version with comprehensive validation checks.
 
## Contracts
 
### Chainlink Oracles
 
#### [ChainlinkOracle.sol](cci:7://file:///c:/Users/Admin/Desktop/Guille/Blockchain%20Accelerator/Bloque18/Oracles/src/ChainlinkOracle.sol:0:0-0:0)
Basic Chainlink price feed integration.
 
**Features:**
- Fetches latest price data from Chainlink aggregators
- Returns complete round data (price, timestamps, round IDs)
- Simple constructor-based configuration
 
**Usage:**
```solidity
// Sepolia ETH/USD: 0x694AA1769357215DE4FAC081bf1f309aDC325306
// Mainnet ETH/USD: 0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419
ChainlinkOracle oracle = new ChainlinkOracle(priceFeedAddress);
int256 price = oracle.getLatestPrice();
```
---
### ChainlinkOracleChecks.sol
Production-grade Chainlink oracle with redundancy and validation.
Features:
- Dual price feed support (primary + secondary fallback)
- Stale data detection with configurable thresholds
- Price validation (positive values, valid timestamps)
- Try-catch error handling for graceful degradation
- Security Checks:

- ✅ Price must be > 0
- ✅ Timestamp validation
- ✅ Staleness detection
- ✅ Automatic failover to secondary feed

## Pyth Network Oracles
### PythOracle.sol
Basic Pyth Network price feed integration.
Features:
- On-chain price updates via off-chain data
- Unsafe price fetching for gas optimization
- Configurable price feed IDs

**Usage:**
```solidity
PythOracle oracle = new PythOracle(pythContractAddress, priceId);
(int64 price, uint64 conf, int32 expo) = oracle.getLatestPrice();
```
### PythOracleChecks.sol
Production-grade Pyth oracle with comprehensive validation.
Features:
- Automatic price staleness checks (1-hour threshold)
- Confidence interval validation
- Exponent range validation
- Price update fee handling

Security Checks:
- ✅ Price must be positive
- ✅ Maximum age validation (3600 seconds)
- ✅ Minimum exponent threshold (-18)
- ✅ Confidence ratio validation (100x minimum)

Constants:
```solidity
MAX_AGE_SECONDS = 3600        // 1 hour
MIN_ACCEPTABLE_EXPO = -18     // Precision limit
MIN_CONFIDENCE_RATIO = 10000  // 100x (in basis points)
```
---
# Installation

## Prerequisites

- Foundry  
- Git  

---

## Setup

```bash
# Clone the repository
git clone https://github.com/gcuellarm/Oracles.git
cd Oracles
 
# Install dependencies
forge install
 
# Build contracts
forge build
 
# Run tests (when available)
forge test
```
---

## 📚 Dependencies

The project uses the following libraries:

- **chainlink-brownie-contracts** – Official Chainlink smart contract interfaces  
- **pyth-sdk-solidity** – Pyth Network Solidity SDK  
- **forge-std** – Foundry standard library for testing  

Remappings configured in `foundry.toml`:

```toml
@chainlink/=lib/chainlink-brownie-contracts/
@pyth/=lib/pyth-sdk-solidity/
```

---

## 🌐 Network Addresses

### Chainlink Price Feeds

| Network            | Pair    | Address                                      |
|--------------------|---------|----------------------------------------------|
| Ethereum Mainnet   | ETH/USD | `0x5f4ec3df9cbd43714fe2740f5e3616155c5b8419`   |
| Sepolia Testnet    | ETH/USD | `0x694AA1769357215DE4FAC081bf1f309aDC325306`   |

Find more feeds:  
https://data.chain.link/feeds

---

### Pyth Network

Pyth contract addresses and price feed IDs vary by network. Refer to:

- https://docs.pyth.network/
- https://docs.pyth.network/price-feeds

---

## 🔐 Security Considerations

### Oracle Best Practices Implemented

- **Staleness Checks** – Reject outdated price data  
- **Price Validation** – Ensure prices are positive and within expected ranges  
- **Redundancy** – Fallback mechanisms for critical applications  
- **Confidence Intervals** – Validate Pyth price confidence levels  
- **Error Handling** – Graceful degradation using `try/catch`  

---

### ⚠️ Audit Recommendations

These contracts are provided as **educational examples**.

Before deploying to production:

- Conduct thorough security audits  
- Test extensively on testnets  
- Review oracle-specific documentation  
- Implement additional application-specific validations  
- Consider circuit breakers for extreme market conditions  

---

## 🛠 Development

### Project Structure

```
Oracles/
├── src/
│   ├── ChainlinkOracle.sol          # Basic Chainlink implementation
│   ├── ChainlinkOracleChecks.sol    # Secure Chainlink with validations
│   ├── PythOracle.sol               # Basic Pyth implementation
│   └── PythOracleChecks.sol         # Secure Pyth with validations
├── lib/                             # Dependencies (git submodules)
├── foundry.toml                     # Foundry configuration
└── README.md
```

---

## 🧱 Compiler Version

Solidity `0.8.25`  
(Fixed version for deterministic builds)

---

## 📖 Resources

### Documentation

- Chainlink Documentation – https://docs.chain.link/  
- Pyth Network Documentation – https://docs.pyth.network/  
- Foundry Book – https://book.getfoundry.sh/  

---

### 🔎 Security References

- Chainlink Best Practices – https://docs.chain.link/data-feeds/best-practices  
- Pyth Best Practices – https://docs.pyth.network/  
