# Stacks Memecoins ↔ ICP Bridge

A trustless bridge connecting Stacks memecoin communities with ICP's Odin.fun ecosystem, plus AI DAO token interoperability for the next generation of agentic communities.

## 🎯 What This Bridge Does

This bridge creates **1:1 backed wrapped tokens** between Stacks SIP-10 tokens (community memecoins/AI daos) and ICP's dominant platforms:

- **Stacks Memecoins** → **Odin.fun trading pairs** on ICP
- **AI DAO tokens** → **ICP AI agent ecosystem**
- **Community tokens** → **Cross-chain community growth**

## 🚀 Why Build This?

### For Stacks Memecoin Communities:
- Access ICP's **Odin.fun** - the dominant Bitcoin DEX platform with $1B in volume
- Lightning-fast trading (2-second finality vs Bitcoin's 10+ minutes)
- Ultra-low fees for high-frequency memecoin trading
- Tap into ICP's massive liquidity pools

### For AI DAO & Agent Communities:
- Bridge **$AIBTC** and AI DAO tokens to ICP's AI ecosystem
- Enable cross-chain AI agent governance
- Access ICP's on-chain AI/ML compute capabilities
- Connect agentic DAOs across Bitcoin and ICP ecosystems

### For ICP Users:
- Access Bitcoin-secured memecoin communities
- Participate in established Stacks communities
- Trade Stacks memes on familiar ICP platforms (Odin.fun)
- Engage with truly decentralized AI DAOs

### For the Ecosystem:
- No trusted intermediaries - fully decentralized
- No oracle dependencies
- Direct blockchain-to-blockchain verification

## 🏗️ Architecture

```
┌─────────────┐    ┌──────────────────┐    ┌─────────────┐
│   Stacks    │◄──►│   ICP Bridge     │◄──►│     ICP     │
│ Blockchain  │    │    Canister      │    │ Blockchain  │
└─────────────┘    └──────────────────┘    └─────────────┘
      │                       │                     │
   SIP-10 tokens         HTTPS Outcalls        ICRC-1 tokens
   Clarity contracts     Threshold ECDSA       Native ledgers
```

### Core Components:

1. **Stacks Smart Contract** (Clarity)
   - Handles deposits and releases of SIP-10 tokens
   - Manages bridge reserves
   - Validates bridge operations

2. **ICP Bridge Canister** (Rust)
   - Monitors Stacks blockchain via HTTPS outcalls
   - Signs and submits Stacks transactions using threshold ECDSA
   - Mints/burns ICRC-1 wrapped tokens
   - Manages bridge state and security

3. **ICRC-1 Token Canisters**
   - Wrapped versions of Stacks tokens
   - Standard ICP token interface
   - Full integration with ICP Bitcoin DeFi

## 🔄 Bridge Flow

### Stacks → ICP (Deposit)
1. User deposits SIP-10 tokens to Stacks bridge contract
2. ICP canister detects deposit via Stacks RPC monitoring
3. ICP canister verifies transaction and mints equivalent ICRC-1 tokens
4. User receives wrapped tokens on ICP

### ICP → Stacks (Withdrawal)
1. User burns ICRC-1 tokens on ICP
2. ICP canister creates Stacks release transaction
3. ICP canister signs transaction using threshold ECDSA
4. Stacks contract releases original tokens to user

## 🛠️ Technology Stack

### ICP Canister Features:
- **Threshold ECDSA**: Native Stacks transaction signing
- **HTTPS Outcalls**: Direct Stacks blockchain monitoring  
- **Timers**: Automated bridge operations
- **Stable Storage**: Persistent bridge state
- **ICRC-1**: Standard token creation and management

### Stacks Integration:
- **ECDSA Compatibility**: ICP natively supports Stacks signatures
- **RPC Monitoring**: Real-time blockchain state reading
- **SIP-10 Standard**: Full fungible token support
- **Clarity Contracts**: Secure deposit/release logic

## 📋 Token Strategy

### Phase 1: Memecoin Communities
Target established Stacks memecoin communities with active engagement:
- **$PEPE** (Stacks) → **$ckPEPE** (ICP) via Odin.fun
- **$B** variants → **$ckBLOCKS** variants via Odin.fun
- **$WELSH** → **$ckWELSH** via Odin.fun
- **Community-driven tokens** → **Bridge to ICP's memecoin ecosystem**

### Phase 2: AI Agent Ecosystem  
- **$AIBTC** → **$ckAIBTC** (AI DAO governance token)
- **AI DAO derivatives** → **ICP AI agent tokens**
- **Agentic DAO tokens** → **Cross-chain AI governance**

### Phase 3: Infrastructure & DeFi
- **$ZEST** → **ck$ZEST**
- **$DIKO** → **ck$DIKO**  
- **Any SIP-10 token** → **Automatic ICRC-1 equivalent**

## 🔐 Security Features

- **No Private Keys**: ICP's threshold cryptography eliminates single points of failure
- **Direct Verification**: Bridge reads blockchain state directly, no oracles
- **Immutable Logic**: Smart contracts handle all bridge operations
- **Transparent Reserves**: All locked tokens are publicly verifiable
- **Emergency Controls**: Pause mechanisms for security incidents

## 🚀 Getting Started

### Prerequisites
- [dfx](https://internetcomputer.org/docs/current/developer-docs/setup/install/) (latest version)
- [Rust](https://rustup.rs/) toolchain
- [Clarinet](https://github.com/hirosystems/clarinet) for Stacks development

### Local Development
```bash
# Clone the repository
git clone https://github.com/rapha-btc/stacks-icp-bridge
cd stacks-icp-bridge

# Start local ICP replica
dfx start --background

# Deploy ICP canisters
dfx deploy

# Start Stacks testnet (clarinet)
clarinet integrate

# Deploy Stacks contracts
clarinet deployment apply -p testnet
```

### Project Structure
```
stacks-icp-bridge/
├── src/
│   ├── bridge_canister/          # Main ICP bridge logic
│   ├── token_factory/             # ICRC-1 token creation
│   └── monitoring/                # Stacks blockchain monitoring
├── contracts/
│   ├── bridge.clar               # Stacks bridge contract
│   └── token-vault.clar          # Token management
├── tests/
│   ├── integration/              # End-to-end tests
│   └── unit/                     # Component tests
└── frontend/                     # Bridge UI
```

## 🎮 Usage

### Bridge Stacks Assets to ICP
1. Connect your Stacks wallet to the bridge interface
2. Select token and amount to bridge
3. Confirm transaction on Stacks
4. Receive wrapped tokens on ICP (typically within 1-2 minutes)

### Bridge ICP Assets back to Stacks  
1. Connect your ICP wallet (Internet Identity, Plug, etc.)
2. Select wrapped tokens to unwrap
3. Provide Stacks destination address
4. Confirm burn transaction
5. Receive original tokens on Stacks

## 🧪 Testing

```bash
# Run ICP canister tests
dfx test

# Run Stacks contract tests  
clarinet test

# Run integration tests
npm run test:integration
```

## 📊 Bridge Statistics

*Coming soon: Real-time bridge metrics including:*
- Total value locked (TVL)
- Transaction volume
- Bridge utilization
- Supported token metrics

## 🛣️ Roadmap

### Phase 1: Memecoin Launch (Q4 2025)
- [x] Target established Stacks memecoin communities
- [x] Integration with Odin.fun trading platform
- [ ] $PEPE, $B BLOCKS, $LEO variant bridges
- [ ] Memecoin community incentive programs

### Phase 2: AI DAO Integration (Q1 2026)
- [ ] $AIBTC bridge for AI DAO governance
- [ ] Cross-chain AI agent token support
- [ ] Agentic DAO interoperability features
- [ ] AI-powered bridge automation

### Phase 3: Infrastructure Expansion (Q2 2026)
- [ ] Automatic SIP-10 token discovery
- [ ] Advanced memecoin analytics
- [ ] Community governance features
- [ ] Mobile wallet integration

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guide](CONTRIBUTING.md) for details.

### Areas We Need Help:
- Stacks smart contract optimization
- Frontend/UI development
- Security testing and audits
- Documentation improvements

## 🔗 Links

- **ICP Chain Fusion Docs**: https://internetcomputer.org/chainfusion
- **Stacks Documentation**: https://docs.stacks.co/
- **SIP-10 Token Standard**: https://github.com/stacksgov/sips/blob/main/sips/sip-010/sip-010-fungible-token-standard.md
- **ICRC-1 Standard**: https://internetcomputer.org/docs/current/developer-docs/integrations/icrc-1/

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## ⚠️ Disclaimer

This bridge is experimental software. Use at your own risk. Always test with small amounts first and never invest more than you can afford to lose.

---

**Built with ❤️ for the Bitcoin DeFi ecosystem**
