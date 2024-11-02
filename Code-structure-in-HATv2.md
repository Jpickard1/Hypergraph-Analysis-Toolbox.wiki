Welcome to the Hypergraph-Analysis-Toolbox wiki!

Potential way to redesign the hypergraph class:

1. hypergraph.py
* `class Hypergraph:`
* this will store only the hypergraph structure as:
  1. edge set
  2. incidence matrix
  3. adjacency tensor
* this will store all metadata associated with the hypergraph

2. dynamics.py: manages all controllability/observability codes
3. laplacians.py: manages all the Laplacian codes
4. draw.py: manages all visualization codes
5. etc.

The interface to a programmer will be the following:

```
# Import codes
from HAT import Hypergraph, module

# Construct a hypergraph
HG = Hypergraph(edgeset= <put here>, nodes=<dataframe>, edges=<dataframe>)

# Use a module specific tool
result = HAT.module(HG)
```