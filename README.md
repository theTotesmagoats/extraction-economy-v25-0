# EXTRACTION ECONOMY v25.0 - The Final Cut

**Educational Browser-Based Economic Simulator**

## Overview

This is the ATLAS framework implementation of EXTRACTION ECONOMY, a browser-based economic simulator that models the mechanics of platform economics, mapping adversarial incentive structures driving modern markets.

## Features (v25.0 - Final Cut)

### Algorithmic Labor Substitution (AI Pivot)
- **Activation**: Click "Algorithmic Labor Pivot (AI)" checkbox in Internal Nudge Architecture section
- **Immediate Effects**:
  - Reduces engineer count by 60%
  - Sets `ai_debt_timer = 12` months of technical debt/outages
  - Adds +25 to competitor threat (fired talent founds a startup)
- **During Debt Period** (`ai_debt_timer > 0`):
  - Timer decrements each tick
  - Random system outages hit user satisfaction hard (4-point penalty every ~40% of ticks)
- **After Debt Period** (`ai_debt_timer === 0`):
  - R&D efficiency pegged to maximum (1.0x)
  - **Permanent Change**: Competitor threat growth receives 1.5x multiplier forever (code commoditization)

### Antitrust Fine System
- **Trigger**: When political capital (`pol`) reaches 0%
- **Effects**:
  - Deducts $2,500,000 from profit reserves
  - Resets political capital to 50%
  - Triggers high-priority memo alerting user to the fine
- **Game Over Handling**: If profit drops below $0 due to the fine, the existing Bankruptcy condition handles Game Over on the next tick

## Architecture Constraints

1. **Single File Deployment**: This remains a strict single-file deployment.
2. **Economic Logic Lock**: The S-Curve limits, Banked R&D, LTV formulas, and Mercenary Premium math are locked.

## How to Use

1. Clone this repository
2. Open `index.html` in any modern web browser
3. Start the simulation by clicking "Initialize Terminal" in the first memo
4. Toggle protocols using the checkboxes to see their systemic effects
5. Watch for memos and respond to strategic decisions

## Gameplay Mechanics

### Key Metrics
- **Reserves (VC Capital)**: Your cash runway
- **Global User Base**: Total active licenses across segments
- **Macro GDP**: Health of the host economy you're extracting from
- **System Pressures**:
  - R&D Efficiency
  - Dependency (lock-in)
  - Saturation (user satisfaction)
  - Political Capital (antitrust risk)
  - Engineer Morale
  - Board Patience
  - Competitor Threat

### Win/Loss Conditions
- **Win**: Survive indefinitely by balancing extraction with host economy viability
- **Loss Conditions**:
  - Board fires you for missing growth targets
  - Bankruptcy (profit < $0)
  - Host economy collapse (GDP ≤ 20%)
  - Market rejection (< 501 users)

## Repository Structure

```
/extraction-economy-v25-0/
├── index.html          # Main application file
└── README.md           # This documentation
```

## Development Notes

This simulator is designed as a "cognitive firewall" that strips away public relations to reveal the underlying mathematical reality of institutional yield and the Fiduciary Trap.

The model is intentionally adversarial, mapping real-world platform economics patterns:
- The Cage (Infrastructure Lock-in)
- Extraction Protocols (The Harvest)
- Lobbying & M&A
- Internal Nudge Architecture

## License

MIT License - See LICENSE file for details.