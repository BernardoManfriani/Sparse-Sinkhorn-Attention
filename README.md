# Sparse-Sinkhorn-Attention
Sparse Sinkhorn Attention implementation and simulation

Implementation of the Sparse Sinkhorn Attention mechanism, including simulation and benchmarking tools for long-sequence processing.

## Overview
Sparse Sinkhorn Attention is a learnable sparse attention mechanism that uses the Sinkhorn operator to compute a soft permutation of token positions. Tokens are reordered into blocks, enabling block-local attention while preserving a data-dependent global view of the sequence.
This approach reduces the quadratic complexity of standard attention while maintaining competitive performance on tasks requiring long-range dependencies.
