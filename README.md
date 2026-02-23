# 12 - TTN Exploratory Plots

## Overview
Collection of **exploratory visualizations** for Tree Tensor Network (TTN) structure and financial covariance matrices. Generated during the initial phase of connecting hierarchical clustering to TTN topology.

## Files
| File | Description |
|------|-------------|
| `covmat.png` | Covariance matrix heatmap (~722 KB) |
| `tree.png` | TTN tree topology diagram |
| `bd.png` | Bond dimension visualization |
| Additional PNGs | Other exploratory plots |

## Contents

### Covariance Matrix (`covmat.png`)
Heatmap of the asset return covariance (or correlation) matrix, revealing block structure corresponding to market sectors. Block-diagonal patterns motivate the use of hierarchical clustering to build TTN topology.

### TTN Tree (`tree.png`)
Visual representation of the binary tree topology derived from hierarchical clustering of the covariance matrix. Each leaf node corresponds to an asset; internal nodes represent grouped clusters.

### Bond Dimension (`bd.png`)
Illustration of bond dimensions assigned across the TTN edges, showing how entanglement (correlation) is distributed across the hierarchy.

## Context
These exploratory plots guided the design of the TTN-based portfolio methods implemented in folders 13, 15, 26, and 28. They confirm that the block-diagonal covariance structure of financial data is naturally compatible with a tree tensor network ansatz.
