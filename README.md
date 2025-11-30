# Cosmos Node Farm - Professional Node Operations

**Operator:** farm  
**Purpose:** Multi-chain Cosmos node infrastructure with professional monitoring and automation

## Overview

This repository contains:
- **Template configurations** for Cosmos SDK chains
- **Monitoring stack** configs (Prometheus, Grafana)
- **Deployment scripts** for automated setup
- **Documentation** for node operation best practices

## Infrastructure

### Hardware
- **drone-1:** Gaia full node (64GB RAM, 1TB NVMe)
- **overlord:** Monitoring stack (Raspberry Pi, Prometheus + Grafana)

### Active Nodes
- **Gaia (Cosmos Hub)** - Full node, cosmoshub-4, v25.2.0
- **Celestia** - Light node (planned)
- **Union** - Full node (planned)
- **Dymension** - RollApp node (planned)

## Repository Structure
```
cosmos-node-farm/
├── templates/           # Config templates
│   ├── gaia/
│   └── monitoring/
├── scripts/             # Automation
│   ├── deployment/
│   └── validation/
├── docs/                # Documentation
│   ├── runbooks/
│   └── monitoring/
└── systemd/             # Service files
```

## Current Setup

### Gaia Full Node
- **Location:** /srv/nodes/gaia/ on drone-1
- **Chain:** cosmoshub-4
- **Version:** v25.2.0
- **Status:** ✅ Operational

### Monitoring
- **Prometheus:** http://overlord:9090
- **Grafana:** http://overlord:3000
- **Metrics:** Sync status, peers, system resources

## Node Operator Resume

This repository demonstrates:
- ✅ Infrastructure as Code practices
- ✅ Secure configuration management
- ✅ Professional monitoring setup
- ✅ Clear documentation
- ✅ Multi-chain capability

## Roadmap

**Phase 1 (Complete):** Gaia full node operational  
**Phase 2 (Q1 2026):** Add 2-3 additional chains  
**Phase 3 (Q2 2026):** Capacity testing, stability validation  
**Phase 4 (Q2+ 2026):** Apply for incentivized testnets

## Documentation

- [Gaia Node Setup](docs/runbooks/gaia-setup.md) (coming soon)
- [Monitoring Stack](docs/monitoring/prometheus-grafana.md) (coming soon)

## Contact

GitHub: [Your GitHub username]

## License

MIT License
