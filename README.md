# Extinctions.jl

Extinctions.jl provides tools for simulating primary and secondary extinctions in
species interaction networks built with
[SpeciesInteractionNetworks.jl](https://poisotlab.github.io/SpeciesInteractionNetworks.jl/dev/).

The package is currently in early development. Full documentation is available at
[beckslab.github.io/Extinctions.jl](https://beckslab.github.io/Extinctions.jl/dev/).

## Installation

```julia
using Pkg
Pkg.add(url="https://github.com/BecksLab/Extinctions.jl")
```

## Quick start

```julia
using Extinctions
using SpeciesInteractionNetworks

species = [:fox, :vole, :hawk, :turnip]
nodes = Unipartite(species)

interactions = Bool[
    0 1 0 0
    0 0 0 1
    0 1 0 0
    0 0 0 0
]

network = SpeciesInteractionNetwork(nodes, Binary(interactions))

# Simulate extinction of the specified species and cascading secondary extinctions.
sequence = extinction(network, [:vole])

# Measure robustness at 50% remaining richness.
value = robustness(sequence; threshold = 50)
```

`extinction` can also:

- randomly remove species,
- use a specified extinction order,
- simulate cascades or one-step secondary extinctions,
- protect basal or consumer species,
- stop at a target richness.
