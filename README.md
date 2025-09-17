# Stacks Lending Pool

A decentralized lending protocol built on the Stacks blockchain that enables users to lend STX tokens and borrow STX against sBTC collateral.

## Overview

This project implements a lending pool smart contract where:
- **Lenders** can deposit STX tokens to earn yield from borrower interest payments
- **Borrowers** can use sBTC as collateral to borrow STX tokens
- **Liquidators** can liquidate undercollateralized positions for rewards

## Smart Contracts

### Core Contracts

1. **`lending-pool.clar`** - Main lending protocol contract
2. **`mock-oracle.clar`** - Price oracle for sBTC/STX exchange rates

### Key Features

- **Collateralized Lending**: Borrowers must provide sBTC collateral
- **Interest Accrual**: Borrowers pay 10% annual interest on loans
- **Yield Distribution**: Lenders earn yield from borrower interest payments
- **Liquidation Mechanism**: Positions can be liquidated when collateral value drops
- **LTV Ratio**: Maximum 70% loan-to-value ratio for new borrows

## Protocol Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| LTV Percentage | 70% | Maximum loan-to-value ratio |
| Interest Rate | 10% | Annual interest rate for borrowers |
| Liquidation Threshold | 100% | Threshold for liquidation eligibility |
| Liquidator Bounty | 10% | Reward for liquidators |

## Core Functions

### Lending Functions

- `deposit-stx(amount)` - Deposit STX tokens to earn yield
- `withdraw-stx(amount)` - Withdraw deposited STX plus earned yield
- `get-pending-yield()` - View pending yield earnings

### Borrowing Functions

- `borrow-stx(collateral-amount, amount-stx)` - Borrow STX against sBTC collateral
- `repay()` - Repay loan in full and retrieve collateral
- `get-debt(user)` - View total debt including accrued interest

### Liquidation Functions

- `liquidate(user)` - Liquidate an undercollateralized position

## Prerequisites

- [Clarinet CLI](https://github.com/hirosystems/clarinet) for local development
- Node.js and npm for running tests
- Stacks wallet for mainnet/testnet deployment

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd stacks-lending-pool
```

2. Install dependencies:
```bash
npm install
```

3. Install Clarinet (if not already installed):
```bash
# macOS
brew install clarinet

# Other platforms - see Clarinet documentation
```

## Usage

### Running Tests

Run the test suite to verify contract functionality:

```bash
# Run tests once
npm test

# Run tests with coverage and cost analysis
npm run test:report

# Watch mode - automatically re-run tests on file changes
npm run test:watch
```

### Local Development

1. Start a local Clarinet console:
```bash
clarinet console
```

2. Deploy contracts and interact with them in the console environment.

### Contract Interaction Examples

#### For Lenders

1. **Deposit STX to earn yield:**
```clarity
(contract-call? .lending-pool deposit-stx u1000000) ;; Deposit 1 STX
```

2. **Check pending yield:**
```clarity
(contract-call? .lending-pool get-pending-yield)
```

3. **Withdraw STX plus yield:**
```clarity
(contract-call? .lending-pool withdraw-stx u1000000)
```

#### For Borrowers

1. **Borrow STX against sBTC:**
```clarity
;; Borrow 0.7 STX using 0.001 sBTC as collateral (assuming 1 sBTC = 10 STX)
(contract-call? .lending-pool borrow-stx u100000 u700000)
```

2. **Check debt:**
```clarity
(contract-call? .lending-pool get-debt 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

3. **Repay loan:**
```clarity
(contract-call? .lending-pool repay)
```

#### For Liquidators

1. **Liquidate undercollateralized position:**
```clarity
(contract-call? .lending-pool liquidate 'ST1PQHQKV0RJXZFY1DGX8MNSNYVE3VGZJSRTPGZGM)
```

## Architecture

### Data Storage

The protocol maintains several key data stores:

- **Collateral Map**: Tracks sBTC collateral per user
- **Deposits Map**: Tracks STX deposits and yield indexes per user
- **Borrows Map**: Tracks borrowed amounts and last accrual timestamps per user
- **Global Variables**: Total deposits, borrows, collateral, and yield calculations

### Interest Calculation

Interest accrues continuously based on:
- Total borrowed STX amount
- 10% annual interest rate
- Time elapsed since last accrual
- Distributed proportionally to all lenders

### Liquidation Logic

Positions become eligible for liquidation when:
```
(collateral_value_in_stx * 100) <= (user_debt * liquidation_threshold)
```

Liquidators receive:
- 10% of collateral as bounty
- Remaining 90% is swapped to STX via DEX and distributed to lenders

## External Dependencies

The protocol integrates with several external contracts:

- **sBTC Token**: `SM3VDXK3WZZSA84XXFKAFAF15NNZX32CTSG82JFQ4.sbtc-token`
- **STX Token**: `SM1793C4R5PZ4NS4VQ4WMP7SKKYVH8JZEWSZ9HCCR.token-stx-v-1-2`
- **XYK Swap Helper**: `SM1793C4R5PZ4NS4VQ4WMP7SKKYVH8JZEWSZ9HCCR.xyk-swap-helper-v-1-3`
- **XYK Pool**: `SM1793C4R5PZ4NS4VQ4WMP7SKKYVH8JZEWSZ9HCCR.xyk-pool-sbtc-stx-v-1-1`

## Testing

The test suite covers:

-  STX deposits and withdrawals
-  sBTC collateralized borrowing within LTV limits
-  Interest accrual and yield distribution
-  Loan repayment mechanics
-  Liquidation of undercollateralized positions
-  Oracle price updates

### Test Scenarios

1. **Basic Lending**: Users can deposit STX and withdraw with earned yield
2. **Collateralized Borrowing**: Users can borrow STX using sBTC collateral
3. **LTV Enforcement**: Borrowing is limited to 70% of collateral value
4. **Interest Accrual**: Interest accumulates over time on borrowed amounts
5. **Liquidation**: Positions can be liquidated when collateral drops in value

## Security Considerations

- **Oracle Dependency**: Price feeds rely on mock oracle (replace with reliable oracle for production)
- **Liquidation Risk**: Users must monitor collateral ratios to avoid liquidation
- **Smart Contract Risk**: Code has not been audited - use at your own risk
- **Slippage Risk**: Liquidation swaps may experience slippage on low-liquidity DEXs

## Deployment

### Testnet Deployment

1. Configure network settings in `settings/Testnet.toml`
2. Deploy using Clarinet:
```bash
clarinet deployments apply --network testnet
```

### Mainnet Deployment

1. Configure network settings in `settings/Mainnet.toml`
2. Deploy using Clarinet:
```bash
clarinet deployments apply --network mainnet
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## License

ISC License

## Disclaimer

This code is provided as-is for educational purposes. It has not been audited and should not be used in production without proper security review. Use at your own risk.