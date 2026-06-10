# Version Age of Information Minimization over Fading Broadcast Channels

This repository contains simulation codes for the paper:

**"Version Age of Information Minimization over Fading Broadcast Channels"**

---

## Paper Summary

This work studies Version Age of Information (VAoI) minimization in wireless fading broadcast channels with non-orthogonal multiple access (NOMA).

A base station receives randomly arriving version update packets from multiple information streams and broadcasts them to multiple users over fading wireless channels. Since newly arriving packets make older packets obsolete, information freshness is quantified using Version Age of Information (VAoI), defined as the difference between the latest packet version available at the base station and at the destination user.

The objective is to minimize the long-term average VAoI across users subject to an average transmit power constraint.

The work investigates:
- NOMA-based transmission over fading broadcast channels
- Channel-only stationary randomized policies (CO-SRP)
- Constrained Markov Decision Process (CMDP) formulations
- Heuristic scheduling and transmission policies
- Trade-offs between power constraints and information freshness

Key contributions include:
- Derivation of optimal CO-SRP policies
- Proof that CO-SRP achieves VAoI within twice the optimal VAoI
- Development of CMDP-based optimal scheduling policies
- Analysis of structural properties of CMDP solutions
- Comparison between AoI-optimized and VAoI-optimized policies
- Characterization of scenarios where TDMA-like scheduling matches or underperforms NOMA

Simulation results demonstrate:
- Significant differences between minimizing AoI and minimizing VAoI
- Under strict power constraints, serving one user at a time performs similarly to NOMA
- Under relaxed power constraints, NOMA achieves superior VAoI performance
- Policies optimized for AoI can lead to poor VAoI performance when stream arrival rates are heterogeneous

---

## Paper Links

### IEEE
[IEEE Xplore](https://ieeexplore.ieee.org/document/10804094)

