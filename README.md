# DeFi Exploit Reproductions

> ⚠️ **Educational Purpose Only** — Security research and auditing education.

A collection of DeFi exploit reproductions using Foundry for forensic analysis and security research.

## Exploits

| Name | Date | Network | Damage | Type |
|------|------|---------|--------|------|
| Makina | 2026-01-20 | Ethereum | ~$4.13M | Price Oracle Manipulation / State Distortion |
| PGNLZ | 2026-01-27 | BNB Smart Chain (BSC) | ~$100,901 | Flawed Transfer Logic / Reserve Manipulation / State Distortion |
| XPL | 2026-01-28 | BNB Smart Chain (BSC) | ~$718,844 | Flawed Transfer / Privileged Routing -> Reserve Manipulation / State Distortion |
| SOF | 2026-02-14 | BSC | ~$225,936 | Flawed Transfer Logic / Reserve Manipulation |
| LAXO | 2026-02-22 | BNB Chain (BSC) | ~$137,320 | Flawed Transfer Logic / Burn from Pair |

## Quick Start

```bash
# Install Foundry
curl -L https://foundry.paradigm.xyz | bash
foundryup

# Clone and setup
git clone https://github.com/StrawHatGG/DeFiHackThinking.git
cd DeFiHackThinking
forge install

# Configure RPC
cp .env.example .env
# Edit .env with your RPC endpoints

# Run specific exploit
# Add the desired .sol exploit file to test/ directory.
forge test --match-contract ExploitTest -vv
```

## Disclaimer

This code is for **educational and research purposes only**. Do not use for malicious purposes.

## License

MIT
