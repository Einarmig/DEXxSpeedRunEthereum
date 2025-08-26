# 🏗️  DEX Challenge

A decentralized exchange (DEX) built on Ethereum that demonstrates automated market maker (AMM) mechanics, liquidity provision, and token swapping. This project is part of the SpeedRunEthereum challenges.

## 🎯 Project Overview

This DEX dApp implements a constant product market maker (x * y = k) that allows users to trade between ETH and a custom ERC20 token. Users can provide liquidity to earn fees and swap tokens at algorithmically determined prices.

### Key Features

- **Automated Market Maker**: Constant product formula (x * y = k) for price discovery
- **Liquidity Provision**: Users can add/remove liquidity and earn trading fees
- **Token Swapping**: Seamless ETH ↔ Token exchanges with slippage protection
- **Fee Distribution**: 0.3% trading fees distributed to liquidity providers
- **Price Impact Calculation**: Real-time price updates based on reserves
- **LP Token System**: ERC20 tokens representing liquidity pool shares

## 🔧 Smart Contract Architecture

The project consists of three main contracts:

### 1. DEX Contract
The main AMM contract that handles:
- Liquidity pool management
- Token swapping logic
- Fee calculation and distribution
- LP token minting and burning
- Price calculations

### 2. Balloons Token (ERC20)
A custom token used for trading pairs with ETH, featuring:
- Standard ERC20 functionality
- Initial mint to contract deployer
- Transfer and approval mechanisms

### 3. LP Token (ERC20)
Represents liquidity provider shares in the pool:
- Proportional ownership of pool reserves
- Redeemable for underlying assets
- Transferable between users

## 🎮 How It Works

1. **Initial Liquidity**: First liquidity provider sets the initial price ratio
2. **Adding Liquidity**: Users deposit ETH and tokens in proportion to current reserves
3. **Trading**: Users swap ETH for tokens or tokens for ETH at current market rates
4. **Removing Liquidity**: Users burn LP tokens to reclaim their share of the pool

## 🛠️ Technical Implementation

### Key Functions

#### Liquidity Management
- `init()`: Initialize the pool with first liquidity deposit
- `deposit()`: Add liquidity to existing pool
- `withdraw()`: Remove liquidity and claim tokens

#### Trading Functions
- `ethToToken()`: Swap ETH for tokens
- `tokenToEth()`: Swap tokens for ETH
- `getOutputAmount()`: Calculate swap output including fees

#### View Functions
- `price()`: Get current token price in ETH
- `getLiquidity()`: View total liquidity in the pool
- `getReserves()`: Get current ETH and token reserves

### AMM Mechanics

The DEX uses the constant product formula:
```
k = x * y (where k remains constant)
```

Price calculation with 0.3% fee:
```
output = (input * 997 * outputReserve) / (inputReserve * 1000 + input * 997)
```

### Security Features

- **Slippage Protection**: Minimum output amount requirements
- **Reentrancy Guards**: Protection against reentrancy attacks
- **Input Validation**: Zero amount and address checks
- **Safe Math**: Overflow protection for all calculations
- **Access Control**: Proper ownership and permissions

## 🔍 Contract Details

### State Variables
- `totalLiquidity`: Total LP tokens in circulation
- `liquidity`: Individual user liquidity balances
- Token reserve tracking via contract balances

### Events
- `EthToTokenSwap`: ETH → Token swap events
- `TokenToEthSwap`: Token → ETH swap events
- `LiquidityProvided`: Liquidity addition events
- `LiquidityRemoved`: Liquidity removal events

## 🚀 Deployment & Testing

### Prerequisites
- Node.js (v16 or higher) and yarn
- Scaffold-ETH 2 framework
- MetaMask or similar wallet
- Git for version control

### Setup
```bash
# Clone the scaffold-eth 2 repository
git clone https://github.com/scaffold-eth/scaffold-eth-2.git dex-challenge
cd dex-challenge

# Install dependencies
yarn install

# Start your local blockchain
yarn chain

# In a new terminal, deploy the contracts
yarn deploy

# In another terminal, start the frontend
yarn start
```

### Test Coverage
```bash
# Run all tests
yarn test
```

Test scenarios include:
- Initial liquidity provision
- Adding/removing liquidity
- ETH to token swaps
- Token to ETH swaps
- Price impact calculations
- Fee distribution mechanics
- Edge cases and error conditions

## 🎓 Learning Outcomes

This project demonstrates proficiency in:

- **DeFi Protocols**: Understanding of AMM mechanics and liquidity pools
- **Advanced Solidity**: Complex mathematical calculations and state management
- **Token Standards**: ERC20 implementation and integration
- **Financial Mathematics**: Constant product formula and fee calculations
- **Security Patterns**: Slippage protection and reentrancy prevention
- **Gas Optimization**: Efficient storage and calculation patterns
- **Frontend Integration**: Web3 wallet connection and contract interaction

## 🔗 Links & Deployment

- [SpeedRunEthereum Challenge](https://speedrunethereum.com/)
- [Live Demo](https://dex-o31np2hbe-einarmigs-projects.vercel.app)
### Contract Addresses
- **DEX Contract**: `0xF2a1D2b017Bf588C07CA061f41A996A15D021F7E` 
- **Balloons Token**: `0x5f853c96Be8A5415557575138AfEc63fD2Ec2e2d`

### Contract Verification
- [DEX Contract on Etherscan](https://sepolia.etherscan.io/address/0xF2a1D2b017Bf588C07CA061f41A996A15D021F7E)
- [Balloons Token on Etherscan](https://sepolia.etherscan.io/address/0x5f853c96Be8A5415557575138AfEc63fD2Ec2e2d)

## 📊 DEX Metrics

### Trading Statistics
- **Total Volume**: Track cumulative trading volume
- **Liquidity Depth**: Current pool reserves
- **Price Impact**: Slippage for various trade sizes
- **Fee Revenue**: Total fees collected by LPs

### Liquidity Analytics
- **TVL (Total Value Locked)**: USD value of pool assets
- **LP Token Distribution**: Number of liquidity providers
- **Yield Metrics**: APY for liquidity providers

## 🏆 Challenge Completion

- ✅ DEX smart contracts deployed and verified
- ✅ AMM mechanics properly implemented
- ✅ Frontend integration with swap and liquidity interfaces
- ✅ All tests passing with comprehensive coverage
- ✅ Proper documentation and inline comments
- ✅ Gas optimizations and security best practices
- ✅ Real-time price updates and slippage calculations

## 🛡️ Security Considerations

- **Impermanent Loss**: Users educated about liquidity provision risks
- **Front-running Protection**: MEV considerations and mitigation strategies
- **Oracle Manipulation**: Price discovery through decentralized trading
- **Smart Contract Audits**: Code review and testing protocols

---

*Built with ❤️ as part of the Ethereum developer journey*
