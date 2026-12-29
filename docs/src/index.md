# Guide

This Julia package provides the NLP attack described in [Section 6](https://tches.iacr.org/plugins/generic/pdfJsViewer/pdf.js/web/viewer.html?file=https%3A%2F%2Ftches.iacr.org%2Findex.php%2FTCHES%2Farticle%2Fdownload%2F13623%2F12912%2F18921#section.6) of the paper

> Kaveh Bashiri, Jan Geuenich, and Johannes Mittmann.
> [Exploiting noisy single-bit leakage in ML-DSA](https://tches.iacr.org/index.php/TCHES/article/view/13623/12912).
> [*IACR Transactions on Cryptographic Hardware and Embedded Systems*, 2027(1)](), 1185–1225.

## Installation

Once Julia is [installed](https://julialang.org/install/), the package can be added using the [package manager](https://docs.julialang.org/en/v1/stdlib/Pkg/):

```julia
julia> using Pkg
julia> Pkg.develop(;
    url = "https://github.com/heurekos/LeakyMLDSA.jl.git",
    rev = "ches-submission",
)
```

This installs the package in development mode, cloning from the GitHub repository.

## Quick Start

```@example
using LeakyMLDSA

mldsa = MLDSA44(; p_err = 0.0, lambda = 6)
sigs = Signatures(mldsa; count = 5000, seed = 0)
result = run_attack(NLPAttack(sigs; timeout = 60))

key_guess(result) == sigs.key
```

See the [Demo](demo.md) page for a more detailed walkthrough.
