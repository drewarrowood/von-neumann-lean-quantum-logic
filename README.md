# von-neumann-lean-quantum-logic

The closed-subspace lattice of ℂ² is orthomodular and modular but not distributive, shown with the spin-x and spin-z axes; finite-dimensional subspace lattices are orthomodular; and in a qubit model, additivity across non-commuting observables excludes dispersion-free assignments, while additivity only on commuting ones does not.

Lean checks the steps, not the definitions, the premises or the physics, so the certificate says nothing about whether propositions about measurements really form this lattice, nothing about Putnam's claim that logic is empirical, and nothing about Bell's actual model.

## What Mathlib has (v4.34.1)

- There is no `Ortholattice`, `OrthocomplementedLattice` or `OrthomodularLattice` class. The words "orthomodular", "ortholattice", "orthocomplemented" and "quantum logic" occur in no Mathlib `.lean` file.
- The orthomodular law exists as `Submodule.sup_orthogonal_inf_of_hasOrthogonalProjection` (`Mathlib/Analysis/InnerProductSpace/Projection/Submodule.lean`).
- Gleason's theorem (1957) and the Kochen–Specker theorem are not in Mathlib. (The "Gleason" hits are a different 1958 result on projective spaces, and Jonathan Gleason's work on Haar measure.)

The proofs are walked through, with this scope, in [Lecture X, *What the Machine Certifies*](https://drewarrowood.github.io/von-neumann-lectures/what-the-machine-certifies/), in the [von-neumann-lectures](https://github.com/drewarrowood/von-neumann-lectures) repository. The same package also lives there under `lean/`.

## Build

Lean 4.34.1 and Mathlib v4.34.1 (commit `d13f23b723b8a846827a245b89c10fc7d3f11612`), pinned in `lean-toolchain`, `lakefile.toml` and `lake-manifest.json`.

```bash
lake exe cache get
lake build
```

`build_output.txt` is the output of a successful `lake build`. `axioms.txt` is the `#print axioms` output generated from `QuantumLogic/Audit.lean`, not typed by hand. There is no `sorry` and no `axiom` declaration. Every audited theorem depends only on `propext`, `Classical.choice` and `Quot.sound`.

## Files

- `QuantumLogic/Lattice.lean`: the lattice of closed subspaces of ℂ². Meet is intersection; join is (closed) span; negation is `Submodule.orthogonal`. With a = span{(1,0)}, b = span{(1,1)}, c = span{(1,−1)}: `left_side` (a ⊓ (b ⊔ c) = a), `right_side` ((a ⊓ b) ⊔ (a ⊓ c) = ⊥), `distributivity_fails`, `not_distributive`, and `orth_b` (bᗮ = c).
- `QuantumLogic/Orthomodular.lean`: a structure `IsOrthomodular`, defined here because Mathlib has no such class, and `submodule_isOrthomodular` for every finite-dimensional inner product space. `L_summary`: on ℂ² the lattice is orthomodular, modular, and not distributive.
- `QuantumLogic/HiddenVariables.lean`: the 1932 argument in a qubit model, with additivity for non-commuting observables as an explicit hypothesis. `no_dispersionFree_additive` rules out assignments that grant that hypothesis; `toyModel` is dispersion-free and additive only on commuting observables. `scope` states both. The toy model is a single assignment, not Bell's model.
- `QuantumLogic/Audit.lean`: `#print axioms` for the main theorems.
