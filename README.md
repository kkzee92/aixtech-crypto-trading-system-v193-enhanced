# AIxTech Crypto Trading System v193-Enhanced

> Enhanced paper-only automated cryptocurrency trading information system with advanced multi-factor adaptive strategies per asset class, refined indicators (Supertrend proxy, enhanced multi-horizon confluence with ADX/PSAR, improved entropy/volume anomaly proxies), adaptive thresholds, and strengthened zero-trust cyber/data security architecture. Research and educational purposes only. Builds on v192 and prior + modular patterns from zeekiankok92.

**Disclaimer:** No live order execution, no withdrawal permissions, no financial advice. Cryptocurrency trading involves substantial risk of loss. This is a paper-only information and signal system.

## Overview
Further enhancements over v192:

- Added Supertrend proxy indicator for better trend strength and direction
- Refined multi-horizon trend confluence incorporating ADX and PSAR
- Improved anomaly detection with additional volume profile and entropy metrics
- Strengthened zero-trust security: expanded secret redaction (more AI providers, additional L2s and chains), more frequent key rotation stub, enhanced AuditLog integrity
- Synthetic data mode by default for CI and safe development
- Modular structure for extensibility

## Quick Start
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
PYTHONPATH=src python -m crypto_trading demo
PYTHONPATH=src python -m crypto_trading demo --asset-class defi
PYTHONPATH=src python -m crypto_trading demo --asset-class perp
PYTHONPATH=src python -m crypto_trading demo --asset-class layer2
PYTHONPATH=src python -m crypto_trading demo --asset-class meme
PYTHONPATH=src python -m crypto_trading demo --asset-class high_vol
```

## Architecture
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Strategies
See [docs/trading-strategies.md](docs/trading-strategies.md).

## Security
See [SECURITY.md](SECURITY.md).

## Licence
MIT
