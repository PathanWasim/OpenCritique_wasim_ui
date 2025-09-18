---
description: Repository Information Overview
alwaysApply: true
---

# OpenCritique Information

## Summary

OpenCritique is a decentralized Web3 platform built on the Internet Computer (ICP) where artists upload works-in-progress and receive constructive feedback from the community. Critics are rewarded for detailed, helpful comments using a transparent, on-chain reputation and token system.

## Structure

- **src/opencritique_backend**: Rust-based backend canister for the ICP blockchain
- **src/opencritique_frontend**: React-based frontend application
- **src/new ui**: Alternative frontend implementation with enhanced UI components
- **candid**: Interface definition files for Internet Computer canisters
- **.dfx**: Local development environment for Internet Computer

## Language & Runtime

**Backend Language**: Rust (nightly)
**Frontend Language**: TypeScript/JavaScript
**Node Version**: >=16.0.0
**Build System**: DFX (Internet Computer SDK), Cargo (Rust), npm
**Package Manager**: npm, Cargo

## Dependencies

### Backend Dependencies

- **ic-cdk**: 0.12.3 - Internet Computer Canister Development Kit
- **candid**: 0.10.0 - Interface description language for the Internet Computer
- **ic-ledger-types**: 0.9.0 - Types for interacting with the ICP ledger

### Frontend Dependencies

- **@dfinity/agent**: 2.4.1 - Internet Computer HTTP agent
- **@dfinity/candid**: 2.4.1 - Candid interface support
- **@dfinity/principal**: 2.1.3 - Principal handling for ICP
- **react**: 18.2.0 - UI framework
- **react-router-dom**: 7.7.0 - Routing
- **tailwindcss**: 3.4.17 - CSS framework
- **vite**: 4.3.9 - Build tool and development server
- **@supabase/supabase-js**: 2.55.0 - Database integration

## Build & Installation

### Backend Setup

```bash
# Install DFX SDK
sh -ci "$(curl -fsSL https://smartcontracts.org/install.sh)"

# Install Rust toolchain
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
rustup install nightly
rustup default nightly
rustup target add wasm32-unknown-unknown

# Start local ICP blockchain and deploy
dfx start --background
dfx build
dfx deploy
```

### Frontend Setup

```bash
# Install dependencies
cd src/opencritique_frontend
npm install

# Add Aurora background
npx jsrepo add https://reactbits.dev/tailwind/Backgrounds/Aurora

# Start development server
npm start
```

## Internet Computer Configuration

**Canisters**:

- **opencritique_backend**: Rust-based canister handling data storage and business logic
- **opencritique_frontend**: Asset canister serving the web application
- **icp_ledger_canister**: Integration with ICP ledger for token transactions

**Network Configuration**:

- Local development network on 127.0.0.1:4943
- Remote deployment to Internet Computer mainnet

## Testing

Testing is primarily done through manual testing and the Internet Computer's local replica environment.

## Project Features

- Artwork upload and management
- Critique submission and upvoting system
- Bounty system for rewarding quality critiques
- NFT minting capabilities
- Token-based incentive mechanism
- Decentralized storage for artwork and metadata
